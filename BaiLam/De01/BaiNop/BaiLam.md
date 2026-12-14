# ĐỀ SỐ 01

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: LibMan (thư viện).

Chức năng A: Tra cứu tài liệu. Chức năng B: Cho bạn đọc mượn tài liệu.

## Câu 1a. Biểu đồ ca sử dụng

![Hai chức năng và các ca sử dụng được bao gồm/mở rộng](../HinhAnh/Cau1aUseCase.png)

Hai chức năng và các ca sử dụng được bao gồm/mở rộng. [Mở ảnh PNG](../HinhAnh/Cau1aUseCase.png).

## Câu 1b. Kịch bản ca sử dụng

### Use case A: Tra cứu tài liệu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tra cứu tài liệu |
| Tác nhân chính | Bạn đọc |
| Tiền điều kiện | Bạn đọc đã đăng nhập và có quyền thực hiện chức năng. Danh mục đã tồn tại; có phiên truy cập phù hợp. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Bạn đọc mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Bạn đọc nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Bạn đọc chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


### Use case B: Cho bạn đọc mượn tài liệu

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Cho bạn đọc mượn tài liệu |
| Tác nhân chính | Nhân viên thư viện |
| Tiền điều kiện | Nhân viên thư viện đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền cho mượn; bạn đọc có thẻ còn hiệu lực; tài liệu có thể cho mượn. |
| Hậu điều kiện | Phiếu mượn và các dòng được lưu; tình trạng/số lượng mượn được ghi nhận; phiếu được giao bạn đọc. |
| Luồng cơ bản | 1. Nhân viên mở chức năng cho mượn.<br>2. Nhân viên quét/tìm mã thẻ; nếu thẻ hợp lệ, hệ thống hiện thông tin bạn đọc.<br>3. Lặp cho mỗi tài liệu: nhân viên quét/tìm mã tài liệu; nếu có tài liệu và còn cho mượn được, hệ thống thêm vào phiếu nháp.<br>4. Nhân viên xác nhận sau khi chọn đủ tài liệu.<br>5. Nếu phiếu có ít nhất một tài liệu và các điều kiện mượn hợp lệ, hệ thống lưu phiếu và chi tiết, ghi nhận số lượng mượn.<br>6. Hệ thống in phiếu mượn; nhân viên giao phiếu cho bạn đọc. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy thẻ hoặc thẻ hết hiệu lực, thông báo; nhập lại mã tại bước 2 hoặc kết thúc.<br>3a2. Nếu mã tài liệu sai hoặc không thể mượn, thông báo và tiếp tục quét/chọn tài liệu khác tại bước 3.<br>5a3. Nếu phiếu rỗng hoặc điều kiện mượn không còn hợp lệ, không lưu phiếu thành công; quay lại bước 3. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu tài liệu](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu tài liệu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Cho bạn đọc mượn tài liệu](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Cho bạn đọc mượn tài liệu. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu tài liệu](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu tài liệu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Cho bạn đọc mượn tài liệu](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Cho bạn đọc mượn tài liệu. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| TaiLieu | maTaiLieu VARCHAR(30) [PK]<br>tenTaiLieu VARCHAR(100)<br>tacGia VARCHAR(100)<br>nhaXuatBan VARCHAR(100)<br>namXuatBan INT<br>soLuongCon INT |
| BanDoc | maBanDoc VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100) |
| TheBanDoc | maThe VARCHAR(30) [PK]<br>ngayCap DATE<br>ngayHetHan DATE<br>trangThai VARCHAR(100)<br>maBanDoc VARCHAR(30) [FK → BanDoc] |
| NhanVien | maNhanVien VARCHAR(30) [PK]<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) |
| PhieuMuon | maPhieuMuon VARCHAR(30) [PK]<br>ngayMuon DATE<br>hanTra DATE<br>maThe VARCHAR(30) [FK → TheBanDoc]<br>maNhanVien VARCHAR(30) [FK → NhanVien] |
| ChiTietMuon | maChiTietMuon VARCHAR(30) [PK]<br>maPhieuMuon VARCHAR(30) [FK → PhieuMuon]<br>maTaiLieu VARCHAR(30) [FK → TaiLieu]<br>soLuong INT<br>soLuongDaTra INT |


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

### FormTraCuuTaiLieu.java

```java
public class FormTraCuuTaiLieu {
    private TraCuuTaiLieuController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuTaiLieu() { }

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

### TraCuuTaiLieuController.java

```java
public class TraCuuTaiLieuController {

    public TraCuuTaiLieuController() { }

    public List<TaiLieu> timKiem(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public TaiLieu xemChiTiet(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### FormChoMuonTaiLieu.java

```java
public class FormChoMuonTaiLieu {
    private ChoMuonTaiLieuController controller;
    private String thongBao;
    private Object ketQua;

    public FormChoMuonTaiLieu() { }

    public void quetThe(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void quetTaiLieu(String ma) {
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

### ChoMuonTaiLieuController.java

```java
public class ChoMuonTaiLieuController {

    public ChoMuonTaiLieuController() { }

    public TheBanDoc timThe(String ma) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean chonTaiLieu(ChiTietMuon dong, PhieuMuon phieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean choMuon(PhieuMuon phieu) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public void inPhieu(PhieuMuon phieu) {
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

    public List<TaiLieu> timTheoTen(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public TaiLieu layChiTiet(String ma) {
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

    public TheBanDoc timTheoMa(String ma) {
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

    public void themDong(ChiTietMuon dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsChiTietMuon.add(dong);
    }

    public boolean luu() {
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

## Câu 5a. Biểu đồ gói

![Tổ chức toàn bộ lớp của hai use case thành các package](../HinhAnh/Cau5aBieuDoGoi.png)

Tổ chức toàn bộ lớp của hai use case thành các package. [Mở ảnh PNG](../HinhAnh/Cau5aBieuDoGoi.png).

## Câu 5b. Biểu đồ triển khai

![Kiến trúc J2EE ba tầng của LibMan](../HinhAnh/Cau5bTrienKhai.png)

Kiến trúc J2EE ba tầng của LibMan. [Mở ảnh PNG](../HinhAnh/Cau5bTrienKhai.png).

Máy khách sử dụng trình duyệt; máy chủ ứng dụng J2EE xử lý hai chức năng; máy chủ dữ liệu lưu các bảng trong ERD. Các nhóm View - Controller - Entity là tổ chức phần mềm, không đồng nghĩa với ba máy vật lý.
