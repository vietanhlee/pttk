# Đề 23: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 24; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMonAn; TraCuuMonAnController |
| B | G16 | [MonAnTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md) | FormMonAnTheoDoanhThu; MonAnTheoDoanhThuController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** MonAn.

## Quy ước đã chọn

- Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.
- Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin món ăn: chọn menu tìm thông tin món ăn → 
nhập tên món ăn để tìm → hệ thống hiện danh sách các món ăn có tên chứa từ khóa vừa 
nhập → click vào một món ăn xem chi tiết → hệ thống hiện thông tin chi tiết về món ăn.
 hức năng nhân viên thống kê món ăn theo doanh thu: chọn menu xem báo cáo → 
chọn thống kê món ăn theo doanh thu → chọn thời gian bắt đầu, kết thúc thống kê → 
xem thống kê món ăn → chọn một món xem chi tiết → xem các lần món được gọi → 
chọn xem 1 lần được gọi → xem hóa đơn tương ứng.
