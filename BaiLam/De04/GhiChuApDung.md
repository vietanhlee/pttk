# Đề 04: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 5; hệ thống LibMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G02 | [DangKyTheBanDoc](../../TaiLieuOnThi/TheoNhom/G02DangKy/DangKyTheBanDoc.md) | FormDangKyTheBanDoc; DangKyTheBanDocController |
| B | G16 | [TaiLieuTheoLuotMuon](../../TaiLieuOnThi/TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md) | FormTaiLieuTheoLuotMuon; TaiLieuTheoLuotMuonController |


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
 hức năng nhân viên quản lí thống kê tài li u theo số lần mượn: chọn menu xem báo 
cáo → chọn thống kê tài liệu theo lượt mượn → chọn ngày bắt đầu, kết thúc thống kê → 
xem thống kê tài liệu → click vào một tài liệu → xem chi tiết các lần tài liệu được mượn 
→ click một lần mượn → xem chi tiết phiếu mượn tương ứng.
