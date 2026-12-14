### **⏱ THỨ TỰ ĐIỀN BẢNG TỐI ƯU NHẤT (QUY TRÌNH 5 BƯỚC)**

Hãy chia đề bài làm 2 vùng:

* **Vùng 1 (Các gạch đầu dòng phía trên):** Nơi chứa Luật (Business Rules).  
* **Vùng 2 (Đoạn văn cuối có các dấu mũi tên \--\>):** Nơi chứa Hành động (Basic Flow, Actor).

Bạn hạy kẻ một bảng gồm **5 cụm nội dung** và điền đúng theo thứ tự 1 \--\> 5 sau đây:

#### 

#### ***BƯỚC 1: XÁC ĐỊNH THÔNG TIN CƠ BẢN (Nhìn vào Vùng 2\)***

* **Tên Use Case:** \* *Lấy ở đâu:* Nằm trong ngoặc kép "" ngay sau cụm từ *"Anh/chị hãy thực hiện modul..."*.  
* *Công thức viết:* Chép y nguyên. (VD: "Đăng kí thi đấu", "Thống kê doanh thu").  
* **Actor (Tác nhân):**  
* *Lấy ở đâu:* Danh từ chỉ người đứng ngay đầu chuỗi mũi tên.  
* *Công thức viết:* Ghi đích danh người đó. (VD: "Quản lí", "Nhân viên", "Ban tổ chức").  
* **Trigger (Kích hoạt):**  
* *Lấy ở đâu:* Hành động đầu tiên của Actor trước dấu mũi tên đầu tiên.  
* *Công thức viết:* "Actor chọn menu/chức năng \[Tên Use Case\]". (VD: "Quản lý chọn chức năng thống kê doanh thu").

#### ***BƯỚC 2: NHẶT LUẬT NGHIỆP VỤ (Nhìn vào Vùng 1 & Đoạn cuối Vùng 2\)***

* **Business Rules (Luật nghiệp vụ):**  
* *Lấy ở đâu:* Quét mắt các gạch đầu dòng ở Vùng 1\. Tìm các câu chứa: **"tối đa", "tối thiểu", "phạt x%", "trọng số", công thức tính toán**.  
* *Lưu ý ĐẶC BIỆT cho 66 đề này:* Nếu đề là dạng **"Thống kê"**, bạn phải đọc trong Vùng 2, tìm câu **"Sắp xếp theo chiều..."** và bốc câu đó vào làm Luật nghiệp vụ (BR). Rất nhiều sinh viên quên mất việc sắp xếp báo cáo chính là một Business Rule.  
* *Công thức viết:* Chép y nguyên các câu đó vào, đánh số BR1, BR2... (Bỏ qua mấy câu mô tả thuộc tính dông dài như "Mỗi sinh viên có mã, tên...").

#### ***BƯỚC 3: DỊCH CHUỖI MŨI TÊN (--\>) THÀNH LUỒNG CHÍNH***

* **Basic Flow (Luồng sự kiện chính):**  
* *Lấy ở đâu:* Dịch toàn bộ chuỗi mũi tên (--\>) ở Vùng 2\.  
* *Công thức viết (Ping-Pong):* Đánh số thứ tự 1, 2, 3...  
* **Bước lẻ (1, 3, 5...):** Luôn là Actor thao tác. Thêm chữ *"Actor click/chọn/nhập..."*  
* **Bước chẵn (2, 4, 6...):** Luôn là Hệ thống phản hồi. Thêm chữ *"Hệ thống hiển thị / lưu / in..."*  
* *Mẹo gộp bước:* Đừng chia quá nhỏ, hãy gộp 1 lần Actor làm \+ 1 lần Máy phản hồi vào chung 1 bước để đỡ phải viết nhiều dòng. (VD: *1\. NV chọn menu Mượn sách \--\> Hệ thống hiển thị giao diện mượn.*)

#### ***BƯỚC 4: BẺ NHÁNH BẮT LỖI (Kết hợp Bước 2 và 3\)***

