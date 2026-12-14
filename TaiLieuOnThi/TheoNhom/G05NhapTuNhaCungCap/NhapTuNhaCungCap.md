# G05 — Nhập tài liệu từ nhà cung cấp

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Nhà cung cấp → lặp danh mục + số lượng + giá → xác nhận → chứng từ.

**Nhận diện:** Chọn nhà cung cấp + lặp đối tượng, số lượng, đơn giá + xác nhận chứng từ nhập.

**Áp dụng:** 3B, 7B, 21B, 26B, 32B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 3B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Nhân viên → Nhập tài liệu từ nhà cung cấp; phần dùng: Tìm và chọn nhà cung cấp, Chọn tài liệu nhập, Lập và lưu phiếu nhập, In chứng từ; phần thêm có điều kiện: Thêm nhà cung cấp, Thêm tài liệu |
| 1b | Nhà cung cấp → lặp danh mục + số lượng + giá → xác nhận → chứng từ. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, TaiLieu. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormNhapTuNhaCungCap → NhapTuNhaCungCapController → NhaCungCap, TaiLieu, ChiTietPhieuNhap, PhieuNhap. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| DoiTuong | TaiLieu | 3B: TaiLieu; 7B/32B: MatHang; 21B: NguyenLieu; 26B: PhuTung. |
| ChungTu | PhieuNhap | Không đổi thành DonHang; giữ vai trò chứng từ nhập và chi tiết. |
| CachTim | Theo mã/quét ở 3B | Các đề còn lại tìm theo tên. Đổi cả phương thức tìm và thông điệp tương ứng. |
| KetThuc | In + thanh toán | 7B chỉ nêu báo thành công và in; không ép thêm bước thanh toán. |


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
| Nhập tài liệu từ nhà cung cấp | «include» | Tìm và chọn nhà cung cấp | Phần việc được dùng trong chức năng |
| Nhập tài liệu từ nhà cung cấp | «include» | Chọn tài liệu nhập | Phần việc được dùng trong chức năng |
| Nhập tài liệu từ nhà cung cấp | «include» | Lập và lưu phiếu nhập | Phần việc được dùng trong chức năng |
| Nhập tài liệu từ nhà cung cấp | «include» | In chứng từ | Phần việc được dùng trong chức năng |
| Thêm nhà cung cấp | «extend» | Tìm và chọn nhà cung cấp | chưa có nhà cung cấp |
| Thêm tài liệu | «extend» | Chọn tài liệu nhập | chưa có tài liệu |


