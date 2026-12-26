# SOURCES.md — Giai đoạn 0: Xác minh nguồn

Ngày kiểm tra tài liệu: 2026-12-26. Mọi thông tin dưới đây đọc từ tài liệu/điều khoản công khai. **Chưa có dữ liệu live nào**, vì chưa có ACCESSTRADE API key (xem mục "Trạng thái nghiệm thu").

## 1. AccessTrade (nguồn ưu tiên)

### 1.1 Endpoint voucher (đã xác minh trong tài liệu)

| Mục | Giá trị | Nguồn |
|---|---|---|
| Base URL | `https://api.accesstrade.vn` | [Authentication](https://developers.accesstrade.vn/api-publisher-vietnamese/authentication.md) |
| Xác thực | Header `Authorization: Token <access_key>` (có dấu cách). Key lấy tại `pub.accesstrade.vn/accounts/profile` | như trên |
| Danh sách voucher | `GET /v1/offers_informations/coupon` | [Tìm kiếm danh sách KM](https://developers.accesstrade.vn/api-publisher-vietnamese/lay-thong-tin-vouchers-coupons-deals/tim-kiem-danh-sach-thong-tin-khuyen-mai.md) |
| Voucher hot | `GET /v1/offers_informations/coupon_hot` (`date`=1 tuần, 2 tháng; `limit`) | cùng trang |
| Danh sách từ khóa | `GET /v1/offers_informations/keyword_list` | cùng trang |
| Danh sách merchant | `GET /v1/offers_informations/merchant_list` | cùng trang |
| Ngành voucher | `GET /v1/offers_informations/list_category_coupons` | cùng trang |
| Offer tổng quát (không chỉ voucher) | `GET /v1/offers_informations` (`coupon`=1 để lọc có mã; `status`=1 còn hiệu lực; `scope`=expiring) | [Get promotional information](https://developers.accesstrade.vn/api-accesstrade-tai-lieu-tich-hop/get-promotional-information) |

**Tham số `/offers_informations/coupon`** (theo tài liệu): `keyword` (UID từ khóa), `merchant` (UID nhà cung cấp), `limit`, `page`, `is_next_day_coupon` (bool: sắp diễn ra / đang diễn ra).

**Mâu thuẫn trong tài liệu cần kiểm chứng bằng key thật:** trang chi tiết `…/coupon` ghi tham số bắt buộc là `icon_text` (từ khóa), còn trang `tim-kiem-danh-sach-thong-tin-khuyen-mai` ghi `keyword`. Chưa rõ tên nào được server chấp nhận.

### 1.2 Trường dữ liệu voucher (theo tài liệu, mẫu lưu tại `fixtures/accesstrade_coupon_DOC_SAMPLE.json`)

Cấp offer: `id`, `name`, `merchant`, `campaign_id`, `campaign_name`, `content` (mô tả đầy đủ), `link` (URL khuyến mãi), `prod_link` (affiliate link), `start_date`, `end_date` (dạng `Sat, 02 Oct 2021 23:58:00 GMT`), `time_left`, `status` (1/0), `percentage_used`, `min_spend`, `max_value`, `discount_value`, `discount_percentage`, `coin_cap`, `coin_percentage`, `categories[]`, `image`, `banner[]`, `is_hot`, `register`, `shop_id`.

Cấp coupon (`coupons[]`): `coupon_code`, `coupon_desc`.

Ánh xạ sang schema Offer của dự án:

| Schema Offer | Trường AccessTrade | Ghi chú |
|---|---|---|
| source | cố định `accesstrade` | |
| merchant | `merchant` | ví dụ `shopee` |
| code | `coupons[].coupon_code` | một offer có thể có nhiều mã → tách nhiều bản ghi |
| mô tả | `name` + `coupons[].coupon_desc` | **không** lưu nguyên `content` (xem điều khoản Điều 16) |
| mức giảm | `discount_value`, `discount_percentage`, `max_value` | cần kiểm tra khi có dữ liệu thật |
| đơn tối thiểu | `min_spend` | |
| bắt đầu / hết hạn | `start_date` / `end_date` | định dạng RFC 1123 |
| link | `prod_link` (affiliate) | không sửa tham số tracking (xem Điều 10.10.10) |
| first_seen_at | tự sinh | không có trong API |

**Dấu hiệu chất lượng:** `percentage_used` (% lượt đã dùng) có thể dùng để ưu tiên; không thấy trường "mã còn hiệu lực đã được kiểm tra" → vẫn cần nút báo "Mã hết/sai" như roadmap.

### 1.3 Giới hạn và rate limit

- **30 request/phút** — theo thông báo chính thức của AccessTrade từ 22/03/2018 ([Help center](https://help.accesstrade.vn/thong-bao-gioi-han-tan-suat-goi-api/)). Vượt ngưỡng trả HTTP 400 "You hit the rate limit", nên đợi 1 phút. *Thông báo đã cũ — cần xác nhận lại với key thật.*
- Một số endpoint khác ghi giới hạn riêng: `/v1/transactions`, `/v1/order-products` = 10 request/phút (không dùng cho collector voucher).
- `/v1/offers_informations/multi_link_2_coupons`: tối đa 5 URL/request, 30 request/phút.
- Mã lỗi: 400 (sai request/rate limit), 401 (key sai), 403 (không có quyền), 404, 405 ([Errors](https://developers.accesstrade.vn/api-publisher-vietnamese/errors.md)).
- Không thấy quy định số trang tối đa hay giới hạn tổng số lượt/ngày trong tài liệu đã đọc.

### 1.4 Điều khoản — điểm ảnh hưởng đến sản phẩm

Nguồn: [Điều khoản sử dụng dành cho đối tác (v5, cập nhật 04/11/2026)](https://accesstrade.vn/dieu-khoan-su-dung/). Đây là điều khoản **mạng lưới liên kết** (publisher), không phải điều khoản API riêng. Chưa thấy điều khoản API riêng trong tài liệu developers.

| Điều | Nội dung | Tác động |
|---|---|---|
| 10.5 | Phải thông báo rõ tính chất quảng cáo / tiếp thị liên kết | Tin nhắn Telegram phải ghi "đây là link tiếp thị liên kết" (đã có trong roadmap) |
| 10.6, 10.10.8 | Cấm phân phối thông tin **không đầy đủ, lỗi thời, sai lệch** gây hại nhà quảng cáo | Phải đánh dấu hết hạn nhanh; mã hỏng phải gỡ/đánh dấu |
| 10.10.10 | Cấm chặn/can thiệp truyền dữ liệu tham số giới thiệu | Không sửa `prod_link`/`link` |
| 10.10.2 | Cấm tự động thu thập thông tin người dùng | Bot không thu thập dữ liệu người dùng cuối ngoài danh sách theo dõi |
| 10.10.5 | Cấm gạ gẫm khách bấm link | Tin nhắn trung tính, không thúc ép |
| **16** | Chỉ dùng nội dung quảng cáo trong phạm vi được cho phép; **cấm sao chép, in ấn, xuất bản, phân bố rộng rãi cho công chúng** nếu không được phép | **RỦI RO CHƯA RÕ.** Bot gửi mã vào kênh Telegram công khai có thể là "phân bố rộng rãi". Cần xác nhận bằng văn bản với AccessTrade (và nhà quảng cáo Shopee) trước khi phát công khai |
| 10.10 (cuối) | Không dùng hệ thống để phân phối thông tin sai lệch | như trên |
| 17, 26.2 | AccessTrade có thể thay đổi/ngừng dịch vụ bất kỳ lúc nào; sửa đổi có hiệu lực sau 15 ngày thông báo | Rủi ro phụ thuộc nền tảng; cần theo dõi thông báo |
| Quy định xử phạt | Publisher vi phạm có thể bị hủy đơn/hoa hồng, khóa tài khoản (áp dụng từ 04/11/2026) | Không để bot gửi nội dung sai |

Ngoài ra, mục 10 cấm: "Phân phối thông tin không đầy đủ, lỗi thời hoặc sai lệch" và "Trang mạng chứa đựng số lượng lớn đường dẫn" (Điều 2.12, đối với trang web publisher). Bot phát tán theo kênh cần tuân thủ cả hai.

### 1.5 Điều khoản chưa rõ — **cần người quyết định** (theo roadmap, phải dừng và hỏi)

1. Có được đăng mã voucher + mô tả lên kênh Telegram công khai không (Điều 16)? Đề xuất: chỉ gửi **tên, mức giảm, ngày hết hạn, link affiliate, mã** (không copy nguyên văn `content`), và hỏi AccessTrade bằng văn bản.
2. Có yêu cầu đăng ký làm publisher với kênh Telegram như một "Trang mạng Bên B" không? Điều 3 và 10 nói về đăng ký trang mạng; chưa rõ với bot/kênh chat.
3. Điều khoản xử phạt đính kèm (Điều 11) dẫn tới trang khác; đã đọc và ghi nhận ở trên.

## 2. Shopee Affiliate Open API (nguồn thứ 2, chưa kiểm chứng)

- Trang chính thức `affiliate.shopee.vn/open_api/list` **yêu cầu đăng nhập**, nên chưa đọc được tài liệu gốc. Không thể xác nhận chi tiết qua trang này.
- Theo tài liệu cộng đồng (không chính thức), endpoint là `POST https://open-api.affiliate.shopee.vn/graphql`, xác thực `Authorization: SHA256 Credential=<AppId>, Timestamp=<unix s>, Signature=<sha256(AppId+Timestamp+body+Secret)>`. Các query: `productOfferV2`, `shopOfferV2`, `shopeeOfferV2` (campaign chính thức, có `periodStartTime/EndTime`), `generateShortLink`, `conversionReport`.
- **Kết luận sơ bộ: không thấy trường mã voucher (coupon code) trong `productOfferV2`, `shopOfferV2` hay `shopeeOfferV2`** theo tài liệu cộng đồng. `shopeeOfferV2` là campaign, có thể có "offerName" nhưng không phải mã. → Shopee Open API **chưa đủ** để làm nguồn voucher có mã. Phải xác nhận với Shopee Affiliate support.
- Shopee API cũng yêu cầu được duyệt tài khoản và cấp AppId/Secret (cần người đăng ký).
- Mã lỗi cộng đồng ghi: 10020 Invalid signature, 10030 rate limit, 10035 no API access.

## 3. Nguồn đã loại / không dùng

- Cào trang Shopee/Lazada: bị loại theo ràng buộc của roadmap (captcha, robots/ToS).
- API nội bộ, cookie, tài khoản người dùng: bị loại.
- Các repo GitHub bên thứ ba (bot voucher, SDK) chỉ dùng để đối chiếu, không dùng làm nguồn dữ liệu.

## 4. Trạng thái nghiệm thu Giai đoạn 0

| Tiêu chí | Kết quả |
|---|---|
| Đọc tài liệu AccessTrade, ghi trường dữ liệu, giới hạn, quyền phát lại | ✅ (file này) |
| Lưu response mẫu vào `fixtures/` | ✅ **Chỉ là mẫu từ tài liệu**, không phải live |
| Có dữ liệu **thật** từ ít nhất 1 nguồn, đúng ngách | ❌ **Chưa.** Cần `ACCESSTRADE_API_KEY` |
| Đúng ngách (voucher Shopee) | ❓ Chưa kiểm chứng. Tài liệu cho thấy có `merchant=shopee` và coupon, nhưng số lượng/độ mới thật chưa biết |
| Nếu dữ liệu nghèo hoặc trễ → dừng và báo cáo | Chưa đến bước này |

**Việc cần người làm (theo roadmap, không tự làm được):**
1. Đăng ký tài khoản publisher AccessTrade và lấy access key (`pub.accesstrade.vn/accounts/profile`). Cung cấp qua file `.env` (`ACCESSTRADE_API_KEY=`), **không** dán vào chat.
2. Xác nhận bằng văn bản với AccessTrade về việc đăng mã công khai trên Telegram (mục 1.5).
3. (Tùy chọn) Đăng ký Shopee Affiliate Open API để kiểm tra có mã voucher hay không.
