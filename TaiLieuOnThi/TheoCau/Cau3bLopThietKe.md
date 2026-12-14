# Câu 3b — Từ phân tích sang lớp thiết kế

[Trang bắt đầu](../BatDau.md) · [Thao tác VP](../VisualParadigm/VeLop.md) · [Java](Cau4bJava.md)

## Kết quả cần có

Hai biểu đồ thiết kế cho hai use case, có View–Controller–Entity, thuộc tính có kiểu và phương thức có tham số/kiểu trả về. Không vẽ lại câu 2 rồi chỉ đổi tiêu đề.

## Quy trình sáu bước

1. Giữ các entity/quan hệ của câu 2.
2. Thêm một Form chức năng và một Controller điều phối theo mẫu. Chỉ tách thêm khi cần; không ép ba Form cho mọi bài.
3. Thêm kiểu vào các thuộc tính thực thể.
4. Dựa bảng sequence: mỗi lời gọi vào lớp nào phải có phương thức tương ứng ở lớp đó.
5. Ghi tên và kiểu tham số, kiểu trả về. Phương thức không trả dữ liệu dùng `void`.
6. Nối View → Controller và Controller → Entity bằng dependency; giữ association/composition/bội số giữa entity.

## Mẫu đọc/viết

```text
TaiLieu
- maTaiLieu : String
- tenTaiLieu : String
+ timTheoTen(tuKhoa : String) : List<TaiLieu>
+ layChiTiet(ma : String) : TaiLieu

TraCuuTaiLieuController
+ timKiem(tuKhoa : String) : List<TaiLieu>
+ xemChiTiet(ma : String) : TaiLieu
```

`+` ở đầu dòng trên là public, `-` là private. Dấu cộng này là ký hiệu UML, không phải ký tự phải chép vào Java.

![Thiết kế tra cứu](../HinhAnh/TraCuuDanhMuc/LopThietKe.png)

## Phân trách nhiệm

| Lớp | Giữ gì/làm gì | Tránh |
| --- | --- | --- |
| Form | Dữ liệu nhập/hiển thị, tham chiếu controller, sự kiện thao tác | Tự tính mọi quy tắc nghiệp vụ/SQL |
| Controller | Điều phối các bước, nhận yêu cầu, trả kết quả | Trở thành một bảng ERD |
| Entity | Dữ liệu nghiệp vụ, quy tắc trên đối tượng; truy vấn mô hình theo phương án mẫu | Chứa tên nút, tọa độ giao diện |
| DTO báo cáo | Các cột tổng hợp, thông tin hiển thị kết quả | Mặc định có bảng lưu riêng |

Các file mẫu khai báo truy vấn trên Model/Entity để giữ ba vai trò lời thầy yêu cầu. Một thiết kế tách DAO/repository có thể hợp lý ở dự án thật nhưng không phải bước bắt buộc của bài thi này.

## Đổi thuộc tính quan hệ

```text
PhieuNhap
- nhaCungCap : NhaCungCap
- dsChiTietPhieuNhap : List<ChiTietPhieuNhap>
```

Đây là tham chiếu OO. Khi sang ERD: giữ FK `maNhaCungCap` tại PhieuNhap; các chi tiết có FK `maPhieuNhap`. Không tạo cột `List<ChiTietPhieuNhap>`.

## Khi thiếu thời gian

Ưu tiên các thuộc tính chính và những phương thức sequence gọi; ghi đủ chữ ký của chúng. Getter/setter và điều khiển giao diện chi tiết không được ưu tiên hơn quan hệ, kiểu, tham số và kết quả. Đừng bỏ Controller hoặc quên kiểu trả về rồi dành thời gian căn màu.

## Tự kiểm

Lấy từng mũi tên trong sequence và chỉ vào phương thức ở lớp nhận. Nếu không tìm thấy, bổ sung hoặc sửa tên ngay. Sau đó chuyển cùng bộ chữ ký sang Java; không đổi `List<T>` thành một `T` mà không đổi luồng.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau3b) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau3b) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau3b) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau3b) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau3b) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau3b) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau3b) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau3b) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau3b) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau3b) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau3b) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau3b) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau3b) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau3b) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau3b) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau3b) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau3b) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau3b) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau3b) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau3b) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau3b) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau3b) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau3b) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau3b) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau3b) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau3b) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau3b) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau3b) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau3b) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau3b) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau3b) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau3b) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau3b) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau3b) |
