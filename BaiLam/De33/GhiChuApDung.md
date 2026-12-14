# Đề 33: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 34; hệ thống ShopMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G03 | [ThemDanhMuc](../../TaiLieuOnThi/TheoNhom/G03ThemMoi/ThemDanhMuc.md) | FormThemDanhMuc; ThemDanhMucController |
| B | G06 | [DatHangQuaGio](../../TaiLieuOnThi/TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md) | FormDatHangQuaGio; DatHangQuaGioController |


## Điểm phải giữ của đề

MatHang dùng chung giữa thêm mới và đặt hàng. Chứng từ đặt là DonHang, chưa phải nghiệp vụ duyệt xuất.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng nhân viên thêm thông tin mặt hàng: chọn menu quản lí thông tin mặt hàng 
→ chọn chức năng thêm thông tin mặt hàng → nhập thông tin mặt hàng và xác nhận → 
hệ thống báo thành công.
 hức năng khách hàng đặt mua hàng trực tuyến: chọn đặt hàng → Lặp các bước sau 
cho hết hàng đặt: chọn tìm mặt hàng theo tên → nhập số lượng → cho vào giỏ hàng → 
lặp đến khi hết các mặt hàng thì vào giỏ hàng submit → báo lưu đơn hàng thành công.
