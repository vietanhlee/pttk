# Đề 31: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 32; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G09 | [DatLichHen](../../TaiLieuOnThi/TheoNhom/G09DatChoHenLich/DatLichHen.md) | FormDatLichHen; DatLichHenController |
| B | G16 | [NhaCungCapTheoLuongNhap](../../TaiLieuOnThi/TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) | FormNhaCungCapTheoLuongNhap; NhaCungCapTheoLuongNhapController |


## Điểm phải giữ của đề

LichHen và thống kê nhập dùng hai mảng dữ liệu khác nhau. KhachHang khác NhaCungCap; không tự nối lịch hẹn vào phiếu nhập.

**Lớp dùng chung:** không có lớp dùng chung bắt buộc.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đặt lịch hẹn trực tuyến: chọn menu đặt lịch hẹn → chọn ngày 
giờ → nhập thông tin cá nhân của khách hàng và xác nhận → hệ thống báo thành công. 
 hức năngnhân viên thống kê nhà cung cấp theo lượng hàng nhập: chọn menu xem 
báo cáo → chọn thống kê nhà cung cấp theo lượng nhập → chọn ngày bắt đầu, kết thúc 
thống kê → xem thống kê nhà cung cấp → click vào một nhà cung cấp → xem chi tiết 
các lần nhập phụ tùng của nhà cung cấp đấy → click vào một lần nhập → xem hóa đơn 
nhập tương ứng.
