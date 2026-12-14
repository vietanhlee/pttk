# ĐỀ SỐ 17

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: CineMan (rạp chiếu phim).

Chức năng A: Tra cứu phim. Chức năng B: Thống kê khách hàng rạp phim theo doanh thu.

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


### Use case B: Thống kê khách hàng rạp phim theo doanh thu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thống kê khách hàng rạp phim theo doanh thu |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Nhân viên mở báo cáo và chọn thống kê khách hàng rạp phim theo doanh thu.<br>2. Nhân viên chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Nếu đối tượng đã chọn còn hợp lệ, nhân viên chọn một đối tượng; hệ thống hiển thị các lần giao dịch mua vé của khách của đúng đối tượng trong khoảng ngày đã chọn. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu phim](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu phim. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Thống kê khách hàng rạp phim theo doanh thu](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Thống kê khách hàng rạp phim theo doanh thu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu phim](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu phim. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Thống kê khách hàng rạp phim theo doanh thu](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Thống kê khách hàng rạp phim theo doanh thu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| HoaDonVe | maHoaDonVe VARCHAR(30) [PK]<br>ngayLap TIMESTAMP<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) [FK → KhachHang] |
| Ve | maVe VARCHAR(30) [PK]<br>maSuatChieu VARCHAR(30) [FK → SuatChieu]<br>maGhe VARCHAR(30) [FK → Ghe]<br>maHoaDonVe VARCHAR(30) [FK → HoaDonVe]<br>giaVe DECIMAL(18,2) |
| PhongChieu | maPhong VARCHAR(30) [PK]<br>tenPhong VARCHAR(100)<br>soCho INT |
| SuatChieu | maSuatChieu VARCHAR(30) [PK]<br>batDau TIMESTAMP<br>ketThuc TIMESTAMP<br>maPhim VARCHAR(30) [FK → Phim]<br>maPhong VARCHAR(30) [FK → PhongChieu] |
| Ghe | maGhe VARCHAR(30) [PK]<br>hang VARCHAR(100)<br>soGhe INT<br>maPhong VARCHAR(30) [FK → PhongChieu] |


Chỉ tiêu báo cáo: doanh thu. Công thức tổng hợp: SUM(HoaDonVe.tongTien) theo KhachHang, mỗi hóa đơn đúng một lần; lọc ngayLap. Không cộng hóa đơn khách lẻ không xác định vào một khách bất kỳ.

Cặp (maSuatChieu, maGhe) trên vé có hiệu lực là duy nhất; không bán trùng ghế trong cùng suất.

Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

Quy ước mô hình: Báo cáo doanh thu chỉ lấy giao dịch đã thanh toán; tiền trên chi tiết là giá giao dịch được ghi nhận.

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

### FormKhachHangRapPhimTheoDoanhThu.java

```java
public class FormKhachHangRapPhimTheoDoanhThu {
    private KhachHangRapPhimTheoDoanhThuController controller;
    private String thongBao;
    private Object ketQua;

    public FormKhachHangRapPhimTheoDoanhThu() { }

    public void chonKhoangNgay(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonDoiTuong(String maDoiTuong) {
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

### KhachHangRapPhimTheoDoanhThuController.java

```java
public class KhachHangRapPhimTheoDoanhThuController {

    public KhachHangRapPhimTheoDoanhThuController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<HoaDonVe> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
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

    public boolean kiemTraHopLe() {
        return tenPhim != null && !tenPhim.isBlank();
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

    public List<DongThongKe> thongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<HoaDonVe> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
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

    public BigDecimal tinhTongTien() {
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

    public List<SuatChieu> layTheoPhim(String maPhim) {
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

### DongThongKe.java

```java
public class DongThongKe {
    private String maDoiTuong;
    private String tenDoiTuong;
    private BigDecimal giaTri;

    public DongThongKe() { }

    public BigDecimal layGiaTri() {
        return giaTri;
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
