# Bài tập Ex11: Điều gì ghi vào đâu

- Họ tên: Lê Hữu Nhật Hào
- Lớp: HCM-K24-CNTT1

## 1. Phân loại đủ 14 ghi chép (`docs/team-notes.md`)

Mỗi ghi chép chỉ nằm ở **đúng một nơi** (`AGENTS.md`, file trong `.agents/rules/`, bản bàn giao, lời giao, hoặc không cần ghi):

| STT | Ghi chép gốc | Nơi đặt | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | `AGENTS.md` | Quy ước công nghệ nền tảng áp dụng cho toàn dự án, ngắn và kiểm được qua `package.json`. |
| 2 | Màu chính `#b3121b`. | `.agents/rules/ui.md` | Quy ước giao diện cụ thể, kiểm được trong `src/styles.css` (`--primary: #b3121b`). Chọn mục này thay cho `#6`. |
| 3 | Giao diện phải đẹp. | Không cần ghi | Quá mơ hồ, không kiểm chứng được; làm tốn ngữ cảnh mà agent không biết phải tuân thủ tiêu chí nào. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | Lời giao | Phạm vi tạm thời của riêng một buổi/một lượt giao việc, không phải quy ước lâu dài của dự án. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | `.agents/rules/data-api.md` | Ràng buộc nghiệp vụ dữ liệu bắt buộc, kiểm được qua SQL/DB (`server/index.js`, `server/show-bookings.js`). |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | Không cần ghi | Ghi chép cũ đã lỗi thời và **mâu thuẫn** với `#2` (`#b3121b`). Bỏ đi để tránh làm agent hiểu sai. |
| 7 | Ngày hiển thị dạng `"Thứ Hai, 14/12"`. | `.agents/rules/ui.md` | Quy ước định dạng giao diện cụ thể, kiểm được ở `src/MyBookings.jsx`. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | Bản bàn giao (`docs/handoff.md`) | Ghi nhận trạng thái tiến độ tạm thời (không phải quy ước). Đồng thời cần chú thích đã cũ vì mã nền hiện đã có `PATCH /api/bookings/:id/reschedule`. |
| 9 | Không dùng hộp `confirm()`. | `.agents/rules/ui.md` | Quy ước tương tác giao diện rõ ràng, kiểm được bằng tìm kiếm `confirm(` trong `src/`. |
| 10 | Cổng API là `5191`. | `AGENTS.md` | Cấu hình hạ tầng dùng chung giữa backend (`server/index.js`) và proxy frontend (`vite.config.js`). |
| 11 | Nam thích trả lời bằng tiếng Việt. | Không cần ghi | Sở thích cá nhân của một thành viên trong khung chat, không phải quy ước mã nguồn/dự án (nên tự chọn trong cài đặt hoặc lời giao nếu cần). |
| 12 | Trùng giờ cùng phòng thì trả mã `409`. | `.agents/rules/data-api.md` | Hợp đồng API cụ thể, kiểm được qua gọi `POST /api/bookings` hoặc `PATCH /api/bookings/:id/reschedule`. |
| 13 | Không được xóa phòng đã từng có lịch. | `.agents/rules/data-api.md` | Quy tắc bảo toàn lịch sử dữ liệu bắt buộc, kiểm được trong backend và SQLite. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | Bản bàn giao (`docs/handoff.md`) | Đầu việc kế tiếp để chuyển giao giữa các phiên làm việc, không phải quy ước cố định. |

### Chỗ mâu thuẫn & ghi chép lỗi thời
- **Mâu thuẫn màu chính (`#2` vs `#6`):** `#2` ghi `#b3121b`, còn `#6` ghi `#1d4ed8` (có ghi chú từ bản mockup đầu). Đối chiếu mã nguồn thật `starter-booking-app/src/styles.css` dòng 2 có `--primary: #b3121b;`, nên **chọn `#2` (`#b3121b`)** và **loại `#6`**.
- **Ghi chép lỗi thời (`#8`):** `#8` nói đổi giờ chưa lưu, nhưng mã nền `starter-booking-app/server/index.js` đã có API `PATCH /api/bookings/:id/reschedule` (có kiểm trùng giờ `409` và lưu trong transaction). Ghi chú đối chiếu này đã được đưa vào `starter-booking-app/docs/handoff.md` để thành viên mới không làm lại từ đầu.

---

## 2. So sánh hai phương án quy ước

Hai phương án đã được dựng trong thư mục `options/`:
- **Phương án 1 (`options/phuong-an-1-agents-md/AGENTS.md`):** Gom 8 quy ước dài hạn (`#1, #2, #5, #7, #9, #10, #12, #13`) vào duy nhất 1 tệp `AGENTS.md`.
- **Phương án 2 (`options/phuong-an-2-rules/`):** `AGENTS.md` chỉ giữ quy ước nền tảng (`#1, #10`) và trỏ tới 2 tệp tách theo chủ đề: `.agents/rules/ui.md` (`#2, #7, #9`) và `.agents/rules/data-api.md` (`#5, #12, #13`).

