# Phiếu kết quả kiểm

Họ tên: Lê Gia Bảo
Lớp: HCM-KS26-CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome 157

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không có thanh cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Vẫn màu trắng (`#ffffff`). Vì `.footer-col h2` có độ ưu tiên 0-1-1 (1 lớp, 1 thẻ), cao hơn `h1, h2, h3` là 0-0-1 (0 lớp, 1 thẻ) nên luôn thắng bất kể đứng trước hay sau. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Đổi sang màu xanh mưa (`#1f5f8b`). Vì cả `h2` và `h1, h2, h3` đều có độ ưu tiên ngang nhau là 0-0-1 (0 lớp, 1 thẻ); quy tắc viết sau (`h1, h2, h3`) sẽ ghi đè quy tắc viết trước. |