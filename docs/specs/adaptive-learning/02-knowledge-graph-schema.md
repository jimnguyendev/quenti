# Thiết Kế Schema: Knowledge Graph & Item Bank

Dựa trên tài liệu `Relationships Guide.txt` và `Phân chia individuals Vocabulary x Grammar.txt`, đây là thiết kế Schema Prisma để triển khai.

## 1. Knowledge Graph Nodes
Chúng ta cần một bảng linh hoạt để chứa tất cả các loại node (Skill, Knowledge, Task Format).

```prisma
// packages/prisma/schema.prisma

enum NodeType {
  MACRO_SKILL  // e.g., IELTS Reading
  MICRO_SKILL  // e.g., Skimming for gist
  KNOWLEDGE    // e.g., Past Tense, Word Family: 'run'
  TASK_FORMAT  // e.g., True/False/Not Given
}

model KnowledgeNode {
  id          String    @id @default(cuid())
  code        String    @unique // e.g., MS.R.SKIM, LE.IE.AWL.S1
  name        String
  type        NodeType
  description String?   @db.Text
  
  // Metadata cho phân loại đa chiều (Multi-dimensional tags)
  // Chứa JSON: { "cefr": "B1", "frequency": "1K", "topic": ["Business"], "linguisticType": "Discourse" }
  metadata    Json?     

  // Self-relations cho Graph
  outgoingEdges KnowledgeEdge[] @relation("SourceNode")
  incomingEdges KnowledgeEdge[] @relation("TargetNode")

  // Relation tới câu hỏi/nội dung
  items       ItemKnowledge[]
  
  // Relation tới User Mastery
  userMastery UserMastery[]

  @@index([type])
  @@index([code])
}
```

## 2. Knowledge Graph Edges (Relationships)
Định nghĩa các mũi tên trong đồ thị.

```prisma
enum EdgeType {
  PART_OF     // Hierarchical
  REQUIRES    // Prerequisite (Hard link)
  SUPPORTS    // Helpful (Soft link)
  MEASURES    // Task Format -> Skill/Knowledge
  RELATED_TO  // Equivalent / Similar
  ENABLES     // Skill -> Task
}

model KnowledgeEdge {
  id          String    @id @default(cuid())
  sourceId    String
  targetId    String
  type        EdgeType
  weight      Float     @default(1.0) // Độ mạnh của mối quan hệ (dùng cho thuật toán gợi ý)

  source      KnowledgeNode @relation("SourceNode", fields: [sourceId], references: [id], onDelete: Cascade)
  target      KnowledgeNode @relation("TargetNode", fields: [targetId], references: [id], onDelete: Cascade)

  @@unique([sourceId, targetId, type]) // Tránh duplicate edge cùng loại
  @@index([sourceId])
  @@index([targetId])
}
```

## 3. Item Bank (Ngân hàng câu hỏi)
Mapping câu hỏi với Knowledge Graph (Q-Matrix).

```prisma
model Question {
  id            String    @id @default(cuid())
  content       String    @db.Text // Nội dung câu hỏi (hoặc JSON)
  type          String    // e.g., "multiple_choice", "fill_gap"
  
  // Mapping tới Knowledge Graph
  knowledgeMap  ItemKnowledge[]

  // ... các field khác
}

// Bảng trung gian để 1 câu hỏi có thể đo lường nhiều kiến thức
// Ví dụ: 1 câu Reading đo lường "Skimming" (Weight 0.8) và "Vocab: Business" (Weight 0.2)
model ItemKnowledge {
  questionId    String
  nodeId        String
  weight        Float     @default(1.0) // Mức độ đóng góp vào mastery

  question      Question      @relation(fields: [questionId], references: [id])
  node          KnowledgeNode @relation(fields: [nodeId], references: [id])

  @@id([questionId, nodeId])
}
```

## 4. User Mastery (Trạng thái người học)
Snapshot năng lực hiện tại của user.

```prisma
model UserMastery {
  id            String    @id @default(cuid())
  userId        String
  nodeId        String
  
  masteryLevel  Float     @default(0.0) // 0.0 to 1.0 (Probability of knowing)
  confidence    Float     @default(0.0) // Độ tin cậy của đánh giá này
  
  lastUpdated   DateTime  @default(now())
  
  user          User          @relation(fields: [userId], references: [id])
  node          KnowledgeNode @relation(fields: [nodeId], references: [id])

  @@unique([userId, nodeId])
  @@index([userId])
}
```
