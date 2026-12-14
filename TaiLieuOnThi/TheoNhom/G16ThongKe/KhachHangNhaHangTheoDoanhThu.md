# G16 — Thống kê khách hàng nhà hàng theo doanh thu

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Chỉ tiêu → dữ liệu nguồn → khoảng ngày → đối tượng → đúng các cấp xem sâu.

**Nhận diện:** Khoảng ngày → tổng hợp theo KhachHang → các lần khách đã gọi/đến dùng bữa → hóa đơn của lần gọi tương ứng.

**Áp dụng:** 24B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 24B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Nhân viên → Thống kê khách hàng nhà hàng theo doanh thu; phần dùng: Chọn khoảng thống kê, Tổng hợp doanh thu, Xem chi tiết phát sinh. Không ép thêm extend. |
| 1b | Chỉ tiêu → dữ liệu nguồn → khoảng ngày → đối tượng → đúng các cấp xem sâu. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormKhachHangNhaHangTheoDoanhThu → KhachHangNhaHangTheoDoanhThuController → KhachHang, HoaDon. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| TacNhan | Nhân viên | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | KhachHang | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | doanh thu | SUM(HoaDon.tongTien) theo KhachHang qua DatBan, mỗi hóa đơn một lần, lọc ngayLap và đã thanh toán. |
| CacCapXemSau | các lần khách đã gọi/đến dùng bữa → hóa đơn của lần gọi tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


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
| Thống kê khách hàng nhà hàng theo doanh thu | «include» | Chọn khoảng thống kê | Phần việc được dùng trong chức năng |
| Thống kê khách hàng nhà hàng theo doanh thu | «include» | Tổng hợp doanh thu | Phần việc được dùng trong chức năng |
| Thống kê khách hàng nhà hàng theo doanh thu | «include» | Xem chi tiết phát sinh | Phần việc được dùng trong chức năng |


