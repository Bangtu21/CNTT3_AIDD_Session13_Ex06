# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Giao agent tách phần đọc dữ liệu thành hàm dùng chung. | Agent tách hàm `readJsonBody(request, response, {allowEmpty = false})` trong `server/index.js` và thay thế đoạn đọc/parse JSON lặp lại ở 3 đường dẫn `POST /api/bookings`, `PATCH`/`POST /api/bookings/:id/cancel`, và `PATCH /api/bookings/:id/reschedule` mà không sửa file test hay thêm tính năng. | Chạy lại `npm test` (27/27 pass), chạy `node scripts/capture-responses.js after.txt`, và chạy `git diff --no-index before.txt after.txt` (không có khác biệt, exit code 0); đọc lại `server/index.js` để kiểm tra các trường hợp body trống, JSON lỗi và `null`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch hay làm thiếu.
- Phát hiện bằng cách nào: Đã kiểm tra trực tiếp mã nguồn trong `server/index.js`, kiểm tra danh sách file thay đổi (không sửa file test, không thêm tính năng hay sửa lỗi khác), chạy `npm test` (27/27 test pass), chạy `node scripts/capture-responses.js after.txt` và đối chiếu `git diff --no-index before.txt after.txt`.
- Đã xử lý và kiểm lại ra sao: Kết quả cho thấy toàn bộ 27 test đều pass và `before.txt` với `after.txt` khớp hoàn toàn cả 15 phản hồi (kể cả các trường hợp body trống, `{bad`, `null` ở cả 3 đường đặt, hủy, đổi giờ), nên không cần yêu cầu agent sửa lại.
