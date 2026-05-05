# AI VC Critique Log (Bản Ghi Chép Phản Biện Từ Sequoia VC)

## 1. THE 8-SECOND TEST (Test 8 giây đầu)
- **VC Critique:** *Câu đầu tiên ("đọc hơn 200 tấm phim... chưa tới 3 phút...") có đủ sức níu chân không?*
- **Đánh giá:** PASS. Mở đầu rất mạnh. Sử dụng con số "200 tấm/ngày" và "3 phút/ca" đập thẳng vào mắt nhà đầu tư sự quá tải tồi tệ của ngành y tế. Không vòng vo kể lể dài dòng.

## 2. THE INSIGHT TEST (Test sự thấu hiểu)
- **VC Critique:** *Đâu là Insight phản trực giác? Nó có thực sự khác biệt hay ai cũng nói?*
- **Đánh giá:** Insight "Bác sĩ không cần AI thông minh 99%, họ cần AI tích hợp mượt vào luồng công việc và biết học từ việc hiệu chỉnh (RAG)" là RẤT ĐẮT. Rất nhiều founder đến đây vỗ ngực khoe model chính xác 99.9% nhưng bác sĩ vẫn không dùng vì phải copy-paste khác màn hình. Insight này cho thấy founder cực kỳ hiểu hành vi người dùng (User behavior).

## 3. THE OPENAI THREAT (Mối đe dọa từ ông lớn)
- **VC Critique:** *Nếu OpenAI tung ra GPT-5 Vision đọc X-quang chuẩn như chuyên gia vào tuần tới, Moat (hào phòng thủ) của bạn là gì?*
- **Founder Defend (Chấp nhận & Trả lời):** Moat của chúng tôi KHÔNG nằm ở Foundation Model. GPT-5 có thể đọc bệnh giỏi, nhưng nó không biết *cách hành văn* báo cáo của Bệnh viện Bạch Mai khác Bệnh viện Vinmec thế nào. Moat của chúng tôi là "Proprietary Data" (Dữ liệu đặc hữu) được lưu trong Vector Database thông qua hệ thống RAG. Càng nhiều bác sĩ dùng và sửa lỗi, hệ thống càng bị "khóa chặt" (lock-in) vào thói quen của bệnh viện đó. OpenAI bán động cơ, chúng tôi bán chiếc xe được thiết kế riêng cho bác sĩ.

## 4. THE NUMBERS TEST (Test số liệu)
- **VC Critique:** *Số liệu traction có đáng tin không? Bạn sẽ bị vặn vẹo ở đâu?*
- **Đánh giá:** Hiện tại dự án đang ở MVP, chưa có số LTV/CAC. Mục tiêu "giảm 60% thời gian" là một KPI tốt để đặt ra cho vòng Seed. Tuy nhiên, VC sẽ đẩy bạn vào chân tường: *"Làm sao bạn đo được 60% này? Nếu AI nháp sai và bác sĩ phải xóa đi gõ lại từ đầu, thời gian có khi còn tăng lên gấp đôi!"* -> Cần chuẩn bị sẵn câu trả lời về UX (Ví dụ: Thiết kế giao diện chỉ cần click chọn/sửa từ khóa thay vì gõ lại toàn bộ).

## 5. THE WEAKEST LINE (Câu yếu nhất)
- **VC Quote:** *"Bọn em đã hoàn thiện MVP với trải nghiệm 'Zero-friction' chuẩn DICOM 3.0."*
- **VC Nhận xét:** Từ "Zero-friction" (không rào cản) nghe rất rỗng tuếch và sặc mùi marketing. Trong y tế B2B, không có gì là "không rào cản".
- **Gợi ý viết lại (Đã Accept & Sửa trong kịch bản):** *"Chúng tôi đã hoàn thiện hệ thống MVP đạt chuẩn DICOM 3.0, sẵn sàng để cắm thẳng vào hạ tầng HIS/PACS của các bệnh viện mà không bắt IT của họ phải đập đi xây lại hệ thống cũ."* -> Câu này thực tế, đánh đúng nỗi lo của giám đốc bệnh viện về rủi ro chuyển đổi (switching cost).