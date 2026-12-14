# Đề 16: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 17; hệ thống CineMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyThanhVien](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyThanhVien.md) | FormDangKyThanhVien; DangKyThanhVienController |
| B | G16 | [PhimTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/PhimTheoDoanhThu.md) | FormPhimTheoDoanhThu; PhimTheoDoanhThuController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** KhachHang.

## Quy ước đã chọn

- Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đăng kí thành viên: chọn đăng kí thành viên → nhập thông tin 
cá nhân và click đăng kí → hệ thống lưu thông tin vào SDL và thông báo thành công.
 hức năng nhân viên xem thống kê phim theo doanh thu: chọn menu xem báo cáo → 
chọn xem thống kê phim theo doanh thu → chọn ngày bắt đầu, ngày kết thúc → Xem 
thống kê các phim → click vào một phim xem chi tiết → xem thống kê các suất chiếu 
của phim → click vào một suất chiếu → xem thống kê các hóa đơn bán vé của suất 
chiếu.
