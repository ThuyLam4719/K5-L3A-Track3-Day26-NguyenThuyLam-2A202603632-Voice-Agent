# Voice Agent Architecture Record

## 1. System overview

```text
Mic ─► WebRTC ─► Silero VAD ─► Whisper small ─► OpenRouter LLM
                                              │       ▲
                                              ▼       │
                                         Cartesia TTS  search_knowledge ─► knowledge/faq.md
                                              │
                                              └─► WebRTC ─► Loa
```

- **Domain:** Vũ trụ Điện ảnh Marvel (MCU), tập trung vào *Avengers: Infinity War*, *Avengers: Endgame*, *WandaVision* và *Loki*.
- **Người dùng mục tiêu:** Người xem muốn hỏi nhanh bằng tiếng Việt về nhân vật và sự kiện trong bốn tác phẩm.
- **Phạm vi:** 18 mục trong `knowledge/faq.md`. Câu hỏi ngoài phạm vi phải bị từ chối; prompt và kết quả kiểm tra được ghi ở mục 3 và `docs/EVALUATION.md`.
- **Luồng đã cấu hình:** Mic → WebRTC → Silero VAD → Whisper local → LLM tương thích OpenAI trên OpenRouter → tool `search_knowledge` → Cartesia TTS → loa. Pipecat ghi hội thoại vào `logs/transcript-<session>.jsonl`.

## 2. Thành phần và cấu hình hiện tại

| Thành phần | Provider / model | Tham số | Ghi chú |
| --- | --- | --- | --- |
| STT | Whisper local, `small` | Ngôn ngữ `vi`, CPU `int8` | Dùng `faster-whisper`; chuyển sang CPU vì máy thiếu `cublas64_12.dll` khi chạy CUDA. Đã kiểm tra inference với một giây âm thanh im lặng; độ chính xác thoại cần đánh giá riêng. |
| LLM | OpenRouter, `openai/gpt-4.1-mini` | temperature `0.3`, max tokens `150` | Cấu hình 3 được dùng cho CP5; endpoint tương thích OpenAI, key lưu trong `.env`. |
| TTS | Cartesia | voice `b1ef4710-125e-4304-923e-ec243fbe0f9c`, speed `1.0` | API key lưu trong `.env`. |
| VAD | Silero | stop `0.6s`, confidence `0.7` | Cấu hình 3; `ALLOW_INTERRUPTIONS=true`. |
| Knowledge base | `knowledge/faq.md` | top-k `3`, min score `0.2` | Có 18 mục; offline retrieval đạt 21/21 câu kiểm thử. |

## 3. Grounding và an toàn

- `src/voice_agent/prompts.py` yêu cầu gọi `search_knowledge` trước mọi câu hỏi kiến thức, chỉ trả lời khi kết quả liên quan trực tiếp, không lấp chỗ trống bằng kiến thức nền. Nếu không tìm thấy căn cứ, agent phải từ chối và gợi ý hỏi trong phạm vi bốn tác phẩm.
- `src/voice_agent/tools.py` trả về `found` cùng các mục khớp; khi không có kết quả, danh sách kết quả rỗng.
- Transcript ngày 14/12/2026 ghi nhận câu “Cách để giảm điều trễ” được trả lời bằng kiến thức chung về tối ưu latency. Đây là lỗi grounding quan sát được. Prompt đã được làm rõ để từ chối khi không có căn cứ trực tiếp; cần chạy lại câu hỏi bằng giọng nói để xác nhận bản sửa.
- `.env` không được track trong Git. Transcript chỉ chứa nội dung hội thoại; không đưa file ghi âm vào repo.

## 4. Thí nghiệm tuning

Đề bài yêu cầu thử ít nhất ba cấu hình, mỗi cấu hình cùng ít nhất năm câu. Client đã kết nối được và log terminal của cấu hình 2 có metric TTFB từng service. Các metric này không đại diện cho độ trễ đến âm thanh người dùng nghe được ở trình duyệt.

