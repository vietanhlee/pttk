# ĐỀ SỐ 02

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: LibMan (thư viện).

Chức năng A: Đăng ký thẻ bạn đọc. Chức năng B: Nhận trả tài liệu.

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


### Use case B: Nhận trả tài liệu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Nhận trả tài liệu |
| Tác nhân chính | Nhân viên thư viện |
| Tiền điều kiện | Nhân viên thư viện đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền nhận trả; có chi tiết mượn chưa trả hết của bạn đọc. |
| Hậu điều kiện | Phiếu trả và các dòng được lưu; số lượng còn mượn được cập nhật; ghi nhận phạt/thanh toán nếu có. |
| Luồng cơ bản | 1. Nhân viên mở nhận trả; quét hoặc tìm mã thẻ.<br>2. Nếu có các tài liệu đang mượn của bạn đọc, hệ thống hiển thị danh sách.<br>3. Nhân viên chọn đúng các tài liệu và số lượng khách đem trả.<br>4. Nếu có hỏng hóc/trả chậm, nhân viên ghi nhận tiền phạt và lý do; hệ thống tổng hợp phiếu trả.<br>5. Nhân viên xem phiếu và xác nhận.<br>6. Nếu số lượng trả không vượt số còn mượn và dữ liệu hợp lệ, hệ thống lưu phiếu/chi tiết trả, cập nhật phần đã trả.<br>7. Hệ thống in phiếu trả; nhân viên giao phiếu và nhận tiền phạt nếu có. |
| Luồng ngoại lệ | 2a1. Nếu thẻ không đúng hoặc không có tài liệu đang mượn, thông báo; tìm lại thẻ hoặc kết thúc.<br>6a2. Nếu chưa chọn tài liệu hoặc số lượng trả vượt số còn mượn, thông báo và sửa lựa chọn ở bước 3. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Đăng ký thẻ bạn đọc](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Đăng ký thẻ bạn đọc. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Nhận trả tài liệu](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Nhận trả tài liệu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Đăng ký thẻ bạn đọc](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Đăng ký thẻ bạn đọc. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Nhận trả tài liệu](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Nhận trả tài liệu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| PhieuTra | maPhieuTra VARCHAR(30) [PK]<br>ngayTra DATE<br>maNhanVien VARCHAR(30) [FK → NhanVien]<br>maThe VARCHAR(30) [FK → TheBanDoc]<br>tongPhat DECIMAL(18,2) |
| ChiTietTra | maChiTietTra VARCHAR(30) [PK]<br>maPhieuTra VARCHAR(30) [FK → PhieuTra]<br>maChiTietMuon VARCHAR(30) [FK → ChiTietMuon]<br>soLuongTra INT<br>tienPhat DECIMAL(18,2)<br>lyDoPhat VARCHAR(100) |


UNIQUE(TheBanDoc.maBanDoc).

Số lượng mượn dương; số lượng đã trả nằm trong khoảng từ 0 đến số lượng mượn.

Mỗi dòng trả tham chiếu một dòng mượn; số lượng trả không vượt phần còn mượn.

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

### FormNhanTraTaiLieu.java

```java
public class FormNhanTraTaiLieu {
    private NhanTraTaiLieuController controller;
    private String thongBao;
    private Object ketQua;

    public FormNhanTraTaiLieu() { }

    public void quetThe(String maThe) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void chonTaiLieuTra() {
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

### NhanTraTaiLieuController.java

```java
public class NhanTraTaiLieuController {

    public NhanTraTaiLieuController() { }

    public List<ChiTietMuon> layDangMuon(String maThe) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean kiemTraDongTra(ChiTietTra dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public BigDecimal tinhPhat(ChiTietTra dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean nhanTra(PhieuTra phieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inPhieu(PhieuTra phieu) {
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

    public TaiLieu layChiTiet(String ma) {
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

    public List<ChiTietMuon> layDangMuon(String maThe) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### PhieuTra.java

```java
public class PhieuTra {
    private String maPhieuTra;
    private LocalDate ngayTra;
    private NhanVien nhanVien;
    private TheBanDoc theBanDoc;
    private BigDecimal tongPhat;
    private List<ChiTietTra> dsChiTietTra = new ArrayList<>();

    public PhieuTra() { }

    public BigDecimal tinhTongPhat() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ChiTietTra.java

```java
public class ChiTietTra {
    private String maChiTietTra;
    private PhieuTra phieuTra;
    private ChiTietMuon chiTietMuon;
    private int soLuongTra;
    private BigDecimal tienPhat;
    private String lyDoPhat;

    public ChiTietTra() { }

    public boolean kiemTraSoLuongTra() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public BigDecimal tinhTienPhat() {
        throw new UnsupportedOperationException("Chua cai xu ly");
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
