# Yêu cầu bạn Huy đã gửi cho trợ lý AI

Huy chép nguyên văn yêu cầu dưới đây vào một trợ lý AI, nhận về `index.html`, `css/style.css` nằm cạnh tệp này (thư mục `images` do Huy tự chép vào). Cửa hàng, sản phẩm và mọi tên trong bài là hư cấu.

> Viết giúp mình trang chủ cho ki-ốt "Mũ Xinh Đi Học" (bán mũ bảo hiểm và phụ kiện cho sinh viên). Chỉ dùng HTML và một tệp CSS ngoài `css/style.css`, không JavaScript, không thư viện ngoài, chỉ Google Fonts. Dàn trang bằng Flexbox, viết theo hướng ưu tiên điện thoại trước (mobile-first): quy tắc gốc cho điện thoại, hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)`; không max-width, không Grid, không float. Trang có: phần đầu trang (logo chữ, menu bốn liên kết "Mũ bảo hiểm", "Cửa hàng", "Đổi trả", "Liên hệ", nút "Giỏ hàng (0)"); tiêu đề trang và một đoạn giới thiệu; khung lọc sản phẩm (biểu mẫu tĩnh: kiểu mũ, cỡ mũ, nút Lọc); mục "Mũ bán chạy" sáu thẻ (ảnh 480 x 360, tên, giá, nút "Thêm vào giỏ"); chân trang ba cột "Cửa hàng", "Đổi trả", "Liên hệ". Đặt tên lớp tiếng Anh theo vai trò: `site-header`, `logo`, `main-nav`, `cart-link`, `page-layout`, `filter-panel`, `products`, `product-grid`, `product-card`, `product-name`, `product-price`, `add-link`, `site-footer`, `footer-columns`, `footer-col`. Làm đúng bản thiết kế sau:

## Bản thiết kế của trang

| Tên màu | Mã | Dùng cho |
|---|---|---|
| Nền trang | `#fbf8f4` | nền cả trang |
| Chữ chính | `#2b2118` | chữ thân bài, chữ nút Giỏ hàng |
| Xanh rừng (màu chính) | `#2e6b3f` | tiêu đề, logo, chữ liên kết menu, nền nút Thêm vào giỏ |
| Xanh nhạt | `#eaf3ec` | nền liên kết menu |
| Vàng mũ | `#f2c14e` | nền nút Giỏ hàng |
| Đỏ đất | `#a23b14` | giá |
| Trắng | `#ffffff` | nền phần đầu trang, thẻ, khung lọc; chữ nút Thêm vào giỏ |
| Nền chân trang | `#2b2118` | nền chân trang, chữ chân trang `#f1e9df` |

Phông: Nunito Sans (Google Fonts) độ đậm 400 và 700, danh sách dự phòng `'Nunito Sans', Arial, sans-serif`.

| Bề rộng | Yêu cầu |
|---|---|
| Mọi bề rộng | Ảnh không rộng hơn hộp chứa, giữ tỷ lệ. Mọi liên kết menu, nút Giỏ hàng, nút Thêm vào giỏ là vùng chạm **cao và rộng từ 44 px**. **Từ 320 px trở lên trang không cuộn ngang**. Không có nút nào cần JavaScript mới chạy. Chữ trên mọi nền đạt tương phản từ 4,5 : 1 |
| Điện thoại (quy tắc gốc) | Phần đầu trang xếp dọc: logo, **menu bốn liên kết xếp dọc luôn hiện**, nút Giỏ hàng; khung lọc **ẩn**; lưới sản phẩm một thẻ mỗi dòng (hàng ngang, xuống dòng, khoảng cách 16px; thẻ kích thước cơ sở 100%, hệ số giãn 1); nội dung chính đệm 16px; chân trang ba cột co giãn (cơ sở 200px) |
| Máy tính bảng (từ 768 px) | Lưới hai thẻ mỗi dòng (cơ sở 40%); nội dung chính đệm 24px 32px; **khung lọc vẫn ẩn**; phần đầu trang vẫn xếp dọc |
| Máy tính (từ 1024 px) | Phần đầu trang một hàng (logo trái, menu giữa, giỏ hàng phải, căn giữa dọc), menu xếp hàng ngang; **khung lọc hiện** bên trái, rộng 220px, không co giãn; mục sản phẩm lấp phần còn lại; lưới ba thẻ mỗi dòng (cơ sở 30%) |
