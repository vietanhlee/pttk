# Visual Paradigm — package diagram

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Cách làm câu 5a](../TheoCau/Cau5aBieuDoGoi.md)

## Tạo khung

Tạo **Package Diagram**, dùng công cụ Package đặt các gói. Nếu cần stereotype, menu của package có mục Stereotypes để chỉnh. Các công cụ này được đối chiếu trong [hướng dẫn package diagram của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2583/7192_drawingpacka.html).

## Điền và nối

1. Đặt gói `view`, `controller`, `entity`; thêm `dto` khi dùng trong mẫu báo cáo.
2. Đặt các lớp tương ứng từ hai biểu đồ thiết kế vào từng gói. Nếu dùng model có sẵn, kéo/hiển thị model element thay vì vô ý tạo một lớp mới cùng tên; kiểm vị trí trong model sau khi di chuyển.
3. Chỉ hiện tên lớp là đủ cho hình gói; không cần sao chép mọi thuộc tính/phương thức.
4. Dùng Dependency từ gói gọi đến gói được dùng: view → controller → entity.
5. Nếu Controller/Form dùng DTO, thể hiện dependency tới gói DTO tương ứng. Không tạo một tầng máy chủ mới vì có thêm package hỗ trợ.

![Mẫu gói nhập](../HinhAnh/NhapTuNhaCungCap/BieuDoGoi.png)

## Lấy cả hai use case

Ảnh trên là mẫu cho một chức năng. Khi làm đề, dùng bảng package toàn đề trong phiếu nghiệp vụ: thêm cả Form/Controller của chức năng còn lại; thực thể chung một lần. Không gom lớp theo số câu thành “packageCau2”, “packageCau3”.

## Kiểm hình cuối

Tên gói trên tab; lớp bên trong; dependency nét đứt có hướng; không thay bằng đường association của dữ liệu. Nếu các phần tử xuất hiện bên ngoài do kéo chưa vào vùng chứa, chỉnh lại và kiểm ownership trong model. Lưu/xuất ảnh theo [hướng dẫn chung](BatDauVaXuatAnh.md).
