# ĐỀ SỐ 14

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: CineMan (rạp chiếu phim).

Chức năng A: Đăng ký thành viên. Chức năng B: Bán vé tại quầy.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Đăng ký thành viên

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đăng ký thành viên |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Người đăng ký truy cập được chức năng; chưa có hồ sơ/thẻ trùng với thông tin định danh được sử dụng. |
| Hậu điều kiện | Hồ sơ khách hàng/thành viên được lưu thành công. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đăng ký; hệ thống hiển thị biểu mẫu.<br>2. Khách hàng nhập thông tin cá nhân.<br>3. Khách hàng gửi yêu cầu đăng ký.<br>4. Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ.<br>5. Hệ thống thông báo đăng ký thành công. |
| Luồng ngoại lệ | 4a1. Nếu thiếu/sai thông tin hoặc trùng định danh, hệ thống chỉ rõ lỗi và quay lại bước 2; không tạo hồ sơ mới.<br>4a2. Nếu lưu thất bại, hệ thống thông báo chưa đăng ký thành công; không để hồ sơ/thẻ được tạo dở dang. |


### Use case B: Bán vé tại quầy

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Bán vé tại quầy |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền bán vé; lịch chiếu/ghế/giá có sẵn. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. Nhân viên mở menu bán vé, hỏi tên phim và tìm phim.<br>2. Nhân viên chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Nhân viên chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Nhân viên chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, nhân viên nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé. Nếu thẻ hợp lệ thì hệ thống ghi nhận thẻ; không có thẻ vẫn tiếp tục mua vé.<br>6. Nhân viên thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đăng ký thành viên](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đăng ký thành viên. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Bán vé tại quầy](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Bán vé tại quầy. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đăng ký thành viên](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đăng ký thành viên. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Bán vé tại quầy](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Bán vé tại quầy. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| Phim | maPhim VARCHAR(30) [PK]<br>tenPhim VARCHAR(100)<br>theLoai VARCHAR(100)<br>thoiLuong INT<br>moTa VARCHAR(255) |
| PhongChieu | maPhong VARCHAR(30) [PK]<br>tenPhong VARCHAR(100)<br>soCho INT |
| Ghe | maGhe VARCHAR(30) [PK]<br>hang VARCHAR(100)<br>soGhe INT<br>maPhong VARCHAR(30) [FK → PhongChieu] |
| SuatChieu | maSuatChieu VARCHAR(30) [PK]<br>batDau TIMESTAMP<br>ketThuc TIMESTAMP<br>maPhim VARCHAR(30) [FK → Phim]<br>maPhong VARCHAR(30) [FK → PhongChieu] |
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

### FormDangKyThanhVien.java

```java
public class FormDangKyThanhVien {
    private DangKyThanhVienController controller;
    private String thongBao;
    private Object ketQua;

    public FormDangKyThanhVien() { }

    public void nhapHoSo() {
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

### DangKyThanhVienController.java

```java
public class DangKyThanhVienController {

    public DangKyThanhVienController() { }

    public boolean dangKy(KhachHang hoSo) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormBanVeTaiQuay.java

```java
public class FormBanVeTaiQuay {
    private BanVeTaiQuayController controller;
    private String thongBao;
    private Object ketQua;

    public FormBanVeTaiQuay() { }

    public void nhapTenPhim(String tuKhoa) {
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

### BanVeTaiQuayController.java

```java
public class BanVeTaiQuayController {

    public BanVeTaiQuayController() { }

    public List<Phim> timPhim(String tuKhoa) {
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

    public boolean them() {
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
