# Kiến Trúc Hệ Thống Adaptive Learning

## 1. Tổng Quan
Hệ thống Adaptive Learning của Quenti đóng vai trò như một "gia sư ảo", liên tục đánh giá năng lực người học và đưa ra lộ trình tối ưu nhất. Hệ thống hoạt động dựa trên dữ liệu thời gian thực (Real-time data) từ các tương tác của người dùng.

## 2. Các Thành Phần Chính (Components)

### A. Core Ontology (Sơ đồ tri thức)
*   **Chức năng:** Lưu trữ bản đồ kiến thức (Knowledge Graph).
*   **Dữ liệu:** Macro-skills, Micro-skills, Grammar Points, Vocabulary, Task Formats và các mối quan hệ (REQUIRES, SUPPORTS...).
*   **Lưu trữ:** MySQL (Prisma) - Vì dữ liệu này có cấu trúc quan hệ chặt chẽ và ít thay đổi (Read-heavy).

### B. Learner Model (Mô hình người học)
*   **Chức năng:** Lưu trạng thái hiện tại của người học (Mastery Level) đối với từng node trong Knowledge Graph.
*   **Dữ liệu:** Probability of mastery (e.g., User A - "Past Tense": 85%).
*   **Lưu trữ:**
    *   **Current State:** Redis (để truy xuất cực nhanh khi routing) hoặc MySQL (UserMastery table).
    *   **History Logs:** ClickHouse (Lưu `StudyEvents` để tính toán lại model nếu cần).

### C. Routing Engine (Bộ điều hướng)
*   **Chức năng:** Quyết định "Next Best Action".
*   **Logic:**
    1.  Nhận kết quả làm bài vừa xong.
    2.  Cập nhật Learner Model (tăng/giảm mastery).
    3.  Quét Knowledge Graph tìm các node yếu (Weakness) hoặc node tiếp theo (Next step).
    4.  Query `Item Bank` để lấy bài tập phù hợp với node đó.

### D. Gamification Layer
*   **Chức năng:** Biến tiến độ học tập thành phần thưởng (Sprout growth, Cards).
*   **Cơ chế:** Nghe sự kiện từ Learner Model -> Trigger logic tặng quà/tiến hóa.

## 3. Luồng Dữ Liệu (Data Flow)

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant tRPC_Router
    participant Adaptive_Engine
    participant Database

    User->>Frontend: Submit Answer (Exercise)
    Frontend->>tRPC_Router: mutation submitAnswer()
    
    par Save Result
        tRPC_Router->>Database: Save Attempt (MySQL/ClickHouse)
    and Update Mastery
        tRPC_Router->>Adaptive_Engine: Update Knowledge Tracing
        Adaptive_Engine->>Database: Update UserMastery (MySQL)
        Adaptive_Engine->>Frontend: Return Mastery Delta (+%)
    end
    
    par Gamification Check
        tRPC_Router->>Adaptive_Engine: Check Sprout/Card Events
        Adaptive_Engine->>Database: Update Inventory/Sprout State
    end

    User->>Frontend: Request Next Lesson
    Frontend->>tRPC_Router: query getNextRecommendation()
    tRPC_Router->>Adaptive_Engine: Recommend based on Graph & Mastery
    Adaptive_Engine->>Database: Query Item Bank
    Database-->>Frontend: Return Next Question/Lesson
```
