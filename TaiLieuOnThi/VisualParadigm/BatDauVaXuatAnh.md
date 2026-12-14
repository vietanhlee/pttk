# Visual Paradigm — bắt đầu, tổ chức hình và xuất ảnh

[Trang bắt đầu](../BatDau.md)

## Phạm vi hướng dẫn

Các bước dành cho Visual Paradigm Desktop, dùng tên lệnh tiếng Anh trong tài liệu hãng. Nhãn có thể khác nhẹ theo phiên bản/edition. Không giả định một phím tắt Windows sẽ dùng nguyên trên Mac. Chuột phải có thể thay bằng nhấn hai ngón trên trackpad hoặc Control-click.

Không có bước tự động mở VP/Word trong bộ tài liệu. Bạn tự vẽ theo ảnh và bảng. Ảnh mới được dựng bằng mã, không phải ảnh chụp giao diện VP đã thao tác thật.

## Tạo và đặt tên

Tạo project qua lệnh New của ứng dụng rồi lưu project. Với mỗi hình, chọn **Diagram → New**, chọn đúng loại, nhập tên và xác nhận. Các hướng dẫn theo loại bên dưới đều bắt đầu từ thao tác này.

| Sản phẩm | Loại diagram | Tên gợi ý |
| --- | --- | --- |
| Use case | Use Case Diagram | `C1a_UC_A`, `C1a_UC_B` |
| Lớp phân tích | Class Diagram | `C2_Lop_A`, `C2_Lop_B` |
| Trình tự | Sequence Diagram | `C3a_Seq_A`, `C3a_Seq_B` |
| Lớp thiết kế | Class Diagram | `C3b_ThietKe_A`, `C3b_ThietKe_B` |
| ERD | Entity Relationship Diagram | `C4a_ERD_Chung` |
| Gói | Package Diagram | `C5a_Goi_Chung` |
| Triển khai | Deployment Diagram | `C5b_J2EE_Chung` |

Tên A/B chỉ hai chức năng trong đề. Lưu project sớm, tiếp tục lưu sau mỗi phần hoàn chỉnh; không chờ đến hết giờ mới đặt nơi lưu.

## Dùng model và hình biểu diễn

Một lớp trong model có thể được hiển thị ở nhiều diagram. Đổi tên hoặc thêm thuộc tính của model có thể ảnh hưởng các hình đang dùng cùng lớp. Không nhầm việc xóa hình khỏi diagram với xóa model element khỏi project; đọc hộp thoại trước khi xóa.

Nếu dùng lại entity từ câu 2 để làm câu 3b, bổ sung kiểu/phương thức ở model rồi điều chỉnh **presentation** của hình câu 2 để chỉ hiện phần cần thiết. Không xóa kiểu khỏi model thiết kế chỉ để câu 2 nhìn gọn. Nếu tách model phân tích và thiết kế để thao tác dễ hơn, vẫn phải giữ tên và quan hệ nhất quán về mặt bài làm.

## Căn hình trước khi xuất

- Xếp các lớp cùng hàng khi có thể; để khoảng trống cho bội số/nhãn.
- Kéo giãn hộp khi chữ bị cắt, không thu chữ xuống quá nhỏ.
- Sequence: tăng khoảng cách lifeline hoặc chiều cao giữa thông điệp thay vì để nhãn đè nhau.
- Kiểm lại cả hai đầu đường nối sau khi di chuyển hộp.
- Màu nền xanh `#7ACFF5`, viền đen và font dễ đọc là gợi ý giống BTL. Nội dung/ký hiệu ưu tiên hơn màu.

## Xuất ảnh

Mở hình cần lấy; dùng **Project → Export → Active Diagram as Image**. Chọn PNG, đặt tên theo câu/use case, lưu vào thư mục bài làm. Có thể xuất nhiều hình qua mục **Diagrams as Image** trong cùng nhóm Export. Các thao tác này được đối chiếu với [hướng dẫn xuất ảnh của VP](https://www.visual-paradigm.com/products/features/visual-paradigm-desktop-export-diagram-as-image/).

Mở/kiểm ảnh kết quả: đủ đầu nối, đủ nhãn, không cắt chữ và đọc được ở kích thước dùng trong bài. PNG thuận tiện để chèn; SVG phù hợp phóng to nếu phần mềm đích hỗ trợ. Giữ file project để sửa; ảnh xuất không thay thế model chỉnh sửa được.

Hiện tại bộ ôn chỉ dùng Markdown. Yêu cầu nộp DOCX là lời thầy trong nguồn; việc chuyển định dạng bài nộp sẽ theo quy định buổi thi, không cần thực hiện để đọc bộ tài liệu này.

## Mở hướng dẫn từng loại

- [Use case](VeUseCase.md)
- [Class: phân tích và thiết kế](VeLop.md)
- [Sequence và combined fragment](VeTrinhTu.md)
- [ERD, PK/FK](VeERD.md)
- [Package](VeGoi.md)
- [Deployment](VeTrienKhai.md)
