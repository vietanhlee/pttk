# Câu 1b — Bảng kịch bản và mẫu theo mọi nhóm

[Trang bắt đầu](../BatDau.md)

**Yêu cầu:** hai kịch bản cho hai use case. Chỉ sáu trường theo lời thầy. Mỗi bước cần rõ ai thao tác, hệ thống trả gì và khi nào đi tiếp.

## Bảng trống và cách điền

| Trường | Chỗ điền | Cách chọn |
| --- | --- | --- |
| Tên use case | [TenUseCase] | Động từ + đối tượng, trùng ellipse chính. |
| Tác nhân chính | [TacNhan] | Người trực tiếp thao tác; không chọn CSDL/Form. |
| Tiền điều kiện | [DieuKienTruoc] | Trạng thái đã có trước khi bắt đầu; đăng ký không cần đã có thẻ đang xin tạo. |
| Hậu điều kiện | [KetQuaSau] | Kết quả sau thành công: hiển thị/lưu/đổi trạng thái đúng mục tiêu. |
| Luồng cơ bản | 1. ...<br>2. ... | Viết đủ các thao tác đề nêu. Khi có nhánh lỗi, bước đúng cũng dùng Nếu ... thì ... . |
| Luồng ngoại lệ | [SoBuoc]a. Nếu ... | Gắn bước phát sinh; hệ thống xử lý gì; quay lại bước nào hoặc kết thúc. |


## Quy tắc viết nhanh

- Không bắt actor ở bước lẻ, hệ thống ở bước chẵn: một bước có thể gồm thao tác và phản hồi liền nhau.
- Không ghi đăng nhập thành luồng đầu bắt buộc của mọi mẫu; thường đặt tiền điều kiện theo hệ thống.
- Không dùng lỗi CSDL làm ngoại lệ duy nhất nếu nghiệp vụ có hết ghế, trùng lịch, số lượng sai hoặc thẻ không hợp lệ.
- Vòng lặp ghi rõ từ bước nào đến bước nào hoặc mô tả đoạn lặp ngay trong bước.
- Các mẫu dưới đã viết đủ luồng; thay tên bằng phiếu đề. Chi tiết giả thiết/nhánh dữ liệu xem đúng file nhóm.


## Chọn mẫu

