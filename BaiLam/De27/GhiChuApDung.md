# Đề 27: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 28; hệ thống GaraMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G09 | [DatLichHen](../../TaiLieuOnThi/TheoNhom/G09DatChoHenLich/DatLichHen.md) | FormDatLichHen; DatLichHenController |
| B | G15 | [TiepNhanSuaChua](../../TaiLieuOnThi/TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md) | FormTiepNhanSuaChua; TiepNhanSuaChuaController |


## Điểm phải giữ của đề

LichHen và PhieuSuaChua dùng chung KhachHang; không tự ép mỗi tiếp nhận phải có lịch hẹn hoặc quan hệ 1–1 giữa hai chứng từ.

**Lớp dùng chung:** KhachHang.

## Quy ước đã chọn

- PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng đặt lịch hẹn trực tuyến: chọn menu đặt lịch hẹn → chọn ngày 
giờ → nhập thông tin cá nhân của khách hàng và xác nhận → hệ thống báo thành công. 
 hức năng nhân viên nhận xe vào sửa: chọn menu nhận xe → tìm và chọn khách hàng 
theo tên (thêm mới nếu chưa có) → Lặp cho đến khi hết dịch vụ + phụ tùng cần dùng: 
tìm và chọn phụ tùng/dịch vụ theo tên → hết lặp, chọn nhân viên kĩ thuật phục vụ → xác 
nhận → hệ thống báo thành công.
