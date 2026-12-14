# ĐỀ SỐ 27

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: GaraMan (gara ô tô).

Chức năng A: Đặt lịch hẹn gara. Chức năng B: Nhận xe vào sửa và phân công kỹ thuật.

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


### Use case B: Nhận xe vào sửa và phân công kỹ thuật

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Nhận xe vào sửa và phân công kỹ thuật |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền tiếp nhận; danh mục dịch vụ/phụ tùng và kỹ thuật viên có sẵn. |
| Hậu điều kiện | Phiếu sửa chữa, các mục sử dụng và người kỹ thuật phụ trách được ghi nhận; chưa ghi nhận đã thanh toán. |
| Luồng cơ bản | 1. Nhân viên mở menu nhận xe.<br>2. Nhân viên tìm và chọn khách theo tên; nếu chưa có thì thêm thông tin khách rồi chọn lại. Nếu hồ sơ khách thêm mới hợp lệ thì hệ thống lưu để nhân viên tiếp tục chọn.<br>3. Nhân viên xác định xe của khách cho lần tiếp nhận.<br>4. Lặp cho các dịch vụ/phụ tùng cần dùng: tìm theo tên, nếu có kết quả thì chọn đúng mục vào danh sách.<br>5. Nhân viên chọn một kỹ thuật viên phục vụ.<br>6. Nhân viên xác nhận.<br>7. Nếu có khách/xe hợp lệ, ít nhất một mục sử dụng và kỹ thuật viên hợp lệ, hệ thống lưu phiếu cùng chi tiết và báo thành công. |
| Luồng ngoại lệ | 2a1. Nếu hồ sơ khách thêm mới thiếu/sai, thông báo và sửa tại bước 2.<br>4a2. Nếu không có mục phù hợp, thông báo và tìm/chọn lại tại bước 4.<br>7a3. Nếu chưa chọn kỹ thuật viên hoặc danh sách rỗng, thông báo và bổ sung ở bước 4–5; không lưu phiếu thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đặt lịch hẹn gara](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đặt lịch hẹn gara. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Nhận xe vào sửa và phân công kỹ thuật](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Nhận xe vào sửa và phân công kỹ thuật. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đặt lịch hẹn gara](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đặt lịch hẹn gara. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Nhận xe vào sửa và phân công kỹ thuật](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Nhận xe vào sửa và phân công kỹ thuật. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| Xe | bienSo VARCHAR(30) [PK]<br>hangXe VARCHAR(100)<br>maKhachHang VARCHAR(30) [FK → KhachHang] |
| NhanVienKyThuat | maNhanVienKyThuat VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100) |
| PhieuSuaChua | maPhieuSuaChua VARCHAR(30) [PK]<br>ngayNhan TIMESTAMP<br>ngayThanhToan TIMESTAMP<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>bienSo VARCHAR(30) [FK → Xe]<br>maNhanVienKyThuat VARCHAR(30) [FK → NhanVienKyThuat]<br>trangThai VARCHAR(100)<br>tongTien DECIMAL(18,2) |
| DichVu | maDichVu VARCHAR(30) [PK]<br>tenDichVu VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2) |
| PhuTung | maPhuTung VARCHAR(30) [PK]<br>tenPhuTung VARCHAR(100)<br>donGia DECIMAL(18,2)<br>soLuongTon INT |
| ChiTietDichVu | maChiTiet VARCHAR(30) [PK]<br>maPhieuSuaChua VARCHAR(30) [FK → PhieuSuaChua]<br>maDichVu VARCHAR(30) [FK → DichVu]<br>soLuong INT<br>donGia DECIMAL(18,2) |
| ChiTietPhuTung | maChiTiet VARCHAR(30) [PK]<br>maPhieuSuaChua VARCHAR(30) [FK → PhieuSuaChua]<br>maPhuTung VARCHAR(30) [FK → PhuTung]<br>soLuong INT<br>donGia DECIMAL(18,2) |


Hai tập chi tiết dịch vụ/phụ tùng đều có thể rỗng riêng lẻ; tổng số mục của phiếu xác nhận phải ít nhất là một.

Quy ước mô hình: PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.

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

### FormTiepNhanSuaChua.java

```java
public class FormTiepNhanSuaChua {
    private TiepNhanSuaChuaController controller;
    private String thongBao;
    private Object ketQua;

    public FormTiepNhanSuaChua() { }

    public void timKhach(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonMucSuDung() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonKyThuatVaXacNhan() {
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

### TiepNhanSuaChuaController.java

```java
public class TiepNhanSuaChuaController {

    public TiepNhanSuaChuaController() { }

    public List<KhachHang> timKhach(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themKhach(KhachHang khach) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<DichVu> timDichVu(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void themDichVu(PhieuSuaChua phieu, ChiTietDichVu dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhuTung> timPhuTung(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void themPhuTung(PhieuSuaChua phieu, ChiTietPhuTung dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<NhanVienKyThuat> layKyThuatVien() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean tiepNhan(PhieuSuaChua phieu) {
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

    public List<KhachHang> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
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

### Xe.java

```java
public class Xe {
    private String bienSo;
    private String hangXe;
    private KhachHang khachHang;

    public Xe() { }

    public boolean kiemTraHopLe() {
        return bienSo != null && !bienSo.isBlank();
    }
}
```

### NhanVienKyThuat.java

```java
public class NhanVienKyThuat {
    private String maNhanVienKyThuat;
    private String hoTen;
    private String soDienThoai;

    public NhanVienKyThuat() { }

    public List<NhanVienKyThuat> layDanhSach() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhieuSuaChua.java

```java
public class PhieuSuaChua {
    private String maPhieuSuaChua;
    private LocalDateTime ngayNhan;
    private LocalDateTime ngayThanhToan;
    private KhachHang khachHang;
    private Xe xe;
    private NhanVienKyThuat kyThuatVien;
    private String trangThai;
    private BigDecimal tongTien;
    private List<ChiTietDichVu> dsChiTietDichVu = new ArrayList<>();
    private List<ChiTietPhuTung> dsChiTietPhuTung = new ArrayList<>();

    public PhieuSuaChua() { }

    public void themDichVu(ChiTietDichVu dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietDichVu.add(dong);
    }

    public void themPhuTung(ChiTietPhuTung dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietPhuTung.add(dong);
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### DichVu.java

```java
public class DichVu {
    private String maDichVu;
    private String tenDichVu;
    private String moTa;
    private BigDecimal donGia;

    public DichVu() { }

    public List<DichVu> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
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

    public List<PhuTung> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietDichVu.java

```java
public class ChiTietDichVu {
    private String maChiTiet;
    private PhieuSuaChua phieuSuaChua;
    private DichVu dichVu;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietDichVu() { }

    public BigDecimal tinhThanhTien() {
        return donGia.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

### ChiTietPhuTung.java

```java
public class ChiTietPhuTung {
    private String maChiTiet;
    private PhieuSuaChua phieuSuaChua;
    private PhuTung phuTung;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietPhuTung() { }

    public BigDecimal tinhThanhTien() {
        return donGia.multiply(BigDecimal.valueOf(soLuong));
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