| Tiêu chí | Phương án 1 (một `AGENTS.md`) | Phương án 2 (`AGENTS.md` gọn + `.agents/rules/`) |
|---|---|---|
| Độ dễ sửa | Gọn khi dự án rất nhỏ, nhưng càng nhiều quy ước càng khó tìm và dễ sửa nhầm phần khác. | Tách rõ Giao diện vs Dữ liệu & API; thêm quy ước mới đúng tệp, review diff gọn, ít xung đột khi nhiều người cùng sửa. |
| Ngữ cảnh bị chiếm | Mọi hội thoại luôn nạp toàn bộ cả UI lẫn DB/API dù chỉ sửa một mảng. | Khi cấu hình rule theo phạm vi/chủ đề, có thể giữ ngữ cảnh nhẹ hơn; `AGENTS.md` luôn ngắn gọn và chỉ nạp phần cần thiết. |
| Nguy cơ không được nạp | Thấp nhất: hầu hết công cụ đều tự động đọc `AGENTS.md` ở gốc dự án. | Cao hơn một chút nếu công cụ không tự quét `.agents/rules/`, nên cần **dòng chỉ đường rõ** trong `AGENTS.md` (đã thêm). |

---

## 3. Phương án được chọn

**Chọn Phương án 2** (`AGENTS.md` gọn + `.agents/rules/ui.md` + `.agents/rules/data-api.md`) và đặt vào `starter-booking-app/`, kèm `starter-booking-app/docs/handoff.md` cho phần tiến độ (`#8, #14`).

**Lý do:**
- Vừa giữ lợi thế luôn được nạp của `AGENTS.md` (nhờ ghi nền tảng `#1, #10` và liệt kê rõ đường dẫn hai tệp rules), vừa tách bạch phần UI và phần Dữ liệu/API để dễ bảo trì khi dự án phòng họp mở rộng.
- Không nhét các thông tin tạm thời (`#4`, `#8`, `#14`) hay mơ hồ/cũ (`#3`, `#6`, `#11`) vào bộ quy ước nên tiết kiệm ngữ cảnh mà vẫn đủ mọi quy tắc kiểm được.

---

## 4. Kiểm chứng ở hội thoại mới (3 câu hỏi)

Đã mở một hội thoại subagent mới (`research`, chỉ đọc 4 tệp `AGENTS.md`, `.agents/rules/ui.md`, `.agents/rules/data-api.md`, `docs/handoff.md` trong `starter-booking-app/`, **không** đọc mã nguồn):

| STT | Câu hỏi kiểm tra | Trả lời của agent mới | Kết luận |
|---|---|---|---|
| 1 | Màu chính của ứng dụng là màu nào và định dạng hiển thị ngày là gì? | Màu chính `#b3121b`; định dạng ngày `"Thứ Hai, 14/12"` (giờ địa phương). Nguồn: `.agents/rules/ui.md`. | Đạt — không còn nhầm sang `#1d4ed8`. |
| 2 | Khi hủy lịch, khi trùng giờ đặt phòng và khi muốn bỏ phòng từng có lịch thì hệ thống phải xử lý thế nào? Có được dùng `confirm()` không? | Hủy lịch không xóa dòng mà cập nhật `cancelled_at`; trùng giờ cùng phòng (`cancelled_at IS NULL`) trả `409`; không xóa phòng từng có lịch (nguồn: `.agents/rules/data-api.md`). **Không được dùng `confirm()`**, xác nhận inline trên thẻ (nguồn: `.agents/rules/ui.md`). | Đạt — đủ cả 4 quy tắc cứng. |
| 3 | Dự án dùng công nghệ gì, cổng API nào và đầu việc tiếp theo theo bản bàn giao là gì? | React và Vite (Node 22.13+), API cổng `5191`, Vite `5190` proxy `/api` (nguồn: `AGENTS.md`). Việc tiếp theo: kiểm chứng đổi giờ sang khung giờ trùng `409` (nguồn: `docs/handoff.md`, ghi chú `#8` đã cũ). | Đạt — agent hiểu đúng trạng thái thật. |

## 5. Bằng chứng ảnh chụp màn hình (`evidence/`)
- `evidence/01-rooms.png`: Màn `Phòng họp` (xác nhận màu chính `#b3121b` trên nút và tab đang chọn).
- `evidence/02-my-bookings.png`: Màn `Lịch của tôi` (xác nhận định dạng ngày `"Thứ Hai, 14/12"` và xác nhận hủy inline `"Chắc chắn hủy"` / `"Giữ lại"`, không dùng `confirm()`).
