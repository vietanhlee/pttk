# ĐỀ SỐ 18

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: RestMan (nhà hàng).

Chức năng A: Thêm thông tin món ăn. Chức năng B: Đặt bàn trực tuyến.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Thêm thông tin món ăn

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thêm thông tin món ăn |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập, có quyền quản lý danh mục; danh mục sẵn sàng tiếp nhận đối tượng mới. |
| Hậu điều kiện | Đối tượng mới được lưu; hệ thống báo thành công. |
| Luồng cơ bản | 1. Nhân viên mở quản lý danh mục và chọn thêm mới.<br>2. Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng.<br>3. Nhân viên xác nhận thêm mới.<br>4. Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới.<br>5. Hệ thống thông báo thêm thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin thiếu/sai hoặc mã trùng, thông báo lỗi và trở lại bước 2; chưa lưu bản ghi mới. |


### Use case B: Đặt bàn trực tuyến

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đặt bàn trực tuyến |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Khách hàng truy cập được chức năng; danh mục bàn có sẵn. |
| Hậu điều kiện | Lần đặt bàn được lưu với khách, bàn và thời điểm. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt bàn.<br>2. Khách hàng chọn ngày giờ.<br>3. Nếu có bàn còn trống ở thời điểm đã chọn, hệ thống hiển thị danh sách; khách hàng chọn một bàn.<br>4. Khách hàng nhập thông tin cá nhân và xác nhận.<br>5. Nếu thời điểm và thông tin cá nhân hợp lệ và bàn vẫn còn trống, hệ thống ghi nhận yêu cầu.<br>6. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có bàn trống, thông báo và chọn ngày giờ khác tại bước 2.<br>5a2. Nếu thông tin/thời điểm không hợp lệ hoặc bàn không còn trống, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Thêm thông tin món ăn](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Thêm thông tin món ăn. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Đặt bàn trực tuyến](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Đặt bàn trực tuyến. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Thêm thông tin món ăn](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Thêm thông tin món ăn. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Đặt bàn trực tuyến](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Đặt bàn trực tuyến. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

## Câu 3b. Biểu đồ lớp thiết kế

![Thiết kế View - Controller - Entity của use case A](../HinhAnh/Cau3bLopThietKeA.png)

Thiết kế View - Controller - Entity của use case A. [Mở ảnh PNG](../HinhAnh/Cau3bLopThietKeA.png).

![Thiết kế View - Controller - Entity của use case B](../HinhAnh/Cau3bLopThietKeB.png)

Thiết kế View - Controller - Entity của use case B. [Mở ảnh PNG](../HinhAnh/Cau3bLopThietKeB.png).

## Câu 4a. Lược đồ quan hệ thực thể và bảng dữ liệu

![ERD dùng chung cho cả hai use case](../HinhAnh/Cau4aERD.png)

ERD dùng chung cho cả hai use case. [Mở ảnh PNG](../HinhAnh/Cau4aERD.png).

| Bảng | Các cột và khóa |
| --- | --- |
| MonAn | maMonAn VARCHAR(30) [PK]<br>tenMonAn VARCHAR(100)<br>theLoai VARCHAR(100)<br>donGia DECIMAL(18,2)<br>moTa VARCHAR(255) |
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| Ban | maBan VARCHAR(30) [PK]<br>tenBan VARCHAR(100)<br>soCho INT |
| DatBan | maDatBan VARCHAR(30) [PK]<br>thoiDiem TIMESTAMP<br>trangThai VARCHAR(100)<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>maBan VARCHAR(30) [FK → Ban] |


Quy ước mô hình: Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.

Quy ước mô hình: Kiểm tra bàn trống theo thời điểm/lượt đặt của nhà hàng; không giới hạn mỗi bàn chỉ được đặt một lần trong cả ngày.

## Câu 4b. Khai báo các lớp Java

Các lớp đặt trong cùng package; mỗi public class tương ứng một file riêng khi biên dịch. Phương thức truy vấn/lưu được khai báo ở mức khung; phần chưa cài đặt được chỉ rõ bằng ngoại lệ, không giả định đã xử lý thành công.

### Các import dùng chung

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;
```

### FormThemDanhMuc.java

```java
public class FormThemDanhMuc {
    private ThemDanhMucController controller;
    private String thongBao;
    private Object ketQua;

    public FormThemDanhMuc() { }

    public void nhapThongTin() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void hienThiThongBao(String noiDung) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void hienThiKetQua(Object duLieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ThemDanhMucController.java

```java
public class ThemDanhMucController {

    public ThemDanhMucController() { }

    public boolean them(MonAn doiTuong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormDatBanTrucTuyen.java

```java
public class FormDatBanTrucTuyen {
    private DatBanTrucTuyenController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatBanTrucTuyen() { }

    public void chonNgayGio(LocalDateTime thoiDiem) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonBan(String maBan) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void nhapThongTinVaXacNhan() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void hienThiThongBao(String noiDung) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void hienThiKetQua(Object duLieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### DatBanTrucTuyenController.java

```java
public class DatBanTrucTuyenController {

    public DatBanTrucTuyenController() { }

    public List<Ban> timBanTrong(LocalDateTime thoiDiem) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean dat(DatBan yeuCau) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### MonAn.java

```java
public class MonAn {
    private String maMonAn;
    private String tenMonAn;
    private String theLoai;
    private BigDecimal donGia;
    private String moTa;

    public MonAn() { }

    public boolean kiemTraHopLe() {
        return tenMonAn != null && !tenMonAn.isBlank();
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### KhachHang.java

```java
public class KhachHang {
    private String maKhachHang;
    private String hoTen;
    private String soDienThoai;
    private String email;
    private String diaChi;

    public KhachHang() { }

    public boolean kiemTraHopLe() {
        return hoTen != null && !hoTen.isBlank();
    }
}
```

### Ban.java

```java
public class Ban {
    private String maBan;
    private String tenBan;
    private int soCho;

    public Ban() { }

    public List<Ban> timTrong(LocalDateTime thoiDiem) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### DatBan.java

```java
public class DatBan {
    private String maDatBan;
    private LocalDateTime thoiDiem;
    private String trangThai;
    private KhachHang khachHang;
    private Ban ban;

    public DatBan() { }

    public boolean kiemTraHopLe() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

## Câu 5a. Biểu đồ gói

![Tổ chức toàn bộ lớp của hai use case thành các package](../HinhAnh/Cau5aBieuDoGoi.png)

Tổ chức toàn bộ lớp của hai use case thành các package. [Mở ảnh PNG](../HinhAnh/Cau5aBieuDoGoi.png).

## Câu 5b. Biểu đồ triển khai

![Kiến trúc J2EE ba tầng của RestMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của RestMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
