# Đề 21: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 22; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMonAn; TraCuuMonAnController |
| B | G05 | [NhapTuNhaCungCap](../../TaiLieuOnThi/TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) | FormNhapTuNhaCungCap; NhapTuNhaCungCapController |


## Điểm phải giữ của đề

Tra cứu MonAn; nhập NguyenLieu. Hai danh mục khác nhau. Không tự thêm công thức chế biến/định lượng để nối chúng; ghi giả thiết giá nhập nếu cần.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

- Đơn giá nhập nguyên liệu được lấy từ giá nhập đã xác định trong danh mục; nhân viên nhập số lượng theo luồng đề.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin món ăn: chọn menu tìm thông tin món ăn → 
nhập tên món ăn để tìm → hệ thống hiện danh sách các món ăn có tên chứa từ khóa vừa 
nhập → click vào một món ăn xem chi tiết → hệ thống hiện thông tin chi tiết về món ăn.
 hức năng nhân viên nhập nguyên li u: chọn menu nhập nguyên liệu → tìm nhà cung 
cấp theo tên (thêm mới nếu chưa có) → Lặp cho đến khi hết nguyên liệu muốn nhập: tìm 
nguyên liệu theo tên (thêm mới nếu chưa có) → chọn nguyên liệu từ danh sách kết quả 
→ nhập số lượng → sau khi lặp xong các nguyên liệu, xác nhận → in hóa đơn và thanh 
toán.
