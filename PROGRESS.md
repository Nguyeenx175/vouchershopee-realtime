# PROGRESS.md

## Giai đoạn 0: Xác minh nguồn — ĐANG CHỜ NGƯỜI (chưa đạt nghiệm thu)

Ngày: 2026-12-26

### Đã làm
- Đọc tài liệu AccessTrade (developers.accesstrade.vn): xác thực, endpoint `/v1/offers_informations/coupon`, `coupon_hot`, `merchant_list`, trường dữ liệu, mã lỗi.
- Đọc điều khoản đối tác AccessTrade v5 (cập nhật 04/11/2026) và quy định xử phạt publisher. Chi tiết và điểm rủi ro trong `SOURCES.md`.
- Kiểm tra Shopee Affiliate Open API: trang chính thức yêu cầu đăng nhập; tài liệu cộng đồng cho thấy chưa có trường mã voucher.
- Lưu mẫu response từ tài liệu: `fixtures/accesstrade_coupon_DOC_SAMPLE.json` (**không phải live**; đã kiểm tra JSON hợp lệ).
- Tạo `SOURCES.md`, `.gitignore` (chặn `.env`, dữ liệu, file DB).

### Test
- Chưa có test. Giai đoạn 0 là nghiên cứu nguồn; không có code. Kiểm tra duy nhất: `json.load` của fixture → hợp lệ.

### Chưa đạt nghiệm thu, cần người
1. **ACCESSTRADE_API_KEY** — cần người đăng ký và cung cấp qua `.env`. Không có key → không lấy được dữ liệu live → không thể đo "đúng ngách" và "độ trễ".
2. **Quyền đăng mã công khai trên Telegram** (Điều 16 điều khoản AccessTrade) — điều khoản chưa rõ, cần xác nhận bằng văn bản trước khi triển khai Giai đoạn 2.
3. Shopee Affiliate: chưa xác nhận có mã voucher hay không (cần AppId/Secret hoặc hỏi support).

### Mở rộng nghiên cứu sau khi có key
- So sánh `/coupon` với `icon_text` vs `keyword` (mâu thuẫn tài liệu).
- Đo rate limit thật (tài liệu ghi 30 req/phút, nguồn 2018).
- Lưu response thật vào `fixtures/` (ẩn key, không ghi token).
