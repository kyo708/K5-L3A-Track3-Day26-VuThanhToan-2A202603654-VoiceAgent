# Đánh giá trợ lý Git cơ bản

## 1. Retrieval offline

```text
Retrieval accuracy: 100% (22/22)
```

Ở ngưỡng 0.20, 17/17 câu trong phạm vi khớp heading đầu tiên và 5/5 câu ngoài phạm vi
không có kết quả hợp lệ. Các câu ngoài phạm vi gồm ba chủ đề khác Git và hai câu có
từ khóa liên quan đến GitHub. Điểm này đo kết quả của công cụ tra cứu trên câu chữ gốc.

## 2. Đánh giá qua giọng nói

TODO — Sau khi chạy toàn bộ bộ câu hỏi qua micro, đối chiếu từng câu với dòng
`role=user` và câu trả lời kế tiếp trong `logs/transcript-*.jsonl`. Bỏ câu chào có
`greeting=true` khi ghép lượt. Chỉ chấm đạt khi nội dung trả lời đúng FAQ hoặc bot từ
chối đúng câu ngoài phạm vi.

| # | Câu hỏi nói qua micro | STT | Câu trả lời và kết quả chấm |
| ---: | --- | --- | --- |
| 1 | Thư mục code có sẵn, bắt đầu quản lý với init sao nhỉ? | — | — |
| 2 | Muốn lấy nguyên repo về laptop bằng clone thì gõ gì? | — | — |
| 3 | kiem tra tep nao dang doi bang status | — | — |
| 4 | Em sửa xong một file, add vào vùng chờ kiểu gì? | — | — |
| 5 | Chốt nội dung đã stage và gắn lời mô tả bằng lệnh nào? | — | — |
| 6 | Coi phần khác nhau chưa đưa lên stage bằng diff sao ta? | — | — |
| 7 | Muốn coi các commit cũ gọn mỗi dòng một cái thì dùng gì? | — | — |
| 8 | Đang ở main, muốn tạo rồi nhảy qua nhánh feature thì sao? | — | — |
| 9 | Liet ke ca nhanh local lan nhanh theo doi remote | — | — |
| 10 | Muốn nhập thay đổi từ feature vào main bằng merge thì đứng ở đâu? | — | — |
| 11 | Gộp bị conflict, sửa file xong thì làm gì tiếp? | — | — |
| 12 | Lấy dữ liệu mới từ origin mà vẫn giữ nguyên nhánh đang làm bằng gì? | — | — |
| 13 | Một lệnh vừa tải bản mới vừa tích hợp vào nhánh mình là gì? | — | — |
| 14 | Lần đầu gửi branch lên origin và đặt upstream thì gõ sao? | — | — |
| 15 | Muốn Git lờ đi mấy file mới thì chỉnh gitignore thế nào? | — | — |
| 16 | Dang sua do, cat tam bang stash roi lay lai sao? | — | — |
| 17 | Lỡ đưa commit sai lên cho cả nhóm, tạo commit đảo ngược bằng gì? | — | — |
| 18 | Ngày mai Đà Nẵng có mưa lớn không? | — | — |
| 19 | Quán nào gần đây bán bún bò ngon? | — | — |
| 20 | Tỉ giá euro sang đồng Việt Nam hôm nay bao nhiêu? | — | — |
| 21 | Tài khoản GitHub của mình còn bao nhiêu phút Actions? | — | — |
| 22 | Git có cấp lại mật khẩu tài khoản GitHub giúp mình không? | — | — |

## 3. Tổng hợp

| Chỉ số giọng nói | Kết quả |
| --- | --- |
| Trả lời đúng tài liệu | Chưa đo, có 17 câu để chấm |
| Từ chối đúng | Chưa đo, có 5 câu để chấm |
| Câu trả lời thêm thông tin ngoài tài liệu | Chưa đo |
| Lỗi STT làm hỏng câu trả lời | Chưa đo |
| Latency trung bình | Chưa đo |

## 4. Phân tích kết quả offline

1. Bản FAQ đầu tiên đạt 12/22 ở ngưỡng 0.20. Câu không dấu về tệp đang đổi từng
   khớp nhầm mục `gitignore`. Sau khi bổ sung cách diễn đạt thông dụng, mục
   `git status` lên đầu ở điểm 0.51, còn `gitignore` ở 0.23.
2. Câu về `fetch` và `revert` có điểm khoảng 0.21. Nâng ngưỡng lên 0.25 làm mất cả
   hai, nên giữ 0.20 cho bộ câu hỏi hiện tại.
3. Hai câu về tài khoản GitHub đều trả về `found=false`. Cần kiểm tra cách LLM đặt
   truy vấn và từ chối trên audio, vì truy vấn do LLM gửi có thể khác câu STT.

TODO — Phân tích lỗi STT, tra cứu, prompt hoặc TTS dựa trên các lượt nói thực tế.
