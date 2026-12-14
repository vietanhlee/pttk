# ĐỀ SỐ 04

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: LibMan (thư viện).

Chức năng A: Đăng ký thẻ bạn đọc. Chức năng B: Thống kê tài liệu theo số lần mượn.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Đăng ký thẻ bạn đọc

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Đăng ký thẻ bạn đọc |
| Tác nhân chính | Bạn đọc |
| Tiền điều kiện | Người đăng ký truy cập được chức năng; chưa có hồ sơ/thẻ trùng với thông tin định danh được sử dụng. |
| Hậu điều kiện | Hồ sơ bạn đọc và thẻ được tạo nhất quán. |
| Luồng cơ bản | 1. Bạn đọc mở chức năng đăng ký; hệ thống hiển thị biểu mẫu.<br>2. Bạn đọc nhập thông tin cá nhân và thông tin thẻ theo biểu mẫu.<br>3. Bạn đọc gửi yêu cầu đăng ký.<br>4. Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ và thẻ trong cùng thao tác đăng ký.<br>5. Hệ thống thông báo đăng ký thành công. |
| Luồng ngoại lệ | 4a1. Nếu thiếu/sai thông tin hoặc trùng định danh, hệ thống chỉ rõ lỗi và quay lại bước 2; không tạo hồ sơ mới.<br>4a2. Nếu lưu thất bại, hệ thống thông báo chưa đăng ký thành công; không để hồ sơ/thẻ được tạo dở dang. |


### Use case B: Thống kê tài liệu theo số lần mượn

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Thống kê tài liệu theo số lần mượn |
| Tác nhân chính | Quản lý |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Quản lý mở báo cáo và chọn thống kê tài liệu theo số lần mượn.<br>2. Quản lý chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách.<br>4. Nếu đối tượng đã chọn còn hợp lệ, quản lý chọn một đối tượng; hệ thống hiển thị các lần tài liệu được mượn của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Quản lý chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đăng ký thẻ bạn đọc](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đăng ký thẻ bạn đọc. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Thống kê tài liệu theo số lần mượn](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Thống kê tài liệu theo số lần mượn. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đăng ký thẻ bạn đọc](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đăng ký thẻ bạn đọc. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Thống kê tài liệu theo số lần mượn](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Thống kê tài liệu theo số lần mượn. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| BanDoc | maBanDoc VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100) |
| TheBanDoc | maThe VARCHAR(30) [PK]<br>ngayCap DATE<br>ngayHetHan DATE<br>trangThai VARCHAR(100)<br>maBanDoc VARCHAR(30) [FK → BanDoc] |
| NhanVien | maNhanVien VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) |
| TaiLieu | maTaiLieu VARCHAR(30) [PK]<br>tenTaiLieu VARCHAR(100)<br>tacGia VARCHAR(100)<br>nhaXuatBan VARCHAR(100)<br>namXuatBan INT<br>soLuongCon INT |
| PhieuMuon | maPhieuMuon VARCHAR(30) [PK]<br>ngayMuon DATE<br>hanTra DATE<br>maThe VARCHAR(30) [FK → TheBanDoc]<br>maNhanVien VARCHAR(30) [FK → NhanVien] |
| ChiTietMuon | maChiTietMuon VARCHAR(30) [PK]<br>maPhieuMuon VARCHAR(30) [FK → PhieuMuon]<br>maTaiLieu VARCHAR(30) [FK → TaiLieu]<br>soLuong INT<br>soLuongDaTra INT |


Chỉ tiêu báo cáo: số lần mượn. Công thức tổng hợp: COUNT(DISTINCT maPhieuMuon) theo maTaiLieu, lọc ngayMuon. Một phiếu chứa nhiều bản cùng tài liệu vẫn là một lần mượn tài liệu đó.

UNIQUE(TheBanDoc.maBanDoc).

Số lượng mượn dương; số lượng đã trả nằm trong khoảng từ 0 đến số lượng mượn.

Chứng từ đã xác nhận phải có ít nhất một dòng; các FK và dữ liệu chi tiết được lưu nhất quán với chứng từ.

Quy ước mô hình: Mỗi bạn đọc có một thẻ hiện hành; tài liệu được quản lý theo mã danh mục và số lượng.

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

### FormDangKyTheBanDoc.java

```java
public class FormDangKyTheBanDoc {
    private DangKyTheBanDocController controller;
    private String thongBao;
    private Object ketQua;

    public FormDangKyTheBanDoc() { }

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

### DangKyTheBanDocController.java

```java
public class DangKyTheBanDocController {

    public DangKyTheBanDocController() { }

    public boolean dangKy(BanDoc hoSo, TheBanDoc the) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormTaiLieuTheoLuotMuon.java

```java
public class FormTaiLieuTheoLuotMuon {
    private TaiLieuTheoLuotMuonController controller;
    private String thongBao;
    private Object ketQua;

    public FormTaiLieuTheoLuotMuon() { }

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

### TaiLieuTheoLuotMuonController.java

```java
public class TaiLieuTheoLuotMuonController {

    public TaiLieuTheoLuotMuonController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhieuMuon> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public PhieuMuon xemChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### BanDoc.java

```java
public class BanDoc {
    private String maBanDoc;
    private String hoTen;
    private String soDienThoai;
    private String email;

    public BanDoc() { }

    public boolean kiemTraHopLe() {
        return hoTen != null && !hoTen.isBlank();
    }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### TheBanDoc.java

```java
public class TheBanDoc {
    private String maThe;
    private LocalDate ngayCap;
    private LocalDate ngayHetHan;
    private String trangThai;
    private BanDoc banDoc;

    public TheBanDoc() { }

    public boolean them() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraHieuLuc(LocalDate ngay) {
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

### TaiLieu.java

```java
public class TaiLieu {
    private String maTaiLieu;
    private String tenTaiLieu;
    private String tacGia;
    private String nhaXuatBan;
    private int namXuatBan;
    private int soLuongCon;

    public TaiLieu() { }

    public List<DongThongKe> thongKe(LocalDate tuNgay, LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public List<PhieuMuon> layPhatSinh(
            String maDoiTuong,
            LocalDate tuNgay,
            LocalDate denNgay) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhieuMuon.java

```java
public class PhieuMuon {
    private String maPhieuMuon;
    private LocalDate ngayMuon;
    private LocalDate hanTra;
    private TheBanDoc theBanDoc;
    private NhanVien nhanVien;
    private List<ChiTietMuon> dsChiTietMuon = new ArrayList<>();

    public PhieuMuon() { }

    public PhieuMuon layChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietMuon.java

```java
public class ChiTietMuon {
    private String maChiTietMuon;
    private PhieuMuon phieuMuon;
    private TaiLieu taiLieu;
    private int soLuong;
    private int soLuongDaTra;

    public ChiTietMuon() { }

    public boolean kiemTraCoTheMuon() {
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

![Kiến trúc J2EE ba tầng của LibMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của LibMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
