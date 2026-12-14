# G16 — Thống kê tài liệu theo số lần mượn

[Về đầu bộ tài liệu](../../BatDau.md) · [Chọn nhánh trong nhóm](CongThuc.md) · [Tra 37 đề](../../NhanDienDe.md)

> Đây là mẫu luyện đã chọn, không phải đáp án chính thức. Trình tự yêu cầu: lời thầy → BTL → giáo trình. Học mẫu này rồi thay theo phiếu đề; không cần học lại mọi câu chuyện nghiệp vụ.

## Đọc nhanh trước khi làm

**Nhớ:** Chỉ tiêu → dữ liệu nguồn → khoảng ngày → đối tượng → đúng các cấp xem sâu.

**Nhận diện:** Khoảng ngày → tổng hợp theo TaiLieu → các lần tài liệu được mượn → chi tiết phiếu mượn tương ứng.

**Áp dụng:** 4B. A/B là use case thứ nhất/thứ hai của đề, không phải ý a/b của câu 1.

**Ví dụ đã điền tên:** 4B. Các hình và Java bên dưới dùng cùng bộ tên này.

Dùng [phiếu nghiệp vụ](../../NhanDienDe.md) để chọn tên/thông tin đúng đề. Phần chữ trong bảng công thức có thể thay; các quan hệ và nhánh chỉ đổi khi phiếu đề chỉ rõ.

### Bản nhớ nhanh theo từng câu

| Câu | Việc làm ngay khi đã nhận đúng nhánh |
| --- | --- |
| 1a | Quản lý → Thống kê tài liệu theo số lần mượn; phần dùng: Chọn khoảng thống kê, Tổng hợp số lần mượn, Xem chi tiết phát sinh. Không ép thêm extend. |
| 1b | Chỉ tiêu → dữ liệu nguồn → khoảng ngày → đối tượng → đúng các cấp xem sâu. Viết sáu trường, giữ các nhánh lỗi đã chuẩn bị bên dưới. |
| 2 | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon. Chỉ tên thuộc tính/hàm; nối theo bảng bội số. |
| 3a | FormTaiLieuTheoLuotMuon → TaiLieuTheoLuotMuonController → TaiLieu, PhieuMuon. Dùng bảng thông điệp, không nghĩ lại thứ tự. |
| 3b | Giữ entity câu 2; thêm Form/Controller trên; chép kiểu và chữ ký từ bảng thiết kế. |
| 4a | Các bảng entity của nhánh này; hợp với UC còn lại bằng ảnh ERD của phiếu đề. Không thêm Form/Controller/DTO. |
| 4b | Tên lớp + thuộc tính private + phương thức public, lấy nguyên chữ ký câu 3b. Không cài ứng dụng đầy đủ. |
| 5a–5b | Hợp hai bộ lớp vào view/controller/entity; dùng kiến trúc J2EE ba tầng chung. |


## Bảng chọn và thay tên

| Vị trí/ý nghĩa | Giá trị mẫu | Cách chọn theo đề |
| --- | --- | --- |
| TacNhan | Quản lý | Giữ đúng quản lý/nhân viên ở phiếu đề. |
| DoiTuongThongKe | TaiLieu | Lớp được xếp hạng; không phải lúc nào cũng là hóa đơn. |
| ChiTieu | số lần mượn | COUNT(DISTINCT maPhieuMuon) theo maTaiLieu, lọc ngayMuon. Một phiếu chứa nhiều bản cùng tài liệu vẫn là một lần mượn tài liệu đó. |
| CacCapXemSau | các lần tài liệu được mượn → chi tiết phiếu mượn tương ứng | Giữ đúng số lần chọn; không tự thêm cấp hóa đơn nếu đề dừng ở các lần giao dịch. |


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
| Thống kê tài liệu theo số lần mượn | «include» | Chọn khoảng thống kê | Phần việc được dùng trong chức năng |
| Thống kê tài liệu theo số lần mượn | «include» | Tổng hợp số lần mượn | Phần việc được dùng trong chức năng |
| Thống kê tài liệu theo số lần mượn | «include» | Xem chi tiết phát sinh | Phần việc được dùng trong chức năng |