* **Alternative Flow (Luồng rẽ nhánh):**  
* *Lấy ở đâu:* Tự suy luận bằng cách lấy luật ở Bước 2 đối chiếu vào luồng ở Bước 3\.  
* *Công thức cho 66 đề này (Chỉ cần ốp 1 trong 2 form sau):*  
* **Form A (Dành cho đề Thống kê/Tìm kiếm):** "Tại bước \[x\], nếu khoảng thời gian nhập vào không hợp lệ (Ngày bắt đầu \> Ngày kết thúc) hoặc không có dữ liệu \--\> Hệ thống báo rỗng và yêu cầu nhập lại."  
* **Form B (Dành cho đề Thêm/Sửa/Xóa/Giao dịch):** "Tại bước \[x\], nếu Actor vi phạm luật \[BR1/BR2\] (VD: mượn quá 5 quyển, đăng ký trùng giờ) \--\> Hệ thống báo lỗi và từ chối lưu."

#### ***BƯỚC 5: ĐIỀN VĂN MẪU KHÓA ĐUÔI (Học thuộc lòng)***

Chỉ mất 15 giây chép các câu sau vào để bảng trông chuyên nghiệp và kín kẽ:

* **Pre-Condition (Tiền ĐK):** "Actor đã đăng nhập thành công vào hệ thống. CSDL có sẵn dữ liệu liên quan."  
* **Post-Condition (Hậu ĐK):**  
* *Nếu đề Thống kê:* "Hệ thống hiển thị kết quả chính xác ra màn hình (Không làm thay đổi CSDL)."  
* *Nếu đề Giao dịch:* "Hệ thống cập nhật thành công dữ liệu vào CSDL và thông báo/in phiếu."  
* **Exception Flow (Ngoại lệ):** "Lỗi kết nối CSDL, hệ thống thông báo lỗi và yêu cầu thử lại."

### 

### 

### 

### 

### 

### 

### **BẢNG TỔNG HỢP CÔNG THỨC (Hãy nháp thử Form này ra giấy)**

Khi đi thi, bạn chỉ cần kẻ cái khung này và điền chữ vào các chỗ \[...\]:

| Trường thông tin | Nội dung cần điền |
| :---- | :---- |
| **Tên UC / Actor / Trigger** | **Tên UC:** \[Chép trong ngoặc kép đề bài\]   **Actor:** \[Chủ ngữ ngay trước mũi tên đầu tiên\]   **Trigger:** Actor chọn menu chức năng \[Tên UC\]. |
| **Pre/Post-Condition** | **Pre:** Actor đã đăng nhập, hệ thống có sẵn dữ liệu.   **Post:** \[Chọn 1 trong 2: Cập nhật CSDL thành công / Hiển thị báo cáo chính xác\]. |
| **Basic Flow** | **1\.** \[Actor làm gì\] \--\> \[Hệ thống hiển thị gì\]   **2\.** \[Actor nhập gì\] \--\> \[Hệ thống hiển thị gì\]   **3\.** \[Actor xác nhận\] \--\> \[Hệ thống lưu/in ra cái gì\]   *(Chép y nguyên theo thứ tự các dấu mũi tên ở Vùng 2\)*. |
| **Alternative & Exception** | **Alternative:** Nếu vi phạm luật \[BR...\] hoặc không tìm thấy dữ liệu \--\> Báo lỗi.   **Exception:** Lỗi mất kết nối CSDL \--\> Báo lỗi. |
| **Business Rules** | **BR1:** \[Chép câu có điều kiện tối đa/tối thiểu ở Vùng 1\]   **BR2:** \[Chép câu yêu cầu 'sắp xếp theo...' ở Vùng 2 nếu có\] |

### 

### 

### 

### 

### 

### 

### 

### **Bài kiểm tra nhỏ cho bạn:**

Hãy thử nhìn vào **Đề số 50** (Trang 52 \- Đặt sân bóng). Bạn có thấy ngay:

