# Câu 4b — Khung Java từ lớp thiết kế

[Trang bắt đầu](../BatDau.md) · [Lớp thiết kế](Cau3bLopThietKe.md)

## Phải viết đến đâu?

Theo lời thầy: khai báo các lớp, thuộc tính private, phương thức public có tham số/kiểu trả về và thân hợp lệ. Có thể viết trực tiếp trong bài nộp; không bắt tạo dự án Java hoặc ứng dụng hoàn chỉnh. Dùng các lớp thiết kế đã chọn, hợp lớp dùng chung một lần.

## Bảng đổi UML → Java

| UML | Java |
| --- | --- |
| `TaiLieu` | `public class TaiLieu { ... }` |
| `- maTaiLieu : String` | `private String maTaiLieu;` |
| `+ timTheoTen(tuKhoa:String):List<TaiLieu>` | `public List<TaiLieu> timTheoTen(String tuKhoa) { ... }` |
| `+ capNhatTrangThai(trangThai:String):void` | `public void capNhatTrangThai(String trangThai) { ... }` |
| `- dsDong : List<ChiTietPhieuNhap>` | `private List<ChiTietPhieuNhap> dsDong = new ArrayList<>();` |
| `- nhaCungCap : NhaCungCap` | `private NhaCungCap nhaCungCap;` |

Tên tham số đứng trước kiểu trong UML, nhưng kiểu đứng trước tên trong Java. Không chép dấu `+`, `-`, `:` của UML sang code Java.

## Mẫu có return hợp lệ

```java
import java.math.BigDecimal;

public class ChiTietPhieuNhap {
    private String maChiTiet;
    private int soLuong;
    private BigDecimal donGia;

    public ChiTietPhieuNhap() { }

    public ChiTietPhieuNhap(int soLuong, BigDecimal donGia) {
        this.soLuong = soLuong;
        this.donGia = donGia;
    }

    public boolean kiemTraHopLe() {
        return soLuong > 0 && donGia != null
                && donGia.compareTo(BigDecimal.ZERO) >= 0;
    }

    public BigDecimal tinhThanhTien() {
        if (!kiemTraHopLe()) {
            throw new IllegalStateException("Dong nhap khong hop le");
        }
        return donGia.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

Đây là ví dụ cú pháp rút gọn, không thay bảng thuộc tính đầy đủ của phiếu đề: khi đề cần tham chiếu phiếu/tài liệu, thêm các trường đó theo thiết kế. Mẫu đầy đủ trong từng file nhóm đã có chúng.

## Mẫu hàm chưa cài xử lý

```java
import java.util.List;

public class TaiLieu {
    private String maTaiLieu;
    private String tenTaiLieu;

    public List<TaiLieu> timTheoTen(String tuKhoa) {
        // Khung bài thi: chưa cài truy vấn CSDL.
        throw new UnsupportedOperationException("Chua cai dat");
    }
}
```

`throw` kết thúc nhánh thực thi nên hàm không cần `return` phía sau. Nếu chọn thân trả mặc định như `return null;`, `return false;`, `return 0;`, phải ghi rõ đó là placeholder, không coi là nghiệp vụ đã thực hiện. Không dùng `return true;` để khẳng định lưu thành công khi chưa có thao tác lưu.

## Cú pháp hay gặp

```java
// Tham chiếu chính thuộc tính của đối tượng
this.trangThai = trangThai;

// Thêm vào danh sách
dsDong.add(dong);

// Lặp qua danh sách
for (ChiTietPhieuNhap dong : dsDong) {
    // xu ly tung dong
}

// Rẽ nhánh
if (soLuong <= 0) {
    throw new IllegalArgumentException("So luong phai duong");
} else {
    // xu ly hop le
}

// So sánh nội dung chuỗi
boolean daXuat = "DA_XUAT".equals(trangThai);

