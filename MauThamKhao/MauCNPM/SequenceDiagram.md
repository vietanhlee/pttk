Dưới đây là **BÍ KÍP TỐI THƯỢNG CHO Ý 4: BIỂU ĐỒ TUẦN TỰ (SEQUENCE DIAGRAM)**.

Biểu đồ này là nơi "thu lưới" toàn bộ điểm số. Thầy giáo sẽ nhìn vào đây để xem bạn có làm sai lời dặn *"thống nhất, không thừa thãi, thể hiện đúng khuôn mẫu triển khai MVC"* hay không.

Hãy copy phần này và nối tiếp vào bộ tài liệu ôn thi của bạn\!

### **BÍ KÍP Ý 4: BIỂU ĐỒ TUẦN TỰ (SEQUENCE DIAGRAM) \- CHUẨN ĐIỂM 10**

Biểu đồ Tuần tự (Sequence) bản chất là một bài **DỊCH THUẬT**. Bạn phải dịch từng gạch đầu dòng của Kịch bản (Ý 1\) thành các mũi tên chạy qua chạy lại giữa các Class (đã vẽ ở Ý 3.2).

#### **PHẦN 1: QUY TẮC "ÁNH XẠ" BẢO TOÀN ĐIỂM SỐ (KHÔNG THỂ VI PHẠM)**

1. **Quy tắc Cột mốc (Lifeline):**

   * **Bắt buộc:** Cột đầu tiên bên trái LUÔN LUÔN là Hình người que (Actor). Tên Actor phải khớp với tên trong Kịch bản (VD: NhanVien, QuanLy).

   * Các cột tiếp theo: Bê nguyên xi tên các Class trong biểu đồ MVC (Ý 3.2) sang. Trật tự xếp cột chuẩn: **Actor \--\> Các cột View \--\> Các cột DAO \--\> Cột Model.**

2. **Quy tắc Khuôn mẫu triển khai MVC (Lời thầy dặn):**

   * Tầng nào làm việc tầng đó: Actor chỉ được trỏ mũi tên vào View. View chỉ được trỏ mũi tên vào DAO. DAO xử lý xong phải đóng gói vào Model rồi mới trả về View.

   * **Tuyệt đối cấm:** Cấm vẽ Actor trỏ thẳng vào DAO/Model. Cấm vẽ View trỏ thẳng vào CSDL.

#### **PHẦN 2: CÔNG THỨC 4 GIAI ĐOẠN (Áp dụng cho mọi đề)**

Nhờ việc chúng ta đã chốt dùng **3 View** ở Ý 3.1, nên Biểu đồ Sequence của bạn sẽ luôn chảy qua 4 giai đoạn cực kỳ mượt mà và logic:

**➤ Giai đoạn 1: Chuyển trang (Mở Form)**

* Actor \--\> gõ lệnh / click nút \[Tên Modul\] trên cột HomeFrm.

* HomeFrm \--\> gọi hàm hienThi() chĩa sang cột \[Buoc\_1\]Frm (VD: TimKhachFrm).

**➤ Giai đoạn 2: Tìm kiếm / Lọc (Truy vấn CSDL)**

* Actor \--\> nhập từ khóa & click Tìm kiếm trên cột \[Buoc\_1\]Frm.

* \[Buoc\_1\]Frm \--\> gọi hàm search...() chĩa sang cột ...DAO.

* ...DAO \--\> tự gọi chính nó hoặc chĩa sang cột Model để đóng gói dữ liệu (Hàm dongGoi()).

* ...DAO \--\> mũi tên **nét đứt** trả kết quả (return danhSach) về lại \[Buoc\_1\]Frm.

* \[Buoc\_1\]Frm \--\> mũi tên **nét đứt** trả kết quả hiển thị lên màn hình cho Actor.

**➤ Giai đoạn 3: Chọn & Chuyển giao dữ liệu**

* Actor \--\> click Chọn một dòng trên cột \[Buoc\_1\]Frm.

* \[Buoc\_1\]Frm \--\> chĩa mũi tên sang \[Buoc\_2\]Frm (VD: LapPhieuFrm), mang theo lệnh truyenDuLieu() \+ hienThi().

* \[Buoc\_2\]Frm \--\> mũi tên **nét đứt** hiển thị form mới cho Actor.

**➤ Giai đoạn 4: Chốt Giao dịch (Lưu / Cập nhật)**

* Actor \--\> click Lưu / Thanh toán trên cột \[Buoc\_2\]Frm.

* **(Lưu ý chỗ sinh viên hay sai):** \[Buoc\_2\]Frm đã gom đủ dữ liệu, nó chĩa mũi tên gọi thẳng hàm luu(Model) sang cột ...DAO.

* ...DAO \--\> chỉ làm nhiệm vụ insert CSDL, mũi tên **nét đứt** trả về chữ return true cho \[Buoc\_2\]Frm. (TUYỆT ĐỐI KHÔNG vẽ DAO khởi tạo lại Model ở bước này vì rất "thừa thãi, sai logic").

