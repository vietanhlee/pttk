# Visual Paradigm — vẽ use case

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Cách làm câu 1a](../TheoCau/Cau1aUseCase.md)

## Thao tác chính

1. Tạo **Use Case Diagram** qua Diagram → New.
2. Chọn **System**, đặt khung và tên hệ thống.
3. Chọn **Actor**, đặt ngoài khung, nhập vai trò.
4. Thêm **Use Case** bên trong, nhập tên mục tiêu; tạo các ellipse con theo mẫu nhóm.
5. Dùng Association nối actor–UC chính. Có thể kéo Resource Catalog từ một phần tử tới phần tử khác và chọn quan hệ tương ứng.
6. Nối Include từ UC chính đến phần được dùng; nối Extend từ hành vi thêm đến UC cơ sở. Kiểm đầu mũi tên sau khi tạo, nhất là khi dùng công cụ kéo tạo nhanh.

Các công cụ System/Actor và cách tạo quan hệ qua Resource Catalog được đối chiếu ở [hướng dẫn use case của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2575/6362_drawinguseca.html).

## Dựa vào bảng để nối

Không cần nhớ hướng kéo của từng công cụ ở mọi phiên bản. Lấy bảng **Nguồn–Quan hệ–Đích** trong file nhóm; sau khi nối, đối chiếu hình cuối với ba cột đó. Nếu sai, sửa đầu nguồn/đích trong specification của quan hệ hoặc xóa đúng đường nối rồi nối lại.

| Muốn có | Hình cuối phải thấy |
| --- | --- |
| Actor dùng chức năng | Đường liền tới ellipse chính |
| Nhập dùng tìm NCC | `Nhập → Tìm NCC`, nét đứt `«include»` |
| Thêm NCC khi chưa có | `Thêm NCC → Tìm NCC`, nét đứt `«extend»`, ghi điều kiện |

![Mẫu hoàn chỉnh](../HinhAnh/NhapTuNhaCungCap/UseCase.png)

## Ghi điều kiện và căn hình

Điều kiện của extend có thể được ghi ngắn cạnh đường hoặc bằng note gắn với phần mở rộng; không dùng điều kiện để đảo hướng mũi tên. Kéo rộng ellipse để tên xuống dòng vừa phải. Để ellipse con ở một phía và phần mở rộng gần UC cơ sở tương ứng.

## Kiểm tra

Actor ngoài khung; ellipse trong khung; đúng chính tả include/extend; không dùng mũi tên trước–sau như activity. Khi có hai actor cùng dùng một UC con không đồng nghĩa phải nhân đôi UC đó; chỉ tách khi cần làm rõ hai phạm vi chức năng.
