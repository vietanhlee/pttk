# Siêu thị điện máy — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 7](#de07) · [Đề 8](#de08) · [Đề 9](#de09) · [Đề 10](#de10) · [Đề 11](#de11) · [Đề 12](#de12)

<a id="de07"></a>

## Đề 7 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **8**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Nhân viên nhập hàng từ nhà cung cấp | G05 | [NhapTuNhaCungCap](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) |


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

Đăng ký KhachHang và nhập từ NhaCungCap là hai vai trò khác nhau; không nối chúng bằng một FK không có nghĩa. Cuối nhập chỉ yêu cầu báo thành công/in.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Nhân viên mở chức năng nhập mặt hàng. → Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. → Lặp cho từng MatHang: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại. → Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ mặt hàng. → Nhân viên gửi xác nhận phiếu nhập. → Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận. → Hệ thống báo nhập thành công và in hóa đơn nhập; đề không nêu bước thanh toán riêng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một MatHang gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 MatHang. |


![ERD hợp nhất Đề 7](../HinhAnh/TheoDe/De07/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De07/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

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


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de08"></a>

## Đề 8 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **9**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Nhân viên sửa thông tin mặt hàng | G04 | [SuaDanhMuc](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md) |
| B | Khách hàng đặt hàng trực tuyến | G06a | [DatHangQuaGio](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Nhân viên | FormSuaDanhMuc | SuaDanhMucController | MatHang |
| B | Khách hàng | FormDatHangQuaGio | DatHangQuaGioController | KhachHang, MatHang, DonHang, ChiTietDonHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>kiemTraHopLe()<br>capNhat() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | themDong()<br>luu() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Nhân viên mở quản lý danh mục và chọn sửa thông tin. → Nhân viên nhập tên để tìm đối tượng cần sửa. → Nếu có kết quả, hệ thống hiển thị danh sách; nhân viên chọn đúng đối tượng. → Hệ thống hiển thị thông tin hiện có; nhân viên sửa các trường và gửi yêu cầu. → Nếu dữ liệu mới hợp lệ và bản ghi còn tồn tại, hệ thống cập nhật đúng bản ghi đã chọn, giữ nguyên mã định danh. → Hệ thống thông báo sửa thành công.

**Luồng cụ thể B:** Khách hàng mở chức năng đặt hàng trực tuyến. → Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả. → Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng. → Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt. → Khách hàng mở giỏ hàng và gửi đặt hàng. → Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 8](../HinhAnh/TheoDe/De08/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De08/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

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
| view | FormSuaDanhMuc, FormDatHangQuaGio |
| controller | SuaDanhMucController, DatHangQuaGioController |
| entity | MatHang, KhachHang, DonHang, ChiTietDonHang |


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Nhân viên và Khách hàng.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de09"></a>

## Đề 9 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **10**. A/B chỉ hai chức năng của câu 1a.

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

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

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


![ERD hợp nhất Đề 9](../HinhAnh/TheoDe/De09/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De09/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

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


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de10"></a>

## Đề 10 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **11**. A/B chỉ hai chức năng của câu 1a.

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

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê mặt hàng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch của mặt hàng của đúng đối tượng trong khoảng ngày đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 10](../HinhAnh/TheoDe/De10/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De10/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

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


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de11"></a>

## Đề 11 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **12**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm mặt hàng | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Quản lý thống kê nhà cung cấp theo số lượng hàng nhập | G16c | [NhaCungCapTheoLuongNhap](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMatHang | TraCuuMatHangController | MatHang |
| B | Quản lý | FormNhaCungCapTheoLuongNhap | NhaCungCapTheoLuongNhapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, MatHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | layChiTiet() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

Câu hỏi chính là nhà cung cấp theo số lượng nhập; chọn SUM(soLuong), không đổi thành doanh thu theo một dòng mô tả bị lệch.

**Lớp dùng chung:** MatHang.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một MatHang gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 MatHang. |


![ERD hợp nhất Đề 11](../HinhAnh/TheoDe/De11/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De11/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MatHang | maMatHang | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maMatHang → MatHang | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMatHang, FormNhaCungCapTheoLuongNhap |
| controller | TraCuuMatHangController, NhaCungCapTheoLuongNhapController |
| entity | MatHang, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap |
| dto | DongThongKe |


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de12"></a>

## Đề 12 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **13**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đăng ký thành viên | G02b | [DangKyThanhVien](../TheoNhom/G02DangKy/DangKyThanhVien.md) |
| B | Quản lý thống kê khách hàng theo doanh thu | G16e | [KhachHangTheoDoanhThu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDangKyThanhVien | DangKyThanhVienController | KhachHang |
| B | Quản lý | FormKhachHangTheoDoanhThu | KhachHangTheoDoanhThuController | KhachHang, MatHang, DonHang, ChiTietDonHang |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>them()<br>thongKe()<br>layPhatSinh() |
| MatHang | maMatHang:String<br>tenMatHang:String<br>moTa:String<br>donGia:BigDecimal<br>soLuongTon:int | layChiTiet() |
| DonHang | maDonHang:String<br>ngayDat:LocalDateTime<br>trangThai:String<br>tongTien:BigDecimal<br>khachHang:KhachHang<br>dsChiTietDonHang:List&lt;ChiTietDonHang&gt; | layChiTiet() |
| ChiTietDonHang | maChiTiet:String<br>donHang:DonHang<br>matHang:MatHang<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê khách hàng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch của khách của đúng đối tượng trong khoảng ngày đã chọn.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DonHang | Đọc: một KhachHang gắn 0..* DonHang; một DonHang gắn 1 KhachHang. |
| DonHang | 1 | composition | 1..* | ChiTietDonHang | Thoi đặc tại DonHang; ChiTietDonHang là dòng thuộc toàn thể. |
| MatHang | 1 | association | 0..* | ChiTietDonHang | Đọc: một MatHang gắn 0..* ChiTietDonHang; một ChiTietDonHang gắn 1 MatHang. |


![ERD hợp nhất Đề 12](../HinhAnh/TheoDe/De12/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De12/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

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
| view | FormDangKyThanhVien, FormKhachHangTheoDoanhThu |
| controller | DangKyThanhVienController, KhachHangTheoDoanhThuController |
| entity | KhachHang, MatHang, DonHang, ChiTietDonHang |
| dto | DongThongKe |


Triển khai: QLST dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
