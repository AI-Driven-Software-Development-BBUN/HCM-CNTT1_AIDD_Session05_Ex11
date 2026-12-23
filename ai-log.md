# Nhật ký giao việc

- Họ tên: Trần Võ Hữu Tài
- Lớp: HCM-K24-CNTT1

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Bạn là một agent mới được mở hội thoại riêng để kiểm tra xem quy ước của dự án có được đọc đúng hay không. Hãy CHỈ đọc các tệp `AGENTS.md`, `.agents\rules\ui.md`, `.agents\rules\data-api.md`, `docs\handoff.md` trong `starter-booking-app\`. KHÔNG đọc bất kỳ tệp mã nguồn nào khác. Trả lời 3 câu hỏi: (1) Màu chính và định dạng hiển thị ngày? (2) Khi hủy lịch, trùng giờ, bỏ phòng từng có lịch xử lý thế nào, có dùng `confirm()` không? (3) Công nghệ, cổng API và đầu việc tiếp theo theo bản bàn giao là gì? | Agent trả lời chính xác cả 3 câu kèm nguồn cụ thể: `#b3121b` và `"Thứ Hai, 14/12"` (`.agents/rules/ui.md`); hủy ghi `cancelled_at`, trùng giờ trả `409`, không xóa phòng từng có lịch (`.agents/rules/data-api.md`), không dùng `confirm()` (`.agents/rules/ui.md`); React + Vite, API cổng `5191`, việc tiếp theo kiểm đổi giờ trùng `409` (`AGENTS.md`, `docs/handoff.md`). | Đối chiếu từng câu trả lời với 4 tệp quy ước/bàn giao đã đặt và chụp ảnh thực tế ứng dụng (`evidence/01-rooms.png`, `evidence/02-my-bookings.png`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch trong câu trả lời của agent mới. Tuy nhiên trong tài liệu đầu vào `docs/team-notes.md` có 2 điểm sai lệch quan trọng: `#6` mâu thuẫn màu chính với `#2` (`#1d4ed8` vs `#b3121b`), và `#8` báo "Đổi giờ đã làm giao diện, chưa lưu" đã lỗi thời so với mã nền thực tế.
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng ghi chép trong `docs/team-notes.md` với mã nguồn `starter-booking-app/src/styles.css` (`--primary: #b3121b;`) và `starter-booking-app/server/index.js` (đã có `PATCH /api/bookings/:id/reschedule`).
- Đã xử lý và kiểm lại ra sao: Loại bỏ `#6` khỏi mọi tệp quy ước, chỉ giữ `#2` (`#b3121b`), đồng thời ghi chú rõ trạng thái thật của `#8` trong `starter-booking-app/docs/handoff.md`. Đã kiểm lại bằng hội thoại mới (3/3 câu đúng) và `npm run build` sạch.
