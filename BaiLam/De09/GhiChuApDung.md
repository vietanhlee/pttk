# Đề 09: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 10; hệ thống QLST.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMatHang; TraCuuMatHangController |
| B | G07 | [DuyetDonGiaoHang](../../TaiLieuOnThi/TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md) | FormDuyetDonGiaoHang; DuyetDonGiaoHangController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm mặt hàng: chọn menu tìm mặt hàng → nhập tên mặt 
hàng để tìm → hệ thống hiện danh sách các mặt hàng có tên chứa từ khóa vừa nhập → 
click vào một mặt hàng xem chi tiết → hệ thống hiện thông tin chi tiết về mặt hàng.
 hức năng nhân viên duy t đơn + xuất kho: chọn menu duyệt đơn → chọn đơn chưa 
xuất trong danh sách → chọn nhân viên giao hàng và cập nhật trạng thái đã xuất → in 
hóa đơn và giao hàng + hóa đơn cho nhân viên giao hàng.
