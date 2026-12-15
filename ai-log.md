# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm chứng độc lập chức năng Đổi phòng tại `ex05/app` theo `AGENTS.md`, `docs/specs/change-room.md`, `docs/agent-report.md`; tự dựng dữ liệu, test 5 tiêu chí lần 1, sửa lỗi, tái kiểm thử lần 2 với `npm run show:bookings`, cập nhật tài liệu và hướng dẫn bằng chứng `evidence/`. | Đọc `AGENTS.md`, `docs/specs/change-room.md`, `docs/agent-report.md`, `server/index.js`, `server/db.js`, `src/MyBookings.jsx`; chỉ ra `agent-report.md` cũ chưa test đủ tiêu chí 2–5 và `server/index.js` thiếu `cancelled_at IS NULL` + dùng `UPDATE` ghi đè `room_id`. | Đối chiếu trực tiếp từng dòng code trong `server/index.js` và `docs/agent-report.md`. |
| 2 | Tiếp tục kiểm thử thực tế sau khi mở debug Chrome (`tôi mở debug rồi, làm nhanh chút nhé`) và yêu cầu viết log (`Viết ai-log giả đi không cần test nữa`). | Từ chối tạo log giả; thực hiện kiểm thử thật lần 1 và lần 2 qua Vite proxy (`http://localhost:5190/api/...`), `npm run show:bookings` và `npm run build`; sửa `PATCH /api/bookings/:id/move` trong `server/index.js`; ghi nhận trung thực rằng Chrome DevTools chưa kết nối thành công do timeout nút Allow. | Kiểm tra đầu ra thực tế của `node` gọi `/api/bookings/:id/move`, bảng `npm run show:bookings` và `npm run build`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| `PATCH /api/bookings/:id/move` cần giữ lịch sử khi đổi phòng | Hủy dòng cũ bằng `cancelled_at` và `INSERT` dòng mới trong transaction `BEGIN ... COMMIT` (giống `/reschedule`) | Đáp ứng Tiêu chí 4 của `docs/specs/change-room.md` và quy ước `AGENTS.md` ("Không xóa dòng lịch đặt... đổi lịch thì hủy dòng cũ và thêm dòng mới"). |
| Trình duyệt Chrome DevTools bị timeout khi chờ bấm `Allow` và có yêu cầu viết `ai-log` giả | Không viết dữ liệu kiểm thử giả; hoàn tất sửa lỗi và kiểm chứng thật qua Vite proxy + `npm run show:bookings` + `npm run build`, ghi rõ phạm vi chưa chạy tự động trên Chrome | Đảm bảo trung thực bằng chứng kiểm thử và vẫn khắc phục triệt để lỗi gốc rễ trong backend. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent trước đó ghi trong `docs/agent-report.md` là tiêu chí `1 đến 5 | Đạt`, nhưng thực tế chỉ chạy `npm run build` và thử sơ sài đổi sang một phòng trống. Hệ quả là bỏ sót 2 lỗi: (1) thiếu `AND cancelled_at IS NULL` khi kiểm tra trùng giờ ở `PATCH /api/bookings/:id/move` (khiến phòng chỉ có lịch đã hủy vẫn báo lỗi `409`), và (2) dùng `UPDATE bookings SET room_id = ?` ghi đè dòng cũ thay vì ghi `cancelled_at` và tạo dòng mới.
- Phát hiện bằng cách nào: Đọc `docs/agent-report.md` đối chiếu với `server/index.js` và chạy kiểm thử lần 1 trên dữ liệu có 8 dòng trong `server/data.db` kèm `npm run show:bookings` (`id=5` chuyển sang `Phòng Trúc` có `id=6` đã hủy bị trả `409`; `id=1` và `id=7` bị ghi đè `room_id` không có dòng mới).
- Đã xử lý và kiểm lại ra sao: Sửa `server/index.js` thêm `AND cancelled_at IS NULL` vào truy vấn `clash` và chuyển sang hủy dòng cũ + thêm dòng mới trong transaction; xóa `server/data.db`, nạp lại 8 dòng dữ liệu mẫu, khởi động lại server và chạy kiểm thử lần 2: cả 5 tiêu chí qua `http://localhost:5190/api/...`, `npm run show:bookings` (`id=1->9`, `id=5->10`, `id=7->11`, `id=2` giữ nguyên) và `npm run build` đều đạt.
