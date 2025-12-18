# Thiết Kế Tính Năng: Phân Tích Khung Giờ Học Vàng

## 1. Mục tiêu
Giúp người dùng biết được thời điểm nào trong ngày họ học tập có năng suất cao nhất, từ đó tối ưu hóa lộ trình học.

## 2. Các chỉ số đo lường (Metrics)
*   **Quantity (Lượng):** Số lượng câu hỏi hoàn thành trong mỗi khung giờ.
*   **Quality (Chất):** Tỷ lệ chính xác (Accuracy).
*   **Sharpness (Độ minh mẫn):** Thời gian phản hồi trung vị (Median Response Time).

## 3. SQL Engine (ClickHouse)
Team Data chịu trách nhiệm cung cấp query trả về khung giờ tối ưu. 

```sql
-- Tìm khung giờ vàng dựa trên dữ liệu 30 ngày
SELECT 
    toHour(timestamp) AS hour,
    avg(isCorrect) AS accuracy,
    quantile(0.5)(responseTimeMs) AS speed,
    count(*) AS volume,
    -- Score: Ưu tiên Accuracy, sau đó là Speed. Volume dùng làm trọng số tin cậy.
    (accuracy * 0.8 + (1 - speed/10000) * 0.2) AS performance_index
FROM analytics.fact_study_attempts
WHERE userId = {userId}
GROUP BY hour
HAVING volume > 30 
ORDER BY performance_index DESC
LIMIT 3;
```

## 4. Logic Đề Xuất (Heuristic)
Dựa vào `hour` trả về, hệ thống sẽ ánh xạ sang các thông điệp:

| Khung giờ | Phân loại | Thông điệp gợi ý |
| :--- | :--- | :--- |
| 04:00 - 08:00 | Early Bird | "Chào buổi sáng! Bạn học tốt nhất khi thế giới còn đang ngủ." |
| 09:00 - 11:00 | Focus Master | "Sáng nay bạn rất tập trung, hãy giải quyết các bài tập khó ngay!" |
| 14:00 - 16:00 | Afternoon Warrior | "Vượt qua cơn buồn ngủ chiều, bạn đang làm rất tốt!" |
| 20:00 - 23:00 | Night Owl | "Yên tĩnh ban đêm giúp bạn bứt phá. Đừng quên nghỉ ngơi nhé!" |

## 5. Triển Khai Sản Phẩm
1.  **Backend:** Tạo job chạy hàng tuần để tính sẵn (pre-calculate) khung giờ vàng và lưu vào MySQL `UserMetadata` hoặc Redis.
2.  **Frontend:** Hiển thị trên Dashboard dưới dạng "Insight Widget".
3.  **Notification:** Gửi push notification vào đúng khung giờ đó: "Đã đến giờ vàng của bạn rồi, vào học 10 phút nhé!"
