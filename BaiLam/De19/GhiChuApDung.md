# Đề 19: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 20; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G04 | [SuaDanhMuc](../../TaiLieuOnThi/TheoNhom/G04SuaThongTin/SuaDanhMuc.md) | FormSuaDanhMuc; SuaDanhMucController |
| B | G06 | [DatMonTheoBan](../../TaiLieuOnThi/TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md) | FormDatMonTheoBan; DatMonTheoBanController |


## Điểm phải giữ của đề

MonAn dùng chung. PhieuGoiMon phải gắn DatBan của khách; không biến thành giỏ hàng mua sản phẩm không có bàn.

**Lớp dùng chung:** MonAn.

## Quy ước đã chọn

- Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng nhân viên sửa thông tin món ăn: chọn menu quản lí thông tin món ăn → 
chọn chức năng sửa thông tin món ăn → tìm món ăn theo tên để sửa → chọn món ăn từ 
danh sách kết quả để sửa → nhập thông tin món ăn và click sửa → hệ thống báo thành 
công.
 hức năng khách hàng đặt món trực tuyến: chọn menu đặt món → tìm bàn đặt theo tên 
(số điện thoại) của khách hàng → chọn bàn đặt của mình → Lặp cho đến khi hết món 
muốn đặt: tìm món ăn theo tên/thể loại → chọn món từ danh sách kết quả → nhập số 
lượng → sau khi lặp xong các món muốn đặt, xác nhận → hệ thống báo thành công.
