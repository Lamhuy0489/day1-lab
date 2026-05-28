# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, câu trả lời trở nên đa dạng, sáng tạo và ít đoán trước được hơn. Tuy nhiên, ở các giá trị rất cao (như 1.5), câu văn có thể trở nên lan man, thiếu tự nhiên, thậm chí mất đi tính mạch lạc hoặc sinh ra thông tin không chính xác (hallucination).

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Nên đặt ở mức thấp (từ `0.0` đến `0.3`). Vì chatbot hỗ trợ khách hàng cần tính chính xác, nhất quán và tuân thủ đúng chính sách của công ty, không được phép "sáng tạo" hay bịa đặt thông tin gây hiểu lầm cho khách hàng.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Mức giá đầu ra (output) của GPT-4o là $0.010/1K tokens, trong khi GPT-4o-mini là $0.0006/1K tokens. Do đó, GPT-4o đắt hơn GPT-4o-mini khoảng **16.67 lần** ($0.010 / $0.0006).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> - **GPT-4o xứng đáng khi:** Xử lý các tác vụ suy luận logic phức tạp, lập trình (code), phân tích văn bản chuyên sâu hoặc xử lý đa phương tiện (ảnh/âm thanh) có độ khó cao.
> - **GPT-4o-mini tốt hơn khi:** Xử lý các tác vụ đơn giản, lặp đi lặp lại khối lượng lớn như phân loại văn bản, tóm tắt nội dung ngắn, trích xuất dữ liệu, hoặc các chatbot hỏi đáp thông thường nơi tối ưu chi phí và tốc độ là ưu tiên hàng đầu.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các ứng dụng tương tác trực tiếp với người dùng (như chatbot giao diện web/terminal), giúp giảm thời gian chờ đợi (Time to First Token) bằng cách hiển thị từng chữ ngay lập tức, tạo cảm giác mượt mà và tự nhiên. Ngược lại, non-streaming lại phù hợp hơn trong các tác vụ ngầm (background jobs) hoặc xử lý dữ liệu cấu trúc (như trả về chuỗi JSON để hệ thống tự động parse), nơi máy chủ cần nhận trọn vẹn và xác thực toàn bộ dữ liệu trước khi chuyển sang bước tiếp theo, tránh việc hiển thị dữ liệu chưa hoàn chỉnh làm lỗi hệ thống.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
