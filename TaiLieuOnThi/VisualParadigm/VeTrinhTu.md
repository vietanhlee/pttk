# Visual Paradigm — sequence, loop, opt và alt

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Cách làm câu 3a](../TheoCau/Cau3aTrinhTu.md)

## Tạo hình và các lời gọi

Tạo **Sequence Diagram**. Đặt Actor và các LifeLine theo mẫu nhóm. Resource Catalog hỗ trợ tạo lifeline kèm Message. Bảng editor của sequence cũng có các loại lifeline boundary/control/entity. Vẽ thông điệp theo bảng trong file nhóm; điều chỉnh loại message trong specification khi cần. Các cách tạo này được đối chiếu ở [hướng dẫn sequence của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2577/7025_drawingseque.html).

## Làm đúng từng lượt

1. Đặt actor, Form, Controller, các entity nhận lời gọi từ trái sang phải.
2. Ghi `form:Form...`, `ctrl:...Controller`, `taiLieu:TaiLieu` nếu muốn thể hiện tên đối tượng và lớp.
3. Vẽ actor → Form, Form → Controller, Controller → Entity theo bảng. Không để lời gọi xuống thấp rồi return của nó lại nằm phía trên.
4. Trả từ Entity → Controller trước, rồi Controller → Form. Hàm void không bắt buộc vẽ reply riêng.
5. Sau khi thông điệp đúng, mới thêm khung lặp/điều kiện.

![Ví dụ tra cứu](../HinhAnh/TraCuuDanhMuc/TrinhTu.png)

## Bao đoạn bằng combined fragment

Chọn các message thuộc đoạn, mở menu chuột phải và dùng **Create Combined Fragment**, chọn loop/opt/alt. Có thể điều chỉnh các lifeline được bao phủ và dùng mục Operand để quản lý các ngăn. Hướng dẫn hãng mô tả cách tạo khung từ các message đã chọn và quản lý operand trong [tài liệu sequence](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2577/7025_drawingseque.html).

| Muốn mô tả | Bao đoạn nào? | Guard |
| --- | --- | --- |
| Nhập nhiều dòng | Chọn đối tượng + số lượng/giá + kiểm tra/thêm dòng | `[còn đối tượng nhập]` |
| Có thẻ thành viên | Nhập/kiểm tra thẻ | `[có mã thẻ]` |
| Thành công hoặc lỗi | Hai operand, mỗi ngăn giữ thông điệp của một nhánh | `[hopLe]`, `[else]` |

Không bao phần chọn nhà cung cấp và xác nhận cuối vào vòng lặp từng dòng nhập nếu chúng chỉ làm một lần. Nhánh “thêm danh mục nếu chưa có” nằm bên trong đoạn chọn đối tượng của vòng lặp.

## Nhập guard cho alt

Trong specification của combined fragment, chọn interaction operand, mở specification của operand rồi nhập điều kiện tại Guard/Constraint. Làm tương tự cho operand còn lại. Cách quản lý guard này được mô tả trong [hướng dẫn alt của VP](https://knowhow.visual-paradigm.com/uml/seq-diagram-combined-fragment/).

![Alt hai nhánh](../HinhAnh/DungChung/TrinhTuAlt.png)

Nếu VP tự thêm dấu ngoặc vuông khi hiển thị guard, chỉ nhập nội dung điều kiện, tránh thành `[[hopLe]]`. Một alt cần các operand rõ; hai opt có điều kiện loại trừ cũng có thể thể hiện lựa chọn nhưng không dùng hai điều kiện có thể cùng đúng cho cùng một hành vi duy nhất.

## Sửa khi hình chật

Giãn lifeline theo chiều ngang, giãn thông điệp theo chiều dọc. Có thể dùng Sweeper/Magnet trong nhóm Selector nếu quen; lần luyện đầu chỉ cần kéo giãn. Kiểm nhãn message, return và mép khung không đè nhau. Đừng đổi loại message chỉ để dễ kéo.

## Tự rà

Từng hàm có ở lớp nhận trong câu 3b? Controller đã nhận dữ liệu trước khi trả Form? Loop có chứa nhánh thêm mới cần lặp? Alt báo lỗi đúng điểm kiểm tra? Các cấp xem sâu còn đủ? Sau đó mới xuất ảnh.
