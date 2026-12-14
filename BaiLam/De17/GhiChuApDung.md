# Đề 17: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 18; hệ thống CineMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuPhim; TraCuuPhimController |
| B | G16 | [KhachHangRapPhimTheoDoanhThu](../../TaiLieuOnThi/TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md) | FormKhachHangRapPhimTheoDoanhThu; KhachHangRapPhimTheoDoanhThuController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** Phim.

## Quy ước đã chọn

- Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin phim: chọn menu tìm thông tin phim → 
nhập tên phim để tìm → hệ thống hiện danh sách các phim có tên chứa từ khóa vừa 
nhập → click vào một phim xem chi tiết → hệ thống hiện thông tin chi tiết về phim.
 hức năng nhân viên thống kê khách hàng theo doanh thu: chọn menu xem báo cáo 
→ chọn xem thống kê khách hàng theo doanh thu → chọn ngày bắt đầu, ngày kết thúc 
→ Xem thống kê các khách hàng→ click vào một khách hàng xem chi tiết → xem thống 
kê các lần giao dịch của khách hàng đã chọn.
