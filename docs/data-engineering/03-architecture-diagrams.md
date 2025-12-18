# Kiến Trúc Hệ Thống & Diagrams

Tài liệu này mô tả luồng dữ liệu (Data Flow) và kiến trúc triển khai của module thống kê.

## 1. High-Level Architecture
Hệ thống tuân theo kiến trúc Lambda Architecture đơn giản hóa: lớp Speed Layer (Redis) cho dữ liệu tức thì và Batch/Serving Layer (ClickHouse) cho dữ liệu lịch sử.

```mermaid
graph TD
    User[User/Client] -->|Interaction| API[Next.js API / tRPC]
    
    subgraph "Operational Data (OLTP)"
        API -->|Read/Write| MySQL[(MySQL Database)]
        MySQL -.->|Update lastSeenAt| UserTable[User Table]
    end
    
    subgraph "Analytics Engine"
        Worker[Background Worker / Cron] -->|1. Query Active Users| MySQL
        Worker -->|2. Calculate Metrics| Worker
        
        Worker -->|3a. Update Realtime| Redis[(Redis Cache)]
        Worker -->|3b. Ingest History| CH[(ClickHouse OLAP)]
    end
    
    subgraph "Visualization"
        Dashboard[Frontend Dashboard] -->|Get Stats| API
        API -->|Fetch Total| Redis
        API -->|Query Time-series| CH
    end
```

## 2. Luồng xử lý dữ liệu (Data Processing Flow)

### A. Luồng thu thập (Ingestion Flow) - `collectOrganizationActivity`
Luồng này chịu trách nhiệm tính toán và lưu trữ dữ liệu thô.

1.  **Input:** `organizationId`.
2.  **Source MySQL:**
    *   Query: `SELECT type, lastSeenAt FROM User WHERE organizationId = ?`
    *   Filter logic: `lastSeenAt >= NOW() - 30 minutes`.
3.  **Processing (Node.js):**
    *   Tách mảng user thành 2 nhóm: `Student` và `Teacher`.
    *   Count số lượng mỗi nhóm.
4.  **Destination 1 (Redis):** `SET org:{id}:active-users = total_count`.
5.  **Destination 2 (ClickHouse):** `INSERT INTO OrganizationActivity VALUES (...)`.

### B. Luồng truy vấn báo cáo (Serving Flow) - `getOrganizationActivity`
Luồng này phục vụ việc vẽ biểu đồ trên UI.

1.  **Input:** `organizationId`, `period` (12h, 24h, 5d, 14d, 30d).
2.  **Logic Dynamic Query:**
    *   Dựa vào `period`, chọn hàm nhóm thời gian (`toStartOfTenMinutes`, `toStartOfHour`, `toStartOfInterval`) để giảm số lượng điểm dữ liệu trả về (Data Decimation).
    *   Sử dụng `ORDER BY time WITH FILL` để điền các khoảng thời gian trống (gap filling) bằng giá trị null hoặc nội suy, đảm bảo biểu đồ liền mạch.
3.  **Output:** JSON array chứa `time`, `activeStudents`, `activeTeachers`.

## 3. Deployment Diagram (Dự kiến)

```mermaid
graph LR
    Client[Browser] -- HTTPS --> LB[Load Balancer]
    LB --> App[Next.js App Container]
    
    subgraph "Data Persistence Layer"
        App -- TCP 3306 --> DB_Primary[(MySQL Primary)]
        App -- TCP 8123 (HTTP) --> CH_Cluster[(ClickHouse Node)]
        App -- TCP 6379 --> Redis_Cache[(Redis)]
    end
    
    subgraph "Background Services"
        Cron[Cron Jobs] --> App
    end
```
