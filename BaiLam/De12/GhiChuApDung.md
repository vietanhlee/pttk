# Đề 12: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 13; hệ thống QLST.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyThanhVien](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyThanhVien.md) | FormDangKyThanhVien; DangKyThanhVienController |
| B | G16 | [KhachHangTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md) | FormKhachHangTheoDoanhThu; KhachHangTheoDoanhThuController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** KhachHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.
- Báo cáo doanh thu chỉ lấy đơn đã hoàn tất/thanh toán; ngayDat được dùng làm ngày giao dịch trong mô hình tối thiểu.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đăng kí thành viên: chọn đăng kí thành viên → nhập thông tin 
cá nhân và click đăng kí → hệ thống lưu thông tin vào SDL và thông báo thành công.
 hức năng nhân viên quản lí xem thống kê khách hàng theo doanh thu: chọn menu 
xem báo cáo → chọn xem thống kê khách hàng theo doanh thu → chọn ngày bắt đầu, 
ngày kết thúc → Xem thống kê các khách hàng → click vào một khách hàng xem chi tiết 
→ xem thống kê các lần giao dịch.
