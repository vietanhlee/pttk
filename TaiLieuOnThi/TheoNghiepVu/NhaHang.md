# Nhà hàng — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 18](#de18) · [Đề 19](#de19) · [Đề 20](#de20) · [Đề 21](#de21) · [Đề 22](#de22) · [Đề 23](#de23) · [Đề 24](#de24) · [Đề 25](#de25)

<a id="de18"></a>

## Đề 18 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **19**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Nhân viên thêm thông tin món ăn | G03 | [ThemDanhMuc](../TheoNhom/G03ThemMoi/ThemDanhMuc.md) |
| B | Khách hàng đặt bàn trực tuyến | G09a | [DatBanTrucTuyen](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Nhân viên | FormThemDanhMuc | ThemDanhMucController | MonAn |
| B | Khách hàng | FormDatBanTrucTuyen | DatBanTrucTuyenController | KhachHang, Ban, DatBan |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | kiemTraHopLe()<br>them() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| Ban | maBan:String<br>tenBan:String<br>soCho:int | timTrong() |
| DatBan | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | kiemTraHopLe()<br>luu() |


### Điều chỉnh mẫu đã được xác định

Thêm MonAn và đặt bàn không có liên kết dữ liệu trực tiếp trong phạm vi đề. Không tự thêm gọi món để làm ERD nối liền.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Nhân viên mở quản lý danh mục và chọn thêm mới. → Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng. → Nhân viên xác nhận thêm mới. → Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới. → Hệ thống thông báo thêm thành công.

**Luồng cụ thể B:** Khách hàng mở chức năng đặt bàn. → Khách hàng chọn ngày giờ. → Nếu có bàn còn trống ở thời điểm đã chọn, hệ thống hiển thị danh sách; khách hàng chọn một bàn. → Khách hàng nhập thông tin cá nhân và xác nhận. → Nếu thời điểm và thông tin cá nhân hợp lệ và bàn vẫn còn trống, hệ thống ghi nhận yêu cầu. → Hệ thống thông báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |


![ERD hợp nhất Đề 18](../HinhAnh/TheoDe/De18/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De18/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Ban | maBan | — | Xem điều kiện nghiệp vụ của mẫu |
| DatBan | maDatBan | maKhachHang → KhachHang; maBan → Ban | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormThemDanhMuc, FormDatBanTrucTuyen |
| controller | ThemDanhMucController, DatBanTrucTuyenController |
| entity | MonAn, KhachHang, Ban, DatBan |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Nhân viên và Khách hàng.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de19"></a>

## Đề 19 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **20**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Nhân viên sửa thông tin món ăn | G04 | [SuaDanhMuc](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md) |
| B | Khách hàng đặt món trực tuyến | G06b | [DatMonTheoBan](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Nhân viên | FormSuaDanhMuc | SuaDanhMucController | MonAn |
| B | Khách hàng | FormDatMonTheoBan | DatMonTheoBanController | KhachHang, Ban, DatBan, MonAn, PhieuGoiMon, ChiTietGoiMon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>kiemTraHopLe()<br>capNhat()<br>timTheoTenHoacTheLoai() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| Ban | maBan:String<br>tenBan:String<br>soCho:int | timTrong() |
| DatBan | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | timTheoKhach() |
| PhieuGoiMon | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong()<br>luu() |
| ChiTietGoiMon | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |


### Điều chỉnh mẫu đã được xác định

MonAn dùng chung. PhieuGoiMon phải gắn DatBan của khách; không biến thành giỏ hàng mua sản phẩm không có bàn.

**Lớp dùng chung:** MonAn.

**Luồng cụ thể A:** Nhân viên mở quản lý danh mục và chọn sửa thông tin. → Nhân viên nhập tên để tìm đối tượng cần sửa. → Nếu có kết quả, hệ thống hiển thị danh sách; nhân viên chọn đúng đối tượng. → Hệ thống hiển thị thông tin hiện có; nhân viên sửa các trường và gửi yêu cầu. → Nếu dữ liệu mới hợp lệ và bản ghi còn tồn tại, hệ thống cập nhật đúng bản ghi đã chọn, giữ nguyên mã định danh. → Hệ thống thông báo sửa thành công.

**Luồng cụ thể B:** Khách hàng mở chức năng đặt món. → Khách hàng tìm bàn đặt theo tên/số điện thoại; nếu có kết quả, chọn đúng lần đặt bàn của mình. → Lặp cho mỗi món: tìm theo tên/thể loại và chọn một kết quả. → Khách hàng nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào phiếu gọi món của lần đặt bàn. → Khách hàng lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt. → Khách hàng xác nhận đặt món. → Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu phiếu gọi món gắn đúng lần đặt bàn và thông báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |


![ERD hợp nhất Đề 19](../HinhAnh/TheoDe/De19/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De19/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Ban | maBan | — | Xem điều kiện nghiệp vụ của mẫu |
| DatBan | maDatBan | maKhachHang → KhachHang; maBan → Ban | Xem điều kiện nghiệp vụ của mẫu |
| PhieuGoiMon | maPhieuGoiMon | maDatBan → DatBan | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietGoiMon | maChiTiet | maPhieuGoiMon → PhieuGoiMon; maMonAn → MonAn | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormSuaDanhMuc, FormDatMonTheoBan |
| controller | SuaDanhMucController, DatMonTheoBanController |
| entity | MonAn, KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Nhân viên và Khách hàng.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de20"></a>

## Đề 20 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **21**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên nhận thanh toán tại nhà hàng | G13a | [ThanhToanNhaHang](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Nhân viên | FormThanhToanNhaHang | ThanhToanNhaHangController | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet()<br>kiemTraHopLe() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| Ban | maBan:String<br>tenBan:String<br>soCho:int | timTrong() |
| DatBan | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | timTheoKhach() |
| PhieuGoiMon | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong() |
| ChiTietGoiMon | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| HoaDon | maHoaDon:String<br>ngayLap:LocalDateTime<br>datBan:DatBan<br>tongTien:BigDecimal<br>trangThai:String | layTheoDatBan()<br>tinhTongTien()<br>xacNhanThanhToan() |


### Điều chỉnh mẫu đã được xác định

MonAn dùng chung giữa tra cứu và chi tiết gọi món. Hóa đơn dựa các món đã gọi của DatBan.

**Lớp dùng chung:** MonAn.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở chức năng thanh toán. → Nhân viên tìm bàn đặt theo tên; nếu có kết quả, chọn đúng lần đặt bàn. → Hệ thống hiển thị hóa đơn gồm món đã gọi, số lượng, đơn giá, thành tiền và tổng tiền. → Nhân viên kiểm tra và xác nhận. → Nếu hóa đơn hợp lệ và chưa thanh toán, hệ thống ghi nhận xác nhận thanh toán và in hóa đơn. → Nhân viên giao hóa đơn và nhận tiền khách theo quy trình thanh toán.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |
| DatBan | 1 | association | 0..1 | HoaDon | Đọc: một DatBan gắn 0..1 HoaDon; một HoaDon gắn 1 DatBan. |


![ERD hợp nhất Đề 20](../HinhAnh/TheoDe/De20/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De20/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Ban | maBan | — | Xem điều kiện nghiệp vụ của mẫu |
| DatBan | maDatBan | maKhachHang → KhachHang; maBan → Ban | Xem điều kiện nghiệp vụ của mẫu |
| PhieuGoiMon | maPhieuGoiMon | maDatBan → DatBan | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietGoiMon | maChiTiet | maPhieuGoiMon → PhieuGoiMon; maMonAn → MonAn | Xem điều kiện nghiệp vụ của mẫu |
| HoaDon | maHoaDon | maDatBan → DatBan | UNIQUE(maDatBan) |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormThanhToanNhaHang |
| controller | TraCuuMonAnController, ThanhToanNhaHangController |
| entity | MonAn, KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, HoaDon |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de21"></a>

## Đề 21 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **22**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên nhập nguyên liệu | G05 | [NhapTuNhaCungCap](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Nhân viên | FormNhapTuNhaCungCap | NhapTuNhaCungCapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, NguyenLieu |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | timTheoTen()<br>them() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | themDong()<br>tinhTongTien()<br>luu() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>nguyenLieu:NguyenLieu<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |
| NguyenLieu | maNguyenLieu:String<br>tenNguyenLieu:String<br>donViTinh:String<br>soLuongTon:double<br>donGiaNhap:BigDecimal | timTheoTen()<br>them() |


### Điều chỉnh mẫu đã được xác định

Tra cứu MonAn; nhập NguyenLieu. Hai danh mục khác nhau. Không tự thêm công thức chế biến/định lượng để nối chúng; ghi giả thiết giá nhập nếu cần.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở chức năng nhập nguyên liệu. → Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. → Lặp cho từng NguyenLieu: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại. → Nhân viên nhập số lượng; nếu số lượng dương, hệ thống thêm dòng nguyên liệu. Đơn giá lấy từ đơn giá nhập đã có theo giả thiết; lặp lại bước 3–4 đến khi đủ nguyên liệu. → Nhân viên gửi xác nhận phiếu nhập. → Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận. → Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| NguyenLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một NguyenLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 NguyenLieu. |


![ERD hợp nhất Đề 21](../HinhAnh/TheoDe/De21/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De21/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maNguyenLieu → NguyenLieu | Xem điều kiện nghiệp vụ của mẫu |
| NguyenLieu | maNguyenLieu | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormNhapTuNhaCungCap |
| controller | TraCuuMonAnController, NhapTuNhaCungCapController |
| entity | MonAn, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, NguyenLieu |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de22"></a>

## Đề 22 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **23**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên lên menu combo | G14 | [TaoCombo](../TheoNhom/G14TaoCombo/TaoCombo.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Nhân viên | FormTaoCombo | TaoComboController | Combo, ThanhPhanCombo, MonAn |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet()<br>timTheoTenHoacTheLoai() |
| Combo | maCombo:String<br>tenCombo:String<br>moTa:String<br>dsThanhPhanCombo:List&lt;ThanhPhanCombo&gt; | themThanhPhan()<br>luu() |
| ThanhPhanCombo | maThanhPhan:String<br>combo:Combo<br>monAn:MonAn | kiemTraTrungMon() |


### Điều chỉnh mẫu đã được xác định

MonAn dùng chung. Combo là cấu hình danh mục; ThanhPhanCombo khác ChiTietGoiMon.

**Lớp dùng chung:** MonAn.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở quản lý combo và chọn thêm combo mới. → Nhân viên nhập thông tin định danh/tên combo theo biểu mẫu. → Lặp: tìm món theo tên/thể loại; nếu có kết quả, chọn món đưa vào combo. → Nhân viên lặp bước 3 đến khi đủ món rồi xác nhận. → Nếu combo có ít nhất một món và các thành phần hợp lệ, hệ thống lưu combo cùng thành phần và báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| Combo | 1 | composition | 1..* | ThanhPhanCombo | Thoi đặc tại Combo; ThanhPhanCombo là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ThanhPhanCombo | Đọc: một MonAn gắn 0..* ThanhPhanCombo; một ThanhPhanCombo gắn 1 MonAn. |


![ERD hợp nhất Đề 22](../HinhAnh/TheoDe/De22/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De22/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| Combo | maCombo | — | Xem điều kiện nghiệp vụ của mẫu |
| ThanhPhanCombo | maThanhPhan | maCombo → Combo; maMonAn → MonAn | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormTaoCombo |
| controller | TraCuuMonAnController, TaoComboController |
| entity | MonAn, Combo, ThanhPhanCombo |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de23"></a>

## Đề 23 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **24**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên thống kê món ăn theo doanh thu | G16d | [MonAnTheoDoanhThu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Nhân viên | FormMonAnTheoDoanhThu | MonAnTheoDoanhThuController | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet()<br>thongKe()<br>layPhatSinh() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| Ban | maBan:String<br>tenBan:String<br>soCho:int | timTrong() |
| DatBan | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | kiemTraHopLe() |
| PhieuGoiMon | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong() |
| ChiTietGoiMon | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| HoaDon | maHoaDon:String<br>ngayLap:LocalDateTime<br>datBan:DatBan<br>tongTien:BigDecimal<br>trangThai:String | layChiTiet() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** MonAn.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê món ăn theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần món được gọi của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |
| DatBan | 1 | association | 0..1 | HoaDon | Đọc: một DatBan gắn 0..1 HoaDon; một HoaDon gắn 1 DatBan. |


![ERD hợp nhất Đề 23](../HinhAnh/TheoDe/De23/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De23/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Ban | maBan | — | Xem điều kiện nghiệp vụ của mẫu |
| DatBan | maDatBan | maKhachHang → KhachHang; maBan → Ban | Xem điều kiện nghiệp vụ của mẫu |
| PhieuGoiMon | maPhieuGoiMon | maDatBan → DatBan | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietGoiMon | maChiTiet | maPhieuGoiMon → PhieuGoiMon; maMonAn → MonAn | Xem điều kiện nghiệp vụ của mẫu |
| HoaDon | maHoaDon | maDatBan → DatBan | UNIQUE(maDatBan) |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormMonAnTheoDoanhThu |
| controller | TraCuuMonAnController, MonAnTheoDoanhThuController |
| entity | MonAn, KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, HoaDon |
| dto | DongThongKe |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de24"></a>

## Đề 24 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **25**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên thống kê khách hàng theo doanh thu | G16e | [KhachHangNhaHangTheoDoanhThu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Nhân viên | FormKhachHangNhaHangTheoDoanhThu | KhachHangNhaHangTheoDoanhThuController | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet()<br>kiemTraHopLe() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| Ban | maBan:String<br>tenBan:String<br>soCho:int | timTrong() |
| DatBan | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | kiemTraHopLe() |
| PhieuGoiMon | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong() |
| ChiTietGoiMon | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| HoaDon | maHoaDon:String<br>ngayLap:LocalDateTime<br>datBan:DatBan<br>tongTien:BigDecimal<br>trangThai:String | layChiTiet() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** MonAn.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê khách hàng nhà hàng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã gọi/đến dùng bữa của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần gọi tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |
| DatBan | 1 | association | 0..1 | HoaDon | Đọc: một DatBan gắn 0..1 HoaDon; một HoaDon gắn 1 DatBan. |


![ERD hợp nhất Đề 24](../HinhAnh/TheoDe/De24/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De24/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Ban | maBan | — | Xem điều kiện nghiệp vụ của mẫu |
| DatBan | maDatBan | maKhachHang → KhachHang; maBan → Ban | Xem điều kiện nghiệp vụ của mẫu |
| PhieuGoiMon | maPhieuGoiMon | maDatBan → DatBan | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietGoiMon | maChiTiet | maPhieuGoiMon → PhieuGoiMon; maMonAn → MonAn | Xem điều kiện nghiệp vụ của mẫu |
| HoaDon | maHoaDon | maDatBan → DatBan | UNIQUE(maDatBan) |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormKhachHangNhaHangTheoDoanhThu |
| controller | TraCuuMonAnController, KhachHangNhaHangTheoDoanhThuController |
| entity | MonAn, KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, HoaDon |
| dto | DongThongKe |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de25"></a>

## Đề 25 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **26**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin món ăn | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên thống kê nhà cung cấp theo số lượng hàng nhập | G16c | [NhaCungCapTheoLuongNhap](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuMonAn | TraCuuMonAnController | MonAn |
| B | Quản lý | FormNhaCungCapTheoLuongNhap | NhaCungCapTheoLuongNhapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, NguyenLieu |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| MonAn | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | timTheoTen()<br>layChiTiet() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | layChiTiet() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>nguyenLieu:NguyenLieu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| NguyenLieu | maNguyenLieu:String<br>tenNguyenLieu:String<br>donViTinh:String<br>soLuongTon:double<br>donGiaNhap:BigDecimal | layChiTiet() |


### Điều chỉnh mẫu đã được xác định

Tra cứu MonAn nhưng thống kê nhập NguyenLieu. Không dùng MonAn làm đối tượng nhập của nhà cung cấp.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| NguyenLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một NguyenLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 NguyenLieu. |


![ERD hợp nhất Đề 25](../HinhAnh/TheoDe/De25/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De25/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| MonAn | maMonAn | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maNguyenLieu → NguyenLieu | Xem điều kiện nghiệp vụ của mẫu |
| NguyenLieu | maNguyenLieu | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuMonAn, FormNhaCungCapTheoLuongNhap |
| controller | TraCuuMonAnController, NhaCungCapTheoLuongNhapController |
| entity | MonAn, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, NguyenLieu |
| dto | DongThongKe |


Triển khai: RestMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
