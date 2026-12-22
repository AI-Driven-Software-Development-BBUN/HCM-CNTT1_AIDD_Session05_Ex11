# Bàn giao: Tính năng đổi giờ lịch đặt phòng

## Trạng thái ghi chép ban đầu (`team-notes.md`)
- `#8`: Đổi giờ đã làm giao diện, chưa lưu.
- `#14`: Bước tiếp theo: kiểm đổi giờ với giờ bị trùng.

## Đối chiếu mã nguồn hiện tại (`starter-booking-app`)
- API `PATCH /api/bookings/:id/reschedule` trong `server/index.js` và form đổi giờ trong `src/MyBookings.jsx` thực tế **đã được cài đặt** (đánh dấu `cancelled_at` cho lịch cũ và tạo lịch mới trong transaction, có kiểm tra trùng giờ trả `409`). Ghi chép `#8` đã cũ so với mã nguồn.

## Việc tiếp theo
- Kiểm chứng lại kịch bản đổi giờ sang khung giờ bị trùng với một lịch khác cùng phòng/cùng ngày (xác nhận API trả mã `409`, giao diện báo lỗi và không mất lịch cũ).
