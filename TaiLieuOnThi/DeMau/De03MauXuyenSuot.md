# Đề 3 — bài mẫu xuyên suốt hai use case

[Trang bắt đầu](../BatDau.md) · [Phiếu Đề 3](../TheoNghiepVu/ThuVien.md#de03)

Mục tiêu: nhìn toàn bộ bài ghép. UC-A: bạn đọc tra cứu tài liệu. UC-B: nhân viên nhập tài liệu từ nhà cung cấp. Các trường định danh/ngày là thiết kế tối thiểu được chọn.

## Câu 1a — Use case

Có thể trình bày hai biểu đồ phạm vi chức năng trong cùng câu; nếu gộp một biên LibMan, đưa hai actor/UC chính và các ellipse con tương ứng vào cùng biên.

![UC tra cứu](../HinhAnh/TraCuuDanhMuc/UseCase.png)

![UC nhập tài liệu](../HinhAnh/NhapTuNhaCungCap/UseCase.png)

## Câu 1b — Hai kịch bản

| Trường | Nội dung |
| --- | --- |
| Tên use case | Tra cứu tài liệu |
| Tác nhân chính | Bạn đọc |
| Tiền điều kiện | Danh mục đã tồn tại; có phiên truy cập phù hợp. Nếu hệ thống yêu cầu đăng nhập thì actor đã đăng nhập. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Tác nhân chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


| Trường | Nội dung |
| --- | --- |
| Tên use case | Nhập tài liệu từ nhà cung cấp |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng nhập được lưu nhất quán; số lượng nhận được ghi nhận; in chứng từ và thanh toán theo nhánh của đề. |
| Luồng cơ bản | 1. Nhân viên mở chức năng nhập tài liệu.<br>2. Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại.<br>3. Lặp cho từng tài liệu: quét/tìm theo mã, chọn tài liệu; nếu chưa có, thêm tài liệu rồi chọn lại.<br>4. Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ tài liệu.<br>5. Nhân viên gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


## Câu 2 — Hai biểu đồ lớp phân tích

UC-A chỉ cần TaiLieu; không thêm BanDoc khi tra cứu không sử dụng hồ sơ bạn đọc.

![Lớp tra cứu](../HinhAnh/TraCuuDanhMuc/LopPhanTich.png)

![Lớp nhập](../HinhAnh/NhapTuNhaCungCap/LopPhanTich.png)

## Câu 3a — Hai trình tự

![Trình tự tra cứu](../HinhAnh/TraCuuDanhMuc/TrinhTu.png)

![Trình tự nhập](../HinhAnh/NhapTuNhaCungCap/TrinhTu.png)

Xem bảng thông điệp đã đánh số ở [tra cứu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau3a) và [nhập](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau3a).

## Câu 3b — Hai biểu đồ thiết kế

![Thiết kế tra cứu](../HinhAnh/TraCuuDanhMuc/LopThietKe.png)

![Thiết kế nhập](../HinhAnh/NhapTuNhaCungCap/LopThietKe.png)

## Câu 4a — Một ERD chung

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một TaiLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 TaiLieu. |


![ERD cả hai use case](../HinhAnh/TheoDe/De03/ERD.png)

TaiLieu chỉ có một bảng. PhieuNhap giữ nhaCungCap/nhanVien; ChiTietPhieuNhap giữ maPhieuNhap, maTaiLieu, soLuong, donGia. Không tạo bảng cho Form/Controller.

## Câu 4b — Khung Java đã hợp nhất

Mỗi public class tương ứng một file riêng khi kiểm tra biên dịch; bài thi trình bày theo tên lớp. Các hàm ném ngoại lệ là khung chưa cài đặt. Không cần viết ứng dụng hoàn chỉnh.

### FormTraCuuTaiLieu

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormTraCuuTaiLieu {
    private TraCuuTaiLieuController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuTaiLieu() { }

    public void nhapTuKhoa(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonDoiTuong(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void hienThiThongBao(String noiDung) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void hienThiKetQua(Object duLieu) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### TraCuuTaiLieuController

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TraCuuTaiLieuController {

    public TraCuuTaiLieuController() { }

    public List<TaiLieu> timKiem(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public TaiLieu xemChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### FormNhapTuNhaCungCap

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormNhapTuNhaCungCap {
    private NhapTuNhaCungCapController controller;
    private String thongBao;
    private Object ketQua;

    public FormNhapTuNhaCungCap() { }

    public void timNhaCungCap(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void nhapDong(String ma, int soLuong, BigDecimal donGia) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void xacNhan() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void hienThiThongBao(String noiDung) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void hienThiKetQua(Object duLieu) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### NhapTuNhaCungCapController

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class NhapTuNhaCungCapController {

    public NhapTuNhaCungCapController() { }

    public List<NhaCungCap> timNhaCungCap(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean themNhaCungCap(NhaCungCap ncc) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public TaiLieu timTaiLieu(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean themTaiLieu(TaiLieu taiLieu) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean themDong(PhieuNhap phieu, ChiTietPhieuNhap dong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean xacNhanNhap(PhieuNhap phieu) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void inPhieu(PhieuNhap phieu) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### TaiLieu

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TaiLieu {
    private String maTaiLieu;
    private String tenTaiLieu;
    private String tacGia;
    private String nhaXuatBan;
    private int namXuatBan;
    private int soLuongCon;

    public TaiLieu() { }

    public List<TaiLieu> timTheoTen(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public TaiLieu layChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public TaiLieu timTheoMa(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean them() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### NhaCungCap

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class NhaCungCap {
    private String maNhaCungCap;
    private String tenNhaCungCap;
    private String soDienThoai;
    private String diaChi;

    public NhaCungCap() { }

    public List<NhaCungCap> timTheoTen(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean them() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### NhanVien

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class NhanVien {
    private String maNhanVien;
    private String hoTen;
    private String vaiTro;

    public NhanVien() { }

    public boolean kiemTraQuyen(String chucNang) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### PhieuNhap

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class PhieuNhap {
    private String maPhieuNhap;
    private LocalDateTime ngayNhap;
    private NhaCungCap nhaCungCap;
    private NhanVien nhanVien;
    private BigDecimal tongTien;
    private List<ChiTietPhieuNhap> dsChiTietPhieuNhap = new ArrayList<>();

    public PhieuNhap() { }

    public void themDong(ChiTietPhieuNhap dong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public BigDecimal tinhTongTien() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean luu() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### ChiTietPhieuNhap

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class ChiTietPhieuNhap {
    private String maChiTiet;
    private PhieuNhap phieuNhap;
    private TaiLieu taiLieu;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietPhieuNhap() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

## Câu 5a — Gói toàn bài

| Gói | Các lớp |
| --- | --- |
| view | FormTraCuuTaiLieu, FormNhapTuNhaCungCap |
| controller | TraCuuTaiLieuController, NhapTuNhaCungCapController |
| entity | TaiLieu, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap |


Vẽ dependency view → controller → entity. Hai Form dùng hai Controller; cả hai có thể dùng TaiLieu. Không nhân đôi TaiLieu thành hai entity.

## Câu 5b — Triển khai LibMan

![Triển khai](../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Máy khách của bạn đọc/nhân viên dùng trình duyệt; máy chủ J2EE xử lý hai chức năng; DBMS giữ các bảng ERD. Cùng kiến trúc thì một biểu đồ triển khai đủ thể hiện cả hai use case.

## Tự rà mạch nối

- Tra cứu có timTheoTen + layChiTiet; nhập có tìm NCC, nhánh thêm mới, lặp dòng, lưu và in.
- Số lượng/đơn giá nằm tại ChiTietPhieuNhap; không đặt giá nhập của từng lần vào TaiLieu.
- TaiLieu trong hai thiết kế là cùng một lớp; ERD và Java hợp nhất đúng một lần.
- Câu 2 bỏ kiểu/tham số; câu 3b và Java có đủ kiểu/tham số.
