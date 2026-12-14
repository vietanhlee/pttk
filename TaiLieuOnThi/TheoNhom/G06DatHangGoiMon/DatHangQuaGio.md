# G06 — Đặt hàng qua giỏ hàng

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Chọn ngữ cảnh → lặp đối tượng + số lượng → xác nhận → lưu nhiều dòng.

**Nhận diện:** Lặp tìm hàng, chọn số lượng, vào giỏ và gửi đơn.

**Áp dụng:** 8B, 33B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 33B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Khách hàng → Đặt hàng qua giỏ hàng; phần dùng: Chọn hàng và số lượng, Xem giỏ hàng, Lưu đơn đặt. Không ép thêm extend. |
| 1b | Chọn ngữ cảnh → lặp đối tượng + số lượng → xác nhận → lưu nhiều dòng. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | KhachHang, MatHang, DonHang, ChiTietDonHang. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormDatHangQuaGio → DatHangQuaGioController → MatHang, ChiTietDonHang, DonHang. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| DoiTuong | MatHang | Mặt hàng ở 8B/33B; món ăn ở 19B. |
| ChungTu | DonHang | Giữ liên kết DatBan ở 19B; không đổi thành đơn mua hàng độc lập. |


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
| Đặt hàng qua giỏ hàng | «include» | Chọn hàng và số lượng | Phần việc được dùng trong chức năng |
| Đặt hàng qua giỏ hàng | «include» | Xem giỏ hàng | Phần việc được dùng trong chức năng |
| Đặt hàng qua giỏ hàng | «include» | Lưu đơn đặt | Phần việc được dùng trong chức năng |


![Đặt hàng qua giỏ hàng — UseCase](../../HinhAnh/DatHangQuaGio/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] được xác định; danh mục hàng có sẵn. |
| Hậu điều kiện | Đơn và các dòng được lưu cho khách; chưa được coi là đã xuất kho/thanh toán. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt hàng trực tuyến.<br>2. Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả.<br>3. [TacNhan] nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng.<br>4. [TacNhan] lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>5. [TacNhan] mở giỏ hàng và gửi đặt hàng.<br>6. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>6a2. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Đặt hàng qua giỏ hàng |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Khách hàng được xác định; danh mục hàng có sẵn. |
| Hậu điều kiện | Đơn và các dòng được lưu cho khách; chưa được coi là đã xuất kho/thanh toán. |
| Luồng cơ bản | 1. Khách hàng mở chức năng đặt hàng trực tuyến.<br>2. Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả.<br>3. Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng.<br>4. Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>5. Khách hàng mở giỏ hàng và gửi đặt hàng.<br>6. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>6a2. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| KhachHang | maKhachHang; hoTen; soDienThoai; email; diaChi | kiemTraHopLe() |  |
| MatHang | maMatHang; tenMatHang; moTa; donGia; soLuongTon | timTheoTen() |  |
| DonHang | maDonHang; ngayDat; trangThai; tongTien; khachHang; dsChiTietDonHang | themDong(); luu() |  |
| ChiTietDonHang | maChiTiet; donHang; matHang; soLuong; donGia | kiemTraHopLe() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![Đặt hàng qua giỏ hàng — LopPhanTich](../../HinhAnh/DatHangQuaGio/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormDatHangQuaGio` → `DatHangQuaGioController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | chonDong(tuKhoa:String,soLuong:int):void | — | loop [còn dòng muốn đặt] |
| 2 | view | controller | timDanhMuc(tuKhoa:String):List&lt;MatHang&gt; | danhSach | loop [còn dòng muốn đặt] |
| 3 | controller | MatHang | timTheoTen(tuKhoa:String):List&lt;MatHang&gt; | danhSach | loop [còn dòng muốn đặt] |
| 4 | view | controller | themDong(chungTu:DonHang,dong:ChiTietDonHang):boolean | hopLe | loop [còn dòng muốn đặt] |
| 5 | controller | ChiTietDonHang | kiemTraHopLe():boolean | hopLe | loop [còn dòng muốn đặt] |
| 6 | controller | DonHang | themDong(dong:ChiTietDonHang):void | — | loop [còn dòng muốn đặt] |
| 7 | actor | view | xacNhan():void | — | Ngoài khung |
| 8 | view | controller | dat(chungTu:DonHang):boolean | thanhCong | Ngoài khung |
| 9 | controller | DonHang | luu():boolean | daLuu | opt [danh sách hợp lệ] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Đặt hàng qua giỏ hàng — TrinhTu](../../HinhAnh/DatHangQuaGio/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormDatHangQuaGio | view | controller:DatHangQuaGioController<br>thongBao:String<br>ketQua:Object | chonDong(tuKhoa:String,soLuong:int):void<br>xacNhan():void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| DatHangQuaGioController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | timDanhMuc(tuKhoa:String):List&lt;MatHang&gt;<br>themDong(chungTu:DonHang,dong:ChiTietDonHang):boolean<br>dat(chungTu:DonHang):boolean |
| KhachHang | entity | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe():boolean |
| MatHang | entity | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen(tuKhoa:String):List&lt;MatHang&gt; |
| DonHang | entity | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | themDong(dong:ChiTietDonHang):void<br>luu():boolean |
| ChiTietDonHang | entity | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe():boolean |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Đặt hàng qua giỏ hàng — LopThietKe](../../HinhAnh/DatHangQuaGio/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| KhachHang | maKhachHang VARCHAR(30)<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) | maKhachHang: PK; NOT NULL |
| MatHang | maMatHang VARCHAR(30)<br>tenMatHang VARCHAR(100)<br>moTa VARCHAR(255)<br>donGia DECIMAL(18,2)<br>soLuongTon INT | maMatHang: PK; NOT NULL |
| DonHang | maDonHang VARCHAR(30)<br>ngayDat TIMESTAMP<br>trangThai VARCHAR(100)<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) | maDonHang: PK; NOT NULL<br>maKhachHang: FK → KhachHang; NOT NULL |
| ChiTietDonHang | maChiTiet VARCHAR(30)<br>maDonHang VARCHAR(30)<br>maMatHang VARCHAR(30)<br>soLuong INT<br>donGia DECIMAL(18,2) | maChiTiet: PK; NOT NULL<br>maDonHang: FK → DonHang; NOT NULL<br>maMatHang: FK → MatHang; NOT NULL |


