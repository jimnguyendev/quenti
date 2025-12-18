# Phân Tích Hệ Thống Analytics: edX vs. Quenti

Tài liệu này so sánh phương pháp tiếp cận Data Analytics của **edX** (nền tảng MOOC hàng đầu thế giới) và **Quenti** (dự án Flashcard/Spaced Repetition của chúng ta).

Mục tiêu: Học hỏi các best-practice từ edX nhưng tùy biến lại cho phù hợp với mô hình học tập cá nhân hóa của Quenti.

---

## 1. Phân Tích edX Data Analytics API

Dựa trên [tài liệu kỹ thuật của edX](https://edx.readthedocs.io/projects/edx-data-analytics-api/en/latest/endpoints.html), hệ thống của họ được thiết kế xoay quanh **Khóa học (Course)** và **Giảng viên (Instructor)**.

### Các Metric cốt lõi
1.  **Enrollment Analytics (Ghi danh):**
    *   Thống kê nhân khẩu học: Độ tuổi, giới tính, trình độ học vấn.
    *   Địa lý: Quốc gia của học viên.
    *   *Mục đích:* Giúp trường đại học hiểu "Ai đang học khóa này?".
2.  **Engagement Analytics (Tương tác):**
    *   **Weekly Activity:** Số lượng user active theo tuần.
    *   **Video Engagement:** User xem đến phút thứ mấy thì tắt? (Drop-off rate).
    *   *Mục đích:* Phát hiện nội dung bài giảng nào chán hoặc quá khó.
3.  **Performance Analytics (Hiệu suất):**
    *   **Grade Distribution:** Biểu đồ phân phối điểm số (Bao nhiêu % điểm A, bao nhiêu % trượt).
    *   **Problem Stats:** Tỷ lệ trả lời đúng cho từng câu hỏi trắc nghiệm.

### Đặc điểm kiến trúc
*   **Batch Processing:** Dữ liệu thường được cập nhật theo **Tuần (Weekly)** hoặc **Ngày**. Không phải Real-time.
*   **Aggregated Data:** API trả về dữ liệu đã được cộng gộp (Pre-calculated), ví dụ: "Tuần này có 500 người xem video", chứ không trả về log từng click của từng user.
*   **Kiến trúc ngầm định:** Thường sử dụng Data Pipeline lớn (Hadoop/Hive/Vertica) để chạy job tổng hợp hàng đêm.

---

## 2. So Sánh Với Quenti (Chiến Lược Đề Xuất)

Sự khác biệt lớn nhất: **edX phục vụ Quản lý (B2B/School), Quenti phục vụ Người học (B2C/User).**

| Tiêu chí | edX Analytics | Quenti Analytics (Target) |
| :--- | :--- | :--- |
| **Đối tượng sử dụng** | Giảng viên, Admin trường học. | Học sinh (User), sau đó mới đến Giáo viên. |
| **Góc nhìn dữ liệu** | **Course-Centric:** Khóa học này tốt không? | **User-Centric:** Tôi học có giỏi lên không? |
| **Độ trễ (Latency)** | **High Latency (Weekly/Daily):** Chấp nhận độ trễ để xử lý lượng data khổng lồ. | **Real-time / Near Real-time:** User vừa học xong phải thấy biểu đồ cập nhật ngay. |
| **Độ chi tiết** | **Aggregated:** Tổng quan xu hướng đám đông. | **Granular:** Chi tiết từng lần lật thẻ (flashcard flip). |
| **Hành động (Action)** | Giảng viên sửa lại nội dung bài giảng. | Hệ thống gợi ý bài học tiếp theo (Recommendation). |

---

## 3. Những Điểm Quenti Có Thể Học Hỏi Từ edX

Dù mô hình khác nhau, nhưng edX có những metrics rất hay mà Quenti nên áp dụng cho tính năng **Classroom (Lớp học)** dành cho giáo viên:

### A. Problem Response Distribution (Phân phối đáp án)
*   **edX:** Cho biết câu hỏi trắc nghiệm nào có tỷ lệ sai cao nhất và *user thường chọn sai đáp án nào*.
*   **Áp dụng cho Quenti:**
    *   Trong chế độ Lớp học, giáo viên có thể xem: "Thẻ từ vựng nào cả lớp hay quên nhất?".
    *   *Query gợi ý:*
        ```sql
        SELECT entityId, countIf(eventType='answer_incorrect') / count(*) as fail_rate 
        FROM analytics.study_events 
        WHERE classId = '...' 
        GROUP BY entityId 
        ORDER BY fail_rate DESC
        ```

### B. Video Engagement (Nếu Quenti có video)
*   **edX:** Timeline xem video.
*   **Áp dụng cho Quenti:** Timeline học tập (Session Timeline). User thường tập trung ở 5 phút đầu và lơ là ở phút thứ 15 (như đã phân tích ở bài Metric trước).

### C. Enrollment Funnel (Phễu chuyển đổi)
*   **edX:** Xem -> Đăng ký -> Học bài đầu -> Hoàn thành.
*   **Áp dụng cho Quenti:**
    *   Xem bộ thẻ (View Set) -> Bấm "Study" -> Hoàn thành Round 1 -> Mastery (Thuộc hết).
    *   Giúp tác giả bộ thẻ biết nội dung của mình có hấp dẫn không.

---

## 4. Kiến Trúc Data Của Quenti (Cải tiến so với edX cũ)

Do edX ra đời sớm (thời Big Data đời đầu), họ dùng Batch Processing. Quenti ra đời sau, nên dùng **Modern Data Stack**:

1.  **ClickHouse thay vì Hadoop:** Cho phép query Real-time trên hàng tỷ dòng sự kiện mà không cần đợi batch job qua đêm.
2.  **Columnar Storage:** Giúp việc tính toán các chỉ số Aggregate (như edX làm) cực nhanh ngay lúc query (On-the-fly), không cần Pre-calculate quá nhiều bảng.

## 5. Kết Luận
*   Không copy y nguyên edX vì mục đích khác nhau.
*   Học tập các metrics về **Đánh giá nội dung (Content Quality)** của edX để phục vụ cho Giáo viên trên Quenti.
*   Giữ vững thế mạnh **Real-time Personalization** của Quenti, điều mà các hệ thống LMS cũ như edX khó làm được do cồng kềnh.
