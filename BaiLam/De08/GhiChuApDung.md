# Đề 08: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 9; hệ thống QLST.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G04 | [SuaDanhMuc](../../TaiLieuOnThi/TheoNhom/G04SuaThongTin/SuaDanhMuc.md) | FormSuaDanhMuc; SuaDanhMucController |
| B | G06 | [DatHangQuaGio](../../TaiLieuOnThi/TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md) | FormDatHangQuaGio; DatHangQuaGioController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng nhân viên sửa thông tin mặt hàng: chọn menu quản lí mặt hàng → chọn 
chức năng sửa thông tin mặt hàng → tìm mặt hàng theo tên để sửa → nhập thông tin 
mặt hàng và click sửa → hệ thống lưu thông tin vào SDL và thông báo thành công.
 hức năng khách hàng đặt hàng trực tuyến: chọn đặt hàng → Lặp các bước sau cho hết 
hàng đặt: chọn tìm mặt hàng theo tên → nhập số lượng → lặp đến khi hết các mặt hàng 
thì vào giỏ hàng submit → báo lưu đơn hàng thành công.
