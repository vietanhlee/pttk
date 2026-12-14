# Đề 15: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 16; hệ thống CineMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuPhim; TraCuuPhimController |
| B | G10 | [LapLichChieu](../../TaiLieuOnThi/TheoNhom/G10LapLichChieu/LapLichChieu.md) | FormLapLichChieu; LapLichChieuController |


## Điểm phải giữ của đề

Phim dùng chung giữa tra cứu và lập lịch. Lập lịch cần PhongChieu/SuatChieu; không cần vé/hóa đơn chỉ vì cùng bối cảnh rạp phim.

**Lớp dùng chung:** Phim.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin phim: chọn menu tìm thông tin phim → 
nhập tên phim để tìm → hệ thống hiện danh sách các phim có tên chứa từ khóa vừa 
nhập → click vào một phim xem chi tiết → hệ thống hiện thông tin chi tiết về phim.
 hức năng nhân viên lên lịch chiếu: chọn menu quản lí lịch chiếu → chọn thêm lịch 
chiếu → chọn khung giờ và ngày chiếu → tìm và chọn phòng chiếu còn rảnh vào khung 
giờ đã chọn → chọn phim từ danh sách đang chiếu (thêm mới nếu chưa có) → xác nhận 
→ hệ thống báo thành công.