![Thống kê tài liệu theo số lần mượn — UseCase](../../HinhAnh/TaiLieuTheoLuotMuon/UseCase.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/UseCase.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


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
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê tài liệu theo số lần mượn.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần tài liệu được mượn của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


### Ví dụ đã điền đầy đủ

| Trường | Nội dung |
| --- | --- |
| Tên use case | Thống kê tài liệu theo số lần mượn |
| Tác nhân chính | Quản lý |
| Tiền điều kiện | Tác nhân đã đăng nhập, có quyền báo cáo; tồn tại dữ liệu nguồn phù hợp. |
| Hậu điều kiện | Báo cáo và các cấp chi tiết được hiển thị; không tạo hay sửa chứng từ nguồn. |
| Luồng cơ bản | 1. Tác nhân mở báo cáo và chọn thống kê tài liệu theo số lần mượn.<br>2. Tác nhân chọn ngày bắt đầu, ngày kết thúc và yêu cầu xem thống kê.<br>3. Nếu khoảng ngày hợp lệ, hệ thống tổng hợp số lần mượn theo từng đối tượng và hiển thị danh sách.<br>4. Tác nhân chọn một đối tượng; hệ thống hiển thị các lần tài liệu được mượn của đúng đối tượng trong khoảng ngày đã chọn.<br>5. Tác nhân chọn một dòng ở danh sách vừa xem; hệ thống hiển thị chi tiết phiếu mượn tương ứng. |
| Luồng ngoại lệ | 3a1. Nếu ngày bắt đầu sau ngày kết thúc, thông báo và nhập lại khoảng ngày ở bước 2.<br>3a2. Nếu không có dữ liệu, hiển thị danh sách trống/tổng bằng 0; có thể đổi khoảng ngày ở bước 2.<br>4a3. Nếu đối tượng hoặc dữ liệu chi tiết không còn tồn tại, thông báo và tải lại danh sách; không lấy chi tiết của đối tượng khác. |


Chỉ sáu trường theo lời thầy. Luồng chính giữ nhánh đúng với “Nếu ...”; ngoại lệ nói “Nếu ...” và chỉ chỗ quay lại/kết thúc. Những bước bổ sung làm rõ dữ liệu được ghi ở mục giả thiết cuối file.

<a id="cau2"></a>

## Câu 2 — Lớp phân tích

**Vẽ một biểu đồ cho use case này; toàn đề cần hai biểu đồ. Chưa ghi kiểu thuộc tính, tham số hay kiểu trả về. Không cần viết quá trình phân tích danh từ.**

| Lớp thực thể | Thuộc tính — chỉ tên | Phương thức — chỉ tên | Chú ý |
| --- | --- | --- | --- |
| BanDoc | maBanDoc; hoTen; soDienThoai; email | kiemTraHopLe() |  |
| TheBanDoc | maThe; ngayCap; ngayHetHan; trangThai; banDoc | kiemTraHieuLuc() |  |
| NhanVien | maNhanVien; hoTen; vaiTro | kiemTraQuyen() |  |
| TaiLieu | maTaiLieu; tenTaiLieu; tacGia; nhaXuatBan; namXuatBan; soLuongCon | thongKe(); layPhatSinh() | Mẫu gọn quản lý tài liệu theo mã danh mục và số lượng. Nếu đề quản lý từng bản sao, thêm BanTaiLieu và chuyển mượn/trả sang mã bản sao. |
| PhieuMuon | maPhieuMuon; ngayMuon; hanTra; theBanDoc; nhanVien; dsChiTietMuon | layChiTiet() |  |
| ChiTietMuon | maChiTietMuon; phieuMuon; taiLieu; soLuong; soLuongDaTra | kiemTraCoTheMuon() |  |


| Lớp A | Bội số cạnh A | Quan hệ | Bội số cạnh B | Lớp B | Cách đọc/vẽ |
| --- | --- | --- | --- | --- | --- |
| BanDoc | 1 | association | 1 | TheBanDoc | Đọc: một BanDoc gắn 1 TheBanDoc; một TheBanDoc gắn 1 BanDoc. |
| TheBanDoc | 1 | association | 0..* | PhieuMuon | Đọc: một TheBanDoc gắn 0..* PhieuMuon; một PhieuMuon gắn 1 TheBanDoc. |
| NhanVien | 1 | association | 0..* | PhieuMuon | Đọc: một NhanVien gắn 0..* PhieuMuon; một PhieuMuon gắn 1 NhanVien. |
| PhieuMuon | 1 | composition | 1..* | ChiTietMuon | Thoi đặc tại PhieuMuon; ChiTietMuon là dòng thuộc toàn thể. |
| TaiLieu | 1 | association | 0..* | ChiTietMuon | Đọc: một TaiLieu gắn 0..* ChiTietMuon; một ChiTietMuon gắn 1 TaiLieu. |


![Thống kê tài liệu theo số lần mượn — LopPhanTich](../../HinhAnh/TaiLieuTheoLuotMuon/LopPhanTich.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/LopPhanTich.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Vẽ các lớp → điền tên thuộc tính/phương thức → nối theo bảng → đặt bội số đúng đầu. Nếu gấp, giữ thuộc tính nghiệp vụ chính và ít nhất một phương thức phù hợp mỗi lớp; không bỏ quan hệ/bội số. [Thao tác VP](../../VisualParadigm/VeLop.md).

<a id="cau3a"></a>

## Câu 3a — Trình tự

**Lời thầy cho phép chọn sequence; tài liệu dùng sequence. Mỗi use case có một biểu đồ.**

Đặt từ trái sang phải: actor → `FormTaiLieuTheoLuotMuon` → `TaiLieuTheoLuotMuonController` → các entity nhận thông điệp. Entity chỉ cung cấp dữ liệu cũng có thể không cần lifeline riêng nếu không nhận lời gọi.

| STT | Gửi | Nhận | Phương thức/chữ ký để đối chiếu câu 3b | Kết quả | Khung/điều kiện |
| --- | --- | --- | --- | --- | --- |
| 1 | actor | view | chonKhoangNgay(tuNgay:LocalDate,denNgay:LocalDate):void | — | Ngoài khung |
| 2 | view | controller | xemThongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt; | baoCao | Ngoài khung |
| 3 | controller | TaiLieu | thongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt; | baoCao | opt [từ ngày &lt;= đến ngày] |
| 4 | actor | view | chonDoiTuong(maDoiTuong:String):void | — | Ngoài khung |
| 5 | view | controller | layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;PhieuMuon&gt; | dsPhatSinh | Ngoài khung |
| 6 | controller | TaiLieu | layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;PhieuMuon&gt; | dsPhatSinh | Ngoài khung |
| 7 | actor | view | chonPhatSinh(ma:String):void | — | Ngoài khung |
| 8 | view | controller | xemChiTiet(ma:String):PhieuMuon | chiTiet | Ngoài khung |
| 9 | controller | PhieuMuon | layChiTiet(ma:String):PhieuMuon | chiTiet | Ngoài khung |


Trong ảnh sequence, lời gọi dùng **giá trị/biến tham số**, ví dụ `timKiem(tuKhoa)`; kiểu `String` chỉ ghi trong chữ ký câu 3b. `view` và `controller` trong bảng tương ứng hai tên lớp nêu trên.

Nét liền + đầu tam giác đặc: gọi đồng bộ. Nét đứt + đầu mở: trả kết quả. `loop` bao đoạn lặp người dùng chọn/nhập nhiều dòng; `opt` bao hành vi có điều kiện. Các điều kiện lựa chọn loại loại trừ nhau có thể vẽ hai `opt`, hoặc một `alt` có hai operand. Nhánh lỗi chi tiết xem kịch bản; ảnh tập trung luồng chính và nhánh nghiệp vụ.

![Thống kê tài liệu theo số lần mượn — TrinhTu](../../HinhAnh/TaiLieuTheoLuotMuon/TrinhTu.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/TrinhTu.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Giữ đúng thứ tự gửi–nhận; kiểm tra phương thức nằm ở lớp nhận. Không thêm trả về của hàm `void` cho đủ số mũi tên. [Thao tác VP và ví dụ alt đầy đủ](../../VisualParadigm/VeTrinhTu.md).

<a id="cau3b"></a>

## Câu 3b — Lớp thiết kế

**Từ câu 2, giữ các entity; thêm View và Controller. Bổ sung kiểu thuộc tính, tham số và kiểu trả về. Không ép phải có ba Form.**

| Lớp | Vai trò | Thuộc tính có kiểu | Phương thức có chữ ký |
| --- | --- | --- | --- |
| FormTaiLieuTheoLuotMuon | view | controller:TaiLieuTheoLuotMuonController<br>thongBao:String<br>ketQua:Object | chonKhoangNgay(tuNgay:LocalDate,denNgay:LocalDate):void<br>chonDoiTuong(maDoiTuong:String):void<br>chonPhatSinh(ma:String):void<br>hienThiThongBao(noiDung:String):void<br>hienThiKetQua(duLieu:Object):void |
| TaiLieuTheoLuotMuonController | controller | Không cần thuộc tính nếu controller không giữ trạng thái | xemThongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt;<br>layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;PhieuMuon&gt;<br>xemChiTiet(ma:String):PhieuMuon |
| BanDoc | entity | maBanDoc:String<br>hoTen:String<br>soDienThoai:String<br>email:String | kiemTraHopLe():boolean |
| TheBanDoc | entity | maThe:String<br>ngayCap:LocalDate<br>ngayHetHan:LocalDate<br>trangThai:String<br>banDoc:BanDoc | kiemTraHieuLuc(ngay:LocalDate):boolean |
| NhanVien | entity | maNhanVien:String<br>hoTen:String<br>vaiTro:String | kiemTraQuyen(chucNang:String):boolean |
| TaiLieu | entity | maTaiLieu:String<br>tenTaiLieu:String<br>tacGia:String<br>nhaXuatBan:String<br>namXuatBan:int<br>soLuongCon:int | thongKe(tuNgay:LocalDate,denNgay:LocalDate):List&lt;DongThongKe&gt;<br>layPhatSinh(maDoiTuong:String,tuNgay:LocalDate,denNgay:LocalDate):List&lt;PhieuMuon&gt; |
| PhieuMuon | entity | maPhieuMuon:String<br>ngayMuon:LocalDate<br>hanTra:LocalDate<br>theBanDoc:TheBanDoc<br>nhanVien:NhanVien<br>dsChiTietMuon:List&lt;ChiTietMuon&gt; | layChiTiet(ma:String):PhieuMuon |
| ChiTietMuon | entity | maChiTietMuon:String<br>phieuMuon:PhieuMuon<br>taiLieu:TaiLieu<br>soLuong:int<br>soLuongDaTra:int | kiemTraCoTheMuon():boolean |
| DongThongKe | dto | maDoiTuong:String<br>tenDoiTuong:String<br>giaTri:BigDecimal | layGiaTri():BigDecimal |


Dùng dependency nét đứt từ View đến Controller; từ Controller đến các entity được nó gọi. Các quan hệ thực thể và bội số giữ như câu 2. `Object` ở `ketQua` là chỗ nhận kết quả hiển thị của form; các phương thức nghiệp vụ vẫn có kiểu cụ thể.

![Thống kê tài liệu theo số lần mượn — LopThietKe](../../HinhAnh/TaiLieuTheoLuotMuon/LopThietKe.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/LopThietKe.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Phương thức truy vấn được đặt trên Model/Entity trong phương án luyện này; đó là cách phân trách nhiệm được chọn, không phải quy định mọi ứng dụng Java đều phải làm vậy. Các phương thức không xuất hiện trong sequence vẫn có thể tồn tại như thao tác hỗ trợ của lớp.

<a id="cau4a"></a>

## Câu 4a — ERD

**Ảnh dưới là phần dữ liệu của use case này. Toàn đề phải hợp nhất dữ liệu của cả hai use case trong một ERD.**

| Bảng | Cột và kiểu | Khóa/ràng buộc |
| --- | --- | --- |
| BanDoc | maBanDoc VARCHAR(30)<br>hoTen VARCHAR(100)<br>soDienThoai VARCHAR(100)<br>email VARCHAR(100) | maBanDoc: PK; NOT NULL |
| TheBanDoc | maThe VARCHAR(30)<br>ngayCap DATE<br>ngayHetHan DATE<br>trangThai VARCHAR(100)<br>maBanDoc VARCHAR(30) | maThe: PK; NOT NULL<br>maBanDoc: FK → BanDoc; NOT NULL; UNIQUE |
| NhanVien | maNhanVien VARCHAR(30)<br>hoTen VARCHAR(100)<br>vaiTro VARCHAR(100) | maNhanVien: PK; NOT NULL |
| TaiLieu | maTaiLieu VARCHAR(30)<br>tenTaiLieu VARCHAR(100)<br>tacGia VARCHAR(100)<br>nhaXuatBan VARCHAR(100)<br>namXuatBan INT<br>soLuongCon INT | maTaiLieu: PK; NOT NULL |
| PhieuMuon | maPhieuMuon VARCHAR(30)<br>ngayMuon DATE<br>hanTra DATE<br>maThe VARCHAR(30)<br>maNhanVien VARCHAR(30) | maPhieuMuon: PK; NOT NULL<br>maThe: FK → TheBanDoc; NOT NULL<br>maNhanVien: FK → NhanVien; NOT NULL |
| ChiTietMuon | maChiTietMuon VARCHAR(30)<br>maPhieuMuon VARCHAR(30)<br>maTaiLieu VARCHAR(30)<br>soLuong INT<br>soLuongDaTra INT | maChiTietMuon: PK; NOT NULL<br>maPhieuMuon: FK → PhieuMuon; NOT NULL<br>maTaiLieu: FK → TaiLieu; NOT NULL |


![Thống kê tài liệu theo số lần mượn — ERD](../../HinhAnh/TaiLieuTheoLuotMuon/ERD.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/ERD.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Không tạo bảng cho Form, Controller, List hay DTO báo cáo. Quan hệ 1–N đặt FK ở phía N; N–N cần bảng nối có nghĩa nghiệp vụ. Bội số trong ảnh là ràng buộc khái niệm; FK đơn thuần không tự bảo đảm mỗi chứng từ có ít nhất một dòng.

Ghép theo phiếu đề: lấy hợp các bảng → gộp bảng cùng thực thể → hợp thuộc tính → kiểm tra PK/FK → giữ các ràng buộc trạng thái. [Quy trình ghép](../../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../../VisualParadigm/VeERD.md).

<a id="cau4b"></a>

## Câu 4b — Khung Java

**Đây là khung cú pháp tương ứng câu 3b, chưa phải ứng dụng chạy nghiệp vụ.** Các hàm chưa cài đặt ném `UnsupportedOperationException`; đây là thân hàm hợp lệ cả khi có kiểu trả về, không phải thông báo đã làm thành công. Nếu thầy muốn mẫu có `return`, xem công thức thật `tinhThanhTien()` hoặc mẫu ở [Java](../../TheoCau/Cau4bJava.md).

Mỗi khối dưới tương ứng **một file `.java` riêng** khi biên dịch kiểm tra. Trong bài thi có thể trình bày liên tiếp các lớp có nhãn tên; không bắt tạo file `.java`. Ghép hai use case thì lớp dùng chung chỉ viết một lần, hợp các trường/phương thức cần thiết.

### FormTaiLieuTheoLuotMuon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class FormTaiLieuTheoLuotMuon {
    private TaiLieuTheoLuotMuonController controller;
    private String thongBao;
    private Object ketQua;

    public FormTaiLieuTheoLuotMuon() { }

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

### TaiLieuTheoLuotMuonController.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TaiLieuTheoLuotMuonController {

    public TaiLieuTheoLuotMuonController() { }

    public List<DongThongKe> xemThongKe(LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<PhieuMuon> layPhatSinh(String maDoiTuong, LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public PhieuMuon xemChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### BanDoc.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class BanDoc {
    private String maBanDoc;
    private String hoTen;
    private String soDienThoai;
    private String email;

    public BanDoc() { }

    public boolean kiemTraHopLe() {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### TheBanDoc.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class TheBanDoc {
    private String maThe;
    private LocalDate ngayCap;
    private LocalDate ngayHetHan;
    private String trangThai;
    private BanDoc banDoc;

    public TheBanDoc() { }

    public boolean kiemTraHieuLuc(LocalDate ngay) {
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

    public List<DongThongKe> thongKe(LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }

    public List<PhieuMuon> layPhatSinh(String maDoiTuong, LocalDate tuNgay, LocalDate denNgay) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### PhieuMuon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class PhieuMuon {
    private String maPhieuMuon;
    private LocalDate ngayMuon;
    private LocalDate hanTra;
    private TheBanDoc theBanDoc;
    private NhanVien nhanVien;
    private List<ChiTietMuon> dsChiTietMuon = new ArrayList<>();

    public PhieuMuon() { }

    public PhieuMuon layChiTiet(String ma) {
        // Khung cú pháp bài thi; chưa cài xử lý nghiệp vụ/CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

### ChiTietMuon.java

```java
import java.util.List;
import java.util.ArrayList;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.math.BigDecimal;

public class ChiTietMuon {
    private String maChiTietMuon;
    private PhieuMuon phieuMuon;
    private TaiLieu taiLieu;
    private int soLuong;
    private int soLuongDaTra;

    public ChiTietMuon() { }

    public boolean kiemTraCoTheMuon() {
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
| view | FormTaiLieuTheoLuotMuon |
| controller | TaiLieuTheoLuotMuonController |
| entity | BanDoc, TheBanDoc, NhanVien, TaiLieu, PhieuMuon, ChiTietMuon |
| dto | DongThongKe — kết quả truy vấn, không phải bảng |


![Thống kê tài liệu theo số lần mượn — BieuDoGoi](../../HinhAnh/TaiLieuTheoLuotMuon/BieuDoGoi.png)

[Xem SVG để phóng to](../../HinhAnh/TaiLieuTheoLuotMuon/BieuDoGoi.png). Ảnh là ví dụ đã điền tên, dựng bằng mã theo phong cách tài liệu mẫu.


Khi ghép toàn đề: đưa Form/Controller của cả hai use case vào các gói tương ứng, entity dùng chung giữ một bản. Nối dependency theo lớp dùng thật. [Thao tác VP](../../VisualParadigm/VeGoi.md).

<a id="cau5b"></a>

## Câu 5b — Triển khai

Dùng mẫu J2EE ba tầng: máy khách/trình duyệt → máy chủ ứng dụng J2EE → máy chủ CSDL. Hai use case cùng hệ thống thường dùng chung kiến trúc này; không vẽ ba máy mang tên View, Controller, Entity.

![Triển khai J2EE dùng chung](../../HinhAnh/DungChung/TrienKhaiJ2EE.png)

Đổi tên hệ thống và nhóm người dùng theo phiếu đề. [Hướng dẫn đầy đủ](../../TheoCau/Cau5bTrienKhai.md) · [Thao tác VP](../../VisualParadigm/VeTrienKhai.md). Ghi chép lời thầy về số biểu đồ triển khai chưa chắc chắn; chọn một biểu đồ cho kiến trúc chung là phương án mô hình hóa của bộ tài liệu, không phải lời thầy đã xác nhận.

## Những lựa chọn phải giữ và điểm dễ mất điểm

- Công thức chỉ tiêu: COUNT(DISTINCT maPhieuMuon) theo maTaiLieu, lọc ngayMuon. Một phiếu chứa nhiều bản cùng tài liệu vẫn là một lần mượn tài liệu đó.
- DongThongKe là DTO kết quả tổng hợp, có maDoiTuong, tenDoiTuong, giaTri. Không tạo bảng DongThongKe trong ERD và không bắt đưa DTO vào lớp thực thể câu 2.
- Mẫu dùng phương thức truy vấn trên Model/Entity để bám View–Controller–Entity. Khi triển khai thật có thể tách lớp truy cập dữ liệu; bài thi này không ép thêm DAO.
- Ngày kết thúc được hiểu bao gồm cả ngày: với timestamp dùng >= đầu ngày bắt đầu và < đầu ngày kế tiếp sau ngày kết thúc.
- Nếu đề muốn tổng số bản mượn thì mới SUM(soLuong). Không đồng nhất số lượt với số bản.
- Chi tiết từng lần được lấy qua ChiTietMuon rồi đến PhieuMuon; danh sách lần phát sinh giữ mã phiếu để mở chi tiết.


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

[Mã PlantUML lớp phân tích](../../MaNguonBieuDo/TaiLieuTheoLuotMuon/LopPhanTich.puml) · [Mã PlantUML trình tự](../../MaNguonBieuDo/TaiLieuTheoLuotMuon/TrinhTu.puml) · [Mã DOT ERD](../../MaNguonBieuDo/TaiLieuTheoLuotMuon/ERD.dot)
