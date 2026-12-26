# PROGRESS.md

## Roadmap v2 — Bot Telegram báo mã giảm giá (bản cá nhân)

### Giai đoạn 0: Kiểm tra nguồn — CHƯA ĐẠT, CHỜ CHỦ BOT

Ngày: 2026-12-26

**Đã kiểm tra:**
- `https://quare.vn/robots.txt`: `User-agent: *` / `Allow: /`. Cho phép. Có sitemap `https://quare.vn/sitemap.xml`.
- `https://quare.vn/terms.html` (cập nhật 22/10/2026): không cấm đọc tự động một cách rõ ràng. Mục 2 nói mã do sàn/người bán quyết định, có thể hết hiệu lực bất kỳ lúc nào; không bảo đảm mã còn dùng được. Mục 5: sao chép hoặc dùng lại nội dung phải tuân thủ quyền chủ sở hữu. Đây là phạm vi cá nhân nên chưa thấy mâu thuẫn.
- HTML / JavaScript: đọc bản render cho thấy mã nằm trong nội dung trang (không cần thao tác). **Chưa xác nhận được trên HTML thô**, vì sandbox không truy cập được quare.vn (chỉ cho phép github, npm, pypi; curl bị lỗi SSL/kết nối).
- Tách mã thủ công từ bản render: **12 mã** (xem `fixtures/quare_rendered_snapshot.md`). Đủ tiêu chí ≥5 mã, nhưng đây không phải file HTML.

**Thiếu để đạt nghiệm thu:**
1. `fixtures/quare.html`: chủ bot lưu trang từ trình duyệt (Ctrl+S, hoặc copy "View page source"). Cần lưu cả trang đầu tiên.
2. Trang chỉ hiện **12/45 mã**. Cần xác nhận: 33 mã còn lại có nằm trong HTML ban đầu không, hay chỉ tải khi bấm "xem thêm"/cuộn (JavaScript hoặc endpoint nội bộ). Nếu tải bằng endpoint nội bộ thì **không được** gọi (ràng buộc v2). Khi đó cần chọn: chỉ dùng 12 mã có trong HTML, hoặc dừng nguồn này.
3. Mở `https://quare.vn/robots.txt` trực tiếp từ máy chủ bot để xác nhận (đã kiểm tra qua công cụ đọc trang, nhưng roadmap yêu cầu chủ bot làm).

**Test:** chưa có code. Chưa có test nào cho parser (Giai đoạn 2 mới làm).

### Lưu ý cho các giai đoạn sau
- Rate limit: tối đa 1 lần đọc quare.vn mỗi 5 phút (đã ghi vào thiết kế).
- Token Telegram vào `.env` (đã chặn bằng `.gitignore`).
- Khóa theo chat ID của chủ bot.
