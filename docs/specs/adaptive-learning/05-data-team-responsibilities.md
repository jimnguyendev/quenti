# Vai Trò Team Data & Kiến Trúc ClickHouse cho Adaptive Learning

Tài liệu này định nghĩa trách nhiệm cụ thể của Team Data và cách sử dụng ClickHouse để vận hành hệ thống Adaptive Learning.

## 1. Kiến Trúc Dữ Liệu: "The Feedback Loop"

Hệ thống không đi một chiều. Dữ liệu từ ClickHouse sẽ được xử lý để cập nhật lại logic của thuật toán gợi ý.

```mermaid
graph TD
    User((User)) -->|1. Học & Làm bài| App[Application]
    App -->|2. Log Events (Raw)| CH[(ClickHouse Raw)]
    
    subgraph "Data Team Responsibility"
        CH -->|3. dbt Transformation| DWH[(Data Warehouse Layer)]
        DWH -->|4. Analyze Item Difficulty| Params[Item Parameters (IRT)]
        DWH -->|5. Analyze User Clusters| Cluster[User Segments]
    end
    
    Params -->|6. Sync Back (Redis/MySQL)| App
    Cluster -->|7. Sync Back| App
    
    App -->|8. Better Recommendations| User
```

---

## 2. Nhiệm Vụ Cụ Thể (Key Responsibilities)

### Nhiệm vụ 1: Xây dựng Pipeline "Sự Kiện Học Tập" (Event Ingestion)
ClickHouse cần nhận dữ liệu real-time để hệ thống không bị trễ.
*   **Thiết kế bảng `StudyEvents`:** (Đã làm ở Phase 1).
*   **Tối ưu hiệu năng ghi:** Đảm bảo hệ thống chịu tải được 10k-100k events/giây khi scale. Sử dụng `Buffer` engine hoặc Kafka trước khi vào ClickHouse.

### Nhiệm vụ 2: Hiệu Chỉnh Độ Khó Câu Hỏi (Item Calibration)
Đây là nhiệm vụ quan trọng nhất. Ban đầu, độ khó của câu hỏi là do Giáo viên gán (Chủ quan). Team Data cần dùng dữ liệu thực tế để chỉnh lại (Khách quan).

*   **Logic:** Nếu một câu hỏi được gán mác "Dễ" (Level A1) nhưng 80% học sinh A2 trả lời sai -> Câu hỏi này thực chất là B1 hoặc B2.
*   **Công việc:**
    1.  Dùng dbt tạo model tính `% Correct` cho từng `questionId`.
    2.  Áp dụng **IRT (Item Response Theory)** đơn giản trên ClickHouse để tính độ khó thực tế ($\beta$).
    3.  Cập nhật lại metadata trong bảng `Question` (MySQL) để thuật toán Routing hoạt động chuẩn hơn.

### Nhiệm vụ 3: Phát hiện "Nội dung tồi" (Content Quality Assurance)
*   **Vấn đề:** Câu hỏi bị sai đáp án, câu hỏi gây hiểu nhầm.
*   **Công việc:** Query ClickHouse tìm các câu hỏi có pattern lạ:
    *   Tỷ lệ chọn đáp án sai cao bất thường (Ví dụ: 90% chọn B, đáp án đúng là A -> Có thể đáp án A bị nhập sai).
    *   Thời gian làm bài quá ngắn (User skip liên tục).
*   **Output:** Dashboard cảnh báo cho team Content sửa bài.

### Nhiệm vụ 4: Phân Khúc Người Học (User Segmentation)
Để "Little Sprout" hoạt động hiệu quả, Sprout cần phản ánh đúng tính cách người học.
*   **Công việc:** Chạy thuật toán Clustering (K-Means đơn giản) trên ClickHouse:
    *   Nhóm "Học chăm chỉ": Frequency cao, Duration dài.
    *   Nhóm "Học cấp tốc": Frequency thấp, Duration cực dài, Accuracy tăng nhanh.
    *   Nhóm "Học tài tử": Frequency thấp, Duration ngắn.
*   **Ứng dụng:** Gắn tag vào User để App hiển thị Sprout và thông báo (Notification) phù hợp (Ví dụ: Nhóm lười cần thông báo gắt gao hơn).

---

## 3. Thiết Kế ClickHouse Table (Advanced)

Team Data cần sử dụng các Engine mạnh mẽ của ClickHouse để xử lý dữ liệu Adaptive.

### A. Bảng Fact (Sự kiện chi tiết)
```sql
CREATE TABLE analytics.fact_study_attempts
(
    timestamp DateTime,
    userId LowCardinality(String),
    questionId LowCardinality(String),
    isCorrect UInt8,
    responseTimeMs UInt32,
    
    -- Denormalized Data (Lưu luôn để đỡ join)
    skillId LowCardinality(String), -- e.g., Reading
    knowledgeId LowCardinality(String), -- e.g., Past Tense
    difficultyLevel UInt8 -- 1-10
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(timestamp)
ORDER BY (userId, skillId, timestamp);
```

### B. Materialized View (Tự động tính toán Real-time)
Thay vì chạy cron job, ta dùng MV để tự động tính mastery cơ bản cho user mỗi khi có event mới.

```sql
-- Bảng đích chứa kết quả cộng dồn
CREATE TABLE analytics.agg_user_skill_mastery
(
    userId String,
    skillId String,
    totalAttempts UInt32,
    correctAttempts UInt32,
    avgResponseTime SimpleAggregateFunction(avg, Double)
)
ENGINE = AggregatingMergeTree()
ORDER BY (userId, skillId);

-- View tự động đổ dữ liệu từ Fact sang Agg
CREATE MATERIALIZED VIEW analytics.mv_user_skill_mastery
TO analytics.agg_user_skill_mastery
AS SELECT
    userId,
    skillId,
    count(*) as totalAttempts,
    sum(isCorrect) as correctAttempts,
    avg(responseTimeMs) as avgResponseTime
FROM analytics.fact_study_attempts
GROUP BY userId, skillId;
```

**Tác dụng:** App có thể query bảng `agg_user_skill_mastery` cực nhanh để lấy thống kê tổng quan mà không cần quét lại hàng triệu dòng log.

---

## 4. Quy Trình Làm Việc (Workflow) với App Team

1.  **Define:** App Team định nghĩa sự kiện mới (VD: "User xem gợi ý").
2.  **Instrument:** App Team code tracking, gửi về API.
3.  **Capture:** Data Team đảm bảo dữ liệu vào ClickHouse bảng `raw`.
4.  **Model:** Data Team dùng dbt viết logic biến `raw` -> `fact` -> `insight`.
5.  **Expose:** Data Team cung cấp API (hoặc đẩy ngược về Redis) để App Team hiển thị: "Bạn đã vượt qua 80% người dùng khác!".
