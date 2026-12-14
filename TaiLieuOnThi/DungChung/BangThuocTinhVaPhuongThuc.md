# Bảng chọn thuộc tính, phương thức và kiểu dữ liệu

[Trang bắt đầu](../BatDau.md) · [Java](../TheoCau/Cau4bJava.md)

## 1. Chọn theo vai trò dữ liệu

| Vai trò | Thuộc tính thường đủ dùng | Không nhầm |
| --- | --- | --- |
| Danh mục tài liệu | mã, tên, tác giả, NXB, năm XB, số lượng còn | Giá nhập từng lần nằm ở chi tiết nhập |
| Mặt hàng/phụ tùng | mã, tên, giá, tồn kho; mô tả nếu cần | Tồn kho khác số lượng mua trong một dòng |
| Món ăn | mã, tên, thể loại, giá, mô tả | Món khác nguyên liệu; không tự thêm quan hệ công thức chế biến |
| Phim | mã, tên, thể loại, thời lượng, mô tả | Giờ/phòng thuộc suất chiếu |
| Khách/bạn đọc | mã, họ tên, điện thoại, email; địa chỉ khi cần | Không mặc định phải có mật khẩu |
| Nhà cung cấp | mã, tên, điện thoại, địa chỉ | Không đổi thành khách hàng vì đều có tên/địa chỉ |
| Chứng từ | mã, ngày, đối tác, trạng thái/tổng tiền nếu cần | Dòng hàng không lưu bằng chuỗi tên ghép |
| Chi tiết giao dịch | mã hoặc khóa ghép; chứng từ; đối tượng; số lượng; đơn giá lịch sử | Một dòng thuộc một chứng từ và một đối tượng |
| Tài nguyên theo thời gian | phòng/bàn/ghế; thời điểm hoặc khoảng thời gian | Ghế trống phải xét suất; phòng rảnh phải xét khoảng |
| Cấu hình combo | mã combo, tên; bảng thành phần tham chiếu món | Không tự coi là đơn đặt/hoá đơn |
| Kết quả thống kê | mã đối tượng, tên đối tượng, chỉ tiêu | DTO tổng hợp không mặc định là bảng lưu |

Đây là danh sách để chọn, không phải đưa toàn bộ vào mọi lớp. Phiếu từng đề đã chọn sẵn bộ cụ thể. Thuộc tính phải phục vụ một thao tác hoặc thông tin đề cần hiển thị/lưu.

## 2. Kiểu và tham số

| Dữ liệu | Java | SQL gợi ý | Lưu ý |
| --- | --- | --- | --- |
| Mã, điện thoại, biển số | `String` | `VARCHAR(30)` / `VARCHAR(100)` | Không dùng số cho điện thoại làm mất số 0 đầu |
| Tên, mô tả | `String` | `VARCHAR(100)` / `VARCHAR(255)` | Dùng cấu hình Unicode của DBMS |
| Số lượng nguyên | `int` | `INT` | Điều kiện dương khi nhập một dòng |
| Số lượng nguyên liệu lẻ | `double` trong mẫu thi | `DECIMAL(12,3)` | Trong ứng dụng cần tính chính xác có thể dùng BigDecimal cho lượng; nếu đổi phải đổi cả thiết kế và code |
| Tiền | `BigDecimal` | `DECIMAL(18,2)` | Không dùng String; giá trên chi tiết là giá lịch sử |
| Ngày | `LocalDate` | `DATE` | Có import `java.time.LocalDate` |
| Ngày giờ | `LocalDateTime` | `TIMESTAMP` | Không dùng ngày hẹn thay ngày thanh toán |
| Đúng/sai | `boolean` | `BOOLEAN` | Hàm `kiemTra...` thường trả boolean |
| Nhiều đối tượng | `List<TaiLieu>` | FK/bảng chi tiết | Không tạo cột SQL kiểu List |
| Một đối tượng liên quan | `NhaCungCap` | FK `maNhaCungCap` | Phân biệt tham chiếu OO với cột quan hệ |

## 3. Phương thức đặt ở đâu?

| Trách nhiệm | Lớp nhận | Chữ ký mẫu |
| --- | --- | --- |
| Nhận thao tác người dùng | Form | `nhapTuKhoa(tuKhoa:String):void` |
| Hiển thị danh sách/thông báo | Form | `hienThiKetQua(duLieu:Object):void` |
| Điều phối tìm kiếm | Controller | `timKiem(tuKhoa:String):List<TaiLieu>` |
| Điều phối tạo/cập nhật | Controller | `them(doiTuong:Phim):boolean` |
| Điều phối giao dịch nhiều dòng | Controller | `xacNhanNhap(phieu:PhieuNhap):boolean` |
| Truy vấn dữ liệu mô hình trong phương án mẫu | Entity/Model | `timTheoTen(tuKhoa:String):List<TaiLieu>` |
| Quy tắc trên một dòng | Chi tiết | `kiemTraHopLe():boolean`, `tinhThanhTien():BigDecimal` |
| Tổng các dòng | Chứng từ | `tinhTongTien():BigDecimal` |
| Đổi trạng thái | Chứng từ | `capNhatTrangThai(trangThai:String):void` |
| Thống kê theo khoảng | Model được thống kê | `thongKe(tuNgay:LocalDate,denNgay:LocalDate):List<DongThongKe>` |

Entity có truy vấn là cách tổ chức được chọn cho bài luyện View–Controller–Entity. Có thể thiết kế repository/DAO ở ứng dụng thật, nhưng không ép thêm tầng này vào bài thi và làm lệch mẫu thầy.

## 4. Đọc chữ ký thành câu

```text
layChiTiet(ma:String):TaiLieu
```

Tên hàm là `layChiTiet`; đầu vào là một mã kiểu String; đầu ra là một TaiLieu. Nếu không tìm thấy có thể trả null hoặc xử lý theo quy ước — phải khớp nhánh kịch bản.

```text
themDong(phieu:PhieuNhap,dong:ChiTietPhieuNhap):boolean
```

Controller nhận phiếu và dòng, kiểm tra/điều phối thêm dòng, báo đúng/sai. Phương thức trên chính PhieuNhap có thể chỉ cần `themDong(dong:ChiTietPhieuNhap):void` vì phiếu là đối tượng đang nhận lời gọi; không cần truyền lại chính nó.

## 5. Không tăng số hàm để làm đẹp hình

Ưu tiên hàm phục vụ thông điệp và nghiệp vụ. Không bắt mọi lớp đều có đầy đủ thêm/xóa/sửa/tìm nếu đề chỉ dùng một số thao tác. Getter/setter/hàm tạo có thể có trong triển khai nhưng không thay cho thao tác nghiệp vụ chính khi vẽ phân tích.
