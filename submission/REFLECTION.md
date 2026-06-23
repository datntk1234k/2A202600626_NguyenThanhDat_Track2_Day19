# Reflection — Lab 19

**Tên:** Nguyễn Thành Đạt
**Cohort:** AI20K Cohort 2
**Path đã chạy:** lite

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Trên golden set 50 queries: **keyword (BM25)** thắng ở `exact` queries vì các từ kỹ thuật xuất hiện verbatim trong corpus — BM25 cho điểm cao khi term overlap lớn. **Semantic (vector)** thắng ở `paraphrase` queries vì embedding nắm bắt ý nghĩa dù không có từ chung. **Hybrid (RRF)** thắng ở `mixed` queries vì kết hợp được tín hiệu từ cả hai retriever, robust hơn khi query vừa có exact term vừa có paraphrase.

Không nên dùng hybrid khi: (1) corpus rất nhỏ (<1000 docs) — BM25 đã đủ tốt, chi phí embed không đáng; (2) query luôn là tra cứu exact ID hoặc code snippet — keyword precision cao hơn; (3) embedding model không hỗ trợ tốt ngôn ngữ của corpus (như `bge-small-en` trên tiếng Việt thuần) — thêm vector noise thay vì signal.

---

## Điều ngạc nhiên nhất khi làm lab này

Model `BAAI/bge-small-en-v1.5` được train trên tiếng Anh nhưng vẫn cluster được các doc tiếng Việt theo topic một cách hợp lý — tuy nhiên với paraphrase query thuần Việt thì semantic recall giảm rõ rệt so với `bge-m3` multilingual, cho thấy việc chọn embedding model có tác động lớn hơn tôi nghĩ so với việc chọn thuật toán fusion.

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: _<tên đồng đội nếu có>_
