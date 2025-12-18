# Hướng Dẫn Giai Đoạn 4: Nâng Cao (CDC & Data Science)

## Mục tiêu
Tự động hóa đồng bộ dữ liệu (CDC) và áp dụng thuật toán học máy đơn giản để gợi ý bài học.

---

## Phần 1: Change Data Capture (CDC) với Debezium

Ở Phase 2, ta dùng `mysql(...)` function của ClickHouse để query federated. Cách này chậm nếu dữ liệu lớn. Giải pháp chuyên nghiệp là CDC.

### Kiến trúc đề xuất
```mermaid
MySQL (Binlog) --> Debezium (Kafka Connect) --> Kafka --> ClickHouse (Kafka Engine)
```

Do setup Kafka khá phức tạp, bạn có thể dùng **MaterializedMySQL** engine của ClickHouse (giả lập Slave của MySQL).

### Thực hành (Đơn giản hóa)
Thay vì Debezium full-stack, ta dùng tính năng có sẵn của ClickHouse để sync bảng `User`:

```sql
-- Trong ClickHouse
CREATE DATABASE mysql_replica 
ENGINE = MaterializedMySQL('mysql_host:3306', 'quenti_db', 'user', 'password');
```

*   **Tác dụng:** ClickHouse sẽ tự động lắng nghe binlog của MySQL và cập nhật database `mysql_replica` gần như tức thì (Real-time).
*   **Sử dụng:** Trong dbt, thay vì query `mysql(...)`, bạn query `FROM mysql_replica.User`.

---

## Phần 2: Orchestration (Tự động hóa dbt)

Thay vì chạy tay `dbt run`, ta dùng **GitHub Actions** hoặc **Cron**.

**Ví dụ Crontab (Linux):**
```bash
# Chạy dbt run vào 2h sáng mỗi ngày
0 2 * * * cd /path/to/project/packages/analytics/dbt && /path/to/venv/bin/dbt run >> /var/log/dbt.log 2>&1
```

---

## Phần 3: Data Science - Thuật toán Spaced Repetition (SRS)

Mục tiêu: Tính toán xem user X nên ôn lại card Y vào ngày nào. Ta sẽ cài đặt thuật toán **SM-2** (SuperMemo 2) đơn giản bằng Python script.

### Logic thuật toán (Python)

Tạo file `packages/analytics/scripts/calculate_srs.py`:

```python
import pandas as pd
from clickhouse_driver import Client

client = Client('localhost')

def update_card_stability(card_history):
    # SM-2 Algorithm simplified
    # Input: Lịch sử đúng/sai của 1 card
    # Output: Next review date
    interval = 1
    easiness = 2.5
    repetitions = 0
    
    for review in card_history:
        quality = 5 if review['is_correct'] else 0
        
        if quality >= 3:
            if repetitions == 0:
                interval = 1
            elif repetitions == 1:
                interval = 6
            else:
                interval = interval * easiness
            
            repetitions += 1
            easiness = easiness + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
        else:
            repetitions = 0
            interval = 1
            
    return interval # Số ngày sau cần ôn lại

# 1. Lấy dữ liệu từ ClickHouse
data = client.query_dataframe("""
    SELECT userId, entityId, eventType, serverTimestamp 
    FROM analytics.study_events 
    WHERE eventType IN ('answer_correct', 'answer_incorrect')
    ORDER BY serverTimestamp ASC
""")

# 2. Xử lý (Group by user + card) ...
# 3. Ghi kết quả "Next Review" xuống Redis hoặc MySQL để App hiển thị
```

### Ứng dụng
Kết quả của script này sẽ đẩy một danh sách `(userId, cardId, nextReviewDate)` vào Redis.
Khi user vào App, Backend check Redis để hiển thị: "Bạn có 5 thẻ cần ôn tập hôm nay".
