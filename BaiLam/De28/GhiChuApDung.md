# Đề 28: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 29; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDichVuPhuTung](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) | FormTraCuuDichVuPhuTung; TraCuuDichVuPhuTungController |
| B | G13 | [ThanhToanGara](../../TaiLieuOnThi/TheoNhom/G13ThanhToan/ThanhToanGara.md) | FormThanhToanGara; ThanhToanGaraController |


## Điểm phải giữ của đề

Tra cứu dùng DichVu/PhuTung; hóa đơn lần sửa dùng cả hai loại chi tiết. Mẫu PhieuSuaChua chứa dữ liệu thanh toán, không tạo thêm bảng trùng hóa đơn.

**Lớp dùng chung:** DichVu, PhuTung.

## Quy ước đã chọn

- PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.
- Phạm vi tra cứu gồm dịch vụ và phụ tùng theo đoạn mô tả thao tác của đề.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin dịch vụ: chọn menu tìm thông tin dịch 
vụ/phụ tùng → nhập tên dịch vụ/phụ tùng để tìm → hệ thống hiện danh sách các dịch 
vụ/phụ tùng có tên chứa từ khóa vừa nhập → click vào một dịch vụ/phụ tùng xem chi 
tiết → hệ thống hiện thông tin chi tiết về dịch vụ/phụ tùng.
 hức năng nhân viên nhận thanh toán: chọn menu thanh toán → tìm và chọn khách 
hàng theo tên → xem hóa đơn chi tiết chứa danh sách phụ tùng và dịch vụ đã dùng (có 
thể bổ sung nếu cần) → xác nhận hóa đơn → in hóa đơn và nhận thanh toán từ khách 
hàng.
