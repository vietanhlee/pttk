# Đề 29: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 30; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G09 | [DatLichHen](../../TaiLieuOnThi/TheoNhom/G09DatChoHenLich/DatLichHen.md) | FormDatLichHen; DatLichHenController |
| B | G16 | [DichVuPhuTungTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md) | FormDichVuPhuTungTheoDoanhThu; DichVuPhuTungTheoDoanhThuController |


## Điểm phải giữ của đề

LichHen dùng KhachHang; thống kê doanh thu dùng PhieuSuaChua và chi tiết. Ngày hẹn không phải ngày ghi nhận doanh thu.

**Lớp dùng chung:** KhachHang.

## Quy ước đã chọn

- PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.
- Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đặt lịch hẹn trực tuyến: chọn menu đặt lịch hẹn → chọn ngày 
giờ → nhập thông tin cá nhân của khách hàng và xác nhận → hệ thống báo thành công. 
 hức năng nhân viên thống kê dịch vụ/phụ tùng theo doanh thu: chọn menu xem báo 
cáo → chọn thống kê dịch vụ/phụ tùng theo doanh thu → chọn ngày bắt đầu, kết thúc 
thống kê → xem thống kê dịch vụ/phụ tùng → click một dịch vụ/phụ tùng xem chi tiết 
→ xem danh sách các lần dịch vụ/phụ tùng được dùng → click xem một lần dùng → 
xem hóa đơn tương ứng.
