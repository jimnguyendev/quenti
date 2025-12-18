# Phân Tích Chỉ Số Hiệu Quả Học Tập & Kiểm Soát Chất Lượng Dữ Liệu

Tài liệu này đi sâu vào kỹ thuật (Technical Deep Dive) của hai metrics phức tạp: **Peak Performance Hour** (Giờ vàng) và **Optimal Session Length** (Độ bền tập trung).

Đây không chỉ là các câu query SQL, mà là một quy trình Data Science nhỏ: `Data Cleaning` -> `Feature Engineering` -> `Aggregation`.

---

## 1. Metric: Peak Performance Hour (Giờ Vàng)

### Định nghĩa
Là khung giờ trong ngày (0h-23h) mà người dùng đạt trạng thái "Flow" tốt nhất. Trạng thái này được định nghĩa là tổ hợp của:
1.  **Độ chính xác cao (High Accuracy):** Trả lời đúng nhiều.
2.  **Tốc độ phản hồi nhanh (Fast Recall):** Nhớ ra đáp án ngay lập tức, không phải suy nghĩ lâu.

### Công thức tính (Scoring)
Vì `Accuracy` (đơn vị %) và `Response Time` (đơn vị ms) khác nhau về thang đo, ta cần chuẩn hóa (Normalize):

$$ 
Score_h = (W_1 \times Accuracy_h) + (W_2 \times SpeedScore_h) 
$$ 

Trong đó:
*   $W_1 = 0.7$ (Trọng số chính xác).
*   $W_2 = 0.3$ (Trọng số tốc độ).
*   $Accuracy_h = \frac{CorrectAnswers}{TotalAnswers}$
*   $SpeedScore_h = \text{min}(1, \frac{\text{TargetTime}}{\text{MedianResponseTime}})$ 
    *   *Ví dụ:* Target là 2000ms. Nếu User trả lời trung bình 1500ms -> Score = 1 (tối đa). Nếu 4000ms -> Score = 0.5.

### Data Quality Issues & Solutions

| Vấn đề (Data Issue) | Hiện tượng | Cách xử lý (DQ Rule) |
| :--- | :--- | :--- |
| **Idle Time (Treo máy)** | User mở thẻ, đi ăn cơm 30p sau quay lại bấm trả lời. `responseTime` = 1,800,000ms. | **Outlier Cap:** Loại bỏ hoặc gán trần (cap) cho mọi event có `responseTime > 60s`. |
| **Spamming (Bấm bừa)** | User bấm liên tục để qua bài. `responseTime` < 300ms. | **Filters:** Loại bỏ mọi event có `responseTime < 500ms`. |
| **Data Sparsity (Thiếu dữ liệu)** | User chỉ học vào 8h tối, các giờ khác không có dữ liệu -> Không thể so sánh. | **Minimum Threshold:** Chỉ tính điểm cho giờ nào có `> 20 events`. Nếu user chưa đủ dữ liệu rải rác trong ngày, không đưa ra đề xuất. |

### Implementation (ClickHouse)

```sql
SELECT
    toHour(serverTimestamp) as hour_of_day,
    
    -- 1. Tính Accuracy
    countIf(eventType = 'answer_correct') / count(*) as accuracy,
    
    -- 2. Tính Median Response Time (Dùng quantile để loại bỏ nhiễu tốt hơn Average)
    quantile(0.5)(
        CASE 
            WHEN JSONExtractInt(metadata, 'responseTime') > 60000 THEN 60000 -- Cap at 60s
            ELSE JSONExtractInt(metadata, 'responseTime')
        END
    ) as median_resp_time,
    
    -- 3. Tính Score tổng hợp
    (accuracy * 0.7) + 
    (if(median_resp_time < 500, 0, least(1, 3000 / median_resp_time)) * 0.3) as performance_score

FROM analytics.study_events
WHERE userId = {user_id}
  AND eventType IN ('answer_correct', 'answer_incorrect')
  AND JSONExtractInt(metadata, 'responseTime') > 500 -- Filter spam
GROUP BY hour_of_day
HAVING count(*) > 20 -- Minimum sample size
ORDER BY performance_score DESC
```

---

## 2. Metric: Optimal Session Length (Độ Bền Tập Trung)

### Định nghĩa
Là khoảng thời gian `T` (phút) kể từ khi bắt đầu phiên học, mà tại đó hiệu suất của người dùng bắt đầu giảm xuống dưới mức trung bình của chính họ (Baseline).