* **Tên UC:** "Đặt sân" \| **Actor:** Nhân viên (NV).  
* **Basic Flow:** Cứ chép dọc theo các dấu \--\> từ *"NV chọn chức năng... "* cho đến *"in phiếu đặt sân"*.  
* **BR:** Nhìn lên trên lấy câu *"Khách hàng phải đặt cọc trước ít nhất 10%"*.  
* **Alternative:** Nếu khách trả tiền cọc \< 10% \--\> Hệ thống từ chối lưu.

Bạn thấy công thức này đã đủ rõ ràng, rành mạch và loại bỏ 100% các yếu tố thừa thãi để "vào là làm luôn" chưa? Nếu OKE phần này, chúng ta sẽ sang Ý 2: Vẽ Biểu đồ lớp (có công thức còn bất ngờ hơn)\!  
 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### **1\. Bảng UC Spec cho Đề số 30 (Mô hình Sự kiện / Đăng ký)**

*Phân tích nhanh:* Đề thuộc nhóm Giao dịch/Đăng ký. Có luật chặn (tối đa 2 tay đua) và yêu cầu sắp xếp danh sách.

| Trường thông tin | Nội dung chi tiết |
| :---- | :---- |
| **Use Case Name** | Đăng kí thi đấu |
| **Actor(s)** | Ban tổ chức (BTC) |
| **Trigger** | BTC chọn chức năng "Đăng kí tay đua". |
| **Pre-Condition** | BTC đã đăng nhập thành công vào hệ thống. CSDL có sẵn dữ liệu về giải đấu, chặng đua, đội đua và tay đua. |
| **Post-Condition** | Hệ thống cập nhật thành công dữ liệu đăng ký vào CSDL và hiển thị thông báo. |
| **Basic Flow** | **1\.** BTC chọn chức năng đăng kí tay đua.   **2\.** Hệ thống hiển thị giao diện đăng kí tay đua cho mỗi chặng đấu.   **3\.** BTC chọn chặng đua và chọn đội đua từ danh sách sổ xuống.   **4\.** Hệ thống hiển thị danh sách các tay đua của đội đua đã chọn (được sắp xếp theo abc của họ tên).   **5\.** BTC tích chọn đúng 2 tay đua theo yêu cầu của đội và click "Đăng kí".   **6\.** Hệ thống lưu thông tin đăng ký vào CSDL và thông báo thành công. |
| **Alternative Flow** | **5a. Vi phạm số lượng đăng ký:**   Nếu BTC tích chọn nhiều hơn 2 tay đua hoặc ít hơn 2 tay đua \--\> Hệ thống báo lỗi vượt quá/chưa đủ số lượng cho phép và từ chối lưu dữ liệu.   **4a. Không có dữ liệu:**   Nếu đội đua chưa có tay đua nào \--\> Hệ thống thông báo danh sách rỗng. |
| **Exception Flow** | Lỗi mất kết nối cơ sở dữ liệu \--\> Hệ thống thông báo lỗi và yêu cầu BTC thử lại. |
| **Business Rules** | **BR1:** Ở mỗi chặng đua, mỗi đội chỉ được phép cho **tối đa 2 tay đua** tham dự.   **BR2:** Danh sách tay đua hiển thị để chọn phải luôn được **xếp theo thứ tự abc của họ tên**. |

###  

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### 

### **2\. Bảng UC Spec cho Đề số 34 (Mô hình Hóa đơn / Chi tiết)**

*Phân tích nhanh:* Đề thuộc nhóm Giao dịch Mượn/Trả. Có tính chất lặp lại (quét nhiều truyện) và có cho sẵn nhánh Alternative Flow trong ngoặc đơn (khách mới).

