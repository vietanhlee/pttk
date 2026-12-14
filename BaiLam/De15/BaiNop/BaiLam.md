# ĐỀ SỐ 15

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: CineMan (rạp chiếu phim).

Chức năng A: Tra cứu phim. Chức năng B: Lập lịch chiếu.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Tra cứu phim

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tra cứu phim |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Danh mục đã tồn tại; có phiên truy cập phù hợp. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Khách hàng mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Khách hàng nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Khách hàng chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


### Use case B: Lập lịch chiếu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Lập lịch chiếu |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập, có quyền lập lịch; danh mục phòng chiếu sẵn có. |
| Hậu điều kiện | Suất chiếu mới được lưu gắn phim/phòng/thời gian; không trùng khoảng chiếu của phòng. |
| Luồng cơ bản | 1. Nhân viên mở quản lý lịch chiếu và chọn thêm lịch chiếu.<br>2. Nhân viên chọn ngày và khung giờ chiếu.<br>3. Nếu có phòng rảnh trong khoảng đã chọn, hệ thống hiển thị danh sách; nhân viên chọn phòng.<br>4. Nhân viên chọn phim đang chiếu; nếu chưa có phim cần chọn, thêm thông tin phim rồi chọn lại. Nếu thông tin phim thêm mới hợp lệ thì hệ thống lưu và cho chọn phim.<br>5. Nhân viên xác nhận lịch.<br>6. Nếu phim hợp lệ và phòng không bị trùng lịch ở khoảng đã chọn, hệ thống lưu suất chiếu và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có phòng rảnh, thông báo và quay lại bước 2.<br>4a2. Nếu thêm phim không hợp lệ, thông báo và sửa thông tin trước khi chọn lại.<br>6a3. Nếu phòng vừa bị trùng lịch, thông báo và quay lại bước 2–3; không tạo suất trùng. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu phim](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu phim. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Lập lịch chiếu](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Lập lịch chiếu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu phim](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu phim. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Lập lịch chiếu](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Lập lịch chiếu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| Phim | maPhim VARCHAR(30) [PK]<br>tenPhim VARCHAR(100)<br>theLoai VARCHAR(100)<br>thoiLuong INT<br>moTa VARCHAR(255) |
| PhongChieu | maPhong VARCHAR(30) [PK]<br>tenPhong VARCHAR(100)<br>soCho INT |
| SuatChieu | maSuatChieu VARCHAR(30) [PK]<br>batDau TIMESTAMP<br>ketThuc TIMESTAMP<br>maPhim VARCHAR(30) [FK → Phim]<br>maPhong VARCHAR(30) [FK → PhongChieu] |


Không có hai suất của cùng phòng chồng lấn khoảng bắt đầu - kết thúc.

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

### FormTraCuuPhim.java

```java
public class FormTraCuuPhim {
    private TraCuuPhimController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuPhim() { }

    public void nhapTuKhoa(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonDoiTuong(String ma) {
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

### TraCuuPhimController.java

```java
public class TraCuuPhimController {

    public TraCuuPhimController() { }

    public List<Phim> timKiem(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public Phim xemChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormLapLichChieu.java

```java
public class FormLapLichChieu {
    private LapLichChieuController controller;
    private String thongBao;
    private Object ketQua;

    public FormLapLichChieu() { }

    public void chonKhoangGio() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void xacNhanLich() {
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

### LapLichChieuController.java

```java
public class LapLichChieuController {

    public LapLichChieuController() { }

    public List<PhongChieu> timPhongRanh(
            LocalDateTime batDau,
            LocalDateTime ketThuc) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<Phim> layPhim() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themPhim(Phim phim) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean lapLich(SuatChieu suat) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### Phim.java

```java
public class Phim {
    private String maPhim;
    private String tenPhim;
    private String theLoai;
    private int thoiLuong;
    private String moTa;

    public Phim() { }

    public List<Phim> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public Phim layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<Phim> layDangChieu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhongChieu.java

```java
public class PhongChieu {
    private String maPhong;
    private String tenPhong;
    private int soCho;

    public PhongChieu() { }

    public List<PhongChieu> timPhongRanh(
            LocalDateTime batDau,
            LocalDateTime ketThuc) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### SuatChieu.java

```java
public class SuatChieu {
    private String maSuatChieu;
    private LocalDateTime batDau;
    private LocalDateTime ketThuc;
    private Phim phim;
    private PhongChieu phongChieu;

    public SuatChieu() { }

    public boolean kiemTraKhongTrung() {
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

![Kiến trúc J2EE ba tầng của CineMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của CineMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
