# Logic Adaptive Engine: Knowledge Tracing & Routing

Đây là phần "não bộ" của hệ thống, xử lý dữ liệu từ Schema ở phần 02.

## 1. Knowledge Tracing (Đánh giá năng lực)
Sử dụng thuật toán **BKT (Bayesian Knowledge Tracing)** đơn giản hóa hoặc **Elo Rating** để cập nhật `masteryLevel`.

### Logic Update (Khi User trả lời 1 câu hỏi)
Giả sử User trả lời câu hỏi $Q$.
1.  **Lấy Q-Matrix:** Tìm xem $Q$ đo lường những Node nào ($N_1, N_2...$).
    *   Ví dụ: Câu hỏi điền từ "run" đo lường `KnowledgeNode: Vocabulary 'run'`.
2.  **Cập nhật Node đó:**
    *   Nếu đúng: Tăng Mastery $P(L)$ theo công thức Bayesian.
    *   Nếu sai: Giảm Mastery.
3.  **Lan truyền (Propagation - Quan trọng):**
    *   Nếu User master `Vocab: run` (Node con), có thể tăng nhẹ mastery cho `Topic: Daily Life` (Node cha - quan hệ `PART_OF`).
    *   Nếu User fail `Task: Matching Headings`, giảm mastery của `Skill: Skimming` (quan hệ `MEASURES`).

### Công thức BKT đơn giản (Pseudo-code)
```typescript
function updateMastery(currentMastery: number, isCorrect: boolean) {
  const p_guess = 0.2; // Xác suất đoán mò
  const p_slip = 0.1;  // Xác suất biết nhưng lỡ tay sai
  const p_learn = 0.1; // Xác suất học được sau 1 lần làm

  let p_posterior = 0;
  
  if (isCorrect) {
    const p_known_correct = currentMastery * (1 - p_slip);
    const p_unknown_correct = (1 - currentMastery) * p_guess;
    p_posterior = p_known_correct / (p_known_correct + p_unknown_correct);
  } else {
    const p_known_incorrect = currentMastery * p_slip;
    const p_unknown_incorrect = (1 - currentMastery) * (1 - p_guess);
    p_posterior = p_known_incorrect / (p_known_incorrect + p_unknown_incorrect);
  }

  // Next state prediction
  return p_posterior + (1 - p_posterior) * p_learn;
}
```

## 2. Routing Engine (Gợi ý bài học tiếp theo)
Thuật toán tìm đường trên đồ thị để trả lời: "Học gì tiếp theo?".

### Chiến lược: "Zone of Proximal Development" (Vùng phát triển gần nhất)
Chúng ta muốn gợi ý bài tập có độ khó vừa phải (Mastery user ~ 40-60%) hoặc kiến thức mới mà user *đủ điều kiện* học.

### Quy trình Query (Graph Traversal)
1.  **Input:** `Target Skill` (Ví dụ: IELTS Reading 7.0).
2.  **Check Prerequisites (Kiểm tra điều kiện):**
    *   Duyệt ngược quan hệ `REQUIRES`.
    *   Nếu Node A yêu cầu Node B, mà Mastery(B) < 0.7 -> **Dừng lại, Gợi ý học B trước.**
3.  **Check Weakness (Vá lỗ hổng):**
    *   Tìm các Node con (`PART_OF`) có Mastery thấp.
    *   Nếu Mastery(Skimming) thấp -> Gợi ý bài tập Skimming.
4.  **Ranking:**
    *   Sắp xếp các Candidate Nodes theo độ ưu tiên: `Weak Prerequisite` > `Current Topic Practice` > `New Topic`.

### Ví dụ luồng đi
User muốn luyện `IELTS Reading`.
1.  Hệ thống check `IELTS Reading`.
2.  Thấy `Task: Matching Headings` mastery thấp.
3.  Check `MEASURES`: `Matching Headings` đo lường `MicroSkill: Skimming`.
4.  Check `Skimming` mastery thấp.
5.  Check `REQUIRES`: `Skimming` không có prerequisite chưa đạt.
6.  **Kết luận:** Gợi ý bài học/bài tập về **Skimming**.
