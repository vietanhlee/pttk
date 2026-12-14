# Quy ước đọc và điền mẫu

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

## 1. Ba việc trước khi làm

1. Khoanh **hai chức năng ở câu 1a**, không vẽ toàn hệ thống trong phần giới thiệu.
2. Chọn hai file nhóm/nhánh bằng bảng nhận diện; mở phiếu đúng đề trong `TheoNghiepVu`.
3. Chốt tên actor, thực thể, Form, Controller và những dữ liệu dùng chung. Dùng cùng tên đến hết bài.

`19A` nghĩa là chức năng thứ nhất của Đề 19. `19B` là chức năng thứ hai. Chữ A/B này không phải ý a/b của câu 1; cả hai chức năng đều cần kịch bản ở câu 1b.

## 2. Chỗ trống và điều kiện UML khác nhau

| Dạng | Ý nghĩa | Khi nộp |
| --- | --- | --- |
| `[TacNhan]`, `[DoiTuong]`, `[TenUseCase]` trong bảng mẫu | Chỗ cần chọn/thay | Thay bằng tên cụ thể, không để dấu ngoặc |
| `[hopLe]`, `[else]`, `[còn dòng muốn nhập]` trong sequence | Guard của operand/khung UML | Giữ dấu ngoặc vuông |
| `ma:String` | Thuộc tính/tham số có kiểu ở thiết kế | Giữ tên và kiểu phù hợp |
| `timTheoTen(tuKhoa)` | Lời gọi trong sequence | Dùng biến/giá trị đối số, không chép cả khai báo kiểu |

Các bảng kịch bản đã có đủ bước. Chỗ thay chỉ là tên, dữ liệu hoặc nhánh đã nêu; không cần tự viết lại toàn bộ luồng.

## 3. Tên viết thế nào?

| Thành phần | Quy ước | Ví dụ |
| --- | --- | --- |
| Use case | Tiếng Việt, động từ + đối tượng | Nhập tài liệu từ nhà cung cấp |
| Lớp | PascalCase, không dấu | `TaiLieu`, `ChiTietPhieuNhap` |
| Thuộc tính | camelCase | `maTaiLieu`, `ngayNhap`, `soLuong` |
| Phương thức | camelCase, động từ | `timTheoTen()`, `tinhTongTien()` |
| View | `Form` + chức năng | `FormTraCuuTaiLieu` |
| Controller | Chức năng + `Controller` | `TraCuuTaiLieuController` |
| Bảng | Giữ tên entity trong mẫu cho dễ đối chiếu | `PhieuNhap` |
| FK | Tên PK của bảng được tham chiếu | `maPhieuNhap` trong chi tiết |

Các phiếu đề có thể giữ tên chức năng chung như `NhapTuNhaCungCapController` để dùng cho nhiều danh mục. Nếu muốn đổi thành `NhapPhuTungController`, phải đổi đồng thời ở sequence, thiết kế, package và Java.

## 4. Phần nào đã cố định, phần nào phải chọn?

| Nội dung | Cách dùng |
| --- | --- |
| Sáu trường kịch bản; yêu cầu câu 2/3b/4a | Giữ theo lời thầy |
| Include/extend, bội số, loại thông điệp | Giữ đúng ngữ nghĩa; không đổi vì tên đối tượng |
| Tên lớp/thuộc tính của đối tượng danh mục | Lấy bảng cụ thể trong phiếu đề |
| Mượn, trả, nhập, đặt, thanh toán | Các nhóm khác nhau; không đổi tên chứng từ để dùng chung máy móc |
| Các cấp xem sâu của thống kê | Chọn đúng file nhánh; không thêm/bớt cấp bằng suy đoán |
| Các trường định danh/ngày, phương án gộp chứng từ | Thiết kế đề xuất; giữ nhất quán trong bài |

Không có quy định mọi lớp phải có `id:int`. Mẫu thường dùng mã nghiệp vụ kiểu `String`; `Xe` dùng `bienSo`. Không lấy một thuộc tính `ten` không duy nhất làm định danh cho giao dịch.

## 5. Thứ tự nguồn và phạm vi cam kết

1. [HuongDanLamBai.md](../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md): yêu cầu thầy dặn.
2. Ngân hàng đề: chức năng, thao tác và dữ liệu đề hỏi.
3. BTL ExamPTIT: cách thể hiện đã được hướng dẫn trong lớp.
4. Giáo trình: bổ sung quy tắc còn thiếu.

Các lớp, trường và chữ ký trong bộ mẫu là phương án thiết kế để luyện, không phải đáp án chấm chính thức. Những điều chưa rõ trong ngân hàng được ghi ở phiếu đề. Không có dữ liệu nào bảo đảm một mẫu được điểm tuyệt đối; mục tiêu là đúng yêu cầu, nhất quán và đủ gọn để luyện làm trong thời gian thi.

## 6. Khi luyện không có gợi ý

Đọc mẫu → tự vẽ một lượt → che bảng và ảnh → làm lại từ đề → so bằng danh sách kiểm tra. Chỉ đọc ảnh có thể nhận ra hình nhưng chưa nhớ thứ tự thao tác; cần ít nhất một lượt tự tái tạo để biến mẫu thành kỹ năng.
