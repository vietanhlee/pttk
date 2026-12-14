# ĐỀ SỐ 13

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: CineMan (rạp chiếu phim).

Chức năng A: Thêm thông tin phim. Chức năng B: Mua vé trực tuyến.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Thêm thông tin phim

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thêm thông tin phim |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập, có quyền quản lý danh mục; danh mục sẵn sàng tiếp nhận đối tượng mới. |
| Hậu điều kiện | Đối tượng mới được lưu; hệ thống báo thành công. |
| Luồng cơ bản | 1. Nhân viên mở quản lý danh mục và chọn thêm mới.<br>2. Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng.<br>3. Nhân viên xác nhận thêm mới.<br>4. Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới.<br>5. Hệ thống thông báo thêm thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin thiếu/sai hoặc mã trùng, thông báo lỗi và trở lại bước 2; chưa lưu bản ghi mới. |


### Use case B: Mua vé trực tuyến

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Mua vé trực tuyến |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Có phim, suất chiếu và ghế để bán; phiên truy cập hợp lệ theo yêu cầu hệ thống. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. Khách hàng mở menu mua vé; hệ thống hiển thị danh sách phim.<br>2. Khách hàng chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Khách hàng chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Khách hàng chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, khách hàng nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé. Nếu thẻ hợp lệ thì hệ thống ghi nhận thẻ; không có thẻ vẫn tiếp tục mua vé.<br>6. Khách hàng thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Thêm thông tin phim](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Thêm thông tin phim. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Mua vé trực tuyến](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Mua vé trực tuyến. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Thêm thông tin phim](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Thêm thông tin phim. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Mua vé trực tuyến](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Mua vé trực tuyến. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| Ghe | maGhe VARCHAR(30) [PK]<br>hang VARCHAR(100)<br>soGhe INT<br>maPhong VARCHAR(30) [FK → PhongChieu] |
| SuatChieu | maSuatChieu VARCHAR(30) [PK]<br>batDau TIMESTAMP<br>ketThuc TIMESTAMP<br>maPhim VARCHAR(30) [FK → Phim]<br>maPhong VARCHAR(30) [FK → PhongChieu] |
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| TheThanhVien | maThe VARCHAR(30) [PK]<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>trangThai VARCHAR(100) |
| HoaDonVe | maHoaDonVe VARCHAR(30) [PK]<br>ngayLap TIMESTAMP<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) [FK → KhachHang] |
| Ve | maVe VARCHAR(30) [PK]<br>maSuatChieu VARCHAR(30) [FK → SuatChieu]<br>maGhe VARCHAR(30) [FK → Ghe]<br>maHoaDonVe VARCHAR(30) [FK → HoaDonVe]<br>giaVe DECIMAL(18,2) |


UNIQUE(TheThanhVien.maKhachHang).

Cặp (maSuatChieu, maGhe) trên vé có hiệu lực là duy nhất; không bán trùng ghế trong cùng suất.

Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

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

    public boolean them(Phim doiTuong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormMuaVeTrucTuyen.java

```java
public class FormMuaVeTrucTuyen {
    private MuaVeTrucTuyenController controller;
    private String thongBao;
    private Object ketQua;

    public FormMuaVeTrucTuyen() { }

    public void moMuaVe() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonPhim(String maPhim) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonSuat(String maSuat) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonGhe(String maGhe) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void xacNhanThanhToan() {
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

### MuaVeTrucTuyenController.java

```java
public class MuaVeTrucTuyenController {

    public MuaVeTrucTuyenController() { }

    public List<Phim> layPhim() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<SuatChieu> laySuatChieu(String maPhim) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<Ghe> layGheTrong(SuatChieu suat) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraThe(TheThanhVien the) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean muaVe(Ve ve, HoaDonVe hoaDon) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inVeVaHoaDon(Ve ve, HoaDonVe hoaDon) {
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

    public boolean kiemTraHopLe() {
        return tenPhim != null && !tenPhim.isBlank();
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<Phim> layDangChieu() {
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

### Ghe.java

```java
public class Ghe {
    private String maGhe;
    private String hang;
    private int soGhe;
    private PhongChieu phongChieu;

    public Ghe() { }

    public List<Ghe> layTheoPhong(String maPhong) {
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

    public List<SuatChieu> layTheoPhim(String maPhim) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<Ghe> layGheTrong() {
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

### TheThanhVien.java

```java
public class TheThanhVien {
    private String maThe;
    private KhachHang khachHang;
    private String trangThai;

    public TheThanhVien() { }

    public boolean kiemTraHieuLuc() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### HoaDonVe.java

```java
public class HoaDonVe {
    private String maHoaDonVe;
    private LocalDateTime ngayLap;
    private BigDecimal tongTien;
    private KhachHang khachHang;
    private List<Ve> dsVe = new ArrayList<>();

    public HoaDonVe() { }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### Ve.java

```java
public class Ve {
    private String maVe;
    private SuatChieu suatChieu;
    private Ghe ghe;
    private HoaDonVe hoaDonVe;
    private BigDecimal giaVe;

    public Ve() { }

    public boolean kiemTraGheConTrong() {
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
