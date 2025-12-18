# Thiết Kế Schema (Schema Design)

Hệ thống sử dụng mô hình lai (Hybrid) kết hợp giữa Relational Database (MySQL) cho dữ liệu nghiệp vụ và Columnar Database (ClickHouse) cho dữ liệu phân tích sự kiện (Event-based).

## 1. Relational Schema (MySQL - Prisma)
Dùng để quản lý thực thể (Entities) và trạng thái hiện tại.

### `User` Table
Lưu thông tin định danh và trạng thái hoạt động gần nhất.
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | String (CUID) | Khóa chính |
| `organizationId` | String | FK tới bảng Organization |
| `type` | Enum (Student/Teacher) | Loại người dùng |
| `lastSeenAt` | DateTime | Thời gian hoạt động cuối cùng (quan trọng để tính Active Users) |
| `createdAt` | DateTime | Thời gian tạo tài khoản |

### `Organization` Table
Lưu thông tin trường học hoặc tổ chức giáo dục.
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | String (CUID) | Khóa chính |
| `name` | String | Tên tổ chức |
| ... | ... | Các thông tin khác |

---

## 2. Analytical Schema (ClickHouse)
Dùng để lưu trữ dòng sự kiện (Immutable Events) theo thời gian. Tối ưu cho việc ghi (Write-heavy) và truy vấn tổng hợp (Aggregation).

### `OrganizationActivity` Table
Bảng này lưu snapshot số lượng người dùng active tại một thời điểm cụ thể.

**Lý do thiết kế:** Thay vì query count(*) từ MySQL liên tục (gây chậm DB chính), chúng ta snapshot dữ liệu này định kỳ vào ClickHouse.

```sql
CREATE TABLE OrganizationActivity (
    organizationId String,
    activeStudents UInt32,
    activeTeachers UInt32,
    time DateTime DEFAULT now()
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(time)
ORDER BY (organizationId, time)
TTL time + INTERVAL 1 YEAR;
```

*   **`organizationId`**: Dùng làm khóa sắp xếp (Primary Sort Key) để truy vấn nhanh theo tổ chức.
*   **`time`**: Thời gian ghi nhận snapshot.
*   **`activeStudents`, `activeTeachers`**: Metric đo lường.
*   **`ENGINE = MergeTree`**: Engine tiêu chuẩn của ClickHouse, hỗ trợ ghi nhanh và nén dữ liệu tốt.
*   **`TTL`**: Tự động xóa dữ liệu cũ sau 1 năm để tiết kiệm dung lượng.

---

## 3. Chiến lược đồng bộ (Data Sync Strategy)

### Từ MySQL sang ClickHouse (Snapshotting)
Quy trình này không phải CDC (Change Data Capture) thời gian thực mà là **Periodic Snapshot**.

1.  **Trigger:** Một tiến trình (Cron/Job) chạy định kỳ (ví dụ: mỗi 10 phút hoặc khi có request trigger).
2.  **Extract:** Query MySQL `User` table với điều kiện `organizationId` và `lastSeenAt >= NOW() - 30 mins`.
3.  **Transform:** Đếm số lượng Student và Teacher từ kết quả trên.
4.  **Load:**
    *   Ghi đè vào Redis key `org:{id}:active-users` (cho hiển thị realtime số tổng).
    *   Insert một dòng mới vào ClickHouse `OrganizationActivity` (cho biểu đồ lịch sử).

## 4. Mô hình dữ liệu (Data Modeling Pattern)
Chúng ta đang sử dụng mô hình **Wide Table** (Bảng rộng) đơn giản cho ClickHouse thay vì Star Schema phức tạp, vì dữ liệu analytics ở đây chưa quá nhiều chiều (Dimensions).

*   **Fact:** `activeStudents`, `activeTeachers`.
*   **Dimension:** `organizationId`, `time`.

Khi hệ thống mở rộng (ví dụ: tracking từng câu trả lời đúng/sai), ta sẽ cần thêm bảng `StudyEvents`:
```sql
-- (Dự kiến mở rộng)
CREATE TABLE StudyEvents (
    eventId UUID,
    userId String,
    studySetId String,
    cardId String,
    isCorrect UInt8,
    responseTimeMs UInt32,
    timestamp DateTime
) ...
```
