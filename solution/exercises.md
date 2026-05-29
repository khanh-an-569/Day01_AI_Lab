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
> Temperture càng cao thì câu trả lời sáng tạo và có thêm thông tin. Ngược lại, Temperature càng thấp thì câu trả lời sẽ tập trung vào vấn đề cốt lõi hơn, ít lan man.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature ở xung quanh mức 0.5. Ở mức này, tôi cảm thấy rằng thông tin trong câu trả lời được cung cấp ở mức vừa đủ khái quát cũng như là cảm thấy mình đang nói chuyện với 1 người hơn là 1 chatbot, có cảm giác tự nhiên hơn mà vẫn đảm bảo cuộc trò chuyện không bị lệch khỏi trọng tâm.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng số token trong 1 ngày: 350 x 3 x 10.000 = 15.000.000
 GPT-4o sẽ có input $2.50 và output $10 cho mỗi 1 triệu token
 => GPT-4o sẽ tốn $187.5
 GPT-4o-mini sẽ có input $0.15 và output $0.60 cho mỗi 1 triệu token
 => GPT-4o-mini sẽ tốn $11.25

 ==> GPT-4o sẽ đắt hơn GPT-4o-mini khoảng 16,67 lần, làm tròn là khoảng 16 - 17 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> 1. Trường hợp chi phí GPT-4o là xứng đáng:
- Tư vấn chuyên sâu như hỗ trợ pháp lý, phân tích tài liệu dài và có khả năng hiểu ngữ cảnh phức tạp và phản hồi tự nhiên hơn.

2. Trường hợp chi phí GPT-4o là lựa chọn tốt hơn:
- Các tác vụ đơn giản, lặp lại nhiều và cần tối ưu chi phí dựa trên lượng request lớn.
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Theo em, streaming quan trọng nhất trong các ứng dụng cần phản hồi theo thời gian thực như AI assistant, coding assistant hoặc voice assistant, đặc biệt là dịch thuật theo thời gian thực, vì người dùng cần thấy nội dung xuất hiện dần dần và ngay lập tức thay vì phải chờ toàn bộ câu trả lời hoàn thành. Non-streaming lại phù hợp hơn trong các tác vụ backend hoặc xử lý dữ liệu có cấu trúc như trả về kết quả JSON, phân loại dữ liệu hoặc function calling, nơi hệ thống cần nhận kết quả hoàn chỉnh và hợp lệ trước khi tiếp tục xử lý hoặc hiển thị cho người dùng.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
