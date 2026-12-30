# S12-B06 [Giỏi] Phản biện trang ưu tiên điện thoại do AI sinh cho ki-ốt Mũ Xinh Đi Học

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút, chia 2 lượt · Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng bằng công cụ và ghi vào nhật ký)
- Kiến thức: soát một trang do AI viết bằng kiến thức Session 01 đến Session 11 (thẻ ngữ nghĩa, biểu mẫu; màu, chữ, bộ chọn, Google Fonts; mô hình hộp, `rem`; Flexbox; thẻ viewport, truy vấn phương tiện, ưu tiên điện thoại trước), vùng chạm 44 px và ẩn hiện bằng `display`

Tệp phát: `S12_B06.zip`, giải nén rồi mở thư mục `S12_B06/bai_06` (link tải gắn trên LMS)

## 1. Bối cảnh

Bạn Huy cùng lớp làm trang chủ cho ki-ốt "Mũ Xinh Đi Học" bán mũ bảo hiểm trước cổng phụ của trường. Huy gửi cho một trợ lý AI yêu cầu kèm bản thiết kế, dặn rõ viết ưu tiên điện thoại trước, và nhận về `index.html`, `css/style.css`. Mở trên máy tính thấy đẹp, Huy định gửi đường dẫn cho chủ ki-ốt, nhưng nhờ bạn soát trước theo đúng yêu cầu đã gửi. Ki-ốt và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

Thư mục `phan_bien_ma_ai/` (bạn làm ngay trong thư mục này):

- `yeu_cau_gui_ai.md`: yêu cầu và bản thiết kế Huy đã gửi cho AI. Chỉ đọc.
- `index.html`, `css/style.css`: trang AI viết. Trang có một số vấn đề thuộc phạm vi Session 01 đến 11 và vùng chạm, ẩn hiện bằng `display`; đề không nói bao nhiêu và ở đâu. Phần lớn trang là đúng.
- `images/`: ảnh của trang.
- `nhat_ky.md`: mẫu nhật ký giữ - sửa - loại bỏ, có sẵn một dòng ví dụ.
- `kiem_tra.py`: script kiểm quy tắc chung của môn (cần thư mục `cong_cu` nằm cạnh `bai_06`).

## 3. Việc cần làm

**Chia lượt làm.** Bài dài nên làm thành 2 lượt, mỗi lượt không quá 30 phút; xong lượt nào lưu lại lượt đó, nghỉ rồi làm tiếp.

| Lượt | Phút | Làm | Dừng được khi |
|---|---|---|---|
| 1 | 25 | Bước 1, 2: soát bằng bốn nguồn, sửa trong tệp | Script đạt hết, trang đúng yêu cầu ở bốn bề rộng |
| 2 | 20 | Bước 3, 4, 5: viết nhật ký, điền bảng công cụ | Nhật ký đủ 6 dòng |

1. Dùng đủ bốn nguồn bằng chứng: script (`python kiem_tra.py` trong thư mục `phan_bien_ma_ai`), trình kiểm W3C cho HTML và CSS, DevTools (ngăn Styles và Computed, đo kích thước, chế độ thiết bị ở 390, 768, 1024, 1280 px và kéo từ 320 px tới 1400 px), và so trang với từng dòng của bảng trong `yeu_cau_gui_ai.md` ở từng bề rộng. Mỗi công cụ thấy một phần khác nhau; có vấn đề chỉ một công cụ thấy.
2. Với mỗi vấn đề: chỉ ra dòng trong tệp, nêu hậu quả với khách ở bề rộng nào, sửa ngay trong tệp.
3. Ghi nhật ký giữ - sửa - loại bỏ vào `nhat_ky.md`: ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn bạn đã soát và thấy đúng. Cột bằng chứng ghi điều công cụ báo hoặc số bạn đo được (kèm bề rộng màn hình lúc đo), không ghi "em thấy". Vừa soát vừa ghi nháp để lượt 2 chỉ còn chép lại.
4. Điền bảng "Công cụ nào thấy vấn đề nào" trong `nhat_ky.md`.
5. Nếu có nhờ AI: ghi ở cuối nhật ký bạn đã hỏi gì, đề xuất nào giữ, đề xuất nào loại và vì sao.

## 4. Kết quả mong đợi

- Trang đúng từng dòng của bảng yêu cầu ở 390, 768, 1024, 1280 px.
- Trình kiểm W3C: 0 lỗi, 0 cảnh báo cho HTML; 0 lỗi cho CSS.
- Không bề rộng nào từ 320 đến 1400 px có thanh cuộn ngang; nội dung của trang không mất câu nào.
- `python kiem_tra.py` báo mọi mục đạt. Script đạt hết chưa có nghĩa là trang đã ổn: nó chỉ kiểm quy tắc chung của môn, không biết yêu cầu Huy đã gửi, không đo chiều cao thật hay vị trí các khối.

## 5. Tự kiểm trước khi nộp

- Chạy lại `python kiem_tra.py`, gửi lại hai tệp tới trình kiểm W3C, kiểm lại ở cả bốn bề rộng và kéo bề rộng sau khi sửa.
- Mỗi thay đổi trong tệp có một dòng nhật ký.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `phan_bien_ma_ai` (nằm trong `bai_06`).
2. Chọn Terminal > New Terminal.
3. Gõ `python kiem_tra.py` rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py`; macOS thử `python3 kiem_tra.py`.

Lỗi thường gặp:

- Chỉ sửa điều script báo rồi dừng.
- Sửa một vấn đề bố cục bằng con số "cho vừa" ở một bề rộng: đúng ở 1280 px, lệch ở 390 px.
- Thêm JavaScript hay thuộc tính chưa học cho một nút trên trang: môn không dùng JavaScript; nếu một chức năng cần JavaScript, bỏ chức năng đó và làm cách khác đạt yêu cầu. Nhờ AI viết lại cả tệp rồi nộp.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S12_B06` (ví dụ `CNTT1_IT104_S12_B06`). Ở gốc kho có thư mục `phan_bien_ma_ai` gồm `index.html`, `css/style.css` đã sửa, `images/`, `nhat_ky.md`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
