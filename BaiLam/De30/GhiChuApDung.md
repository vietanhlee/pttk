# Đề 30: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 31; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDichVuPhuTung](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) | FormTraCuuDichVuPhuTung; TraCuuDichVuPhuTungController |
| B | G16 | [KhachHangGaraTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md) | FormKhachHangGaraTheoDoanhThu; KhachHangGaraTheoDoanhThuController |


## Điểm phải giữ của đề

Hai danh mục DichVu/PhuTung dùng chung với dữ liệu lần sửa. Thống kê theo KhachHang cộng tổng lần sửa một lần, không nhân theo chi tiết.

**Lớp dùng chung:** DichVu, PhuTung.

## Quy ước đã chọn

- PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.
- Phạm vi tra cứu gồm dịch vụ và phụ tùng theo đoạn mô tả thao tác của đề.
- Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin dịch vụ: chọn menu tìm thông tin dịch 
vụ/phụ tùng → nhập tên dịch vụ/phụ tùng để tìm → hệ thống hiện danh sách các dịch 
vụ/phụ tùng có tên chứa từ khóa vừa nhập → click vào một dịch vụ/phụ tùng xem chi 
tiết → hệ thống hiện thông tin chi tiết về dịch vụ/phụ tùng.
 hức năng nhân viên thống kê khách hàng theo doanh thu: chọn menu xem báo cáo 
→ chọn thống kê khách hàng theo doanh thu → chọn ngày bắt đầu, kết thúc thống kê → 
xem thống kê khách hàng → click vào một khách hàng → xem chi tiết các lần khách 
hàng đến sửa xe → click vào một lần → xem hóa đơn chi tiết tương ứng.
