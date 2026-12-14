# Đề 20: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 21; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMonAn; TraCuuMonAnController |
| B | G13 | [ThanhToanNhaHang](../../TaiLieuOnThi/TheoNhom/G13ThanhToan/ThanhToanNhaHang.md) | FormThanhToanNhaHang; ThanhToanNhaHangController |


## Điểm phải giữ của đề

MonAn dùng chung giữa tra cứu và chi tiết gọi món. Hóa đơn dựa các món đã gọi của DatBan.

**Lớp dùng chung:** MonAn.

## Quy ước đã chọn

- Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin món ăn: chọn menu tìm thông tin món ăn → 
nhập tên món ăn để tìm → hệ thống hiện danh sách các món ăn có tên chứa từ khóa vừa 
nhập → click vào một món ăn xem chi tiết → hệ thống hiện thông tin chi tiết về món ăn.
 hức năng nhân viên nhận thanh toán: chọn menu thanh toán → tìm bàn đặt theo tên → 
chọn bàn đúng trong danh sách kết quả → hóa đơn hiện lên chứa danh sách các món đã 
gọi, đơn giá, thành tiền, tổng tiền → xác nhận → in hóa đơn giao cho khách và nhận 
tiền.