// Tiền: không dùng toán tử * trực tiếp trên BigDecimal
BigDecimal thanhTien = donGia.multiply(BigDecimal.valueOf(soLuong));
```

Đoạn trên là các mảnh cú pháp, không phải một file Java độc lập: chúng cần nằm trong lớp/phương thức có các biến tương ứng. Các khối **đầy đủ** trong file nhóm mới là đối tượng kiểm tra biên dịch.

## Import thường cần

| Dùng | Import |
| --- | --- |
| Danh sách | `import java.util.List;` |
| Khởi tạo ArrayList | `import java.util.ArrayList;` |
| Tiền | `import java.math.BigDecimal;` |
| Ngày | `import java.time.LocalDate;` |
| Ngày giờ | `import java.time.LocalDateTime;` |

Không cần import `String`, `int`, `boolean`, `Object`. Mỗi lớp public được biên dịch ở file trùng tên lớp. Trong bài nộp có thể trình bày nhiều lớp liên tiếp nhưng nên ghi rõ tiêu đề từng lớp.

Khung mẫu bỏ dòng `package` để kiểm tra các lớp cùng nhau cho gọn. Hình câu 5a vẫn thể hiện cách tổ chức dự kiến. Khi tạo dự án có các thư mục/package thật, thêm khai báo package và import giữa các gói; đây không phải phần bắt buộc để viết khung trực tiếp trong bài nộp.

## Thứ tự viết để ít lỗi

1. Chép tên lớp và cặp ngoặc `{}`.
2. Chép thuộc tính có kiểu, kết thúc bằng `;`.
3. Chép chữ ký phương thức đúng câu 3b.
4. Viết thân tối thiểu hợp lệ; hàm có dữ liệu trả phải return đúng kiểu hoặc kết thúc bằng throw.
5. Rà tên lớp trong `List<T>`, tên tham số, kiểu trả về và dấu ngoặc.

Chưa cần SQL, JDBC, Swing, web server hoặc thuật toán đầy đủ nếu đề chỉ yêu cầu khung các lớp. Không dành thời gian cài toàn bộ chương trình rồi thiếu các câu biểu đồ.

<!-- CHI_MUC_NHOM -->
## Mở đúng phần câu này trong từng nhóm

| Nhóm | Mẫu áp dụng |
| --- | --- |
| G01 — Tra cứu và xem chi tiết | [Tra cứu tài liệu](../TheoNhom/G01TraCuu/TraCuuDanhMuc.md#cau4b) · [Tra cứu dịch vụ/phụ tùng](../TheoNhom/G01TraCuu/TraCuuDichVuPhuTung.md#cau4b) · [Theo dõi hóa đơn/đơn đang đặt](../TheoNhom/G01TraCuu/TheoDoiHoaDon.md#cau4b) |
| G02 — Đăng ký hồ sơ, thành viên và thẻ | [Đăng ký thẻ bạn đọc](../TheoNhom/G02DangKy/DangKyTheBanDoc.md#cau4b) · [Đăng ký thành viên](../TheoNhom/G02DangKy/DangKyThanhVien.md#cau4b) |
| G03 — Thêm mới đối tượng danh mục | [Thêm thông tin phim](../TheoNhom/G03ThemMoi/ThemDanhMuc.md#cau4b) |
| G04 — Sửa đối tượng đã có | [Sửa thông tin món ăn](../TheoNhom/G04SuaThongTin/SuaDanhMuc.md#cau4b) |
| G05 — Nhập nhiều dòng từ nhà cung cấp | [Nhập tài liệu từ nhà cung cấp](../TheoNhom/G05NhapTuNhaCungCap/NhapTuNhaCungCap.md#cau4b) |
| G06 — Đặt hàng và gọi món | [Đặt hàng qua giỏ hàng](../TheoNhom/G06DatHangGoiMon/DatHangQuaGio.md#cau4b) · [Đặt món theo bàn đã đặt](../TheoNhom/G06DatHangGoiMon/DatMonTheoBan.md#cau4b) |
| G07 — Duyệt đơn và giao hàng | [Duyệt đơn và xuất/giao hàng](../TheoNhom/G07DuyetVaGiaoHang/DuyetDonGiaoHang.md#cau4b) |
| G08 — Mua và bán vé theo suất, ghế | [Mua vé trực tuyến](../TheoNhom/G08MuaBanVe/MuaVeTrucTuyen.md#cau4b) · [Bán vé tại quầy](../TheoNhom/G08MuaBanVe/BanVeTaiQuay.md#cau4b) |
| G09 — Đặt bàn và lịch hẹn | [Đặt bàn trực tuyến](../TheoNhom/G09DatChoHenLich/DatBanTrucTuyen.md#cau4b) · [Đặt lịch hẹn gara](../TheoNhom/G09DatChoHenLich/DatLichHen.md#cau4b) |
| G10 — Lập lịch chiếu | [Lập lịch chiếu](../TheoNhom/G10LapLichChieu/LapLichChieu.md#cau4b) |
| G11 — Cho mượn tài liệu | [Cho bạn đọc mượn tài liệu](../TheoNhom/G11ChoMuon/ChoMuonTaiLieu.md#cau4b) |
| G12 — Nhận trả tài liệu | [Nhận trả tài liệu](../TheoNhom/G12NhanTra/NhanTraTaiLieu.md#cau4b) |
| G13 — Thanh toán giao dịch đã có | [Thanh toán tại nhà hàng](../TheoNhom/G13ThanhToan/ThanhToanNhaHang.md#cau4b) · [Thanh toán tại gara](../TheoNhom/G13ThanhToan/ThanhToanGara.md#cau4b) |
| G14 — Tạo combo | [Tạo menu combo](../TheoNhom/G14TaoCombo/TaoCombo.md#cau4b) |
| G15 — Tiếp nhận sửa chữa | [Nhận xe vào sửa và phân công kỹ thuật](../TheoNhom/G15TiepNhanSuaChua/TiepNhanSuaChua.md#cau4b) |
| G16 — Thống kê và xem sâu | [Thống kê tài liệu theo số lần mượn](../TheoNhom/G16ThongKe/TaiLieuTheoLuotMuon.md#cau4b) · [Thống kê độc giả theo số lần mượn](../TheoNhom/G16ThongKe/BanDocTheoLuotMuon.md#cau4b) · [Thống kê nhà cung cấp theo lượng nhập](../TheoNhom/G16ThongKe/NhaCungCapTheoLuongNhap.md#cau4b) · [Thống kê mặt hàng theo doanh thu](../TheoNhom/G16ThongKe/MatHangTheoDoanhThu.md#cau4b) · [Thống kê phim theo doanh thu](../TheoNhom/G16ThongKe/PhimTheoDoanhThu.md#cau4b) · [Thống kê món ăn theo doanh thu](../TheoNhom/G16ThongKe/MonAnTheoDoanhThu.md#cau4b) · [Thống kê dịch vụ/phụ tùng theo doanh thu](../TheoNhom/G16ThongKe/DichVuPhuTungTheoDoanhThu.md#cau4b) · [Thống kê khách hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangTheoDoanhThu.md#cau4b) · [Thống kê khách hàng rạp phim theo doanh thu](../TheoNhom/G16ThongKe/KhachHangRapPhimTheoDoanhThu.md#cau4b) · [Thống kê khách hàng nhà hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangNhaHangTheoDoanhThu.md#cau4b) · [Thống kê khách hàng gara theo doanh thu](../TheoNhom/G16ThongKe/KhachHangGaraTheoDoanhThu.md#cau4b) · [Thống kê khách hàng mua hàng theo doanh thu](../TheoNhom/G16ThongKe/KhachHangShopTheoDoanhThu.md#cau4b) |
