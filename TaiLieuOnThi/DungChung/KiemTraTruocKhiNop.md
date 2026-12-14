# Kiểm tra bài thi trước khi nộp

[Trang bắt đầu](../BatDau.md)

## 1. Đủ sản phẩm trước, sửa chi tiết sau

- [ ] Câu 1a có cả hai chức năng, actor và include/extend hợp lý.
- [ ] Câu 1b có hai kịch bản, mỗi bảng đủ sáu trường.
- [ ] Câu 2 có hai biểu đồ lớp phân tích; tên thuộc tính/phương thức và quan hệ/bội số.
- [ ] Câu 3a có hai sequence; không nhầm thành activity.
- [ ] Câu 3b có hai thiết kế View–Controller–Entity, đủ kiểu/chữ ký.
- [ ] Câu 4a có một ERD hợp dữ liệu cả hai use case, đủ PK/FK/kiểu.
- [ ] Câu 4b có khung Java cho các lớp liên quan, tên/kiểu khớp thiết kế.
- [ ] Câu 5a có các gói và lớp đã xác định trong câu 3.
- [ ] Câu 5b có kiến trúc J2EE ba tầng và kết nối hợp lý.

## 2. Rà các lỗi mất điểm nhiều

| Chỗ rà | Câu hỏi tự kiểm |
| --- | --- |
| Phạm vi | Đúng hai chức năng đề hỏi, hay đã vẽ toàn hệ thống? |
| Actor | Ai trực tiếp dùng? Đăng ký có bị bắt đã có thẻ/tài khoản đang xin tạo? |
| Include/extend | Include hướng tới phần được dùng; extend hướng về cơ sở? |
| Kịch bản | Nhánh sai gắn đúng bước; luồng đúng có điều kiện tương ứng; có đường quay lại/kết thúc? |
| Bội số | Đọc từ một đối tượng sang đầu bên kia có đúng? Phiếu–dòng bị đảo không? |
| Sequence | Hàm nằm ở lớp nhận? Có lặp/xem sâu và đúng dữ liệu của đối tượng đã chọn? |
| Thiết kế | Mỗi lời gọi có phương thức; kiểu/trả về đúng; không lẫn thuộc tính của View và Entity? |
| ERD | Bảng dùng chung đã gộp? Còn Form/Controller/DTO thành bảng? FK đúng phía nhiều? |
| Thống kê | Số lần, số lượng hay doanh thu? Có cộng tổng chứng từ lặp theo số dòng? |
| Java | Đủ ngoặc, chấm phẩy, kiểu trả về; List đúng lớp; mỗi public class được trình bày rõ? |
| Package/triển khai | Package là nhóm phần mềm; node là nơi chạy; có bị đánh đồng MVC với ba máy? |

## 3. Khi còn rất ít thời gian

1. Bổ sung phần bắt buộc đang trống; một câu có ý nhưng thiếu cả sản phẩm không được bù bằng hình đẹp ở câu khác.
2. Sửa sai actor, sai quan hệ, sai chỉ tiêu hoặc tên không nhất quán.
3. Sửa ảnh cắt chữ/mất đầu nối, nhãn PK/FK hoặc số lượng không đọc được.
4. Lưu bài và kiểm tra đúng file nộp theo yêu cầu buổi thi.

Màu sắc/căn chỉnh chỉ làm sau khi hình đúng và đọc được. Bộ tài liệu dùng phong cách màu xanh của BTL để dễ theo mẫu, không phải điều kiện thay thế nội dung.

## 4. Tự kiểm khi luyện

Làm lại một use case không nhìn mẫu. Đối chiếu từng dòng bảng kiểm rồi ghi **lỗi cụ thể**: “đặt thoi ở phía chi tiết”, “quên cấp suất chiếu”, “SUM tổng hóa đơn sau JOIN chi tiết”. Lần sau kiểm đúng những lỗi đó trước. Không cần chép lại cả tài liệu để ôn.