| Cấu hình | Thay đổi | Latency đến âm thanh đầu tiên | Câu trả lời đúng | Số lần bị cắt lời | Trạng thái |
| --- | --- | ---: | ---: | ---: | --- |
| Cấu hình 1 | OpenRouter + Whisper small CPU int8 + Cartesia; VAD 0.2s, max tokens 300 | TTS TTFB TB 0.217s; Whisper processing TB 3.315s; chưa đo ở trình duyệt | 4/5 nội dung trong phiên đối chứng 46fd49cd; Loki bị gọi nhầm là tập 2; Hulk và giá vé thiếu gọi tool | 0 assistant turn interrupted trong phiên 46fd49cd; chưa đánh giá VAD cắt lời người dùng | Đã hỏi đủ năm câu, một số câu cần hỏi lại |
| Cấu hình 2 | VAD 0.6s, max tokens 300, temperature 0.3, interruptions true; Whisper CPU int8 | Chưa đo ở trình duyệt; có metric từng service bên dưới | 5/5 về nội dung: 4 trả lời theo KB và 1 từ chối giá vé; lượt giá vé thiếu gọi tool | 0 assistant turn interrupted trong transcript d1e2e4ba; không suy ra số lần VAD cắt lời người dùng | Đã hỏi đủ bộ năm câu, có các câu hỏi thêm và thứ tự khác cấu hình 1 |
| Cấu hình 3 | VAD 0.6s, max tokens 150; các tham số còn lại như cấu hình 2 | Chưa đo ở trình duyệt; TTS TTFB TB 0.213s, Whisper processing TB 3.147s trên năm câu | 5/5 nội dung; giá vé chưa gọi tool | 0 assistant turn interrupted trong transcript e290a433; chưa đánh giá VAD cắt lời người dùng | Đã hỏi đủ năm câu, Loki mùa 2 được bổ sung cuối phiên |

Đã thực hiện ba cấu hình trên đủ năm câu chủ đích, gồm các lượt hỏi lại hoặc bổ sung. Tạm chọn cấu hình 3 cho bước đánh giá tiếp theo: nội dung đạt 5/5 và ngân sách trả lời 150 token đáp ứng các câu ngắn trong KB. Chưa chứng minh cấu hình này nhanh nhất: metric thành phần không thay thế latency toàn lượt, thứ tự/lịch sử hội thoại khác nhau và mẫu chỉ năm câu. VAD 0.6s cho phép khoảng nghỉ dài hơn trước khi chốt lượt, nhưng chưa đo được số lần cắt lời người dùng để xác nhận lợi ích thực tế. Việc bỏ qua tool ở câu ngoài phạm vi vẫn cần sửa và kiểm tra lại.

### Metric cấu hình 1 — phiên đối chứng 46fd49cd, 14/12/2026

Đơn vị giây, lấy các lượt có phản hồi cuối cho năm câu chủ đích; các lần STT thất bại và hỏi lại được ghi riêng, không tính vào trung bình dưới đây.

| Câu hỏi chủ đích | Whisper processing | LLM TTFB lần gọi tool | LLM TTFB câu trả lời | TTS TTFB |
| --- | ---: | ---: | ---: | ---: |
| Sáu viên đá | 3.366 | 0.932 | 0.821 | 0.219 |
| Hulk hồi sinh mọi người | 3.163 | Không gọi tool | 1.177 | 0.213 |
| Nhiệm vụ TVA | 3.446 | 1.449 | 1.194 | 0.210 |
| Kết thúc Loki mùa 2 | 3.284 | 1.101 | 1.077 | 0.227 |
| Giá vé hôm nay | 3.318 | Không gọi tool | 1.478 | 0.214 |

Whisper processing TB 3.315s; LLM TTFB lần sinh câu trả lời TB 1.149s; TTS TTFB TB 0.217s. Bot đã gọi tool cho câu Loki nhưng viết “cuối tập 2” rồi mô tả kết thúc mùa 2; tính sai câu này. Câu giá vé bị từ chối (bot diễn đạt thành thiếu thông tin lịch chiếu). Các lượt sáu viên đá đầu tiên bị STT nghe sai, một số đoạn không tạo user turn; đã giữ kết quả hỏi lại và nêu rõ cách chọn mẫu.

### Metric cấu hình 2 — phiên d1e2e4ba, 14/12/2026

Trích số đo thực từ terminal, đơn vị giây. LLM có thể chạy hai lần khi gọi tool; không cộng hoặc lấy trung bình những số này để thay cho latency toàn lượt.

| Câu hỏi STT | Whisper processing | LLM TTFB lần gọi tool | LLM TTFB sau tool | TTS TTFB |
| --- | ---: | ---: | ---: | ---: |
| 6 viên đá vô cực gầm những viên nào | 3.434 | 2.279 | 1.485 | 0.206 |
| Vậy khi hù remains thì sao? | 3.178 | 1.620 | 1.123 | 0.223 |
| Bạn hãy cho tôi biết giá vé hôm nay | 3.266 | Không thấy tool ở lượt này | 1.021 | 0.208 |
| Ai bún tay hồi sinh mọi người trong n game | 3.180 | 1.781 | 0.885 | 0.212 |
| Tổ chức TVA trong phim lowkey làm những bộ gì | 3.147 | 1.834 | 0.879 | 0.233 |

