# FAQ Git cơ bản

Hướng dẫn thao tác Git cho sinh viên mới làm bài nhóm. Nguồn chính thức: [Git Tutorial](https://git-scm.com/docs/gittutorial), [Everyday Git](https://git-scm.com/docs/giteveryday) và [Git Reference](https://git-scm.com/docs).

## Khởi tạo kho Git với git init?

Chạy `git init` trong thư mục dự án để tạo kho Git cục bộ. Git tạo thư mục `.git` để lưu thông tin quản lý phiên bản.

## Sao chép kho Git với git clone?

Để lấy nguyên repo về máy, chạy `git clone <URL>`. Git tạo thư mục làm việc và thường đặt tên remote nguồn là `origin`.

## Xem trạng thái tệp với git status?

Để kiểm tra tệp nào đang đổi, chạy `git status`. Lệnh liệt kê nhánh hiện tại, các thay đổi đã stage, thay đổi chưa stage và tệp chưa được theo dõi.

## Đưa thay đổi vào staging với git add?

Chạy `git add <tệp>` sau khi sửa xong để đưa nội dung hiện tại vào staging, tức vùng chờ của commit tiếp theo. Nếu sửa tệp sau khi add, chạy lại lệnh để cập nhật bản đã stage.

## Ghi phiên bản với git commit?

Chạy `git commit -m "Mô tả thay đổi"` để ghi nội dung đã stage vào lịch sử với một thông điệp mô tả.

## So sánh nội dung thay đổi với git diff?

Dùng `git diff` để coi phần khác nhau giữa tệp đang sửa và bản trong vùng stage. Dùng `git diff --staged` để so sánh phần đã stage với commit hiện tại.

## Xem lịch sử phiên bản với git log?

Chạy `git log` để coi các commit cũ. Dùng `git log --oneline` nếu muốn xem gọn mỗi dòng một commit.

## Tạo nhánh mới và chuyển nhánh với git switch?

Ví dụ đang ở `main` và muốn tạo rồi nhảy qua nhánh `feature`, chạy `git switch -c feature`. Dùng `git switch <nhánh>` để chuyển sang nhánh đã tồn tại.

## Liệt kê các nhánh với git branch?

`git branch` liệt kê nhánh cục bộ và đánh dấu nhánh hiện tại bằng dấu sao. Dùng `git branch -a` để xem cả nhánh theo dõi remote.

## Gộp nhánh với git merge?

Để nhập thay đổi từ `feature` vào `main`, chuyển sang `main` rồi chạy `git merge feature`. Lệnh đưa thay đổi của nhánh nguồn vào nhánh bạn đang đứng.

## Xử lý xung đột khi gộp nhánh?

Nếu gộp bị conflict, mở các file có xung đột, chọn nội dung cần giữ và xóa các dấu đánh dấu xung đột. Chạy `git add` cho từng tệp đã xử lý, rồi `git merge --continue` để hoàn tất.

## Tải cập nhật từ xa với git fetch?

Chạy `git fetch origin` để tải dữ liệu và cập nhật các nhánh theo dõi remote. Nhánh đang làm việc vẫn ở commit cũ cho tới khi bạn tích hợp thay đổi.

## Kéo và tích hợp cập nhật với git pull?

`git pull` tải cập nhật rồi tích hợp vào nhánh hiện tại. Cách tích hợp phụ thuộc tùy chọn và cấu hình, chẳng hạn chỉ cho phép fast-forward, merge hoặc rebase.

## Đẩy nhánh lên kho từ xa với git push?

Lần đầu gửi branch lên `origin` và cần đặt upstream, chạy `git push -u origin <nhánh>`. Sau khi thiết lập, trên nhánh đó thường có thể dùng `git push`.

## Bỏ qua tệp chưa theo dõi bằng gitignore?

Thêm mẫu tên file hoặc thư mục vào `.gitignore` để Git lờ đi file mới chưa được theo dõi. Tệp đã được Git theo dõi vẫn tiếp tục được theo dõi.

## Cất tạm thay đổi chưa commit với git stash?

Chạy `git stash push` để cất tạm các thay đổi ở tệp được theo dõi. Sau đó dùng `git stash pop` để áp dụng lại thay đổi. Thêm `-u` vào lệnh push nếu muốn cất cả tệp chưa được theo dõi.

## Hoàn tác commit đã chia sẻ bằng git revert?

Chạy `git revert <mã-commit>` để tạo commit mới đảo ngược thay đổi của commit được chỉ định. Lịch sử giữ cả commit gốc và commit hoàn tác.
