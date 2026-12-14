# G01 — Tra cứu dịch vụ/phụ tùng

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Chọn loại → tìm đúng danh mục → chọn mã → xem chi tiết.

**Nhận diện:** Mô tả nêu dịch vụ/phụ tùng; không coi hai đối tượng là cùng một bảng chỉ vì cùng được tìm theo tên.

**Áp dụng:** 26A, 28A, 30A. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 26A. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Khách hàng → Tra cứu dịch vụ/phụ tùng; phần dùng: Tìm danh mục theo tên, Xem thông tin chi tiết. Không ép thêm extend. |
| 1b | Chọn loại → tìm đúng danh mục → chọn mã → xem chi tiết. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | DichVu, PhuTung. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormTraCuuDichVuPhuTung → TraCuuDichVuPhuTungController → DichVu, PhuTung. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| TacNhan | Khách hàng | Đề 26, 28, 30. |
| DoiTuong | DichVu và PhuTung | Hai danh mục khác nhau; không thêm quan hệ giữa chúng chỉ để nối hình. |


Không để các dấu `[ ... ]` dùng làm chỗ trống trong bài nộp. Ngoặc vuông trong guard như `[hopLe]` của sequence là ký hiệu UML và phải giữ.

## Mục lục làm bài

- [Câu 1a — Use case](#cau1a)
- [Câu 1b — Kịch bản](#cau1b)
- [Câu 2 — Lớp phân tích](#cau2)
- [Câu 3a — Trình tự](#cau3a)
- [Câu 3b — Lớp thiết kế](#cau3b)
- [Câu 4a — ERD](#cau4a)
- [Câu 4b — Java](#cau4b)
- [Câu 5a — Gói](#cau5a)
- [Câu 5b — Triển khai](#cau5b)

<a id="cau1a"></a>

## Câu 1a — Use case

1. Vẽ actor ngoài biên hệ thống; ellipse chính mang tên chức năng, bên trong biên.
2. Nối actor với use case chính bằng đường liền.
3. Thêm các ellipse con và nối đúng bảng dưới; không dùng include/extend để mô tả thứ tự.

| Nguồn | Quan hệ | Đích | Điều kiện |
| --- | --- | --- | --- |
| Tra cứu dịch vụ/phụ tùng | «include» | Tìm danh mục theo tên | Phần việc được dùng trong chức năng |
| Tra cứu dịch vụ/phụ tùng | «include» | Xem thông tin chi tiết | Phần việc được dùng trong chức năng |


![Tra cứu dịch vụ/phụ tùng — UseCase](../../HinhAnh/TraCuuDichVuPhuTung/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Danh mục dịch vụ và phụ tùng có sẵn; phiên truy cập hợp lệ theo hệ thống. |
| Hậu điều kiện | Hiển thị chi tiết dịch vụ hoặc phụ tùng đã chọn; không tạo lần sửa chữa. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng tìm dịch vụ/phụ tùng.<br>2. [TacNhan] chọn loại danh mục cần xem và nhập từ khóa tên.<br>3. Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp.<br>4. [TacNhan] chọn một kết quả.<br>5. Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, thông báo và quay lại bước 2.<br>5a2. Nếu đối tượng không còn tồn tại, thông báo và trở lại bước 3. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Tra cứu dịch vụ/phụ tùng |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Danh mục dịch vụ và phụ tùng có sẵn; phiên truy cập hợp lệ theo hệ thống. |
| Hậu điều kiện | Hiển thị chi tiết dịch vụ hoặc phụ tùng đã chọn; không tạo lần sửa chữa. |
| Luồng cơ bản | 1. Khách hàng mở chức năng tìm dịch vụ/phụ tùng.<br>2. Khách hàng chọn loại danh mục cần xem và nhập từ khóa tên.<br>3. Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp.<br>4. Khách hàng chọn một kết quả.<br>5. Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, thông báo và quay lại bước 2.<br>5a2. Nếu đối tượng không còn tồn tại, thông báo và trở lại bước 3. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| DichVu | maDichVu; tenDichVu; moTa; donGia | timTheoTen(); layChiTiet() |  |
| PhuTung | maPhuTung; tenPhuTung; donGia; soLuongTon | timTheoTen(); layChiTiet() |  |


Chỉ có lớp danh mục cần thiết; không bắt buộc tạo thêm quan hệ.


![Tra cứu dịch vụ/phụ tùng — LopPhanTich](../../HinhAnh/TraCuuDichVuPhuTung/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormTraCuuDichVuPhuTung` → `TraCuuDichVuPhuTungController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | nhapDieuKien(loai:String,tuKhoa:String):void | — | Ngoài khung |
| 2 | view | controller | timDichVu(tuKhoa:String):List&lt;DichVu&gt; | dsDichVu | alt [loai = DICH_VU] |
| 3 | controller | DichVu | timTheoTen(tuKhoa:String):List&lt;DichVu&gt; | dsDichVu | alt [loai = DICH_VU] |
| 4 | view | controller | timPhuTung(tuKhoa:String):List&lt;PhuTung&gt; | dsPhuTung | alt [loai = PHU_TUNG] |
| 5 | controller | PhuTung | timTheoTen(tuKhoa:String):List&lt;PhuTung&gt; | dsPhuTung | alt [loai = PHU_TUNG] |
| 6 | actor | view | chonKetQua(loai:String,ma:String):void | — | Ngoài khung |
| 7 | view | controller | xemDichVu(ma:String):DichVu | dichVu | alt [loai = DICH_VU] |
| 8 | controller | DichVu | layChiTiet(ma:String):DichVu | dichVu | alt [loai = DICH_VU] |
| 9 | view | controller | xemPhuTung(ma:String):PhuTung | phuTung | alt [loai = PHU_TUNG] |
| 10 | controller | PhuTung | layChiTiet(ma:String):PhuTung | phuTung | alt [loai = PHU_TUNG] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Tra cứu dịch vụ/phụ tùng — TrinhTu](../../HinhAnh/TraCuuDichVuPhuTung/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormTraCuuDichVuPhuTung | view | controller:TraCuuDichVuPhuTungController<br>thongBao:String<br>ketQua:Object | nhapDieuKien(loai:String,tuKhoa:String):void<br>chonKetQua(loai:String,ma:String):void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| TraCuuDichVuPhuTungController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | timDichVu(tuKhoa:String):List&lt;DichVu&gt;<br>timPhuTung(tuKhoa:String):List&lt;PhuTung&gt;<br>xemDichVu(ma:String):DichVu<br>xemPhuTung(ma:String):PhuTung |
| DichVu | entity | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | timTheoTen(tuKhoa:String):List&lt;DichVu&gt;<br>layChiTiet(ma:String):DichVu |
| PhuTung | entity | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen(tuKhoa:String):List&lt;PhuTung&gt;<br>layChiTiet(ma:String):PhuTung |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Tra cứu dịch vụ/phụ tùng — LopThietKe](../../HinhAnh/TraCuuDichVuPhuTung/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| DichVu | maDichVu VARCHAR(30)<br>tenDichVu VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2) | maDichVu: PK; NOT NULL |
| PhuTung | maPhuTung VARCHAR(30)<br>tenPhuTung VARCHAR(100)<br>donGia DECIMAL(18,2)<br>soLuongTon INT | maPhuTung: PK; NOT NULL |


![Tra cứu dịch vụ/phụ tùng — ERD](../../HinhAnh/TraCuuDichVuPhuTung/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormTraCuuDichVuPhuTung.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormTraCuuDichVuPhuTung {
    private TraCuuDichVuPhuTungController controller;
    private String thongBao;
    private Object ketQua;

    public FormTraCuuDichVuPhuTung() { }

    public void nhapDieuKien(String loai, String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonKetQua(String loai, String ma) {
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

### TraCuuDichVuPhuTungController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TraCuuDichVuPhuTungController {

    public TraCuuDichVuPhuTungController() { }

    public List<DichVu> timDichVu(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<PhuTung> timPhuTung(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public DichVu xemDichVu(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public PhuTung xemPhuTung(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### DichVu.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DichVu {
    private String maDichVu;
    private String tenDichVu;
    private String moTa;
    private BigDecimal donGia;

    public DichVu() { }

    public List<DichVu> timTheoTen(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public DichVu layChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### PhuTung.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class PhuTung {
    private String maPhuTung;
    private String tenPhuTung;
    private BigDecimal donGia;
    private int soLuongTon;

    public PhuTung() { }

    public List<PhuTung> timTheoTen(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public PhuTung layChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormTraCuuDichVuPhuTung |
| controller | TraCuuDichVuPhuTungController |
| entity | DichVu, PhuTung |


![Tra cứu dịch vụ/phụ tùng — BieuDoGoi](../../HinhAnh/TraCuuDichVuPhuTung/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/TraCuuDichVuPhuTung/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Tên chức năng ở câu hỏi ghi dịch vụ, nhưng đoạn thao tác nhắc cả dịch vụ/phụ tùng. Mẫu này bao phủ cả hai; ghi phạm vi ngắn ở bài làm.
- Hai bảng danh mục độc lập là hợp lệ. Phụ tùng có tồn kho; dịch vụ không có số lượng tồn kho.


## Giả thiết của ví dụ

Dùng hai tab hoặc lựa chọn loại để phân biệt kết quả dịch vụ/phụ tùng; đây là lựa chọn thiết kế giao diện, không phải bước nguyên văn bắt buộc của đề.

## Tự kiểm tra trước khi chuyển câu

- Đúng actor và đúng mục tiêu; không dùng công thức nhóm khác chỉ vì cùng có tìm kiếm.
- Luồng chính/ngoại lệ khớp số bước và điều kiện; không đặt thành công khi dữ liệu chưa lưu.
- Mỗi thông điệp có phương thức ở lớp nhận; tên/tham số/kiểu trả về khớp câu 3b.
- Bội số đặt đúng đầu; phiếu–dòng và danh mục–dòng không bị đảo.
- ERD toàn đề đã ghép; không còn Form/Controller/DTO thành bảng.
- Java giữ cùng tên, cùng kiểu và tham số; lớp dùng chung không viết trùng.
- Mỗi ảnh đủ chữ, không cắt mũi tên, đọc được khi chèn bài nộp.


## Nguồn và mã hình

Nguồn: [lời thầy](../../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md), [bản phân nhóm](../../TongQuat/PhanNhomDeThi_VaUseCase.md), ngân hàng đề trang = số đề + 1. Hình thức tham khảo BTL và BieuDoMau; không chuyển nguyên quy tắc CNPM sang HTTT.

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/TraCuuDichVuPhuTung/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/TraCuuDichVuPhuTung/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/TraCuuDichVuPhuTung/ERD.dot)
