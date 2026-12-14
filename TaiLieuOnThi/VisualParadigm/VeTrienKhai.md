# Visual Paradigm — deployment diagram ba tầng

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Nội dung câu 5b](../TheoCau/Cau5bTrienKhai.md)

## Tạo hình và node

Tạo **Deployment Diagram**, dùng Node đặt các nơi chạy. VP cũng có Instance Specification để biểu diễn instance và chọn classifier; bài mẫu có thể dùng node ở mức loại để đơn giản. Các công cụ này được mô tả ở [hướng dẫn deployment của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2582/7293_drawingdeplo.html).

## Các bước bám mẫu

1. Đặt ba node: máy khách, máy chủ ứng dụng, máy chủ dữ liệu.
2. Dùng loại node/stereotype thích hợp: thiết bị vật lý là device; môi trường chạy bên trong là executionEnvironment. Nếu toolbar không có công cụ con riêng, tạo Node và đặt stereotype trong specification; kiểm nhãn cuối.
3. Trong máy khách, đặt môi trường trình duyệt; trong máy ứng dụng đặt J2EE server/web container; trong máy dữ liệu đặt DBMS.
4. Bổ sung artifact phần mềm nếu muốn rõ hơn: `TenHeThong.war` trong môi trường J2EE và schema/database ở DBMS. Nội dung phải khớp hệ thống, không lấy nguyên tên BTL ExamPTIT cho đề nhà hàng.
5. Nối communication path giữa các node giao tiếp; ghi HTTPS và JDBC/SQL trên các đường thích hợp.
6. Kiểm không có đường client → DB trực tiếp trong mẫu web ba tầng.

![Mẫu triển khai](../HinhAnh/DungChung/TrienKhaiJ2EE.png)

## Những đường nối khác nhau

| Cần thể hiện | Chọn |
| --- | --- |
| Hai node trao đổi thông tin | Communication path/association giữa node |
| Artifact được triển khai lên môi trường/node | Đặt trong nơi chạy hoặc quan hệ deployment thích hợp |
| Phần mềm dùng phần mềm khác | Dependency khi có ý nghĩa; không thay đường mạng chỉ vì quen nét đứt |

Nếu vẽ ở mức instance, dùng các instance có classifier rõ ràng và link tương ứng; không trộn tên instance gạch chân với tên loại tùy tiện. Phần lớn bài luyện dùng ba node ở mức loại là đủ rõ.

## Tối ưu

Không cần vẽ router/firewall chỉ để giống sơ đồ mạng BTL. Ưu tiên đúng ba tầng và nơi chạy. Nếu hai actor, có thể đặt hai máy khách nối chung máy chủ trong cùng hình. Không cần vẽ lại toàn bộ hình chỉ vì hai use case khác nhau.
