# Báo cáo thực hiện bài toán (Mục 4)

## 1. Chụp trạng thái trước khi thay đổi

- Chạy `npm test`: toàn bộ bộ test (27/27 test trong 3 suite) pass.
- Chạy `node scripts/capture-responses.js before.txt`: ghi nhận 15 phản hồi API mẫu vào tệp `before.txt`.

## 2. Tách phần đọc dữ liệu thành hàm dùng chung

### Hàm dùng chung trong `server/index.js`

```js
const readJsonBody = async (request, response, {allowEmpty = false} = {}) => {
  let raw = '';
  for await (const chunk of request) raw += chunk;
  if (allowEmpty && !raw.trim()) {
    return {};
  }
  try {
    return JSON.parse(raw) || {};
  } catch {
    send(response, 400, {error: 'Dữ liệu không hợp lệ'});
    return null;
  }
};
```

### Cách gọi tại 3 đường dẫn

- **Đặt phòng (`POST /api/bookings`):**
  ```js
  const body = await readJsonBody(request, response);
  if (!body) return;
  ```
- **Hủy lịch (`PATCH` / `POST /api/bookings/:id/cancel`):**
  ```js
  const parsed = await readJsonBody(request, response, {allowEmpty: true});
  if (!parsed) return;
  const scope = parsed?.scope === 'following' ? 'following' : 'single';
  ```
- **Đổi giờ (`PATCH /api/bookings/:id/reschedule`):**
  ```js
  const payload = await readJsonBody(request, response, {allowEmpty: true});
  if (!payload) return;
  ```

### Bảng đối chiếu hành vi giữ nguyên ở 3 đường dẫn

| Đường dẫn | Tùy chọn `allowEmpty` | Body trống (`""`) | JSON lỗi (`"{bad"`) | Body `"null"` |
|---|---|---|---|---|
| `POST /api/bookings` | `false` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` |
| `PATCH /api/bookings/:id/cancel` | `true` | `200` (hủy với `scope = 'single'`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `200` (hủy với `scope = 'single'`) |
| `POST /api/bookings/:id/cancel` | `true` | `200` (hủy với `scope = 'single'`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `200` (hủy với `scope = 'single'`) |
| `PATCH /api/bookings/:id/reschedule` | `true` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` |

## 3. Kết quả kiểm tra sau khi thay đổi

| Bước kiểm tra | Lệnh thực hiện | Kết quả |
|---|---|---|
| Chạy unit & API test | `npm test` (`node --test`) | Pass 27/27 test (3 suite, 0 fail) |
| Chụp phản hồi sau khi sửa | `node scripts/capture-responses.js after.txt` | Ghi 15 phản hồi vào `after.txt` |
| So sánh phản hồi trước và sau | `git diff --no-index before.txt after.txt` | Không có khác biệt (exit code `0`) |

### Bảng đối chiếu 15 phản hồi (`before.txt` vs `after.txt`)

| STT | Request | Phản hồi trước (`before.txt`) | Phản hồi sau (`after.txt`) | Khớp |
|---|---|---|---|---|
| 1 | `POST /api/bookings` (hợp lệ) | `201 {"ok":true}` | `201 {"ok":true}` | Giống |
| 2 | `POST /api/bookings` (trùng giờ) | `409 {"error":"Phòng đã có người đặt trong giờ này"}` | `409 {"error":"Phòng đã có người đặt trong giờ này"}` | Giống |
| 3 | `POST /api/bookings` (trống) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | Giống |
| 4 | `POST /api/bookings` (`{bad`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | Giống |
| 5 | `POST /api/bookings` (`null`) | `400 {"error":"Thông tin chưa hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` | Giống |
| 6 | `PATCH /api/bookings/1/cancel` (trống) | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Giống |
| 7 | `PATCH /api/bookings/2/cancel` (`{bad`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | Giống |
| 8 | `PATCH /api/bookings/2/cancel` (`null`) | `200 {"ok":true,"id":2,"status":"cancelled","cancelledIds":[2]}` | `200 {"ok":true,"id":2,"status":"cancelled","cancelledIds":[2]}` | Giống |
| 9 | `POST /api/bookings/3/cancel` (trống) | `200 {"ok":true,"id":3,"status":"cancelled","cancelledIds":[3]}` | `200 {"ok":true,"id":3,"status":"cancelled","cancelledIds":[3]}` | Giống |
| 10 | `PATCH /api/bookings/4/reschedule` (trống) | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Giống |
| 11 | `PATCH /api/bookings/4/reschedule` (`{bad`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | Giống |
| 12 | `PATCH /api/bookings/4/reschedule` (`null`) | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Giống |
| 13 | `PATCH /api/bookings/4/reschedule` (`10:00`–`11:00`) | `200 {"ok":true,"id":4,"startTime":"10:00","endTime":"11:00"}` | `200 {"ok":true,"id":4,"startTime":"10:00","endTime":"11:00"}` | Giống |
| 14 | `GET /api/bookings` | `200` (4 lịch với trạng thái và giờ mới) | `200` (4 lịch với trạng thái và giờ mới) | Giống |
| 15 | `GET /api/rooms?date=2030-03-04` | `200` (3 phòng, Phòng Sen có slot `10:00`–`11:00`) | `200` (3 phòng, Phòng Sen có slot `10:00`–`11:00`) | Giống |

## 4. Tuân thủ quy tắc nghiệp vụ và bước tiếp theo

- Không sửa bất kỳ file test nào trong `tests/`.
- Không thêm tính năng mới, không sửa lỗi ngoài phạm vi.
- Chỉ thay đổi duy nhất tệp mã nguồn `server/index.js` để tách hàm `readJsonBody`, giữ nguyên 100% hành vi của ứng dụng.
- Do `before.txt` và `after.txt` đã giống nhau hoàn toàn, có thể thực hiện commit riêng cho thay đổi tái cấu trúc này (nếu làm việc trong kho Git).
