# G08 — Mua vé trực tuyến

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Phim → suất → ghế → thẻ tùy chọn → thanh toán → vé.

**Nhận diện:** Phim → suất đã có → ghế → thẻ nếu có → thanh toán → vé/hóa đơn.

**Áp dụng:** 13B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 13B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Khách hàng → Mua vé trực tuyến; phần dùng: Chọn phim và suất chiếu, Chọn ghế, Thanh toán và lập vé, In vé và hóa đơn; phần thêm có điều kiện: Áp dụng thẻ thành viên |
| 1b | Phim → suất → ghế → thẻ tùy chọn → thanh toán → vé. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | Phim, PhongChieu, Ghe, SuatChieu, KhachHang, TheThanhVien, HoaDonVe, Ve. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormMuaVeTrucTuyen → MuaVeTrucTuyenController → Phim, SuatChieu, TheThanhVien, Ve, HoaDonVe. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| TacNhan | Khách hàng | 13B: khách thao tác; 14B: nhân viên thao tác, khách cung cấp thông tin. |
| TaiNguyen | Ghế trong SuatChieu | Không đặt UNIQUE chỉ trên mã ghế; một ghế được dùng ở nhiều suất. |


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
| Mua vé trực tuyến | «include» | Chọn phim và suất chiếu | Phần việc được dùng trong chức năng |
| Mua vé trực tuyến | «include» | Chọn ghế | Phần việc được dùng trong chức năng |
| Mua vé trực tuyến | «include» | Thanh toán và lập vé | Phần việc được dùng trong chức năng |
| Mua vé trực tuyến | «include» | In vé và hóa đơn | Phần việc được dùng trong chức năng |
| Áp dụng thẻ thành viên | «extend» | Chọn ghế | khách cung cấp mã thẻ |


