# G09 — Đặt bàn trực tuyến

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Ngày giờ → bàn trống → chọn bàn → thông tin khách → xác nhận → lưu.

**Nhận diện:** Có tìm và chọn bàn trống theo ngày giờ.

**Áp dụng:** 18B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 18B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Khách hàng → Đặt bàn trực tuyến; phần dùng: Tìm bàn trống, Ghi nhận đặt bàn. Không ép thêm extend. |
| 1b | Ngày giờ → bàn trống → chọn bàn → thông tin khách → xác nhận → lưu. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | KhachHang, Ban, DatBan. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormDatBanTrucTuyen → DatBanTrucTuyenController → Ban, DatBan. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| ChungTu | DatBan | Không dùng LichHen thay DatBan nếu đề cần bàn cụ thể. |
| TacNhan | Khách hàng | Thông tin cá nhân gắn với yêu cầu đặt/hẹn. |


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
| Đặt bàn trực tuyến | «include» | Tìm bàn trống | Phần việc được dùng trong chức năng |
| Đặt bàn trực tuyến | «include» | Ghi nhận đặt bàn | Phần việc được dùng trong chức năng |


![Đặt bàn trực tuyến — UseCase](../../HinhAnh/DatBanTrucTuyen/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] truy cập được chức năng; danh mục bàn có sẵn. |
| Hậu điều kiện | Lần đặt bàn được lưu với khách, bàn và thời điểm. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt bàn.<br>2. [TacNhan] chọn ngày giờ.<br>3. Nếu có bàn còn trống ở thời điểm đã chọn, hệ thống hiển thị danh sách; khách hàng chọn một bàn.<br>4. [TacNhan] nhập thông tin cá nhân và xác nhận.<br>5. Nếu thời điểm và thông tin cá nhân hợp lệ và bàn vẫn còn trống, hệ thống ghi nhận yêu cầu.<br>6. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có bàn trống, thông báo và chọn ngày giờ khác tại bước 2.<br>5a2. Nếu thông tin/thời điểm không hợp lệ hoặc bàn không còn trống, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Đặt bàn trực tuyến |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng truy cập được chức năng; danh mục bàn có sẵn. |
| Hậu điều kiện | Lần đặt bàn được lưu với khách, bàn và thời điểm. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt bàn.<br>2. Khách hàng chọn ngày giờ.<br>3. Nếu có bàn còn trống ở thời điểm đã chọn, hệ thống hiển thị danh sách; khách hàng chọn một bàn.<br>4. Khách hàng nhập thông tin cá nhân và xác nhận.<br>5. Nếu thời điểm và thông tin cá nhân hợp lệ và bàn vẫn còn trống, hệ thống ghi nhận yêu cầu.<br>6. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có bàn trống, thông báo và chọn ngày giờ khác tại bước 2.<br>5a2. Nếu thông tin/thời điểm không hợp lệ hoặc bàn không còn trống, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| KhachHang | maKhachHang; hoTen; soDienThoai; email; diaChi | kiemTraHopLe() |  |
| Ban | maBan; tenBan; soCho | timTrong() |  |
| DatBan | maDatBan; thoiDiem; trangThai; khachHang; ban | kiemTraHopLe(); luu() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |


![Đặt bàn trực tuyến — LopPhanTich](../../HinhAnh/DatBanTrucTuyen/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormDatBanTrucTuyen` → `DatBanTrucTuyenController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | chonNgayGio(thoiDiem:LocalDateTime):void | — | Ngoài khung |
| 2 | view | controller | timBanTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt; | dsBan | Ngoài khung |
| 3 | controller | Ban | timTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt; | dsBan | Ngoài khung |
| 4 | actor | view | chonBan(maBan:String):void | — | Ngoài khung |
| 5 | actor | view | nhapThongTinVaXacNhan():void | — | Ngoài khung |
| 6 | view | controller | dat(yeuCau:DatBan):boolean | thanhCong | Ngoài khung |
| 7 | controller | DatBan | kiemTraHopLe():boolean | hopLe | Ngoài khung |
| 8 | controller | DatBan | luu():boolean | daLuu | opt [hợp lệ] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Đặt bàn trực tuyến — TrinhTu](../../HinhAnh/DatBanTrucTuyen/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormDatBanTrucTuyen | view | controller:DatBanTrucTuyenController<br>thongBao:String<br>ketQua:Object | chonNgayGio(thoiDiem:LocalDateTime):void<br>chonBan(maBan:String):void<br>nhapThongTinVaXacNhan():void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| DatBanTrucTuyenController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | timBanTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt;<br>dat(yeuCau:DatBan):boolean |
| KhachHang | entity | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe():boolean |
| Ban | entity | maBan:String<br>tenBan:String<br>soCho:int | timTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt; |
| DatBan | entity | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | kiemTraHopLe():boolean<br>luu():boolean |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Đặt bàn trực tuyến — LopThietKe](../../HinhAnh/DatBanTrucTuyen/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| KhachHang | maKhachHang VARCHAR(30)<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) | maKhachHang: PK; NOT NULL |
| Ban | maBan VARCHAR(30)<br>tenBan VARCHAR(100)<br>soCho INT | maBan: PK; NOT NULL |
| DatBan | maDatBan VARCHAR(30)<br>thoiDiem TIMESTAMP<br>trangThai VARCHAR(100)<br>maKhachHang VARCHAR(30)<br>maBan VARCHAR(30) | maDatBan: PK; NOT NULL<br>maKhachHang: FK → KhachHang; NOT NULL<br>maBan: FK → Ban; NOT NULL |


![Đặt bàn trực tuyến — ERD](../../HinhAnh/DatBanTrucTuyen/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormDatBanTrucTuyen.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormDatBanTrucTuyen {
    private DatBanTrucTuyenController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatBanTrucTuyen() { }

    public void chonNgayGio(LocalDateTime thoiDiem) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonBan(String maBan) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void nhapThongTinVaXacNhan() {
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

### DatBanTrucTuyenController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DatBanTrucTuyenController {

    public DatBanTrucTuyenController() { }

    public List<Ban> timBanTrong(LocalDateTime thoiDiem) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean dat(DatBan yeuCau) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### KhachHang.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class KhachHang {
    private String maKhachHang;
    private String hoTen;
    private String soDienThoai;
    private String email;
    private String diaChi;

    public KhachHang() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### Ban.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class Ban {
    private String maBan;
    private String tenBan;
    private int soCho;

    public Ban() { }

    public List<Ban> timTrong(LocalDateTime thoiDiem) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### DatBan.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DatBan {
    private String maDatBan;
    private LocalDateTime thoiDiem;
    private String trangThai;
    private KhachHang khachHang;
    private Ban ban;

    public DatBan() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean luu() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormDatBanTrucTuyen |
| controller | DatBanTrucTuyenController |
| entity | KhachHang, Ban, DatBan |


![Đặt bàn trực tuyến — BieuDoGoi](../../HinhAnh/DatBanTrucTuyen/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/DatBanTrucTuyen/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Bàn là tài nguyên có danh mục và cần kiểm tra trùng thời gian. Một bàn có nhiều lần đặt ở các thời điểm khác nhau.
- Thông tin khách được nhận diện/tạo phù hợp trước khi gắn yêu cầu; không đặt tiền điều kiện đã có chính yêu cầu đang đăng ký.


## Giả thiết của ví dụ

Đề đặt bàn không cho độ dài một lượt đặt: khi cần kiểm tra khoảng thời gian, ghi giả thiết thời lượng lượt đặt; không dùng UNIQUE(maBan, ngay) làm mất khả năng đặt nhiều ca trong ngày.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/DatBanTrucTuyen/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/DatBanTrucTuyen/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/DatBanTrucTuyen/ERD.dot)
