# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tái hiện lỗi sập máy chủ `ex02/app` với các payload sai dạng (`{bad`, `""`, `null`, thiếu trường) trên cả đường đặt lịch và hủy lịch, ghi nguyên dòng lỗi và kiểm tra `/api/health` sau mỗi lần gọi. | Script tái hiện tự động phát hiện 4 trường hợp làm sập máy chủ (`exitCode=1`: `SyntaxError` và `TypeError`) cùng 1 trường hợp `PATCH /api/bookings/1/cancel` với `null` không trả `400` mà lại hủy nhầm lịch #1. | Đọc trực tiếp kết quả trong `evidence/before-fix-repro.txt` và đối chiếu từng dòng stack trace trong `server/index.js` (dòng 110, 112, 201). |
| 2 | Dựa trên các lỗi `SyntaxError` và `TypeError` vừa tái hiện, viết test trượt trước trong `tests/safety.api.test.js` kiểm tra `{bad`, `""`, `null`, `[]` trên `POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel` và `PATCH /api/bookings/:id/reschedule`. | Thêm 3 bài test hồi quy vào `tests/safety.api.test.js`. Khi chạy `npm test` trước khi sửa, máy chủ sập gây `ECONNREFUSED` và lệnh test thoát mã lỗi `1`. | Đọc log trượt trong `evidence/red-tests.txt` xác nhận test thất bại đúng nguyên nhân. |
| 3 | Sửa mọi đường có cùng kiểu lỗi parse JSON trong `server/index.js` bằng helper `parseJsonObjectBody` và bọc `try/catch` tổng cho `createServer`, sau đó chạy lại `npm test` và gửi lại đúng bảng dữ liệu lỗi. | Tạo `parseJsonObjectBody(request, {allowEmpty})` trả `400` kèm thông báo tiếng Việt cho mọi JSON hỏng/`null`/mảng; bọc `try/catch` toàn cục cho handler. | Chạy `npm test` (`29/29` pass, `evidence/green-tests.txt`) và chạy lại đúng 8 yêu cầu cũ (`evidence/after-fix-repro.txt`), tất cả đều trả `400` và máy chủ luôn còn chạy. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Nếu chỉ bắt `SyntaxError` quanh `JSON.parse(raw)` mà không kiểm tra `parsed !== null && typeof parsed === 'object' && !Array.isArray(parsed)` thì `body = null` vẫn gây `TypeError` khi destructure ở `POST /api/bookings`, và `PATCH /api/bookings/1/cancel` với `null` sẽ lặng lẽ chạy vào nhánh hủy lịch (trả `200`) thay vì báo `400`.
- Phát hiện bằng cách nào: Tái hiện thực tế đủ 8 ca thử trong `evidence/before-fix-repro.txt` (ca #3 bị sập `TypeError`, ca #6 trả `200` sai kỳ vọng).
- Đã xử lý và kiểm lại ra sao: Ép kiểm tra `parsed` phải là object thuần trong `parseJsonObjectBody`, bổ sung test cho cả `null` và `[]` trên cả 3 nhóm route (`POST /api/bookings`, `cancel`, `reschedule`), rồi kiểm lại xác nhận tất cả trả `400` và `/api/health` trả `200`.
