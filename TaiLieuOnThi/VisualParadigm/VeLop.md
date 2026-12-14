# Visual Paradigm — vẽ lớp, phương thức, quan hệ và bội số

[Bắt đầu/xuất ảnh](BatDauVaXuatAnh.md) · [Câu 2](../TheoCau/Cau2LopPhanTich.md) · [Câu 3b](../TheoCau/Cau3bLopThietKe.md)

## Các lệnh cần dùng

Tạo **Class Diagram**, dùng công cụ Class đặt các hộp. Menu chuột phải của lớp có **Add → Attribute** và **Add → Operation**. Sau một thành viên, Enter để nhập tiếp; Esc để dừng. Nối association/composition qua toolbar hoặc Resource Catalog. Để đổi bội số, chuột phải **gần đầu quan hệ cần sửa**, chọn Multiplicity. Để vẽ dependency, kéo từ lớp dùng tới lớp được dùng bằng công cụ Dependency. Các thao tác này được đối chiếu ở [hướng dẫn class diagram của VP](https://www.visual-paradigm.com/support/documents/vpuserguide/94/2576/7190_drawingclass.html).

## Câu 2: điền gì?

```text
-maTaiLieu
-tenTaiLieu
+timTheoTen()
+layChiTiet()
```

Chỉ tên; không gõ kiểu/tham số nếu đang tạo model phân tích riêng. Nếu dùng chung model đã có kiểu, điều chỉnh lựa chọn hiển thị của diagram/class; không phá chữ ký thiết kế. Ký hiệu private/public có thể đặt trong specification; không cần gõ hai dấu nếu VP đã quản lý visibility riêng.

## Câu 3b: bổ sung gì?

```text
-maTaiLieu : String
+timTheoTen(tuKhoa : String) : List<TaiLieu>
```

Thêm Form và Controller theo mẫu. Nếu nhập inline không được phân tích đúng, mở specification của thuộc tính/phương thức và điền riêng Name, Type, Parameters, Return Type/Type tương ứng. Tên trường trong hộp thoại có thể khác theo phiên bản; kiểm hình cuối phải thể hiện đúng chữ ký ở mẫu nhóm.

## Đặt quan hệ theo bảng

1. Lấy dòng quan hệ trong file nhóm, ví dụ PhieuNhap–ChiTietPhieuNhap.
2. Tạo đúng loại quan hệ; nếu composition, kiểm **thoi đặc ở PhieuNhap**.
3. Đặt `1` ở đầu PhieuNhap; `1..*` ở đầu ChiTietPhieuNhap.
4. Đọc: một phiếu có nhiều dòng; một dòng thuộc một phiếu.
5. Thêm quan hệ TaiLieu–ChiTietPhieuNhap: `1` cạnh TaiLieu, `0..*` cạnh chi tiết.

![Lớp phân tích](../HinhAnh/NhapTuNhaCungCap/LopPhanTich.png)

## Hình thiết kế

![Lớp thiết kế](../HinhAnh/TraCuuDanhMuc/LopThietKe.png)

Form → Controller và Controller → Entity là dependency trong phương án này; các entity vẫn giữ association/composition. Stereotype view/controller/entity hoặc vùng nhóm giúp dễ đọc nhưng không thay các quan hệ.

## Nếu lớp tự nhiên mất thành viên

Kiểm lựa chọn hiển thị của lớp/diagram, không vội nhập lại thành viên trùng. Các vùng thuộc tính và phương thức có thể bị ẩn. Khi gộp lớp dùng chung ở hai use case, đổi model có thể làm cả hai hình thay đổi; kiểm lại trước khi xuất.

## Tối ưu thao tác

Tạo hết hộp và tên → nhập thành viên liên tiếp → nối quan hệ → bội số → căn hình. Không chỉnh màu từng hộp trong khi còn thiếu lớp. Nếu tên phương thức dài, tăng chiều rộng/giãn bố cục; giữ hình đủ đọc được.
