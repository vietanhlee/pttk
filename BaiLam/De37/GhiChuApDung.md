# Đề 37: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 38; hệ thống ShopMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TheoDoiHoaDon](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TheoDoiHoaDon.md) | FormTheoDoiHoaDon; TheoDoiHoaDonController |
| B | G16 | [NhaCungCapTheoLuongNhap](../../TaiLieuOnThi/TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) | FormNhaCungCapTheoLuongNhap; NhaCungCapTheoLuongNhapController |


## Điểm phải giữ của đề

Đơn khách đang đặt là DonHang; chứng từ nhập từ NCC là PhieuNhap. MatHang có thể dùng chung, hai loại chứng từ và chi tiết phải giữ riêng.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tra cứu thông tin hóa đơn: chọn menu theo dõi hóa đơn → 
click chọn hóa đơn từ danh sách hóa đơn đang đặt → hệ thống hiện thông tin chi tiết và 
trạng thái hiện tại của hóa đơn.
 hức năng nhân viên thống kê nhà cung cấp theo lượng hàng nhập: chọn menu xem 
báo cáo → chọn thống kê nhà cung cấp theo lượng hàng nhập → chọn ngày bắt đầu, kết 
thúc thống kê → xem thống kê nhà cung cấp → click vào một nhà cung cấp → xem chi 
tiết các lần nhập hàng hóa của nhà cung cấp đấy → click vào một lần nhập → xem hóa 
đơn nhập tương ứng.
