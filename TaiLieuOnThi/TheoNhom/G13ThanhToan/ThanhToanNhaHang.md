# G13 — Thanh toán tại nhà hàng

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Bàn đặt → món đã gọi → hóa đơn → xác nhận → in/thu tiền.

**Nhận diện:** Tìm bàn đặt theo tên → hóa đơn các món đã gọi → xác nhận → in, nhận tiền.

**Áp dụng:** 20B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 20B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Nhân viên → Thanh toán tại nhà hàng; phần dùng: Tìm và chọn bàn đặt, Xem hóa đơn các món đã gọi, Xác nhận và in hóa đơn. Không ép thêm extend. |
| 1b | Bàn đặt → món đã gọi → hóa đơn → xác nhận → in/thu tiền. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormThanhToanNhaHang → ThanhToanNhaHangController → DatBan, HoaDon. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| ChungTu | HoaDon | Tổng hợp các phiếu gọi món thuộc DatBan; không lấy giá hiện tại thay giá trên dòng đã gọi. |
| NguCanh | DatBan | Tìm đúng lần đặt của khách, không chỉ tên bàn vật lý. |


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
| Thanh toán tại nhà hàng | «include» | Tìm và chọn bàn đặt | Phần việc được dùng trong chức năng |
| Thanh toán tại nhà hàng | «include» | Xem hóa đơn các món đã gọi | Phần việc được dùng trong chức năng |
| Thanh toán tại nhà hàng | «include» | Xác nhận và in hóa đơn | Phần việc được dùng trong chức năng |