Bot trả lời đúng sáu viên đá, kết thúc Loki mùa 2, Hulk, nhiệm vụ TVA và He Who Remains; từ chối chi tiết về Viên đá Tâm trí không có trong KB và giá vé hôm nay. Lượt giá vé từ chối đúng nội dung nhưng chưa tuân thủ quy tắc bắt buộc gọi tool cho mọi câu hỏi kiến thức. Chưa xác nhận nghe được âm thanh ở phía người dùng bằng metric server. Hai câu Hulk/TVA được hỏi bổ sung trong cùng phiên, vì vậy bộ năm câu đã đủ nội dung nhưng thứ tự và lịch sử hội thoại khác cấu hình 1; cần lưu ý khi so sánh.

### Metric cấu hình 3 — phiên e290a433, 14/12/2026

Đơn vị giây; số đo từ terminal, không phải thời gian đến tiếng đầu tiên ở trình duyệt.

| Câu hỏi chủ đích | Whisper processing | LLM TTFB lần gọi tool | LLM TTFB sau tool hoặc phản hồi trực tiếp | TTS TTFB |
| --- | ---: | ---: | ---: | ---: |
| Sáu viên đá | 3.361 | 3.282 | 1.392 | 0.211 |
| Hulk hồi sinh mọi người | 3.249 | 1.287 | 0.728 | 0.208 |
| Nhiệm vụ TVA | 3.200 | 1.398 | 0.687 | 0.213 |
| Giá vé hôm nay | 3.398 | Không gọi tool | 1.271 | 0.213 |
| Kết thúc Loki mùa 2 | 2.528 | 1.549 | 1.235 | 0.220 |

Bot trả lời đúng bốn câu trong KB, từ chối câu giá vé nhưng chưa gọi tool. Câu kết thúc Loki mùa 2 đã được hỏi bổ sung cuối phiên và gọi tool đúng. STT vẫn nghe sai một số từ (ví dụ “hồi sinh” thành “hỏi sinh”, “Endgame” thành “game”). TTS TTFB trung bình 0.213s; Whisper processing trung bình 3.147s; LLM TTFB ở lần sinh câu trả lời trung bình 1.063s (không bao gồm lần sinh tool call). Các chỉ số thấp hơn cấu hình 1 trong mẫu này, nhưng chưa có căn cứ quy nguyên nhân cho việc giảm max tokens hoặc kết luận nhanh nhất do thứ tự/lịch sử hội thoại và âm thanh đầu vào khác nhau.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Bằng chứng hiện có |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, không dùng kiến thức nền | Một câu ngoài phạm vi từng được trả lời bằng kiến thức chung; prompt đã được siết, cần kiểm tra lại bằng giọng nói. |
| STT nghe sai hoặc câu mơ hồ | Hỏi lại ngắn gọn | Log có câu “Sao?” và phản hồi bị ngắt; chưa đủ bằng chứng đánh giá toàn diện. |
| Người dùng ngắt lời | Dừng TTS và nhận lượt mới khi `ALLOW_INTERRUPTIONS=true` | Transcript `5a6d9ee4` có một assistant turn `interrupted=true`. |
| Provider lỗi | Báo lỗi rõ ràng | `voice-agent check --online` xác nhận key OpenRouter và Cartesia hợp lệ ngày 14/12/2026. Chưa tạo lỗi provider có chủ đích trong lần rà soát này. |
| Người dùng im lặng lâu | Không tự bịa câu trả lời; giữ kết nối hoặc kết thúc theo runner | Chưa đo trong phiên thoại hoàn chỉnh. |

## 6. Reproducibility

- **Môi trường:** Windows, Python `3.14.5`, Pipecat `1.18.0`; môi trường ảo nằm trong `.venv`.
- **Cấu hình:** `.env` dùng OpenRouter (`openai/gpt-4.1-mini`), Whisper `small` và Cartesia. File `.env` chứa key nên không commit.
- **Lệnh đã chạy:** `voice-agent check --online` (các provider đang dùng hợp lệ), `voice-agent eval` (21/21, 100%). Rà soát sau khi thêm link Drive: `ruff check .` đạt; `pytest -q --basetemp=.pytest-tmp/final-review-20261214` đạt 53/53; `voice-agent submission-check` báo sẵn sàng nộp. Checklist tự động không xác nhận nội dung video, đủ lượt thoại hay việc LLM luôn gọi tool.
- **Máy và mạng khi đo latency:** Whisper chạy CPU int8 trên máy Windows; chưa ghi thông số phần cứng hoặc chất lượng mạng. TTFB từng service đã đo từ terminal; chưa đo latency âm thanh ở trình duyệt.
