# Thư viện — phiếu áp dụng theo đề

<a id="dau"></a>

[Trang bắt đầu](../BatDau.md) · [Bảng nhận diện](../NhanDienDe.md)

Mở đúng phiếu đề để lấy tên cụ thể, nhánh cần chọn và ERD hợp nhất. File nhóm chứa kịch bản, sequence, thiết kế và Java đầy đủ; phiếu này chốt cách thay cho bối cảnh.

[Đề 1](#de01) · [Đề 2](#de02) · [Đề 3](#de03) · [Đề 4](#de04) · [Đề 5](#de05) · [Đề 6](#de06)

<a id="de01"></a>

## Đề 1 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **2**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc tìm thông tin tài liệu | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên cho bạn đọc mượn tài liệu | G11 | [ChoMuonTaiLieu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormTraCuuTaiLieu | TraCuuTaiLieuController | TaiLieu |
| B | Nhân viên thư viện | FormChoMuonTaiLieu | ChoMuonTaiLieuController | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | timTheoTen()<br>layChiTiet() |
| BanDoc | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | kiemTraHopLe() |
| TheBanDoc | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | timTheoMa() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuMuon | maPhieuMuon:String<br>ngayMuon:LocalDate<br>hanTra:LocalDate<br>theBanDoc:TheBanDoc<br>nhanVien:NhanVien<br>dsChiTietMuon:List&lt;ChiTietMuon&gt; | themDong()<br>luu() |
| ChiTietMuon | maChiTietMuon:String<br>phieuMuon:PhieuMuon<br>taiLieu:TaiLieu<br>soLuong:int<br>soLuongDaTra:int | kiemTraCoTheMuon() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** TaiLieu.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở chức năng cho mượn. → Nhân viên quét/tìm mã thẻ; nếu thẻ hợp lệ, hệ thống hiện thông tin bạn đọc. → Lặp cho mỗi tài liệu: nhân viên quét/tìm mã tài liệu; nếu có tài liệu và còn cho mượn được, hệ thống thêm vào phiếu nháp. → Nhân viên xác nhận sau khi chọn đủ tài liệu. → Nếu phiếu có ít nhất một tài liệu và các điều kiện mượn hợp lệ, hệ thống lưu phiếu và chi tiết, ghi nhận số lượng mượn. → Hệ thống in phiếu mượn; nhân viên giao phiếu cho bạn đọc.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| TheBanDoc | 1 | association | 0..* | PhieuMuon | Đọc: một TheBanDoc gắn 0..* PhieuMuon; một PhieuMuon gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuMuon | Đọc: một NhanVien gắn 0..* PhieuMuon; một PhieuMuon gắn 1 NhanVien. |
| PhieuMuon | 1 | composition | 1..* | ChiTietMuon | Thoi đặc tại PhieuMuon; ChiTietMuon là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietMuon | Đọc: một TaiLieu gắn 0..* ChiTietMuon; một ChiTietMuon gắn 1 TaiLieu. |


![ERD hợp nhất Đề 1](../HinhAnh/TheoDe/De01/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De01/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |
| BanDoc | maBanDoc | — | Xem điều kiện nghiệp vụ của mẫu |
| TheBanDoc | maThe | maBanDoc → BanDoc | UNIQUE(maBanDoc) |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuMuon | maPhieuMuon | maThe → TheBanDoc; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietMuon | maChiTietMuon | maPhieuMuon → PhieuMuon; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuTaiLieu, FormChoMuonTaiLieu |
| controller | TraCuuTaiLieuController, ChoMuonTaiLieuController |
| entity | TaiLieu, BanDoc, TheBanDoc, NhanVien, PhieuMuon, ChiTietMuon |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Nhân viên thư viện.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de02"></a>

## Đề 2 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **3**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc đăng ký làm thẻ bạn đọc | G02a | [DangKyTheBanDoc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md) |
| B | Nhân viên nhận trả tài liệu | G12 | [NhanTraTaiLieu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormDangKyTheBanDoc | DangKyTheBanDocController | BanDoc, TheBanDoc |
| B | Nhân viên thư viện | FormNhanTraTaiLieu | NhanTraTaiLieuController | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon, PhieuTra, ChiTietTra |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| BanDoc | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | kiemTraHopLe()<br>them() |
| TheBanDoc | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | them()<br>kiemTraHieuLuc() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | layChiTiet() |
| PhieuMuon | maPhieuMuon:String<br>ngayMuon:LocalDate<br>hanTra:LocalDate<br>theBanDoc:TheBanDoc<br>nhanVien:NhanVien<br>dsChiTietMuon:List&lt;ChiTietMuon&gt; | layChiTiet() |
| ChiTietMuon | maChiTietMuon:String<br>phieuMuon:PhieuMuon<br>taiLieu:TaiLieu<br>soLuong:int<br>soLuongDaTra:int | layDangMuon() |
| PhieuTra | maPhieuTra:String<br>ngayTra:LocalDate<br>nhanVien:NhanVien<br>theBanDoc:TheBanDoc<br>tongPhat:BigDecimal<br>dsChiTietTra:List&lt;ChiTietTra&gt; | tinhTongPhat()<br>luu() |
| ChiTietTra | maChiTietTra:String<br>phieuTra:PhieuTra<br>chiTietMuon:ChiTietMuon<br>soLuongTra:int<br>tienPhat:BigDecimal<br>lyDoPhat:String | kiemTraSoLuongTra()<br>tinhTienPhat() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** BanDoc, TheBanDoc.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân và thông tin thẻ theo biểu mẫu. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ và thẻ trong cùng thao tác đăng ký. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Nhân viên mở nhận trả; quét hoặc tìm mã thẻ. → Nếu có các tài liệu đang mượn của bạn đọc, hệ thống hiển thị danh sách. → Nhân viên chọn đúng các tài liệu và số lượng khách đem trả. → Nếu có hỏng hóc/trả chậm, nhân viên ghi nhận tiền phạt và lý do; hệ thống tổng hợp phiếu trả. → Nhân viên xem phiếu và xác nhận. → Nếu số lượng trả không vượt số còn mượn và dữ liệu hợp lệ, hệ thống lưu phiếu/chi tiết trả, cập nhật phần đã trả. → Hệ thống in phiếu trả; nhân viên giao phiếu và nhận tiền phạt nếu có.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| TheBanDoc | 1 | association | 0..* | PhieuMuon | Đọc: một TheBanDoc gắn 0..* PhieuMuon; một PhieuMuon gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuMuon | Đọc: một NhanVien gắn 0..* PhieuMuon; một PhieuMuon gắn 1 NhanVien. |
| PhieuMuon | 1 | composition | 1..* | ChiTietMuon | Thoi đặc tại PhieuMuon; ChiTietMuon là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietMuon | Đọc: một TaiLieu gắn 0..* ChiTietMuon; một ChiTietMuon gắn 1 TaiLieu. |
| TheBanDoc | 1 | association | 0..* | PhieuTra | Đọc: một TheBanDoc gắn 0..* PhieuTra; một PhieuTra gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuTra | Đọc: một NhanVien gắn 0..* PhieuTra; một PhieuTra gắn 1 NhanVien. |
| PhieuTra | 1 | composition | 1..* | ChiTietTra | Thoi đặc tại PhieuTra; ChiTietTra là dòng thuộc toàn thể. |
| ChiTietMuon | 1 | association | 0..* | ChiTietTra | Đọc: một ChiTietMuon gắn 0..* ChiTietTra; một ChiTietTra gắn 1 ChiTietMuon. |


![ERD hợp nhất Đề 2](../HinhAnh/TheoDe/De02/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De02/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| BanDoc | maBanDoc | — | Xem điều kiện nghiệp vụ của mẫu |
| TheBanDoc | maThe | maBanDoc → BanDoc | UNIQUE(maBanDoc) |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuMuon | maPhieuMuon | maThe → TheBanDoc; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietMuon | maChiTietMuon | maPhieuMuon → PhieuMuon; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |
| PhieuTra | maPhieuTra | maNhanVien → NhanVien; maThe → TheBanDoc | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietTra | maChiTietTra | maPhieuTra → PhieuTra; maChiTietMuon → ChiTietMuon | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyTheBanDoc, FormNhanTraTaiLieu |
| controller | DangKyTheBanDocController, NhanTraTaiLieuController |
| entity | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon, PhieuTra, ChiTietTra |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Nhân viên thư viện.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de03"></a>

## Đề 3 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **4**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc tìm thông tin tài liệu | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Nhân viên nhập tài liệu từ nhà cung cấp | G05 | [NhapTuNhaCungCap](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormTraCuuTaiLieu | TraCuuTaiLieuController | TaiLieu |
| B | Nhân viên | FormNhapTuNhaCungCap | NhapTuNhaCungCapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, TaiLieu |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | timTheoTen()<br>layChiTiet()<br>timTheoMa()<br>them() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | timTheoTen()<br>them() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | themDong()<br>tinhTongTien()<br>luu() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>taiLieu:TaiLieu<br>soLuong:int<br>donGia:BigDecimal | kiemTraHopLe() |


### Điều chỉnh mẫu đã được xác định

Hai use case cùng TaiLieu. ERD hợp nhất chỉ có một bảng TaiLieu; không thêm BanDoc chỉ vì có actor bạn đọc nếu chức năng tra cứu không dùng hồ sơ bạn đọc.

**Lớp dùng chung:** TaiLieu.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Nhân viên mở chức năng nhập tài liệu. → Nhân viên tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại. → Lặp cho từng tài liệu: quét/tìm theo mã, chọn tài liệu; nếu chưa có, thêm tài liệu rồi chọn lại. → Nhân viên nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ tài liệu. → Nhân viên gửi xác nhận phiếu nhập. → Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận. → Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một TaiLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 TaiLieu. |


![ERD hợp nhất Đề 3](../HinhAnh/TheoDe/De03/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De03/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuTaiLieu, FormNhapTuNhaCungCap |
| controller | TraCuuTaiLieuController, NhapTuNhaCungCapController |
| entity | TaiLieu, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Nhân viên.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de04"></a>

## Đề 4 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **5**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc đăng ký làm thẻ bạn đọc | G02a | [DangKyTheBanDoc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md) |
| B | Quản lý thống kê tài liệu theo số lần mượn | G16a | [TaiLieuTheoLuotMuon](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormDangKyTheBanDoc | DangKyTheBanDocController | BanDoc, TheBanDoc |
| B | Quản lý | FormTaiLieuTheoLuotMuon | TaiLieuTheoLuotMuonController | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| BanDoc | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | kiemTraHopLe()<br>them() |
| TheBanDoc | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | them()<br>kiemTraHieuLuc() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | thongKe()<br>layPhatSinh() |
| PhieuMuon | maPhieuMuon:String<br>ngayMuon:LocalDate<br>hanTra:LocalDate<br>theBanDoc:TheBanDoc<br>nhanVien:NhanVien<br>dsChiTietMuon:List&lt;ChiTietMuon&gt; | layChiTiet() |
| ChiTietMuon | maChiTietMuon:String<br>phieuMuon:PhieuMuon<br>taiLieu:TaiLieu<br>soLuong:int<br>soLuongDaTra:int | kiemTraCoTheMuon() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** BanDoc, TheBanDoc.

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân và thông tin thẻ theo biểu mẫu. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ và thẻ trong cùng thao tác đăng ký. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê tài liệu theo số lần mượn. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần tài liệu được mượn của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| TheBanDoc | 1 | association | 0..* | PhieuMuon | Đọc: một TheBanDoc gắn 0..* PhieuMuon; một PhieuMuon gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuMuon | Đọc: một NhanVien gắn 0..* PhieuMuon; một PhieuMuon gắn 1 NhanVien. |
| PhieuMuon | 1 | composition | 1..* | ChiTietMuon | Thoi đặc tại PhieuMuon; ChiTietMuon là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietMuon | Đọc: một TaiLieu gắn 0..* ChiTietMuon; một ChiTietMuon gắn 1 TaiLieu. |


![ERD hợp nhất Đề 4](../HinhAnh/TheoDe/De04/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De04/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| BanDoc | maBanDoc | — | Xem điều kiện nghiệp vụ của mẫu |
| TheBanDoc | maThe | maBanDoc → BanDoc | UNIQUE(maBanDoc) |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuMuon | maPhieuMuon | maThe → TheBanDoc; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietMuon | maChiTietMuon | maPhieuMuon → PhieuMuon; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyTheBanDoc, FormTaiLieuTheoLuotMuon |
| controller | DangKyTheBanDocController, TaiLieuTheoLuotMuonController |
| entity | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon |
| dto | DongThongKe |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de05"></a>

## Đề 5 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **6**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc tìm thông tin tài liệu | G01a | [TraCuuDanhMuc](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md) |
| B | Quản lý thống kê độc giả theo số lần mượn | G16b | [BanDocTheoLuotMuon](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormTraCuuTaiLieu | TraCuuTaiLieuController | TaiLieu |
| B | Quản lý | FormBanDocTheoLuotMuon | BanDocTheoLuotMuonController | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | timTheoTen()<br>layChiTiet() |
| BanDoc | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | thongKe()<br>layPhatSinh() |
| TheBanDoc | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | kiemTraHieuLuc() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuMuon | maPhieuMuon:String<br>ngayMuon:LocalDate<br>hanTra:LocalDate<br>theBanDoc:TheBanDoc<br>nhanVien:NhanVien<br>dsChiTietMuon:List&lt;ChiTietMuon&gt; | layChiTiet() |
| ChiTietMuon | maChiTietMuon:String<br>phieuMuon:PhieuMuon<br>taiLieu:TaiLieu<br>soLuong:int<br>soLuongDaTra:int | kiemTraCoTheMuon() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** TaiLieu.

**Luồng cụ thể A:** Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa. → Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm. → Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả. → Tác nhân chọn một đối tượng trong danh sách. → Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê độc giả theo số lần mượn. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần độc giả mượn của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| TheBanDoc | 1 | association | 0..* | PhieuMuon | Đọc: một TheBanDoc gắn 0..* PhieuMuon; một PhieuMuon gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuMuon | Đọc: một NhanVien gắn 0..* PhieuMuon; một PhieuMuon gắn 1 NhanVien. |
| PhieuMuon | 1 | composition | 1..* | ChiTietMuon | Thoi đặc tại PhieuMuon; ChiTietMuon là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietMuon | Đọc: một TaiLieu gắn 0..* ChiTietMuon; một ChiTietMuon gắn 1 TaiLieu. |


![ERD hợp nhất Đề 5](../HinhAnh/TheoDe/De05/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De05/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |
| BanDoc | maBanDoc | — | Xem điều kiện nghiệp vụ của mẫu |
| TheBanDoc | maThe | maBanDoc → BanDoc | UNIQUE(maBanDoc) |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuMuon | maPhieuMuon | maThe → TheBanDoc; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietMuon | maChiTietMuon | maPhieuMuon → PhieuMuon; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormTraCuuTaiLieu, FormBanDocTheoLuotMuon |
| controller | TraCuuTaiLieuController, BanDocTheoLuotMuonController |
| entity | TaiLieu, BanDoc, TheBanDoc, NhanVien, PhieuMuon, ChiTietMuon |
| dto | DongThongKe |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)

<a id="de06"></a>

## Đề 6 — phiếu áp dụng

Nguồn: ngân hàng đề, trang PDF **7**. A/B chỉ hai chức năng của câu 1a.

| Vị trí | Chức năng trong đề | Nhóm/nhánh đã chọn | Mẫu đầy đủ |
| --- | --- | --- | --- |
| A | Bạn đọc đăng ký làm thẻ bạn đọc | G02a | [DangKyTheBanDoc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md) |
| B | Quản lý thống kê nhà cung cấp theo số lượng nhập | G16c | [NhaCungCapTheoLuongNhap](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md) |


### Tên đã chọn và dữ liệu cần điền

Bảng dưới là bộ tên cụ thể của đề. Những mã/tên/ngày được bổ sung để mô hình có định danh là lựa chọn thiết kế tối thiểu; không phải danh sách thuộc tính nguyên văn của đề.

| UC | Actor | View | Controller | Các lớp thực thể |
| --- | --- | --- | --- | --- |
| A | Bạn đọc | FormDangKyTheBanDoc | DangKyTheBanDocController | BanDoc, TheBanDoc |
| B | Quản lý | FormNhaCungCapTheoLuongNhap | NhaCungCapTheoLuongNhapController | NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, TaiLieu |


| Lớp dùng trong đề | Thuộc tính đã chọn — tên:kiểu | Phương thức phân tích — bỏ kiểu/tham số ở câu 2 |
| --- | --- | --- |
| BanDoc | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | kiemTraHopLe()<br>them() |
| TheBanDoc | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | them() |
| NhaCungCap | maNhaCungCap:String<br>tenNhaCungCap:String<br>soDienThoai:String<br>diaChi:String | thongKe()<br>layPhatSinh() |
| NhanVien | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen() |
| PhieuNhap | maPhieuNhap:String<br>ngayNhap:LocalDateTime<br>nhaCungCap:NhaCungCap<br>nhanVien:NhanVien<br>tongTien:BigDecimal<br>dsChiTietPhieuNhap:List&lt;ChiTietPhieuNhap&gt; | layChiTiet() |
| ChiTietPhieuNhap | maChiTiet:String<br>phieuNhap:PhieuNhap<br>taiLieu:TaiLieu<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien() |
| TaiLieu | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | layChiTiet() |


### Điều chỉnh mẫu đã được xác định

Dùng đúng hai nhánh đã chỉ ở bảng. Giữ các trường và quan hệ theo bộ tên cụ thể dưới đây; không thêm các chức năng khác của toàn hệ thống.

**Lớp dùng chung:** Không có lớp thực thể dùng chung bắt buộc trong hai phạm vi mẫu..

**Luồng cụ thể A:** Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu. → Tác nhân nhập thông tin cá nhân và thông tin thẻ theo biểu mẫu. → Tác nhân gửi yêu cầu đăng ký. → Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ và thẻ trong cùng thao tác đăng ký. → Hệ thống thông báo đăng ký thành công.

**Luồng cụ thể B:** Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập. → Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê. → Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách. → Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn. → Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng.

### ERD hợp nhất để dựa vào vẽ

| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| NhaCungCap | 1 | association | 0..* | PhieuNhap | Đọc: một NhaCungCap gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhaCungCap. |
| NhanVien | 1 | association | 0..* | PhieuNhap | Đọc: một NhanVien gắn 0..* PhieuNhap; một PhieuNhap gắn 1 NhanVien. |
| PhieuNhap | 1 | composition | 1..* | ChiTietPhieuNhap | Thoi đặc tại PhieuNhap; ChiTietPhieuNhap là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietPhieuNhap | Đọc: một TaiLieu gắn 0..* ChiTietPhieuNhap; một ChiTietPhieuNhap gắn 1 TaiLieu. |


![ERD hợp nhất Đề 6](../HinhAnh/TheoDe/De06/ERD.png)

[Mở ảnh PNG](../HinhAnh/TheoDe/De06/ERD.png). Không nhân đôi lớp dùng chung; không nối hai mảng dữ liệu độc lập bằng FK không có nghĩa.

| Bảng | PK | FK → bảng | Ràng buộc bổ sung |
| --- | --- | --- | --- |
| BanDoc | maBanDoc | — | Xem điều kiện nghiệp vụ của mẫu |
| TheBanDoc | maThe | maBanDoc → BanDoc | UNIQUE(maBanDoc) |
| NhaCungCap | maNhaCungCap | — | Xem điều kiện nghiệp vụ của mẫu |
| NhanVien | maNhanVien | — | Xem điều kiện nghiệp vụ của mẫu |
| PhieuNhap | maPhieuNhap | maNhaCungCap → NhaCungCap; maNhanVien → NhanVien | Xem điều kiện nghiệp vụ của mẫu |
| ChiTietPhieuNhap | maChiTiet | maPhieuNhap → PhieuNhap; maTaiLieu → TaiLieu | Xem điều kiện nghiệp vụ của mẫu |
| TaiLieu | maTaiLieu | — | Xem điều kiện nghiệp vụ của mẫu |


### Ghép câu 4b, 5a và dùng câu 5b

Java: lấy các lớp ở hai mẫu, lớp trùng viết một lần và hợp phương thức. Các thuộc tính thực thể lấy theo bảng tên cụ thể ở phiếu này.

| Package | Nội dung toàn đề |
| --- | --- |
| view | FormDangKyTheBanDoc, FormNhaCungCapTheoLuongNhap |
| controller | DangKyTheBanDocController, NhaCungCapTheoLuongNhapController |
| entity | BanDoc, TheBanDoc, NhaCungCap, NhanVien, PhieuNhap, ChiTietPhieuNhap, TaiLieu |
| dto | DongThongKe |


Triển khai: LibMan dùng [mẫu J2EE ba tầng](../TheoCau/Cau5bTrienKhai.md), nhóm người dùng là Bạn đọc và Quản lý.

[Về đầu tài liệu](#dau) · [Tra đề khác](../NhanDienDe.md)
