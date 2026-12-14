# Visual Paradigm — ERD, cột và PK/FK

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Cách làm câu 4a](../TheoCau/Cau4aERD.md)

## Tạo bảng và khóa

Tạo **Entity Relationship Diagram**; chọn mức Data Model phù hợp. Bài yêu cầu cột/kiểu/khóa nên dùng physical model nếu đang dựng lược đồ quan hệ có kiểu cụ thể. Thêm Entity; menu chuột phải có New Column, nhập `tenCot : Kieu`. Có thể đánh PK qua Include in Primary Key của cột. Các thao tác được đối chiếu với [hướng dẫn ERD của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/3563/3564/85375_drawingentit.html).

## Vẽ theo ảnh phiếu đề

1. Mở phiếu đúng đề, lấy **ảnh ERD hợp nhất** và bảng PK/FK.
2. Tạo các entity/bảng, nhập tên và cột PK trước.
3. Nhập thuộc tính vô hướng, kiểu SQL theo mẫu; chưa nhập List hay kiểu lớp Java.
4. Từ entity cha, dùng Resource Catalog nối tới entity con, chọn quan hệ one-to-many hoặc loại tương ứng.
5. Kiểm FK được VP tạo/chọn ở bảng con. Nếu đã nhập FK trước, kiểm mapping để không có hai cột cùng nghĩa do tự động thêm.
6. Sửa min/max ở hai đầu qua thuộc tính quan hệ; kiểm NULL/NOT NULL của FK theo lựa chọn.
7. Thêm UNIQUE/note đặc thù và căn bố cục.

Trong physical model, việc nối quan hệ có thể sinh FK. Không chỉ vẽ đường rồi quên xem cột; cũng không để tên FK tự sinh khác hẳn bảng tên của bài mà không thống nhất lại.

![ERD hợp nhất Đề 3](../HinhAnh/TheoDe/De03/ERD.png)

## Ví dụ kiểm FK

| Bảng con | FK | Tham chiếu |
| --- | --- | --- |
| PhieuNhap | maNhaCungCap | NhaCungCap.maNhaCungCap |
| PhieuNhap | maNhanVien | NhanVien.maNhanVien |
| ChiTietPhieuNhap | maPhieuNhap | PhieuNhap.maPhieuNhap |
| ChiTietPhieuNhap | maTaiLieu | TaiLieu.maTaiLieu |

FK và PK tham chiếu phải tương thích kiểu/kích thước. Không chuyển `maTaiLieu:String` thành FK int trong khi PK vẫn VARCHAR.

## Identifying và non-identifying

Chọn quan hệ dựa trên khóa, không chỉ dựa hình thoi ở class diagram. Khi FK của cha là một phần PK của con, đó là identifying relationship. Nếu con có PK riêng và FK không nằm trong PK, dùng non-identifying dù về nghiệp vụ dòng vẫn thuộc chứng từ. Các mẫu dùng PK riêng cho chi tiết nên không mặc định vẽ mọi quan hệ phiếu–dòng là identifying.

## N–N

Nếu dùng công cụ N–N, VP có thể tạo bảng nối. Hãy đổi tên bảng nối thành vai trò nghiệp vụ, ví dụ ThanhPhanCombo/ChiTietPhieuNhap, rồi thêm thuộc tính quan hệ nếu có. Không tạo hai bảng nối cho cùng liên hệ chỉ vì đã vẽ một bảng bằng tay.

## Thứ không đưa vào ERD

Form, Controller, phương thức, kiểu List, khung alt/loop và DTO tổng hợp. Dữ liệu thống kê lấy từ chứng từ/chi tiết; không cần lưu bảng ThongKe để biểu đồ trông đầy hơn.
