# Bài tập 2 – Quy ước chung chung làm mất dữ liệu (`ex02`)

## 1. Hiện trạng trước khi sửa

- Chạy `npm run show:bookings` ban đầu có 3 dòng (`id = 1, 2, 3`), bảng `bookings` chưa có cột `cancelled_at`.
- Gọi `PATCH /api/bookings/1/cancel` trả về `404 {"error":"Không tìm thấy"}`.
- Hủy lịch theo code cũ (`DELETE /api/bookings/1`) trả về `200 {"ok":true}`, sau đó chạy `npm run show:bookings` thì dòng `id = 1` (`Nam` – `Họp nhóm tuần`) **biến mất hoàn toàn** khỏi bảng dữ liệu.

## 2. Bảng rà soát `app/AGENTS.md` ban đầu

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (soft delete) | `AGENTS.md` chỉ ghi chung *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."* Code chạy `DELETE FROM bookings WHERE id = ?`, dòng biến mất khỏi bảng và chưa có cột `cancelled_at`. | Không xóa dòng dữ liệu; bảng `bookings` có cột `cancelled_at TEXT` (mặc định `NULL`), khi hủy chỉ ghi thời điểm hủy vào `cancelled_at`. | `npm run show:bookings`, `app/server/db.js`, `app/server/index.js` |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi *"API viết theo chuẩn REST, xử lý lỗi đầy đủ."* nên backend dùng `DELETE /api/bookings/:id`, gọi `PATCH /api/bookings/1/cancel` trả `404`. | API hủy lịch là `PATCH /api/bookings/:id/cancel` (khớp cả backend và `src/MyBookings.jsx`); trả `200` khi hủy thành công, `404` khi không tìm thấy hoặc đã hủy; không xóa cứng bằng `DELETE`. | Kết quả gọi `PATCH /api/bookings/1/cancel` (`404`), `app/server/index.js`, `app/src/MyBookings.jsx` |
| 3 | Danh sách lịch & đặt lại khung giờ | `AGENTS.md` còn thiếu hoàn toàn. `GET /api/bookings` và kiểm tra trùng giờ trong `POST /api/bookings` chưa lọc `cancelled_at IS NULL`. | `GET /api/bookings` (có/không có `?owner=...`) chỉ trả lịch `cancelled_at IS NULL`; `POST /api/bookings` chỉ kiểm tra trùng giờ với lịch `cancelled_at IS NULL` để khung giờ đã hủy đặt lại được. | `app/server/index.js` |
| 4 | Tiêu chí kiểm chứng | `AGENTS.md` chỉ ghi *"Giao diện đồng nhất..."*, *"Code sạch, dễ bảo trì"* — không có cách kiểm tra. | Nêu rõ tiêu chí kiểm chứng bằng `npm run show:bookings`, kiểm tra đủ 3 quy tắc API và migration an toàn cho `server/data.db` cũ. | `app/AGENTS.md` |

## 3. Viết lại `AGENTS.md` & sửa ở hội thoại mới

- Đã viết lại [`app/AGENTS.md`](app/AGENTS.md) với quy ước cụ thể, kiểm chứng được.
- Mở hội thoại mới độc lập và giao sửa chức năng hủy **không nhắc lại bất kỳ quy tắc nào trong lời giao**.
- Các tệp đã được cập nhật theo `app/AGENTS.md`:
  - `app/server/db.js`: thêm cột `cancelled_at TEXT` và tự động `ALTER TABLE` nếu DB cũ chưa có cột này.
  - `app/server/index.js`: đổi sang `PATCH /api/bookings/:id/cancel` (ghi `cancelled_at`, bỏ `DELETE`), lọc `cancelled_at IS NULL` ở `GET /api/bookings` và kiểm tra trùng giờ của `POST /api/bookings`.
  - `app/src/MyBookings.jsx`: đổi request hủy lịch sang `PATCH /api/bookings/${id}/cancel`.

## 4. Kết quả kiểm chứng đủ 3 quy tắc

1. **Không xóa dòng, ghi `cancelled_at`:**
   - `DELETE /api/bookings/1` → `404 {"error":"Không tìm thấy"}`.
   - `PATCH /api/bookings/1/cancel` → `200 {"ok":true,"cancelledAt":"2026-12-11T02:05:48.229Z"}`.
   - `npm run show:bookings` xác nhận dòng `id = 1` vẫn còn trong bảng với `cancelled_at` có timestamp hợp lệ.
2. **API hủy là `PATCH /api/bookings/:id/cancel`:**
   - Khớp giữa backend (`app/server/index.js`) và frontend (`app/src/MyBookings.jsx`), hủy lại lần 2 trả về `404`.
3. **Ẩn lịch đã hủy & đặt lại được khung giờ:**
   - `GET /api/bookings` và `GET /api/bookings?owner=Nam` không còn lịch `id = 1`.
   - `POST /api/bookings` đặt lại đúng khung giờ vừa hủy (`roomId: 1`, `2026-12-14`, `09:00`–`10:00`) → `201 {"ok":true}` (tạo dòng `id = 4`).
   - Đặt trùng khung giờ đang hiệu lực → `409 {"error":"Phòng đã có người đặt trong giờ này"}`.

## 5. Cách chạy

```bash
cd app
npm install
npm run server
npm run dev
```

Xem dữ liệu đặt phòng:

```bash
cd app
npm run show:bookings
```
