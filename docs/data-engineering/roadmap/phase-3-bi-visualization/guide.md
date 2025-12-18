# Hướng Dẫn Giai Đoạn 3: Business Intelligence & Visualization

## Mục tiêu
Dựng Dashboard để trực quan hóa dữ liệu đã làm sạch ở Phase 2. Công cụ sử dụng: **Metabase** (Open Source, dễ dùng).

---

## Bước 1: Setup Metabase với Docker

Tạo file `docker-compose.bi.yml` ở thư mục gốc của project:

```yaml
version: '3.9'
services:
  metabase:
    image: metabase/metabase:latest
    container_name: quenti_metabase
    ports:
      - "3000:3000"
    environment:
      MB_DB_FILE: /metabase-data/metabase.db
    volumes:
      - metabase_data:/metabase-data
    networks:
      - quenti_network

volumes:
  metabase_data:

networks:
  quenti_network:
    external: true # Kết nối với network của ClickHouse/MySQL hiện tại
```

Chạy lệnh: `docker-compose -f docker-compose.bi.yml up -d`
Truy cập: `http://localhost:3000`

---

## Bước 2: Kết nối Data Source

1.  Vào Metabase Admin -> Databases -> Add Database.
2.  Chọn **ClickHouse**. (Nếu chưa có driver, có thể cần cài plugin hoặc chọn MySQL nếu dùng MySQL Protocol của ClickHouse port 9004).
3.  Điền thông tin kết nối (Host: tên service clickhouse trong docker, Port: 8123, User/Pass).

---

## Bước 3: Tạo Biểu Đồ (Charts)

Dưới đây là các câu SQL bạn paste vào Metabase ("Native Query") để vẽ biểu đồ.

### 3.1. Daily Active Users (DAU)
*   **Loại biểu đồ:** Line Chart (hoặc Bar Chart).
*   **Ý nghĩa:** Sức khỏe của hệ thống theo ngày.

```sql
SELECT
    toDate(session_start_at) as day,
    count(DISTINCT userId) as active_users
FROM analytics.fact_study_sessions -- Bảng tạo ra từ dbt
WHERE session_start_at >= now() - INTERVAL 30 DAY
GROUP BY day
ORDER BY day ASC
```

### 3.2. Retention Rate (Tỷ lệ quay lại)
*   **Loại biểu đồ:** Table (hoặc Heatmap nếu Metabase hỗ trợ).
*   **Ý nghĩa:** User đăng ký ngày X thì ngày X+1, X+2 quay lại bao nhiêu %.

```sql
SELECT
    toStartOfWeek(u.joined_at) as cohort_week,
    dateDiff('week', u.joined_at, f.session_start_at) as weeks_since_join,
    count(DISTINCT f.userId) as returning_users
FROM analytics.dim_users u
JOIN analytics.fact_study_sessions f ON u.user_id = f.userId
WHERE u.joined_at >= now() - INTERVAL 3 MONTH
GROUP BY cohort_week, weeks_since_join
ORDER BY cohort_week, weeks_since_join
```

### 3.3. Hardest Study Sets (Bài học khó nhất)
*   **Loại biểu đồ:** Table (Top 10).
*   **Ý nghĩa:** Tìm ra bài học nào user sai nhiều nhất để cải thiện nội dung.

```sql
SELECT
    s.entityId as study_set_id, -- Cần join thêm bảng StudySet tên để lấy title
    sum(total_correct) as total_correct,
    sum(total_wrong) as total_wrong,
    round(sum(total_wrong) / (sum(total_correct) + sum(total_wrong)) * 100, 2) as error_rate_percent
FROM analytics.fact_study_sessions s
GROUP BY study_set_id
HAVING (sum(total_correct) + sum(total_wrong)) > 100 -- Chỉ lấy bài có > 100 lượt trả lời
ORDER BY error_rate_percent DESC
LIMIT 10
```

---

## Bước 4: Gom nhóm thành Dashboard
Tạo một Dashboard tên **"Quenti Learning Overview"**, kéo thả 3 biểu đồ trên vào, chỉnh kích thước cho đẹp mắt -> Lưu lại.
