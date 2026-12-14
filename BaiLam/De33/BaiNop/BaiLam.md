# ĐỀ SỐ 33

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: ShopMan (bán hàng trực tuyến).

Chức năng A: Thêm thông tin mặt hàng. Chức năng B: Đặt hàng qua giỏ hàng.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Thêm thông tin mặt hàng

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thêm thông tin mặt hàng |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập, có quyền quản lý danh mục; danh mục sẵn sàng tiếp nhận đối tượng mới. |
| Hậu điều kiện | Đối tượng mới được lưu; hệ thống báo thành công. |
| Luồng cơ bản | 1. Nhân viên mở quản lý danh mục và chọn thêm mới.<br>2. Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng.<br>3. Nhân viên xác nhận thêm mới.<br>4. Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới.<br>5. Hệ thống thông báo thêm thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin thiếu/sai hoặc mã trùng, thông báo lỗi và trở lại bước 2; chưa lưu bản ghi mới. |


### Use case B: Đặt hàng qua giỏ hàng

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đặt hàng qua giỏ hàng |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Khách hàng được xác định; danh mục hàng có sẵn. |
| Hậu điều kiện | Đơn và các dòng được lưu cho khách; chưa được coi là đã xuất kho/thanh toán. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt hàng trực tuyến.<br>2. Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả.<br>3. Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng.<br>4. Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>5. Khách hàng mở giỏ hàng và gửi đặt hàng.<br>6. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>6a2. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Thêm thông tin mặt hàng](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Thêm thông tin mặt hàng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Đặt hàng qua giỏ hàng](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Đặt hàng qua giỏ hàng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Thêm thông tin mặt hàng](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Thêm thông tin mặt hàng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Đặt hàng qua giỏ hàng](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Đặt hàng qua giỏ hàng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| MatHang | maMatHang VARCHAR(30) [PK]<br>tenMatHang VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2)<br>soLuongTon INT |
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| DonHang | maDonHang VARCHAR(30) [PK]<br>ngayDat TIMESTAMP<br>trangThai VARCHAR(100)<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) [FK → KhachHang] |
| ChiTietDonHang | maChiTiet VARCHAR(30) [PK]<br>maDonHang VARCHAR(30) [FK → DonHang]<br>maMatHang VARCHAR(30) [FK → MatHang]<br>soLuong INT<br>donGia DECIMAL(18,2) |


Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

Quy ước mô hình: DonHang biểu diễn đơn/hóa đơn bán hàng trong phạm vi đề; các dòng lưu số lượng và đơn giá tại thời điểm giao dịch.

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

    public boolean them(MatHang doiTuong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormDatHangQuaGio.java

```java
public class FormDatHangQuaGio {
    private DatHangQuaGioController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatHangQuaGio() { }

    public void chonDong(String tuKhoa, int soLuong) {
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

### DatHangQuaGioController.java

```java
public class DatHangQuaGioController {

    public DatHangQuaGioController() { }

    public List<MatHang> timDanhMuc(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themDong(DonHang chungTu, ChiTietDonHang dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean dat(DonHang chungTu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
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

    public boolean kiemTraHopLe() {
        return tenMatHang != null && !tenMatHang.isBlank();
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<MatHang> timTheoTen(String tuKhoa) {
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

### DonHang.java

```java
public class DonHang {
    private String maDonHang;
    private LocalDateTime ngayDat;
    private String trangThai;
    private BigDecimal tongTien;
    private KhachHang khachHang;
    private List<ChiTietDonHang> dsChiTietDonHang = new ArrayList<>();

    public DonHang() { }

    public void themDong(ChiTietDonHang dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietDonHang.add(dong);
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietDonHang.java

```java
public class ChiTietDonHang {
    private String maChiTiet;
    private DonHang donHang;
    private MatHang matHang;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietDonHang() { }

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

![Kiến trúc J2EE ba tầng của ShopMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của ShopMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
