# Đề 18: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 19; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G03 | [ThemDanhMuc](../../TaiLieuOnThi/TheoNhom/G03ThemMoi/ThemDanhMuc.md) | FormThemDanhMuc; ThemDanhMucController |
| B | G09 | [DatBanTrucTuyen](../../TaiLieuOnThi/TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md) | FormDatBanTrucTuyen; DatBanTrucTuyenController |


## Điểm phải giữ của đề

Thêm MonAn và đặt bàn không có liên kết dữ liệu trực tiếp trong phạm vi đề. Không tự thêm gọi món để làm ERD nối liền.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

- Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.
- Kiểm tra bàn trống theo thời điểm/lượt đặt của nhà hàng; không giới hạn mỗi bàn chỉ được đặt một lần trong cả ngày.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng nhân viên thêm thông tin món ăn: chọn menu quản lí thông tin món ăn → 
chọn chức năng thêm thông tin món ăn → nhập thông tin món ăn và click thêm → hệ 
thống báo thành công.
 hức năng khách hàng đặt bàn trực tuyến: chọn menu đặt bàn → chọn ngày giờ để tìm 
bàn trống → chọn bàn từ danh sách kết quả → nhập thông tin cá nhân của khách hàng và 
xác nhận → hệ thống báo thành công.