### Logic xác định Session (Sessionization)
ClickHouse không tự biết "Session" là gì. Ta cần định nghĩa:
*   **Session Start:** Một event xảy ra sau khi user im lặng (inactive) quá 30 phút.
*   **Session ID:** Trong thực tế, nên sinh `sessionId` từ Frontend hoặc Backend ngay khi user bắt đầu học và gửi kèm event. Nếu không, phải dùng SQL `neighbor` function khá phức tạp. *Giả định hệ thống đã gửi `sessionId`.*

### Data Quality Issues & Solutions

| Vấn đề (Data Issue) | Hiện tượng | Cách xử lý (DQ Rule) |
| :--- | :--- | :--- |
| **Broken Session** | User đang học, rớt mạng, reload trang -> Tạo ra session mới ngắn ngủn. | **Session Merging:** Nếu 2 session cách nhau < 5 phút, coi là 1. (Xử lý ở tầng ETL/dbt). |
| **Short Session** | User vào học thử 1-2 phút rồi thoát. | **Filter:** Chỉ phân tích các session kéo dài `> 10 phút`. |
| **Mixed Content** | Học từ vựng (dễ, nhanh) lẫn với học ngữ pháp (khó, chậm) trong cùng 1 session làm nhiễu dữ liệu. | **Segmentation:** Phân tích riêng theo loại bài học (`cardType`) nếu có thể. |

### Implementation (ClickHouse)

Tìm điểm gãy (The Breaking Point):

```sql
WITH session_stats AS (
    SELECT
        sessionId,
        min(serverTimestamp) as start_time
    FROM analytics.study_events
    WHERE userId = {user_id}
    GROUP BY sessionId
)

SELECT
    -- Nhóm thành các bucket 5 phút: 0-5, 5-10, 10-15...
    floor(dateDiff('minute', s.start_time, e.serverTimestamp) / 5) * 5 as minute_bucket,
    
    -- Tỷ lệ lỗi tại bucket này
    countIf(e.eventType = 'answer_incorrect') / count(*) as error_rate,
    
    count(*) as sample_size

FROM analytics.study_events e
JOIN session_stats s ON e.sessionId = s.sessionId
WHERE e.userId = {user_id}
  AND e.eventType IN ('answer_correct', 'answer_incorrect')
GROUP BY minute_bucket
HAVING sample_size > 50 -- Cần đủ dữ liệu để kết luận
ORDER BY minute_bucket ASC
```

**Cách đọc kết quả:**
Nếu `error_rate` của user trung bình là 10%.
*   0-5p: 8%
*   5-10p: 9%
*   10-15p: 11%
*   **15-20p: 18%** -> Điểm gãy là phút thứ 15.
=> **Recommendation:** "Bạn nên nghỉ giải lao ngắn sau mỗi 15 phút học."

---

## 3. Checklist Đảm Bảo Chất Lượng Dữ Liệu (DQ Checklist)

Để 2 metrics trên đáng tin cậy, hệ thống pipeline cần vượt qua các bài test sau (có thể cài đặt trong `dbt test`):

1.  **Schema Validation:** Trường `responseTime` trong JSON metadata bắt buộc phải là số nguyên dương (`UInt`).
2.  **Referential Integrity:** `sessionId` trong bảng events phải khớp với một session hợp lệ (không mồ côi).
3.  **Volume Check:** Nếu một user sinh ra > 1000 events trong 1 phút -> Đánh dấu là Bot/Spam -> Loại bỏ khỏi tập phân tích.
4.  **Time Consistency:** `clientTimestamp` (thời gian ở máy user) không được lệch quá 10 phút so với `serverTimestamp`. Nếu lệch quá nhiều -> User chỉnh giờ máy tính -> Dữ liệu giờ học không còn chính xác -> Loại bỏ.

## 4. Kết luận
*   Dữ liệu thô (Raw Data) rất nhiễu.
*   Chìa khóa của Analytics chính xác nằm ở **Filter (Lọc rác)** và **Threshold (Ngưỡng tối thiểu)**.
*   Đừng bao giờ tin tưởng `Average` (Trung bình cộng) đối với dữ liệu hành vi con người (thời gian), hãy luôn dùng `Median` (Trung vị) hoặc `Percentile`.
