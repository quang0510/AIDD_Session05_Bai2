# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Hãy đọc tệp AGENTS.md trong dự án c:\Users\Admin\Downloads\homework-session-05-bank\ex02\app, sau đó sửa chức năng hủy lịch đặt phòng cho đúng với quy ước dự án. Báo cáo ngắn gọn các file đã sửa và kết quả kiểm tra.` | Agent đọc `AGENTS.md`, sửa `server/db.js` (thêm cột `cancelled_at` + migration), `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và kiểm tra trùng giờ `POST`), `src/MyBookings.jsx` (gọi `PATCH /api/bookings/${id}/cancel`) và tự chạy kiểm thử. | Tự đọc lại cả 3 tệp đã sửa, chạy server độc lập, gọi lần lượt `DELETE /api/bookings/1` (`404`), `PATCH /api/bookings/1/cancel` (`200`), `GET /api/bookings` & `?owner=Nam` (ẩn dòng 1), `POST /api/bookings` đặt lại cùng khung giờ (`201`), đặt trùng lại (`409`), và chạy `npm run show:bookings` xác nhận dòng `id = 1` vẫn còn kèm `cancelled_at`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch về nghiệp vụ trong code sau khi viết lại `AGENTS.md`.
- Phát hiện bằng cách nào: Đọc mã nguồn ở `server/db.js`, `server/index.js`, `src/MyBookings.jsx` và chạy kiểm thử API + `npm run show:bookings` trên dữ liệu sạch.
- Đã xử lý và kiểm lại ra sao: Trong lần kiểm thử đầu tiên, cổng `5191` đang bị một tiến trình khác chiếm dụng (`EADDRINUSE`) nên request đi vào tiến trình khác. Đã chạy lại server trên cổng `5199` (`PORT=5199`) để xác nhận toàn bộ 3 quy tắc nghiệp vụ chạy đúng trực tiếp trên `ex02/app` và `server/data.db` của dự án.
