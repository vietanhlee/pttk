# ĐỀ SỐ 19

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: RestMan (nhà hàng).

Chức năng A: Sửa thông tin món ăn. Chức năng B: Đặt món theo bàn đã đặt.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Sửa thông tin món ăn

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Sửa thông tin món ăn |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập, có quyền quản lý danh mục; đối tượng cần sửa đã tồn tại. |
| Hậu điều kiện | Thông tin bản ghi đã chọn được cập nhật; không tạo bản ghi mới. |
| Luồng cơ bản | 1. Nhân viên mở quản lý danh mục và chọn sửa thông tin.<br>2. Nhân viên nhập tên để tìm đối tượng cần sửa.<br>3. Nếu có kết quả, hệ thống hiển thị danh sách; nhân viên chọn đúng đối tượng.<br>4. Hệ thống hiển thị thông tin hiện có; nhân viên sửa các trường và gửi yêu cầu.<br>5. Nếu dữ liệu mới hợp lệ và bản ghi còn tồn tại, hệ thống cập nhật đúng bản ghi đã chọn, giữ nguyên mã định danh.<br>6. Hệ thống thông báo sửa thành công. |
| Luồng ngoại lệ | 3a1. Nếu không tìm thấy, thông báo và nhập lại từ khóa ở bước 2.<br>5a2. Nếu dữ liệu sửa không hợp lệ/bản ghi không còn tồn tại, thông báo và trở lại bước 4. |


### Use case B: Đặt món theo bàn đã đặt

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đặt món theo bàn đã đặt |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Khách hàng được xác định; đã có lần đặt bàn hợp lệ của mình. |
| Hậu điều kiện | Phiếu gọi món và các dòng được lưu gắn với lần đặt bàn đã chọn. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt món.<br>2. Khách hàng tìm bàn đặt theo tên/số điện thoại; nếu có kết quả, chọn đúng lần đặt bàn của mình.<br>3. Lặp cho mỗi món: tìm theo tên/thể loại và chọn một kết quả.<br>4. Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào phiếu gọi món của lần đặt bàn.<br>5. Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>6. Khách hàng xác nhận đặt món.<br>7. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu phiếu gọi món gắn đúng lần đặt bàn và thông báo thành công. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy bàn đặt của khách, thông báo và tìm lại tại bước 2; không tạo phiếu gọi món không gắn bàn đặt.<br>4a2. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>7a3. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Sửa thông tin món ăn](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Sửa thông tin món ăn. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Đặt món theo bàn đã đặt](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Đặt món theo bàn đã đặt. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Sửa thông tin món ăn](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Sửa thông tin món ăn. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Đặt món theo bàn đã đặt](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Đặt món theo bàn đã đặt. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| MonAn | maMonAn VARCHAR(30) [PK]<br>tenMonAn VARCHAR(100)<br>theLoai VARCHAR(100)<br>donGia DECIMAL(18,2)<br>moTa VARCHAR(255) |
| KhachHang | maKhachHang VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) |
| Ban | maBan VARCHAR(30) [PK]<br>tenBan VARCHAR(100)<br>soCho INT |
| DatBan | maDatBan VARCHAR(30) [PK]<br>thoiDiem TIMESTAMP<br>trangThai VARCHAR(100)<br>maKhachHang VARCHAR(30) [FK → KhachHang]<br>maBan VARCHAR(30) [FK → Ban] |
| PhieuGoiMon | maPhieuGoiMon VARCHAR(30) [PK]<br>ngayGoi TIMESTAMP<br>maDatBan VARCHAR(30) [FK → DatBan]<br>trangThai VARCHAR(100) |
| ChiTietGoiMon | maChiTiet VARCHAR(30) [PK]<br>maPhieuGoiMon VARCHAR(30) [FK → PhieuGoiMon]<br>maMonAn VARCHAR(30) [FK → MonAn]<br>soLuong INT<br>donGia DECIMAL(18,2) |


Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

Quy ước mô hình: Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.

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

### FormSuaDanhMuc.java

```java
public class FormSuaDanhMuc {
    private SuaDanhMucController controller;
    private String thongBao;
    private Object ketQua;

    public FormSuaDanhMuc() { }

    public void nhapTuKhoa(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonVaSua() {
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

### SuaDanhMucController.java

```java
public class SuaDanhMucController {

    public SuaDanhMucController() { }

    public List<MonAn> timKiem(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean sua(MonAn doiTuong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormDatMonTheoBan.java

```java
public class FormDatMonTheoBan {
    private DatMonTheoBanController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatMonTheoBan() { }

    public void timBanDat(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonDatBan(String maDatBan) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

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

### DatMonTheoBanController.java

```java
public class DatMonTheoBanController {

    public DatMonTheoBanController() { }

    public List<DatBan> timBanDat(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<MonAn> timDanhMuc(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themDong(PhieuGoiMon chungTu, ChiTietGoiMon dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean dat(PhieuGoiMon chungTu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### MonAn.java

```java
public class MonAn {
    private String maMonAn;
    private String tenMonAn;
    private String theLoai;
    private BigDecimal donGia;
    private String moTa;

    public MonAn() { }

    public List<MonAn> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraHopLe() {
        return tenMonAn != null && !tenMonAn.isBlank();
    }

    public boolean capNhat() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<MonAn> timTheoTenHoacTheLoai(String tuKhoa) {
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

### Ban.java

```java
public class Ban {
    private String maBan;
    private String tenBan;
    private int soCho;

    public Ban() { }

    public List<Ban> timTrong(LocalDateTime thoiDiem) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### DatBan.java

```java
public class DatBan {
    private String maDatBan;
    private LocalDateTime thoiDiem;
    private String trangThai;
    private KhachHang khachHang;
    private Ban ban;

    public DatBan() { }

    public List<DatBan> timTheoKhach(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhieuGoiMon.java

```java
public class PhieuGoiMon {
    private String maPhieuGoiMon;
    private LocalDateTime ngayGoi;
    private DatBan datBan;
    private String trangThai;
    private List<ChiTietGoiMon> dsChiTietGoiMon = new ArrayList<>();

    public PhieuGoiMon() { }

    public void themDong(ChiTietGoiMon dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietGoiMon.add(dong);
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietGoiMon.java

```java
public class ChiTietGoiMon {
    private String maChiTiet;
    private PhieuGoiMon phieuGoiMon;
    private MonAn monAn;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietGoiMon() { }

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

![Kiến trúc J2EE ba tầng của RestMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của RestMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
