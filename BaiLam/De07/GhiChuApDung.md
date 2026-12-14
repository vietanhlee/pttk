# Đề 07: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 8; hệ thống QLST.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyThanhVien](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyThanhVien.md) | FormDangKyThanhVien; DangKyThanhVienController |
| B | G05 | [NhapTuNhaCungCap](../../TaiLieuOnThi/TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) | FormNhapTuNhaCungCap; NhapTuNhaCungCapController |


## Điểm phải giữ của đề

Đăng ký KhachHang và nhập từ NhaCungCap là hai vai trò khác nhau; không nối chúng bằng một FK không có nghĩa. Cuối nhập chỉ yêu cầu báo thành công/in.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đăng kí thành viên: chọn menu đăng kí thành viên → nhập 
thông tin khách hàng, click thêm → hệ thống báo thành công.
 hức năng nhân viên nhập hàng từ nhà cung cấp: chọn menu nhập hàng → tìm nhà 
cung cấp theo tên (nếu chưa có thì thêm mới) → Lặp các bước sau cho hết hàng nhập: 
chọn tìm mặt hàng theo tên (nếu chưa có thì thêm mới) → nhập số lượng + đơn giá → 
lặp đến khi hết các hàng nhập vào thì submit → báo nhập thành công và in ra hóa đơn 
nhập.