![Mua vé trực tuyến — UseCase](../../HinhAnh/MuaVeTrucTuyen/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Có phim, suất chiếu và ghế để bán; phiên truy cập hợp lệ theo yêu cầu hệ thống. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. [TacNhan] mở menu mua vé; hệ thống hiển thị danh sách phim.<br>2. Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé.<br>6. Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Mua vé trực tuyến |
| Tác nhân chính | Khách hàng |
| Tiền điều kiện | Có phim, suất chiếu và ghế để bán; phiên truy cập hợp lệ theo yêu cầu hệ thống. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. Khách hàng mở menu mua vé; hệ thống hiển thị danh sách phim.<br>2. Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé.<br>6. Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| Phim | maPhim; tenPhim; theLoai; thoiLuong; moTa | layDangChieu() |  |
| PhongChieu | maPhong; tenPhong; soCho | timPhongRanh() |  |
| Ghe | maGhe; hang; soGhe; phongChieu | layTheoPhong() |  |
| SuatChieu | maSuatChieu; batDau; ketThuc; phim; phongChieu | layTheoPhim(); layGheTrong() |  |
| KhachHang | maKhachHang; hoTen; soDienThoai; email; diaChi | kiemTraHopLe() |  |
| TheThanhVien | maThe; khachHang; trangThai | kiemTraHieuLuc() |  |
| HoaDonVe | maHoaDonVe; ngayLap; tongTien; khachHang; dsVe | luu() |  |
| Ve | maVe; suatChieu; ghe; hoaDonVe; giaVe | kiemTraGheConTrong(); luu() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| Phim | 1 | association | 0..* | SuatChieu | Đọc: một Phim gắn 0..* SuatChieu; một SuatChieu gắn 1 Phim. |
| PhongChieu | 1 | association | 0..* | SuatChieu | Đọc: một PhongChieu gắn 0..* SuatChieu; một SuatChieu gắn 1 PhongChieu. |
| PhongChieu | 1 | association | 1..* | Ghe | Đọc: một PhongChieu gắn 1..* Ghe; một Ghe gắn 1 PhongChieu. |
| SuatChieu | 1 | association | 0..* | Ve | Đọc: một SuatChieu gắn 0..* Ve; một Ve gắn 1 SuatChieu. |
| Ghe | 1 | association | 0..* | Ve | Đọc: một Ghe gắn 0..* Ve; một Ve gắn 1 Ghe. |
| HoaDonVe | 1 | composition | 1..* | Ve | Thoi đặc tại HoaDonVe; Ve là dòng thuộc toàn thể. |
| KhachHang | 0..1 | association | 0..* | HoaDonVe | Đọc: một KhachHang gắn 0..* HoaDonVe; một HoaDonVe gắn 0..1 KhachHang. |
| KhachHang | 1 | association | 0..1 | TheThanhVien | Đọc: một KhachHang gắn 0..1 TheThanhVien; một TheThanhVien gắn 1 KhachHang. |


![Mua vé trực tuyến — LopPhanTich](../../HinhAnh/MuaVeTrucTuyen/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormMuaVeTrucTuyen` → `MuaVeTrucTuyenController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | moMuaVe():void | — | Ngoài khung |
| 2 | view | controller | layPhim():List&lt;Phim&gt; | dsPhim | Ngoài khung |
| 3 | controller | Phim | layDangChieu():List&lt;Phim&gt; | dsPhim | Ngoài khung |
| 4 | actor | view | chonPhim(maPhim:String):void | — | Ngoài khung |
| 5 | view | controller | laySuatChieu(maPhim:String):List&lt;SuatChieu&gt; | dsSuat | Ngoài khung |
| 6 | controller | SuatChieu | layTheoPhim(maPhim:String):List&lt;SuatChieu&gt; | dsSuat | Ngoài khung |
| 7 | actor | view | chonSuat(maSuat:String):void | — | Ngoài khung |
| 8 | view | controller | layGheTrong(suat:SuatChieu):List&lt;Ghe&gt; | dsGhe | Ngoài khung |
| 9 | controller | SuatChieu | layGheTrong():List&lt;Ghe&gt; | dsGhe | Ngoài khung |
| 10 | actor | view | chonGhe(maGhe:String):void | — | Ngoài khung |
| 11 | view | controller | kiemTraThe(the:TheThanhVien):boolean | hopLe | opt [có mã thẻ] |
| 12 | controller | TheThanhVien | kiemTraHieuLuc():boolean | hopLe | opt [có mã thẻ] |
| 13 | actor | view | xacNhanThanhToan():void | — | Ngoài khung |
| 14 | view | controller | muaVe(ve:Ve,hoaDon:HoaDonVe):boolean | thanhCong | Ngoài khung |
| 15 | controller | Ve | kiemTraGheConTrong():boolean | conTrong | Ngoài khung |
| 16 | controller | HoaDonVe | luu():boolean | daLuu | opt [thanh toán hợp lệ và ghế còn trống] |
| 17 | controller | Ve | luu():boolean | daLuuVe | opt [thanh toán hợp lệ và ghế còn trống] |
| 18 | view | controller | inVeVaHoaDon(ve:Ve,hoaDon:HoaDonVe):void | — | opt [đã lưu] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Mua vé trực tuyến — TrinhTu](../../HinhAnh/MuaVeTrucTuyen/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormMuaVeTrucTuyen | view | controller:MuaVeTrucTuyenController<br>thongBao:String<br>ketQua:Object | moMuaVe():void<br>chonPhim(maPhim:String):void<br>chonSuat(maSuat:String):void<br>chonGhe(maGhe:String):void<br>xacNhanThanhToan():void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| MuaVeTrucTuyenController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | layPhim():List&lt;Phim&gt;<br>laySuatChieu(maPhim:String):List&lt;SuatChieu&gt;<br>layGheTrong(suat:SuatChieu):List&lt;Ghe&gt;<br>kiemTraThe(the:TheThanhVien):boolean<br>muaVe(ve:Ve,hoaDon:HoaDonVe):boolean<br>inVeVaHoaDon(ve:Ve,hoaDon:HoaDonVe):void |
| Phim | entity | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | layDangChieu():List&lt;Phim&gt; |
| PhongChieu | entity | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh(batDau:LocalDateTime,ketThuc:LocalDateTime):List&lt;PhongChieu&gt; |
| Ghe | entity | maGhe:String<br>hang:String<br>soGhe:int<br>phongChieu:PhongChieu | layTheoPhong(maPhong:String):List&lt;Ghe&gt; |
| SuatChieu | entity | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | layTheoPhim(maPhim:String):List&lt;SuatChieu&gt;<br>layGheTrong():List&lt;Ghe&gt; |
| KhachHang | entity | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe():boolean |
| TheThanhVien | entity | maThe:String<br>khachHang:KhachHang<br>trangThai:String | kiemTraHieuLuc():boolean |
| HoaDonVe | entity | maHoaDonVe:String<br>ngayLap:LocalDateTime<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsVe:List&lt;Ve&gt; | luu():boolean |
| Ve | entity | maVe:String<br>suatChieu:SuatChieu<br>ghe:Ghe<br>hoaDonVe:HoaDonVe<br>giaVe:BigDecimal | kiemTraGheConTrong():boolean<br>luu():boolean |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Mua vé trực tuyến — LopThietKe](../../HinhAnh/MuaVeTrucTuyen/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| Phim | maPhim VARCHAR(30)<br>tenPhim VARCHAR(100)<br>theLoai VARCHAR(100)<br>thoiLuong INT<br>moTa VARCHAR(255) | maPhim: PK; NOT NULL |
| PhongChieu | maPhong VARCHAR(30)<br>tenPhong VARCHAR(100)<br>soCho INT | maPhong: PK; NOT NULL |
| Ghe | maGhe VARCHAR(30)<br>hang VARCHAR(100)<br>soGhe INT<br>maPhong VARCHAR(30) | maGhe: PK; NOT NULL<br>maPhong: FK → PhongChieu; NOT NULL |
| SuatChieu | maSuatChieu VARCHAR(30)<br>batDau TIMESTAMP<br>ketThuc TIMESTAMP<br>maPhim VARCHAR(30)<br>maPhong VARCHAR(30) | maSuatChieu: PK; NOT NULL<br>maPhim: FK → Phim; NOT NULL<br>maPhong: FK → PhongChieu; NOT NULL |
| KhachHang | maKhachHang VARCHAR(30)<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100)<br>diaChi VARCHAR(255) | maKhachHang: PK; NOT NULL |
| TheThanhVien | maThe VARCHAR(30)<br>maKhachHang VARCHAR(30)<br>trangThai VARCHAR(100) | maThe: PK; NOT NULL<br>maKhachHang: FK → KhachHang; NOT NULL; UNIQUE |
| HoaDonVe | maHoaDonVe VARCHAR(30)<br>ngayLap TIMESTAMP<br>tongTien DECIMAL(18,2)<br>maKhachHang VARCHAR(30) | maHoaDonVe: PK; NOT NULL<br>maKhachHang: FK → KhachHang; NULL |
| Ve | maVe VARCHAR(30)<br>maSuatChieu VARCHAR(30)<br>maGhe VARCHAR(30)<br>maHoaDonVe VARCHAR(30)<br>giaVe DECIMAL(18,2) | maVe: PK; NOT NULL<br>maSuatChieu: FK → SuatChieu; NOT NULL<br>maGhe: FK → Ghe; NOT NULL<br>maHoaDonVe: FK → HoaDonVe; NOT NULL |


![Mua vé trực tuyến — ERD](../../HinhAnh/MuaVeTrucTuyen/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormMuaVeTrucTuyen.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormMuaVeTrucTuyen {
    private MuaVeTrucTuyenController controller;
    private String thongBao;
    private Object ketQua;

    public FormMuaVeTrucTuyen() { }

    public void moMuaVe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonPhim(String maPhim) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonSuat(String maSuat) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonGhe(String maGhe) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void xacNhanThanhToan() {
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

### MuaVeTrucTuyenController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class MuaVeTrucTuyenController {

    public MuaVeTrucTuyenController() { }

    public List<Phim> layPhim() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<SuatChieu> laySuatChieu(String maPhim) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<Ghe> layGheTrong(SuatChieu suat) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean kiemTraThe(TheThanhVien the) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public boolean muaVe(Ve ve, HoaDonVe hoaDon) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void inVeVaHoaDon(Ve ve, HoaDonVe hoaDon) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### Phim.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class Phim {
    private String maPhim;
    private String tenPhim;
    private String theLoai;
    private int thoiLuong;
    private String moTa;

    public Phim() { }

    public List<Phim> layDangChieu() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### PhongChieu.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class PhongChieu {
    private String maPhong;
    private String tenPhong;
    private int soCho;

    public PhongChieu() { }

    public List<PhongChieu> timPhongRanh(LocalDateTime batDau, LocalDateTime ketThuc) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### Ghe.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class Ghe {
    private String maGhe;
    private String hang;
    private int soGhe;
    private PhongChieu phongChieu;

    public Ghe() { }

    public List<Ghe> layTheoPhong(String maPhong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### SuatChieu.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class SuatChieu {
    private String maSuatChieu;
    private LocalDateTime batDau;
    private LocalDateTime ketThuc;
    private Phim phim;
    private PhongChieu phongChieu;

    public SuatChieu() { }

    public List<SuatChieu> layTheoPhim(String maPhim) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<Ghe> layGheTrong() {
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

### TheThanhVien.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TheThanhVien {
    private String maThe;
    private KhachHang khachHang;
    private String trangThai;

    public TheThanhVien() { }

    public boolean kiemTraHieuLuc() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### HoaDonVe.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class HoaDonVe {
    private String maHoaDonVe;
    private LocalDateTime ngayLap;
    private BigDecimal tongTien;
    private KhachHang khachHang;
    private List<Ve> dsVe = new ArrayList<>();

    public HoaDonVe() { }

    public boolean luu() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### Ve.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class Ve {
    private String maVe;
    private SuatChieu suatChieu;
    private Ghe ghe;
    private HoaDonVe hoaDonVe;
    private BigDecimal giaVe;

    public Ve() { }

    public boolean kiemTraGheConTrong() {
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
| view | FormMuaVeTrucTuyen |
| controller | MuaVeTrucTuyenController |
| entity | Phim, PhongChieu, Ghe, SuatChieu, KhachHang, TheThanhVien, HoaDonVe, Ve |


![Mua vé trực tuyến — BieuDoGoi](../../HinhAnh/MuaVeTrucTuyen/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/MuaVeTrucTuyen/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- UNIQUE(maSuatChieu, maGhe) trên vé còn hiệu lực là ràng buộc chống bán trùng; không đánh đồng ghế với vé.
- Khách lẻ tại quầy có thể không có hồ sơ: phía KhachHang của HoaDonVe là 0..1; thẻ thành viên tùy chọn.
- Đề không cho mức giảm giá, tên cổng thanh toán hay bắt lặp mua nhiều ghế. Không tự thêm các chi tiết đó.
- Không dùng giao diện tìm phim tại quầy làm luồng bắt buộc của mua vé online.


## Giả thiết của ví dụ

Mẫu tối thiểu một vé cho một ghế trong một suất; hóa đơn có thể chứa nhiều vé về mặt dữ liệu. In/xuất online được hiểu theo chữ đề, không cần thêm thiết bị máy in của khách.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/MuaVeTrucTuyen/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/MuaVeTrucTuyen/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/MuaVeTrucTuyen/ERD.dot)
