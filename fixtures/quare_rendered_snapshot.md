# Ảnh chụp nội dung đã render của https://quare.vn/ (2026-12-26)

**KHÔNG PHẢI HTML thô.** Nội dung này lấy qua công cụ đọc trang (đã render ra markdown), dùng để đối chiếu. Parser của Giai đoạn 2 phải dựa trên `fixtures/quare.html` do chủ bot lưu từ trình duyệt (xem PROGRESS.md).

Trang ghi: "45 mã còn hạn", "Đang hiện 12/45 mã". Chỉ 12 mã có trong bản này.

| # | Mã | Mức giảm | Tối đa | Đơn tối thiểu | Còn lại | HSD | Loại (theo tiền tố mã) |
|---|---|---|---|---|---|---|---|
| 1 | SPLDEC0131A | 150K | 150K | (không hiện) | 57% | 23:59 31/12 | không rõ |
| 2 | DEC26ID6 | 29% | 10K | 10K | 9% (Sắp hết lượt) | 23:59 31/12 | không rõ |
| 3 | DEC26ID16 | 35% | 25K | 20K | 24% | 23:59 31/12 | không rõ |
| 4 | VIDEO-1562893851725824 | 22% | 500K | 300K | 54% | 23:59 31/12 | video |
| 5 | VIDEO-1562893883707392 | 22% | 500K | 300K | 90% | 23:59 31/12 | video |
| 6 | VIDEO-1562893884231680 | 25% | 150K | 100K | 61% | 23:59 31/12 | video |
| 7 | LIVE-1562925845876736 | 25% | 150K | 200K | 32% | 23:59 31/12 | live |
| 8 | VIDEO-1562925854527488 | 25% | 500K | 1 triệu | 25% | 23:59 31/12 | video |
| 9 | VIDEO-1562928664186880 | 20% | 700K | 850K | 3% (Sắp hết lượt) | 23:59 31/12 | video |
| 10 | VIDEO-1562928673099776 | 20% | 1.2 triệu | 1.2 triệu | 3% (Sắp hết lượt) | 23:59 31/12 | video |
| 11 | LIVE-1562928681226240 | 20% | 700K | 850K | 4% (Sắp hết lượt) | 23:59 31/12 | live |
| 12 | LIVE-1562928681357312 | 20% | 1.2 triệu | 1.2 triệu | 3% (Sắp hết lượt) | 23:59 31/12 | live |

Ghi chú:
- Có thể thấy 3 nhóm tiền tố: `VIDEO-`, `LIVE-` và mã không tiền tố. Có thể dùng để phân loại "video / live / khác" trong `/loc`, nhưng cần xác nhận với HTML thật.
- Trường "Đơn tối thiểu" ở mục 1 không hiện trên bản render; mục 2–3 có "Đơn từ" riêng và "Tối đa" riêng.
- Mã 2 và 3 có tiền tố `DEC26ID` không rõ ý nghĩa; không đoán.
- Có trạng thái "Sắp hết lượt" tách khỏi % lượt còn lại.
- Có thể có mã "Sắp mở" (theo phần hướng dẫn trang): cần xem trong HTML.
