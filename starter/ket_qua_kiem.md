# Phiếu kết quả kiểm

Họ tên: Nguyễn Ngọc Tú
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome 159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106/106 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; ẩn; 1 thẻ |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; ẩn; 2 thẻ |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Một hàng; 220 px; 4 thẻ; 45.6 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Một hàng; hiện; 4 thẻ |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | không |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | Thắng: `flex-basis: 20%` (`@media (min-width: 1024px)`); bị gạch: `flex-basis: 40%` (`@media (min-width: 768px)`) và `flex: 1 1 100%` |
