# ĐỀ SỐ 26

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: GaraMan (gara ô tô).

Chức năng A: Tra cứu dịch vụ/phụ tùng. Chức năng B: Nhập phụ tùng từ nhà cung cấp.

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


### Use case B: Nhập phụ tùng từ nhà cung cấp

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Nhập phụ tùng từ nhà cung cấp |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng được lưu nhất quán, số lượng nhận được ghi nhận; in chứng từ và nhân viên thanh toán cho nhà cung cấp. |
| Luồng cơ bản | 1. Nhân viên mở chức năng nhập phụ tùng.<br>2. Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. Nếu thông tin nhà cung cấp thêm mới hợp lệ thì hệ thống lưu để nhân viên chọn.<br>3. Lặp cho từng phụ tùng: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại.<br>4. Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ phụ tùng.<br>5. Nhân viên gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu dịch vụ/phụ tùng](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu dịch vụ/phụ tùng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Nhập phụ tùng từ nhà cung cấp](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Nhập phụ tùng từ nhà cung cấp. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu dịch vụ/phụ tùng](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu dịch vụ/phụ tùng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Nhập phụ tùng từ nhà cung cấp](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Nhập phụ tùng từ nhà cung cấp. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| NhaCungCap | maNhaCungCap VARCHAR(30) [PK]<br>tenNhaCungCap VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>diaChi VARCHAR(255) |
| NhanVien | maNhanVien VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) |
| PhieuNhap | maPhieuNhap VARCHAR(30) [PK]<br>ngayNhap TIMESTAMP<br>maNhaCungCap VARCHAR(30) [FK → NhaCungCap]<br>maNhanVien VARCHAR(30) [FK → NhanVien]<br>tongTien DECIMAL(18,2) |
| ChiTietPhieuNhap | maChiTiet VARCHAR(30) [PK]<br>maPhieuNhap VARCHAR(30) [FK → PhieuNhap]<br>maPhuTung VARCHAR(30) [FK → PhuTung]<br>soLuong INT<br>donGia DECIMAL(18,2) |


Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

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

### FormNhapTuNhaCungCap.java

```java
public class FormNhapTuNhaCungCap {
    private NhapTuNhaCungCapController controller;
    private String thongBao;
    private Object ketQua;

    public FormNhapTuNhaCungCap() { }

    public void timNhaCungCap(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void nhapDong(String ma, int soLuong, BigDecimal donGia) {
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

### NhapTuNhaCungCapController.java

```java
public class NhapTuNhaCungCapController {

    public NhapTuNhaCungCapController() { }

    public List<NhaCungCap> timNhaCungCap(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themNhaCungCap(NhaCungCap ncc) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhuTung> timPhuTung(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themPhuTung(PhuTung phuTung) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themDong(PhieuNhap phieu, ChiTietPhieuNhap dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean xacNhanNhap(PhieuNhap phieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inPhieu(PhieuNhap phieu) {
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

    public boolean them() {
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

    public List<NhaCungCap> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean them() {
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

    public void themDong(ChiTietPhieuNhap dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietPhieuNhap.add(dong);
    }

    public BigDecimal tinhTongTien() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean luu() {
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

    public boolean kiemTraHopLe() {
        return soLuong > 0 && donGia != null
                && donGia.compareTo(BigDecimal.ZERO) >= 0;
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
