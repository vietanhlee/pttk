# Câu 4a — ERD chung cho cả hai use case

[Trang bắt đầu](../BatDau.md) · [Ghép hai use case](../DungChung/GhepHaiUseCase.md) · [Thao tác VP](../VisualParadigm/VeERD.md)

## Kết quả cần có

Một ERD chứa dữ liệu đủ phục vụ cả hai chức năng, có bảng, PK, FK và kiểu dữ liệu. Mỗi phiếu đề trong `TheoNghiepVu` đã có ảnh ERD hợp nhất và bảng khóa để bạn dựa vào vẽ.

## Chuyển từ entity sang bảng

| Ở mô hình OO | Sang mô hình quan hệ |
| --- | --- |
| Entity có định danh | Một bảng với PK phù hợp |
| Thuộc tính vô hướng | Một cột có kiểu |
| Tham chiếu một đối tượng | FK tới PK của bảng đó |
| `List<ChiTiet>` | Các dòng trong bảng chi tiết với FK tới bảng chủ |
| Quan hệ 1–N | FK ở phía N |
| Quan hệ N–N | Bảng nối; hai FK, thêm thuộc tính của mối liên hệ |
| Quan hệ 1–0..1 | FK kèm UNIQUE ở phía được chọn; nullability theo ngữ nghĩa |
| Phương thức | Không biến thành cột |
| Form, Controller, DTO tính toán | Không mặc định là bảng |

## Ví dụ đã ghép

![ERD Đề 3](../HinhAnh/TheoDe/De03/ERD.png)

```text
NhaCungCap(maNhaCungCap PK, ...)
NhanVien(maNhanVien PK, ...)
TaiLieu(maTaiLieu PK, ...)
PhieuNhap(maPhieuNhap PK, ngayNhap, maNhaCungCap FK, maNhanVien FK, tongTien)
ChiTietPhieuNhap(maChiTiet PK, maPhieuNhap FK, maTaiLieu FK, soLuong, donGia)
```

Trong mẫu dùng PK riêng cho chi tiết để đọc/vẽ dễ. Có thể dùng khóa ghép nếu phù hợp quy tắc một đối tượng xuất hiện một lần trong chứng từ; không đổi kiểu khóa giữa các phần mà không điều chỉnh FK.

## Đọc chân quạ

| Ký hiệu | Nghĩa |
| --- | --- |
| Hai vạch `||` | Đúng một |
| Tròn + vạch `o|` | Không hoặc một |
| Vạch + chân quạ | Một hoặc nhiều |
| Tròn + chân quạ | Không hoặc nhiều |

Các ảnh của bộ tài liệu ghi thêm bội số bằng số để dễ kiểm tra. Khi vẽ trong VP, chọn min/max ở hai đầu phù hợp; không cần tạo thêm cột chứa số bội số.

## Ràng buộc phải nhớ theo dạng

| Dạng | Ràng buộc cần thể hiện/ghi chú |
| --- | --- |
| Phiếu nhiều dòng | Chi tiết có FK chứng từ; ít nhất một dòng là quy tắc khi xác nhận |
| Bán ghế | Cặp suất + ghế không được bán trùng; không UNIQUE chỉ mã ghế |
| Lịch chiếu | Khoảng thời gian của cùng phòng không chồng lấn; UNIQUE giờ bắt đầu chưa đủ |
| Đặt bàn | Kiểm tra thời gian/lượt; không UNIQUE cả ngày nếu cho đặt nhiều ca |
| Combo | Cặp combo + món duy nhất nếu mẫu không cho trùng món |
| Độc giả–thẻ | 1–1 hiện hành hoặc 1–N lịch sử, chọn một phương án và giữ nhất quán |
| Báo cáo | Dùng dữ liệu nguồn; tổng hợp không tự tạo bảng ThongKe |

Các ràng buộc liên dòng/liên khoảng không được bảo đảm chỉ bằng FK. Trong bài thi, ghi note ngắn khi không cần thể hiện toàn bộ câu lệnh SQL.

## Trình tự làm gọn

Lấy ảnh ERD của phiếu đề → tạo toàn bộ bảng và PK → nhập cột → nối quan hệ để tạo/kiểm FK → đặt bội số/nullability → ghi note ràng buộc đặc thù. Không tạo hai bảng TaiLieu vì có hai use case; không nối MonAn với NguyenLieu nếu đề không hỏi công thức món.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau4a) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau4a) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau4a) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau4a) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau4a) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau4a) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau4a) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau4a) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau4a) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau4a) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau4a) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau4a) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau4a) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau4a) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau4a) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau4a) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau4a) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau4a) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau4a) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau4a) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau4a) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau4a) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau4a) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau4a) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau4a) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau4a) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau4a) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau4a) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau4a) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau4a) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau4a) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau4a) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau4a) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau4a) |
