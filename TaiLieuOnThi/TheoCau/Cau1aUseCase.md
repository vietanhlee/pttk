# Câu 1a — Vẽ use case có include/extend

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeUseCase.md) · [Kịch bản](Cau1bKichBan.md)

## Kết quả cần có

Đủ hai chức năng đề chọn, actor tương ứng và các use case con có nghĩa. Có thể đặt trong một biên hệ thống chung. Hai hình riêng vẫn phải ghi rõ chức năng/phạm vi và tên hệ thống.

## Làm theo sáu bước

1. Chép hai mục tiêu ở câu 1a, giữ đúng ai làm gì.
2. Vẽ actor ngoài biên; viết tên vai trò: bạn đọc, khách hàng, nhân viên, quản lý.
3. Vẽ hai ellipse chính: động từ + đối tượng nghiệp vụ.
4. Chọn 2–4 phần việc có nghĩa từ file nhóm; không phải giới hạn bắt buộc, chức năng dài có thể cần thêm.
5. Nối include cho phần được dùng; chỉ thêm extend khi thực sự có điều kiện phát sinh.
6. So bảng kịch bản: mọi phần phân rã phải có căn cứ trong luồng; mũi tên use case không diễn tả trước–sau.

## Chọn loại đường nối

| Ý nghĩa | Loại | Hướng |
| --- | --- | --- |
| Actor tham gia chức năng | Association, đường liền | Thường không cần mũi tên |
| Chức năng dùng một phần việc đã tách | `«include»`, nét đứt, đầu mở | UC chính → UC được dùng |
| Thêm hành vi khi có điều kiện | `«extend»`, nét đứt, đầu mở | UC thêm → UC cơ sở |
| Vai trò/chức năng thực sự chuyên biệt hóa | Generalization, tam giác rỗng | Con → cha; chỉ dùng khi có căn cứ |

Ví dụ nhập tài liệu:

```text
Nhập tài liệu ──«include»──> Tìm và chọn nhà cung cấp
Thêm nhà cung cấp ──«extend»──> Tìm và chọn nhà cung cấp
                              [chưa có nhà cung cấp]
```

Điều kiện “chưa có” gắn vào extend, không biến thêm nhà cung cấp thành phần bắt buộc trong mọi lần nhập.

![Ví dụ nhập tài liệu](../HinhAnh/NhapTuNhaCungCap/UseCase.png)

## Chọn phần việc theo nhóm

| Dạng | Phần thường tách | Nhánh có điều kiện |
| --- | --- | --- |
| Tra cứu | Tìm danh sách; xem chi tiết | Không bắt có extend nếu không có hành vi tùy chọn |
| Đăng ký/thêm | Nhập thông tin; kiểm tra và lưu | Không tự thêm kích hoạt email |
| Sửa | Tìm/chọn; cập nhật | Không gọi thêm mới là bước bắt buộc |
| Nhập | Chọn NCC; chọn danh mục; lập phiếu; in | Thêm NCC/danh mục khi chưa có |
| Đặt nhiều dòng | Chọn đối tượng/số lượng; xác nhận | Theo đề, không tự thêm thanh toán |
| Vé | Phim/suất; ghế; thanh toán/lập vé | Mã thẻ thành viên nếu có |
| Hẹn/đặt bàn | Ngày giờ; ghi nhận; bàn trống nếu đề có | Không thêm kiểm tra kỹ thuật viên rảnh vào lịch hẹn đơn giản |
| Mượn/trả | Xác định thẻ; chọn tài liệu; lập phiếu | Phạt khi hỏng/chậm ở trả |
| Thống kê | Khoảng ngày; tổng hợp; xem sâu | Xem sâu đã yêu cầu là phần chức năng, không mặc định là extend chỉ vì người dùng chọn dòng |

## Không mất thời gian vào đâu?

- Không phân rã từng ô nhập, từng click thành ellipse.
- Không thêm đăng nhập vào mọi nhánh nếu đã là tiền điều kiện.
- Không ép mỗi UC chính phải có đủ cả include và extend.
- Không nối tất cả use case con thành một chuỗi mũi tên theo thời gian.

## Kiểm tra trước khi chuyển câu

Đúng actor? Đúng hai mục tiêu? Include hướng tới phần được dùng? Extend hướng về cơ sở? Tên hành vi có trong kịch bản? Nếu đúng, chuyển sang kịch bản; đừng dành thêm thời gian chỉ để tăng số ellipse.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau1a) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau1a) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau1a) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau1a) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau1a) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau1a) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau1a) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau1a) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau1a) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau1a) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau1a) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau1a) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau1a) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau1a) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau1a) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau1a) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau1a) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau1a) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau1a) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau1a) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau1a) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau1a) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau1a) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau1a) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau1a) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau1a) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau1a) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau1a) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau1a) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau1a) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau1a) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau1a) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau1a) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau1a) |
