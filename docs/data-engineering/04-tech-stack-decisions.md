# Lựa Chọn Công Nghệ (Technology Stack Decisions)

Tại sao lại lựa chọn các công nghệ hiện tại cho bài toán thống kê? Phần này phân tích ưu/nhược điểm và lý do ra quyết định.

## 1. ClickHouse (OLAP Database)

### Tại sao chọn ClickHouse?
*   **Hiệu năng truy vấn cực cao:** ClickHouse là cơ sở dữ liệu dạng cột (Columnar Store). Nó chỉ đọc các cột cần thiết trong câu query (ví dụ: chỉ đọc cột `activeStudents` và `time` để vẽ biểu đồ), giúp tốc độ nhanh hơn hàng trăm lần so với MySQL (Row-based) khi bảng có hàng triệu dòng.
*   **Khả năng nén dữ liệu:** ClickHouse nén dữ liệu rất tốt, tiết kiệm dung lượng đĩa cứng cho việc lưu trữ log lịch sử lâu dài.
*   **Hỗ trợ Time-series:** Có sẵn các hàm xử lý chuỗi thời gian mạnh mẽ như `toStartOfInterval`, `WITH FILL` (để lấp đầy dữ liệu thiếu), rất phù hợp cho biểu đồ Analytics.
*   **Chi phí thấp:** Là Open Source, có thể tự host dễ dàng qua Docker.

### Tại sao không dùng MySQL cho Analytics?
*   MySQL lưu dữ liệu theo dòng. Khi query tính tổng trên một khoảng thời gian dài, nó phải quét qua rất nhiều trang dữ liệu không cần thiết, gây chậm hệ thống chính.
*   Việc `INSERT` log liên tục vào MySQL có thể gây khóa bảng (locking) hoặc làm chậm các giao dịch quan trọng (như tạo thẻ học, đăng nhập).

## 2. Redis (In-Memory Data Store)

### Vai trò
*   Lưu trữ "bộ đếm" (Counter) thời gian thực.
*   Cache kết quả của các query nặng.

### Tại sao chọn Redis?
*   Độ trễ thấp (sub-millisecond latency).
*   Phù hợp để hiển thị con số "Đang online: 150 người" trên header trang web mà không cần query vào DB đĩa cứng mỗi lần load trang.

## 3. Prisma (ORM) & MySQL (OLTP)

### Vai trò
*   Lưu trữ dữ liệu gốc (Single Source of Truth) về User và Organization.

### Quyết định thiết kế
*   Sử dụng Prisma để type-safe (an toàn kiểu dữ liệu) khi truy vấn metadata người dùng trước khi đẩy sang hệ thống Analytics.

## 4. Next.js API Routes (Backend Logic)

### Tại sao không dùng một service ETL riêng (như Airflow)?
*   **Tính đơn giản (Simplicity):** Với quy mô hiện tại, việc tích hợp logic ingestion trực tiếp vào code application (Node.js) giúp giảm độ phức tạp vận hành, dễ deploy (chỉ cần deploy 1 repo).
*   **Tận dụng code shared:** Có thể tái sử dụng các models, types và logic xác thực của ứng dụng chính.
*   *Lưu ý:* Khi dữ liệu lớn lên (TB scale), sẽ cần tách ra thành worker riêng hoặc dùng Kafka + Data Pipeline chuyên biệt.
