# Đề 11: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 12; hệ thống QLST.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMatHang; TraCuuMatHangController |
| B | G16 | [NhaCungCapTheoLuongNhap](../../TaiLieuOnThi/TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) | FormNhaCungCapTheoLuongNhap; NhaCungCapTheoLuongNhapController |


## Điểm phải giữ của đề

Câu hỏi chính là nhà cung cấp theo số lượng nhập; chọn SUM(soLuong), không đổi thành doanh thu theo một dòng mô tả bị lệch.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- Chỉ tiêu thống kê nhà cung cấp là số lượng hàng nhập theo chức năng được hỏi ở câu 1a.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm mặt hàng: chọn menu tìm mặt hàng → nhập tên mặt 
hàng để tìm → hệ thống hiện danh sách các mặt hàng có tên chứa từ khóa vừa nhập → 
click vào một mặt hàng xem chi tiết → hệ thống hiện thông tin chi tiết về mặt hàng.
 hức năng nhân viên quản lí xem thống kê nhà cung cấp theo số lượng hàng nhập: 
chọn menu xem báo cáo → chọn xem thống kê nhà cung cấp theo doanh thu → chọn 
ngày bắt đầu, ngày kết thúc → Xem thống kê các nhà cung cấp → click vào một nhà 
cung cấp xem chi tiết → xem thống kê các lần nhập hàng của nhà cung cấp → click xem 
một lần nhập → xem hóa đơn.
