# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV theo tên repo — Vu Thanh Toan, 2A202603654
- Lớp — L3A
- Hình thức — Cá nhân
- Domain — Trợ lý Git cơ bản cho sinh viên mới làm bài nhóm

## Video demo

Chưa có video. Demo dài 1–2 phút, ghi màn hình có âm thanh, gồm ba lượt:

1. Hỏi cách xem lịch sử commit gọn mỗi dòng một commit. Bot trả lời bằng `git log --oneline`.
2. Hỏi tài khoản GitHub còn bao nhiêu phút Actions. Bot từ chối vì FAQ không có dữ liệu tài khoản.
3. Hỏi cách giải quyết xung đột khi gộp nhánh. Khi bot đang trả lời, ngắt lời bằng câu hỏi cách
   cất tạm phần đang sửa. Kiểm tra bot dừng lượt trước và trả lời câu hỏi mới.

Thêm liên kết Google Drive sau khi tải video và kiểm tra chế độ *Bất kỳ ai có đường liên kết
đều xem được*.

## Khai báo sử dụng AI

| Công cụ | Phần đã hỗ trợ |
| --- | --- |
| OpenAI Codex | Đọc và audit đề bài, soạn FAQ từ tài liệu Git, viết câu hỏi đánh giá, cấu hình persona, chạy kiểm tra cục bộ và soạn báo cáo. Các kết quả retrieval được ghi từ lệnh chạy thực tế. |

## Audit checkpoint

| CP | Trạng thái | Bằng chứng |
| --- | --- | --- |
| CP1 | Đã cài môi trường, chờ key và phiên baseline 5 câu | Python 3.13.17, Pipecat 1.18.0. Trang WebRTC trả HTTP 200 khi chạy thử cục bộ. `voice-agent check --online` báo thiếu API key. |
| CP2 | Đạt | [FAQ 17 mục](../knowledge/faq.md) và [cấu hình agent](../.env.example). |
| CP3 | Đạt | [22 câu, 5 ngoài phạm vi](../eval/questions.json). Retrieval 22/22. |
| CP4 | Đã đo retrieval, chờ đo voice | [Bốn ngưỡng retrieval và ba cấu hình VAD](../ARCHITECTURE.md#4-thí-nghiệm-tuning). |
| CP5 | Kiểm tra cục bộ đạt, chờ bằng chứng giọng nói và nộp bài | Ruff đạt, 53 test đạt. [Báo cáo đánh giá](../docs/EVALUATION.md) ghi phần còn thiếu. |
