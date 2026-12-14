# ĐỀ SỐ 32

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: ShopMan (bán hàng trực tuyến).

Chức năng A: Đăng ký thành viên. Chức năng B: Nhập mặt hàng từ nhà cung cấp.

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


### Use case B: Nhập mặt hàng từ nhà cung cấp

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Nhập mặt hàng từ nhà cung cấp |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng được lưu nhất quán, số lượng nhận được ghi nhận; in chứng từ và nhân viên thanh toán cho nhà cung cấp. |
| Luồng cơ bản | 1. Nhân viên mở chức năng nhập mặt hàng.<br>2. Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. Nếu thông tin nhà cung cấp thêm mới hợp lệ thì hệ thống lưu để nhân viên chọn.<br>3. Lặp cho từng mặt hàng: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại.<br>4. Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ mặt hàng.<br>5. Nhân viên gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đăng ký thành viên](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đăng ký thành viên. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Nhập mặt hàng từ nhà cung cấp](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Nhập mặt hàng từ nhà cung cấp. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đăng ký thành viên](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đăng ký thành viên. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Nhập mặt hàng từ nhà cung cấp](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Nhập mặt hàng từ nhà cung cấp. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| NhaCungCap | maNhaCungCap VARCHAR(30) [PK]<br>tenNhaCungCap VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>diaChi VARCHAR(255) |
| NhanVien | maNhanVien VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) |
| PhieuNhap | maPhieuNhap VARCHAR(30) [PK]<br>ngayNhap TIMESTAMP<br>maNhaCungCap VARCHAR(30) [FK → NhaCungCap]<br>maNhanVien VARCHAR(30) [FK → NhanVien]<br>tongTien DECIMAL(18,2) |
| ChiTietPhieuNhap | maChiTiet VARCHAR(30) [PK]<br>maPhieuNhap VARCHAR(30) [FK → PhieuNhap]<br>maMatHang VARCHAR(30) [FK → MatHang]<br>soLuong INT<br>donGia DECIMAL(18,2) |
| MatHang | maMatHang VARCHAR(30) [PK]<br>tenMatHang VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2)<br>soLuongTon INT |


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

    public List<MatHang> timMatHang(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themMatHang(MatHang matHang) {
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
    private MatHang matHang;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietPhieuNhap() { }

    public boolean kiemTraHopLe() {
        return soLuong > 0 && donGia != null
                && donGia.compareTo(BigDecimal.ZERO) >= 0;
    }
}
```

### MatHang.java

```java
public class MatHang {
    private String maMatHang;
    private String tenMatHang;
    private String moTa;
    private BigDecimal donGia;
    private int soLuongTon;

    public MatHang() { }

    public List<MatHang> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

## Câu 5a. Biểu đồ gói

![Tổ chức toàn bộ lớp của hai use case thành các package](../HinhAnh/Cau5aBieuDoGoi.png)

Tổ chức toàn bộ lớp của hai use case thành các package. [Mở ảnh PNG](../HinhAnh/Cau5aBieuDoGoi.png).

## Câu 5b. Biểu đồ triển khai

![Kiến trúc J2EE ba tầng của ShopMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của ShopMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
