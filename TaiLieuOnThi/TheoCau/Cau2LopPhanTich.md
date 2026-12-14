# Câu 2 — Hai biểu đồ lớp thực thể ở mức phân tích

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeLop.md) · [Bảng thuộc tính](../DungChung/BangThuocTinhVaPhuongThuc.md)

## Theo đúng lời thầy

Vẽ hai biểu đồ, mỗi use case một biểu đồ. Có thể thể hiện luôn phần xác định lớp bằng hình, không cần viết bài phân tích danh từ. **Chỉ tên thuộc tính/phương thức; chưa cần kiểu, tham số hoặc kiểu trả về.** Cần đủ nội dung chính, đúng quan hệ/bội số; nếu gấp, ít nhất một phương thức phù hợp mỗi lớp.

## Quy trình làm nhanh

1. Lấy danh sách entity đã chuẩn bị trong mẫu nhóm/phiếu đề.
2. Xếp theo vai trò: chủ thể/đối tác → chứng từ → chi tiết → danh mục. Tra cứu một danh mục có thể chỉ cần một lớp.
3. Điền các thuộc tính đã chọn trong phiếu đề, bỏ phần `:kiểu`.
4. Điền phương thức dạng `timTheoTen()`, `tinhThanhTien()`; bỏ danh sách tham số và kiểu trả về.
5. Nối theo bảng quan hệ của mẫu; đặt bội số ở đúng đầu.
6. Đọc lại từng quan hệ bằng hai câu ngược chiều.

## Đọc bội số để không đặt ngược

```text
PhieuNhap  "1" ◆──────── "1..*" ChiTietPhieuNhap
TaiLieu    "1" ───────── "0..*" ChiTietPhieuNhap
```

- Một phiếu nhập đã xác nhận có từ một dòng trở lên. Một dòng thuộc đúng một phiếu.
- Một tài liệu có thể chưa từng được nhập hoặc có nhiều dòng nhập. Một dòng nhập nói về đúng một tài liệu.
- Con số cạnh lớp nào đếm số đối tượng của lớp đó khi cố định một đối tượng ở đầu bên kia.

| Bội số | Cách đọc | Dùng khi |
| --- | --- | --- |
| `1` | Đúng một | Mỗi dòng phải gắn một chứng từ |
| `0..1` | Không hoặc một | Đơn chưa phân công người giao; khách lẻ không có hồ sơ |
| `0..*` | Không hoặc nhiều | Danh mục chưa phát sinh giao dịch; các giao dịch theo thời gian |
| `1..*` | Ít nhất một | Chứng từ **đã xác nhận** phải có dòng |

Không lấy bội số của phiếu đã xác nhận để kết luận phiếu nháp trong sequence luôn có sẵn dòng.

## Chọn quan hệ

| Quan hệ | Khi dùng | Ký hiệu |
| --- | --- | --- |
| Association | Có liên hệ nghiệp vụ, không khẳng định vòng đời | Đường liền |
| Composition | Chi tiết thuộc một toàn thể, không dùng độc lập với chứng từ/cấu hình | Thoi đặc ở **toàn thể** |
| Aggregation | Quan hệ toàn thể–bộ phận yếu khi cần diễn đạt | Thoi rỗng; không phải mọi quan hệ đều cần |
| Generalization | “Là một loại của” và thực sự dùng tính kế thừa | Tam giác rỗng phía cha |
| Dependency | Lớp dùng lớp khác trong thiết kế | Nét đứt, mũi tên về lớp được dùng; không thay association thực thể |

Không ép composition chỉ vì quan hệ là 1–N. Nhà cung cấp–phiếu nhập thường là association; xóa nhà cung cấp không có nghĩa xóa lịch sử nhập.

![Lớp nhập tài liệu](../HinhAnh/NhapTuNhaCungCap/LopPhanTich.png)

## Lớp nào không đưa vào câu 2?

Form/Controller thuộc câu 3b. DTO báo cáo là kết quả tính toán, không phải thực thể lưu trữ bắt buộc. Actor chỉ thành lớp nếu hệ thống cần dữ liệu của người đó để thực hiện chức năng; không cứ có hình người là thêm một bảng/lớp người dùng.

## Các lỗi cần tránh

- Mọi lớp đều chỉ có `id`, `ten` dù cần ngày, trạng thái, giá và số lượng.
- Đặt số lượng giao dịch ở danh mục thay vì chi tiết.
- Đặt danh sách nhiều món vào một thuộc tính chuỗi.
- Vẽ dòng chứng từ nhưng không nối đến đối tượng danh mục.
- Dùng duy nhất một bộ bốn lớp cho mọi nhóm.

Sau khi vẽ xong, dùng chính các entity này để làm câu 3b và ERD; không nghĩ lại một bộ tên mới.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau2) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau2) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau2) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau2) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau2) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau2) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau2) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau2) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau2) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau2) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau2) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau2) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau2) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau2) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau2) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau2) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau2) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau2) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau2) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau2) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau2) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau2) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau2) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau2) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau2) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau2) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau2) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau2) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau2) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau2) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau2) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau2) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau2) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau2) |
