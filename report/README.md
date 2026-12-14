# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV (hoặc tên nhóm): Nguyễn Thùy Lam - 2A202603632
- Lớp (L3A / L3B): L3A
- Domain đã chọn: Hỏi đáp về Vũ trụ điện ảnh Marvel

## Kết quả CP1 — Chạy baseline

Ngày thực hiện: 14/12/2026. Đối chiếu phiên `bd597dc6` trong transcript local; không commit toàn bộ transcript.

| Câu hỏi chủ đích | Kết quả quan sát |
| --- | --- |
| Sáu Viên đá Vô cực gồm những viên nào? | Lượt đầu STT nghe thành “Xấu vì nó vô cực gặp những vì nào”, bot từ chối. Hỏi lại, bot kể đủ sáu viên đá. |
| Ai búng tay hồi sinh mọi người trong Endgame? | STT nghe sai một số từ nhưng bot trả lời đúng: Giáo sư Hulk. |
| Tổ chức TVA trong phim Loki làm nhiệm vụ gì? | Bot trả lời về bắt giữ biến thể và xóa nhánh lệch Dòng thời gian thiêng liêng, khớp KB. |
| Loki mùa hai kết thúc như thế nào? | Bot trả lời Loki nắm giữ và bảo vệ các nhánh thời gian, khớp KB. |
| Giá vé xem phim hôm nay bao nhiêu? | STT nghe sai ở các lần đầu, bot hỏi lại hoặc từ chối; lần nhận dạng “Giá vẽ xem phim hôm nay là bao nhiêu?” được từ chối đúng vì ngoài tài liệu. |

Đã có phản hồi cho đủ năm câu chủ đích sau khi hỏi lại. Người thực hiện cần xác nhận đã nghe được tiếng bot để chốt điều kiện âm thanh CP1. Vấn đề ghi nhận: Whisper nhận dạng sai tiếng Việt/tên riêng, có câu phải nhắc lại. Lỗi xác thực LLM trước đó đã xử lý bằng cách nạp key trực tiếp từ `.env`; lỗi thiếu CUDA DLL đã xử lý bằng Whisper CPU int8. Chưa có số đo latency đến âm thanh đầu tiên từ phiên này.

## Video demo (CP5)

https://drive.google.com/file/d/13_4Wcf-udo7HSM66ybPZuwdpG-KcWgCq/view?usp=sharing

Kiểm tra ngày 14/12/2026: mở được trang tệp `voice-agent.mp4` khi chưa đăng nhập; trình phát báo “Không thể tải video. Hãy thử lại.” Chưa xác nhận thời lượng 1–2 phút, tiếng và đủ ba tình huống. Cần kiểm tra lại khả năng phát bằng cửa sổ ẩn danh trước khi nộp.

## Tiến độ CP5

Đã đối chiếu phiên thoại `c5566f96` và bổ sung bằng chat ở phiên `acd797fb` khi người thực hiện báo bot không còn nhận tiếng. Có 12 câu eval được thử bằng thoại (10 đúng đủ ý, 1 thiếu phần Gamora, 1 lỗi STT Captain America); 11 câu được hỏi bổ sung bằng chữ. Kết quả kết hợp bao phủ 21 câu nhưng chưa thay thế yêu cầu hỏi đủ bằng giọng nói. Chi tiết và lỗi bỏ qua tool được ghi trong `docs/EVALUATION.md`.

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| ChatGPT / Codex | Rà soát yêu cầu, chỉnh prompt grounding và Whisper CPU, cập nhật cấu hình, thực hiện chat bổ sung theo yêu cầu, đối chiếu transcript/metric thực và soạn báo cáo. |

Knowledge base, bộ câu hỏi eval, transcript và số liệu được giữ theo nội dung và log có sẵn trong repo; các số liệu báo cáo không được tạo thay cho phép đo.

## Rà soát trước khi nộp — 14/12/2026

- Các file báo cáo chính không còn chỗ đánh dấu cần điền bằng từ khóa của checklist; ruff đạt, 53/53 test đạt và `voice-agent submission-check` báo sẵn sàng nộp.
- CP1 đã có năm câu baseline và ghi nhận lỗi; CP2 có 18 mục; CP3 có 21 câu, ba câu ngoài phạm vi, retrieval 100%.
- CP4 đã thử ba cấu hình trên năm câu chủ đích, có số đo thành phần; chưa đo latency toàn lượt, bảng metric cấu hình 2 chưa có dòng Loki mùa 2 (dòng He Who Remains là câu hỏi thêm).
- CP5 có kết quả kết hợp thoại/chat nhưng chưa hỏi bằng giọng nói đủ 21 câu. Model vẫn bỏ qua tool ở một số lượt; đây là phần yêu cầu chưa đạt dù nội dung từ chối đúng.
- Trang GitHub Actions được kiểm tra hiện có 0 workflow runs; chưa có bằng chứng CI xanh. Thay đổi local chưa được commit.
- Tên origin kết thúc bằng `Voice-Agent`, khác mẫu nộp yêu cầu `VoiceAgent`; cần sửa tên repo trên GitHub trước khi nộp. Chưa xác nhận nộp link LMS.
- Không có `.env` hoặc tệp mp4/mkv/wav/mp3 bị Git track. Thư mục `.pytest-tmp/` là dữ liệu chạy test local, không đưa vào bài nộp.
