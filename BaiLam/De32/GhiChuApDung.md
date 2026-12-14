# Đề 32: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 33; hệ thống ShopMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyThanhVien](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyThanhVien.md) | FormDangKyThanhVien; DangKyThanhVienController |
| B | G05 | [NhapTuNhaCungCap](../../TaiLieuOnThi/TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) | FormNhapTuNhaCungCap; NhapTuNhaCungCapController |


## Điểm phải giữ của đề

KhachHang đăng ký và NhaCungCap nhập hàng là hai vai trò riêng. Khung nhập gần Đề 7 nhưng Đề 32 nêu thanh toán ở cuối.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đăng kí thành viên: chọn đăng kí thành viên → nhập thông tin 
cá nhân và click đăng kí → hệ thống lưu thông tin vào SDL và thông báo thành công.
 hức năng nhân viên nhập hàng hóa: chọn menu nhập hàng từ nhà cung cấp → tìm và 
chọn nhà cung cấp theo tên (thêm mới nếu chưa có) → Lặp cho đến khi hết các mặt hàng 
muốn nhập: tìm và chọn mặt hàng theo tên (nhập mới nếu chưa có) → nhập số lượng, 
đơn giá → hết lặp, xác nhận hóa đơn → in hóa đơn nhập và thanh toán cho nhà cung 
cấp.
