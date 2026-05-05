# Pitch Memo: Medical VLM Copilot

## 1. Vấn đề (The Problem)
Mỗi ngày, một bác sĩ chẩn đoán hình ảnh tại các bệnh viện tuyến đầu phải đọc trung bình 200 tấm phim X-quang. Điều này có nghĩa họ chỉ có vỏn vẹn 2-3 phút cho mỗi bệnh nhân. Sự mệt mỏi và quá tải khiến tỷ lệ sai sót tăng cao. Hiện tại, họ đang bị vắt kiệt sức lực bởi quy trình gõ báo cáo thủ công lặp đi lặp lại.

## 2. Insight Phản trực giác (The Insight)
Hầu hết các startup Y tế đều tiếp cận sai: Họ cố gắng tạo ra một "AI thông minh hơn bác sĩ" (chạy đua độ chính xác 99%). **Nhưng Insight của chúng tôi là: Bác sĩ không cần một AI thông thái, họ cần một thư ký AI biết học việc.** Bác sĩ không tin "hộp đen" AI, họ chỉ tin vào quy trình chuẩn của bệnh viện. Do đó, việc AI tích hợp mượt mà vào luồng làm việc (Workflow) và có khả năng học từ những lần sửa sai của bác sĩ quan trọng hơn model lõi.

## 3. Giải pháp (The Solution)
**Medical VLM Copilot** - Trợ lý AI tích hợp thẳng vào hệ thống PACS của bệnh viện.
- Khớp nối ảnh X-quang và tự động dự thảo báo cáo trong 5 giây.
- **Tính năng RAG cốt lõi:** Khi bác sĩ hiệu chỉnh báo cáo, hệ thống cơ sở tri thức (RAG) sẽ tự động lưu lại ca bệnh để AI "học" và điều chỉnh văn phong theo đúng chuẩn của từng bệnh viện.
- Trải nghiệm Human-in-the-loop: Tương tác hai chiều (hover text sáng vùng tổn thương) giúp bác sĩ kiểm chứng kết quả AI ngay lập tức.

## 4. Tại sao là bây giờ? (Why Now?)
Công nghệ Vision-Language Model (VLM) đa phương thức mới đạt độ chín muồi trong 6 tháng qua để xử lý đồng thời cả ảnh y tế và text phức tạp. Tuy nhiên, các bệnh viện tại VN vẫn đang dùng hệ thống PACS cũ kỹ thiếu tính năng AI tích hợp sâu.

## 5. Traction & Lợi thế cạnh tranh (Traction & Moat)
- **Status:** Đã hoàn thiện hệ thống MVP đạt chuẩn DICOM 3.0 với 5 phân hệ cốt lõi (Upload, Queue, Editor, Knowledge Base, Dashboard). Sẵn sàng cắm thẳng vào hạ tầng HIS/PACS hiện tại.
- **Moat (Hào phòng thủ):** Dữ liệu các ca bệnh đã được hiệu chỉnh bởi chính bác sĩ chuyên khoa (Corrected Cases Data) nằm trong Vector Database. Model OpenAI có thể ai cũng mua được, nhưng workflow và tập data nội bộ này là tài sản độc quyền.

## 6. Kế hoạch Gọi vốn (The Ask)
Kêu gọi **$500,000 vòng Seed** để:
- Triển khai Pilot thực tế với 10 bác sĩ chẩn đoán hình ảnh.
- Mục tiêu chứng minh metric lõi: Rút ngắn 60% thời gian xử lý một ca X-quang (từ 5 phút xuống còn 1.5 phút/ca).