# Tổng Quan Module Thống Kê (Analytics & Statistics)

## Giới thiệu
Hệ thống phân tích và thống kê (Analytics) trong Quenti được thiết kế để theo dõi hành vi người dùng, hiệu suất học tập và các chỉ số hoạt động của tổ chức (Organization). Mục tiêu chính là cung cấp dữ liệu thời gian thực (real-time) và lịch sử (historical) để hỗ trợ việc ra quyết định, cải thiện nội dung học tập và tối ưu hóa trải nghiệm người dùng.

Module này hoạt động song song với hệ thống nghiệp vụ chính (OLTP), đảm bảo việc thu thập dữ liệu lớn không ảnh hưởng đến hiệu năng của ứng dụng người dùng cuối.

## Mục tiêu chính
1.  **Theo dõi hoạt động tổ chức:** Đếm số lượng học sinh/giáo viên đang hoạt động (Active Users) trong các khung giờ khác nhau.
2.  **Phân tích học tập (Learning Analytics):** (Mở rộng) Theo dõi tiến độ học tập, kết quả các vòng học (rounds), và độ khó của các thẻ ghi nhớ (flashcards).
3.  **Hiệu năng & Tối ưu:** Sử dụng kiến trúc tách biệt giữa lưu trữ dữ liệu giao dịch (MySQL) và dữ liệu phân tích (ClickHouse) để tối ưu hóa tốc độ truy vấn báo cáo.

## Các thành phần cốt lõi
*   **Ingestion (Thu thập):** Thu thập dữ liệu từ hành động của người dùng (API calls, cron jobs).
*   **Storage (Lưu trữ):**
    *   **Hot Storage (Redis):** Dữ liệu tức thời (ví dụ: số người online hiện tại).
    *   **Cold/Analytical Storage (ClickHouse):** Dữ liệu lịch sử, log sự kiện số lượng lớn.
    *   **Metadata Storage (MySQL):** Thông tin người dùng, tổ chức, cấu trúc lớp học.
*   **Visualization (Hiển thị):** API cung cấp dữ liệu đã được tổng hợp (aggregated) cho Frontend vẽ biểu đồ (Chart).

## Luồng dữ liệu cơ bản
1.  Hệ thống định kỳ (cron job hoặc event-triggered) quét trạng thái người dùng trong MySQL.
2.  Tính toán các chỉ số tức thời và lưu vào Redis để truy xuất nhanh.
3.  Đẩy dữ liệu chi tiết vào ClickHouse để lưu trữ lâu dài và phục vụ các báo cáo lịch sử (12h, 24h, 30 ngày...).
4.  Khi người dùng xem Dashboard, API sẽ truy vấn ClickHouse với các hàm tổng hợp (Group By, Time Window) để trả về dữ liệu.
