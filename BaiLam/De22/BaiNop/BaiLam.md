# ĐỀ SỐ 22

PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG THÔNG TIN

Hệ thống: RestMan (nhà hàng).

Chức năng A: Tra cứu món ăn. Chức năng B: Tạo menu combo.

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


### Use case B: Tạo menu combo

| Thành phần | Nội dung |
| --- | --- |
| Tên use case | Tạo menu combo |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền thực hiện chức năng. Nhân viên có quyền quản lý combo; danh mục món ăn có sẵn. |
| Hậu điều kiện | Combo và các thành phần được lưu; không tạo hóa đơn, không ghi nhận doanh thu. |
| Luồng cơ bản | 1. Nhân viên mở quản lý combo và chọn thêm combo mới.<br>2. Nhân viên nhập thông tin định danh/tên combo theo biểu mẫu.<br>3. Lặp: tìm món theo tên/thể loại; nếu có kết quả, chọn món đưa vào combo.<br>4. Nhân viên lặp bước 3 đến khi đủ món rồi xác nhận.<br>5. Nếu combo có ít nhất một món và các thành phần hợp lệ, hệ thống lưu combo cùng thành phần và báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không tìm thấy món, thông báo và đổi điều kiện tìm tại bước 3.<br>5a2. Nếu combo rỗng hoặc một món bị thêm trùng ngoài quy ước, thông báo và sửa danh sách tại bước 3. |


## Câu 2. Biểu đồ lớp phân tích

![Lớp thực thể của use case A: Tra cứu món ăn](../HinhAnh/Cau2LopPhanTichA.png)

Lớp thực thể của use case A: Tra cứu món ăn. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichA.png).

![Lớp thực thể của use case B: Tạo menu combo](../HinhAnh/Cau2LopPhanTichB.png)

Lớp thực thể của use case B: Tạo menu combo. [Mở ảnh PNG](../HinhAnh/Cau2LopPhanTichB.png).

## Câu 3a. Biểu đồ trình tự

![Trình tự use case A: Tra cứu món ăn](../HinhAnh/Cau3aTrinhTuA.png)

Trình tự use case A: Tra cứu món ăn. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuA.png).

![Trình tự use case B: Tạo menu combo](../HinhAnh/Cau3aTrinhTuB.png)

Trình tự use case B: Tạo menu combo. [Mở ảnh PNG](../HinhAnh/Cau3aTrinhTuB.png).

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
| Combo | maCombo VARCHAR(30) [PK]<br>tenCombo VARCHAR(100)<br>moTa VARCHAR(255) |
| ThanhPhanCombo | maThanhPhan VARCHAR(30) [PK]<br>maCombo VARCHAR(30) [FK → Combo]<br>maMonAn VARCHAR(30) [FK → MonAn] |


UNIQUE(maCombo, maMonAn) trên ThanhPhanCombo; combo được xác nhận phải có ít nhất một món.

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

### FormTaoCombo.java

```java
public class FormTaoCombo {
    private TaoComboController controller;
    private String thongBao;
    private Object ketQua;

    public FormTaoCombo() { }

    public void chonMon(String tuKhoa) {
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

### TaoComboController.java

```java
public class TaoComboController {

    public TaoComboController() { }

    public List<MonAn> timMon(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean themThanhPhan(Combo combo, ThanhPhanCombo dong) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }

    public boolean taoCombo(Combo combo) {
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

    public List<MonAn> timTheoTenHoacTheLoai(String tuKhoa) {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### Combo.java

```java
public class Combo {
    private String maCombo;
    private String tenCombo;
    private String moTa;
    private List<ThanhPhanCombo> dsThanhPhanCombo = new ArrayList<>();

    public Combo() { }

    public void themThanhPhan(ThanhPhanCombo dong) {
        if (dong == null) {
            throw new IllegalArgumentException("Dong khong hop le");
        }
        dsThanhPhanCombo.add(dong);
    }

    public boolean luu() {
        throw new UnsupportedOperationException("Chua cai xu ly");
    }
}
```

### ThanhPhanCombo.java

```java
public class ThanhPhanCombo {
    private String maThanhPhan;
    private Combo combo;
    private MonAn monAn;

    public ThanhPhanCombo() { }

    public boolean kiemTraTrungMon() {
        throw new UnsupportedOperationException("Chua cai xu ly");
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
