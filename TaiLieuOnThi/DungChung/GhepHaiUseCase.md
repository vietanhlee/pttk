# Ghép hai use case thành một bài thi

[Trang bắt đầu](../BatDau.md) · [Phiếu 37 đề](../NhanDienDe.md)

## 1. Câu nào tách, câu nào hợp?

| Câu | Cách trình bày |
| --- | --- |
| 1a | Đủ hai chức năng và actor; có thể một biên chung hoặc hai góc nhìn chức năng rõ ràng |
| 1b | Hai bảng kịch bản riêng |
| 2 | Hai biểu đồ lớp thực thể, mỗi use case một biểu đồ |
| 3a | Hai sequence, mỗi use case một biểu đồ |
| 3b | Hai biểu đồ lớp thiết kế; lớp dùng chung giữ cùng tên và ý nghĩa |
| 4a | **Một ERD chứa dữ liệu của cả hai use case** |
| 4b | Các lớp phần mềm tham gia; lớp trùng hợp một lần |
| 5a | Hợp các lớp câu 3 vào package, không nhân đôi entity |
| 5b | Một kiến trúc chung khi hai chức năng cùng hệ thống; chỉ tách khi thực sự có kiến trúc khác cần thể hiện |

Phần 5b là lựa chọn mô hình hóa có căn cứ; ghi chép lời thầy về số biểu đồ chưa chắc chắn. Không coi hai luồng nghiệp vụ khác nhau là bằng chứng phải vẽ hai hệ thống triển khai.

## 2. Sáu bước hợp nhất ERD

1. Lấy danh sách entity từ cả hai use case, kể cả dữ liệu nguồn dùng cho báo cáo.
2. So theo **ý nghĩa và định danh**. Cùng thực thể thì gộp; tên giống nhưng khác ý nghĩa thì giữ riêng/đổi rõ tên.
3. Hợp thuộc tính cần thiết. Nếu cùng tên khác kiểu, chốt lại một kiểu rồi sửa cả thiết kế/code.
4. Tạo bảng chi tiết/bảng nối đúng quan hệ. Không cất danh sách mã trong một cột chuỗi.
5. Đặt PK, FK, kiểu và khả năng NULL. Bảng độc lập có thể không nối với phần còn lại.
6. Kiểm tra rằng mỗi thao tác của hai chức năng đều có nguồn dữ liệu; không cần dựng thêm các chức năng không hỏi.

## 3. Những cặp đã chuẩn bị

| Tình huống | Cách ghép |
| --- | --- |
| Đề 3: tìm tài liệu + nhập tài liệu | Một TaiLieu dùng chung; PhieuNhap và ChiTietPhieuNhap bổ sung |
| Đề 13: thêm phim + mua vé | Phim dùng chung; thêm SuatChieu, Ghe, Ve, HoaDonVe và dữ liệu liên quan |
| Đề 15: tìm phim + lập lịch | Phim dùng chung; thêm PhongChieu/SuatChieu; chưa cần hóa đơn vé |
| Đề 19: sửa món + đặt món | MonAn dùng chung; đặt món giữ DatBan và PhieuGoiMon |
| Đề 21/25: tìm món + nhập/thống kê nguyên liệu | MonAn khác NguyenLieu; không tự thêm định mức chế biến để nối hình |
| Đề 27: hẹn + nhận xe | Chung KhachHang; không tự ép LichHen 1–1 PhieuSuaChua |
| Đề 37: theo dõi đơn + thống kê nhập | Có thể chung MatHang; DonHang/ChiTietDonHang khác PhieuNhap/ChiTietPhieuNhap |

Các trường hợp còn lại xem phiếu từng đề: mỗi phiếu có danh sách lớp chung và ảnh ERD hợp nhất riêng.

## 4. Hợp Java và package

Ví dụ UC-A dùng `TaiLieu.timTheoTen()` và UC-B dùng `TaiLieu.timTheoMa()`/`them()`: lớp TaiLieu cuối bài có các phương thức cần thiết của cả hai. Không tạo `TaiLieuA` và `TaiLieuB` chỉ để tránh ghép.

Hai Form khác nhau có thể gọi hai Controller khác nhau cùng phụ thuộc TaiLieu. Package `entity` chỉ có một TaiLieu. Không trộn phương thức xử lý giao diện của Form vào lớp entity khi hợp.

## 5. Những điều không bắt buộc

- ERD phải nối thành một khối duy nhất.
- Mỗi actor phải thành một bảng.
- Mỗi use case phải thành một lớp thực thể.
- Mỗi package phải đặt trên một máy vật lý.
- Hai chức năng khác nhau phải có hai kiến trúc triển khai.

Những câu trên đều không phải quy tắc chung. Chỉ thêm thành phần khi có dữ liệu, trách nhiệm hoặc yêu cầu triển khai tương ứng.
