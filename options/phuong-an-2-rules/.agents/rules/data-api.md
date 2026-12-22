# Quy ước dữ liệu & API

- Hủy lịch không xóa dòng trong bảng `bookings`; cập nhật thời điểm hủy vào cột `cancelled_at`.
- Đặt hoặc đổi giờ bị trùng khung giờ trong cùng phòng (với các lịch có `cancelled_at IS NULL`) phải trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt (kể cả lịch đã hủy).
