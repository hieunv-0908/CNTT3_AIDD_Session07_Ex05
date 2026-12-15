# Báo cáo kiểm chứng và sửa lỗi chức năng Đổi phòng

Tham chiếu spec: `docs/specs/change-room.md` và quy ước `AGENTS.md`.

## 1. Đối chiếu báo cáo trước đó
- Báo cáo cũ gộp chung `1 đến 5 | Đạt` và chỉ ghi `npm run build thành công; gọi thử đổi sang một phòng trống`, chưa kiểm thử thực tế các tiêu chí 2, 3, 4, 5 và chưa kiểm tra bảng `bookings` bằng `npm run show:bookings`.
- Điểm mâu thuẫn với hiện tượng thực tế ("có phòng trống nhưng web không cho đổi sang"): truy vấn kiểm tra trùng giờ trong `PATCH /api/bookings/:id/move` tại `server/index.js` thiếu điều kiện `AND cancelled_at IS NULL`, khiến lịch **đã hủy** ở phòng đích vẫn bị tính là trùng giờ và trả về lỗi `409`. Ngoài ra, logic đổi phòng dùng `UPDATE bookings SET room_id = ?` ghi đè trực tiếp lên dòng cũ thay vì ghi `cancelled_at` cho dòng cũ và thêm dòng mới.

## 2. Kết quả kiểm thử lần 1 (trước khi sửa, qua Vite endpoint `http://localhost:5190/api/...` và `npm run show:bookings`)

| Tiêu chí | Dữ liệu chuẩn bị | Kết quả thực tế | Đạt? |
|---|---|---|---|
| 1. Đổi sang phòng trống | `id=1` (`Họp nhóm tuần`, `Phòng Sen`, `2026-12-14`, `09:00-10:00`) -> `Phòng Trúc` (`room_id=2`) | `PATCH /api/bookings/1/move` trả `200`, `roomName: "Phòng Trúc"`; nhưng ghi đè trực tiếp `room_id=2` trên `id=1` | Đạt phần trả về UI, vi phạm tiêu chí 4 |
| 2. Phòng mới có lịch chưa hủy trùng giờ | `id=2` (`Demo cho khách`, `Phòng Mai`, `2026-12-15`, `14:00-15:30`) -> `Phòng Sen` (có `id=4` của `Hà` `14:30-15:00`, `cancelled_at=null`) | Trả `409` `{"error":"Phòng mới đã có người đặt trong giờ này"}`; `id=2` giữ nguyên `room_id=3` | Đạt |
| 3. Phòng mới chỉ có lịch đã hủy | `id=5` (`Họp ngân sách`, `Phòng Sen`, `2026-12-16`, `10:00-11:00`) -> `Phòng Trúc` (chỉ có `id=6` của `Hà` `10:00-11:00`, `cancelled_at='2026-12-10T08:00:00.000Z'`) | Trả `409` `{"error":"Phòng mới đã có người đặt trong giờ này"}`; `id=5` vẫn ở `room_id=1` | **Không đạt** |
| 4. Còn dòng cũ có `cancelled_at` và có dòng mới | Kiểm tra `npm run show:bookings` sau khi đổi `id=1` và `id=7` | `id=1` bị ghi đè `room_id=2, cancelled_at=null`; `id=7` bị ghi đè `room_id=3, cancelled_at=null`; không tạo dòng mới | **Không đạt** |
| 5. Lịch giờ liền kề không tính là trùng | `id=7` (`Review code`, `Phòng Sen`, `2026-12-17`, `09:00-10:00`) -> `Phòng Mai` (có `id=8` của `Hà` `08:00-09:00`, `cancelled_at=null`) | Trả `200`, `roomName: "Phòng Mai"` | Đạt |

## 3. Sửa lỗi đã thực hiện (`server/index.js`)
Tại handler `PATCH /api/bookings/:id/move`:
- Chọn thêm `owner, title` khi đọc bản ghi gốc `existing`.
- Bổ sung `AND cancelled_at IS NULL` vào truy vấn kiểm tra trùng giờ `clash`.
- Thay `UPDATE bookings SET room_id = ? WHERE id = ?` bằng transaction (`BEGIN` / `COMMIT` / `ROLLBACK`): cập nhật `cancelled_at` cho dòng cũ (giữ nguyên phòng cũ) và `INSERT` dòng mới với `roomId` mới, trả về bản ghi mới (`newId`).

## 4. Kết quả tái kiểm thử lần 2 (sau khi xóa `server/data.db`, nạp lại dữ liệu gốc và khởi động lại server)

| Tiêu chí | Thao tác thực hiện | Kết quả thực tế (API qua Vite `5190` & `npm run show:bookings`) | Đạt? |
|---|---|---|---|
| 1 | `PATCH /api/bookings/1/move` (`roomId: 2`) | Trả `200`, `booking.id=9`, `roomName: "Phòng Trúc"`; `GET /api/bookings?owner=Nam` trả thẻ mới ở `Phòng Trúc` | Đạt |
| 2 | `PATCH /api/bookings/2/move` (`roomId: 1`) | Trả `409` `{"error":"Phòng mới đã có người đặt trong giờ này"}`; `id=2` trong `show:bookings` giữ nguyên `room_id=3`, `cancelled_at=null` | Đạt |
| 3 | `PATCH /api/bookings/5/move` (`roomId: 2`) | Trả `200`, `booking.id=10`, `roomName: "Phòng Trúc"`; bỏ qua dòng `id=6` đã hủy | Đạt |
| 4 | Chạy `npm run show:bookings` sau các lần đổi | `id=1` (`room_id=1`, `cancelled_at='2026-12-15T09:01:27.931Z'`) + `id=9` (`room_id=2`, `null`); `id=5` (`room_id=1`, `cancelled_at='2026-12-15T09:01:27.974Z'`) + `id=10` (`room_id=2`, `null`); `id=7` (`room_id=1`, `cancelled_at='2026-12-15T09:01:27.990Z'`) + `id=11` (`room_id=3`, `null`) | Đạt |
| 5 | `PATCH /api/bookings/7/move` (`roomId: 3`) | Trả `200`, `booking.id=11`, `roomName: "Phòng Mai"` (liền kề `id=8` `08:00-09:00` không báo trùng) | Đạt |

- Kiểm tra build: `npm run build` thành công (`vite build`, `31 modules transformed`, `✓ built in 1.01s`).
- Lưu ý phạm vi: thao tác click trực tiếp trên Chrome DevTools chưa chạy tự động được do hộp thoại `Allow remote debugging?` trên Chrome bị timeout (`60s`); phần UI `src/MyBookings.jsx` đã được đối chiếu logic state (`setBookings` thay thế item theo `id` bằng `result.booking` có `id` mới và giữ nguyên phòng cũ khi `!response.ok`) và phần API được gọi trực tiếp qua Vite proxy `http://localhost:5190/api/...`.