![Thanh toán tại nhà hàng — UseCase](../../HinhAnh/ThanhToanNhaHang/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền thanh toán; lần đặt bàn đã có các món được gọi và chưa tất toán. |
| Hậu điều kiện | Thanh toán được ghi nhận cho đúng lần đặt bàn; hóa đơn được in và giao khách. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng thanh toán.<br>2. [TacNhan] tìm bàn đặt theo tên; nếu có kết quả, chọn đúng lần đặt bàn.<br>3. Hệ thống hiển thị hóa đơn gồm món đã gọi, số lượng, đơn giá, thành tiền và tổng tiền.<br>4. [TacNhan] kiểm tra và xác nhận.<br>5. Nếu hóa đơn hợp lệ và chưa thanh toán, hệ thống ghi nhận xác nhận thanh toán và in hóa đơn.<br>6. [TacNhan] giao hóa đơn và nhận tiền khách theo quy trình thanh toán. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy lần đặt bàn, thông báo và tìm lại tại bước 2.<br>5a2. Nếu hóa đơn đã được thanh toán hoặc thông tin không hợp lệ, thông báo và tải lại chi tiết; không thu/ghi nhận thanh toán lặp. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Thanh toán tại nhà hàng |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên có quyền thanh toán; lần đặt bàn đã có các món được gọi và chưa tất toán. |
| Hậu điều kiện | Thanh toán được ghi nhận cho đúng lần đặt bàn; hóa đơn được in và giao khách. |
| Luồng cơ bản | 1. Nhân viên mở chức năng thanh toán.<br>2. Nhân viên tìm bàn đặt theo tên; nếu có kết quả, chọn đúng lần đặt bàn.<br>3. Hệ thống hiển thị hóa đơn gồm món đã gọi, số lượng, đơn giá, thành tiền và tổng tiền.<br>4. Nhân viên kiểm tra và xác nhận.<br>5. Nếu hóa đơn hợp lệ và chưa thanh toán, hệ thống ghi nhận xác nhận thanh toán và in hóa đơn.<br>6. Nhân viên giao hóa đơn và nhận tiền khách theo quy trình thanh toán. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy lần đặt bàn, thông báo và tìm lại tại bước 2.<br>5a2. Nếu hóa đơn đã được thanh toán hoặc thông tin không hợp lệ, thông báo và tải lại chi tiết; không thu/ghi nhận thanh toán lặp. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| KhachHang | maKhachHang; hoTen; soDienThoai; email; diaChi | kiemTraHopLe() |  |
| Ban | maBan; tenBan; soCho | timTrong() |  |
| DatBan | maDatBan; thoiDiem; trangThai; khachHang; ban | timTheoKhach() |  |
| PhieuGoiMon | maPhieuGoiMon; ngayGoi; datBan; trangThai; dsChiTietGoiMon | themDong() |  |
| ChiTietGoiMon | maChiTiet; phieuGoiMon; monAn; soLuong; donGia | tinhThanhTien() |  |
| MonAn | maMonAn; tenMonAn; theLoai; donGia; moTa | kiemTraHopLe() |  |
| HoaDon | maHoaDon; ngayLap; datBan; tongTien; trangThai | layTheoDatBan(); tinhTongTien(); xacNhanThanhToan() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |
| DatBan | 1 | association | 0..1 | HoaDon | Đọc: một DatBan gắn 0..1 HoaDon; một HoaDon gắn 1 DatBan. |


![Thanh toán tại nhà hàng — LopPhanTich](../../HinhAnh/ThanhToanNhaHang/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormThanhToanNhaHang` → `ThanhToanNhaHangController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | nhapTenBanDat(tuKhoa:String):void | — | Ngoài khung |
| 2 | view | controller | timBanDat(tuKhoa:String):List&lt;DatBan&gt; | dsDatBan | Ngoài khung |
| 3 | controller | DatBan | timTheoKhach(tuKhoa:String):List&lt;DatBan&gt; | dsDatBan | Ngoài khung |
| 4 | actor | view | chonDatBan(maDatBan:String):void | — | Ngoài khung |
| 5 | view | controller | layHoaDon(maDatBan:String):HoaDon | hoaDon | Ngoài khung |
| 6 | controller | HoaDon | layTheoDatBan(maDatBan:String):HoaDon | hoaDon | Ngoài khung |
| 7 | controller | HoaDon | tinhTongTien():BigDecimal | tongTien | Ngoài khung |
| 8 | actor | view | xacNhan():void | — | Ngoài khung |
| 9 | view | controller | thanhToan(hoaDon:HoaDon):boolean | thanhCong | Ngoài khung |
| 10 | controller | HoaDon | xacNhanThanhToan():boolean | daThanhToan | opt [hợp lệ và chưa thanh toán] |
| 11 | view | controller | inHoaDon(hoaDon:HoaDon):void | — | opt [đã xác nhận] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Thanh toán tại nhà hàng — TrinhTu](../../HinhAnh/ThanhToanNhaHang/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormThanhToanNhaHang | view | controller:ThanhToanNhaHangController<br>thongBao:String<br>ketQua:Object | nhapTenBanDat(tuKhoa:String):void<br>chonDatBan(maDatBan:String):void<br>xacNhan():void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| ThanhToanNhaHangController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | timBanDat(tuKhoa:String):List&lt;DatBan&gt;<br>layHoaDon(maDatBan:String):HoaDon<br>thanhToan(hoaDon:HoaDon):boolean<br>inHoaDon(hoaDon:HoaDon):void |
| KhachHang | entity | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe():boolean |
| Ban | entity | maBan:String<br>tenBan:String<br>soCho:int | timTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt; |
| DatBan | entity | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | timTheoKhach(tuKhoa:String):List&lt;DatBan&gt; |
| PhieuGoiMon | entity | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong(dong:ChiTietGoiMon):void |
| ChiTietGoiMon | entity | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien():BigDecimal |
| MonAn | entity | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | kiemTraHopLe():boolean |
| HoaDon | entity | maHoaDon:String<br>ngayLap:LocalDateTime<br>datBan:DatBan<br>tongTien:BigDecimal<br>trangThai:String | layTheoDatBan(maDatBan:String):HoaDon<br>tinhTongTien():BigDecimal<br>xacNhanThanhToan():boolean |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Thanh toán tại nhà hàng — LopThietKe](../../HinhAnh/ThanhToanNhaHang/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| KhachHang | maKhachHang VARCHAR(30)<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) | maKhachHang: PK; NOT NULL |
| Ban | maBan VARCHAR(30)<br>tenBan VARCHAR(100)<br>soCho INT | maBan: PK; NOT NULL |
| DatBan | maDatBan VARCHAR(30)<br>thoiDiem TIMESTAMP<br>trangThai VARCHAR(100)<br>maKhachHang VARCHAR(30)<br>maBan VARCHAR(30) | maDatBan: PK; NOT NULL<br>maKhachHang: FK → KhachHang; NOT NULL<br>maBan: FK → Ban; NOT NULL |
| PhieuGoiMon | maPhieuGoiMon VARCHAR(30)<br>ngayGoi TIMESTAMP<br>maDatBan VARCHAR(30)<br>trangThai VARCHAR(100) | maPhieuGoiMon: PK; NOT NULL<br>maDatBan: FK → DatBan; NOT NULL |
| ChiTietGoiMon | maChiTiet VARCHAR(30)<br>maPhieuGoiMon VARCHAR(30)<br>maMonAn VARCHAR(30)<br>soLuong INT<br>donGia DECIMAL(18,2) | maChiTiet: PK; NOT NULL<br>maPhieuGoiMon: FK → PhieuGoiMon; NOT NULL<br>maMonAn: FK → MonAn; NOT NULL |
| MonAn | maMonAn VARCHAR(30)<br>tenMonAn VARCHAR(100)<br>theLoai VARCHAR(100)<br>donGia DECIMAL(18,2)<br>moTa VARCHAR(255) | maMonAn: PK; NOT NULL |
| HoaDon | maHoaDon VARCHAR(30)<br>ngayLap TIMESTAMP<br>maDatBan VARCHAR(30)<br>tongTien DECIMAL(18,2)<br>trangThai VARCHAR(100) | maHoaDon: PK; NOT NULL<br>maDatBan: FK → DatBan; NOT NULL; UNIQUE |


![Thanh toán tại nhà hàng — ERD](../../HinhAnh/ThanhToanNhaHang/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormThanhToanNhaHang.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormThanhToanNhaHang {
    private ThanhToanNhaHangController controller;
    private String thongBao;
    private Object ketQua;

    public FormThanhToanNhaHang() { }

    public void nhapTenBanDat(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonDatBan(String maDatBan) {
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

### ThanhToanNhaHangController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class ThanhToanNhaHangController {

    public ThanhToanNhaHangController() { }

    public List<DatBan> timBanDat(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public HoaDon layHoaDon(String maDatBan) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean thanhToan(HoaDon hoaDon) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void inHoaDon(HoaDon hoaDon) {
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

    public List<DatBan> timTheoKhach(String tuKhoa) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### PhieuGoiMon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class PhieuGoiMon {
    private String maPhieuGoiMon;
    private LocalDateTime ngayGoi;
    private DatBan datBan;
    private String trangThai;
    private List<ChiTietGoiMon> dsChiTietGoiMon = new ArrayList<>();

    public PhieuGoiMon() { }

    public void themDong(ChiTietGoiMon dong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### ChiTietGoiMon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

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

### MonAn.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class MonAn {
    private String maMonAn;
    private String tenMonAn;
    private String theLoai;
    private BigDecimal donGia;
    private String moTa;

    public MonAn() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### HoaDon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class HoaDon {
    private String maHoaDon;
    private LocalDateTime ngayLap;
    private DatBan datBan;
    private BigDecimal tongTien;
    private String trangThai;

    public HoaDon() { }

    public HoaDon layTheoDatBan(String maDatBan) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public BigDecimal tinhTongTien() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean xacNhanThanhToan() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormThanhToanNhaHang |
| controller | ThanhToanNhaHangController |
| entity | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon |


![Thanh toán tại nhà hàng — BieuDoGoi](../../HinhAnh/ThanhToanNhaHang/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/ThanhToanNhaHang/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Một DatBan có nhiều PhieuGoiMon và tối đa một HoaDon trong mẫu này; HoaDon tổng hợp toàn bộ các dòng của lần đặt.
- Không tự mở vòng lặp gọi món mới trong chức năng này; đề 20 yêu cầu xem các món đã gọi.
- Thao tác nhận tiền là nghiệp vụ thực tế; nếu ghi trạng thái đã thu tiền, chỉ ghi sau khi người thu xác nhận đã nhận tiền.


## Giả thiết của ví dụ

Mẫu một hóa đơn cho một lần đặt bàn; UNIQUE(maDatBan) ở HoaDon. Bản in và xác nhận phần mềm bám thứ tự đề; không coi việc bấm xác nhận là bằng chứng tự động đã nhận tiền thực tế.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/ThanhToanNhaHang/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/ThanhToanNhaHang/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/ThanhToanNhaHang/ERD.dot)