![Đặt hàng qua giỏ hàng — ERD](../../HinhAnh/DatHangQuaGio/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormDatHangQuaGio.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormDatHangQuaGio {
    private DatHangQuaGioController controller;
    private String thongBao;
    private Object ketQua;

    public FormDatHangQuaGio() { }

    public void chonDong(String tuKhoa, int soLuong) {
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

### DatHangQuaGioController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DatHangQuaGioController {

    public DatHangQuaGioController() { }

    public List<MatHang> timDanhMuc(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean themDong(DonHang chungTu, ChiTietDonHang dong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean dat(DonHang chungTu) {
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

### MatHang.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class MatHang {
    private String maMatHang;
    private String tenMatHang;
    private String moTa;
    private BigDecimal donGia;
    private int soLuongTon;

    public MatHang() { }

    public List<MatHang> timTheoTen(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### DonHang.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DonHang {
    private String maDonHang;
    private LocalDateTime ngayDat;
    private String trangThai;
    private BigDecimal tongTien;
    private KhachHang khachHang;
    private List<ChiTietDonHang> dsChiTietDonHang = new ArrayList<>();

    public DonHang() { }

    public void themDong(ChiTietDonHang dong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean luu() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### ChiTietDonHang.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class ChiTietDonHang {
    private String maChiTiet;
    private DonHang donHang;
    private MatHang matHang;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietDonHang() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormDatHangQuaGio |
| controller | DatHangQuaGioController |
| entity | KhachHang, MatHang, DonHang, ChiTietDonHang |


![Đặt hàng qua giỏ hàng — BieuDoGoi](../../HinhAnh/DatHangQuaGio/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/DatHangQuaGio/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Giỏ hàng là trạng thái nháp, không bắt buộc thêm một bảng GioHang nếu đề không yêu cầu lưu giỏ.
- Số lượng/đơn giá lịch sử thuộc chi tiết. Đặt hàng không tự động có thanh toán, giao hàng hoặc trừ kho.
- Câu 2/ERD mô hình hóa đơn đã gửi; phía dòng là 1..*. Khi vẽ đối tượng nháp trong sequence, danh sách có thể rỗng.


## Giả thiết của ví dụ

Các trường định danh, mô tả và kiểm tra hợp lệ là thiết kế tối thiểu đề xuất; không phải mọi thuộc tính đều được đề liệt kê nguyên văn. Không thêm nghiệp vụ lớn ngoài hai chức năng được hỏi.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/DatHangQuaGio/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/DatHangQuaGio/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/DatHangQuaGio/ERD.dot)