| Trường thông tin | Nội dung chi tiết |
| :---- | :---- |
| **Use Case Name** | Cho thuê truyện |
| **Actor(s)** | Nhân viên thu ngân (NV) |
| **Trigger** | Khách hàng mang truyện đến quầy, NV nhập tên khách hàng để tìm kiếm và tạo phiếu. |
| **Pre-Condition** | NV đã đăng nhập thành công vào hệ thống. CSDL có sẵn dữ liệu về Khách hàng và các Đầu truyện trong cửa hàng. |
| **Post-Condition** | Hệ thống lưu phiếu mượn thành công vào CSDL và in phiếu mượn cho khách hàng. |
| **Basic Flow** | **1\.** NV nhập tên Khách hàng (KH) và click tìm kiếm.   **2\.** Hệ thống trả về danh sách các KH có tên vừa nhập.   **3\.** NV click chọn tên KH trong danh sách.   **4\.** Hệ thống hiển thị giao diện thêm truyện mượn vào phiếu.   **5\.** NV click chọn tìm truyện theo tên, nhập tên truyện và click tìm.   **6\.** Hệ thống hiển thị danh sách các đầu truyện có tên vừa nhập.   **7\.** NV click chọn dòng đúng với quyển truyện do KH chọn thuê.   **8\.** Hệ thống thêm 1 dòng tương ứng với đầu truyện đó vào phiếu thuê mượn.   **9\. Lặp lại từ Bước 5 đến Bước 8** cho đến khi hết các đầu truyện KH chọn thuê.   **10\.** NV click tạo phiếu mượn.   **11\.** Hệ thống lưu vào CSDL và hiển thị phiếu mượn lên màn hình.   **12\.** NV click in ra.   **13\.** Hệ thống in phiếu mượn ra cho KH. |
| **Alternative Flow** | **3a. Khách hàng mượn lần đầu (Chưa có trong CSDL):**   NV không tìm thấy tên trong danh sách \--\> NV thao tác nhập mới thông tin KH \--\> Hệ thống lưu thông tin KH mới và tiếp tục chuyển sang Bước 4\.   **7a. Đầu truyện đã hết số lượng:**   Nếu quyển truyện KH chọn thuê hiện đã hết số lượng trong kho \--\> Hệ thống cảnh báo không khả dụng và từ chối thêm vào phiếu mượn. |
| **Exception Flow** | Lỗi mất kết nối cơ sở dữ liệu hoặc máy in bị lỗi \--\> Hệ thống thông báo lỗi và yêu cầu NV kiểm tra lại thiết bị/đường truyền. |
| **Business Rules** | **BR1:** Giá thuê truyện được tính theo ngày.   **BR2:** Mỗi lần mượn, khách hàng có thể mượn nhiều đầu truyện khác nhau.   **BR3:** Phiếu mượn phải chứa đủ thông tin bắt buộc: tên KH, ngày mượn, thông tin từng đầu truyện (tên, tác giả, NXB, năm XB, giá thuê) và dòng cuối ghi tổng số lượng đầu truyện mượn. |

 

### 

### **3\. Bảng UC Spec cho Đề số 13 (Mô hình Thống kê / Báo cáo)**

*Trích xuất từ đề:* "Quản lí chọn chức năng thống kê các tour theo doanh thu \--\> giao diện chọn thời gian thống kê (ngày bắt đầu \- kết thúc) hiện ra \--\> quản lí chọn xong bấm thống kê \--\> kết quả hiện ra... Sắp xếp theo tổng doanh thu, xếp từ cao đến thấp. NV click vào một dòng của một tour, hệ thống hiện ra danh sách chi tiết...".

