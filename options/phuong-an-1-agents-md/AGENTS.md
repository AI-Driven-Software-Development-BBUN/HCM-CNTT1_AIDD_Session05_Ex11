# Quy ước dự án đặt phòng họp

## Nền tảng
- Dùng React và Vite (Node.js 22.13+).
- Cổng API backend là `5191`; Vite dev server chạy ở `5190` và proxy `/api` về `http://localhost:5191`.

## Giao diện
- Màu chính là `#b3121b`.
- Ngày hiển thị theo dạng `"Thứ Hai, 14/12"` (giờ địa phương).
- Không dùng hộp thoại `confirm()`; mọi thao tác cần xác nhận phải hiển thị inline trên thẻ.

## Dữ liệu & API
- Hủy lịch không xóa dòng trong bảng `bookings`, chỉ ghi thời điểm vào cột `cancelled_at`.
- Đặt hoặc đổi giờ bị trùng khung giờ trong cùng phòng (chưa hủy) thì trả mã HTTP `409`.
- Không được xóa phòng đã từng có lịch đặt.
