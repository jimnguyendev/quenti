# Gamification Mechanics: Little Sprout & Knowledge Cards

Hệ thống này nhằm mục đích giữ chân người dùng (Retention) bằng cách biến tiến độ học tập vô hình thành tài sản ảo hữu hình.

## 1. Database Schema (Prisma)

### A. Little Sprout (Thú cưng ảo)

```prisma
model Sprout {
  id            String    @id @default(cuid())
  userId        String    @unique // Mỗi user chỉ có 1 Sprout active
  
  name          String?   @default("Little Sprout")
  level         Int       @default(1) // Tương ứng với Band score (Level 1=4.0, Level 10=9.0)
  exp           Float     @default(0.0)
  
  // Trạng thái cảm xúc (dựa trên tần suất học)
  mood          String    @default("HAPPY") // HAPPY, NEUTRAL, TIRED, WILTED
  lastInteracted DateTime @default(now())   // Dùng để tính mood decay
  
  // Ngoại hình (Genetics - dựa trên thiên hướng học của user)
  // Ví dụ: User học nhiều Listening -> Sprout màu xanh dương
  dnaAttributes Json?     // { "listening_bias": 0.8, "reading_bias": 0.2 ... }
  
  user          User      @relation(fields: [userId], references: [id])
}
```

### B. Knowledge Cards (Thẻ bài sưu tầm)

```prisma
enum CardRarity {
  COMMON
  UNCOMMON
  RARE
  EPIC
  LEGENDARY
}

model CardDefinition {
  id            String    @id @default(cuid())
  name          String    // e.g., "The Tide Serpent"
  description   String
  imageUrl      String
  
  skillClass    String    // LISTENING, READING, WRITING...
  rarity        CardRarity
  
  // Điều kiện để drop (nếu có)
  requiredNodeId String?  // Phải master node này mới có cơ hội nhận card
  
  inventory     UserCard[]
}

model UserCard {
  id            String    @id @default(cuid())
  userId        String
  cardId        String
  acquiredAt    DateTime  @default(now())
  
  // Metadata cho card instance (nếu muốn làm card có chỉ số riêng sau này)
  quality       Float     @default(1.0) 

  user          User           @relation(fields: [userId], references: [id])
  definition    CardDefinition @relation(fields: [cardId], references: [id])

  @@index ([userId])
}
```

## 2. Game Mechanics Logic

### A. Sprout Growth (Nuôi cây)
*   **Cơ chế:** Mỗi khi hoàn thành 1 bài học (Study Session), Sprout nhận được `EXP`.
*   **Tính toán EXP:**
    $$EXP = BaseXP + (Accuracy \times 10) + StreakBonus$$
*   **Logic Mood (Cảm xúc):**
    *   Chạy cron job mỗi đêm.
    *   Nếu `lastInteracted` < 24h -> `HAPPY`.
    *   Nếu 24h - 48h -> `NEUTRAL`.
    *   Nếu > 72h -> `WILTED` (Cần user vào "tưới nước" - tức là làm bài tập để hồi phục).

### B. Card Drop System (Rơi thẻ)
Sử dụng cơ chế Gacha (May rủi có kiểm soát) để gây nghiện.

*   **Trigger:** Khi user đạt mastery > 80% cho một Topic/Skill cụ thể.
*   **Drop Rate:**
    *   Common: 60%
    *   Rare: 30%
    *   Epic: 9%
    *   Legendary: 1% (Chỉ rơi khi hoàn thành Milestone lớn, ví dụ: lên Band 6.5).
*   **Logic Code:**
    ```typescript
    async function checkCardDrop(userId: string, nodeId: string) {
       // 1. Check if node implies a specific card
       const cardDef = await db.cardDefinition.findFirst({ where: { requiredNodeId: nodeId }});
       
       if (cardDef) {
          // Deterministic drop (Thẻ cố định cho bài học này)
          await giveCard(userId, cardDef.id);
          return;
       }
       
       // 2. Random drop for generic progress
       const roll = Math.random();
       if (roll < 0.1) { // 10% chance per lesson
          const randomCard = await pickRandomCardByRarity();
          await giveCard(userId, randomCard.id);
       }
    }
    ```

## 3. UI Integration (Frontend)
*   **Dashboard:** Hiển thị Sprout ở góc màn hình, thay đổi animation theo `mood`.
*   **Collection Screen:** Trang Album hiển thị các Card đã thu thập (dạng lưới). Các card chưa có bị làm mờ (Silhouette) để kích thích tò mò.

```