# Hướng Dẫn Giai Đoạn 2: Data Warehouse & Dimensional Modeling (dbt)

## Mục tiêu
Biến đống dữ liệu lộn xộn (Raw Data) thành các bảng chuẩn chỉnh, dễ hiểu (Star Schema) bằng công cụ **dbt (data build tool)**.

---

## Bước 1: Cài đặt dbt

1.  **Tạo thư mục dbt:**
    ```bash
    mkdir -p packages/analytics/dbt
    cd packages/analytics/dbt
    ```

2.  **Cài đặt (Python):**
    Bạn cần cài `dbt-clickhouse`. Nên dùng Python Virtual Environment.
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    pip install dbt-clickhouse
    ```

3.  **Khởi tạo project:**
    ```bash
    dbt init quenti_dwh
    ```
    *   Điền thông tin kết nối tới ClickHouse (host, port 8123, user, password).

---

## Bước 2: Cấu trúc thư mục dbt

Trong `packages/analytics/dbt/quenti_dwh/models`:
*   `staging/`: Nơi làm sạch dữ liệu thô (đổi tên cột, xử lý null).
*   `marts/`: Nơi chứa các bảng Fact và Dimension cuối cùng.

---

## Bước 3: Viết Model SQL

### 3.1. Staging (Làm sạch)
Tạo file `models/staging/stg_study_events.sql`:

```sql
SELECT
    eventId,
    userId,
    sessionId,
    eventType,
    entityId,
    clientTimestamp as event_at
FROM {{ source('analytics', 'study_events') }}
WHERE userId IS NOT NULL -- Loại bỏ dữ liệu rác
```

### 3.2. Dimension: Dim Users
Chúng ta cần thông tin user để phân tích (ví dụ: User này là Giáo viên hay Học sinh).
*Lưu ý: Để đơn giản, ta giả sử đã mirror bảng User từ MySQL sang ClickHouse, hoặc dùng Table Function `mysql(...)` của ClickHouse để query trực tiếp.*

Tạo file `models/marts/dim_users.sql`:
```sql
-- Query trực tiếp MySQL từ ClickHouse (Federated Query)
SELECT
    id as user_id,
    type as user_type, -- Student/Teacher
    createdAt as joined_at,
    organizationId as org_id
FROM mysql('mysql_host:3306', 'quenti_db', 'User', 'user', 'password')
```

### 3.3. Fact: Fact Study Activity
Tổng hợp dữ liệu theo phiên học (Session).
Tạo file `models/marts/fact_study_sessions.sql`:

```sql
WITH events AS (
    SELECT * FROM {{ ref('stg_study_events') }}
)

SELECT
    sessionId,
    userId,
    MIN(event_at) as session_start_at,
    MAX(event_at) as session_end_at,
    dateDiff('second', MIN(event_at), MAX(event_at)) as duration_seconds,
    countIf(eventType = 'answer_correct') as total_correct,
    countIf(eventType = 'answer_incorrect') as total_wrong,
    countIf(eventType = 'flip_card') as total_flips
FROM events
GROUP BY sessionId, userId
```

---

## Bước 4: Chạy dbt

```bash
dbt run
```

Sau khi chạy xong, trong ClickHouse sẽ xuất hiện các bảng (hoặc view) mới: `fact_study_sessions`, `dim_users`.
Lúc này bạn có thể join dễ dàng:

```sql
-- Query: Tìm tổng số câu đúng của tất cả Giáo viên
SELECT sum(total_correct)
FROM fact_study_sessions f
JOIN dim_users u ON f.userId = u.user_id
WHERE u.user_type = 'Teacher'
```
