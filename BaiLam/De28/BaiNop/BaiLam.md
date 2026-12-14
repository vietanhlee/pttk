# ĐỀ SỐ 28

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: GaraMan (gara ô tô).

Chức năng A: Tra cứu dịch vụ/phụ tùng. Chức năng B: Thanh toán tại gara.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Tra cứu dịch vụ/phụ tùng

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tra cứu dịch vụ/phụ tùng |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Danh mục dịch vụ và phụ tùng có sẵn; phiên truy cập hợp lệ theo hệ thống. |
| Hậu điều kiện | Hiển thị chi tiết dịch vụ hoặc phụ tùng đã chọn; không tạo lần sửa chữa. |
| Luồng cơ bản | 1. Khách hàng mở chức năng tìm dịch vụ/phụ tùng.<br>2. Khách hàng chọn loại danh mục cần xem và nhập từ khóa tên.<br>3. Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp.<br>4. Khách hàng chọn một kết quả.<br>5. Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, thông báo và quay lại bước 2.<br>5a2. Nếu đối tượng không còn tồn tại, thông báo và trở lại bước 3. |


### Use case B: Thanh toán tại gara

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thanh toán tại gara |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền thanh toán; khách có lần sửa chữa chưa thanh toán. |
| Hậu điều kiện | Đúng lần sửa chữa được chốt tiền; hóa đơn được in; nhận thanh toán theo quy trình. |
| Luồng cơ bản | 1. Nhân viên mở menu thanh toán và tìm khách hàng theo tên.<br>2. Nếu có khách phù hợp, nhân viên chọn đúng khách; hệ thống lấy lần sửa chữa chưa thanh toán.<br>3. Hệ thống hiển thị chi tiết dịch vụ và phụ tùng đã dùng, số lượng, đơn giá và tổng tiền.<br>4. Nếu cần bổ sung, nhân viên thêm dịch vụ/phụ tùng thực tế đã dùng và hệ thống tính lại tổng tiền. Nếu các dòng bổ sung hợp lệ thì hệ thống ghi nhận và tính lại tiền.<br>5. Nhân viên xác nhận hóa đơn.<br>6. Nếu các dòng hợp lệ và lần sửa chữa chưa thanh toán, hệ thống chốt hóa đơn, in chứng từ; nhân viên nhận thanh toán từ khách. |
| Luồng ngoại lệ | 2a1. Nếu không có khách/lần sửa chưa thanh toán, thông báo và tìm lại tại bước 1; không tự tạo một lần sửa mới.<br>4a2. Nếu dòng bổ sung không hợp lệ, thông báo và sửa dòng tại bước 4.<br>6a3. Nếu hóa đơn đã thanh toán hoặc dữ liệu sai, không ghi nhận lặp; tải lại chi tiết để kiểm tra. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu dịch vụ/phụ tùng](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu dịch vụ/phụ tùng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Thanh toán tại gara](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Thanh toán tại gara. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu dịch vụ/phụ tùng](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu dịch vụ/phụ tùng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Thanh toán tại gara](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Thanh toán tại gara. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| DichVu | maDichVu VARCHAR(30) [PK]<br>tenDichVu VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2) |
| PhuTung | maPhuTung VARCHAR(30) [PK]<br>tenPhuTung VARCHAR(100)<br>donGia DECIMAL(18,2)<br>soLuongTon INT |
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| Xe | bienSo VARCHAR(30) [PK]<br>hangXe VARCHAR(100)<br>maKhachHang VARCHAR(30) [FK → KhachHang] |
| NhanVienKyThuat | maNhanVienKyThuat VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100) |
| PhieuSuaChua | maPhieuSuaChua VARCHAR(30) [PK]<br>ngayNhan TIMESTAMP<br>ngayThanhToan TIMESTAMP<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>bienSo VARCHAR(30) [FK → Xe]<br>maNhanVienKyThuat VARCHAR(30) [FK → NhanVienKyThuat]<br>trangThai VARCHAR(100)<br>tongTien DECIMAL(18,2) |
| ChiTietDichVu | maChiTiet VARCHAR(30) [PK]<br>maPhieuSuaChua VARCHAR(30) [FK → PhieuSuaChua]<br>maDichVu VARCHAR(30) [FK → DichVu]<br>soLuong INT<br>donGia DECIMAL(18,2) |
| ChiTietPhuTung | maChiTiet VARCHAR(30) [PK]<br>maPhieuSuaChua VARCHAR(30) [FK → PhieuSuaChua]<br>maPhuTung VARCHAR(30) [FK → PhuTung]<br>soLuong INT<br>donGia DECIMAL(18,2) |


Hai tập chi tiết dịch vụ/phụ tùng đều có thể rỗng riêng lẻ; tổng số mục của phiếu xác nhận phải ít nhất là một.

Quy ước mô hình: PhieuSuaChua lưu dữ liệu của một lần sửa và dữ liệu thanh toán; hóa đơn là bản in từ phiếu này. Xe được nhận diện bằng biển số.

Quy ước mô hình: Phạm vi tra cứu gồm dịch vụ và phụ tùng theo đoạn mô tả thao tác của đề.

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

### FormTraCuuDichVuPhuTung.java

```java
public class FormTraCuuDichVuPhuTung {
    private TraCuuDichVuPhuTungController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuDichVuPhuTung() { }

    public void nhapDieuKien(String loai, String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonKetQua(String loai, String ma) {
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

### TraCuuDichVuPhuTungController.java

```java
public class TraCuuDichVuPhuTungController {

    public TraCuuDichVuPhuTungController() { }

    public List<DichVu> timDichVu(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhuTung> timPhuTung(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public DichVu xemDichVu(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public PhuTung xemPhuTung(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormThanhToanGara.java

```java
public class FormThanhToanGara {
    private ThanhToanGaraController controller;
    private String thongBao;
    private Object ketQua;

    public FormThanhToanGara() { }

    public void timKhach(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonKhach(String maKhachHang) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void xacNhan() {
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

### ThanhToanGaraController.java

```java
public class ThanhToanGaraController {

    public ThanhToanGaraController() { }

    public List<KhachHang> timKhach(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhieuSuaChua> layLanSua(String maKhachHang) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public PhieuSuaChua layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void boSungDichVu(PhieuSuaChua phieu, ChiTietDichVu dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void boSungPhuTung(PhieuSuaChua phieu, ChiTietPhuTung dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean thanhToan(PhieuSuaChua phieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inHoaDon(PhieuSuaChua phieu) {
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

    public DichVu layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraHopLe() {
        return tenDichVu != null && !tenDichVu.isBlank();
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

    public PhuTung layChiTiet(String ma) {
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

    public List<KhachHang> timTheoTen(String tuKhoa) {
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

    public List<PhieuSuaChua> layChuaThanhToan(String maKhachHang) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public PhieuSuaChua layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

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

    public BigDecimal tinhTongTien() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean xacNhanThanhToan() {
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
