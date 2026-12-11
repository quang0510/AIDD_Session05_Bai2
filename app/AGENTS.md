# Quy ước dự án

## 1. Dữ liệu & Lưu vết (Soft Delete)
- Bảng `bookings` trong SQLite (`server/db.js`) bắt buộc có cột `cancelled_at TEXT` (mặc định `NULL` khi tạo lịch mới).
- Nếu tệp `server/data.db` đã tồn tại từ trước và chưa có cột `cancelled_at`, khi khởi tạo DB phải tự động bổ sung cột này (`ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`) để không lỗi hoặc mất dữ liệu cũ.
- **Cấm xóa cứng (`DELETE FROM bookings`)** khi hủy lịch. Hủy lịch chỉ được `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` với giá trị thời điểm hủy dạng chuỗi ISO 8601 UTC (`new Date().toISOString()`).
- Dòng lịch đã hủy phải còn nguyên trong bảng `bookings` để bộ phận kế toán tra cứu bằng lệnh `npm run show:bookings`.

## 2. Hợp đồng API
- **Hủy lịch:** Dùng `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
  - Thành công (lịch tồn tại và chưa bị hủy): cập nhật `cancelled_at`, trả về HTTP `200` với JSON chứa `ok: true` và `cancelledAt` (hoặc bản ghi đã cập nhật).
  - Không tìm thấy lịch hoặc lịch đã bị hủy trước đó (`cancelled_at IS NOT NULL`): trả về HTTP `404` với `{ "error": "Không tìm thấy" }`.
- **Danh sách lịch (`GET /api/bookings`, có hoặc không có `?owner=...`):**
  - Chỉ trả về các lịch đang còn hiệu lực (`b.cancelled_at IS NULL`). Lịch đã hủy không được xuất hiện trong kết quả.
- **Đặt lịch mới (`POST /api/bookings`):**
  - Kiểm tra trùng khung giờ (`room_id = ? AND date = ? AND start_time < ? AND end_time > ?`) bắt buộc chỉ tính các lịch chưa bị hủy (`AND cancelled_at IS NULL`).
  - Khung giờ của lịch đã hủy phải đặt lại được bình thường (trả về HTTP `201`).

## 3. Giao diện (Frontend)
- `src/MyBookings.jsx` khi người dùng xác nhận hủy lịch phải gọi `fetch(\`/api/bookings/\${id}/cancel\`, { method: 'PATCH' })`.
- Sau khi hủy thành công, loại bỏ lịch đó khỏi danh sách hiển thị ngay lập tức và hiển thị thông báo lỗi rõ ràng nếu request thất bại.

## 4. Tiêu chí kiểm chứng bắt buộc
Trước khi kết thúc, phải tự kiểm chứng đủ 3 quy tắc nghiệp vụ bằng dữ liệu thực tế:
1. **Giữ dòng & ghi `cancelled_at`:** Hủy một lịch rồi chạy `npm run show:bookings` — dòng vừa hủy vẫn còn trong bảng và cột `cancelled_at` có giá trị thời gian hợp lệ (không `null`).
2. **Đúng endpoint:** `PATCH /api/bookings/:id/cancel` trả về `200`; `DELETE /api/bookings/:id` không còn xóa dữ liệu (trả về `404`).
3. **Ẩn khỏi danh sách & đặt lại được:** `GET /api/bookings` (và `GET /api/bookings?owner=...`) không còn chứa lịch đã hủy; gọi `POST /api/bookings` với cùng `roomId`, `date`, `startTime`, `endTime` của lịch vừa hủy trả về `201` thành công.
4. **Build frontend không lỗi:** Chạy `npm run build` (nếu đã cài `node_modules`) hoặc kiểm tra cú pháp sạch sẽ.