![Nhập tài liệu từ nhà cung cấp — UseCase](../../HinhAnh/NhapTuNhaCungCap/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng nhập được lưu nhất quán; số lượng nhận được ghi nhận; in chứng từ và thanh toán theo nhánh của đề. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng nhập [DoiTuong].<br>2. [TacNhan] tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại.<br>3. Lặp cho từng [DoiTuong]: quét/tìm theo mã, chọn [DoiTuong]; nếu chưa có, thêm [DoiTuong] rồi chọn lại.<br>4. [TacNhan] nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ [DoiTuong].<br>5. [TacNhan] gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Nhập tài liệu từ nhà cung cấp |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Nhân viên đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng nhập được lưu nhất quán; số lượng nhận được ghi nhận; in chứng từ và thanh toán theo nhánh của đề. |
| Luồng cơ bản | 1. Nhân viên mở chức năng nhập tài liệu.<br>2. Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại.<br>3. Lặp cho từng tài liệu: quét/tìm theo mã, chọn tài liệu; nếu chưa có, thêm tài liệu rồi chọn lại.<br>4. Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ tài liệu.<br>5. Nhân viên gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| NhaCungCap | maNhaCungCap; tenNhaCungCap; soDienThoai; diaChi | timTheoTen(); them() |  |
| NhanVien | maNhanVien; hoTen; vaiTro | kiemTraQuyen() |  |
| PhieuNhap | maPhieuNhap; ngayNhap; nhaCungCap; nhanVien; tongTien; dsChiTietPhieuNhap | themDong(); tinhTongTien(); luu() |  |
| ChiTietPhieuNhap | maChiTiet; phieuNhap; taiLieu; soLuong; donGia | kiemTraHopLe() |  |
| TaiLieu | maTaiLieu; tenTaiLieu; tacGia; nhaXuatBan; namXuatBan; soLuongCon | timTheoMa(); them() | Mẫu gọn quản lý tài liệu theo mã danh mục và số lượng. Nếu đề quản lý từng bản sao, thêm BanTaiLieu và chuyển mượn/trả sang mã bản sao. |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một TaiLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 TaiLieu. |


![Nhập tài liệu từ nhà cung cấp — LopPhanTich](../../HinhAnh/NhapTuNhaCungCap/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormNhapTuNhaCungCap` → `NhapTuNhaCungCapController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | timNhaCungCap(tuKhoa:String):void | — | Ngoài khung |
| 2 | view | controller | timNhaCungCap(tuKhoa:String):List&lt;NhaCungCap&gt; | dsNCC | Ngoài khung |
| 3 | controller | NhaCungCap | timTheoTen(tuKhoa:String):List&lt;NhaCungCap&gt; | dsNCC | Ngoài khung |
| 4 | view | controller | themNhaCungCap(ncc:NhaCungCap):boolean | daThem | opt [chưa có nhà cung cấp] |
| 5 | controller | NhaCungCap | them():boolean | daThem | opt [chưa có nhà cung cấp] |
| 6 | actor | view | nhapDong(ma:String,soLuong:int,donGia:BigDecimal):void | — | loop [còn tài liệu nhập] |
| 7 | view | controller | timTaiLieu(ma:String):TaiLieu | taiLieu | loop [còn tài liệu nhập] |
| 8 | controller | TaiLieu | timTheoMa(ma:String):TaiLieu | taiLieu | loop [còn tài liệu nhập] |
| 9 | view | controller | themTaiLieu(taiLieu:TaiLieu):boolean | daThem | opt [chưa có tài liệu] |
| 10 | controller | TaiLieu | them():boolean | daThem | opt [chưa có tài liệu] |
| 11 | view | controller | themDong(phieu:PhieuNhap,dong:ChiTietPhieuNhap):boolean | hopLe | loop [còn tài liệu nhập] |
| 12 | controller | ChiTietPhieuNhap | kiemTraHopLe():boolean | hopLe | loop [còn tài liệu nhập] |
| 13 | controller | PhieuNhap | themDong(dong:ChiTietPhieuNhap):void | — | opt [dòng hợp lệ] |
| 14 | actor | view | xacNhan():void | — | Ngoài khung |
| 15 | view | controller | xacNhanNhap(phieu:PhieuNhap):boolean | thanhCong | Ngoài khung |
| 16 | controller | PhieuNhap | tinhTongTien():BigDecimal | tongTien | Ngoài khung |
| 17 | controller | PhieuNhap | luu():boolean | daLuu | Ngoài khung |
| 18 | view | controller | inPhieu(phieu:PhieuNhap):void | — | opt [đã lưu] |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Nhập tài liệu từ nhà cung cấp — TrinhTu](../../HinhAnh/NhapTuNhaCungCap/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormNhapTuNhaCungCap | view | controller:NhapTuNhaCungCapController<br>thongBao:String<br>ketQua:Object | timNhaCungCap(tuKhoa:String):void<br>nhapDong(ma:String,soLuong:int,donGia:BigDecimal):void<br>xacNhan():void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| NhapTuNhaCungCapController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | timNhaCungCap(tuKhoa:String):List&lt;NhaCungCap&gt;<br>themNhaCungCap(ncc:NhaCungCap):boolean<br>timTaiLieu(ma:String):TaiLieu<br>themTaiLieu(taiLieu:TaiLieu):boolean<br>themDong(phieu:PhieuNhap,dong:ChiTietPhieuNhap):boolean<br>xacNhanNhap(phieu:PhieuNhap):boolean<br>inPhieu(phieu:PhieuNhap):void |
| NhaCungCap | entity | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | timTheoTen(tuKhoa:String):List&lt;NhaCungCap&gt;<br>them():boolean |
| NhanVien | entity | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen(chucNang:String):boolean |
| PhieuNhap | entity | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | themDong(dong:ChiTietPhieuNhap):void<br>tinhTongTien():BigDecimal<br>luu():boolean |
| ChiTietPhieuNhap | entity | maChiTiet:String<br>phieuNhap:PhieuNhap<br>taiLieu:TaiLieu<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe():boolean |
| TaiLieu | entity | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | timTheoMa(ma:String):TaiLieu<br>them():boolean |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Nhập tài liệu từ nhà cung cấp — LopThietKe](../../HinhAnh/NhapTuNhaCungCap/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| NhaCungCap | maNhaCungCap VARCHAR(30)<br>tenNhaCungCap VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>diaChi VARCHAR(255) | maNhaCungCap: PK; NOT NULL |
| NhanVien | maNhanVien VARCHAR(30)<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) | maNhanVien: PK; NOT NULL |
| PhieuNhap | maPhieuNhap VARCHAR(30)<br>ngayNhap TIMESTAMP<br>maNhaCungCap VARCHAR(30)<br>maNhanVien VARCHAR(30)<br>tongTien DECIMAL(18,2) | maPhieuNhap: PK; NOT NULL<br>maNhaCungCap: FK → NhaCungCap; NOT NULL<br>maNhanVien: FK → NhanVien; NOT NULL |
| ChiTietPhieuNhap | maChiTiet VARCHAR(30)<br>maPhieuNhap VARCHAR(30)<br>maTaiLieu VARCHAR(30)<br>soLuong INT<br>donGia DECIMAL(18,2) | maChiTiet: PK; NOT NULL<br>maPhieuNhap: FK → PhieuNhap; NOT NULL<br>maTaiLieu: FK → TaiLieu; NOT NULL |
| TaiLieu | maTaiLieu VARCHAR(30)<br>tenTaiLieu VARCHAR(100)<br>tacGia VARCHAR(100)<br>nhaXuatBan VARCHAR(100)<br>namXuatBan INT<br>soLuongCon INT | maTaiLieu: PK; NOT NULL |


![Nhập tài liệu từ nhà cung cấp — ERD](../../HinhAnh/NhapTuNhaCungCap/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormNhapTuNhaCungCap.java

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

### NhapTuNhaCungCapController.java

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

### NhaCungCap.java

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

### NhanVien.java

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

### PhieuNhap.java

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

### ChiTietPhieuNhap.java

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

### TaiLieu.java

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

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormNhapTuNhaCungCap |
| controller | NhapTuNhaCungCapController |
| entity | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, TaiLieu |


![Nhập tài liệu từ nhà cung cấp — BieuDoGoi](../../HinhAnh/NhapTuNhaCungCap/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/NhapTuNhaCungCap/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Nhà cung cấp 1 — 0..* phiếu; phiếu đã xác nhận 1 — 1..* chi tiết; đối tượng danh mục 1 — 0..* chi tiết.
- Số lượng và đơn giá thuộc dòng nhập; giá nhập lịch sử không lấy trực tiếp từ giá hiện tại của danh mục.
- Phiếu nháp có thể chưa có dòng; mẫu câu 2/ERD đang mô hình hóa chứng từ đã xác nhận.
- Đề 21 chỉ nêu nhập số lượng. Có thể dùng đơn giá nhập đã có trên danh mục để tính tiền; ghi đây là giả thiết, không viết thành bước đề bắt nhập giá.


## Giả thiết của ví dụ

Các trường mã, ngày lập và thông tin liên hệ là thiết kế tối thiểu được chọn. Lưu chứng từ/chi tiết và ghi nhận số lượng phải nhất quán; không cần cài giao dịch CSDL trong khung Java thi.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/NhapTuNhaCungCap/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/NhapTuNhaCungCap/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/NhapTuNhaCungCap/ERD.dot)
