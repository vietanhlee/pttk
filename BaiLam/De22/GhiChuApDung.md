# Đề 22: ghi chú áp dụng công thức

[Bài làm](BaiNop/BaiLam.md) · [DOCX](BaiNop/BaiLam.docx) · [Mục lục](../MucLucBaiLam.md)

Nguồn: ngân hàng đề trang PDF 23; hệ thống RestMan.

| Use case | Nhóm | Mẫu gốc | Bộ tên đã chọn |
| --- | --- | --- | --- |
| A | G01 | [TraCuuDanhMuc](../../TaiLieuOnThi/TheoNhom/G01TraCuu/TraCuuDanhMuc.md) | FormTraCuuMonAn; TraCuuMonAnController |
| B | G14 | [TaoCombo](../../TaiLieuOnThi/TheoNhom/G14TaoCombo/TaoCombo.md) | FormTaoCombo; TaoComboController |


## Điểm phải giữ của đề

MonAn dùng chung. Combo là cấu hình danh mục; ThanhPhanCombo khác ChiTietGoiMon.

**Lớp dùng chung:** MonAn.

## Quy ước đã chọn

Các mã và kiểu được chọn nhất quán trong mô hình.

## Phân biệt với bài hướng dẫn

Bài nộp đã điền tên cụ thể và có đủ hai use case. PNG mới xuất trực tiếp từ PlantUML; các nhánh sequence là khung UML thực sự. Java là khung lớp theo phạm vi câu 4b, chưa phải ứng dụng CSDL hoàn chỉnh.

## Đối chiếu với đề gốc

 hức năng khách hàng tìm kiếm thông tin món ăn: chọn menu tìm thông tin món ăn → 
nhập tên món ăn để tìm → hệ thống hiện danh sách các món ăn có tên chứa từ khóa vừa 
nhập → click vào một món ăn xem chi tiết → hệ thống hiện thông tin chi tiết về món ăn.
 hức năng nhân viên lên menu combo: chọn menu quản lí combo → chọn thêm combo 
mới → Lặp cho đến khi hết món muốn cho vào combo: tìm món ăn theo tên/thể loại → 
chọn món từ danh sách kết quả để cho vào combo → sau khi lặp xong các món, xác 
nhận → hệ thống báo thành công.
