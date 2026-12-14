# Câu 5a — Gói các lớp đã thiết kế

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeGoi.md)

## Dựa vào câu 3 nghĩa là gì?

Lấy **các lớp thực sự có trong hai biểu đồ thiết kế câu 3b** để tổ chức thành gói. Không quay về phần giới thiệu hệ thống rồi thêm toàn bộ chức năng chưa được hỏi.

| Package | Lấy lớp nào? |
| --- | --- |
| `view` | Form của cả hai use case |
| `controller` | Controller của cả hai use case |
| `entity` | Hợp các thực thể; lớp dùng chung giữ một bản |
| `dto` nếu có | Kết quả báo cáo; là nhóm hỗ trợ, không phải một tầng triển khai mới |

Nếu muốn gọn đúng ba gói, có thể đặt DTO trong nhóm model cùng entity và ghi rõ DTO không lưu CSDL; phải giữ cùng cách gọi ở các hình. Bộ mẫu tách `dto` để dễ phân biệt dữ liệu tính toán với thực thể.

## Các bước

1. Lập ba danh sách View, Controller, Entity bằng bảng trong phiếu đề.
2. Vẽ ba package mang tên tương ứng.
3. Đặt các lớp vào bên trong, mỗi lớp một lần.
4. Nối dependency từ gói dùng đến gói được dùng: `view → controller`, `controller → entity`; có DTO thì thể hiện nơi dùng DTO.
5. So hai thiết kế: không bỏ Form của use case A hoặc thực thể dùng cho thống kê ở use case B.

![Ví dụ gói nhập](../HinhAnh/NhapTuNhaCungCap/BieuDoGoi.png)

Ảnh trên là một use case. Bài thi cần thêm Form/Controller của use case còn lại và hợp danh sách entity theo phiếu đề. [Đề 3 xuyên suốt](../DeMau/De03MauXuyenSuot.md) có danh sách toàn bài.

## Quan hệ nào?

Dependency: nét đứt, đầu mở hướng tới gói được sử dụng. Không dùng composition để nối các tầng chỉ vì chúng cùng nằm trong hệ thống. Không đổi package thành hình khối máy chủ; phần đó thuộc câu 5b.

## Phần có thể tiết kiệm thời gian

Trong package có thể chỉ hiện tên lớp, không chép lại toàn bộ thuộc tính/phương thức câu 3b. Dùng lại model element đã có nếu thao tác VP cho phép; tránh tạo thêm lớp cùng tên khác định danh một cách vô ý.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau5a) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau5a) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau5a) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau5a) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau5a) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau5a) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau5a) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau5a) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau5a) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau5a) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau5a) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau5a) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau5a) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau5a) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau5a) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau5a) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau5a) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau5a) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau5a) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau5a) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau5a) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau5a) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau5a) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau5a) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau5a) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau5a) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau5a) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau5a) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau5a) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau5a) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau5a) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau5a) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau5a) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau5a) |
