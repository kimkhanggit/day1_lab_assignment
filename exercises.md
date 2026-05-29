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
> *Câu trả lời của bạn*
Khi giá trị temperature tăng từ 0.0 lên 1.5, các câu trả lời chuyển dần từ tính chính xác, nhất quán và rập khuôn sang tính sáng tạo, đa dạng nhưng khó đoán hơn. Ở mức 0.0, mô hình gần như đưa ra cùng một sự thật (ví dụ: Hang Sơn Đoòng lớn nhất thế giới) trong mỗi lần gọi, trong khi ở mức 1.5, văn phong trở nên bay bổng, nội dung mở rộng ra các chủ đề ngách và đôi khi xuất hiện các cấu trúc câu lủng củng hoặc thông tin sai lệch (hallucination).
**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
Đối với chatbot hỗ trợ khách hàng, tôi sẽ đặt temperature ở mức rất thấp, khoảng từ 0.0 đến 0.2. Trong dịch vụ khách hàng, tính chính xác, sự nhất quán và việc tuân thủ chặt chẽ các chính sách của công ty được ưu tiên hàng đầu, nên mức nhiệt độ thấp sẽ giúp ngăn chặn việc chatbot tự sáng tạo ra thông tin sai lệch hoặc hứa hẹn những chính sách không có thật với khách hàng.
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
Dựa trên mức giá mặc định cho Output Token (GPT-4o là 0.010 USD/1K token, GPT-4o-mini là 0.0006 USD/1K token), chi phí của GPT-4o đắt hơn GPT-4o-mini khoảng 16,7 lần (0.010 chia cho 0.0006). Với khối lượng công việc là 10.500.000 token mỗi ngày (10.000 người * 3 lần * 350 token), GPT-4o sẽ tiêu tốn khoảng 105 USD/ngày, trong khi GPT-4o-mini chỉ tốn khoảng 6,3 USD/ngày.
**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
GPT-4o rất xứng đáng khi cần xử lý các tác vụ phức tạp đòi hỏi khả năng suy luận logic sâu, lập trình hệ thống, phân tích dữ liệu chuyên sâu hoặc giải quyết các bài toán có nhiều bước. Ngược lại, GPT-4o-mini là lựa chọn tối ưu cho các tác vụ lặp đi lặp lại với khối lượng lớn như phân loại phản hồi khách hàng cơ bản, trích xuất thực thể từ đoạn văn ngắn hoặc tóm tắt tin tức, nơi mà tốc độ phản hồi và việc tiết kiệm chi phí quan trọng hơn là năng lực suy luận phức tạp.
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
Streaming đặc biệt quan trọng trong các ứng dụng tương tác thời gian thực như giao diện chatbot (ChatGPT, trợ lý ảo) vì nó giảm triệt để "thời gian chờ đợi nhận thức" (perceived latency) bằng cách hiển thị ngay lập tức các từ đầu tiên, giúp người dùng cảm thấy hệ thống phản hồi nhanh và giữ được sự chú ý của họ. Ngược lại, non-streaming (chờ nhận toàn bộ phản hồi một lần) lại phù hợp hơn đối với các tác vụ xử lý nền (background jobs) như phân tích hàng loạt dữ liệu, dịch thuật tài liệu tự động, hoặc trích xuất dữ liệu thô sang định dạng JSON để các API backend khác xử lý tiếp, vì ở các kịch bản này hệ thống chỉ cần kết quả cuối cùng hoàn chỉnh chứ không cần quan tâm đến hiệu ứng hiển thị từng chữ.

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
