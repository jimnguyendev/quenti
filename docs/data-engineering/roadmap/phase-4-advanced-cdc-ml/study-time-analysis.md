# Phân Tích & Đề Xuất Thời Gian Học Tập (Study Time Insights)

Tài liệu này hướng dẫn cách xây dựng tính năng "Smart Study Advisor" dựa trên dữ liệu lịch sử trong ClickHouse.

---

## 1. Bài toán 1: Tìm "Khung Giờ Vàng" (Golden Hour)

**Mục tiêu:** Gợi ý cho người dùng khung giờ mà họ có độ tập trung cao nhất.
**Giả định:** Độ tập trung cao = Tốc độ trả lời nhanh (Response Time thấp) VÀ Tỷ lệ đúng cao (Accuracy cao).

### Bước 1: Query Phân Tích (SQL)
Chúng ta sẽ tính điểm hiệu suất (Performance Score) cho từng giờ trong ngày (0-23h) của user.

```sql
-- Query chạy trên ClickHouse
SELECT
    toHour(serverTimestamp) as hour_of_day,
    count(*) as total_actions,
    
    -- Metrics thành phần
    countIf(eventType = 'answer_correct') / countIf(eventType IN ('answer_correct', 'answer_incorrect')) as accuracy_rate,
    avg(toUInt32(JSONExtractFloat(metadata, 'responseTime'))) as avg_response_time_ms,
    
    -- Công thức tính điểm Performance (0-100)
    -- Giả sử: Trọng số Accuracy (70%) + Tốc độ (30%)
    (accuracy_rate * 70) + ((10000 - avg_response_time_ms)/10000 * 30) as performance_score

FROM analytics.study_events
WHERE userId = {target_user_id}
  AND eventType IN ('answer_correct', 'answer_incorrect')
  AND serverTimestamp >= now() - INTERVAL 30 DAY -- Chỉ xét 30 ngày gần nhất
GROUP BY hour_of_day
HAVING total_actions > 50 -- Chỉ xét những giờ có đủ dữ liệu
ORDER BY performance_score DESC
LIMIT 1;
```

### Bước 2: Tạo Đề Xuất (Recommendation Logic)
*   **Input:** Kết quả query trên (Ví dụ: `hour_of_day = 20` (8 PM)).
*   **Output (Text):** "Dữ liệu cho thấy bạn minh mẫn nhất vào lúc **20:00 - 21:00**. Hãy đặt lịch học từ vựng vào giờ này để nhớ lâu hơn!"

---

## 2. Bài toán 2: Tìm "Điểm Rơi Tập Trung" (Focus Drop-off)

**Mục tiêu:** Gợi ý người dùng nên nghỉ ngơi sau bao nhiêu phút.
**Giả định:** Khi phiên học kéo dài, tỷ lệ lỗi (Error Rate) sẽ tăng dần. "Điểm rơi" là lúc tỷ lệ lỗi vượt quá mức trung bình của chính user đó.

### Bước 1: Query Phân Tích
Ta chia phiên học thành các bucket 5 phút (0-5p, 5-10p, 10-15p...) và tính tỷ lệ lỗi.

```sql
SELECT
    -- Chia thời gian thành các block 5 phút kể từ lúc bắt đầu session
    floor(dateDiff('minute', session_start, event_time) / 5) * 5 as minute_bucket,
    
    count(*) as total_answers,
    countIf(eventType = 'answer_incorrect') / total_answers as error_rate

FROM (
    -- Subquery: Join event với session start time
    SELECT 
        e.eventType, 
        e.serverTimestamp as event_time,
        s.session_start_at as session_start
    FROM analytics.study_events e
    JOIN analytics.fact_study_sessions s ON e.sessionId = s.sessionId
    WHERE e.userId = {target_user_id}
      AND e.eventType IN ('answer_correct', 'answer_incorrect')
)
GROUP BY minute_bucket
ORDER BY minute_bucket ASC
```

### Bước 2: Logic Phát Hiện (Detection)
Ví dụ kết quả trả về:
*   0-5 phút: Lỗi 10%
*   5-10 phút: Lỗi 12%
*   10-15 phút: Lỗi 11%
*   15-20 phút: Lỗi 13%
*   **20-25 phút: Lỗi 25% (Đột biến!)** -> Đây là điểm rơi.

**Output (Text):** "Sự tập trung của bạn thường giảm mạnh sau **20 phút**. Hãy thử phương pháp Pomodoro: Học 20 phút, nghỉ 5 phút."

---

## 3. Kiến Trúc Thực Thi (Implementation Plan)

Làm sao để đưa tính năng này vào App mà không query DB mỗi lần user load trang?

### Cách 1: Batch Processing (Định kỳ hàng đêm)
1.  **Job:** Viết script Python/Node.js chạy lúc 3h sáng (dùng `dbt` hoặc cron script).
2.  **Process:** Chạy 2 query trên cho tất cả Active Users.
3.  **Store:** Lưu kết quả vào Redis hoặc bảng MySQL `UserRecommendations`.
    *   Key: `rec:study_time:{userId}`
    *   Value: `{"best_hour": 20, "max_focus_min": 25}`
4.  **Display:** Khi user mở App, hiển thị thông báo "💡 Mẹo hôm nay: ..."

### Cách 2: On-demand (Khi user xem trang Thống kê)
1.  User vào trang `/profile/stats`.
2.  Frontend gọi API tRPC `analytics.getStudyInsights`.
3.  Backend query trực tiếp ClickHouse (vì ClickHouse rất nhanh, query này chỉ mất ~50ms).
4.  Trả về kết quả ngay lập tức.

**Khuyên dùng:** **Cách 2** cho giai đoạn đầu (dễ dev, ít infra). **Cách 1** khi user > 10.000.