| Trường thông tin | Nội dung chi tiết |
| :---- | :---- |
| **Use Case Name** | Thống kê tour theo doanh thu |
| **Actor(s)** | Quản lí |
| **Trigger** | Quản lí chọn chức năng thống kê các tour theo doanh thu. |
| **Pre-Condition** | Quản lí đã đăng nhập thành công vào hệ thống. Hệ thống có sẵn dữ liệu hóa đơn đặt tour. |
| **Post-Condition** | **Hệ thống hiển thị kết quả thống kê chính xác ra màn hình (Không làm thay đổi CSDL).** |
| **Basic Flow** | **1\.** Quản lí chọn chức năng thống kê các tour theo doanh thu .   **2\.** Hệ thống hiển thị giao diện chọn thời gian thống kê (ngày bắt đầu \- kết thúc) .   **3\.** Quản lí chọn thời gian xong và bấm "Thống kê" .   **4\.** Hệ thống hiển thị kết quả gồm danh sách các tour chi tiết (mã, tên, nơi xuất phát, nơi đến, trung bình số khách/tour, tổng doanh thu). Danh sách được sắp xếp theo tổng doanh thu từ cao đến thấp .   **5\.** Quản lí click vào một dòng của một tour .   **6\.** Hệ thống hiển thị danh sách chi tiết các hóa đơn của khách đã đặt mua tour đó (mỗi hóa đơn trên 1 dòng: id, tên khách, ngày giờ xuất phát, tổng số khách, tổng số tiền). |
| **Alternative Flow** | **3a. Thời gian thống kê không hợp lệ:**   Nếu Quản lí nhập Ngày bắt đầu lớn hơn Ngày kết thúc \--\> Hệ thống báo lỗi và yêu cầu nhập lại.   **4a. Không có dữ liệu bán hàng:**   Nếu trong khoảng thời gian đã chọn không có bất kỳ tour nào được bán \--\> Hệ thống hiển thị thông báo "Không có dữ liệu" (Luồng dừng lại, bỏ qua bước 5 và 6). |
| **Exception Flow** | Lỗi mất kết nối cơ sở dữ liệu \--\> Hệ thống thông báo lỗi và yêu cầu thử lại. |
| **Business Rules** | **BR1:** Kết quả thống kê bắt buộc phải được **sắp xếp theo tổng doanh thu, xếp từ cao đến thấp**. |

### 

### 

### 

### 

### 

### 

### **4\. ĐIỂM KHÁC BIỆT RÕ RỆT GIỮA 2 NHÓM ĐỀ**

Nhìn vào bảng trên đối chiếu với 2 bảng trước, bạn sẽ thấy ngay sự khác nhau ở cách áp dụng công thức:

1. **Post-Condition (Hậu điều kiện):**  
* *Nhóm Giao dịch:* Cập nhật thành công vào CSDL và in phiếu.  
* *Nhóm Thống kê:* Chỉ hiển thị kết quả ra màn hình **(Tuyệt đối không làm thay đổi CSDL)**.  
2. **Alternative Flow (Luồng rẽ nhánh bắt lỗi):**  
* *Nhóm Giao dịch:* Bắt các lỗi vi phạm luật nghiệp vụ khắt khe (VD: Quá 5 quyển, Chọn lố 2 tay đua).  
* *Nhóm Thống kê:* Bạn chỉ cần dùng 1 form duy nhất cho mọi đề: **Lỗi ngày tháng không hợp lệ** và **Lỗi không tìm thấy dữ liệu**. Rất nhàn\!  
3. **Business Rules (Luật nghiệp vụ):**  
* *Nhóm Giao dịch:* Lấy các câu điều kiện chặn (tối đa, tối thiểu, tiền phạt) ở phần gạch đầu dòng.  
* *Nhóm Thống kê:* Chính là câu **"Sắp xếp theo thứ tự..."**  nằm chình ình ngay trong đoạn văn chứa mũi tên. Đừng bao giờ quên bốc câu này vào mục Luật nghiệp vụ.  
4. **Đuôi của Basic Flow (Cách kết thúc luồng):**  
* *Nhóm Giao dịch:* Luôn kết thúc bằng chữ Submit / OK / In hóa đơn / Lưu hệ thống.  
* *Nhóm Thống kê:* Luôn kết thúc bằng việc **"Click vào 1 dòng \--\> Hiện ra chi tiết"**.

Khi đi thi, đọc đề xong bạn chỉ cần phân loại xem nó thuộc Nhóm 1 hay Nhóm 2\. Xác định xong, bạn "kích hoạt" ngay bộ văn mẫu tương ứng cho 4 điểm trên. Bạn sẽ không bao giờ bị lạc đề\!  
 

