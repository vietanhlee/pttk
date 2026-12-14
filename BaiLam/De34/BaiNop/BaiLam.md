# ĐỀ SỐ 34

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: ShopMan (bán hàng trực tuyến).

Chức năng A: Tra cứu mặt hàng. Chức năng B: Duyệt đơn và xuất/giao hàng.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Tra cứu mặt hàng

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tra cứu mặt hàng |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Danh mục đã tồn tại; có phiên truy cập phù hợp. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Khách hàng mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Khách hàng nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Khách hàng chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


### Use case B: Duyệt đơn và xuất/giao hàng

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Duyệt đơn và xuất/giao hàng |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền duyệt; đã có đơn đặt; có nhân viên giao hàng để phân công. |
| Hậu điều kiện | Đơn được phân công giao và chuyển sang đã xuất; hàng và hóa đơn được bàn giao cho người giao. |
| Luồng cơ bản | 1. Nhân viên mở menu duyệt đơn.<br>2. Nếu có đơn chưa xuất, hệ thống hiển thị danh sách; nhân viên chọn một đơn.<br>3. Hệ thống hiển thị thông tin đơn và danh sách nhân viên giao hàng.<br>4. Nhân viên chọn người giao và xác nhận xuất.<br>5. Nếu đơn vẫn chưa xuất và người giao hợp lệ, hệ thống lưu người giao, cập nhật trạng thái đã xuất.<br>6. Hệ thống in hóa đơn; nhân viên bàn giao hàng và hóa đơn cho người giao đã chọn. |
| Luồng ngoại lệ | 2a1. Nếu không có đơn chưa xuất, thông báo và kết thúc.<br>5a2. Nếu đơn đã được xử lý hoặc chưa chọn người giao hợp lệ, thông báo và tải lại đơn/người giao; không xuất lần nữa. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu mặt hàng](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu mặt hàng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Duyệt đơn và xuất/giao hàng](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Duyệt đơn và xuất/giao hàng. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu mặt hàng](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu mặt hàng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Duyệt đơn và xuất/giao hàng](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Duyệt đơn và xuất/giao hàng. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| DonHang | maDonHang VARCHAR(30) [PK]<br>ngayDat TIMESTAMP<br>trangThai VARCHAR(100)<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>maNhanVienGiaoHang VARCHAR(30) [FK → NhanVienGiaoHang] |
| ChiTietDonHang | maChiTiet VARCHAR(30) [PK]<br>maDonHang VARCHAR(30) [FK → DonHang]<br>maMatHang VARCHAR(30) [FK → MatHang]<br>soLuong INT<br>donGia DECIMAL(18,2) |
| NhanVienGiaoHang | maNhanVienGiaoHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100) |


Đơn đã xuất phải có người giao; đơn chưa phân công cho phép FK người giao NULL.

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

### FormTraCuuMatHang.java

```java
public class FormTraCuuMatHang {
    private TraCuuMatHangController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuMatHang() { }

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

### TraCuuMatHangController.java

```java
public class TraCuuMatHangController {

    public TraCuuMatHangController() { }

    public List<MatHang> timKiem(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public MatHang xemChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormDuyetDonGiaoHang.java

```java
public class FormDuyetDonGiaoHang {
    private DuyetDonGiaoHangController controller;
    private String thongBao;
    private Object ketQua;

    public FormDuyetDonGiaoHang() { }

    public void moDuyetDon() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonDon(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void xacNhanXuat() {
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

### DuyetDonGiaoHangController.java

```java
public class DuyetDonGiaoHangController {

    public DuyetDonGiaoHangController() { }

    public List<DonHang> layDonChuaXuat() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<NhanVienGiaoHang> layNguoiGiao() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean duyetDon(DonHang don, NhanVienGiaoHang nguoiGiao) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inHoaDon(DonHang don) {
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

    public List<MatHang> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public MatHang layChiTiet(String ma) {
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
    private NhanVienGiaoHang nhanVienGiaoHang;
    private List<ChiTietDonHang> dsChiTietDonHang = new ArrayList<>();

    public DonHang() { }

    public List<DonHang> layChuaXuat() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void phanCong(NhanVienGiaoHang nhanVien) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void capNhatTrangThai(String trangThai) {
        this.trangThai = trangThai;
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

    public BigDecimal tinhThanhTien() {
        return donGia.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

### NhanVienGiaoHang.java

```java
public class NhanVienGiaoHang {
    private String maNhanVienGiaoHang;
    private String hoTen;
    private String soDienThoai;

    public NhanVienGiaoHang() { }

    public List<NhanVienGiaoHang> layDanhSach() {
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
