# Đề 13: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 14; hệ thống CineMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G03 | [ThemDanhMuc](../../TaiLieuOnThi/TheoNhom/G03ThemMoi/ThemDanhMuc.md) | FormThemDanhMuc; ThemDanhMucController |
| B | G08 | [MuaVeTrucTuyen](../../TaiLieuOnThi/TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md) | FormMuaVeTrucTuyen; MuaVeTrucTuyenController |


## Điểm phải giữ của đề

Phim được dùng chung giữa thêm phim và bán vé. Bán vé còn cần SuatChieu, Ghe và chứng từ; không dùng duy nhất Phim để trả lời cả bài.

**Lớp dùng chung:** Phim.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng nhân viên thêm thông tin phim: chọn menu quản lí thông tin phim → chọn 
chức năng thêm thông tin phim → nhập thông tin phim và click thêm → hệ thống báo 
thành công.
 hức năng khách hàng mua vé trực tuyến: chọn menu mua vé → chọn phim từ danh 
sách → chọn giờ xem → chọn ghế → Nhập mã thẻ khách hàng thân thiết (nếu có) và xác 
nhận mua vé → thanh toán → hệ thống in vé và hóa đơn.
