# Rạp chiếu phim — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 13](#de13) · [Đề 14](#de14) · [Đề 15](#de15) · [Đề 16](#de16) · [Đề 17](#de17)

<a id="de13"></a>

## Đề 13 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **14**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Nhân viên thêm thông tin phim | G03 | [ThemDanhMuc](../TheoNhom/G03ThemMoi/ThemDanhMuc.md) |
| B | Khách hàng mua vé trực tuyến | G08a | [MuaVeTrucTuyen](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Nhân viên | FormThemDanhMuc | ThemDanhMucController | Phim |
| B | Khách hàng | FormMuaVeTrucTuyen | MuaVeTrucTuyenController | Phim, PhongChieu, Ghe, SuatChieu, KhachHang, TheThanhVien, HoaDonVe, Ve |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| Phim | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | kiemTraHopLe()<br>them()<br>layDangChieu() |
| PhongChieu | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh() |
| Ghe | maGhe:String<br>hang:String<br>soGhe:int<br>phongChieu:PhongChieu | layTheoPhong() |
| SuatChieu | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | layTheoPhim()<br>layGheTrong() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| TheThanhVien | maThe:String<br>khachHang:KhachHang<br>trangThai:String | kiemTraHieuLuc() |
| HoaDonVe | maHoaDonVe:String<br>ngayLap:LocalDateTime<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsVe:List&lt;Ve&gt; | luu() |
| Ve | maVe:String<br>suatChieu:SuatChieu<br>ghe:Ghe<br>hoaDonVe:HoaDonVe<br>giaVe:BigDecimal | kiemTraGheConTrong()<br>luu() |


### Điều chỉnh mẫu đã được xác định

Phim được dùng chung giữa thêm phim và bán vé. Bán vé còn cần SuatChieu, Ghe và chứng từ; không dùng duy nhất Phim để trả lời cả bài.

**Lớp dùng chung:** Phim.

**Luồng cụ thể A:** Nhân viên mở quản lý danh mục và chọn thêm mới. → Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng. → Nhân viên xác nhận thêm mới. → Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới. → Hệ thống thông báo thêm thành công.

**Luồng cụ thể B:** Khách hàng mở menu mua vé; hệ thống hiển thị danh sách phim. → Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim. → Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất. → Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời. → Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé. → Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé. → Hệ thống in/xuất vé và hóa đơn.

### ERD hợp nhất để dựa vào vẽ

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


![ERD hợp nhất Đề 13](../HinhAnh/TheoDe/De13/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De13/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| Phim | maPhim | — | Xem điều kiện nghiệp vụ của mẫu |
| PhongChieu | maPhong | — | Xem điều kiện nghiệp vụ của mẫu |
| Ghe | maGhe | maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| SuatChieu | maSuatChieu | maPhim → Phim; maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| TheThanhVien | maThe | maKhachHang → KhachHang | UNIQUE(maKhachHang) |
| HoaDonVe | maHoaDonVe | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Ve | maVe | maSuatChieu → SuatChieu; maGhe → Ghe; maHoaDonVe → HoaDonVe | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormThemDanhMuc, FormMuaVeTrucTuyen |
| controller | ThemDanhMucController, MuaVeTrucTuyenController |
| entity | Phim, PhongChieu, Ghe, SuatChieu, KhachHang, TheThanhVien, HoaDonVe, Ve |


Triển khai: CineMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Nhân viên và Khách hàng.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de14"></a>

## Đề 14 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **15**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Nhân viên bán vé tại quầy | G08b | [BanVeTaiQuay](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDangKyThanhVien | DangKyThanhVienController | KhachHang |
| B | Nhân viên | FormBanVeTaiQuay | BanVeTaiQuayController | Phim, PhongChieu, Ghe, SuatChieu, KhachHang, TheThanhVien, HoaDonVe, Ve |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>them() |
| Phim | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | timTheoTen() |
| PhongChieu | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh() |
| Ghe | maGhe:String<br>hang:String<br>soGhe:int<br>phongChieu:PhongChieu | layTheoPhong() |
| SuatChieu | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | layTheoPhim()<br>layGheTrong() |
| TheThanhVien | maThe:String<br>khachHang:KhachHang<br>trangThai:String | kiemTraHieuLuc() |
| HoaDonVe | maHoaDonVe:String<br>ngayLap:LocalDateTime<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsVe:List&lt;Ve&gt; | luu() |
| Ve | maVe:String<br>suatChieu:SuatChieu<br>ghe:Ghe<br>hoaDonVe:HoaDonVe<br>giaVe:BigDecimal | kiemTraGheConTrong()<br>luu() |


### Điều chỉnh mẫu đã được xác định

KhachHang đăng ký được dùng cho thẻ thành viên tùy chọn trong bán vé; khách mua tại quầy có thể là khách lẻ, không bắt mọi hóa đơn phải có maKhachHang.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Nhân viên mở menu bán vé, hỏi tên phim và tìm phim. → Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim. → Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất. → Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời. → Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé. → Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé. → Hệ thống in/xuất vé và hóa đơn.

### ERD hợp nhất để dựa vào vẽ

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


![ERD hợp nhất Đề 14](../HinhAnh/TheoDe/De14/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De14/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Phim | maPhim | — | Xem điều kiện nghiệp vụ của mẫu |
| PhongChieu | maPhong | — | Xem điều kiện nghiệp vụ của mẫu |
| Ghe | maGhe | maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| SuatChieu | maSuatChieu | maPhim → Phim; maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| TheThanhVien | maThe | maKhachHang → KhachHang | UNIQUE(maKhachHang) |
| HoaDonVe | maHoaDonVe | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Ve | maVe | maSuatChieu → SuatChieu; maGhe → Ghe; maHoaDonVe → HoaDonVe | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyThanhVien, FormBanVeTaiQuay |
| controller | DangKyThanhVienController, BanVeTaiQuayController |
| entity | KhachHang, Phim, PhongChieu, Ghe, SuatChieu, TheThanhVien, HoaDonVe, Ve |


Triển khai: CineMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de15"></a>

## Đề 15 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **16**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin phim | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên lên lịch chiếu | G10 | [LapLichChieu](../TheoNhom/G10LapLichChieu/LapLichChieu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuPhim | TraCuuPhimController | Phim |
| B | Nhân viên | FormLapLichChieu | LapLichChieuController | Phim, PhongChieu, SuatChieu |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| Phim | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | timTheoTen()<br>layChiTiet()<br>layDangChieu()<br>them() |
| PhongChieu | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh() |
| SuatChieu | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | kiemTraKhongTrung()<br>luu() |


### Điều chỉnh mẫu đã được xác định

Phim dùng chung giữa tra cứu và lập lịch. Lập lịch cần PhongChieu/SuatChieu; không cần vé/hóa đơn chỉ vì cùng bối cảnh rạp phim.

**Lớp dùng chung:** Phim.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở quản lý lịch chiếu và chọn thêm lịch chiếu. → Nhân viên chọn ngày và khung giờ chiếu. → Nếu có phòng rảnh trong khoảng đã chọn, hệ thống hiển thị danh sách; nhân viên chọn phòng. → Nhân viên chọn phim đang chiếu; nếu chưa có phim cần chọn, thêm thông tin phim rồi chọn lại. → Nhân viên xác nhận lịch. → Nếu phim hợp lệ và phòng không bị trùng lịch ở khoảng đã chọn, hệ thống lưu suất chiếu và thông báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| Phim | 1 | association | 0..* | SuatChieu | Đọc: một Phim gắn 0..* SuatChieu; một SuatChieu gắn 1 Phim. |
| PhongChieu | 1 | association | 0..* | SuatChieu | Đọc: một PhongChieu gắn 0..* SuatChieu; một SuatChieu gắn 1 PhongChieu. |


![ERD hợp nhất Đề 15](../HinhAnh/TheoDe/De15/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De15/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| Phim | maPhim | — | Xem điều kiện nghiệp vụ của mẫu |
| PhongChieu | maPhong | — | Xem điều kiện nghiệp vụ của mẫu |
| SuatChieu | maSuatChieu | maPhim → Phim; maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuPhim, FormLapLichChieu |
| controller | TraCuuPhimController, LapLichChieuController |
| entity | Phim, PhongChieu, SuatChieu |


Triển khai: CineMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de16"></a>

## Đề 16 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **17**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Nhân viên thống kê phim theo doanh thu | G16d | [PhimTheoDoanhThu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDangKyThanhVien | DangKyThanhVienController | KhachHang |
| B | Nhân viên | FormPhimTheoDoanhThu | PhimTheoDoanhThuController | Phim, PhongChieu, SuatChieu, Ghe, KhachHang, HoaDonVe, Ve |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>them() |
| Phim | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | thongKe()<br>layPhatSinh() |
| PhongChieu | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh() |
| SuatChieu | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | layHoaDon() |
| Ghe | maGhe:String<br>hang:String<br>soGhe:int<br>phongChieu:PhongChieu | layTheoPhong() |
| HoaDonVe | maHoaDonVe:String<br>ngayLap:LocalDateTime<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsVe:List&lt;Ve&gt; | tinhTongTien() |
| Ve | maVe:String<br>suatChieu:SuatChieu<br>ghe:Ghe<br>hoaDonVe:HoaDonVe<br>giaVe:BigDecimal | kiemTraGheConTrong() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê phim theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các suất chiếu của phim của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị các hóa đơn bán vé của suất đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| Phim | 1 | association | 0..* | SuatChieu | Đọc: một Phim gắn 0..* SuatChieu; một SuatChieu gắn 1 Phim. |
| PhongChieu | 1 | association | 0..* | SuatChieu | Đọc: một PhongChieu gắn 0..* SuatChieu; một SuatChieu gắn 1 PhongChieu. |
| PhongChieu | 1 | association | 1..* | Ghe | Đọc: một PhongChieu gắn 1..* Ghe; một Ghe gắn 1 PhongChieu. |
| SuatChieu | 1 | association | 0..* | Ve | Đọc: một SuatChieu gắn 0..* Ve; một Ve gắn 1 SuatChieu. |
| Ghe | 1 | association | 0..* | Ve | Đọc: một Ghe gắn 0..* Ve; một Ve gắn 1 Ghe. |
| HoaDonVe | 1 | composition | 1..* | Ve | Thoi đặc tại HoaDonVe; Ve là dòng thuộc toàn thể. |
| KhachHang | 0..1 | association | 0..* | HoaDonVe | Đọc: một KhachHang gắn 0..* HoaDonVe; một HoaDonVe gắn 0..1 KhachHang. |


![ERD hợp nhất Đề 16](../HinhAnh/TheoDe/De16/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De16/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Phim | maPhim | — | Xem điều kiện nghiệp vụ của mẫu |
| PhongChieu | maPhong | — | Xem điều kiện nghiệp vụ của mẫu |
| SuatChieu | maSuatChieu | maPhim → Phim; maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| Ghe | maGhe | maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| HoaDonVe | maHoaDonVe | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Ve | maVe | maSuatChieu → SuatChieu; maGhe → Ghe; maHoaDonVe → HoaDonVe | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyThanhVien, FormPhimTheoDoanhThu |
| controller | DangKyThanhVienController, PhimTheoDoanhThuController |
| entity | KhachHang, Phim, PhongChieu, SuatChieu, Ghe, HoaDonVe, Ve |
| dto | DongThongKe |


Triển khai: CineMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de17"></a>

## Đề 17 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **18**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin phim | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên thống kê khách hàng theo doanh thu | G16e | [KhachHangRapPhimTheoDoanhThu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuPhim | TraCuuPhimController | Phim |
| B | Nhân viên | FormKhachHangRapPhimTheoDoanhThu | KhachHangRapPhimTheoDoanhThuController | KhachHang, HoaDonVe, Ve, Phim, PhongChieu, SuatChieu, Ghe |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| Phim | maPhim:String<br>tenPhim:String<br>theLoai:String<br>thoiLuong:int<br>moTa:String | timTheoTen()<br>layChiTiet()<br>kiemTraHopLe() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| HoaDonVe | maHoaDonVe:String<br>ngayLap:LocalDateTime<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsVe:List&lt;Ve&gt; | tinhTongTien() |
| Ve | maVe:String<br>suatChieu:SuatChieu<br>ghe:Ghe<br>hoaDonVe:HoaDonVe<br>giaVe:BigDecimal | kiemTraGheConTrong() |
| PhongChieu | maPhong:String<br>tenPhong:String<br>soCho:int | timPhongRanh() |
| SuatChieu | maSuatChieu:String<br>batDau:LocalDateTime<br>ketThuc:LocalDateTime<br>phim:Phim<br>phongChieu:PhongChieu | layTheoPhim() |
| Ghe | maGhe:String<br>hang:String<br>soGhe:int<br>phongChieu:PhongChieu | layTheoPhong() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** Phim.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê khách hàng rạp phim theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch mua vé của khách của đúng đối tượng trong khoảng ngày đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| Phim | 1 | association | 0..* | SuatChieu | Đọc: một Phim gắn 0..* SuatChieu; một SuatChieu gắn 1 Phim. |
| PhongChieu | 1 | association | 0..* | SuatChieu | Đọc: một PhongChieu gắn 0..* SuatChieu; một SuatChieu gắn 1 PhongChieu. |
| PhongChieu | 1 | association | 1..* | Ghe | Đọc: một PhongChieu gắn 1..* Ghe; một Ghe gắn 1 PhongChieu. |
| SuatChieu | 1 | association | 0..* | Ve | Đọc: một SuatChieu gắn 0..* Ve; một Ve gắn 1 SuatChieu. |
| Ghe | 1 | association | 0..* | Ve | Đọc: một Ghe gắn 0..* Ve; một Ve gắn 1 Ghe. |
| HoaDonVe | 1 | composition | 1..* | Ve | Thoi đặc tại HoaDonVe; Ve là dòng thuộc toàn thể. |
| KhachHang | 0..1 | association | 0..* | HoaDonVe | Đọc: một KhachHang gắn 0..* HoaDonVe; một HoaDonVe gắn 0..1 KhachHang. |


![ERD hợp nhất Đề 17](../HinhAnh/TheoDe/De17/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De17/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| Phim | maPhim | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| HoaDonVe | maHoaDonVe | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Ve | maVe | maSuatChieu → SuatChieu; maGhe → Ghe; maHoaDonVe → HoaDonVe | Xem điều kiện nghiệp vụ của mẫu |
| PhongChieu | maPhong | — | Xem điều kiện nghiệp vụ của mẫu |
| SuatChieu | maSuatChieu | maPhim → Phim; maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |
| Ghe | maGhe | maPhong → PhongChieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuPhim, FormKhachHangRapPhimTheoDoanhThu |
| controller | TraCuuPhimController, KhachHangRapPhimTheoDoanhThuController |
| entity | Phim, KhachHang, HoaDonVe, Ve, PhongChieu, SuatChieu, Ghe |
| dto | DongThongKe |


Triển khai: CineMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
