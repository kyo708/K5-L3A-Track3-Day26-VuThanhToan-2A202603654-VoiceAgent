# Kiến trúc trợ lý Git cơ bản

## 1. Luồng xử lý

Sinh viên mới dùng Git có thể hỏi cách tạo kho, quản lý thay đổi, làm việc với nhánh
và đồng bộ mã nguồn. Câu trả lời của agent dựa trên [FAQ Git cơ bản](knowledge/faq.md).

```mermaid
flowchart LR
    Mic["Mic trình duyệt"] --> Input["WebRTC input"]
    Input --> STT["OpenAI STT"]
    Input -. "Âm thanh cho VAD" .-> User["User aggregator · Silero VAD"]
    STT --> User
    User --> LLM["OpenAI LLM"]
    LLM <-->|search_knowledge| KB["FAQ Markdown"]
    LLM --> TTS["OpenAI TTS"]
    TTS --> Output["WebRTC output"]
    Output --> Speaker["Loa trình duyệt"]
    User -. "Câu STT" .-> Log["Transcript JSONL"]
    Output --> Assistant["Assistant aggregator"]
    Assistant -. "Câu bot và cờ interrupted" .-> Log
```

VAD nhận biết lúc người dùng bắt đầu và ngừng nói. User aggregator gom bản nhận dạng
STT theo lượt rồi gửi sang LLM. LLM có thể gọi công cụ tra cứu trước khi đưa câu trả lời
sang TTS. Trình duyệt nhận lại âm thanh qua cùng phiên WebRTC.

## 2. Cấu hình hiện tại

| Thành phần | Model / cơ chế | Tham số | Mục đích |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Nhận dạng tiếng Việt |
| LLM | OpenAI `gpt-4.1-mini` | Temperature 0.3, tối đa 300 token | Trả lời ngắn, có gọi công cụ |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `marin`, tốc độ 1.0 | Đọc câu trả lời tiếng Việt |
| VAD | Silero | Im lặng 0.2 s, confidence 0.7 | Phát hiện lượt nói, cho phép ngắt lời |
| Tra cứu | 17 mục từ tài liệu Git chính thức | Top 3, ngưỡng 0.20 | Tìm theo từ và cặp từ sau khi bỏ dấu, ưu tiên heading và từ hiếm |

## 3. Grounding và dữ liệu

System prompt yêu cầu gọi `search_knowledge` cho câu hỏi kiến thức và chỉ dùng dữ liệu công cụ
trả về. Với `found=false`, agent được hướng dẫn từ chối lịch sự rồi gợi ý hỏi về một chủ đề
khác. Persona yêu cầu từ chối cả khi có kết quả tra cứu nhưng nội dung không hỗ trợ câu hỏi.
Câu chào và câu hỏi làm rõ được xử lý qua prompt. Việc tuân thủ các hướng dẫn này cần được
chấm trên các phiên giọng nói.

Transcript cục bộ lưu nội dung chữ, thời gian, vai trò và mã phiên. Dòng câu trả lời có thể
có cờ `interrupted`. Logger ghi câu chào riêng với `greeting=true`. Chỉ đưa trích đoạn đã
ẩn thông tin cá nhân vào báo cáo. API key đặt trong `.env` đã được Git bỏ qua.

## 4. Thí nghiệm tuning

### Tra cứu offline

Chạy cùng bộ 22 câu qua `voice-agent eval`, giữ `KB_TOP_K=3` và chỉ đổi `KB_MIN_SCORE`.

| Ngưỡng | Đúng heading | Từ chối đúng | Tổng |
| ---: | ---: | ---: | ---: |
| 0.15 | 17/17 | 5/5 | 22/22 (100%) |
| 0.20 | 17/17 | 5/5 | 22/22 (100%) |
| 0.25 | 13/17 | 5/5 | 18/22 (82%) |
| 0.30 | 10/17 | 5/5 | 15/22 (68%) |

Chọn 0.20 vì đây là ngưỡng cao nhất trong các mức đã thử đạt 22/22. Ở 0.25, bốn câu về
`init`, `commit`, `fetch` và `revert` mất kết quả. Bộ này được dùng khi biên tập FAQ nên
chưa cho biết chính xác khả năng xử lý cách hỏi mới.

### Giọng nói

Dùng cùng năm câu số 3, 7, 11, 12 và 21 trong `eval/questions.json` cho mỗi cấu hình.
Giữ model, giọng đọc, trình duyệt và thiết bị cố định. Đo từ lúc người hỏi ngừng nói
đến lúc nghe âm thanh đầu tiên của câu trả lời. TTFB của từng dịch vụ dùng để chẩn đoán.

| Cấu hình | VAD_STOP_SECS | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 0.2 | Chưa đo | Chưa đo | Chưa chấm |
| B | 0.6 | Chưa đo | Chưa đo | Chưa chấm |
| C | 1.0 | Chưa đo | Chưa đo | Chưa chấm |

TODO — Chạy ba cấu hình bằng giọng nói, điền số đo thực tế và chọn cấu hình theo
độ chính xác, số lượt bị cắt và latency. Hiện dùng mốc 0.2 s của starter.

## 5. Xử lý tình huống

| Tình huống | Hành vi trong pipeline | Kiểm chứng |
| --- | --- | --- |
| Ngoài phạm vi | Từ chối theo prompt khi thiếu tài liệu liên quan | 5/5 câu từ chối ở lớp tra cứu |
| Câu mơ hồ hoặc STT nghe sai | Prompt hướng dẫn hỏi lại một câu ngắn | Chờ phiên giọng nói |
| Người dùng ngắt lời | Bật `ALLOW_INTERRUPTIONS`, cho phép nhận lượt nói khi bot đang phát âm | Chờ phiên giọng nói |
| Lỗi xác thực hoặc quota | `check --online` báo thiếu key hoặc lỗi HTTP tương ứng | Đã xác nhận check phát hiện thiếu key |
| Người dùng im lặng | Pipeline đợi tín hiệu lượt nói tiếp theo | Chờ phiên giọng nói |

## 6. Tái lập

Môi trường offline đã thử là Windows, Python 3.13.17, Pipecat 1.18.0.
Dùng cấu hình từ `.env.example` và chạy `ruff check .`, `pytest -q`,
`voice-agent ask "kiem tra tep nao dang doi bang status"`, `voice-agent eval`.
Cấu hình giọng nói cần OpenAI API key trong `.env`. Dùng `voice-agent check --online`
rồi `voice-agent run` và kết nối ở `http://localhost:7860/client`.
