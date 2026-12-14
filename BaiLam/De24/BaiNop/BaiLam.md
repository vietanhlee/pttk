# ĐỀ SỐ 24

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: RestMan (nhà hàng).

Chức năng A: Tra cứu món ăn. Chức năng B: Thống kê khách hàng nhà hàng theo doanh thu.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Tra cứu món ăn

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tra cứu món ăn |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng đã đăng nhập và có quyền thực hiện chức năng. Danh mục đã tồn tại; có phiên truy cập phù hợp. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Khách hàng mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Khách hàng nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Khách hàng chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


### Use case B: Thống kê khách hàng nhà hàng theo doanh thu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thống kê khách hàng nhà hàng theo doanh thu |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Nhân viên mở báo cáo và chọn thống kê khách hàng nhà hàng theo doanh thu.<br>2. Nhân viên chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Nếu đối tượng đã chọn còn hợp lệ, nhân viên chọn một đối tượng; hệ thống hiển thị các lần khách đã gọi/đến dùng bữa của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Nhân viên chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần gọi tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu món ăn](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu món ăn. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Thống kê khách hàng nhà hàng theo doanh thu](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Thống kê khách hàng nhà hàng theo doanh thu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu món ăn](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu món ăn. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Thống kê khách hàng nhà hàng theo doanh thu](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Thống kê khách hàng nhà hàng theo doanh thu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| HoaDon | maHoaDon VARCHAR(30) [PK]<br>ngayLap TIMESTAMP<br>maDatBan VARCHAR(30) [FK → DatBan]<br>tongTien DECIMAL(18,2)<br>trangThai VARCHAR(100) |


Chỉ tiêu báo cáo: doanh thu. Công thức tổng hợp: SUM(HoaDon.tongTien) theo KhachHang qua DatBan, mỗi hóa đơn một lần, lọc ngayLap và đã thanh toán.

UNIQUE(HoaDon.maDatBan).

Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

Quy ước mô hình: Mỗi lần đặt bàn gắn một khách hàng, một bàn và thời điểm; một lần đặt có thể có nhiều phiếu gọi món, tối đa một hóa đơn.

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

### FormTraCuuMonAn.java

```java
public class FormTraCuuMonAn {
    private TraCuuMonAnController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuMonAn() { }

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

### TraCuuMonAnController.java

```java
public class TraCuuMonAnController {

    public TraCuuMonAnController() { }

    public List<MonAn> timKiem(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public MonAn xemChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormKhachHangNhaHangTheoDoanhThu.java

```java
public class FormKhachHangNhaHangTheoDoanhThu {
    private KhachHangNhaHangTheoDoanhThuController controller;
    private String thongBao;
    private Object ketQua;

    public FormKhachHangNhaHangTheoDoanhThu() { }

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

### KhachHangNhaHangTheoDoanhThuController.java

```java
public class KhachHangNhaHangTheoDoanhThuController {

    public KhachHangNhaHangTheoDoanhThuController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<HoaDon> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public HoaDon xemChiTiet(String ma) {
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

    public MonAn layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraHopLe() {
        return tenMonAn != null && !tenMonAn.isBlank();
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

    public List<HoaDon> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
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

    public boolean kiemTraHopLe() {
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

    public BigDecimal tinhThanhTien() {
        return donGia.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

### HoaDon.java

```java
public class HoaDon {
    private String maHoaDon;
    private LocalDateTime ngayLap;
    private DatBan datBan;
    private BigDecimal tongTien;
    private String trangThai;

    public HoaDon() { }

    public HoaDon layChiTiet(String ma) {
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

![Kiến trúc J2EE ba tầng của RestMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của RestMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
