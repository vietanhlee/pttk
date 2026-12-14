# Bán hàng trực tuyến — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 32](#de32) · [Đề 33](#de33) · [Đề 34](#de34) · [Đề 35](#de35) · [Đề 36](#de36) · [Đề 37](#de37)

<a id="de32"></a>

## Đề 32 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **33**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Nhân viên nhập hàng hóa | G05 | [NhapTuNhaCungCap](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDangKyThanhVien | DangKyThanhVienController | KhachHang |
| B | Nhân viên | FormNhapTuNhaCungCap | NhapTuNhaCungCapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, MatHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>them() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | timTheoTen()<br>them() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | themDong()<br>tinhTongTien()<br>luu() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>them() |


### Điều chỉnh mẫu đã được xác định

KhachHang đăng ký và NhaCungCap nhập hàng là hai vai trò riêng. Khung nhập gần Đề 7 nhưng Đề 32 nêu thanh toán ở cuối.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Nhân viên mở chức năng nhập mặt hàng. → Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. → Lặp cho từng MatHang: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại. → Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ mặt hàng. → Nhân viên gửi xác nhận phiếu nhập. → Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận. → Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một MatHang gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 MatHang. |


![ERD hợp nhất Đề 32](../HinhAnh/TheoDe/De32/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De32/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyThanhVien, FormNhapTuNhaCungCap |
| controller | DangKyThanhVienController, NhapTuNhaCungCapController |
| entity | KhachHang, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, MatHang |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de33"></a>

## Đề 33 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **34**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Nhân viên thêm thông tin mặt hàng | G03 | [ThemDanhMuc](../TheoNhom/G03ThemMoi/ThemDanhMuc.md) |
| B | Khách hàng đặt mua hàng trực tuyến | G06a | [DatHangQuaGio](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Nhân viên | FormThemDanhMuc | ThemDanhMucController | MatHang |
| B | Khách hàng | FormDatHangQuaGio | DatHangQuaGioController | KhachHang, MatHang, DonHang, ChiTietDonHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | kiemTraHopLe()<br>them()<br>timTheoTen() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | themDong()<br>luu() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |


### Điều chỉnh mẫu đã được xác định

MatHang dùng chung giữa thêm mới và đặt hàng. Chứng từ đặt là DonHang, chưa phải nghiệp vụ duyệt xuất.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Nhân viên mở quản lý danh mục và chọn thêm mới. → Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng. → Nhân viên xác nhận thêm mới. → Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới. → Hệ thống thông báo thêm thành công.

**Luồng cụ thể B:** Khách hàng mở chức năng đặt hàng trực tuyến. → Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả. → Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng. → Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt. → Khách hàng mở giỏ hàng và gửi đặt hàng. → Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 33](../HinhAnh/TheoDe/De33/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De33/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| DonHang | maDonHang | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDonHang | maChiTiet | maDonHang → DonHang; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormThemDanhMuc, FormDatHangQuaGio |
| controller | ThemDanhMucController, DatHangQuaGioController |
| entity | MatHang, KhachHang, DonHang, ChiTietDonHang |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Nhân viên và Khách hàng.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de34"></a>

## Đề 34 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **35**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm mặt hàng | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên duyệt đơn và xuất kho | G07 | [DuyetDonGiaoHang](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMatHang | TraCuuMatHangController | MatHang |
| B | Nhân viên | FormDuyetDonGiaoHang | DuyetDonGiaoHangController | KhachHang, MatHang, DonHang, ChiTietDonHang, NhanVienGiaoHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>nhanVienGiaoHang:NhanVienGiaoHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | layChuaXuat()<br>phanCong()<br>capNhatTrangThai()<br>luu() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| NhanVienGiaoHang | maNhanVienGiaoHang:String<br>hoTen:String<br>soDienThoai:String | layDanhSach() |


### Điều chỉnh mẫu đã được xác định

Cặp use case rất gần Đề 9; giữ người giao và trạng thái đã xuất.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở menu duyệt đơn. → Nếu có đơn chưa xuất, hệ thống hiển thị danh sách; nhân viên chọn một đơn. → Hệ thống hiển thị thông tin đơn và danh sách nhân viên giao hàng. → Nhân viên chọn người giao và xác nhận xuất. → Nếu đơn vẫn chưa xuất và người giao hợp lệ, hệ thống lưu người giao, cập nhật trạng thái đã xuất. → Hệ thống in hóa đơn; nhân viên bàn giao hàng và hóa đơn cho người giao đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |
| NhanVienGiaoHang | 0..1 | association | 0..* | DonHang | Đọc: một NhanVienGiaoHang gắn 0..* DonHang; một DonHang gắn 0..1 NhanVienGiaoHang. |


![ERD hợp nhất Đề 34](../HinhAnh/TheoDe/De34/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De34/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| DonHang | maDonHang | maKhachHang → KhachHang; maNhanVienGiaoHang → NhanVienGiaoHang | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDonHang | maChiTiet | maDonHang → DonHang; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |
| NhanVienGiaoHang | maNhanVienGiaoHang | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMatHang, FormDuyetDonGiaoHang |
| controller | TraCuuMatHangController, DuyetDonGiaoHangController |
| entity | MatHang, KhachHang, DonHang, ChiTietDonHang, NhanVienGiaoHang |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de35"></a>

## Đề 35 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **36**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Quản lý thống kê mặt hàng theo doanh thu | G16d | [MatHangTheoDoanhThu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDangKyThanhVien | DangKyThanhVienController | KhachHang |
| B | Quản lý | FormMatHangTheoDoanhThu | MatHangTheoDoanhThuController | KhachHang, MatHang, DonHang, ChiTietDonHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>them() |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | thongKe()<br>layPhatSinh() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | layChiTiet() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

KhachHang được đăng ký và là chủ đơn nguồn của doanh thu mặt hàng; không đổi chỉ tiêu sang doanh thu khách hàng.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê mặt hàng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch của mặt hàng của đúng đối tượng trong khoảng ngày đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 35](../HinhAnh/TheoDe/De35/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De35/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| DonHang | maDonHang | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDonHang | maChiTiet | maDonHang → DonHang; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyThanhVien, FormMatHangTheoDoanhThu |
| controller | DangKyThanhVienController, MatHangTheoDoanhThuController |
| entity | KhachHang, MatHang, DonHang, ChiTietDonHang |
| dto | DongThongKe |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de36"></a>

## Đề 36 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **37**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm mặt hàng | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên thống kê khách hàng theo doanh thu | G16e | [KhachHangShopTheoDoanhThu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMatHang | TraCuuMatHangController | MatHang |
| B | Nhân viên | FormKhachHangShopTheoDoanhThu | KhachHangShopTheoDoanhThuController | KhachHang, MatHang, DonHang, ChiTietDonHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | layChiTiet() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

MatHang dùng chung; thống kê KhachHang bắt thêm bước chọn một lần mua và xem chi tiết, khác Đề 12.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê khách hàng mua hàng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã mua của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn chi tiết tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 36](../HinhAnh/TheoDe/De36/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De36/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| DonHang | maDonHang | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDonHang | maChiTiet | maDonHang → DonHang; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMatHang, FormKhachHangShopTheoDoanhThu |
| controller | TraCuuMatHangController, KhachHangShopTheoDoanhThuController |
| entity | MatHang, KhachHang, DonHang, ChiTietDonHang |
| dto | DongThongKe |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de37"></a>

## Đề 37 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **38**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tra cứu thông tin và trạng thái hóa đơn đang đặt | G01b | [TheoDoiHoaDon](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md) |
| B | Nhân viên thống kê nhà cung cấp theo lượng nhập | G16c | [NhaCungCapTheoLuongNhap](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTheoDoiHoaDon | TheoDoiHoaDonController | KhachHang, DonHang, ChiTietDonHang, MatHang |
| B | Quản lý | FormNhaCungCapTheoLuongNhap | NhaCungCapTheoLuongNhapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, MatHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | layDangDat()<br>kiemTraThuocKhach()<br>layChiTiet() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | layChiTiet() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | layChiTiet() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

Đơn khách đang đặt là DonHang; chứng từ nhập từ NCC là PhieuNhap. MatHang có thể dùng chung, hai loại chứng từ và chi tiết phải giữ riêng.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Khách hàng mở menu theo dõi hóa đơn. → Nếu có đơn đang đặt của khách hàng hiện tại, hệ thống hiển thị danh sách đó. → Khách hàng chọn một hóa đơn/đơn trong danh sách. → Nếu đơn tồn tại và thuộc khách hàng hiện tại, hệ thống hiển thị các dòng hàng, tổng tiền và trạng thái hiện tại.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một MatHang gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 MatHang. |


![ERD hợp nhất Đề 37](../HinhAnh/TheoDe/De37/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De37/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| DonHang | maDonHang | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDonHang | maChiTiet | maDonHang → DonHang; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTheoDoiHoaDon, FormNhaCungCapTheoLuongNhap |
| controller | TheoDoiHoaDonController, NhaCungCapTheoLuongNhapController |
| entity | KhachHang, DonHang, ChiTietDonHang, MatHang, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap |
| dto | DongThongKe |


Triển khai: ShopMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
