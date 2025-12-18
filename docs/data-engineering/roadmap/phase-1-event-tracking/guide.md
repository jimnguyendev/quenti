# Hướng Dẫn Giai Đoạn 1: Event Tracking & Raw Data

## Mục tiêu
Thiết lập đường ống dữ liệu (pipeline) đầu tiên: Từ hành động của người dùng trên UI -> API -> ClickHouse Table.

---

## Bước 1: Thiết kế bảng Raw Events trong ClickHouse

Chúng ta cần một bảng để chứa "mọi thứ" (Log everything). Bảng này cần ghi cực nhanh.

**SQL Command (Chạy trong ClickHouse Client):**

```sql
CREATE DATABASE IF NOT EXISTS analytics;

-- Bảng chính lưu sự kiện học tập
CREATE TABLE analytics.study_events (
    eventId UUID DEFAULT generateUUIDv4(),
    userId String,
    sessionId String, -- Để group các hành động trong 1 phiên học
    eventType Enum8(
        'view_card' = 1, 
        'flip_card' = 2, 
        'answer_correct' = 3, 
        'answer_incorrect' = 4,
        'finish_round' = 5
    ),
    entityId String, -- ID của Card hoặc StudySet
    metadata String, -- JSON lưu thêm info (ví dụ: browser, duration, score)
    clientTimestamp DateTime, -- Thời gian từ phía client gửi lên
    serverTimestamp DateTime DEFAULT now() -- Thời gian server nhận được
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(serverTimestamp) -- Chia nhỏ dữ liệu theo tháng để dễ quản lý
ORDER BY (userId, serverTimestamp) -- Sắp xếp để query theo user nhanh nhất
TTL serverTimestamp + INTERVAL 1 YEAR; -- Tự xóa sau 1 năm (tùy chọn)
```

---

## Bước 2: Backend API (Ingestion)

Bạn cần tạo một tRPC procedure để Frontend gọi.
File gợi ý: `packages/trpc/routers/analytics.ts` (Tạo mới nếu chưa có).

```typescript
import { z } from "zod";
import { router, protectedProcedure } from "../trpc";
import { clickhouse } from "@quenti/analytics/clickhouse"; // Import client clickhouse có sẵn

export const analyticsRouter = router({
  track: protectedProcedure
    .input(
      z.object({
        sessionId: z.string(),
        eventType: z.enum(['view_card', 'flip_card', 'answer_correct', 'answer_incorrect', 'finish_round']),
        entityId: z.string(),
        metadata: z.record(z.any()).optional(), // JSON object
        clientTimestamp: z.date(),
      })
    )
    .mutation(async ({ ctx, input }) => {
      // Best Practice: Đừng await cái này nếu không cần thiết, hoặc dùng queue (Redis)
      // Nhưng để đơn giản lúc đầu, ta insert thẳng.
      
      const { userId } = ctx.session.user; // Lấy userId từ session login

      if (clickhouse) {
        await clickhouse.insert({
          table: 'analytics.study_events',
          values: [{
            userId: userId,
            sessionId: input.sessionId,
            eventType: input.eventType,
            entityId: input.entityId,
            metadata: JSON.stringify(input.metadata || {}),
            clientTimestamp: input.clientTimestamp,
            // serverTimestamp tự sinh
          }],
          format: 'JSONEachRow',
        });
      }
      
      return { success: true };
    }),
});
```

---

## Bước 3: Frontend Integration

Tại component `Flashcard` (ví dụ `packages/components/display.tsx` hoặc nơi logic học diễn ra).

```typescript
// Pseudo-code React Hook
const trpc = trpc.useContext();
const { mutate: trackEvent } = trpc.analytics.track.useMutation();

const handleFlip = () => {
    setIsFlipped(true);
    
    trackEvent({
        sessionId: currentSessionId,
        eventType: 'flip_card',
        entityId: card.id,
        clientTimestamp: new Date(),
        metadata: { 
            cardType: 'vocabulary',
            device: 'desktop'
        }
    });
};
```

## Kiểm tra kết quả
Sau khi code xong, chạy app, học thử vài thẻ, rồi vào ClickHouse query:
```sql
SELECT * FROM analytics.study_events ORDER BY serverTimestamp DESC LIMIT 10;
```
Nếu thấy dữ liệu hiện ra -> **Hoàn thành Phase 1.**
