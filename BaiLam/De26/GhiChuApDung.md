# Đề 26: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 27; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDichVuPhuTung](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) | FormTraCuuDichVuPhuTung; TraCuuDichVuPhuTungController |
| B | G05 | [NhapTuNhaCungCap](../../TaiLieuOnThi/TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) | FormNhapTuNhaCungCap; NhapTuNhaCungCapController |


## Điểm phải giữ của đề

Tiêu đề ghi dịch vụ nhưng mô tả nói dịch vụ/phụ tùng. Mẫu bao phủ hai danh mục; chỉ PhuTung nối vào nhập, DichVu không nhập kho.

**Lớp dùng chung:** PhuTung.

## Quy ước đã chọn

- Phạm vi tra cứu gồm dịch vụ và phụ tùng theo đoạn mô tả thao tác của đề.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin dịch vụ: chọn menu tìm thông tin dịch 
vụ/phụ tùng → nhập tên dịch vụ/phụ tùng để tìm → hệ thống hiện danh sách các dịch 
vụ/phụ tùng có tên chứa từ khóa vừa nhập → click vào một dịch vụ/phụ tùng xem chi 
tiết → hệ thống hiện thông tin chi tiết về dịch vụ/phụ tùng.
 hức năng nhân viên nhập phụ tùng: chọn menu nhập phụ tùng → tìm và chọn nhà 
cung cấp theo tên (thêm mới nếu chưa có) → Lặp cho đến khi hết phụ tùng muốn nhập: 
tìm và chọn phụ tùng theo tên (nhập mới nếu chưa có) → nhập số lượng, đơn giá → hết 
lặp xác nhận hóa đơn → in hóa đơn nhập và thanh toán cho nhà cung cấp.
