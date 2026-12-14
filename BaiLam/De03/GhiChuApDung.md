# Đề 03: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 4; hệ thống LibMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuTaiLieu; TraCuuTaiLieuController |
| B | G05 | [NhapTuNhaCungCap](../../TaiLieuOnThi/TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) | FormNhapTuNhaCungCap; NhapTuNhaCungCapController |


## Điểm phải giữ của đề

Hai use case cùng TaiLieu. ERD hợp nhất chỉ có một bảng TaiLieu; không thêm BanDoc chỉ vì có actor bạn đọc nếu chức năng tra cứu không dùng hồ sơ bạn đọc.

**Lớp dùng chung:** TaiLieu.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng bạn đọc tìm thông tin tài li u: chọn menu tìm tài liệu → nhập tên tài liệu để 
tìm → hệ thống hiện danh sách các tài liệu có tên chứa từ khóa vừa nhập → click vào 
một tài liệu xem chi tiết → hệ thống hiện thông tin chi tiết về tài liệu.
 hức năng nhân viên nhập tài li u từ nhà cung cấp: chọn menu nhập tài liệu → tìm nhà 
cung cấp theo tên (thêm mới nếu chưa có) → Lặp các bước sau cho hết tài liệu nhập: quét 
mã tài liệu (hoặc tìm theo mã, thêm mới nếu chưa có) + nhập số lượng và đơn giá → lặp 
đến khi hết các tài liệu nhập vào thì submit → in hóa đơn và thanh toán cho nhà cung 
cấp.