* \[Buoc\_2\]Frm \--\> mũi tên **nét đứt** báo "Thành công" cho Actor.

#### **PHẦN 3: XỬ LÝ ALT VÀ LOOP (Kịch bản Ngoại lệ & Vòng lặp)**

Đề thi (Ý 1\) luôn yêu cầu viết Exception Flow (Luồng ngoại lệ), do đó trong Sequence bạn BẮT BUỘC phải dùng khung Alt để lấy điểm tuyệt đối.

**1\. Khung** Alt **(Alternative \- Rẽ nhánh If/Else):**

* Dùng khi có 2 trường hợp xảy ra (Thành công / Thất bại).

* *Ví dụ (Đề Đăng ký lớp học):* Kéo 1 khung Alt bao trọn bước Chọn lớp.

  * **\[If Sĩ số \< 60\]:** View báo chọn thành công, thêm vào bảng.

  * **\[Else Lớp đã đầy\]:** View chĩa mũi tên nét đứt về lại Actor báo "Lớp đã đầy, không thể chọn".

* *Ví dụ (Đề Đặt sân bóng):* Kéo khung Alt bao trọn bước DAO kiểm tra sân.

  * **\[If Sân trống\]:** DAO trả về danh sách sân.

  * **\[Else Trùng giờ\]:** DAO báo lỗi trùng giờ, View hiển thị thông báo lỗi.

**2\. Khung** Loop **(Vòng lặp):**

* **Chỉ dùng khi hệ thống tự động lặp (Thuật toán):** Ví dụ *Đề 43 (Xếp phòng thi tự động)*. Khung Loop sẽ bao trọn tầng DAO, thể hiện việc DAO lặp n lần để chia sinh viên vào các phòng trước khi lưu.

* **KHÔNG DÙNG LOOP cho việc người dùng chọn nhiều lần:** Thầy giáo rất ghét sơ đồ rối. Nếu người dùng chọn 5 cuốn sách, bạn CHỈ CẦN vẽ mũi tên Actor click chọn sách, và ghi chú \[1..5\] trên mũi tên đó. Không được vẽ cái khung Loop to đùng bao trọn màn hình, sơ đồ sẽ biến thành đống rác thị giác\!

#### **PHẦN 4: HACK TỐC ĐỘ VISUAL PARADIGM (Thao tác tay chuẩn)**

Vẽ Sequence Diagram bằng chuột bình thường sẽ mất 30 phút. Dùng Combo này bạn chỉ mất 10 phút:

1. **Khởi tạo siêu tốc:**

   * Không tự vẽ tay các Lifeline\! Hãy nhìn sang thanh **Model Explorer** (bên trái), mở thư mục chứa các Class của Ý 3.2 ra.

   * **Kéo & Thả:** Dùng chuột kéo thẳng các Class (HomeFrm, DAO...) thả vào màn hình Sequence. Nó sẽ tự biến thành Cột Lifeline với đúng tên, đúng chuẩn (View là hình tròn có vạch, DAO là hình tròn có mũi tên).

   * Tạo Actor: Bấm chữ A \--\> Click ra màn hình \--\> Gõ tên.

2. **Kéo mũi tên gọi hàm (Message):**

   * Di chuột vào đường đứt khúc (Lifeline) của cột nguồn \--\> Kéo sang đường đứt khúc của cột đích.

   * Một bảng menu sổ ra \--\> Chọn **Create Message**. (Hoặc VP sẽ tự động bắt các Hàm mà bạn đã khai báo trong Class ở Ý 3.2 cho bạn chọn luôn).

3. **Mũi tên trả về (Return Message):**

   * Di chuột vào cuối cái thanh chữ nhật (Activation) \--\> kéo ngược về cột gọi nó \--\> Chọn **Return Message** (Nó sẽ tự thành nét đứt).

4. **Tạo Khung Alt / Loop siêu nhanh:**

   * Quét chuột (Bôi đen) các mũi tên bạn muốn đưa vào khung IF/ELSE.

   * Click chuột phải \--\> Chọn **Create Combined Fragment** \--\> Chọn **Alt** (Nếu là rẽ nhánh) hoặc **Loop** (Nếu là vòng lặp).

   * Visual Paradigm sẽ tự động bọc cái khung vuông lại. Bạn double-click vào chữ \[condition\] để gõ điều kiện (Ví dụ: \[Sân trống\], \[Trùng lịch\]).

**🔥 BÍ QUYẾT TỐI HẬU CỦA ĐIỂM 10:** Giám khảo chấm Sequence Diagram theo kiểu **"Check chéo"**. Họ sẽ đọc dòng số 3 của Scenario (Ý 1), rồi nhìn xuống Sequence (Ý 4\) xem có đúng cái mũi tên mang tên đó không. Do đó, **bạn viết chữ gì ở Kịch bản, thì đem Y CHANG cái chữ đó gõ vào text của Mũi tên trong Sequence**. Đây là đỉnh cao của sự "Thống nhất" mà thầy giáo yêu cầu\!

