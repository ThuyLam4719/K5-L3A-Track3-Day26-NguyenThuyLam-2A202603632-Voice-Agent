# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

- **Domain đã chọn:** Vũ trụ Điện ảnh Marvel (MCU), tập trung gọn trong 4 tác phẩm liên kết trực tiếp: *Avengers: Infinity War*, *Avengers: Endgame*, *WandaVision* và *Loki*.
- **Người dùng mục tiêu:** Người xem/fan MCU muốn hỏi đáp nhanh bằng giọng nói về cốt truyện, nhân vật, các Viên đá Vô cực, TVA và Đa vũ trụ.
- **Phạm vi trả lời:** Agent chỉ trả lời dựa trên 18 mục trong `knowledge/faq.md`; các câu hỏi ngoài 4 tác phẩm này (ví dụ DC/Batman, giá vé rạp, thời tiết) sẽ từ chối lịch sự.
- **Pipeline thực tế:** `Mic -> WebRTC -> Silero VAD -> Whisper local (STT) -> LLM (OpenRouter) <-> search_knowledge -> Cartesia (TTS) -> WebRTC -> Loa`, đồng thời ghi transcript phiên hội thoại qua `TranscriptLogger`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | `whisper` / `small` (local `faster-whisper` qua `WhisperSTTService`) | `language=vi` | Chạy local miễn phí, không phụ thuộc API key ngoài, nhận tiếng Việt ổn |
| LLM | `openai` compatible qua OpenRouter (`openai/gpt-4.1-mini`) | `LLM_BASE_URL=https://openrouter.ai/api/v1`, `temperature=0.3`, `max_tokens=300` | Phản hồi nhanh, hỗ trợ function calling (`search_knowledge`), dùng credit OpenRouter |
| TTS | `cartesia` (`CartesiaTTSService`) | `voice=b1ef4710-125e-4304-923e-ec243fbe0f9c`, `speed=1.0` | Streaming độ trễ thấp, hỗ trợ giọng đọc tự nhiên |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Phát hiện ngừng nói nhanh và hỗ trợ ngắt lời (barge-in) |
| Knowledge base | `knowledge/faq.md` (18 mục, tổng hợp từ MCU Wiki / Wikipedia) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Bao phủ 4 tác phẩm MCU đã chọn, câu trả lời ngắn gọn chuẩn văn nói |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc trả lời bằng tiếng Việt, tối đa 3 câu ngắn, không dùng markdown, emoji, ký hiệu đặc biệt, bảng hay gạch đầu dòng để TTS đọc tự nhiên.
- **Gọi tool & tránh bịa thông tin:** Mọi câu hỏi về kiến thức bắt buộc gọi `search_knowledge` trước khi trả lời và chỉ dùng thông tin tool trả về; câu chào hỏi/cảm ơn/tạm biệt thì trả lời tự nhiên không cần gọi tool.
- **Xử lý `found=false`:** Trả lời đúng mẫu *"Xin lỗi, mình chưa có thông tin này trong tài liệu."* rồi gợi ý người dùng hỏi chủ đề khác; nếu câu hỏi mơ hồ thì hỏi lại một câu ngắn.
- **Bảo mật & log:** API key (`OPENAI_API_KEY`, `CARTESIA_API_KEY`) lưu trong `.env` (không commit), được che bằng `mask_secret` khi in `summary()`. Transcript chỉ lưu nội dung hội thoại `user`/`assistant` theo `session_id`, không ghi API key.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | TODO | TODO | TODO | TODO |
| 1 | TODO | TODO | TODO | TODO | TODO |
| 2 | TODO | TODO | TODO | TODO | TODO |
| 3 | TODO | TODO | TODO | TODO | TODO |

Kết luận cấu hình chốt và trade-off: TODO

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | Bật `ALLOW_INTERRUPTIONS=true` (`botInterrupted`) để dừng TTS và nghe câu mới | Đã thấy `botInterrupted` hoạt động trong log |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo rõ HTTP 401/429; khi chạy `run` ghi log `ERROR` ở terminal | Đã kiểm chứng lỗi 401 khi dùng sai key/endpoint |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

- **Môi trường:** Windows 11, Python `3.14.5`, `pipecat-ai` `1.18.0` (kèm `pipecat-ai[whisper]` / `faster-whisper`), cache Hugging Face đặt qua `HF_HOME=D:\hf_cache`.
- **Model đang dùng:** STT `whisper:small` (local), LLM `openai/gpt-4.1-mini` (`https://openrouter.ai/api/v1`), TTS `cartesia` (`voice=b1ef4710-125e-4304-923e-ec243fbe0f9c`).
- **Lệnh kiểm tra & chạy:**
  - Kiểm tra cấu hình: `voice-agent check --online`
  - Đánh giá retrieval (`eval/questions.json`, 21 câu): `voice-agent eval`
  - Chạy voice agent: `voice-agent run` (truy cập `http://localhost:7860/client`)
- **Phần cứng/mạng khi đo latency:** TODO (điền thông số máy và mạng sau khi đo ở mục 4).
