# ĐỀ SỐ 31

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: GaraMan (gara ô tô).

Chức năng A: Đặt lịch hẹn gara. Chức năng B: Thống kê nhà cung cấp theo lượng nhập.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Đặt lịch hẹn gara

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đặt lịch hẹn gara |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Khách hàng truy cập được chức năng đăng ký lịch hẹn. |
| Hậu điều kiện | Lịch hẹn được lưu với thông tin khách và thời điểm; chưa phải phiếu sửa chữa. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt lịch hẹn.<br>2. Khách hàng chọn ngày giờ.<br>3. Khách hàng nhập thông tin cá nhân và xác nhận.<br>4. Nếu thời điểm và thông tin cá nhân hợp lệ, hệ thống ghi nhận yêu cầu.<br>5. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin/thời điểm không hợp lệ, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


### Use case B: Thống kê nhà cung cấp theo lượng nhập

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thống kê nhà cung cấp theo lượng nhập |
| Tác nhân chính | Quản lý |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Quản lý mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập.<br>2. Quản lý chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách.<br>4. Nếu đối tượng đã chọn còn hợp lệ, quản lý chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Quản lý chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đặt lịch hẹn gara](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đặt lịch hẹn gara. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Thống kê nhà cung cấp theo lượng nhập](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Thống kê nhà cung cấp theo lượng nhập. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đặt lịch hẹn gara](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đặt lịch hẹn gara. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Thống kê nhà cung cấp theo lượng nhập](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Thống kê nhà cung cấp theo lượng nhập. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| LichHen | maLichHen VARCHAR(30) [PK]<br>thoiDiem TIMESTAMP<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>trangThai VARCHAR(100) |
| NhaCungCap | maNhaCungCap VARCHAR(30) [PK]<br>tenNhaCungCap VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>diaChi VARCHAR(255) |
| NhanVien | maNhanVien VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) |
| PhieuNhap | maPhieuNhap VARCHAR(30) [PK]<br>ngayNhap TIMESTAMP<br>maNhaCungCap VARCHAR(30) [FK → NhaCungCap]<br>maNhanVien VARCHAR(30) [FK → NhanVien]<br>tongTien DECIMAL(18,2) |
| ChiTietPhieuNhap | maChiTiet VARCHAR(30) [PK]<br>maPhieuNhap VARCHAR(30) [FK → PhieuNhap]<br>maPhuTung VARCHAR(30) [FK → PhuTung]<br>soLuong INT<br>donGia DECIMAL(18,2) |
| PhuTung | maPhuTung VARCHAR(30) [PK]<br>tenPhuTung VARCHAR(100)<br>donGia DECIMAL(18,2)<br>soLuongTon INT |


Chỉ tiêu báo cáo: số lượng nhập. Công thức tổng hợp: SUM(ChiTietPhieuNhap.soLuong) theo NhaCungCap qua PhieuNhap, lọc ngayNhap; không SUM(tổng tiền).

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

### FormDatLichHen.java

```java
public class FormDatLichHen {
    private DatLichHenController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatLichHen() { }

    public void chonNgayGio(LocalDateTime thoiDiem) {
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

### DatLichHenController.java

```java
public class DatLichHenController {

    public DatLichHenController() { }

    public boolean dat(LichHen yeuCau) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormNhaCungCapTheoLuongNhap.java

```java
public class FormNhaCungCapTheoLuongNhap {
    private NhaCungCapTheoLuongNhapController controller;
    private String thongBao;
    private Object ketQua;

    public FormNhaCungCapTheoLuongNhap() { }

    public void chonKhoangNgay(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonDoiTuong(String maDoiTuong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonPhatSinh(String ma) {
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

### NhaCungCapTheoLuongNhapController.java

```java
public class NhaCungCapTheoLuongNhapController {

    public NhaCungCapTheoLuongNhapController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhieuNhap> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public PhieuNhap xemChiTiet(String ma) {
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

### LichHen.java

```java
public class LichHen {
    private String maLichHen;
    private LocalDateTime thoiDiem;
    private KhachHang khachHang;
    private String trangThai;

    public LichHen() { }

    public boolean kiemTraHopLe() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### NhaCungCap.java

```java
public class NhaCungCap {
    private String maNhaCungCap;
    private String tenNhaCungCap;
    private String soDienThoai;
    private String diaChi;

    public NhaCungCap() { }

    public List<DongThongKe> thongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhieuNhap> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### NhanVien.java

```java
public class NhanVien {
    private String maNhanVien;
    private String hoTen;
    private String vaiTro;

    public NhanVien() { }

    public boolean kiemTraQuyen(String chucNang) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhieuNhap.java

```java
public class PhieuNhap {
    private String maPhieuNhap;
    private LocalDateTime ngayNhap;
    private NhaCungCap nhaCungCap;
    private NhanVien nhanVien;
    private BigDecimal tongTien;
    private List<ChiTietPhieuNhap> dsChiTietPhieuNhap = new ArrayList<>();

    public PhieuNhap() { }

    public PhieuNhap layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietPhieuNhap.java

```java
public class ChiTietPhieuNhap {
    private String maChiTiet;
    private PhieuNhap phieuNhap;
    private PhuTung phuTung;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietPhieuNhap() { }

    public BigDecimal tinhThanhTien() {
        return donGia.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

### PhuTung.java

```java
public class PhuTung {
    private String maPhuTung;
    private String tenPhuTung;
    private BigDecimal donGia;
    private int soLuongTon;

    public PhuTung() { }

    public PhuTung layChiTiet(String ma) {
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

![Kiến trúc J2EE ba tầng của GaraMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của GaraMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