- [G01: Tra cứu tài liệu](#tracuudanhmuc)
- [G01: Tra cứu dịch vụ/phụ tùng](#tracuudichvuphutung)
- [G01: Theo dõi hóa đơn/đơn đang đặt](#theodoihoadon)
- [G02: Đăng ký thẻ bạn đọc](#dangkythebandoc)
- [G02: Đăng ký thành viên](#dangkythanhvien)
- [G03: Thêm thông tin phim](#themdanhmuc)
- [G04: Sửa thông tin món ăn](#suadanhmuc)
- [G05: Nhập tài liệu từ nhà cung cấp](#nhaptunhacungcap)
- [G06: Đặt hàng qua giỏ hàng](#dathangquagio)
- [G06: Đặt món theo bàn đã đặt](#datmontheoban)
- [G07: Duyệt đơn và xuất/giao hàng](#duyetdongiaohang)
- [G08: Mua vé trực tuyến](#muavetructuyen)
- [G08: Bán vé tại quầy](#banvetaiquay)
- [G09: Đặt bàn trực tuyến](#datbantructuyen)
- [G09: Đặt lịch hẹn gara](#datlichhen)
- [G10: Lập lịch chiếu](#laplichchieu)
- [G11: Cho bạn đọc mượn tài liệu](#chomuontailieu)
- [G12: Nhận trả tài liệu](#nhantratailieu)
- [G13: Thanh toán tại nhà hàng](#thanhtoannhahang)
- [G13: Thanh toán tại gara](#thanhtoangara)
- [G14: Tạo menu combo](#taocombo)
- [G15: Nhận xe vào sửa và phân công kỹ thuật](#tiepnhansuachua)
- [G16: Thống kê tài liệu theo số lần mượn](#tailieutheoluotmuon)
- [G16: Thống kê độc giả theo số lần mượn](#bandoctheoluotmuon)
- [G16: Thống kê nhà cung cấp theo lượng nhập](#nhacungcaptheoluongnhap)
- [G16: Thống kê mặt hàng theo doanh thu](#mathangtheodoanhthu)
- [G16: Thống kê phim theo doanh thu](#phimtheodoanhthu)
- [G16: Thống kê món ăn theo doanh thu](#monantheodoanhthu)
- [G16: Thống kê dịch vụ/phụ tùng theo doanh thu](#dichvuphutungtheodoanhthu)
- [G16: Thống kê khách hàng theo doanh thu](#khachhangtheodoanhthu)
- [G16: Thống kê khách hàng rạp phim theo doanh thu](#khachhangrapphimtheodoanhthu)
- [G16: Thống kê khách hàng nhà hàng theo doanh thu](#khachhangnhahangtheodoanhthu)
- [G16: Thống kê khách hàng gara theo doanh thu](#khachhanggaratheodoanhthu)
- [G16: Thống kê khách hàng mua hàng theo doanh thu](#khachhangshoptheodoanhthu)

<a id="tracuudanhmuc"></a>

## G01 — Tra cứu tài liệu

Áp dụng: 1A, 3A, 5A, 9A, 11A, 15A, 17A, 20A, 21A, 22A, 23A, 24A, 25A, 34A, 36A. [Mẫu đủ các câu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Danh mục đã tồn tại; có phiên truy cập phù hợp. Nếu hệ thống yêu cầu đăng nhập thì actor đã đăng nhập. |
| Hậu điều kiện | Thông tin chi tiết đối tượng được hiển thị; dữ liệu nghiệp vụ không bị thay đổi. |
| Luồng cơ bản | 1. Tác nhân mở chức năng tra cứu; hệ thống hiển thị ô nhập từ khóa.<br>2. Tác nhân nhập từ khóa tên và yêu cầu tìm kiếm.<br>3. Nếu có đối tượng có tên chứa từ khóa, hệ thống hiển thị danh sách kết quả.<br>4. Tác nhân chọn một đối tượng trong danh sách.<br>5. Nếu đối tượng còn tồn tại và được phép xem, hệ thống hiển thị đầy đủ thông tin chi tiết. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, hệ thống thông báo không tìm thấy; tác nhân nhập lại từ khóa tại bước 2 hoặc kết thúc.<br>5a2. Nếu đối tượng không còn tồn tại/không được phép xem, hệ thống thông báo và trở lại danh sách tại bước 3. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | TaiLieu | Tài liệu → TaiLieu; mặt hàng → MatHang; phim → Phim; món → MonAn. Chọn bảng thuộc tính trong phiếu đề. |
| TacNhan | Bạn đọc | Bạn đọc ở thư viện; khách hàng ở các đề danh mục còn lại. |
| TieuChi | Tên chứa từ khóa | Không tự thêm tìm theo giá, nhiều bộ lọc hoặc phân trang. |


<a id="tracuudichvuphutung"></a>

## G01 — Tra cứu dịch vụ/phụ tùng

Áp dụng: 26A, 28A, 30A. [Mẫu đủ các câu](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Danh mục dịch vụ và phụ tùng có sẵn; phiên truy cập hợp lệ theo hệ thống. |
| Hậu điều kiện | Hiển thị chi tiết dịch vụ hoặc phụ tùng đã chọn; không tạo lần sửa chữa. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng tìm dịch vụ/phụ tùng.<br>2. [TacNhan] chọn loại danh mục cần xem và nhập từ khóa tên.<br>3. Nếu có kết quả trong loại đã chọn, hệ thống hiển thị danh sách phù hợp.<br>4. [TacNhan] chọn một kết quả.<br>5. Nếu đối tượng còn tồn tại, hệ thống hiển thị thông tin chi tiết và giá của đối tượng đó. |
| Luồng ngoại lệ | 3a1. Nếu không có kết quả, thông báo và quay lại bước 2.<br>5a2. Nếu đối tượng không còn tồn tại, thông báo và trở lại bước 3. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Khách hàng | Đề 26, 28, 30. |
| DoiTuong | DichVu và PhuTung | Hai danh mục khác nhau; không thêm quan hệ giữa chúng chỉ để nối hình. |


<a id="theodoihoadon"></a>

## G01 — Theo dõi hóa đơn/đơn đang đặt

Áp dụng: 37A. [Mẫu đủ các câu](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã được xác định bằng phiên đăng nhập; có quyền xem đơn của mình. |
| Hậu điều kiện | Hiển thị đúng chi tiết và trạng thái hiện tại của hóa đơn/đơn được chọn; không đổi trạng thái. |
| Luồng cơ bản | 1. [TacNhan] mở menu theo dõi hóa đơn.<br>2. Nếu có đơn đang đặt của khách hàng hiện tại, hệ thống hiển thị danh sách đó.<br>3. [TacNhan] chọn một hóa đơn/đơn trong danh sách.<br>4. Nếu đơn tồn tại và thuộc khách hàng hiện tại, hệ thống hiển thị các dòng hàng, tổng tiền và trạng thái hiện tại. |
| Luồng ngoại lệ | 2a1. Nếu không có đơn đang đặt, hệ thống thông báo danh sách trống và kết thúc.<br>4a2. Nếu đơn không thuộc khách hàng hoặc không còn hợp lệ, hệ thống từ chối hiển thị và quay lại bước 2. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Khách hàng | Lấy mã khách từ phiên; không tin mã khách tùy ý nhập từ giao diện. |
| ChungTu | DonHang | Mẫu thống nhất DonHang cho đơn/hóa đơn đang đặt. Nếu dùng HoaDon, đổi nhất quán cả chi tiết và khóa ngoại. |


<a id="dangkythebandoc"></a>

## G02 — Đăng ký thẻ bạn đọc

Áp dụng: 2A, 4A, 6A. [Mẫu đủ các câu](../TheoNhom/G02DangKy/DangKyTheBanDoc.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Người đăng ký truy cập được chức năng; chưa có hồ sơ/thẻ trùng với thông tin định danh được sử dụng. |
| Hậu điều kiện | Hồ sơ bạn đọc và thẻ được tạo nhất quán. |
| Luồng cơ bản | 1. Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu.<br>2. Tác nhân nhập thông tin cá nhân và thông tin thẻ theo biểu mẫu.<br>3. Tác nhân gửi yêu cầu đăng ký.<br>4. Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ và thẻ trong cùng thao tác đăng ký.<br>5. Hệ thống thông báo đăng ký thành công. |
| Luồng ngoại lệ | 4a1. Nếu thiếu/sai thông tin hoặc trùng định danh, hệ thống chỉ rõ lỗi và quay lại bước 2; không tạo hồ sơ mới.<br>4a2. Nếu lưu thất bại, hệ thống thông báo chưa đăng ký thành công; không để hồ sơ/thẻ được tạo dở dang. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Bạn đọc | Không đặt điều kiện phải có chính thẻ/tài khoản đang xin tạo. |
| HoSo | BanDoc | Hồ sơ thành viên không tự động đồng nghĩa với tài khoản đăng nhập. |


<a id="dangkythanhvien"></a>

## G02 — Đăng ký thành viên

Áp dụng: 7A, 10A, 12A, 14A, 16A, 32A, 35A. [Mẫu đủ các câu](../TheoNhom/G02DangKy/DangKyThanhVien.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Người đăng ký truy cập được chức năng; chưa có hồ sơ/thẻ trùng với thông tin định danh được sử dụng. |
| Hậu điều kiện | Hồ sơ khách hàng/thành viên được lưu thành công. |
| Luồng cơ bản | 1. Tác nhân mở chức năng đăng ký; hệ thống hiển thị biểu mẫu.<br>2. Tác nhân nhập thông tin cá nhân.<br>3. Tác nhân gửi yêu cầu đăng ký.<br>4. Nếu thông tin đầy đủ, hợp lệ và không trùng định danh, hệ thống lưu hồ sơ.<br>5. Hệ thống thông báo đăng ký thành công. |
| Luồng ngoại lệ | 4a1. Nếu thiếu/sai thông tin hoặc trùng định danh, hệ thống chỉ rõ lỗi và quay lại bước 2; không tạo hồ sơ mới.<br>4a2. Nếu lưu thất bại, hệ thống thông báo chưa đăng ký thành công; không để hồ sơ/thẻ được tạo dở dang. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Khách hàng | Không đặt điều kiện phải có chính thẻ/tài khoản đang xin tạo. |
| HoSo | KhachHang | Hồ sơ thành viên không tự động đồng nghĩa với tài khoản đăng nhập. |


<a id="themdanhmuc"></a>

## G03 — Thêm thông tin phim

Áp dụng: 13A, 18A, 33A. [Mẫu đủ các câu](../TheoNhom/G03ThemMoi/ThemDanhMuc.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập, có quyền quản lý danh mục; danh mục sẵn sàng tiếp nhận đối tượng mới. |
| Hậu điều kiện | Đối tượng mới được lưu; hệ thống báo thành công. |
| Luồng cơ bản | 1. [TacNhan] mở quản lý danh mục và chọn thêm mới.<br>2. Hệ thống hiển thị biểu mẫu; nhân viên nhập thông tin đối tượng.<br>3. [TacNhan] xác nhận thêm mới.<br>4. Nếu dữ liệu đầy đủ, hợp lệ và không trùng mã, hệ thống tạo và lưu đối tượng mới.<br>5. Hệ thống thông báo thêm thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin thiếu/sai hoặc mã trùng, thông báo lỗi và trở lại bước 2; chưa lưu bản ghi mới. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | Phim | Phim, MonAn, MatHang theo phiếu đề; thuộc tính cũng phải chọn đúng loại đối tượng. |
| TacNhan | Nhân viên | Không thay bằng khách hàng chỉ vì đối tượng được khách tìm kiếm ở chức năng khác. |


<a id="suadanhmuc"></a>

## G04 — Sửa thông tin món ăn

Áp dụng: 8A, 19A. [Mẫu đủ các câu](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập, có quyền quản lý danh mục; đối tượng cần sửa đã tồn tại. |
| Hậu điều kiện | Thông tin bản ghi đã chọn được cập nhật; không tạo bản ghi mới. |
| Luồng cơ bản | 1. [TacNhan] mở quản lý danh mục và chọn sửa thông tin.<br>2. [TacNhan] nhập tên để tìm đối tượng cần sửa.<br>3. Nếu có kết quả, hệ thống hiển thị danh sách; nhân viên chọn đúng đối tượng.<br>4. Hệ thống hiển thị thông tin hiện có; nhân viên sửa các trường và gửi yêu cầu.<br>5. Nếu dữ liệu mới hợp lệ và bản ghi còn tồn tại, hệ thống cập nhật đúng bản ghi đã chọn, giữ nguyên mã định danh.<br>6. Hệ thống thông báo sửa thành công. |
| Luồng ngoại lệ | 3a1. Nếu không tìm thấy, thông báo và nhập lại từ khóa ở bước 2.<br>5a2. Nếu dữ liệu sửa không hợp lệ/bản ghi không còn tồn tại, thông báo và trở lại bước 4. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | MonAn | Phim, MonAn, MatHang theo phiếu đề; thuộc tính cũng phải chọn đúng loại đối tượng. |
| TacNhan | Nhân viên | Không thay bằng khách hàng chỉ vì đối tượng được khách tìm kiếm ở chức năng khác. |


<a id="nhaptunhacungcap"></a>

## G05 — Nhập tài liệu từ nhà cung cấp

Áp dụng: 3B, 7B, 21B, 26B, 32B. [Mẫu đủ các câu](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập và có quyền nhập; nhà cung cấp/danh mục có thể được thêm nếu chưa có. |
| Hậu điều kiện | Phiếu nhập và các dòng nhập được lưu nhất quán; số lượng nhận được ghi nhận; in chứng từ và thanh toán theo nhánh của đề. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng nhập [DoiTuong].<br>2. [TacNhan] tìm và chọn nhà cung cấp theo tên; nếu chưa có, thực hiện thêm nhà cung cấp rồi chọn lại.<br>3. Lặp cho từng [DoiTuong]: quét/tìm theo mã, chọn [DoiTuong]; nếu chưa có, thêm [DoiTuong] rồi chọn lại.<br>4. [TacNhan] nhập số lượng và đơn giá cho dòng; nếu số lượng dương và đơn giá hợp lệ, hệ thống thêm dòng vào phiếu nháp. Lặp lại bước 3–4 đến khi đủ [DoiTuong].<br>5. [TacNhan] gửi xác nhận phiếu nhập.<br>6. Nếu nhà cung cấp hợp lệ, phiếu có ít nhất một dòng và tất cả dòng hợp lệ, hệ thống lưu phiếu cùng chi tiết và ghi nhận số lượng nhận.<br>7. Hệ thống in hóa đơn/phiếu nhập; nhân viên thanh toán cho nhà cung cấp theo yêu cầu đề. |
| Luồng ngoại lệ | 2a1. Nếu thông tin nhà cung cấp thêm mới không hợp lệ, thông báo và nhập lại tại bước 2.<br>4a2. Nếu số lượng không dương hoặc đơn giá không hợp lệ, không thêm dòng; sửa dữ liệu tại bước 4.<br>6a3. Nếu phiếu rỗng hoặc có dòng không hợp lệ, thông báo và quay lại bước 3; nếu lưu thất bại thì không xác nhận nhập thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | TaiLieu | 3B: TaiLieu; 7B/32B: MatHang; 21B: NguyenLieu; 26B: PhuTung. |
| ChungTu | PhieuNhap | Không đổi thành DonHang; giữ vai trò chứng từ nhập và chi tiết. |
| CachTim | Theo mã/quét ở 3B | Các đề còn lại tìm theo tên. Đổi cả phương thức tìm và thông điệp tương ứng. |
| KetThuc | In + thanh toán | 7B chỉ nêu báo thành công và in; không ép thêm bước thanh toán. |


<a id="dathangquagio"></a>

## G06 — Đặt hàng qua giỏ hàng

Áp dụng: 8B, 33B. [Mẫu đủ các câu](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] được xác định; danh mục hàng có sẵn. |
| Hậu điều kiện | Đơn và các dòng được lưu cho khách; chưa được coi là đã xuất kho/thanh toán. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt hàng trực tuyến.<br>2. Lặp cho mỗi mặt hàng: tìm theo tên và chọn một kết quả.<br>3. [TacNhan] nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào giỏ hàng.<br>4. [TacNhan] lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>5. [TacNhan] mở giỏ hàng và gửi đặt hàng.<br>6. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu đơn của khách hàng với trạng thái chờ xử lý và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>6a2. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | MatHang | Mặt hàng ở 8B/33B; món ăn ở 19B. |
| ChungTu | DonHang | Giữ liên kết DatBan ở 19B; không đổi thành đơn mua hàng độc lập. |


<a id="datmontheoban"></a>

## G06 — Đặt món theo bàn đã đặt

Áp dụng: 19B. [Mẫu đủ các câu](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] được xác định; đã có lần đặt bàn hợp lệ của mình. |
| Hậu điều kiện | Phiếu gọi món và các dòng được lưu gắn với lần đặt bàn đã chọn. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt món.<br>2. [TacNhan] tìm bàn đặt theo tên/số điện thoại; nếu có kết quả, chọn đúng lần đặt bàn của mình.<br>3. Lặp cho mỗi món: tìm theo tên/thể loại và chọn một kết quả.<br>4. [TacNhan] nhập số lượng; nếu số lượng hợp lệ, hệ thống thêm dòng vào phiếu gọi món của lần đặt bàn.<br>5. [TacNhan] lặp lại thao tác tìm/chọn và nhập số lượng đến khi đủ các dòng cần đặt.<br>6. [TacNhan] xác nhận đặt món.<br>7. Nếu danh sách có ít nhất một dòng và dữ liệu hợp lệ, hệ thống lưu phiếu gọi món gắn đúng lần đặt bàn và thông báo thành công. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy bàn đặt của khách, thông báo và tìm lại tại bước 2; không tạo phiếu gọi món không gắn bàn đặt.<br>4a2. Nếu số lượng không hợp lệ, thông báo và nhập lại; không thêm dòng lỗi.<br>7a3. Nếu danh sách rỗng hoặc dữ liệu không hợp lệ, thông báo và quay lại phần chọn dòng; chưa báo đặt thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| DoiTuong | MonAn | Mặt hàng ở 8B/33B; món ăn ở 19B. |
| ChungTu | PhieuGoiMon | Giữ liên kết DatBan ở 19B; không đổi thành đơn mua hàng độc lập. |


<a id="duyetdongiaohang"></a>

## G07 — Duyệt đơn và xuất/giao hàng

Áp dụng: 9B, 34B. [Mẫu đủ các câu](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền duyệt; đã có đơn đặt; có nhân viên giao hàng để phân công. |
| Hậu điều kiện | Đơn được phân công giao và chuyển sang đã xuất; hàng và hóa đơn được bàn giao cho người giao. |
| Luồng cơ bản | 1. [TacNhan] mở menu duyệt đơn.<br>2. Nếu có đơn chưa xuất, hệ thống hiển thị danh sách; nhân viên chọn một đơn.<br>3. Hệ thống hiển thị thông tin đơn và danh sách nhân viên giao hàng.<br>4. [TacNhan] chọn người giao và xác nhận xuất.<br>5. Nếu đơn vẫn chưa xuất và người giao hợp lệ, hệ thống lưu người giao, cập nhật trạng thái đã xuất.<br>6. Hệ thống in hóa đơn; nhân viên bàn giao hàng và hóa đơn cho người giao đã chọn. |
| Luồng ngoại lệ | 2a1. Nếu không có đơn chưa xuất, thông báo và kết thúc.<br>5a2. Nếu đơn đã được xử lý hoặc chưa chọn người giao hợp lệ, thông báo và tải lại đơn/người giao; không xuất lần nữa. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | DonHang | Lấy đơn tồn tại, không tạo lại từ giỏ hàng. |
| NguoiGiao | NhanVienGiaoHang | Đơn chưa phân công có thể có 0 người giao; đơn đã xuất phải có 1. |


<a id="muavetructuyen"></a>

## G08 — Mua vé trực tuyến

Áp dụng: 13B. [Mẫu đủ các câu](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Có phim, suất chiếu và ghế để bán; phiên truy cập hợp lệ theo yêu cầu hệ thống. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. [TacNhan] mở menu mua vé; hệ thống hiển thị danh sách phim.<br>2. Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé.<br>6. Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Khách hàng | 13B: khách thao tác; 14B: nhân viên thao tác, khách cung cấp thông tin. |
| TaiNguyen | Ghế trong SuatChieu | Không đặt UNIQUE chỉ trên mã ghế; một ghế được dùng ở nhiều suất. |


<a id="banvetaiquay"></a>

## G08 — Bán vé tại quầy

Áp dụng: 14B. [Mẫu đủ các câu](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập và có quyền bán vé; lịch chiếu/ghế/giá có sẵn. |
| Hậu điều kiện | Vé và hóa đơn được ghi nhận; một ghế không bị bán trùng trong cùng suất; vé/hóa đơn được xuất. |
| Luồng cơ bản | 1. [TacNhan] mở menu bán vé, hỏi tên phim và tìm phim.<br>2. Tác nhân chọn phim; hệ thống hiển thị các giờ/suất chiếu của phim.<br>3. Tác nhân chọn suất chiếu; hệ thống hiển thị sơ đồ ghế của phòng và trạng thái ghế theo suất.<br>4. Tác nhân chọn ghế; nếu ghế còn trống, hệ thống ghi nhận lựa chọn tạm thời.<br>5. Nếu có thẻ thành viên, tác nhân nhập mã thẻ để hệ thống kiểm tra; sau đó xác nhận mua vé.<br>6. Tác nhân thực hiện thanh toán; nếu thanh toán hợp lệ và ghế vẫn còn trống, hệ thống lưu hóa đơn và vé.<br>7. Hệ thống in/xuất vé và hóa đơn. |
| Luồng ngoại lệ | 4a1. Nếu ghế đã được chọn/bán, thông báo và chọn ghế khác ở bước 4.<br>5a2. Nếu thẻ không hợp lệ, thông báo; nhập lại hoặc tiếp tục không dùng thẻ.<br>6a3. Nếu thanh toán thất bại hoặc ghế không còn trống khi xác nhận, không ghi nhận bán thành công; quay lại bước 4/6 theo tình huống. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | 13B: khách thao tác; 14B: nhân viên thao tác, khách cung cấp thông tin. |
| TaiNguyen | Ghế trong SuatChieu | Không đặt UNIQUE chỉ trên mã ghế; một ghế được dùng ở nhiều suất. |


<a id="datbantructuyen"></a>

## G09 — Đặt bàn trực tuyến

Áp dụng: 18B. [Mẫu đủ các câu](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] truy cập được chức năng; danh mục bàn có sẵn. |
| Hậu điều kiện | Lần đặt bàn được lưu với khách, bàn và thời điểm. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt bàn.<br>2. [TacNhan] chọn ngày giờ.<br>3. Nếu có bàn còn trống ở thời điểm đã chọn, hệ thống hiển thị danh sách; khách hàng chọn một bàn.<br>4. [TacNhan] nhập thông tin cá nhân và xác nhận.<br>5. Nếu thời điểm và thông tin cá nhân hợp lệ và bàn vẫn còn trống, hệ thống ghi nhận yêu cầu.<br>6. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có bàn trống, thông báo và chọn ngày giờ khác tại bước 2.<br>5a2. Nếu thông tin/thời điểm không hợp lệ hoặc bàn không còn trống, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | DatBan | Không dùng LichHen thay DatBan nếu đề cần bàn cụ thể. |
| TacNhan | Khách hàng | Thông tin cá nhân gắn với yêu cầu đặt/hẹn. |


<a id="datlichhen"></a>

## G09 — Đặt lịch hẹn gara

Áp dụng: 27A, 29A, 31A. [Mẫu đủ các câu](../TheoNhom/G09DatChoHenLich/DatLichHen.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] truy cập được chức năng đăng ký lịch hẹn. |
| Hậu điều kiện | Lịch hẹn được lưu với thông tin khách và thời điểm; chưa phải phiếu sửa chữa. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng đặt lịch hẹn.<br>2. [TacNhan] chọn ngày giờ.<br>3. [TacNhan] nhập thông tin cá nhân và xác nhận.<br>4. Nếu thời điểm và thông tin cá nhân hợp lệ, hệ thống ghi nhận yêu cầu.<br>5. Hệ thống thông báo thành công. |
| Luồng ngoại lệ | 4a1. Nếu thông tin/thời điểm không hợp lệ, thông báo và quay lại bước nhập/chọn tương ứng; chưa ghi nhận thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | LichHen | Không dùng LichHen thay DatBan nếu đề cần bàn cụ thể. |
| TacNhan | Khách hàng | Thông tin cá nhân gắn với yêu cầu đặt/hẹn. |


<a id="laplichchieu"></a>

## G10 — Lập lịch chiếu

Áp dụng: 15B. [Mẫu đủ các câu](../TheoNhom/G10LapLichChieu/LapLichChieu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] đã đăng nhập, có quyền lập lịch; danh mục phòng chiếu sẵn có. |
| Hậu điều kiện | Suất chiếu mới được lưu gắn phim/phòng/thời gian; không trùng khoảng chiếu của phòng. |
| Luồng cơ bản | 1. [TacNhan] mở quản lý lịch chiếu và chọn thêm lịch chiếu.<br>2. [TacNhan] chọn ngày và khung giờ chiếu.<br>3. Nếu có phòng rảnh trong khoảng đã chọn, hệ thống hiển thị danh sách; nhân viên chọn phòng.<br>4. [TacNhan] chọn phim đang chiếu; nếu chưa có phim cần chọn, thêm thông tin phim rồi chọn lại.<br>5. [TacNhan] xác nhận lịch.<br>6. Nếu phim hợp lệ và phòng không bị trùng lịch ở khoảng đã chọn, hệ thống lưu suất chiếu và thông báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không có phòng rảnh, thông báo và quay lại bước 2.<br>4a2. Nếu thêm phim không hợp lệ, thông báo và sửa thông tin trước khi chọn lại.<br>6a3. Nếu phòng vừa bị trùng lịch, thông báo và quay lại bước 2–3; không tạo suất trùng. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | SuatChieu | Lịch chiếu ở mẫu được lưu thành SuatChieu; không tạo thêm hai lớp trùng ý nghĩa. |
| TaiNguyen | PhongChieu | Kiểm tra rảnh theo cả khoảng bắt đầu–kết thúc. |


<a id="chomuontailieu"></a>

## G11 — Cho bạn đọc mượn tài liệu

Áp dụng: 1B. [Mẫu đủ các câu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Nhân viên có quyền cho mượn; bạn đọc có thẻ còn hiệu lực; tài liệu có thể cho mượn. |
| Hậu điều kiện | Phiếu mượn và các dòng được lưu; tình trạng/số lượng mượn được ghi nhận; phiếu được giao bạn đọc. |
| Luồng cơ bản | 1. Nhân viên mở chức năng cho mượn.<br>2. Nhân viên quét/tìm mã thẻ; nếu thẻ hợp lệ, hệ thống hiện thông tin bạn đọc.<br>3. Lặp cho mỗi tài liệu: nhân viên quét/tìm mã tài liệu; nếu có tài liệu và còn cho mượn được, hệ thống thêm vào phiếu nháp.<br>4. Nhân viên xác nhận sau khi chọn đủ tài liệu.<br>5. Nếu phiếu có ít nhất một tài liệu và các điều kiện mượn hợp lệ, hệ thống lưu phiếu và chi tiết, ghi nhận số lượng mượn.<br>6. Hệ thống in phiếu mượn; nhân viên giao phiếu cho bạn đọc. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy thẻ hoặc thẻ hết hiệu lực, thông báo; nhập lại mã tại bước 2 hoặc kết thúc.<br>3a2. Nếu mã tài liệu sai hoặc không thể mượn, thông báo và tiếp tục quét/chọn tài liệu khác tại bước 3.<br>5a3. Nếu phiếu rỗng hoặc điều kiện mượn không còn hợp lệ, không lưu phiếu thành công; quay lại bước 3. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên thư viện | Bạn đọc nhận tài liệu/phiếu nhưng nhân viên là người thao tác chính. |
| The | TheBanDoc | Tìm theo mã thẻ, không đổi thành tìm nhà cung cấp. |


<a id="nhantratailieu"></a>

## G12 — Nhận trả tài liệu

Áp dụng: 2B. [Mẫu đủ các câu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Nhân viên có quyền nhận trả; có chi tiết mượn chưa trả hết của bạn đọc. |
| Hậu điều kiện | Phiếu trả và các dòng được lưu; số lượng còn mượn được cập nhật; ghi nhận phạt/thanh toán nếu có. |
| Luồng cơ bản | 1. Nhân viên mở nhận trả; quét hoặc tìm mã thẻ.<br>2. Nếu có các tài liệu đang mượn của bạn đọc, hệ thống hiển thị danh sách.<br>3. Nhân viên chọn đúng các tài liệu và số lượng khách đem trả.<br>4. Nếu có hỏng hóc/trả chậm, nhân viên ghi nhận tiền phạt và lý do; hệ thống tổng hợp phiếu trả.<br>5. Nhân viên xem phiếu và xác nhận.<br>6. Nếu số lượng trả không vượt số còn mượn và dữ liệu hợp lệ, hệ thống lưu phiếu/chi tiết trả, cập nhật phần đã trả.<br>7. Hệ thống in phiếu trả; nhân viên giao phiếu và nhận tiền phạt nếu có. |
| Luồng ngoại lệ | 2a1. Nếu thẻ không đúng hoặc không có tài liệu đang mượn, thông báo; tìm lại thẻ hoặc kết thúc.<br>6a2. Nếu chưa chọn tài liệu hoặc số lượng trả vượt số còn mượn, thông báo và sửa lựa chọn ở bước 3. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTuMoi | PhieuTra | Không thay đổi phiếu mượn thành phiếu trả; giữ liên kết tới ChiTietMuon. |
| Phat | BigDecimal | Mức phạt theo quy định chưa được đề cho; không tự đặt tiền/ngày. |


<a id="thanhtoannhahang"></a>

## G13 — Thanh toán tại nhà hàng

Áp dụng: 20B. [Mẫu đủ các câu](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền thanh toán; lần đặt bàn đã có các món được gọi và chưa tất toán. |
| Hậu điều kiện | Thanh toán được ghi nhận cho đúng lần đặt bàn; hóa đơn được in và giao khách. |
| Luồng cơ bản | 1. [TacNhan] mở chức năng thanh toán.<br>2. [TacNhan] tìm bàn đặt theo tên; nếu có kết quả, chọn đúng lần đặt bàn.<br>3. Hệ thống hiển thị hóa đơn gồm món đã gọi, số lượng, đơn giá, thành tiền và tổng tiền.<br>4. [TacNhan] kiểm tra và xác nhận.<br>5. Nếu hóa đơn hợp lệ và chưa thanh toán, hệ thống ghi nhận xác nhận thanh toán và in hóa đơn.<br>6. [TacNhan] giao hóa đơn và nhận tiền khách theo quy trình thanh toán. |
| Luồng ngoại lệ | 2a1. Nếu không tìm thấy lần đặt bàn, thông báo và tìm lại tại bước 2.<br>5a2. Nếu hóa đơn đã được thanh toán hoặc thông tin không hợp lệ, thông báo và tải lại chi tiết; không thu/ghi nhận thanh toán lặp. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | HoaDon | Tổng hợp các phiếu gọi món thuộc DatBan; không lấy giá hiện tại thay giá trên dòng đã gọi. |
| NguCanh | DatBan | Tìm đúng lần đặt của khách, không chỉ tên bàn vật lý. |


<a id="thanhtoangara"></a>

## G13 — Thanh toán tại gara

Áp dụng: 28B. [Mẫu đủ các câu](../TheoNhom/G13ThanhToan/ThanhToanGara.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền thanh toán; khách có lần sửa chữa chưa thanh toán. |
| Hậu điều kiện | Đúng lần sửa chữa được chốt tiền; hóa đơn được in; nhận thanh toán theo quy trình. |
| Luồng cơ bản | 1. [TacNhan] mở menu thanh toán và tìm khách hàng theo tên.<br>2. Nếu có khách phù hợp, nhân viên chọn đúng khách; hệ thống lấy lần sửa chữa chưa thanh toán.<br>3. Hệ thống hiển thị chi tiết dịch vụ và phụ tùng đã dùng, số lượng, đơn giá và tổng tiền.<br>4. Nếu cần bổ sung, nhân viên thêm dịch vụ/phụ tùng thực tế đã dùng và hệ thống tính lại tổng tiền.<br>5. [TacNhan] xác nhận hóa đơn.<br>6. Nếu các dòng hợp lệ và lần sửa chữa chưa thanh toán, hệ thống chốt hóa đơn, in chứng từ; nhân viên nhận thanh toán từ khách. |
| Luồng ngoại lệ | 2a1. Nếu không có khách/lần sửa chưa thanh toán, thông báo và tìm lại tại bước 1; không tự tạo một lần sửa mới.<br>4a2. Nếu dòng bổ sung không hợp lệ, thông báo và sửa dòng tại bước 4.<br>6a3. Nếu hóa đơn đã thanh toán hoặc dữ liệu sai, không ghi nhận lặp; tải lại chi tiết để kiểm tra. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | PhieuSuaChua | Trong mẫu, phiếu lưu cả thông tin thanh toán và là nguồn in hóa đơn; không thêm HoaDonSuaChua trùng dữ liệu. |
| Dong | ChiTietDichVu và ChiTietPhuTung | Hai loại dòng giữ FK đúng danh mục. |


<a id="taocombo"></a>

## G14 — Tạo menu combo

Áp dụng: 22B. [Mẫu đủ các câu](../TheoNhom/G14TaoCombo/TaoCombo.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền quản lý combo; danh mục món ăn có sẵn. |
| Hậu điều kiện | Combo và các thành phần được lưu; không tạo hóa đơn, không ghi nhận doanh thu. |
| Luồng cơ bản | 1. [TacNhan] mở quản lý combo và chọn thêm combo mới.<br>2. [TacNhan] nhập thông tin định danh/tên combo theo biểu mẫu.<br>3. Lặp: tìm món theo tên/thể loại; nếu có kết quả, chọn món đưa vào combo.<br>4. [TacNhan] lặp bước 3 đến khi đủ món rồi xác nhận.<br>5. Nếu combo có ít nhất một món và các thành phần hợp lệ, hệ thống lưu combo cùng thành phần và báo thành công. |
| Luồng ngoại lệ | 3a1. Nếu không tìm thấy món, thông báo và đổi điều kiện tìm tại bước 3.<br>5a2. Nếu combo rỗng hoặc một món bị thêm trùng ngoài quy ước, thông báo và sửa danh sách tại bước 3. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| ChungTu | Combo | Cấu hình danh mục tồn tại lâu dài; không thay thành DonHang. |
| ThanhPhan | ThanhPhanCombo | Bảng nối Combo–MonAn; không đặt maMonAn duy nhất toàn bảng. |


<a id="tiepnhansuachua"></a>

## G15 — Nhận xe vào sửa và phân công kỹ thuật

Áp dụng: 27B. [Mẫu đủ các câu](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | [TacNhan] có quyền tiếp nhận; danh mục dịch vụ/phụ tùng và kỹ thuật viên có sẵn. |
| Hậu điều kiện | Phiếu sửa chữa, các mục sử dụng và người kỹ thuật phụ trách được ghi nhận; chưa ghi nhận đã thanh toán. |
| Luồng cơ bản | 1. [TacNhan] mở menu nhận xe.<br>2. [TacNhan] tìm và chọn khách theo tên; nếu chưa có thì thêm thông tin khách rồi chọn lại.<br>3. [TacNhan] xác định xe của khách cho lần tiếp nhận.<br>4. Lặp cho các dịch vụ/phụ tùng cần dùng: tìm theo tên, nếu có kết quả thì chọn đúng mục vào danh sách.<br>5. [TacNhan] chọn một kỹ thuật viên phục vụ.<br>6. [TacNhan] xác nhận.<br>7. Nếu có khách/xe hợp lệ, ít nhất một mục sử dụng và kỹ thuật viên hợp lệ, hệ thống lưu phiếu cùng chi tiết và báo thành công. |
| Luồng ngoại lệ | 2a1. Nếu hồ sơ khách thêm mới thiếu/sai, thông báo và sửa tại bước 2.<br>4a2. Nếu không có mục phù hợp, thông báo và tìm/chọn lại tại bước 4.<br>7a3. Nếu chưa chọn kỹ thuật viên hoặc danh sách rỗng, thông báo và bổ sung ở bước 4–5; không lưu phiếu thành công. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên tiếp nhận | Kỹ thuật viên là người được phân công; không mặc định là actor thao tác chính. |
| DanhMuc | DichVu và PhuTung | Không tự thêm mới dịch vụ/phụ tùng ở đây: đề chỉ cho thêm khách. |


<a id="tailieutheoluotmuon"></a>

## G16 — Thống kê tài liệu theo số lần mượn

Áp dụng: 4B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê tài liệu theo số lần mượn.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần tài liệu được mượn của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | TaiLieu | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | số lần mượn | COUNT(DISTINCT maPhieuMuon) theo maTaiLieu, lọc ngayMuon. Một phiếu chứa nhiều bản cùng tài liệu vẫn là một lần mượn tài liệu đó. |
| CacCapXemSau | các lần tài liệu được mượn → chi tiết phiếu mượn tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="bandoctheoluotmuon"></a>

## G16 — Thống kê độc giả theo số lần mượn

Áp dụng: 5B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê độc giả theo số lần mượn.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần độc giả mượn của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | BanDoc | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | số lần mượn | COUNT(DISTINCT PhieuMuon.maPhieuMuon) theo BanDoc qua TheBanDoc, lọc ngayMuon. |
| CacCapXemSau | các lần độc giả mượn → chi tiết phiếu mượn tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="nhacungcaptheoluongnhap"></a>

## G16 — Thống kê nhà cung cấp theo lượng nhập

Áp dụng: 6B, 11B, 25B, 31B, 37B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê nhà cung cấp theo lượng nhập.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lượng nhập theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần nhập từ nhà cung cấp của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết hóa đơn nhập tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | NhaCungCap | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | số lượng nhập | SUM(ChiTietPhieuNhap.soLuong) theo NhaCungCap qua PhieuNhap, lọc ngayNhap; không SUM(tổng tiền). |
| CacCapXemSau | các lần nhập từ nhà cung cấp → chi tiết hóa đơn nhập tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="mathangtheodoanhthu"></a>

## G16 — Thống kê mặt hàng theo doanh thu

Áp dụng: 10B, 35B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê mặt hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch của mặt hàng của đúng đối tượng trong khoảng ngày đã chọn. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | MatHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(ChiTietDonHang.soLuong * ChiTietDonHang.donGia) theo MatHang, chỉ lấy đơn hợp lệ đã hoàn tất/thanh toán; lọc ngày giao dịch theo giả thiết đã chọn. |
| CacCapXemSau | các lần giao dịch của mặt hàng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="phimtheodoanhthu"></a>

## G16 — Thống kê phim theo doanh thu

Áp dụng: 16B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê phim theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các suất chiếu của phim của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị các hóa đơn bán vé của suất đã chọn. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | Phim | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(Ve.giaVe) theo Phim qua SuatChieu, chỉ vé đã bán hợp lệ; lọc HoaDonVe.ngayLap. |
| CacCapXemSau | các suất chiếu của phim → các hóa đơn bán vé của suất đã chọn | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="monantheodoanhthu"></a>

## G16 — Thống kê món ăn theo doanh thu

Áp dụng: 23B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê món ăn theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần món được gọi của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | MonAn | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(ChiTietGoiMon.soLuong * donGia) theo MonAn qua PhieuGoiMon–DatBan–HoaDon; chỉ hóa đơn đã thanh toán, lọc HoaDon.ngayLap. |
| CacCapXemSau | các lần món được gọi → hóa đơn tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="dichvuphutungtheodoanhthu"></a>

## G16 — Thống kê dịch vụ/phụ tùng theo doanh thu

Áp dụng: 29B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê dịch vụ/phụ tùng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần dịch vụ/phụ tùng được dùng của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần sửa tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | DichVu | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | Dịch vụ: SUM(ChiTietDichVu.soLuong * donGia); phụ tùng: SUM(ChiTietPhuTung.soLuong * donGia), lọc PhieuSuaChua.ngayThanhToan và trạng thái đã thanh toán. |
| CacCapXemSau | các lần dịch vụ/phụ tùng được dùng → hóa đơn của lần sửa tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="khachhangtheodoanhthu"></a>

## G16 — Thống kê khách hàng theo doanh thu

Áp dụng: 12B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch của khách của đúng đối tượng trong khoảng ngày đã chọn. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(DonHang.tongTien) theo KhachHang, mỗi đơn hợp lệ được cộng đúng một lần; lọc ngày giao dịch theo quy ước. |
| CacCapXemSau | các lần giao dịch của khách | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="khachhangrapphimtheodoanhthu"></a>

## G16 — Thống kê khách hàng rạp phim theo doanh thu

Áp dụng: 17B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng rạp phim theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần giao dịch mua vé của khách của đúng đối tượng trong khoảng ngày đã chọn. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(HoaDonVe.tongTien) theo KhachHang, mỗi hóa đơn đúng một lần; lọc ngayLap. Không cộng hóa đơn khách lẻ không xác định vào một khách bất kỳ. |
| CacCapXemSau | các lần giao dịch mua vé của khách | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="khachhangnhahangtheodoanhthu"></a>

## G16 — Thống kê khách hàng nhà hàng theo doanh thu

Áp dụng: 24B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng nhà hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã gọi/đến dùng bữa của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần gọi tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(HoaDon.tongTien) theo KhachHang qua DatBan, mỗi hóa đơn một lần, lọc ngayLap và đã thanh toán. |
| CacCapXemSau | các lần khách đã gọi/đến dùng bữa → hóa đơn của lần gọi tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="khachhanggaratheodoanhthu"></a>

## G16 — Thống kê khách hàng gara theo doanh thu

Áp dụng: 30B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng gara theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đến sửa xe của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn chi tiết tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(PhieuSuaChua.tongTien) theo KhachHang, mỗi lần sửa một lần, lọc ngayThanhToan và trạng thái đã thanh toán. |
| CacCapXemSau | các lần khách đến sửa xe → hóa đơn chi tiết tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


<a id="khachhangshoptheodoanhthu"></a>

## G16 — Thống kê khách hàng mua hàng theo doanh thu

Áp dụng: 36B. [Mẫu đủ các câu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md).

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng mua hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã mua của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn chi tiết tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


| Chỗ chọn | Giá trị mẫu | Cách thay |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(DonHang.tongTien) theo KhachHang, mỗi đơn hoàn tất/thanh toán đúng một lần; lọc ngày giao dịch theo quy ước. |
| CacCapXemSau | các lần khách đã mua → hóa đơn chi tiết tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |
