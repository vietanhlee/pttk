# Gara ô tô — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 26](#de26) · [Đề 27](#de27) · [Đề 28](#de28) · [Đề 29](#de29) · [Đề 30](#de30) · [Đề 31](#de31)

<a id="de26"></a>

## Đề 26 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **27**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | G01a | [TraCuuDichVuPhuTung](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) |
| B | Nhân viên nhập phụ tùng | G05 | [NhapTuNhaCungCap](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuDichVuPhuTung | TraCuuDichVuPhuTungController | DichVu, PhuTung |
| B | Nhân viên | FormNhapTuNhaCungCap | NhapTuNhaCungCapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, PhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| DichVu | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | timTheoTen()<br>layChiTiet() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet()<br>them() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | timTheoTen()<br>them() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | themDong()<br>tinhTongTien()<br>luu() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |


### Điều chỉnh mẫu đã được xác định

Tiêu đề ghi dịch vụ nhưng mô tả nói dịch vụ/phụ tùng. Mẫu bao phủ hai danh mục; chỉ PhuTung nối vào nhập, DichVu không nhập kho.

**Lớp dùng chung:** PhuTung.

**Luồng cụ thể A:** Khách hàng mở chức năng tìm dịch vụ/phụ tùng. → Khách hàng chọn loại danh mục cần xem và nhập từ khóa tên. → Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp. → Khách hàng chọn một kết quả. → Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó.

**Luồng cụ thể B:** Nhân viên mở chức năng nhập phụ tùng. → Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. → Lặp cho từng PhuTung: tìm theo tên, chọn từ kết quả; nếu chưa có, thêm mới rồi chọn lại. → Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ phụ tùng. → Nhân viên gửi xác nhận phiếu nhập. → Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận. → Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một PhuTung gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 PhuTung. |


![ERD hợp nhất Đề 26](../HinhAnh/TheoDe/De26/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De26/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| DichVu | maDichVu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuDichVuPhuTung, FormNhapTuNhaCungCap |
| controller | TraCuuDichVuPhuTungController, NhapTuNhaCungCapController |
| entity | DichVu, PhuTung, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de27"></a>

## Đề 27 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **28**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đặt lịch hẹn trực tuyến | G09b | [DatLichHen](../TheoNhom/G09DatChoHenLich/DatLichHen.md) |
| B | Nhân viên nhận xe vào sửa | G15 | [TiepNhanSuaChua](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDatLichHen | DatLichHenController | KhachHang, LichHen |
| B | Nhân viên | FormTiepNhanSuaChua | TiepNhanSuaChuaController | KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe()<br>timTheoTen()<br>them() |
| LichHen | maLichHen:String<br>thoiDiem:LocalDateTime<br>khachHang:KhachHang<br>trangThai:String | kiemTraHopLe()<br>luu() |
| Xe | bienSo:String<br>hangXe:String<br>khachHang:KhachHang | kiemTraHopLe() |
| NhanVienKyThuat | maNhanVienKyThuat:String<br>hoTen:String<br>soDienThoai:String | layDanhSach() |
| PhieuSuaChua | maPhieuSuaChua:String<br>ngayNhan:LocalDateTime<br>ngayThanhToan:LocalDateTime<br>khachHang:KhachHang<br>xe:Xe<br>kyThuatVien:NhanVienKyThuat<br>trangThai:String<br>tongTien:BigDecimal<br>dsChiTietDichVu:List&lt;ChiTietDichVu&gt;<br>dsChiTietPhuTung:List&lt;ChiTietPhuTung&gt; | themDichVu()<br>themPhuTung()<br>luu() |
| DichVu | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | timTheoTen() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen() |
| ChiTietDichVu | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>dichVu:DichVu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| ChiTietPhuTung | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

LichHen và PhieuSuaChua dùng chung KhachHang; không tự ép mỗi tiếp nhận phải có lịch hẹn hoặc quan hệ 1–1 giữa hai chứng từ.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Khách hàng mở chức năng đặt lịch hẹn. → Khách hàng chọn ngày giờ. → Khách hàng nhập thông tin cá nhân và xác nhận. → Nếu thời điểm và thông tin cá nhân hợp lệ, hệ thống ghi nhận yêu cầu. → Hệ thống thông báo thành công.

**Luồng cụ thể B:** Nhân viên mở menu nhận xe. → Nhân viên tìm và chọn khách theo tên; nếu chưa có thì thêm thông tin khách rồi chọn lại. → Nhân viên xác định xe của khách cho lần tiếp nhận. → Lặp cho các dịch vụ/phụ tùng cần dùng: tìm theo tên, nếu có kết quả thì chọn đúng mục vào danh sách. → Nhân viên chọn một kỹ thuật viên phục vụ. → Nhân viên xác nhận. → Nếu có khách/xe hợp lệ, ít nhất một mục sử dụng và kỹ thuật viên hợp lệ, hệ thống lưu phiếu cùng chi tiết và báo thành công.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | LichHen | Đọc: một KhachHang gắn 0..* LichHen; một LichHen gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | Xe | Đọc: một KhachHang gắn 0..* Xe; một Xe gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | PhieuSuaChua | Đọc: một KhachHang gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 KhachHang. |
| Xe | 1 | association | 0..* | PhieuSuaChua | Đọc: một Xe gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 Xe. |
| NhanVienKyThuat | 1 | association | 0..* | PhieuSuaChua | Đọc: một NhanVienKyThuat gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 NhanVienKyThuat. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietDichVu | Thoi đặc tại PhieuSuaChua; ChiTietDichVu là dòng thuộc toàn thể. |
| DichVu | 1 | association | 0..* | ChiTietDichVu | Đọc: một DichVu gắn 0..* ChiTietDichVu; một ChiTietDichVu gắn 1 DichVu. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietPhuTung | Thoi đặc tại PhieuSuaChua; ChiTietPhuTung là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhuTung | Đọc: một PhuTung gắn 0..* ChiTietPhuTung; một ChiTietPhuTung gắn 1 PhuTung. |


![ERD hợp nhất Đề 27](../HinhAnh/TheoDe/De27/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De27/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| LichHen | maLichHen | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Xe | bienSo | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| NhanVienKyThuat | maNhanVienKyThuat | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuSuaChua | maPhieuSuaChua | maKhachHang → KhachHang; bienSo → Xe; maNhanVienKyThuat → NhanVienKyThuat | Xem điều kiện nghiệp vụ của mẫu |
| DichVu | maDichVu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDichVu | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maDichVu → DichVu | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhuTung | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDatLichHen, FormTiepNhanSuaChua |
| controller | DatLichHenController, TiepNhanSuaChuaController |
| entity | KhachHang, LichHen, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de28"></a>

## Đề 28 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **29**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | G01a | [TraCuuDichVuPhuTung](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) |
| B | Nhân viên nhận thanh toán tại gara | G13b | [ThanhToanGara](../TheoNhom/G13ThanhToan/ThanhToanGara.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuDichVuPhuTung | TraCuuDichVuPhuTungController | DichVu, PhuTung |
| B | Nhân viên | FormThanhToanGara | ThanhToanGaraController | KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| DichVu | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | timTheoTen()<br>layChiTiet()<br>kiemTraHopLe() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | timTheoTen() |
| Xe | bienSo:String<br>hangXe:String<br>khachHang:KhachHang | kiemTraHopLe() |
| NhanVienKyThuat | maNhanVienKyThuat:String<br>hoTen:String<br>soDienThoai:String | layDanhSach() |
| PhieuSuaChua | maPhieuSuaChua:String<br>ngayNhan:LocalDateTime<br>ngayThanhToan:LocalDateTime<br>khachHang:KhachHang<br>xe:Xe<br>kyThuatVien:NhanVienKyThuat<br>trangThai:String<br>tongTien:BigDecimal<br>dsChiTietDichVu:List&lt;ChiTietDichVu&gt;<br>dsChiTietPhuTung:List&lt;ChiTietPhuTung&gt; | layChuaThanhToan()<br>layChiTiet()<br>themDichVu()<br>themPhuTung()<br>tinhTongTien()<br>xacNhanThanhToan() |
| ChiTietDichVu | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>dichVu:DichVu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| ChiTietPhuTung | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

Tra cứu dùng DichVu/PhuTung; hóa đơn lần sửa dùng cả hai loại chi tiết. Mẫu PhieuSuaChua chứa dữ liệu thanh toán, không tạo thêm bảng trùng hóa đơn.

**Lớp dùng chung:** DichVu, PhuTung.

**Luồng cụ thể A:** Khách hàng mở chức năng tìm dịch vụ/phụ tùng. → Khách hàng chọn loại danh mục cần xem và nhập từ khóa tên. → Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp. → Khách hàng chọn một kết quả. → Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó.

**Luồng cụ thể B:** Nhân viên mở menu thanh toán và tìm khách hàng theo tên. → Nếu có khách phù hợp, nhân viên chọn đúng khách; hệ thống lấy lần sửa chữa chưa thanh toán. → Hệ thống hiển thị chi tiết dịch vụ và phụ tùng đã dùng, số lượng, đơn giá và tổng tiền. → Nếu cần bổ sung, nhân viên thêm dịch vụ/phụ tùng thực tế đã dùng và hệ thống tính lại tổng tiền. → Nhân viên xác nhận hóa đơn. → Nếu các dòng hợp lệ và lần sửa chữa chưa thanh toán, hệ thống chốt hóa đơn, in chứng từ; nhân viên nhận thanh toán từ khách.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | Xe | Đọc: một KhachHang gắn 0..* Xe; một Xe gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | PhieuSuaChua | Đọc: một KhachHang gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 KhachHang. |
| Xe | 1 | association | 0..* | PhieuSuaChua | Đọc: một Xe gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 Xe. |
| NhanVienKyThuat | 1 | association | 0..* | PhieuSuaChua | Đọc: một NhanVienKyThuat gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 NhanVienKyThuat. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietDichVu | Thoi đặc tại PhieuSuaChua; ChiTietDichVu là dòng thuộc toàn thể. |
| DichVu | 1 | association | 0..* | ChiTietDichVu | Đọc: một DichVu gắn 0..* ChiTietDichVu; một ChiTietDichVu gắn 1 DichVu. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietPhuTung | Thoi đặc tại PhieuSuaChua; ChiTietPhuTung là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhuTung | Đọc: một PhuTung gắn 0..* ChiTietPhuTung; một ChiTietPhuTung gắn 1 PhuTung. |


![ERD hợp nhất Đề 28](../HinhAnh/TheoDe/De28/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De28/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| DichVu | maDichVu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Xe | bienSo | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| NhanVienKyThuat | maNhanVienKyThuat | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuSuaChua | maPhieuSuaChua | maKhachHang → KhachHang; bienSo → Xe; maNhanVienKyThuat → NhanVienKyThuat | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDichVu | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maDichVu → DichVu | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhuTung | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuDichVuPhuTung, FormThanhToanGara |
| controller | TraCuuDichVuPhuTungController, ThanhToanGaraController |
| entity | DichVu, PhuTung, KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, ChiTietDichVu, ChiTietPhuTung |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de29"></a>

## Đề 29 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **30**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đặt lịch hẹn trực tuyến | G09b | [DatLichHen](../TheoNhom/G09DatChoHenLich/DatLichHen.md) |
| B | Nhân viên thống kê dịch vụ/phụ tùng theo doanh thu | G16d | [DichVuPhuTungTheoDoanhThu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDatLichHen | DatLichHenController | KhachHang, LichHen |
| B | Nhân viên | FormDichVuPhuTungTheoDoanhThu | DichVuPhuTungTheoDoanhThuController | KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| LichHen | maLichHen:String<br>thoiDiem:LocalDateTime<br>khachHang:KhachHang<br>trangThai:String | kiemTraHopLe()<br>luu() |
| Xe | bienSo:String<br>hangXe:String<br>khachHang:KhachHang | kiemTraHopLe() |
| NhanVienKyThuat | maNhanVienKyThuat:String<br>hoTen:String<br>soDienThoai:String | layDanhSach() |
| PhieuSuaChua | maPhieuSuaChua:String<br>ngayNhan:LocalDateTime<br>ngayThanhToan:LocalDateTime<br>khachHang:KhachHang<br>xe:Xe<br>kyThuatVien:NhanVienKyThuat<br>trangThai:String<br>tongTien:BigDecimal<br>dsChiTietDichVu:List&lt;ChiTietDichVu&gt;<br>dsChiTietPhuTung:List&lt;ChiTietPhuTung&gt; | layChiTiet() |
| DichVu | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | thongKe()<br>layPhatSinh() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | thongKe()<br>layPhatSinh() |
| ChiTietDichVu | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>dichVu:DichVu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| ChiTietPhuTung | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

LichHen dùng KhachHang; thống kê doanh thu dùng PhieuSuaChua và chi tiết. Ngày hẹn không phải ngày ghi nhận doanh thu.

**Lớp dùng chung:** KhachHang.

**Luồng cụ thể A:** Khách hàng mở chức năng đặt lịch hẹn. → Khách hàng chọn ngày giờ. → Khách hàng nhập thông tin cá nhân và xác nhận. → Nếu thời điểm và thông tin cá nhân hợp lệ, hệ thống ghi nhận yêu cầu. → Hệ thống thông báo thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê dịch vụ/phụ tùng theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần dịch vụ/phụ tùng được dùng của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần sửa tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | LichHen | Đọc: một KhachHang gắn 0..* LichHen; một LichHen gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | Xe | Đọc: một KhachHang gắn 0..* Xe; một Xe gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | PhieuSuaChua | Đọc: một KhachHang gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 KhachHang. |
| Xe | 1 | association | 0..* | PhieuSuaChua | Đọc: một Xe gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 Xe. |
| NhanVienKyThuat | 1 | association | 0..* | PhieuSuaChua | Đọc: một NhanVienKyThuat gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 NhanVienKyThuat. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietDichVu | Thoi đặc tại PhieuSuaChua; ChiTietDichVu là dòng thuộc toàn thể. |
| DichVu | 1 | association | 0..* | ChiTietDichVu | Đọc: một DichVu gắn 0..* ChiTietDichVu; một ChiTietDichVu gắn 1 DichVu. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietPhuTung | Thoi đặc tại PhieuSuaChua; ChiTietPhuTung là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhuTung | Đọc: một PhuTung gắn 0..* ChiTietPhuTung; một ChiTietPhuTung gắn 1 PhuTung. |


![ERD hợp nhất Đề 29](../HinhAnh/TheoDe/De29/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De29/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| LichHen | maLichHen | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| Xe | bienSo | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| NhanVienKyThuat | maNhanVienKyThuat | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuSuaChua | maPhieuSuaChua | maKhachHang → KhachHang; bienSo → Xe; maNhanVienKyThuat → NhanVienKyThuat | Xem điều kiện nghiệp vụ của mẫu |
| DichVu | maDichVu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDichVu | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maDichVu → DichVu | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhuTung | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDatLichHen, FormDichVuPhuTungTheoDoanhThu |
| controller | DatLichHenController, DichVuPhuTungTheoDoanhThuController |
| entity | KhachHang, LichHen, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |
| dto | DongThongKe |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de30"></a>

## Đề 30 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **31**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | G01a | [TraCuuDichVuPhuTung](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md) |
| B | Nhân viên thống kê khách hàng theo doanh thu | G16e | [KhachHangGaraTheoDoanhThu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormTraCuuDichVuPhuTung | TraCuuDichVuPhuTungController | DichVu, PhuTung |
| B | Nhân viên | FormKhachHangGaraTheoDoanhThu | KhachHangGaraTheoDoanhThuController | KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, DichVu, PhuTung, ChiTietDichVu, ChiTietPhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| DichVu | maDichVu:String<br>tenDichVu:String<br>moTa:String<br>donGia:BigDecimal | timTheoTen()<br>layChiTiet()<br>kiemTraHopLe() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | timTheoTen()<br>layChiTiet() |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| Xe | bienSo:String<br>hangXe:String<br>khachHang:KhachHang | kiemTraHopLe() |
| NhanVienKyThuat | maNhanVienKyThuat:String<br>hoTen:String<br>soDienThoai:String | layDanhSach() |
| PhieuSuaChua | maPhieuSuaChua:String<br>ngayNhan:LocalDateTime<br>ngayThanhToan:LocalDateTime<br>khachHang:KhachHang<br>xe:Xe<br>kyThuatVien:NhanVienKyThuat<br>trangThai:String<br>tongTien:BigDecimal<br>dsChiTietDichVu:List&lt;ChiTietDichVu&gt;<br>dsChiTietPhuTung:List&lt;ChiTietPhuTung&gt; | layChiTiet() |
| ChiTietDichVu | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>dichVu:DichVu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| ChiTietPhuTung | maChiTiet:String<br>phieuSuaChua:PhieuSuaChua<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |


### Điều chỉnh mẫu đã được xác định

Hai danh mục DichVu/PhuTung dùng chung với dữ liệu lần sửa. Thống kê theo KhachHang cộng tổng lần sửa một lần, không nhân theo chi tiết.

**Lớp dùng chung:** DichVu, PhuTung.

**Luồng cụ thể A:** Khách hàng mở chức năng tìm dịch vụ/phụ tùng. → Khách hàng chọn loại danh mục cần xem và nhập từ khóa tên. → Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp. → Khách hàng chọn một kết quả. → Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê khách hàng gara theo doanh thu. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đến sửa xe của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn chi tiết tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | Xe | Đọc: một KhachHang gắn 0..* Xe; một Xe gắn 1 KhachHang. |
| KhachHang | 1 | association | 0..* | PhieuSuaChua | Đọc: một KhachHang gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 KhachHang. |
| Xe | 1 | association | 0..* | PhieuSuaChua | Đọc: một Xe gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 Xe. |
| NhanVienKyThuat | 1 | association | 0..* | PhieuSuaChua | Đọc: một NhanVienKyThuat gắn 0..* PhieuSuaChua; một PhieuSuaChua gắn 1 NhanVienKyThuat. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietDichVu | Thoi đặc tại PhieuSuaChua; ChiTietDichVu là dòng thuộc toàn thể. |
| DichVu | 1 | association | 0..* | ChiTietDichVu | Đọc: một DichVu gắn 0..* ChiTietDichVu; một ChiTietDichVu gắn 1 DichVu. |
| PhieuSuaChua | 1 | composition | 0..* | ChiTietPhuTung | Thoi đặc tại PhieuSuaChua; ChiTietPhuTung là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhuTung | Đọc: một PhuTung gắn 0..* ChiTietPhuTung; một ChiTietPhuTung gắn 1 PhuTung. |


![ERD hợp nhất Đề 30](../HinhAnh/TheoDe/De30/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De30/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| DichVu | maDichVu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| Xe | bienSo | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| NhanVienKyThuat | maNhanVienKyThuat | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuSuaChua | maPhieuSuaChua | maKhachHang → KhachHang; bienSo → Xe; maNhanVienKyThuat → NhanVienKyThuat | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietDichVu | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maDichVu → DichVu | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhuTung | maChiTiet | maPhieuSuaChua → PhieuSuaChua; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuDichVuPhuTung, FormKhachHangGaraTheoDoanhThu |
| controller | TraCuuDichVuPhuTungController, KhachHangGaraTheoDoanhThuController |
| entity | DichVu, PhuTung, KhachHang, Xe, NhanVienKyThuat, PhieuSuaChua, ChiTietDichVu, ChiTietPhuTung |
| dto | DongThongKe |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de31"></a>

## Đề 31 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **32**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Khách hàng đặt lịch hẹn trực tuyến | G09b | [DatLichHen](../TheoNhom/G09DatChoHenLich/DatLichHen.md) |
| B | Nhân viên thống kê nhà cung cấp theo lượng nhập | G16c | [NhaCungCapTheoLuongNhap](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Khách hàng | FormDatLichHen | DatLichHenController | KhachHang, LichHen |
| B | Quản lý | FormNhaCungCapTheoLuongNhap | NhaCungCapTheoLuongNhapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, PhuTung |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| KhachHang | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | kiemTraHopLe() |
| LichHen | maLichHen:String<br>thoiDiem:LocalDateTime<br>khachHang:KhachHang<br>trangThai:String | kiemTraHopLe()<br>luu() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | layChiTiet() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>phuTung:PhuTung<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| PhuTung | maPhuTung:String<br>tenPhuTung:String<br>donGia:BigDecimal<br>soLuongTon:int | layChiTiet() |


### Điều chỉnh mẫu đã được xác định

LichHen và thống kê nhập dùng hai mảng dữ liệu khác nhau. KhachHang khác NhaCungCap; không tự nối lịch hẹn vào phiếu nhập.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Khách hàng mở chức năng đặt lịch hẹn. → Khách hàng chọn ngày giờ. → Khách hàng nhập thông tin cá nhân và xác nhận. → Nếu thời điểm và thông tin cá nhân hợp lệ, hệ thống ghi nhận yêu cầu. → Hệ thống thông báo thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | LichHen | Đọc: một KhachHang gắn 0..* LichHen; một LichHen gắn 1 KhachHang. |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| PhuTung | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một PhuTung gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 PhuTung. |


![ERD hợp nhất Đề 31](../HinhAnh/TheoDe/De31/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De31/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| KhachHang | maKhachHang | — | Xem điều kiện nghiệp vụ của mẫu |
| LichHen | maLichHen | maKhachHang → KhachHang | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maPhuTung → PhuTung | Xem điều kiện nghiệp vụ của mẫu |
| PhuTung | maPhuTung | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDatLichHen, FormNhaCungCapTheoLuongNhap |
| controller | DatLichHenController, NhaCungCapTheoLuongNhapController |
| entity | KhachHang, LichHen, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, PhuTung |
| dto | DongThongKe |


Triển khai: GaraMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Khách hàng và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
