# Đề 36: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 37; hệ thống ShopMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMatHang; TraCuuMatHangController |
| B | G16 | [KhachHangShopTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md) | FormKhachHangShopTheoDoanhThu; KhachHangShopTheoDoanhThuController |


## Điểm phải giữ của đề

MatHang dùng chung; thống kê KhachHang bắt thêm bước chọn một lần mua và xem chi tiết, khác Đề 12.

**Lớp dùng chung:** MatHang.

## Quy ước đã chọn

- DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.
- Báo cáo doanh thu chỉ lấy đơn đã hoàn tất/thanh toán; ngayDat được dùng làm ngày giao dịch trong mô hình tối thiểu.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm mặt hàng: chọn menu tìm mặt hàng → nhập tên mặt 
hàng để tìm → hệ thống hiện danh sách các mặt hàng có tên chứa từ khóa vừa nhập → 
click vào một mặt hàng xem chi tiết → hệ thống hiện thông tin chi tiết về mặt hàng.
 hức năng nhân viên thống kê khách hàng theo doanh thu: chọn menu xem báo cáo 
→ chọn thống kê khách hàng theo doanh thu → chọn ngày bắt đầu, kết thúc thống kê → 
xem thống kê khách hàng → click vào một khách hàng → xem chi tiết các lần khách 
hàng đã mua → click vào một lần → xem hóa đơn chi tiết tương ứng.
