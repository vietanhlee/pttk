# Đề 25: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 26; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMonAn; TraCuuMonAnController |
| B | G16 | [NhaCungCapTheoLuongNhap](../../TaiLieuOnThi/TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) | FormNhaCungCapTheoLuongNhap; NhaCungCapTheoLuongNhapController |


## Điểm phải giữ của đề

Tra cứu MonAn nhưng thống kê nhập NguyenLieu. Không dùng MonAn làm đối tượng nhập của nhà cung cấp.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin món ăn: chọn menu tìm thông tin món ăn → 
nhập tên món ăn để tìm → hệ thống hiện danh sách các món ăn có tên chứa từ khóa vừa 
nhập → click vào một món ăn xem chi tiết → hệ thống hiện thông tin chi tiết về món ăn.
 hức năng nhân viên thống kê nhà cung cấp theo số lượng hàng nhập: chọn menu 
xem báo cáo → chọn thống kê nhà cung cấp theo lượng nhập → chọn thời gian bắt đầu, 
kết thúc thống kê → xem thống kê nhà cung cấp → chọn một nhà cung cấp xem chi tiết 
→ xem các lần nhập → chọn xem 1 lần nhập nguyên liệu → xem hóa đơn nhập tương 
ứng.
