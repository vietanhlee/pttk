# Đề 02: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 3; hệ thống LibMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyTheBanDoc](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyTheBanDoc.md) | FormDangKyTheBanDoc; DangKyTheBanDocController |
| B | G12 | [NhanTraTaiLieu](../../TaiLieuOnThi/TheoNhom/G12NhanTra/NhanTraTaiLieu.md) | FormNhanTraTaiLieu; NhanTraTaiLieuController |


## Điểm phải giữ của đề

Giữ đúng hai mục tiêu, danh mục và các bước của hai mẫu đã chọn; lớp chung được hợp nhất theo định danh.

**Lớp dùng chung:** BanDoc, TheBanDoc.

## Quy ước đã chọn

- Mỗi bạn đọc có một thẻ hiện hành; tài liệu được quản lý theo mã danh mục và số lượng.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng bạn đọc đăng kí làm thẻ bạn đọc: chọn menu đăng kí làm thẻ bạn đọc → 
nhập thông tin bạn đọc và thẻ, click thêm → hệ thống báo thành công.
 hức năng nhân viên cho bạn đọc tr tài li u: chọn menu nhận trả tài liệu → quét thẻ 
độc giả (hoặc tìm kiếm theo mã) → chọn các tài liệu độc giả đem đến trả trong danh sách 
tài liệu đang mượn (bổ sung tiền phạt hỏng hóc, trả chậm nếu có) → hiện hóa đơn (phiếu) 
trả → xác nhận → in phiếu trả và giao cho độc giả (thanh toán tiền phạt nếu có).
