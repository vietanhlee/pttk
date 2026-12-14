# Đề 14: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 15; hệ thống CineMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyThanhVien](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyThanhVien.md) | FormDangKyThanhVien; DangKyThanhVienController |
| B | G08 | [BanVeTaiQuay](../../TaiLieuOnThi/TheoNhom/G08MuaBanVe/BanVeTaiQuay.md) | FormBanVeTaiQuay; BanVeTaiQuayController |


## Điểm phải giữ của đề

KhachHang đăng ký được dùng cho thẻ thành viên tùy chọn trong bán vé; khách mua tại quầy có thể là khách lẻ, không bắt mọi hóa đơn phải có maKhachHang.

**Lớp dùng chung:** KhachHang.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đăng kí thành viên: chọn đăng kí thành viên → nhập thông tin 
cá nhân và click đăng kí → hệ thống lưu thông tin vào SDL và thông báo thành công.
 hức năng nhân viên bán vé cho khách hàng (tại quầy): chọn menu bán vé → hỏi tên 
phim và tìm phim → chọn phim từ danh sách kế quả → chọn giờ xem → chọn ghế → 
Nhập mã thẻ khách hàng thân thiết (nếu có) và xác nhận mua vé → thanh toán → hệ 
thống in vé và hóa đơn.