![Thống kê khách hàng nhà hàng theo doanh thu — UseCase](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Đăng nhập thường là tiền điều kiện. Riêng đăng ký không yêu cầu đã có chính hồ sơ/thẻ đang xin tạo. [Thao tác VP](../../VisualParadigm/VeUseCase.md).

<a id="cau1b"></a>

## Câu 1b — Kịch bản

### Mẫu điền cho nhóm/nhánh

| Trường | Nội dung |
| --- | --- |
| Tên use case | [TenUseCase] |
| Tác nhân chính | [TacNhan] |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng nhà hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã gọi/đến dùng bữa của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần gọi tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Thống kê khách hàng nhà hàng theo doanh thu |
| Tác nhân chính | Nhân viên |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê khách hàng nhà hàng theo doanh thu.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp doanh thu theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần khách đã gọi/đến dùng bữa của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị hóa đơn của lần gọi tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| KhachHang | maKhachHang; hoTen; soDienThoai; email; diaChi | thongKe(); layPhatSinh() |  |
| Ban | maBan; tenBan; soCho | timTrong() |  |
| DatBan | maDatBan; thoiDiem; trangThai; khachHang; ban | kiemTraHopLe() |  |
| PhieuGoiMon | maPhieuGoiMon; ngayGoi; datBan; trangThai; dsChiTietGoiMon | themDong() |  |
| ChiTietGoiMon | maChiTiet; phieuGoiMon; monAn; soLuong; donGia | tinhThanhTien() |  |
| MonAn | maMonAn; tenMonAn; theLoai; donGia; moTa | kiemTraHopLe() |  |
| HoaDon | maHoaDon; ngayLap; datBan; tongTien; trangThai | layChiTiet() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| KhachHang | 1 | association | 0..* | DatBan | Đọc: một KhachHang gắn 0..* DatBan; một DatBan gắn 1 KhachHang. |
| Ban | 1 | association | 0..* | DatBan | Đọc: một Ban gắn 0..* DatBan; một DatBan gắn 1 Ban. |
| DatBan | 1 | association | 0..* | PhieuGoiMon | Đọc: một DatBan gắn 0..* PhieuGoiMon; một PhieuGoiMon gắn 1 DatBan. |
| PhieuGoiMon | 1 | composition | 1..* | ChiTietGoiMon | Thoi đặc tại PhieuGoiMon; ChiTietGoiMon là dòng thuộc toàn thể. |
| MonAn | 1 | association | 0..* | ChiTietGoiMon | Đọc: một MonAn gắn 0..* ChiTietGoiMon; một ChiTietGoiMon gắn 1 MonAn. |
| DatBan | 1 | association | 0..1 | HoaDon | Đọc: một DatBan gắn 0..1 HoaDon; một HoaDon gắn 1 DatBan. |


![Thống kê khách hàng nhà hàng theo doanh thu — LopPhanTich](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormKhachHangNhaHangTheoDoanhThu` → `KhachHangNhaHangTheoDoanhThuController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | chonKhoangNgay(tuNgay:LocalDate,denNgay:LocalDate):void | — | Ngoài khung |
| 2 | view | controller | xemThongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt; | baoCao | Ngoài khung |
| 3 | controller | KhachHang | thongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt; | baoCao | opt [từ ngày &lt;= đến ngày] |
| 4 | actor | view | chonDoiTuong(maDoiTuong:String):void | — | Ngoài khung |
| 5 | view | controller | layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;HoaDon&gt; | dsPhatSinh | Ngoài khung |
| 6 | controller | KhachHang | layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;HoaDon&gt; | dsPhatSinh | Ngoài khung |
| 7 | actor | view | chonPhatSinh(ma:String):void | — | Ngoài khung |
| 8 | view | controller | xemChiTiet(ma:String):HoaDon | chiTiet | Ngoài khung |
| 9 | controller | HoaDon | layChiTiet(ma:String):HoaDon | chiTiet | Ngoài khung |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Thống kê khách hàng nhà hàng theo doanh thu — TrinhTu](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormKhachHangNhaHangTheoDoanhThu | view | controller:KhachHangNhaHangTheoDoanhThuController<br>thongBao:String<br>ketQua:Object | chonKhoangNgay(tuNgay:LocalDate,denNgay:LocalDate):void<br>chonDoiTuong(maDoiTuong:String):void<br>chonPhatSinh(ma:String):void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| KhachHangNhaHangTheoDoanhThuController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | xemThongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt;<br>layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;HoaDon&gt;<br>xemChiTiet(ma:String):HoaDon |
| KhachHang | entity | maKhachHang:String<br>hoTen:String<br>soDienThoai:String<br>email:String<br>diaChi:String | thongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt;<br>layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;HoaDon&gt; |
| Ban | entity | maBan:String<br>tenBan:String<br>soCho:int | timTrong(thoiDiem:LocalDateTime):List&lt;Ban&gt; |
| DatBan | entity | maDatBan:String<br>thoiDiem:LocalDateTime<br>trangThai:String<br>khachHang:KhachHang<br>ban:Ban | kiemTraHopLe():boolean |
| PhieuGoiMon | entity | maPhieuGoiMon:String<br>ngayGoi:LocalDateTime<br>datBan:DatBan<br>trangThai:String<br>dsChiTietGoiMon:List&lt;ChiTietGoiMon&gt; | themDong(dong:ChiTietGoiMon):void |
| ChiTietGoiMon | entity | maChiTiet:String<br>phieuGoiMon:PhieuGoiMon<br>monAn:MonAn<br>soLuong:int<br>donGia:BigDecimal | tinhThanhTien():BigDecimal |
| MonAn | entity | maMonAn:String<br>tenMonAn:String<br>theLoai:String<br>donGia:BigDecimal<br>moTa:String | kiemTraHopLe():boolean |
| HoaDon | entity | maHoaDon:String<br>ngayLap:LocalDateTime<br>datBan:DatBan<br>tongTien:BigDecimal<br>trangThai:String | layChiTiet(ma:String):HoaDon |
| DongThongKe | dto | maDoiTuong:String<br>tenDoiTuong:String<br>giaTri:BigDecimal | layGiaTri():BigDecimal |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Thống kê khách hàng nhà hàng theo doanh thu — LopThietKe](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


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


![Thống kê khách hàng nhà hàng theo doanh thu — ERD](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormKhachHangNhaHangTheoDoanhThu.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormKhachHangNhaHangTheoDoanhThu {
    private KhachHangNhaHangTheoDoanhThuController controller;
    private String thongBao;
    private Object ketQua;

    public FormKhachHangNhaHangTheoDoanhThu() { }

    public void chonKhoangNgay(LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonDoiTuong(String maDoiTuong) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public void chonPhatSinh(String ma) {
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

### KhachHangNhaHangTheoDoanhThuController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class KhachHangNhaHangTheoDoanhThuController {

    public KhachHangNhaHangTheoDoanhThuController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<HoaDon> layPhatSinh(String maDoiTuong, LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public HoaDon xemChiTiet(String ma) {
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

    public List<DongThongKe> thongKe(LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<HoaDon> layPhatSinh(String maDoiTuong, LocalDate tuNgay, LocalDate denNgay) {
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

    public boolean kiemTraHopLe() {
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

    public HoaDon layChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### DongThongKe.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class DongThongKe {
    private String maDoiTuong;
    private String tenDoiTuong;
    private BigDecimal giaTri;

    public DongThongKe() { }

    public BigDecimal layGiaTri() {
        return giaTri;
    }
}
```

<a id="cau5a"></a>

## Câu 5a — Biểu đồ gói

| Package | Các lớp |
| --- | --- |
| view | FormKhachHangNhaHangTheoDoanhThu |
| controller | KhachHangNhaHangTheoDoanhThuController |
| entity | KhachHang, Ban, DatBan, PhieuGoiMon, ChiTietGoiMon, MonAn, HoaDon |
| dto | DongThongKe — kết quả truy vấn, không phải bảng |


![Thống kê khách hàng nhà hàng theo doanh thu — BieuDoGoi](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/KhachHangNhaHangTheoDoanhThu/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Công thức chỉ tiêu: SUM(HoaDon.tongTien) theo KhachHang qua DatBan, mỗi hóa đơn một lần, lọc ngayLap và đã thanh toán.
- DongThongKe là DTO kết quả tổng hợp, có maDoiTuong, tenDoiTuong, giaTri. Không tạo bảng DongThongKe trong ERD và không bắt đưa DTO vào lớp thực thể câu 2.
- Mẫu dùng phương thức truy vấn trên Model/Entity để bám View–Controller–Entity. Khi triển khai thật có thể tách lớp truy cập dữ liệu; bài thi này không ép thêm DAO.
- Ngày kết thúc được hiểu bao gồm cả ngày: với timestamp dùng >= đầu ngày bắt đầu và < đầu ngày kế tiếp sau ngày kết thúc.
- Giữ cấp lần gọi/đến dùng bữa trước khi xem hóa đơn. Dữ liệu lần gọi có thể hiển thị qua DatBan/PhieuGoiMon.
- Không đếm số món làm số lần khách đến; không nhân tổng hóa đơn khi nối các dòng gọi.


## Giả thiết của ví dụ

Chỉ cộng các giao dịch hợp lệ; với doanh thu dùng giao dịch đã hoàn tất/thanh toán theo quy ước ghi rõ. Không tự bịa thêm điều kiện nghiệp vụ từ hệ thống khác.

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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/KhachHangNhaHangTheoDoanhThu/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/KhachHangNhaHangTheoDoanhThu/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/KhachHangNhaHangTheoDoanhThu/ERD.dot)
