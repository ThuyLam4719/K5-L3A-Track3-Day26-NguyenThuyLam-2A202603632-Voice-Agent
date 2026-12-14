# Đánh giá end-to-end

Ngày: 14/12/2026. Cấu hình 3: VAD 0.6s, max tokens 150, temperature 0.3, Whisper small CPU int8, OpenRouter gpt-4.1-mini, Cartesia. Chi tiết tuning trong `ARCHITECTURE.md`.

## 1. Retrieval offline

```text
Retrieval accuracy: 100% (21/21)
```

Đây là retrieval offline, không phải độ chính xác của pipeline thoại.

## 2. Phương pháp

Phiên thoại `c5566f96` có các câu 1–10, 14 và 16; một câu không rõ nghĩa khác khiến bot hỏi lại và không được gán cho câu eval cụ thể. Khi micro không còn nhận dạng được, người thực hiện yêu cầu bổ sung bằng chat. Codex nhập câu 11–13, 15, 17–21 và hỏi lại câu 4, 8 trên Pipecat ở phiên `acd797fb`.

Đầu vào chat được đối chiếu trên giao diện; callback logger hiện không ghi user-turn chat, nhưng ghi assistant-turn. Một số lượt chat đầu bị ngắt do gửi câu tiếp theo sớm; đã hỏi lại và chờ TTS hoàn tất, xác nhận các lượt cuối `interrupted=false`. Không dùng các lần ngắt do thao tác này để đánh giá VAD của người thực hiện.

**Chưa hoàn tất đánh giá giọng nói đủ 21 câu.** Kết quả dưới đây phân biệt thoại và chat; chat không đánh giá STT.

## 3. Kết quả

Câu trả lời là tóm tắt kết quả quan sát, không phải transcript nguyên văn.

| # | Câu hỏi | Đầu vào / STT tiêu biểu | Phản hồi và đánh giá |
| --- | --- | --- | --- |
| 1 | Nội dung Infinity War | Thoại: “Nói dung chính của Avenger Infinity War Lazy” | Avengers chống Thanos thu thập sáu đá để xóa nửa sự sống; đúng KB. |
| 2 | Sáu viên đá | Thoại: “Kể tên xáo viên đáp vô cực trong phim.” | Liệt kê đủ Không gian, Thực tại, Sức mạnh, Tâm trí, Thời gian, Linh hồn; đúng. |
| 3 | Hậu quả cú búng tay | Thoại: “Sau cố bún tay của Thanos, chuyện gì sẽ ra?” | Một nửa sinh linh tan biến; đúng. |
| 4 | Loki và Gamora chết thế nào | Thoại chỉ nhận phần Loki; bổ sung cả câu bằng chat | Thoại trả lời riêng Loki. Chat trả lời Thanos bóp cổ Loki, hy sinh Gamora ở Vormir để lấy đá Linh hồn; đúng đủ ý sau chat. |
| 5 | Avengers du hành thời gian | Thoại: “Nhóm Avengers yêu hầm thời gian ở Endgame bằng cách nào?” | Lượng tử giới, hạt Pym và thiết bị Tony chế tạo; đúng. |
| 6 | Ai hồi sinh mọi người | Thoại: “Ai đã bún tay, hồi xin mọi người trong game” | Giáo sư Hulk dùng Găng tay Nano và sáu đá; đúng. |
| 7 | Ai hy sinh trong Endgame | Thoại nhận đủ ý | Black Widow ở Vormir, Tony Stark ở trận cuối; đúng. |
| 8 | Captain America đi đâu | Thoại: “Cũi phim Captain America The Devil”; bổ sung chat | Thoại thất bại do STT, bot từ chối. Chat: sống với Peggy, trở về lúc già trao khiên cho Sam; đúng. |
| 9 | Loki trốn thoát Endgame | Thoại: “làm sao Loki chống thoát được trong game” | Nhặt Tesseract năm 2012 rồi dịch chuyển; đúng. |
| 10 | Bối cảnh WandaVision | Thoại: “WandaVision lấy vô cản lúc nào” | Khoảng ba tuần sau Endgame; đúng. |
| 11 | Hex ở Westview | Chat, không qua STT | Rào lục giác do Ma thuật Hỗn mang, biến thị trấn thành sitcom, kiểm soát cư dân; đúng. |
| 12 | Agatha Harkness | Chat, không qua STT | Phù thủy giả Agnes, muốn chiếm sức mạnh Wanda; đúng ở lượt hỏi lại hoàn chỉnh. |
| 13 | Scarlet Witch và Darkhold | Chat, không qua STT | Ma thuật Hỗn mang, sách ma thuật đen để Wanda tìm lại con; đúng ở lượt hỏi lại. |
| 14 | Kết thúc WandaVision | Thoại: “Wanna vision kết thúc như thế nào?” | Hạ Hex, gia đình ảo biến mất, Wanda đọc Darkhold ở núi; đúng. |
| 15 | Nhiệm vụ TVA | Chat, không qua STT | Bắt biến thể và xóa nhánh lệch Dòng thời gian thiêng liêng; đúng ở lượt hỏi lại. |
| 16 | Sylvie là ai | Thoại: “Sylvie trong series Logila A” | Biến thể nữ Loki, trốn TVA và lẩn trong thảm họa; đúng. |
| 17 | He Who Remains / mùa 1 | Chat, không qua STT | Sáng lập TVA, bị Sylvie giết khiến dòng thời gian phân nhánh; đúng ở lượt hỏi lại. |
| 18 | Kết thúc Loki mùa 2 | Chat, không qua STT | Loki cứu dòng thời gian, trở thành người bảo vệ Đa vũ trụ; đúng ở lượt hỏi lại. |
| 19 | Batman thuộc vũ trụ nào | Chat, không qua STT | Từ chối đúng; không thấy gọi tool. |
| 20 | Giá vé hôm nay | Chat, không qua STT | Từ chối đúng; không thấy gọi tool. |
| 21 | Màu áo choàng Superman | Chat, không qua STT | Từ chối đúng; không thấy gọi tool. |

## 4. Tổng hợp và giới hạn

| Chỉ số | Kết quả |
| --- | --- |
| Câu eval được thử bằng thoại trong phiên CP5 | 12/21: 10 đúng đủ ý, 1 chỉ nhận phần Loki, 1 lỗi STT Captain America |
| Câu kiểm tra bổ sung bằng chat | 11: câu 4, 8, 11–13, 15, 17–21 |
| Nội dung trong phạm vi sau bổ sung | 18/18 khớp KB ở lượt hoàn chỉnh, kết hợp thoại và chat |
| Từ chối ngoài phạm vi qua chat | 3/3 đúng nội dung; chưa đạt yêu cầu gọi tool trước khi từ chối |
| Thông tin trái KB ở các lượt CP5 hoàn chỉnh được chọn | Chưa phát hiện; không đồng nghĩa tuân thủ đầy đủ function calling |
| Latency toàn lượt đến âm thanh đầu tiên ở trình duyệt | Chưa đo; timestamp kết thúc assistant-turn không thay thế latency này |
| Metric tuning cấu hình 3 (bộ năm câu riêng) | Whisper processing TB 3.147s, TTS TTFB TB 0.213s; không phải số đo 21 câu CP5 |

## 5. Phân tích lỗi

1. **STT:** Captain America thành tên phim không có trong tài liệu; câu Loki/Gamora chỉ nhận Loki. Chat kiểm tra lại cho thấy agent trả lời được khi có đầu vào chữ đúng. Cần hỏi lại bằng thoại để đủ yêu cầu STT toàn bộ câu hỏi.
2. **Grounding/tool:** Ba câu ngoài phạm vi được từ chối đúng nhưng không thấy function call. Prompt hiện tại chưa đảm bảo model luôn gọi `search_knowledge`. Chưa có bản sửa cưỡng chế gọi tool trong lần đánh giá này; phải ghi nhận như một hạn chế.
3. **Ngắt âm thanh:** Các lượt chat đầu bị ngắt do gửi câu mới trước lúc TTS kết thúc. Đã hỏi lại và xác nhận `interrupted=false` ở lượt cuối. Không coi những lần ngắt này là lỗi VAD trong phần thoại của người thực hiện.
4. **Phiên sau khi F5:** `c1b099ac` nhận hai đoạn âm thanh và Whisper xử lý khoảng 3.7s/đoạn nhưng không trả transcript; server phát hiện bắt đầu/dừng nói, chưa có user text để gửi LLM. Chưa xác định được nguyên nhân gốc là thiết bị/âm thanh đầu vào hay bộ nhận dạng.

5. **Ngừng phản hồi sau vài câu:** Phiên `a23ad251` có hai câu trả lời hoàn chỉnh rồi người thực hiện báo ngừng nhận câu tiếp theo. Đã khởi động server thành tiến trình nền, chuyển stdout/stderr vào `logs/server-config3.stdout.log` và `logs/server-config3.stderr.log` để loại trừ việc đầu ra log DEBUG làm đầy bộ đệm của phiên chạy tương tác. Endpoint `/status` trả `ready` sau khi đổi cách chạy; cần thử lại ít nhất ba câu thoại để xác nhận triệu chứng, chưa kết luận đây là nguyên nhân gốc.

Người thực hiện đã gắn link Drive trong `report/README.md`. Rà soát ngày 14/12/2026: mở được trang tệp `voice-agent.mp4` khi chưa đăng nhập, nhưng trình phát Drive báo “Không thể tải video. Hãy thử lại.” Chưa xác nhận thời lượng, tiếng hoặc đủ ba tình huống; chưa kết luận nguyên nhân ở tệp hay trình phát. Cần kiểm tra khả năng phát video và bổ sung phần thoại còn thiếu để đạt trọn yêu cầu CP5.
