# Chất Lượng Dữ Liệu (Data Quality)

Đảm bảo dữ liệu thống kê chính xác là yếu tố sống còn để người dùng tin tưởng vào các báo cáo. Dưới đây là các tiêu chuẩn và chiến lược kiểm soát chất lượng dữ liệu trong hệ thống Quenti.

## 1. Các vấn đề tiềm ẩn (Common Data Issues)
*   **Dữ liệu thiếu (Missing Data):** Cron job bị chết, dẫn đến mất dữ liệu trong một khoảng thời gian (Gap).
*   **Dữ liệu trùng lặp (Duplication):** Nếu hàm ingestion chạy 2 lần cho cùng một sự kiện.
*   **Sai lệch thời gian (Timezone Skew):** Server lưu UTC nhưng Client hiển thị Local Time không khớp, gây sai lệch biểu đồ theo ngày.

## 2. Chiến lược xử lý (Handling Strategies)

### A. Tính nhất quán (Consistency)
*   **Timezone Standard:** Tất cả dữ liệu lưu trong ClickHouse và MySQL **bắt buộc** phải là UTC (`time` column). Việc chuyển đổi múi giờ chỉ thực hiện ở Frontend khi hiển thị cho người dùng.
*   **Type Safety:** Sử dụng TypeScript từ đầu đến cuối để đảm bảo kiểu dữ liệu (số nguyên, string) không bị sai lệch khi truyền từ MySQL -> Node.js -> ClickHouse.

### B. Xử lý dữ liệu thiếu (Gap Filling)
Trong ClickHouse query, chúng ta sử dụng `ORDER BY time WITH FILL STEP ...`.
*   *Tác dụng:* Nếu hệ thống bị down 1 tiếng và không có dữ liệu, ClickHouse sẽ tự động sinh ra các dòng dữ liệu với giá trị `0` hoặc `null` trong khoảng thời gian đó khi query.
*   *Lợi ích:* Biểu đồ không bị gãy hoặc nối sai điểm dữ liệu.

### C. Khử trùng lặp (Deduplication)
*   Hiện tại: Bảng `OrganizationActivity` không có khóa chính unique chặt chẽ (`MergeTree` engine cho phép duplicate rows).
*   *Cải tiến đề xuất:* Chuyển sang `ReplacingMergeTree` engine của ClickHouse.
    ```sql
    ENGINE = ReplacingMergeTree(timestamp_version)
    ORDER BY (organizationId, time)
    ```
    Điều này giúp tự động loại bỏ các bản ghi trùng lặp dựa trên khóa sắp xếp, đảm bảo tính chính xác của dữ liệu.

### D. Validation (Kiểm tra dữ liệu)
Trước khi `ingestIntoClickHouse`, code Node.js thực hiện kiểm tra:
1.  `activeStudents` và `activeTeachers` không được âm (< 0).
2.  `organizationId` phải tồn tại.
3.  Nếu `activeUsers` đột biến bất thường (ví dụ: tăng 1000% trong 10 phút), nên log cảnh báo (Alerting) để kiểm tra xem có phải lỗi bug hay tấn công bot.

## 3. Monitoring & Alerting
*   Cần theo dõi sức khỏe của kết nối tới ClickHouse. Nếu kết nối thất bại, nên có cơ chế **Retry** hoặc lưu tạm vào Redis (Dead Letter Queue) để replay sau, tránh mất dữ liệu vĩnh viễn.
