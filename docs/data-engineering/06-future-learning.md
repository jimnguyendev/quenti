# Lộ Trình Mở Rộng & Học Tập Data Engineering Với Quenti

Tài liệu này gợi ý các hướng phát triển nâng cao cho hệ thống dữ liệu của Quenti, giúp bạn rèn luyện kỹ năng Data Engineering và Data Analytics/Science thực chiến.

## 1. Mở Rộng Metrics (Các chỉ số nên đo lường thêm)

Hiện tại hệ thống chỉ đếm số người online (Vanity Metric). Để thực sự hiểu sản phẩm giáo dục, bạn cần đo lường sâu hơn:

### A. Phân Tích Hiệu Quả Học Tập (Learning Analytics)
Đây là phần quan trọng nhất của EdTech.
*   **Forget Rate (Tỷ lệ quên):** Tần suất một user trả lời sai một flashcard cụ thể.
    *   *Schema:* `(userId, cardId, isCorrect, timestamp)`
    *   *Insight:* Nếu card này có 80% người trả lời sai -> Nội dung card quá khó hoặc sai kiến thức.
*   **Time to Mastery:** Mất bao lâu (hoặc bao nhiêu round) để một user chuyển trạng thái thẻ từ "Chưa thuộc" sang "Đã thuộc".
*   **Completion Rate:** Tỷ lệ user hoàn thành hết một Study Set so với số người bắt đầu.

### B. Phân Tích Hành Vi (User Behavior)
*   **Retention Rate (Cohort Analysis):** Trong số những user đăng ký vào tháng 1, bao nhiêu % quay lại vào tháng 2?
    *   *Kỹ thuật:* Window Functions trong SQL.
*   **Peak Study Hours:** Khung giờ nào học sinh học nhiều nhất? (Giúp tối ưu thời gian gửi thông báo nhắc học).
*   **Search Trends:** User đang tìm kiếm từ khóa gì? (Ví dụ: mùa thi người ta tìm "Toán 12", mùa hè tìm "Tiếng Anh giao tiếp").

### C. Phân Tích Nội Dung (Content Health)
*   **Viral Sets:** Những bộ thẻ nào được share hoặc duplicate nhiều nhất.
*   **Stale Content:** Những bộ thẻ đã tạo > 1 năm nhưng không ai học.

---

## 2. Thử Thách Data Engineering (Engineering Challenges)

Để nâng trình độ DE, bạn không nên chỉ dừng lại ở việc "query DB". Hãy thử xây dựng hạ tầng:

### Level 1: Chuyển đổi sang Event-Driven Tracking
*   **Hiện tại:** Hệ thống đang "poll" (quét) bảng User định kỳ (`lastSeenAt`). Cách này không bắt được hành động tức thời.
*   **Bài tập:** Tạo bảng `StudyEvents` trong ClickHouse.
*   **Thực hành:** Khi user bấm "Trả lời đúng", Frontend bắn API -> Backend push event vào ClickHouse.
    *   *Schema:* `Event(eventId, eventType='answer_card', payload={cardId: 1, isCorrect: true}, timestamp)`
*   **Học được:** Xử lý dữ liệu High-volume Write (ghi cường độ cao), Log-structured storage.

### Level 2: Dimensional Modeling (Star Schema)
*   **Hiện tại:** Bảng rộng (Wide table).
*   **Bài tập:** Thiết kế Data Warehouse chuẩn chỉnh với **dbt (Data Build Tool)**.
    *   **Fact Table:** `fact_study_sessions` (lưu các lượt học).
    *   **Dimension Tables:** `dim_users` (lưu thông tin user, location), `dim_study_sets` (lưu tên bài, tác giả).
*   **Học được:** Lý thuyết Kimball, chuẩn hóa dữ liệu, cách dùng dbt để transform dữ liệu SQL.

### Level 3: Visualization & BI
*   **Hiện tại:** Tự code biểu đồ bằng React (khó tùy biến).
*   **Bài tập:** Dựng **Metabase** hoặc **Apache Superset** (Open source) và kết nối với ClickHouse.
*   **Mục tiêu:** Kéo thả để tạo Dashboard cho Admin xem mà không cần code FE.
*   **Học được:** Tư duy Dashboarding, kết nối BI Tool, phân quyền dữ liệu.

### Level 4: Change Data Capture (CDC)
*   **Hiện tại:** Dùng code ứng dụng để ghi log.
*   **Bài tập:** Dùng **Debezium** hoặc custom script để lắng nghe MySQL binlog. Khi bảng `User` thay đổi (ví dụ: user đổi tên, user bị ban), tự động đồng bộ sang ClickHouse/Data Warehouse mà không cần sửa code backend.
*   **Học được:** Đồng bộ dữ liệu Real-time, xử lý Consistency.

---

## 3. Gợi ý Project Data Science nhỏ (AI/ML)
Nếu bạn muốn lấn sân sang Data Science từ nguồn dữ liệu này:

1.  **Hệ thống gợi ý (Recommender System):**
    *   "Những người học bộ thẻ *Tiếng Anh A1* thường học tiếp bộ thẻ *Ngữ Pháp B1*".
    *   *Thuật toán:* Collaborative Filtering đơn giản.
2.  **Dự báo (Forecasting):**
    *   Dự đoán số lượng user sẽ online vào ngày mai để scale server.
3.  **Phát hiện bất thường (Anomaly Detection):**
    *   Phát hiện user nào đang dùng tool/bot để gian lận điểm số (dựa trên tốc độ trả lời quá nhanh).
