# Câu 3a — Biểu đồ trình tự

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeTrinhTu.md)

## Kết quả cần có

Hai biểu đồ, mỗi use case một biểu đồ. Ngân hàng ghi biểu đồ giao tiếp; theo lời thầy có thể chọn trình tự hoặc cộng tác và ưu tiên trình tự. Tài liệu dùng sequence; không gọi sequence và communication là cùng một loại UML.

## Lấy nội dung từ đâu?

```text
Kịch bản: người dùng nhập/chọn gì, hệ thống xử lý và trả gì
    ↓
Actor → Form → Controller → các Entity cần dữ liệu/hành vi
    ↓
Phương thức ở lớp nhận → chữ ký trong câu 3b → khung Java
```

File nhóm đã có bảng thông điệp. Khi luyện, chuyển từng dòng bảng thành mũi tên, giữ đúng lớp gửi/nhận và thứ tự. Không cần tự nghĩ thêm một controller cho từng nút.

## Bảy bước vẽ

1. Đặt actor bên trái; tiếp theo Form, Controller và các Entity nhận lời gọi.
2. Ghi tên lớp hoặc `tenDoiTuong:TenLop`, nhất quán với câu 3b. Dùng stereotype boundary/control/entity nếu phiên bản VP hỗ trợ cách trình bày đó.
3. Vẽ thao tác người dùng tới Form.
4. Form gọi Controller; Controller gọi Entity để truy vấn/kiểm tra/lưu.
5. Cho lời gọi con xử lý xong rồi mới trả kết quả của lời gọi ngoài.
6. Bao đúng đoạn lặp/điều kiện bằng `loop`, `opt`, `alt`.
7. Kiểm tra luồng cuối: có hiển thị chi tiết, lưu, in hoặc đổi trạng thái như kịch bản chưa?

## Thứ tự trả kết quả phải đúng

```text
Form → Controller: timKiem(tuKhoa)
Controller → TaiLieu: timTheoTen(tuKhoa)
TaiLieu --> Controller: danhSach
Controller --> Form: danhSach
```

Không để Controller trả danh sách cho Form trước khi gọi entity lấy dữ liệu. Số 1, 2, 3 ở bảng thông điệp trong file nhóm đánh số **lời gọi**; các mũi tên return chen giữa theo thứ tự xử lý.

![Tra cứu tài liệu](../HinhAnh/TraCuuDanhMuc/TrinhTu.png)

## Chọn loại thông điệp và khung

| Thành phần | Ý nghĩa | Cách dùng trong bài |
| --- | --- | --- |
| Synchronous message | Gọi, chờ xử lý | Nét liền, đầu đặc; dùng cho phần lớn lời gọi |
| Reply/return | Trả kết quả | Nét đứt, đầu mở, hướng về bên gọi |
| Asynchronous message | Gửi không chờ | Không dùng thay thế chỉ vì đường đẹp; đề không bắt thì không cần |
| Self message | Đối tượng gọi chính nó | Chỉ khi thật sự có bước nội bộ cần thể hiện |
| Create | Tạo đối tượng mới tại thời điểm đó | Không bắt buộc có trong mọi sequence |
| `loop [còn dòng]` | Lặp nhiều lần | Bao thao tác người dùng chọn/nhập và phần hệ thống xử lý mỗi dòng |
| `opt [có thẻ]` | Có điều kiện thì chạy | Không có thẻ thì bỏ qua, tiếp tục luồng |
| `alt [hợp lệ] / [else]` | Chọn một nhánh | Operand riêng cho thành công và lỗi |

Người dùng thực hiện lặp nhiều lần vẫn dùng `loop` được. Đó không chỉ là vòng lặp nội bộ trong code. Guard nằm trong ngoặc vuông; không viết mọi nhánh bằng chữ rải ngoài khung.

![Hai nhánh alt](../HinhAnh/DungChung/TrinhTuAlt.png)

## Các trường hợp dễ thiếu đoạn

| Nhóm | Phải giữ |
| --- | --- |
| Tra cứu | Tìm danh sách **và** chọn mã/xem chi tiết |
| Nhập | Thêm NCC/danh mục nếu chưa có; lặp dòng; xác nhận lưu/in |
| Đặt món | Chọn DatBan trước vòng lặp món |
| Vé | Phim → suất → ghế; thẻ tùy chọn; kiểm tra ghế lúc chốt |
| Thống kê phim | Phim → suất chiếu → hóa đơn |
| Thống kê khách | Đúng số cấp xem sâu theo đề; 12/17 không giống 24/30/36 hoàn toàn |

## Giữ hình gọn

Một Form có thể nhận nhiều thao tác; chỉ tách Form khi có màn hình/trách nhiệm cần tách. Không thêm chi tiết Swing, `JButton`, `ActionEvent`, SQL hay DAO vào sequence này chỉ vì mẫu CNPM từng dùng. Không bắt vẽ mũi tên return cho mọi hàm void.

Ảnh trong file nhóm tập trung luồng chính và nhánh nghiệp vụ. Khi luyện đủ thời gian, thêm alt báo lỗi tương ứng kịch bản ở vị trí kiểm tra quan trọng; không phải thêm tất cả lỗi kỹ thuật có thể tưởng tượng.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau3a) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau3a) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau3a) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau3a) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau3a) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau3a) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau3a) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau3a) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau3a) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau3a) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau3a) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau3a) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau3a) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau3a) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau3a) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau3a) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau3a) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau3a) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau3a) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau3a) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau3a) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau3a) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau3a) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau3a) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau3a) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau3a) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau3a) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau3a) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau3a) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau3a) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau3a) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau3a) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau3a) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau3a) |
