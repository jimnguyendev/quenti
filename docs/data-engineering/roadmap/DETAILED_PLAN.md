# Kế Hoạch Thực Hành Data Engineering Chi Tiết (Quenti Project)

Đây là lộ trình thực hành (Action Plan) được chia nhỏ thành 4 giai đoạn, giúp bạn chuyển đổi từ kiến thức lý thuyết sang kỹ năng Data Engineering thực tế.

---

## Giai đoạn 1: Event Tracking & Raw Data (Tuần 1-2)
**Mục tiêu:** Chuyển tư duy từ "Lưu trạng thái cuối cùng" (State-based) sang "Lưu dòng sự kiện" (Event-based). Xây dựng đường ống dữ liệu thô (Raw Layer).

### 1.1. Thiết kế Schema Sự Kiện (ClickHouse)
*   **Task:** Tạo bảng `StudyEvents` trong ClickHouse để lưu mọi cú click học tập.
*   **Yêu cầu kỹ thuật:** Sử dụng `MergeTree`, Partition theo tháng (`toYYYYMM`).
*   **Schema gợi ý:**
    ```sql
    CREATE TABLE StudyEvents (
        eventId UUID,
        userId String,
        actionType Enum('view_card', 'flip_card', 'answer_correct', 'answer_incorrect'),
        entityId String, -- cardId hoặc studySetId
        metadata String, -- JSON string lưu thêm context (device, browser)
        timestamp DateTime DEFAULT now()
    ) ...
    ```

### 1.2. API Ingestion (Backend)
*   **Task:** Viết thêm 1 mutation trong tRPC hoặc API Route `/api/analytics/track`.
*   **Logic:**
    1.  Nhận payload từ Frontend.
    2.  Validate dữ liệu (zod).
    3.  Push vào queue (Redis) hoặc Insert trực tiếp vào ClickHouse (batch insert để tối ưu).

### 1.3. Client-side Tracking (Frontend)
*   **Task:** Gắn hook theo dõi vào Component `Flashcard`.
*   **Logic:** Khi user bấm nút "Flip" hoặc chọn đáp án -> gọi API `track` ở trên.

### ✅ Checkpoint Giai đoạn 1:
*   [ ] Vào ClickHouse query `SELECT count(*) FROM StudyEvents` thấy số nhảy liên tục khi bạn học trên web.
*   [ ] Có thể trả lời câu hỏi: "Hôm qua user X đã trả lời sai bao nhiêu câu?"

---

## Giai đoạn 2: Data Warehouse & Dimensional Modeling (Tuần 3-4)
**Mục tiêu:** Học cách chuẩn hóa dữ liệu thô thành mô hình Star Schema để dễ phân tích. Làm quen với **dbt (data build tool)**.

### 2.1. Setup dbt
*   **Task:** Cài đặt `dbt-clickhouse` (python adapter).
*   **Cấu trúc:** Khởi tạo dbt project trong thư mục `packages/analytics/dbt`.

### 2.2. Xây dựng Dimension Tables (Dim)
*   **Task:** Tạo `dim_users` và `dim_study_sets`.
*   **Logic (dbt SQL):**
    *   Query bảng `User` từ MySQL (hoặc bản mirror trong ClickHouse).
    *   Làm sạch dữ liệu (ví dụ: `CASE WHEN role IS NULL THEN 'student' ...`).

### 2.3. Xây dựng Fact Tables (Fact)
*   **Task:** Tạo `fact_study_activity`.
*   **Logic (dbt SQL):**
    *   Tổng hợp từ `StudyEvents` (Giai đoạn 1).
    *   Group theo `sessionId` hoặc `hour`.
    *   Tính toán metrics: `total_correct`, `total_wrong`, `study_duration_seconds`.

### ✅ Checkpoint Giai đoạn 2:
*   [ ] Chạy `dbt run` thành công.
*   [ ] Có các bảng `fact_...` và `dim_...` sạch đẹp trong ClickHouse.
*   [ ] Query join giữa Fact và Dim chạy nhanh và dễ hiểu.

---

## Giai đoạn 3: Business Intelligence & Visualization (Tuần 5)
**Mục tiêu:** Hiển thị dữ liệu lên Dashboard chuyên nghiệp (không code FE).

### 3.1. Setup BI Tool
*   **Task:** Dựng **Metabase** (hoặc Apache Superset) bằng Docker Compose.
*   **Config:** Kết nối Metabase tới ClickHouse.

### 3.2. Xây dựng Dashboard "Học Tập"
*   **Task:** Vẽ các biểu đồ sau bằng thao tác kéo thả (No-code):
    1.  **Daily Active Users (DAU):** Line chart.
    2.  **Retention Heatmap:** Biểu đồ nhiệt thể hiện tỷ lệ quay lại.
    3.  **Hardest Flashcards:** Table top 10 thẻ có tỷ lệ trả lời sai cao nhất.

### ✅ Checkpoint Giai đoạn 3:
*   [ ] Có một đường link Dashboard gửi được cho người khác xem.
*   [ ] Dữ liệu trên biểu đồ tự động cập nhật (hoặc cập nhật sau khi chạy dbt).

---

## Giai đoạn 4: Nâng Cao - Automation & Data Science (Tuần 6+)
**Mục tiêu:** Tự động hóa luồng dữ liệu và ứng dụng AI.

### 4.1. Orchestration (Airflow/Dagster)
*   **Task:** Không chạy `dbt run` bằng tay nữa. Setup Cron job hoặc dùng Dagster để chạy pipeline mỗi đêm (ví dụ: 2:00 AM).

### 4.2. Change Data Capture (CDC)
*   **Task:** Dùng **Debezium** lắng nghe MySQL binlog của bảng `User`.
*   **Mục đích:** Khi user đổi Avatar ở MySQL, `dim_users` bên ClickHouse cập nhật ngay lập tức (< 1s) thay vì đợi batch job chạy.

### 4.3. Simple ML Model
*   **Task:** Dựa vào lịch sử trả lời đúng/sai trong `fact_study_activity`, tính toán thuật toán **Spaced Repetition (SRS)** (ví dụ: thuật toán SM-2) để gợi ý: "Ngày mai user X cần ôn lại thẻ Y".

---

## Tài Nguyên Học Tập Kèm Theo
1.  **Book:** "The Data Warehouse Toolkit" (Kimball) - *Kinh thánh về Star Schema.*
2.  **Doc:** [dbt documentation](https://docs.getdbt.com/) - *Học cách transform data hiện đại.*
3.  **Tool:** [ClickHouse Playground](https://play.clickhouse.com/) - *Nơi test query cực nhanh.*
