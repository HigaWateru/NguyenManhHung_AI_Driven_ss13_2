# Báo cáo Bài 02 - Một yêu cầu hỏng làm cả web tắt

## 1. Bảng kết quả thử trước khi sửa

Khởi chạy `node server/index.js` với CSDL tạm (mỗi khi máy chủ tắt sẽ tự khởi động lại để thử tiếp trường hợp sau). Chi tiết log gốc nằm trong [`evidence/before-fix-repro.txt`](./evidence/before-fix-repro.txt).

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
| --- | --- | --- | --- | --- |
| 1 | `POST /api/bookings` (Đặt lịch - sai dạng) | `{bad` | Không trả lời (`ECONNRESET`) | Không (`exitCode=1`, `SyntaxError`) |
| 2 | `POST /api/bookings` (Đặt lịch - để trống) | `""` | Không trả lời (`ECONNRESET`) | Không (`exitCode=1`, `SyntaxError`) |
| 3 | `POST /api/bookings` (Đặt lịch - `null`) | `null` | Không trả lời (`ECONNRESET`) | Không (`exitCode=1`, `TypeError`) |
| 4 | `POST /api/bookings` (Đặt lịch - thiếu trường) | `{"roomId":1,"owner":"Nam"}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 5 | `PATCH /api/bookings/1/cancel` (Hủy lịch - sai dạng) | `{bad` | Không trả lời (`ECONNRESET`) | Không (`exitCode=1`, `SyntaxError`) |
| 6 | `PATCH /api/bookings/1/cancel` (Hủy lịch - `null`) | `null` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có (lỗi logic: tự hủy lịch #1 thay vì trả `400`) |
| 7 | `POST /api/bookings` (Đặt lịch - mảng `[]`) | `[]` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 8 | `PATCH /api/bookings/1/reschedule` (Đổi giờ - `null`) | `null` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Có |

### Nguyên dòng lỗi thực tế khi máy chủ sập

- `POST /api/bookings` với `{bad`:
  ```text
  SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
      at JSON.parse (<anonymous>)
      at Server.<anonymous> (file:///D:/code/AI%20Driven/ss13/ex02/app/server/index.js:110:23)
  ```
- `POST /api/bookings` với `""` (để trống):
  ```text
  SyntaxError: Unexpected end of JSON input
      at JSON.parse (<anonymous>)
      at Server.<anonymous> (file:///D:/code/AI%20Driven/ss13/ex02/app/server/index.js:110:23)
  ```
- `POST /api/bookings` với `null`:
  ```text
  TypeError: Cannot destructure property 'roomId' of 'body' as it is null.
      at Server.<anonymous> (file:///D:/code/AI%20Driven/ss13/ex02/app/server/index.js:112:7)
  ```
- `PATCH /api/bookings/1/cancel` với `{bad`:
  ```text
  SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
      at JSON.parse (<anonymous>)
      at Server.<anonymous> (file:///D:/code/AI%20Driven/ss13/ex02/app/server/index.js:201:27)
  ```

## 2. Cách sửa theo quy trình viết test trượt trước

1. **Bước 1 (Red - viết test trượt trước):** Bổ sung 3 bài test hồi quy vào `tests/safety.api.test.js` kiểm tra `{bad`, `""`, `null`, `[]` trên cả `POST /api/bookings`, `PATCH`/`POST /api/bookings/:id/cancel` và `PATCH /api/bookings/:id/reschedule`. Chạy `npm test` bị trượt (log tại [`evidence/red-tests.txt`](./evidence/red-tests.txt)).
2. **Bước 2 (Green - sửa tất cả đường cùng kiểu lỗi):** Trong `server/index.js`:
   - Tạo hàm dùng chung `parseJsonObjectBody(request, {allowEmpty = false})` bắt `SyntaxError` và kiểm tra kết quả phải là object thuần (`parsed !== null && typeof parsed === 'object' && !Array.isArray(parsed)`).
   - Áp dụng thống nhất cho `POST /api/bookings` (`allowEmpty: false`), `PATCH`/`POST /api/bookings/:id/cancel` (`allowEmpty: true`) và `PATCH /api/bookings/:id/reschedule` (`allowEmpty: false`). Khi sai dạng đều trả `400 {"error":"Dữ liệu không hợp lệ"}`.
   - Bọc toàn bộ handler của `createServer` trong `try / catch` để ghi log và trả `500 {"error":"Lỗi hệ thống"}` nếu có lỗi bất ngờ, không làm tắt tiến trình máy chủ.
3. Chạy lại `npm test` đạt `29/29` test (log tại [`evidence/green-tests.txt`](./evidence/green-tests.txt)).

## 3. Bảng kết quả gửi lại sau khi sửa

Chạy lại đúng 8 yêu cầu trên **một tiến trình máy chủ duy nhất** (chi tiết tại [`evidence/after-fix-repro.txt`](./evidence/after-fix-repro.txt)).

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
| --- | --- | --- | --- | --- |
| 1 | `POST /api/bookings` (Đặt lịch - sai dạng) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 2 | `POST /api/bookings` (Đặt lịch - để trống) | `""` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 3 | `POST /api/bookings` (Đặt lịch - `null`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 4 | `POST /api/bookings` (Đặt lịch - thiếu trường) | `{"roomId":1,"owner":"Nam"}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 5 | `PATCH /api/bookings/1/cancel` (Hủy lịch - sai dạng) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 6 | `PATCH /api/bookings/1/cancel` (Hủy lịch - `null`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 7 | `POST /api/bookings` (Đặt lịch - mảng `[]`) | `[]` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 8 | `PATCH /api/bookings/1/reschedule` (Đổi giờ - `null`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |

## 4. Số lượng test trước và sau

- Trước khi sửa: `26/26` test qua (nhưng chưa có test cho JSON hỏng).
- Sau khi thêm test (chưa sửa): trượt do máy chủ sập (`ECONNREFUSED`).
- Sau khi sửa: `29/29` test qua (`pass 29`, `fail 0`).
