# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Trần Tuấn Anh  
Lớp: CNTT4

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.main-nav { display: block; }` và `.main-nav ul` (css/style.css, khoảng dòng 48–58) | Sửa | Menu bốn liên kết phải luôn hiện trên điện thoại; không thể dùng nút Menu nếu không có JavaScript. | Đối chiếu bảng yêu cầu: quy tắc gốc đặt `display: block`; danh sách dùng Flexbox theo cột. Đã bỏ nút Menu khỏi HTML. Chưa đo bằng DevTools. |
| `.filter-panel` (css/style.css, khoảng dòng 89 và 185) | Sửa | Khung lọc phải ẩn ở cả điện thoại và máy tính bảng, chỉ hiện từ 1024 px. | Quy tắc gốc là `display: none`; chỉ khối `@media (min-width: 1024px)` đặt `display: block`. Khối 768 px không bật khung lọc. Chưa kiểm tra chế độ thiết bị thực tế. |
| `.add-link` (css/style.css, khoảng dòng 135–146) | Sửa | Nút cũ chỉ có đệm dọc 4 px và chữ 14 px nên không đạt chiều cao chạm 44 px. | Đã đặt `min-height: 44px`, cỡ chữ 1rem và `line-height: 1.6`; chiều cao tối thiểu theo CSS là 44 px. Chưa đo Computed trong DevTools. |
| Nút `.menu-button` (index.html, trước đây ở dòng 14) | Loại bỏ | Nút chỉ hiển thị chữ Menu nhưng không có JavaScript nên không mở được menu; đề yêu cầu không dùng JavaScript. | Đối chiếu HTML: đã xóa nút; bốn liên kết điều hướng nằm trực tiếp trong `nav` và luôn hiển thị theo quy tắc CSS gốc. |
| `.product-grid` (css/style.css, khoảng dòng 109–113) | Giữ | Flexbox, xuống dòng và khoảng cách 16 px đúng thiết kế; thay đổi số cột qua `flex-basis` của thẻ. | Mã nguồn có `display: flex`, `flex-wrap: wrap`, `gap: 16px`; thẻ cơ sở 100%, từ 768 px là 40%, từ 1024 px là 30%. Đây là đối chiếu quy tắc CSS, chưa phải số thẻ đo thực tế trên màn hình. |
| `img` (css/style.css, khoảng dòng 24–27) | Giữ | Ảnh cần co theo hộp chứa và giữ tỷ lệ. | Mã nguồn có `max-width: 100%` và `height: auto`; cả sáu ảnh vẫn giữ thuộc tính `width="480"` và `height="360"` trong HTML. |
| `.footer-col` (css/style.css, khoảng dòng 103–105) | Giữ | Ba cột chân trang cần co giãn và tự xuống dòng khi không đủ chỗ. | Mã nguồn có `display: flex`, `flex-wrap: wrap`, `gap: 24px` ở hộp cha và `flex: 1 1 200px` ở mỗi cột. Chưa đo kích thước thực tế trong DevTools. |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, đo kích thước, chế độ thiết bị) | So với yêu cầu ở từng bề rộng |
|---|---|---|---|---|
| Menu bị ẩn trên điện thoại và nút Menu không hoạt động (HTML/CSS) | Không xác định được trạng thái hiển thị và chức năng tương tác | Không phát hiện lỗi HTML chỉ vì menu bị ẩn | Có thể thấy `display` trong Styles/Computed và kiểm tra thao tác nút | Có; yêu cầu ghi rõ bốn liên kết luôn hiện và không dùng JavaScript |
| Khung lọc hiện từ 768 px thay vì 1024 px (CSS) | Không xác định được bố cục theo yêu cầu riêng của trang | Không phát hiện lỗi cú pháp CSS | Có thể xem quy tắc thắng trong Styles/Computed ở 768 và 1024 px | Có; bảng yêu cầu quy định khung lọc ẩn ở 768 px, hiện ở 1024 px |
| Nút Thêm vào giỏ thấp hơn 44 px (CSS) | Không đo chiều cao vùng chạm | Không phát hiện lỗi CSS | Có thể đo chiều cao thực tế trong Computed/Box Model | Có; yêu cầu vùng chạm cao và rộng tối thiểu 44 px |
| Ảnh co giãn theo hộp chứa (CSS/HTML) | Có thể kiểm quy tắc ảnh chung | Có thể phát hiện lỗi cú pháp/thuộc tính HTML, không đánh giá đầy đủ cách ảnh co theo bố cục | Có thể đo kích thước ảnh ở từng bề rộng | Có; yêu cầu ảnh không rộng hơn hộp chứa và giữ tỷ lệ |

## Việc dùng AI

- Tôi đã hỏi: AI rà soát HTML/CSS theo bảng thiết kế, chỉ ra các điểm sai và đề xuất cách sửa trong phạm vi Session 01–11.
- Đề xuất tôi giữ: luôn hiện menu trên điện thoại, chỉ hiện khung lọc từ 1024 px, tăng vùng chạm nút Thêm vào giỏ lên tối thiểu 44 px. Tôi đã đối chiếu các quy tắc CSS sau khi sửa với bảng yêu cầu và mã nguồn.
- Đề xuất tôi loại: giữ nút Menu để mở/đóng điều hướng, vì nút không hoạt động nếu không có JavaScript và đề cấm JavaScript.
- Giới hạn kiểm chứng: trong phiên này chưa chạy được `python kiem_tra.py`, chưa gửi HTML/CSS tới W3C Validator và chưa thao tác DevTools để đo tại 390, 768, 1024, 1280 px hoặc kéo từ 320 đến 1400 px. Vì vậy không ghi nhận các công cụ đó đã đạt; cần thực hiện các bước này trước khi nộp.
