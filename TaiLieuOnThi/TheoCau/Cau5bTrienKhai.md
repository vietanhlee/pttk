# Câu 5b — Triển khai J2EE ba tầng

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeTrienKhai.md)

## Mẫu dùng chung

![J2EE ba tầng](../HinhAnh/DungChung/TrienKhaiJ2EE.png)

[Mở ảnh PNG](../HinhAnh/DungChung/TrienKhaiJ2EE.png)

| Tầng | Node/nơi chạy | Thành phần bên trong |
| --- | --- | --- |
| Client | Máy khách | Trình duyệt, giao diện HTML/CSS/JavaScript |
| Application | Máy chủ ứng dụng | Môi trường J2EE; web container Servlet/JSP và xử lý nghiệp vụ |
| Data | Máy chủ dữ liệu | DBMS và cơ sở dữ liệu gồm các bảng câu 4a |

Máy khách liên lạc với ứng dụng qua HTTP/HTTPS; ứng dụng truy cập CSDL qua JDBC/SQL. Với mô hình bài thi này có thể dùng HTTPS và JDBC/SQL làm nhãn kết nối. Không bắt thêm firewall/router/cân bằng tải nếu đề không yêu cầu.

## Vẽ theo năm bước

1. Tạo ba Node theo ba tầng trên.
2. Đặt execution environment phù hợp trong từng node: trình duyệt, J2EE server, DBMS.
3. Đặt phần mềm/dữ liệu được triển khai vào môi trường tương ứng. Nếu dùng artifact, đặt artifact `.war` ở máy chủ ứng dụng và schema/database ở máy chủ dữ liệu; không dùng hình actor thay node.
4. Nối communication path: client–application, application–data; ghi giao thức.
5. Đổi tên hệ thống và nhóm người dùng theo phiếu đề. Hai loại người dùng có thể là hai máy khách nối cùng ứng dụng, hoặc một node “máy khách của ...”.

Trong ảnh mẫu, các dòng tên phần mềm trong execution environment dùng để mô tả nơi chạy, không phải khẳng định mọi entity là một dịch vụ web độc lập. Không cần thêm EJB nếu đề không bắt một cấu trúc container cụ thể.

## MVC và ba tầng triển khai khác nhau

View–Controller–Entity mô tả trách nhiệm phần mềm. Client–Application–Data mô tả nơi phần mềm/dữ liệu vận hành. Controller và các entity có thể cùng thuộc mã ứng dụng ở máy chủ; dữ liệu của entity được lưu ở DBMS. Không đặt mỗi nhóm MVC lên một máy để đủ “ba tầng”.

## Một hay hai biểu đồ?

Ghi chép trong `HuongDanLamBai.md` tự lưu ý phần câu 5b chưa chắc chính xác. Bộ tài liệu chọn **một biểu đồ cho kiến trúc chung của hệ thống** khi hai chức năng cùng dùng ứng dụng/CSDL. Hai quy trình nghiệp vụ khác nhau không tự tạo ra hai kiến trúc.

Chỉ tách khi đề thực sự nêu cách triển khai khác cần thể hiện riêng. Nếu cần nhấn hai loại máy khách, thêm hai node client trong cùng hình thường rõ hơn việc vẽ lại toàn bộ kiến trúc.

## Tên cần thay theo nghiệp vụ

| Hệ thống | Tên ứng dụng/CSDL có thể dùng |
| --- | --- |
| Thư viện | `LibMan`, `LibManDB` |
| Siêu thị điện máy | `QLST`, `QLSTDB` |
| Rạp phim | `CineMan`, `CineManDB` |
| Nhà hàng | `RestMan`, `RestManDB` |
| Gara | `GaraMan`, `GaraManDB` |
| Bán hàng trực tuyến | `ShopMan`, `ShopManDB` |

Các tên DB là quy ước để vẽ, không phải tên bắt buộc được ngân hàng cung cấp. Không mang nguyên nhãn Spring Boot trong hình BTL sang câu yêu cầu J2EE nếu chưa giải thích kiến trúc.

## Tự kiểm

Đủ client/app/data? J2EE thể hiện ở máy chủ ứng dụng? CSDL ở máy chủ dữ liệu? Không cho trình duyệt gọi trực tiếp DB? Hai chức năng đều chạy được trên kiến trúc đã vẽ? Nếu đạt, chuyển sang kiểm tra toàn bài; không cần làm thêm sơ đồ mạng chi tiết.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau5b) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau5b) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau5b) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau5b) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau5b) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau5b) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau5b) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau5b) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau5b) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau5b) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau5b) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau5b) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau5b) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau5b) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau5b) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau5b) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau5b) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau5b) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau5b) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau5b) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau5b) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau5b) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau5b) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau5b) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau5b) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau5b) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau5b) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau5b) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau5b) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau5b) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau5b) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau5b) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau5b) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau5b) |
