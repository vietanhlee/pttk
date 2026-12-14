# Hướng dẫn làm bài thi Phân tích và thiết kế hệ thống thông tin

**Phạm vi:** cách xử lý chung cho ngân hàng 37 đề, chưa phân nhóm đề hoặc lập công thức riêng cho từng nghiệp vụ. Có một ví dụ xuyên suốt dựa trên Đề 3 để minh họa cách nối các câu. Bảng kịch bản chính để ở dạng mẫu điền, không điền sẵn cho một use case cụ thể.

**Mục tiêu:** trong 90 phút, làm đủ các sản phẩm, đúng nghiệp vụ và thống nhất từ đầu đến cuối; dành thời gian cho nội dung và quan hệ trước khi chỉnh hình thức.

## Mục lục

1. [Căn cứ và cách sử dụng tài liệu](#1-căn-cứ-và-cách-sử-dụng-tài-liệu)
2. [Toàn bài phải có những gì?](#2-toàn-bài-phải-có-những-gì)
3. [Đọc đề và chuẩn bị trước khi vẽ](#3-đọc-đề-và-chuẩn-bị-trước-khi-vẽ)
4. [Câu 1: use case và kịch bản](#4-câu-1-use-case-và-kịch-bản)
5. [Câu 2: lớp thực thể ở mức phân tích](#5-câu-2-lớp-thực-thể-ở-mức-phân-tích)
6. [Câu 3a: biểu đồ trình tự](#6-câu-3a-biểu-đồ-trình-tự)
7. [Câu 3b: biểu đồ lớp thiết kế](#7-câu-3b-biểu-đồ-lớp-thiết-kế)
8. [Câu 4a: ERD và bảng dữ liệu](#8-câu-4a-erd-và-bảng-dữ-liệu)
9. [Câu 4b: khung lớp Java](#9-câu-4b-khung-lớp-java)
10. [Câu 5: biểu đồ gói và triển khai](#10-câu-5-biểu-đồ-gói-và-triển-khai)
11. [Ví dụ xuyên suốt từ một đề](#11-ví-dụ-xuyên-suốt-từ-một-đề)
12. [Thao tác trên Visual Paradigm và tổ chức bài nộp](#12-thao-tác-trên-visual-paradigm-và-tổ-chức-bài-nộp)
13. [Phân bổ 90 phút và xử lý khi thiếu thời gian](#13-phân-bổ-90-phút-và-xử-lý-khi-thiếu-thời-gian)
14. [Danh sách tự kiểm tra trước khi nộp](#14-danh-sách-tự-kiểm-tra-trước-khi-nộp)
15. [Địa chỉ tra cứu trong tài liệu nguồn](#15-địa-chỉ-tra-cứu-trong-tài-liệu-nguồn)

## 1. Căn cứ và cách sử dụng tài liệu

### 1.1. Thứ tự ưu tiên

Tài liệu được xây dựng bằng cách đối chiếu:

1. [HuongDanLamBai.md](../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md): lời thầy dặn do bạn ghi lại, là căn cứ ưu tiên về cách trình bày bài thi.
2. [Ngân hàng câu hỏi năm 2025](../../TaiLieuGoc/NganHangDe/NHCHT%20-%20Phan%20tich%20thiet%20ke%20HTTT%20-%20theo%20CLO%20-%202025.pdf): xác định chính xác phạm vi, câu hỏi, thời lượng và tiêu chí chấm.
3. [Bài tập lớn ExamPTIT của nhóm 05](../../TaiLieuGoc/BaiTapLon/BaoCao_BTL_Nhom05_ExamPTIT.pdf): ưu tiên tham khảo cách tổ chức và ký hiệu của mẫu đã học.
4. [Bài giảng Phân tích và thiết kế](../../TaiLieuGoc/BaiGiang/PhanTich&Thietke.pdf): bổ sung cách xác định lớp, quan hệ, hiện thực hóa use case, ánh xạ dữ liệu và kiến trúc.

Các trang ghi trong hướng dẫn này là **số trang PDF, tính từ trang đầu tiên của file**. Hình lấy từ bài tập lớn được ghi rõ nguồn; chúng minh họa cách trình bày, không phải đáp án cho mọi đề.

**Khi thi, luôn đọc yêu cầu trên đề thực tế.** Nếu đề thực tế hoặc giảng viên coi thi yêu cầu cụ thể khác, thực hiện yêu cầu đó. Những điểm bạn đã ghi là chưa chắc, đặc biệt câu 5b, được đánh dấu và giải thích riêng; không coi suy luận bổ sung là lời thầy đã xác nhận.

### 1.2. Thang điểm nói gì về cách ưu tiên?

Trang 1 ngân hàng quy định: 90 phút; 5 câu, mỗi câu 2 điểm. Trong mỗi câu:

| Tiêu chí | Tỷ trọng được ghi trong ngân hàng | Việc cần làm |
| --- | --- | --- |
| Chọn đúng biểu đồ hoặc đúng dạng kịch bản/code | 10% | Không trả lời nhầm loại sản phẩm |
| Thao tác được với công cụ và thành phần biểu đồ | 10% | Dùng đúng phần tử Visual Paradigm, hình đọc được |
| Áp dụng đúng và đủ quy trình | 30% | Có đủ các bước cần thiết của yêu cầu |
| Kết quả đúng nội dung yêu cầu | 50% | Đúng tác nhân, dữ liệu, thông điệp, quan hệ và kết quả nghiệp vụ |

Đây không phải bảng chia điểm chi tiết cho từng mũi tên. Không thể suy ra rằng vẽ một hình bất kỳ hoặc viết thật nhiều sẽ chắc chắn được một mức điểm cố định.

**Cách làm có lợi:** hoàn thành đủ các ý và đúng bản chất trước; sau đó sửa tính nhất quán, bội số và lỗi cú pháp; cuối cùng mới căn chỉnh hình đẹp hơn.

### 1.3. Những gì không cần tự thêm

Với cấu trúc ngân hàng hiện tại, không tự dành thời gian cho biểu đồ hoạt động, trạng thái, thành phần, thiết kế từng màn hình, SQL đầy đủ, dự án Java chạy được hoặc báo cáo lý thuyết dài. Bài tập lớn có những phần đó vì phạm vi lớn hơn bài thi.

Nếu đề thực tế bổ sung một yêu cầu, yêu cầu đó trở thành việc phải làm. Rút gọn phần trình bày không đồng nghĩa bỏ yêu cầu của đề.

## 2. Toàn bài phải có những gì?

### 2.1. Bảng sản phẩm cần nộp

Gọi hai chức năng được hỏi là **UC-A** và **UC-B**. Đây chỉ là tên tạm trong lúc đọc đề; khi nộp phải ghi tên chức năng thực tế.

| Phần | Sản phẩm nên trình bày | Số lượng mặc định | Lấy đầu vào từ đâu? |
| --- | --- | --- | --- |
| Câu 1a | Use Case Diagram có hai chức năng và phần phân rã hợp lý | 1 hình chung; có thể tách 2 hình khi chật | Đề bài |
| Câu 1b | Kịch bản UC-A và kịch bản UC-B | 2 bảng | Luồng nghiệp vụ của đề và câu 1a |
| Câu 2a, 2b | Class Diagram pha phân tích, chỉ các lớp thực thể | 2 hình, mỗi use case một hình | Danh từ, dữ liệu, hành vi trong hai kịch bản |
| Câu 3a | Sequence Diagram, theo lựa chọn thầy cho phép | 2 hình, mỗi use case một hình | Kịch bản và lớp thực thể |
| Câu 3b | Class Diagram pha thiết kế có view, controller, entity | 2 hình, mỗi use case một hình | Câu 2 và các thông điệp ở câu 3a |
| Câu 4a | ERD có bảng, cột, PK, FK, quan hệ | 1 hình gộp hai use case | Hợp nhất các lớp thực thể của câu 2 |
| Câu 4b | Khung Java cho các lớp tham gia hai use case | Một phần code, chia theo từng lớp; lớp chung viết một lần | Lớp, phương thức và tương tác ở câu 3 |
| Câu 5a | Package Diagram gom các lớp đã thiết kế | Thường 1 hình chung | Các lớp ở câu 3 |
| Câu 5b | Deployment Diagram kiến trúc J2EE ba tầng | Thường 1 hình hệ thống | Các phần mềm phải chạy, nơi chạy và nơi lưu dữ liệu |

Theo cách gộp mặc định trên, có **10 hình và 2 bảng kịch bản**, ngoài phần Java. Số hình có thể thay đổi do cách tách use case hoặc bố cục, không phải chỉ tiêu cứng của đề.

**Riêng câu 2:** theo lời thầy trong `HuongDanLamBai.md`, hai biểu đồ lớp phân tích cho hai use case có thể thể hiện luôn phần xác định lớp và phần xây dựng biểu đồ. Không cần viết thêm một bài phân tích danh từ dài.

**Riêng câu 3a:** ngân hàng ghi communication diagram; lời thầy cho phép biểu đồ cộng tác hoặc trình tự và ưu tiên trình tự. Hướng dẫn này chọn trình tự theo lời thầy, không khẳng định hai loại là cùng một loại UML.

### 2.2. Mạch nối cần nhớ

```text
Đề bài
  -> Hai mục tiêu của người dùng
  -> Use case + hai kịch bản
  -> Các thực thể và quan hệ
  -> Tương tác actor / view / controller / entity
  -> Lớp thiết kế có kiểu và chữ ký phương thức
  -> Khung Java

Các thực thể và quan hệ -> ERD / các bảng
Các lớp thiết kế        -> Biểu đồ gói
Phần mềm + dữ liệu      -> Biểu đồ triển khai
```

Ví dụ, nếu kịch bản có chọn nhiều mặt hàng kèm số lượng và đơn giá, thì phải có chỗ biểu diễn từng dòng giao dịch. Lớp chi tiết đó phải đi tiếp sang ERD và code. Không được viết kịch bản có chi tiết, nhưng lớp và bảng chỉ còn một hóa đơn chứa tên hàng dạng chuỗi.

## 3. Đọc đề và chuẩn bị trước khi vẽ

### 3.1. Đọc phần yêu cầu trước, đọc mô tả sau

Đề thường giới thiệu cả một hệ thống với nhiều chức năng, nhưng câu 1a chỉ chọn hai chức năng. Khoanh đúng hai chức năng đó trước khi xác định phạm vi các câu sau.

Phạm vi mặc định là dữ liệu và lớp đủ phục vụ **hai chức năng được hỏi**. Không vẽ toàn bộ chức năng của cả thư viện, siêu thị hoặc gara chỉ vì chúng xuất hiện ở đoạn giới thiệu.

Một use case thống kê có thể cần hóa đơn, chi tiết và khách hàng dù đề không yêu cầu vẽ use case bán hàng. Cần dữ liệu phục vụ thống kê không đồng nghĩa phải làm thêm toàn bộ chức năng bán hàng.

### 3.2. Lập một bảng nháp ngắn

| Điều cần chốt | UC-A | UC-B |
| --- | --- | --- |
| Tác nhân thao tác trực tiếp | ... | ... |
| Kết quả người dùng muốn đạt | ... | ... |
| Dữ liệu nhập, chọn hoặc quét | ... | ... |
| Dữ liệu hiển thị hoặc in | ... | ... |
| Dữ liệu cần lưu hoặc cập nhật | ... | ... |
| Có lặp không? Lặp đoạn nào? | ... | ... |
| Điều kiện kiểm tra quan trọng | ... | ... |
| Trường hợp chỉ phát sinh khi cần | ... | ... |

Không nhất thiết đưa bảng nháp này vào bài nộp. Nó giúp tránh phải đổi mô hình ở cuối giờ.

### 3.3. Gạch chân đúng loại từ

| Dấu hiệu trong đề | Thường chuyển thành |
| --- | --- |
| Người trực tiếp dùng hệ thống | Actor |
| “Tìm”, “đặt”, “nhập”, “duyệt”, “thống kê” | Mục tiêu use case; sau đó thành xử lý ở controller |
| Đối tượng có dữ liệu và định danh | Lớp thực thể |
| Tên, mã, số lượng, ngày, trạng thái | Thuộc tính; chưa tự động là lớp |
| “Mỗi”, “nhiều”, “một”, “của” | Manh mối xác định quan hệ và bội số |
| “Lặp đến khi hết” | Vòng lặp trong kịch bản và khung `loop` trong trình tự |
| “Nếu chưa có thì thêm mới” | Nhánh có điều kiện; có thể dùng `extend` khi mô hình hóa thành use case con |
| “Chọn một dòng để xem chi tiết” | Phải có bước lấy và hiển thị chi tiết, không dừng ở danh sách |
| “Theo số lượng”, “theo số lần”, “theo doanh thu” | Chỉ tiêu tổng hợp khác nhau; không được thay lẫn |

Ngân hàng có chỗ tiêu đề thống kê và câu mô tả bên trong dùng từ chưa khớp. Khi gặp, đối chiếu tên chức năng được hỏi ở câu 1a với toàn bộ đoạn mô tả, chọn cách hiểu có căn cứ và ghi một giả thiết ngắn nếu cần. Không tự tính doanh thu khi đề yêu cầu số lượng.

### 3.4. Chốt quy ước tên

Chọn một cách viết rồi giữ nguyên toàn bài:

- Tên hiển thị use case: tiếng Việt có dấu, bắt đầu bằng động từ.
- Lớp: `PascalCase`, ví dụ `PhieuNhap`, `ChiTietPhieuNhap`.
- Thuộc tính, phương thức: `camelCase`, ví dụ `ngayNhap`, `tinhTongTien()`.
- View: `Form...`; controller: `...Controller`; entity: tên đối tượng nghiệp vụ.
- Không dùng cùng lúc `ChiTietNhap`, `DongNhap`, `ChiTietPhieuNhap` để chỉ một lớp mà không có giải thích.

Lớp dùng chung cho hai use case là **một lớp**, chỉ xuất hiện ở hai góc nhìn. Khi hợp nhất ERD, code và gói, không nhân đôi lớp đó.

## 4. Câu 1: use case và kịch bản

### 4.1. Ý a: biểu đồ use case phải trả lời gì?

Biểu đồ cần cho thấy: **ai dùng hệ thống, để làm gì, chức năng bắt buộc dùng lại phần nào, phần mở rộng xuất hiện khi nào**.

Nó không thể hiện thứ tự thực hiện như lưu đồ. Các bước trước sau được thể hiện trong kịch bản và biểu đồ trình tự.

### 4.2. Những phần tử cần vẽ

| Phần tử | Cách thể hiện | Chú ý |
| --- | --- | --- |
| Actor | Hình người, ngoài biên hệ thống | Người hoặc hệ thống bên ngoài có tương tác trực tiếp |
| Biên hệ thống | Khung chữ nhật có tên hệ thống | Use case nằm bên trong |
| Use case | Hình ellipse có tên | Dùng tên mục tiêu/hành vi, không dùng tên lớp |
| Actor tham gia use case | Đường liền nối actor với ellipse | Thường không cần đầu mũi tên |
| `«include»` | Nét đứt, đầu mũi tên mở | Từ use case bao gồm đến use case được bao gồm |
| `«extend»` | Nét đứt, đầu mũi tên mở | Từ use case mở rộng đến use case cơ sở |
| Generalization | Nét liền, tam giác rỗng | Từ phần chuyên biệt đến phần tổng quát; chỉ dùng khi cần |

Nhớ viết đúng **include**, **extend**. Không viết `incloud`, không vẽ hai chiều cho cùng một quan hệ.

### 4.3. Chọn tên use case con thế nào?

Theo lời thầy, cần phân rã hai chức năng bằng include/extend hợp lý. Mỗi use case con nên đại diện cho một phần việc có ý nghĩa trong nghiệp vụ: tìm đối tượng, chọn đối tượng, lập chứng từ, xác nhận hoặc thêm mới đối tượng liên quan.

Không biến từng lần nhấn chuột, nhập từng ký tự hoặc mỗi câu lệnh lập trình thành một ellipse. Một chức năng ngắn không cần bị kéo dài bằng nhiều use case con giống nhau về ý nghĩa.

Một cách đặt tên:

```text
Use case chính:  [Động từ chỉ mục tiêu] + [Đối tượng nghiệp vụ]
Use case con:    [Động từ chỉ phần việc] + [Đối tượng liên quan]
Use case mở rộng: [Hành vi bổ sung] + [Đối tượng] + điều kiện kích hoạt
```

Chỉ bổ sung phần việc có căn cứ từ đề hoặc cần thiết để hoàn thành mục tiêu. Không tự thêm thanh toán trực tuyến, duyệt qua nhiều cấp hay gửi email nếu đề không đòi hỏi.

### 4.4. Phân biệt include và extend bằng hai câu hỏi

**Include:** khi luồng nghiệp vụ cần phần xử lý này, use case chính gọi phần đó như một bộ phận của nó. Nếu đã tách phần bắt buộc ra, không để use case chính thành công mà chưa thực hiện phần cần thiết ấy.

```text
[Use case chính] - - - «include» - - -> [Phần việc được gọi]
```

**Extend:** use case cơ sở vẫn có hành vi hoàn chỉnh khi không phát sinh phần mở rộng. Phần mở rộng được chèn thêm khi điều kiện đúng.

```text
[Phần việc bổ sung] - - - «extend» - - -> [Use case cơ sở]
                         [điều kiện]
```

Ví dụ cho tình huống “tìm nhà cung cấp, nếu chưa có thì thêm mới”:

```text
[Nhập tài liệu] - - «include» - -> [Tìm và chọn nhà cung cấp]
[Thêm nhà cung cấp] - «extend» -> [Tìm và chọn nhà cung cấp]
                      [chưa có nhà cung cấp phù hợp]
```

Mũi tên `extend` trỏ về use case đang được bổ sung hành vi. Không đảo chiều chỉ vì “thêm mới” xảy ra sau “tìm”. Trong kịch bản phải mô tả sau khi thêm thành công thì chọn nhà cung cấp mới và tiếp tục luồng nhập.

Không bắt buộc phải có cả include và extend trong mọi chức năng. Nếu không có phần mở rộng hợp lý, không bịa một nhánh chỉ để đủ hai loại đường nối.

### 4.5. Hình mẫu từ bài tập lớn

![Mẫu include và extend trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_usecase_include_extend.png)

*Nguồn: ExamPTIT, hình 13, trang PDF 25. Các mũi tên include đi từ chức năng đang phân rã đến phần xử lý con; “Xem điểm” mở rộng “Nộp bài”. Khi dùng ý tưởng này, bổ sung điều kiện “ca thi cho phép xem điểm” theo kịch bản, không hiểu rằng mọi lần nộp đều được xem điểm.*

Bạn học **ký hiệu và cách tách phần việc** từ hình, không thay mỗi chữ “thi” bằng chữ của đề khác rồi giữ nguyên mô hình.

### 4.6. Xử lý đăng nhập và tác nhân phụ

- Bài tập lớn dùng quan hệ include đến “Đăng nhập”. Có thể giữ quy ước này khi làm theo mẫu môn học; cần thể hiện nhất quán với kịch bản.
- Nếu phạm vi use case bắt đầu khi người dùng đã đăng nhập, ghi điều đó ở tiền điều kiện và tập trung hình vào chức năng được hỏi. Không diễn giải include thành việc bắt người dùng nhập lại mật khẩu ở mọi thao tác.
- Với chức năng đăng ký tài khoản/thành viên, không đặt tiền điều kiện “đã có chính tài khoản đang đăng ký”. Nếu đề có câu mở đầu chung “sau khi đăng nhập”, cần giải thích phạm vi đăng ký cho người chưa có tài khoản hoặc xác định rõ ai đăng ký hộ ai.
- Khách hàng đưa yêu cầu cho nhân viên nhưng không trực tiếp thao tác phần mềm không tự động là actor của mọi use case tại quầy. Actor chính thường là nhân viên thao tác; khách hàng chỉ là actor hỗ trợ nếu thực sự có tương tác với hệ thống trong phạm vi đang mô hình hóa.
- Không tự vẽ CSDL như actor của hệ thống ứng dụng; nó thuộc hạ tầng bên trong trong mô hình đang xét.

### 4.7. Các bước vẽ nhanh trên Visual Paradigm

1. Tạo `Use Case Diagram`, đặt tên rõ `C1a_UseCase`.
2. Thêm `System`/biên hệ thống và ghi tên hệ thống của đề.
3. Đặt actor bên ngoài; đặt hai use case chính bên trong.
4. Nối actor với đúng chức năng họ thực hiện.
5. Thêm các use case con bắt buộc bằng connector `Include`.
6. Thêm phần mở rộng có căn cứ bằng `Extend`, ghi điều kiện hoặc note gắn với đường mở rộng.
7. Đọc lại từng đường theo chiều mũi tên. Kiểm tra biểu đồ không bị biến thành một chuỗi bước nối tiếp.

Nếu hai nhánh quá chật, tách hai hình theo use case, giữ tên hệ thống và lớp tác nhân nhất quán.

### 4.8. Ý b: mẫu bảng kịch bản để điền

Theo lời thầy, mỗi use case chỉ cần sáu mục dưới đây. Sao chép mẫu thành **hai bảng riêng**, rồi thay phần trong dấu ngoặc vuông bằng nội dung của đề.

| Thành phần | Nội dung cần điền |
| --- | --- |
| **Tên use case** | `[Tên đúng của chức năng được hỏi; thống nhất với câu 1a]` |
| **Tác nhân chính** | `[Vai trò trực tiếp khởi tạo hoặc thực hiện chức năng trên hệ thống]` |
| **Tiền điều kiện** | `[Những điều đã phải đúng trước khi bắt đầu: quyền truy cập, dữ liệu nền cần có, trạng thái cần thiết. Không điền hành động sẽ được làm trong luồng chính.]` |
| **Hậu điều kiện** | `[Khi thành công: thông tin được hiển thị, chứng từ được tạo, dữ liệu hoặc trạng thái được lưu/cập nhật.]`<br>`[Khi hủy hoặc thất bại: dữ liệu nào không được ghi, dữ liệu nào được giữ nguyên; chỉ khẳng định trong phạm vi thao tác thực sự được hoàn tác.]` |
| **Luồng cơ bản** | `1. [Tác nhân chọn chức năng hoặc gửi yêu cầu bắt đầu.]`<br>`2. [Hệ thống hiển thị thông tin/form/danh sách cần thiết.]`<br>`3. [Tác nhân nhập, chọn hoặc quét dữ liệu.]`<br>`4. [Hệ thống kiểm tra điều kiện cụ thể. Nếu hợp lệ/đúng thì thực hiện phản hồi tương ứng và tiếp tục.]`<br>`5. [Tác nhân thực hiện thao tác nghiệp vụ tiếp theo.]`<br>`6. [Nếu có lặp: ghi rõ lặp từ bước nào đến bước nào, với từng đối tượng nào và khi nào dừng.]`<br>`7. [Tác nhân xác nhận hoàn tất khi chức năng có thao tác xác nhận.]`<br>`8. [Hệ thống kiểm tra điều kiện hoàn tất. Nếu thỏa mãn thì truy xuất/lưu/cập nhật theo đúng loại chức năng.]`<br>`9. [Hệ thống hiển thị kết quả, thông báo hoặc in chứng từ theo đề.]` |
| **Luồng ngoại lệ / thay thế** | `4a. Nếu [điều kiện đối lập với bước 4], hệ thống [thông báo/xử lý cụ thể]; [quay lại bước ... hoặc kết thúc].`<br>`8a. Nếu [điều kiện hoàn tất không thỏa mãn], hệ thống [xử lý cụ thể]; [giữ dữ liệu/quay lại bước .../kết thúc].`<br>`8b. Nếu [lỗi lưu trong chức năng có ghi dữ liệu], hệ thống [không ghi dở dang/hoàn tác phần giao dịch liên quan, thông báo]; [cách kết thúc hoặc thử lại].`<br>`7a. Nếu [tác nhân hủy khi chức năng cho phép hủy], hệ thống [kết quả hủy], use case kết thúc.` |

**Không phải mọi use case đều có chín bước, lưu dữ liệu hoặc in giấy.** Đây là các vị trí nội dung để chọn và điền. Với chức năng tra cứu, bước cuối chủ yếu là truy xuất và hiển thị; không thêm hành động lưu chỉ vì mẫu có nhắc đến nó.

### 4.9. Viết luồng chính và ngoại lệ đúng lời thầy

Ở mỗi chỗ có nhánh ngoại lệ, viết rõ cặp đối ứng:

```text
Luồng cơ bản, bước k:
Hệ thống kiểm tra [điều kiện]. Nếu [điều kiện đúng] thì [tiếp tục xử lý gì].

Luồng ngoại lệ, bước ka:
Nếu [điều kiện sai] thì hệ thống [phản hồi gì]; quay lại bước j hoặc kết thúc.
```

Không chỉ viết “hệ thống kiểm tra” rồi bỏ mất kết quả kiểm tra. Không viết ngoại lệ chung chung như “nếu lỗi thì báo lỗi” mà không chỉ ra lỗi gì, hệ thống làm gì và người dùng tiếp tục ở đâu.

Với một nhánh thành công khác, chẳng hạn “thêm mới đối tượng chưa có”, có thể đặt trong dòng **Luồng ngoại lệ / thay thế** để vẫn giữ sáu mục. Nêu rõ đó là nhánh thay thế hợp lệ, không gọi mọi nhánh rẽ là lỗi.

Không tìm thấy dữ liệu có thể được mô tả là nhánh kết quả rỗng; nó không đồng nghĩa lỗi kết nối CSDL. Hủy trước khi lưu khác với lỗi sau khi đã ghi một phần dữ liệu.

### 4.10. Tự kiểm câu 1

- Hai chức năng được hỏi đều có hình và kịch bản.
- Actor đúng người thao tác trực tiếp.
- Include và extend đúng chiều, nhánh mở rộng có điều kiện.
- Kịch bản có đủ sáu mục, các bước có chủ thể rõ ràng.
- Tất cả bước “lặp”, “xem chi tiết”, “xác nhận”, “in” mà đề yêu cầu đều đã được giữ.
- Ngoại lệ gắn về đúng số bước, có điểm quay lại hoặc kết thúc.
- Hậu điều kiện khớp kết quả cuối luồng; chức năng chỉ đọc không tự làm thay đổi dữ liệu.

## 5. Câu 2: lớp thực thể ở mức phân tích

### 5.1. Mục tiêu và mức chi tiết

Vẽ **hai Class Diagram pha phân tích**, mỗi hình thể hiện các thực thể cần cho một use case. Theo lời thầy, chưa cần kiểu thuộc tính, kiểu trả về hoặc tham số chi tiết. Cần có tên lớp, thuộc tính cơ bản, hành vi phù hợp, quan hệ và bội số.

Không đưa `Form...`, `...Controller`, nút bấm hoặc CSDL vào hình này. Các lớp biên và điều khiển sẽ xuất hiện trong câu 3.

### 5.2. Tìm lớp bằng bốn bước

1. Liệt kê nhanh các danh từ có ý nghĩa trong kịch bản.
2. Loại từ chỉ hệ thống chung, thao tác giao diện hoặc thông tin mơ hồ: “thông tin”, “kết quả”, “menu”, “nút”.
3. Tách thuộc tính khỏi lớp: tên, mã, ngày, số lượng thường thuộc một đối tượng cụ thể.
4. Giữ lại đối tượng có định danh, dữ liệu, quan hệ hoặc trách nhiệm nghiệp vụ cần cho chức năng.

Hai câu hỏi giúp phát hiện lớp bị thiếu:

- “Khi tắt hệ thống rồi mở lại, cần biết đối tượng hoặc giao dịch nào?”
- “Nếu một chứng từ có nhiều dòng, số lượng và giá của từng dòng đang được lưu ở đâu?”

**Đừng tự động biến actor thành lớp thực thể.** Một actor tìm kiếm có thể chỉ là vai trò bên ngoài; nếu chức năng không cần thông tin hồ sơ của họ, không bắt buộc có một entity tương ứng chỉ để hình trông nhiều lớp hơn.

### 5.3. Phân biệt đối tượng danh mục, giao dịch và chi tiết

| Loại dữ liệu | Ý nghĩa | Thuộc tính thường cần |
| --- | --- | --- |
| Đối tượng danh mục | Người, hàng hóa, tài liệu, dịch vụ hoặc tài nguyên được quản lý | Mã, tên và thông tin cần để tìm/hiển thị |
| Giao dịch/chứng từ | Một lần đặt, nhập, bán, mượn hoặc sử dụng | Mã, thời điểm, bên liên quan, trạng thái nếu nghiệp vụ có |
| Chi tiết giao dịch | Một dòng trong một giao dịch | Đối tượng được chọn, số lượng, đơn giá tại thời điểm giao dịch hoặc thông tin riêng của dòng |

Đây là cách kiểm tra dữ liệu chung, không phải yêu cầu mỗi đề phải có đủ ba loại. Một use case tra cứu đơn giản có thể chỉ cần một lớp danh mục.

**Số lượng giao dịch** thường nằm ở lớp chi tiết, không nằm ở chính đối tượng danh mục. **Giá tại lần giao dịch** cũng phải được giữ ở chi tiết khi cần tra cứu lịch sử; thay giá hiện tại của hàng hóa không được làm thay đổi hóa đơn cũ.

### 5.4. Viết thuộc tính và phương thức

Ví dụ hình thức một lớp ở mức phân tích:

```text
PhieuNhap
----------------------
- maPhieuNhap
- ngayNhap
- nhaCungCap
- nhanVien
- dsChiTiet
----------------------
+ themChiTiet()
+ kiemTraHopLe()
+ tinhTongTien()
```

Ở giai đoạn này chưa cần viết `maPhieuNhap: String` hoặc `themChiTiet(ct: ChiTietPhieuNhap): void`.

Phương thức nên liên quan đến dữ liệu/trách nhiệm của lớp: kiểm tra hợp lệ, thêm chi tiết, tính tổng hoặc đổi trạng thái. Không gán `hienThiForm()` cho thực thể chứng từ.

Theo ghi chép của bạn, nếu thiếu thời gian, cố gắng có **ít nhất một phương thức hợp lý cho mỗi lớp**. Đây là cách hoàn thành theo hướng dẫn môn học, không phải quy tắc rằng mọi lớp thực thể trong mọi dự án bắt buộc có đúng một phương thức.

### 5.5. Chọn đúng quan hệ

| Quan hệ | Khi dùng | Ký hiệu, chiều cần nhớ |
| --- | --- | --- |
| Association, kết hợp | Hai loại đối tượng có liên hệ nghiệp vụ | Đường liền; nếu không cần chỉ hướng truy cập thì không thêm mũi tên |
| Aggregation, kết tập | Toàn thể chứa các phần có thể tồn tại độc lập | Hình thoi rỗng ở phía toàn thể |
| Composition, hợp thành | Phần thuộc về một chủ thể, không có ý nghĩa tồn tại riêng trong mô hình đó | Hình thoi đặc ở phía toàn thể |
| Generalization, kế thừa | “A là một loại B” và thay thế được trong ngữ cảnh đang xét | Đường liền, tam giác rỗng trỏ về lớp cha |
| Dependency, phụ thuộc | Một lớp dùng kiểu hoặc dịch vụ của lớp khác | Nét đứt, mũi tên từ bên dùng đến bên được dùng; thường xuất hiện rõ hơn ở pha thiết kế |

Đừng dùng kế thừa để nói “có một”. Chứng từ **có** nhiều dòng chi tiết; chứng từ không **là một loại** dòng chi tiết.

Đừng dùng composition cho mọi quan hệ một-nhiều. Một khách hàng có nhiều hóa đơn không có nghĩa xóa hồ sơ khách thì lịch sử hóa đơn phải biến mất. Nếu không có căn cứ về sở hữu và vòng đời, association thường rõ nghĩa hơn.

### 5.6. Bội số: ghi ở đâu và đọc thế nào?

| Ký hiệu | Ý nghĩa |
| --- | --- |
| `1` | Đúng một |
| `0..1` | Có thể không có, hoặc có một |
| `0..*` hoặc `*` | Không có hoặc nhiều |
| `1..*` | Ít nhất một |
| `m..n` | Từ m đến n |

**Con số sát lớp nào nói số đối tượng của lớp đó ứng với một đối tượng ở đầu kia.**

```text
NhaCungCap  "1" ---------------- "0..*" PhieuNhap
```

Đọc: một phiếu nhập thuộc một nhà cung cấp; một nhà cung cấp có thể chưa có phiếu nhập hoặc có nhiều phiếu.

```text
PhieuNhap  "1" ◆--------------- "1..*" ChiTietPhieuNhap
```

Hình thoi nằm sát `PhieuNhap`: một phiếu nhập đã hoàn tất có ít nhất một chi tiết; mỗi chi tiết thuộc một phiếu nhập.

Nếu mô hình lưu cả phiếu nháp rỗng, phía chi tiết có thể là `0..*`, kèm ràng buộc “khi xác nhận phải có ít nhất một dòng”. Phải xác định đang mô hình hóa trạng thái nào; không chọn `1..*` chỉ vì nhìn quen.

### 5.7. Quan hệ nhiều-nhiều và lớp chi tiết

Khi nhiều giao dịch có thể chứa cùng một mặt hàng và mỗi giao dịch có nhiều mặt hàng, quan hệ gốc là nhiều-nhiều. Nếu liên kết còn có số lượng, giá, thời điểm hoặc trạng thái riêng, cần lớp liên kết/chi tiết.

Cách dễ dùng xuyên suốt bài thi:

```text
GiaoDich 1 -------- 1..* ChiTietGiaoDich
MatHang  1 -------- 0..* ChiTietGiaoDich
```

Không vừa giữ một quan hệ nhiều-nhiều “chứa” trực tiếp, vừa thêm hai đường qua chi tiết mô tả đúng cùng thông tin mà không giải thích. Cách dùng lớp chi tiết như một lớp thông thường giúp chuyển sang Java và ERD nhanh hơn.

Nếu dùng đúng ký hiệu UML `Association Class`, nó được nối bằng nét đứt vào **đường association**, không phải chỉ nối nét đứt tùy ý đến hai lớp. Trong bài thi, cách lớp chi tiết tường minh thường dễ vẽ và kiểm tra hơn.

### 5.8. Hình mẫu và cách làm nhanh

![Lớp phân tích trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_lop_phan_tich.png)

*Nguồn: ExamPTIT, hình 17, trang PDF 41. Chú ý thuộc tính và phương thức chưa có kiểu chi tiết; hình thoi đặc nằm ở phía Đề thi và Câu hỏi, tương ứng toàn thể chứa bộ phận.*

Trình tự làm:

1. Đặt các lớp thực thể vào hình của UC-A.
2. Thêm mã, thông tin cần nhập/hiển thị, quan hệ dạng tham chiếu và thuộc tính nghiệp vụ cần thiết.
3. Nối quan hệ, ghi bội số ở hai đầu.
4. Thêm phương thức phù hợp, kiểm tra đối tượng nhận trách nhiệm.
5. Làm tương tự với UC-B, dùng cùng định nghĩa cho lớp chung.

Ưu tiên kiểm tra quan hệ và lớp chi tiết trước khi thêm nhiều thuộc tính phụ. Một use case chỉ có một lớp phù hợp vẫn được vẽ bằng một class; không tự thêm quan hệ giả để lấp chỗ trống.

## 6. Câu 3a: biểu đồ trình tự

### 6.1. Chọn một cách thể hiện theo lời thầy

Làm **hai Sequence Diagram**, mỗi use case một hình. Không cần vẽ thêm Communication Diagram cho cùng một luồng nếu đề và lời thầy không yêu cầu cả hai.

Biểu đồ trình tự trả lời: **đối tượng nào gửi yêu cầu, đối tượng nào xử lý, xử lý theo thứ tự nào, khi lặp hoặc sai điều kiện thì đi đâu**.

Không chỉ vẽ `Actor -> Hệ thống -> CSDL` rồi dừng nếu câu hỏi cần tìm ra các lớp tham gia. Cách đó không thể hiện được trách nhiệm của view, controller và thực thể để dùng tiếp cho câu 3b.

### 6.2. Bố trí các đối tượng

Khung dễ đọc từ trái sang phải:

```text
Actor | form:FormChucNang | ctrl:ChucNangController | Các đối tượng thực thể cần dùng
```

| Vai trò | Nhận/gửi gì? | Không nên làm gì? |
| --- | --- | --- |
| Actor | Chọn chức năng, nhập dữ liệu, xác nhận, nhận thông tin hiển thị | Gọi thẳng phương thức lưu của entity |
| View/boundary | Nhận thao tác và dữ liệu, gọi controller, trình bày kết quả | Tự xử lý toàn bộ nghiệp vụ hoặc tự viết CSDL |
| Controller/control | Điều phối các bước, kiểm tra điều kiện, gọi thực thể và xử lý truy xuất/lưu theo mô hình đã chọn | Ôm mọi dữ liệu và mọi phép tính vốn thuộc thực thể |
| Entity | Giữ dữ liệu và thực hiện hành vi của đối tượng nghiệp vụ | Biết nút bấm hoặc tên màn hình cụ thể |

Trong BTL, các đối tượng dùng ký hiệu boundary/control/entity. Bạn có thể dùng các phần tử đó trong Visual Paradigm hoặc lifeline có tên lớp và stereotype rõ ràng.

`ctrl:NhapTaiLieuController` là một đối tượng tên `ctrl` thuộc lớp `NhapTaiLieuController`. **Lớp** nằm ở biểu đồ lớp; **đối tượng thuộc lớp đó** tham gia biểu đồ trình tự.

Không đặt cả hai actor của hai use case vào cùng một hình trình tự nếu họ thực hiện hai luồng độc lập. Một actor phụ chỉ cần xuất hiện nếu có trao đổi thực sự trong kịch bản đó.

### 6.3. Nét, mũi tên và khung cần dùng

| Thành phần | Cách dùng |
| --- | --- |
| Lifeline | Đường nét đứt đi xuống từ đầu đối tượng; thời gian tiến từ trên xuống |
| Synchronous call | Đường liền, đầu mũi tên đặc; bên gọi chờ xử lý xong |
| Return/reply | Đường nét đứt, đầu mũi tên mở; ghi giá trị/kết quả trả lại nếu cần |
| Activation | Thanh chữ nhật mảnh trên lifeline trong đoạn đang thực hiện xử lý |
| Self-message | Đường gọi quay về cùng lifeline, thể hiện một phương thức nội bộ |
| Create message | Lời tạo đối tượng; lifeline của đối tượng mới bắt đầu ở vị trí được tạo |
| `loop` | Bao đoạn lặp, ghi đối tượng/điều kiện lặp |
| `alt` | Hai hoặc nhiều nhánh thay thế, mỗi nhánh có guard trong `[...]` |
| `opt` | Một đoạn tùy chọn, thực hiện khi guard đúng |

Không dùng đường nét đứt cho mọi lời gọi chỉ vì nghĩ đó là “giao tiếp”. Lời gọi và dữ liệu trả về có ý nghĩa khác nhau. Không cần vẽ message bất đồng bộ nếu nghiệp vụ không đòi hỏi.

### 6.4. Chuyển kịch bản thành thông điệp

Làm theo các bước:

1. Đọc một lượt luồng cơ bản, đánh dấu các hành động của actor và phản hồi của hệ thống.
2. Chọn view, controller và các thực thể thật sự được dùng. Không đưa mọi lớp của hệ thống lên hình.
3. Vẽ actor gửi thao tác đến view.
4. Vẽ view gọi controller bằng tên xử lý và dữ liệu đầu vào.
5. Vẽ controller gọi các thực thể theo đúng trách nhiệm, hoặc self-call cho phần điều phối/truy xuất đã quy ước.
6. Vẽ kết quả trả về để view có đủ thông tin hiển thị.
7. Bao các bước lặp trong `loop`; thêm `alt`/`opt` ở các điểm kiểm tra tương ứng kịch bản.
8. Đối chiếu ngược: mỗi lời gọi quan trọng được nhận bởi lớp nào thì lớp đó phải có phương thức tương ứng ở câu 3b.

Một bước kịch bản có thể được tách thành nhiều thông điệp. Ngược lại, một message có thể tóm tắt vài chi tiết thao tác nhỏ. Không cần ép số message bằng số bước kịch bản.

### 6.5. Đặt tên message để dùng được cho câu sau

Nên dùng dạng tên phương thức đối với lời gọi giữa các đối tượng phần mềm:

```text
form -> ctrl: timTheoTen(tuKhoa)
ctrl --> form: dsKetQua
form -> form: hienThiDanhSach(dsKetQua)
```

Trong ví dụ này, `timTheoTen(...)` phải nằm trong controller; `hienThiDanhSach(...)` phải nằm trong form. `dsKetQua` là dữ liệu trả về, không phải phương thức mà form phải có tên `dsKetQua()`.

Đối với thao tác của con người có thể ghi “nhập từ khóa và nhấn Tìm”. Không bắt actor phải phát ra tên hàm Java y hệt.

**Đặc biệt:** nếu controller gọi `entity.tinhTongTien()`, thì phương thức đó nằm ở entity nhận lời gọi, không nằm ở actor hoặc view. Khi đã chọn kiểu trả về ở câu 3b, kiểm tra giá trị trả về trên trình tự có khớp không.

### 6.6. Biểu diễn tra cứu và lưu dữ liệu ở mức bài thi

Tra cứu toàn bộ danh mục cần một nơi chịu trách nhiệm truy vấn, chẳng hạn controller, lớp Home hoặc DAO tùy mô hình. **Một đối tượng mặt hàng cụ thể không tự nhiên biết mọi mặt hàng trong CSDL.**

Theo cách rút gọn của BTL, có thể đặt bước truy xuất/lưu ở controller, biểu diễn bằng self-message có tên rõ như `truyVanTheoTen(...)` hoặc `luuGiaoDich(...)`, kèm note rằng đây là thao tác với CSDL. Khi đó các phương thức tự gọi này cũng phải xuất hiện ở lớp controller nếu đang vẽ chi tiết chữ ký.

Nếu thêm `...DAO`/`...Home` để thể hiện truy cập dữ liệu, phải giữ nó nhất quán ở biểu đồ thiết kế, code và gói. Không bắt buộc tự thêm một hệ thống repository/service phức tạp để giải bài thi nếu mô hình theo mẫu BTL đã đủ.

Việc không vẽ DAO ở sơ đồ rút gọn không có nghĩa ứng dụng thực tế không cần thực hiện lưu hoặc truy vấn.

### 6.7. Vẽ lặp, điều kiện và ngoại lệ

**Lặp:** chỉ bao phần lặp, không bao luôn bước hoàn tất một lần cuối.

```text
loop [với mỗi đối tượng người dùng muốn thêm]
    tìm/chọn đối tượng
    nhập thông tin riêng của dòng
    thêm dòng vào danh sách tạm
end

xác nhận toàn bộ danh sách
kiểm tra và lưu giao dịch
```

**Rẽ nhánh:** guard phải phản ánh kết quả kiểm tra trước đó.

```text
ctrl -> doiTuong: kiemTraHopLe()
doiTuong --> ctrl: hopLe

alt [hopLe]
    lưu/cập nhật phần dữ liệu cần thiết
    trả kết quả thành công
else [không hợp lệ]
    trả thông báo cần sửa
end
```

Không vẽ xử lý thành công nằm sau khung `alt` nếu nhánh lỗi cũng sẽ chạy tiếp vào xử lý ấy. Một nhánh báo lỗi phải quay lại nhập, dừng xử lý hoặc có kết thúc rõ.

**Tùy chọn:** dùng `opt [điều kiện]` khi chỉ cần thêm một đoạn, không cần mô tả hai phương án tương ứng. `extend` ở use case là quan hệ giữa các use case; `opt`/`alt` ở trình tự là cách mô tả xử lý có điều kiện. Không coi chúng là các ký hiệu thay thế máy móc cho nhau.

Với nghiệp vụ có nhiều dòng, nên tách **danh sách tạm** và **giao dịch được xác nhận**: người dùng chưa xác nhận thì không tự phát sinh chứng từ chính thức, trừ khi đề quy định lưu nháp.

### 6.8. Hình tham khảo

![Trình tự pha phân tích trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_tuan_tu.png)

*Nguồn: ExamPTIT, hình 22, trang PDF 53. Hình thể hiện actor, boundary, control, entity; khung lặp và hai nhánh hợp lệ/không hợp lệ. Khi thi có thể vẽ gọn hơn, nhưng vẫn phải giữ các bước nghiệp vụ chính và điểm quyết định.*

Hình pha thiết kế chi tiết hơn của cùng chức năng nằm ở trang PDF 97, hình 49. Không cần vẽ cả hai mức trình tự nếu đề chỉ yêu cầu một biểu đồ tương tác cho mỗi use case.

### 6.9. Nếu chọn biểu đồ cộng tác

Theo quyền lựa chọn thầy đã cho, bạn có thể dùng Communication Diagram khi quen tay hơn:

1. Đặt actor và các đối tượng tham gia.
2. Nối các đối tượng có trao đổi message.
3. Gắn message có chiều gửi và số thứ tự, ví dụ `1`, `1.1`, `1.2`, `2`.
4. Ghi điều kiện bằng `[...]`, ghi rõ xử lý lặp theo ký hiệu công cụ hỗ trợ.

Biểu đồ này không có trục thời gian dọc như trình tự; **số thứ tự và nhãn message rất quan trọng**. Chỉ có đường nối giữa các đối tượng mà không có thông điệp chưa giải thích được luồng thực hiện.

## 7. Câu 3b: biểu đồ lớp thiết kế

### 7.1. Biến kết quả phân tích thành thiết kế

Làm hai hình, mỗi use case một hình. Với mỗi hình:

1. Giữ các thực thể và quan hệ nghiệp vụ đã xác định ở câu 2.
2. Thêm các lớp giao diện và điều khiển đã dùng ở câu 3a.
3. Chia bố cục thành ba nhóm `view`, `controller`, `entity`/`model`.
4. Bổ sung kiểu dữ liệu, phạm vi truy cập, tham số và kiểu trả về.
5. Đối chiếu từng message gọi trong trình tự với phương thức của lớp nhận.

Bài tập lớn gọi tầng thực thể là `model`; lời thầy ghi `entity`. Hai tên có thể được dùng cho cùng nhóm thực thể trong bài này. Chọn một tên để dùng xuyên suốt code và biểu đồ gói.

### 7.2. Phân công trách nhiệm cụ thể

| Nhóm | Thuộc tính nên có khi cần | Phương thức thường gặp |
| --- | --- | --- |
| View | Dữ liệu đang nhập, đối tượng đang chọn, danh sách hiển thị, thông báo | Hiển thị form, xử lý nhấn nút, hiển thị danh sách/chi tiết, hiển thị lỗi |
| Controller | Tham chiếu cần cho điều phối nếu thiết kế lưu chúng; có thể không có trường dữ liệu | Tìm kiếm, kiểm tra điều kiện, điều phối tạo/lưu/cập nhật, trả kết quả |
| Entity | Dữ liệu nghiệp vụ, tham chiếu một đối tượng, danh sách đối tượng liên quan | Kiểm tra hợp lệ, thêm chi tiết, tính toán, cập nhật trạng thái |

Không thêm thuộc tính vào controller chỉ để ngăn thuộc tính không bị trống. BTL cũng có controller không giữ dữ liệu. Ngược lại, nếu code có trường tham chiếu đến DAO hoặc một controller khác thì thiết kế phải thể hiện phù hợp.

### 7.3. Cú pháp UML cần viết

Thuộc tính:

```text
- tenThuocTinh: KieuDuLieu
```

Phương thức:

```text
+ tenPhuongThuc(tenThamSo: KieuThamSo): KieuTraVe
```

Ví dụ:

```text
- ngayNhap: LocalDateTime
- dsChiTiet: List<ChiTietPhieuNhap>
+ themChiTiet(ct: ChiTietPhieuNhap): void
+ kiemTraHopLe(): boolean
+ tinhTongTien(): BigDecimal
```

Dấu `-` là `private`, dấu `+` là `public`. Không viết thuộc tính theo thứ tự Java vào ngăn UML rồi ở code lại dùng thứ tự UML.

### 7.4. Chọn kiểu dữ liệu nhanh

| Dữ liệu | Kiểu Java/UML thường phù hợp | Cần nhớ |
| --- | --- | --- |
| Mã, tên, số điện thoại | `String` | Số điện thoại không phải số dùng để cộng; mã có thể có chữ hoặc số 0 đầu |
| Số lượng, số lần | `int` | Kiểm tra điều kiện số dương hoặc không âm theo nghiệp vụ |
| Ngày | `LocalDate` | Không có giờ |
| Ngày giờ | `LocalDateTime` | Dùng cho thời điểm giao dịch/lịch |
| Đúng/sai | `boolean` | Hàm kiểm tra thường trả về kiểu này |
| Tiền | `BigDecimal` | Phù hợp phép tính tiền; dùng thống nhất từ thuộc tính đến phương thức |
| Điểm, số liệu tính toán | `double` hoặc kiểu đã chọn | Khi có thể chưa có giá trị, cân nhắc `Double` hoặc cách biểu diễn kết quả rỗng |
| Một đối tượng liên quan | Tên lớp, ví dụ `NhaCungCap` | Không chỉ giữ mã trong OO nếu thiết kế cần truy cập đối tượng |
| Nhiều đối tượng | `List<TenLop>` | Quan hệ một-nhiều thường cần một collection ở chiều truy cập tương ứng |
| Trạng thái | `String` hoặc enum | Dùng cùng tập giá trị trong thiết kế và code |

Không bắt buộc dùng mọi kiểu ở bảng. Chọn kiểu mà bạn viết được đúng và giữ nhất quán. Không đổi tùy tiện giữa `double` và `BigDecimal` ở hai câu rồi vẫn coi chữ ký khớp nhau.

### 7.5. Nối ba nhóm bằng quan hệ gì?

Trong sơ đồ rút gọn theo BTL:

```text
View - - -> Controller - - -> Entity
```

Các đường này là dependency: từ bên **dùng** đến bên **được dùng**. Không phải mũi tên trả về dữ liệu trong sequence.

- Form gọi controller: form phụ thuộc controller.
- Controller dùng các thực thể: controller phụ thuộc những thực thể đó.
- Nếu form có thuộc tính hoặc chữ ký dùng kiểu thực thể, form cũng phụ thuộc entity. BTL trang 115 thể hiện cả phụ thuộc này.
- Entity không cần phụ thuộc ngược vào form chỉ để thông báo kết quả. Trong cách làm đang chọn, kết quả đi ngược theo lời gọi/trả về; điều đó không tự tạo dependency ngược trong biểu đồ lớp.

Nếu một đối tượng **lưu tham chiếu** đến đối tượng khác như một trường thành viên, association có hướng cũng có thể phù hợp hơn chỉ dependency. Không vẽ đồng thời nhiều loại quan hệ trùng nhau mà không có ý nghĩa riêng.

Các association/composition giữa entity vẫn giữ bội số nghiệp vụ. Không đổi mọi đường giữa thực thể thành dependency chỉ vì hình đã chuyển sang “thiết kế”.

### 7.6. Những gì phải thêm so với câu 2

| Nội dung | Câu 2 | Câu 3b |
| --- | --- | --- |
| Lớp thực thể | Có | Giữ và hoàn thiện |
| Lớp view/controller | Chưa đưa vào hình lớp thực thể | Có |
| Kiểu thuộc tính | Có thể lược theo lời thầy | Ghi rõ |
| Tham số và kiểu trả về | Có thể lược theo lời thầy | Ghi rõ |
| Phạm vi truy cập | Có thể thể hiện đơn giản | Nên thể hiện đầy đủ phần cần sinh code |
| Quan hệ nghiệp vụ và bội số | Có | Giữ nhất quán |
| Phụ thuộc giữa nhóm phần mềm | Chưa phải trọng tâm | Có |

### 7.7. Hình mẫu

![Lớp thiết kế ba nhóm trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_lop_thiet_ke.png)

*Nguồn: ExamPTIT, hình 44, trang PDF 85. So với hình phân tích của cùng chức năng, đã thêm form và controller; thực thể có kiểu dữ liệu và chữ ký phương thức rõ ràng.*

Khi thiếu thời gian, đừng vẽ lại toàn bộ bằng tay từ đầu nếu có thể tái sử dụng bố cục. Tuy nhiên, phải kiểm tra cách Visual Paradigm sao chép model element để không vô tình sửa luôn phiên bản phân tích; xem mục 12.3.

## 8. Câu 4a: ERD và bảng dữ liệu

### 8.1. Đầu ra cần có

Ngân hàng yêu cầu xây dựng các bảng dữ liệu từ lớp thực thể; theo lời thầy, thể hiện bằng **một ERD gộp cả hai use case**.

Để hình tự giải thích được, mỗi bảng cần tên, cột cần thiết, kiểu dữ liệu, khóa chính, khóa ngoại và quan hệ. Không chỉ vẽ các hộp tên thực thể hoặc chỉ một ERD khái niệm thiếu khóa.

Không cần viết toàn bộ câu lệnh `CREATE TABLE` khi đề không yêu cầu SQL. Có thể bổ sung lược đồ quan hệ dạng một dòng/bảng nếu ảnh khó đọc hoặc cần làm rõ khóa.

### 8.2. Sáu bước chuyển từ lớp sang bảng

1. Lấy **hợp** các lớp thực thể ở hai hình câu 2, loại trùng lớp chung.
2. Mỗi lớp thực thể cần lưu được xét thành một bảng; không tự biến form/controller thành bảng.
3. Chọn khóa chính đủ phân biệt bản ghi; đưa các thuộc tính đơn cần lưu thành cột.
4. Chuyển quan hệ sang khóa ngoại hoặc bảng trung gian theo quy tắc dưới đây.
5. Kiểm tra kiểu, khả năng rỗng, tính duy nhất và ràng buộc nghiệp vụ quan trọng.
6. Đọc lại từng quan hệ: từ bản ghi con có xác định được bản ghi cha không, và một bản ghi cha có thể có bao nhiêu bản ghi con?

Một lớp kết quả thống kê tạm hoặc DTO không nhất thiết có bảng riêng. Trường tính được cũng không bắt buộc lưu. Cần biết dữ liệu gốc nào cho phép tính lại kết quả đó.

### 8.3. Quy tắc ánh xạ quan hệ

| Quan hệ ở mô hình lớp | Chuyển sang quan hệ dữ liệu |
| --- | --- |
| Một-nhiều | Đặt FK ở bảng phía nhiều, tham chiếu PK của phía một |
| Một-một | Đặt FK ở phía phù hợp và thêm `UNIQUE`; `NOT NULL` nếu liên kết ở phía đó bắt buộc |
| Nhiều-nhiều | Tạo bảng trung gian chứa hai FK; chọn PK ghép hoặc một PK riêng kèm ràng buộc duy nhất thích hợp |
| Lớp chi tiết/lớp liên kết có thuộc tính riêng | Tạo bảng chi tiết chứa FK đến các bên và các cột của liên kết |
| Composition | Thường có FK đến chủ thể; quy tắc vòng đời/xóa phải được quyết định theo nghiệp vụ |
| Kế thừa | Chọn một chiến lược ánh xạ và dùng nhất quán; không nối FK tùy ý mà gọi là kế thừa |

Ví dụ một-nhiều:

```text
NhaCungCap(maNhaCungCap PK, tenNhaCungCap, ...)
PhieuNhap(maPhieuNhap PK, ngayNhap, maNhaCungCap FK -> NhaCungCap, ...)
```

Khóa ngoại nằm ở `PhieuNhap`, không phải một cột chứa danh sách mã phiếu bên trong `NhaCungCap`.

### 8.4. Khóa chính của bảng chi tiết

Có hai cách thường dùng, chọn theo quy tắc của bài:

```text
Cách A: ChiTiet(maPhieu PK/FK, maDoiTuong PK/FK, soLuong, donGia)
Cách B: ChiTiet(maChiTiet PK, maPhieu FK, maDoiTuong FK, soLuong, donGia)
```

Cách A chỉ phù hợp nếu một cặp `maPhieu, maDoiTuong` có tối đa một dòng. Nếu cùng đối tượng có thể xuất hiện nhiều dòng khác giá/lô, cặp ấy không đủ phân biệt; dùng số dòng hoặc mã chi tiết riêng.

Với cách B, chỉ thêm `UNIQUE(maPhieu, maDoiTuong)` khi nghiệp vụ thật sự không cho lặp cặp đó. **Không có một lựa chọn khóa chi tiết đúng cho mọi đề.**

### 8.5. Đọc ký hiệu chân chim

| Ký hiệu cạnh đầu quan hệ | Ý nghĩa |
| --- | --- |
| Một gạch biểu thị số lượng một | Một; cần xem thêm tính bắt buộc/tùy chọn của đầu đó |
| Vòng tròn | Có thể bằng không |
| Chân chim | Nhiều |
| Vòng tròn + chân chim | Không hoặc nhiều |
| Gạch bắt buộc + chân chim | Một hoặc nhiều |
| Hai gạch theo ký pháp dùng trong hình | Đúng một |

Trong Visual Paradigm, ưu tiên chọn multiplicity/optionality trong thuộc tính connector để công cụ sinh ký hiệu. Kiểm tra ý nghĩa hai đầu thay vì chỉ bắt chước hình dạng chân chim.

**Đừng nhầm nét liền/nét đứt của ERD với association/dependency UML.** Trong ký pháp của ERD ở BTL, nét liền cho quan hệ định danh: FK thuộc PK của bảng con; nét đứt cho quan hệ không định danh: FK không thuộc PK của bảng con. Nó không có nghĩa “quan hệ thật/quan hệ không thật”.

### 8.6. Kiểu dữ liệu và ràng buộc cần chú ý

| Loại dữ liệu | Kiểu SQL gợi ý |
| --- | --- |
| Mã và tên | `VARCHAR(n)` với độ dài phù hợp |
| Số lượng/số lần | `INTEGER` |
| Tiền | `DECIMAL(p, s)` hoặc `NUMERIC(p, s)` |
| Ngày | `DATE` |
| Ngày giờ | `TIMESTAMP` hoặc kiểu tương ứng của DBMS đã chọn |
| Cờ đúng/sai | `BOOLEAN` hoặc kiểu tương ứng |
| Trạng thái | `VARCHAR(n)`/kiểu mã trạng thái đã quy ước |

Các ràng buộc giá trị cần đọc từ nghiệp vụ: số lượng dương, ngày kết thúc không trước ngày bắt đầu, một cặp gán không được lặp, một mã định danh là duy nhất.

FK ở bảng con có thể bảo đảm nó tham chiếu đến cha hợp lệ; riêng quy tắc **mỗi cha phải có ít nhất một con** thường chưa được bảo đảm chỉ bởi FK. Ví dụ, phiếu đã xác nhận phải có ít nhất một dòng cần được kiểm tra trong thao tác xác nhận/giao dịch lưu. Ghi bội số trên hình phải đi cùng cách xử lý có lý ở câu 3 và code.

Không mặc định `ON DELETE CASCADE` cho mọi quan hệ. BTL có áp dụng nó cho một số quan hệ sở hữu cụ thể; lịch sử giao dịch có thể cần được bảo toàn hoặc chỉ cho hủy bằng trạng thái.

### 8.7. Nếu có kế thừa

Để dễ trình bày, có thể dùng “mỗi lớp một bảng”: bảng lớp con dùng PK đồng thời FK đến bảng lớp cha, thuộc tính chung đặt ở cha. Bài giảng còn trình bày các chiến lược khác; không cần dùng cùng lúc nhiều chiến lược.

Nếu không có kế thừa cần thiết trong phạm vi hai use case thì không tự thêm lớp cha để rồi phải giải quyết thêm một bài ánh xạ.

### 8.8. Hình mẫu

![ERD trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_erd.png)

*Nguồn: ExamPTIT, hình 55, trang PDF 103; phần giải thích khóa và đường nối ở trang 104–105. Hình minh họa bảng nghiệp vụ, bảng trung gian, PK/FK và quan hệ. Bài thi chỉ lấy phần cần cho hai use case, không mặc định phải có đủ số bảng như BTL.*

### 8.9. Tự kiểm câu 4a

- Bảng chung của hai use case chỉ xuất hiện một lần.
- Có PK cho từng bảng, có FK đúng phía nhiều.
- Không có cột kiểu “danh sách tên sản phẩm” thay cho các dòng chi tiết.
- Số lượng/giá từng dòng nằm đúng bảng.
- Quan hệ một-một có ràng buộc duy nhất phù hợp.
- Một bảng thống kê được thêm vì thực sự lưu dữ liệu, không chỉ vì có màn hình thống kê.
- Kiểu và tên cột cho phép đối chiếu với thuộc tính của entity.

## 9. Câu 4b: khung lớp Java

### 9.1. Viết đến mức nào?

Ngân hàng yêu cầu **khung lớp, phạm vi thuộc tính/biến và giải thích phương thức** từ các lớp tham gia câu 3a. Theo lời thầy, có thể gõ code trực tiếp vào DOCX; không cần tạo dự án hoặc nộp file `.java` nếu đề không yêu cầu.

Từ đó, cách làm phù hợp là:

1. Liệt kê hợp các lớp phần mềm tham gia hai use case, đối chiếu biểu đồ thiết kế.
2. Viết khung Java cho từng lớp; lớp chung chỉ viết một lần.
3. Có các trường với phạm vi và kiểu khớp thiết kế.
4. Có các phương thức khớp tên, tham số, kiểu trả về; chú thích ngắn cho phần xử lý chưa cài đặt.
5. Viết thật phần tính toán/kiểm tra ngắn nếu làm nhanh được; không triển khai UI, kết nối DB và framework đầy đủ khi đề chỉ đòi khung.

Actor bên ngoài không tự động trở thành lớp Java phải sinh code. Nếu có entity hồ sơ của actor trong thiết kế thì viết entity đó.

**Đừng chỉ viết entity rồi quên view/controller đã xuất hiện ở câu 3.** Nếu đề thực tế giới hạn rõ một tập lớp, viết đúng tập đó; còn theo câu hỏi chung của ngân hàng, lấy các lớp thực sự tham gia tương tác làm phạm vi.

### 9.2. Cú pháp khung cơ bản

Ví dụ dưới là một **lớp Java độc lập, có cú pháp hoàn chỉnh** để thấy vị trí các thành phần; tên `TenLop` là tên minh họa cần thay khi thi:

```java
public class TenLop {
    private String ma;
    private String ten;

    public TenLop() {
    }

    public TenLop(String ma, String ten) {
        this.ma = ma;
        this.ten = ten;
    }

    public String getMa() {
        return ma;
    }

    public void setTen(String ten) {
        this.ten = ten;
    }

    // Kiểm tra hai trường bắt buộc trước khi xử lý tiếp.
    public boolean kiemTraHopLe() {
        return ma != null && !ma.isBlank()
                && ten != null && !ten.isBlank();
    }
}
```

`String.isBlank()` dùng được từ Java 11. Nếu môi trường học dùng Java cũ hơn, có thể thay kiểm tra chuỗi bằng `!ten.trim().isEmpty()` sau khi đã kiểm tra `ten != null`.

### 9.3. Đổi ký pháp UML sang Java

| UML | Java |
| --- | --- |
| `- ma: String` | `private String ma;` |
| `+ getMa(): String` | `public String getMa() { return ma; }` |
| `+ setTen(ten: String): void` | `public void setTen(String ten) { this.ten = ten; }` |
| `+ kiemTraHopLe(): boolean` | `public boolean kiemTraHopLe() { ... }` |
| `- nhaCungCap: NhaCungCap` | `private NhaCungCap nhaCungCap;` |
| `- dsChiTiet: List<ChiTietPhieuNhap>` | `private List<ChiTietPhieuNhap> dsChiTiet = new ArrayList<>();` |
| Kế thừa một lớp | `public class LopCon extends LopCha { ... }` |
| Thực thi interface | `public class Lop implements TenInterface { ... }` |

Các dấu `...` trong bảng là phần thân cần thay, **không được chép nguyên dấu ba chấm vào Java như một câu lệnh**.

### 9.4. Những cú pháp hay dùng

| Việc cần làm | Cú pháp mẫu | Lỗi cần tránh |
| --- | --- | --- |
| Khai báo thuộc tính | `private int soLuong;` | Quên `;`, ghi `soLuong: int` theo UML |
| Khởi tạo đối tượng | `TaiLieu tl = new TaiLieu(...);` | Gọi constructor không tồn tại hoặc thiếu tham số |
| Constructor | `public TaiLieu(String ma, String ten) { ... }` | Ghi `void` trước constructor |
| Gán vào trường | `this.ten = ten;` | Viết `ten = ten;` rồi không thay đổi trường |
| Danh sách | `List<TaiLieu> ds = new ArrayList<>();` | Thiếu import, chưa khởi tạo danh sách |
| Thêm vào danh sách | `ds.add(taiLieu);` | Thêm nhầm kiểu đối tượng |
| Duyệt danh sách | `for (TaiLieu tl : ds) { ... }` | Dùng `=` thay cho dấu `:` của vòng for-each |
| So sánh chuỗi | `"DA_XAC_NHAN".equals(trangThai)` | Dùng `==` để so nội dung chuỗi |
| Điều kiện | `if (soLuong <= 0) { ... }` | Bỏ nhánh xử lý khi không hợp lệ |
| Trả kết quả | `return ketQua;` | Thiếu return trên một đường đi của hàm có kiểu trả về |
| Hàm không trả dữ liệu | `public void hienThi() { ... }` | Dùng `return true;` trong hàm `void` |
| Báo dữ liệu không hợp lệ | `throw new IllegalArgumentException("...");` | Trả thành công dù chưa xử lý |
| Khung chưa cài đặt | `throw new UnsupportedOperationException("...");` | Thân hàm chỉ có chú thích mà thiếu return |
| Ngày giờ | `LocalDateTime.now()` | Thiếu `java.time.LocalDateTime` |
| Nhân tiền với số lượng | `donGia.multiply(BigDecimal.valueOf(soLuong))` | Dùng toán tử `*` với `BigDecimal` |

Dấu `...` trong cột cú pháp là vị trí cần thay bằng đối số/câu lệnh cụ thể. Khi đã viết một khối code nộp bài, phải điền thành cú pháp thật.

Những import thường cần:

```java
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
```

Chỉ thêm import được dùng. Các kiểu `String`, `int`, `boolean` không cần import.

### 9.5. Khung phương thức chưa triển khai

Khi đề chỉ yêu cầu sinh khung, có thể dùng dạng sau **bên trong lớp phù hợp**, cùng với các kiểu `TaiLieu`, `List` đã khai báo/import:

```java
// Truy vấn các tài liệu có tên chứa từ khóa.
public List<TaiLieu> timTheoTen(String tuKhoa) {
    throw new UnsupportedOperationException("Khung truy vấn tài liệu");
}
```

`throw` kết thúc đường thực thi nên không cần thêm một giá trị `return` giả. Bài giảng cũng có mẫu khung dùng `UnsupportedOperationException` ở chương 1.

Không nên viết `return true;` cho mọi hàm lưu, hoặc trả một danh sách rỗng cố định rồi giải thích rằng đã truy vấn được CSDL. Cần phân biệt **khung chưa cài đặt** với **xử lý đã thực hiện**.

Với phép tính hoặc kiểm tra đơn giản, viết thân hàm thật sẽ thể hiện rõ nghiệp vụ hơn một `throw` chung chung. Không thể bảo đảm một cách chấm cụ thể sẽ cho tối đa điểm nếu toàn bộ phương thức đều chưa triển khai; vì vậy hãy giải thích đúng trách nhiệm và thực hiện các phần ngắn quan trọng.

### 9.6. Một-nhiều và nhiều-nhiều trong Java

| Quan hệ | Dạng trường thường dùng |
| --- | --- |
| Một đối tượng liên quan | `private NhaCungCap nhaCungCap;` |
| Nhiều đối tượng con | `private List<ChiTietPhieuNhap> dsChiTiet = new ArrayList<>();` |
| Nhiều-nhiều có dữ liệu riêng | Một lớp liên kết có tham chiếu đến hai đầu, cùng các thuộc tính riêng |

Chỉ lưu một chiều hoặc hai chiều tùy nhu cầu truy cập. Nếu lưu cả hai chiều, khi thêm/bỏ liên kết phải giữ hai bên nhất quán. Không bắt buộc tự tạo mọi chiều tham chiếu chỉ vì biểu đồ lớp có một đường nối không chỉ hướng.

Không dùng `extends` để cài đặt composition. Trong Java, quan hệ “có một/có nhiều” thường được cài bằng trường đối tượng/collection; việc tạo và quản lý vòng đời nằm trong phương thức phù hợp.

### 9.7. Trình bày code trong bài nộp

- Chia tiêu đề theo tên lớp, ví dụ `Lớp PhieuNhap`.
- Mỗi khối là một lớp, có `public class ...`, thuộc tính và phương thức tương ứng.
- Mỗi `public` top-level class tương ứng một file `.java` khi biên dịch. Việc đặt nhiều khối lớp trong DOCX chỉ là trình bày nhiều file dự kiến, không phải một file Java chứa nhiều `public class`.
- Nếu dùng package, đặt `package ...;` trước import trong từng file dự kiến; tên package khớp câu 5a.
- Chú thích một câu cho phương thức: nhận gì, xử lý gì, trả gì hoặc thay đổi gì.
- Không cần hàm `main()` chỉ để một lớp nghiệp vụ được coi là Java hợp lệ.
- Không cần chép toàn bộ getter/setter nếu đề không yêu cầu, nhưng phải có các phương thức được gọi hoặc cần để thể hiện thiết kế. Không dùng “bỏ qua cho ngắn” để che phương thức còn thiếu trong một bài được yêu cầu đầy đủ.

### 9.8. Tự kiểm nhanh cú pháp

1. Tên lớp, tên constructor, tên kiểu tham chiếu có khớp nhau không?
2. Mọi trường/phương thức đều có kiểu và phạm vi phù hợp chưa?
3. Hàm có kiểu trả về đã có `return` hoặc đường `throw` hợp lệ chưa?
4. `List<T>`, `BigDecimal`, `LocalDateTime` đã có import chưa?
5. Dấu ngoặc tròn, nhọn và `;` có đủ không?
6. Các lời gọi trong biểu đồ trình tự có phương thức tương ứng không?
7. Phương thức vẫn đang là khung đã được chú thích rõ chưa?

## 10. Câu 5: biểu đồ gói và triển khai

### 10.1. Ý a: biểu đồ gói lấy gì từ câu 3?

Đây là bước **gom các lớp đã có theo vai trò**, không phát minh thêm nghiệp vụ.

1. Liệt kê hợp các lớp của hai use case ở câu 3.
2. Đưa các form vào gói `view`.
3. Đưa các controller vào gói `controller`.
4. Đưa các thực thể vào gói `entity` hoặc `model`, theo tên đã chọn.
5. Lớp dùng chung chỉ nằm ở một gói một lần.
6. Vẽ dependency giữa các gói theo việc dùng lớp/kiểu bên trong chúng.

Ví dụ khung bố cục:

```text
tenhethong
  view        {các Form...}
  controller  {các ...Controller}
  entity      {các thực thể dùng bởi cả hai chức năng}

view - - -> controller - - -> entity
view - - -> entity     [nếu view dùng kiểu thực thể]
```

Gói được vẽ như hình thư mục có tai nhỏ. Đường dependency là nét đứt, mũi tên từ gói sử dụng sang gói được sử dụng.

Không lấy hai use case làm hai gói rồi bỏ hết cấu trúc view/controller/entity nếu bài đã chọn kiến trúc theo hướng dẫn thầy. Cũng không đưa actor bên ngoài vào package như một lớp phần mềm.

Nếu trước đó thật sự thêm DAO hoặc lớp hỗ trợ, phải đặt chúng vào gói phù hợp và giữ nguyên mô hình. Không thêm một gói rỗng chỉ vì thường gặp trong dự án thực tế.

### 10.2. Hình mẫu gói

![Biểu đồ gói trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_goi.png)

*Nguồn: ExamPTIT, hình 56, trang PDF 115. Gói cha chứa ba gói con; form phụ thuộc controller và model, controller phụ thuộc model. Trong bài thi chỉ gom lớp thực sự có trong hai use case.*

Package Diagram biểu diễn tổ chức phần mềm và phụ thuộc. Nó không cho biết phần mềm chạy trên máy nào. Câu hỏi đó thuộc ý b.

### 10.3. Ý b: hiểu đúng “ba tầng” trong triển khai

**Ba nhóm lớp view/controller/entity không tương ứng tự động với ba máy.** Trong kiến trúc J2EE ba tầng dùng để làm bài này, cần thể hiện:

| Tầng triển khai | Nút/thiết bị điển hình | Nội dung |
| --- | --- | --- |
| Client | Máy khách có trình duyệt | Người dùng nhập liệu và xem kết quả |
| Application / middle tier | Máy chủ ứng dụng Java EE/J2EE | Thành phần web, điều khiển và xử lý nghiệp vụ |
| Data | Máy chủ CSDL | DBMS và dữ liệu của ERD |

View có thể gồm phần giao diện chạy trên trình duyệt và JSP chạy ở máy chủ. Controller cùng các entity có thể chạy trong tầng ứng dụng; **entity không phải là máy chủ CSDL**. Bảng dữ liệu là biểu diễn lưu trữ của entity.

### 10.4. Khung triển khai J2EE gọn và đủ ý

Chọn một cấu hình cụ thể để dễ ghi nhãn:

```text
<<device>> Máy khách
    <<executionEnvironment>> Trình duyệt web
             |
             | HTTPS
             |
<<device>> Máy chủ ứng dụng
    <<executionEnvironment>> Java EE/J2EE Application Server
        Web container: JSP/Servlet
        Thành phần xử lý nghiệp vụ Java
        <<artifact>> TenHeThong.war
             |
             | JDBC qua TCP/IP
             |
<<device>> Máy chủ CSDL
    <<executionEnvironment>> PostgreSQL hoặc DBMS đã chọn
        CSDL: các bảng từ câu 4a
```

Đây là **sơ đồ chữ để hiểu bố cục**, không phải hình nộp thay Deployment Diagram. Khi thi, dùng phần tử node/device, execution environment, artifact và communication path của Visual Paradigm.

Trong tầng giữa có thể ghi ứng dụng chạy trên máy chủ Java EE phù hợp như GlassFish. Nếu thể hiện đầy đủ EJB, đặt EJB trong container có hỗ trợ nó; không ghi rằng một servlet container đơn thuần mặc nhiên hỗ trợ đầy đủ EJB. Không cần thêm EJB vào mọi lớp nghiệp vụ chỉ để có nhãn J2EE.

Đề gọi công nghệ là J2EE, vì vậy giữ tên đó trong mô tả bài thi. Hình BTL dùng Spring Boot/Tomcat: có thể tham khảo cách bố trí node, nhưng phải điều chỉnh nhãn công nghệ để đáp ứng yêu cầu J2EE của đề, không sao chép nguyên công nghệ của BTL.

### 10.5. Các bước vẽ deployment

1. Xác định thiết bị của tác nhân: máy khách cho từng vai trò, hoặc một kiểu máy khách dùng chung nếu không cần phân biệt.
2. Vẽ máy chủ ứng dụng và máy chủ CSDL tách biệt để thể hiện rõ ba tầng đề yêu cầu.
3. Đặt trình duyệt, môi trường chạy Java EE/J2EE và DBMS vào đúng node.
4. Đặt artifact ứng dụng hoặc mô tả thành phần phần mềm được triển khai vào node thích hợp.
5. Nối client với app server; ghi `HTTPS` hoặc giao thức đã chọn.
6. Nối app server với DB server; ghi JDBC và giao thức mạng tương ứng ở mức bài thi.
7. Nêu rõ hai chức năng cùng được cung cấp bởi ứng dụng đó; dữ liệu lưu tại CSDL của câu 4a.
8. Kiểm tra không có đường truy cập thẳng từ trình duyệt đến CSDL trong phương án ba tầng này.

Communication path giữa các node thường là đường liền. Nó không phải message nghiệp vụ nên không cần đánh số `1`, `2`, `3` như trình tự/cộng tác.

Router, firewall, máy in, thiết bị quét mã có thể bổ sung khi thực sự cần thể hiện. Không cần vẽ mạng rất chi tiết mới được coi là ba tầng; ưu tiên phần mềm chạy ở đâu và hai kết nối chính.

### 10.6. Một hình chung hay hai hình theo use case?

**Mặc định nên có một hình triển khai chung cho hệ thống.** Ngân hàng hỏi kiến trúc ba tầng cho “hệ thống”, và BTL cũng có một hình triển khai chung.

Hai use case khác nhau về luồng, actor hoặc nghiệp vụ **chưa đủ** để kết luận phải vẽ hai hình triển khai. Chúng vẫn có thể dùng chung app server và CSDL; chỉ cần thể hiện các loại client/thiết bị liên quan trên cùng hình.

Cân nhắc tách khi:

- Đề hoặc giảng viên yêu cầu rõ hình triển khai riêng cho từng chức năng.
- Hai chức năng có cấu hình triển khai thực sự khác và gộp chung làm mất thông tin, chẳng hạn một nhánh có thiết bị/môi trường độc lập cần mô tả riêng.

Ngay cả khi có nhiều kiểu client, một biểu đồ chung vẫn có thể là lựa chọn hợp lý. Không lấy sự “không đồng bộ” của hai luồng nghiệp vụ làm lý do kỹ thuật tự động phải tách deployment.

Đây là cách xử lý đề xuất sau khi đối chiếu nguồn cho phần bạn ghi chưa chắc ở câu 5b; không phải lời xác nhận bổ sung của thầy. Khi có chỉ dẫn trực tiếp khác trong buổi thi, theo chỉ dẫn đó.

### 10.7. Hình tham khảo và giới hạn áp dụng

![Deployment trong bài tập lớn](../HinhAnh/ThamKhaoBTL/btl_trien_khai.png)

*Nguồn: ExamPTIT, hình 58, trang PDF 117. Dùng để nhận biết node, nhiều loại máy khách, máy chủ ứng dụng và máy chủ dữ liệu. BTL mô tả triển khai Spring Boot/Tomcat, không phải hình đáp án J2EE được dùng nguyên xi. Trong hình bài thi gọn, ghi rõ kết nối máy chủ ứng dụng với CSDL và các giao thức.*

### 10.8. Câu 5 cần lấy lại gì từ câu trước?

| Lấy từ đâu? | Đưa sang đâu? |
| --- | --- |
| Các lớp `Form...` | Gói view; phần giao diện được triển khai ở môi trường phù hợp |
| Các `...Controller` và nghiệp vụ | Gói controller/entity; thành phần ứng dụng trong tầng giữa |
| Các entity | Gói entity/model; vẫn là lớp phần mềm |
| Các bảng ở câu 4a | CSDL trong tầng dữ liệu |
| Actor ở câu 1 | Loại thiết bị/máy khách sử dụng hệ thống, khi cần phân biệt |

Không có phép đổi “một lớp thành một máy”. Biểu đồ gói gom cấu trúc mã; biểu đồ triển khai phân bố phần mềm lên môi trường chạy.

## 11. Ví dụ xuyên suốt từ một đề

### 11.1. Chọn ví dụ và giới hạn

Ví dụ lấy từ **Đề 3, trang PDF 4 của ngân hàng**, hệ thống LibMan:

- UC-A: Bạn đọc tìm thông tin tài liệu.
- UC-B: Nhân viên nhập tài liệu từ nhà cung cấp.

Luồng được đề nêu:

```text
UC-A: nhập tên -> xem danh sách khớp -> chọn tài liệu -> xem chi tiết.

UC-B: tìm nhà cung cấp (thêm mới nếu chưa có)
   -> lặp: tìm/quét tài liệu (thêm mới nếu chưa có), nhập số lượng và đơn giá
   -> xác nhận
   -> in hóa đơn nhập và thanh toán nhà cung cấp.
```

Mục đích của ví dụ là xem cách **một dữ liệu hoặc quyết định đi xuyên qua nhiều câu**. Phần này không thay hai bảng kịch bản trống ở mục 4.8 bằng đáp án điền sẵn.

Để mô hình đủ rõ, dùng các giả thiết minh họa sau, không coi là yêu cầu nguyên văn của mọi đề:

1. `TaiLieu` đại diện loại tài liệu trong danh mục; đợt nhập lưu số lượng và đơn giá từng dòng. Nếu đề yêu cầu quản lý từng bản vật lý, phải bổ sung lớp bản tài liệu theo yêu cầu đó.
2. Một phiếu nhập thuộc một nhà cung cấp, do một nhân viên lập.
3. Phiếu nhập được xác nhận phải có ít nhất một dòng hợp lệ.
4. Trong ví dụ, mỗi dòng có mã chi tiết riêng; một loại tài liệu có thể có nhiều dòng nếu cần. Không áp đặt khóa ghép cấm lặp tài liệu trên mọi phiếu.
5. Thanh toán trong luồng nhập là nhân viên thanh toán trực tiếp cho nhà cung cấp; không tự thêm cổng thanh toán. Nếu đề yêu cầu lưu lần thanh toán riêng, bổ sung dữ liệu tương ứng.

### 11.2. Câu 1a: chuyển luồng sang use case con

| Use case chính | Phần con bắt buộc có thể tách | Phần mở rộng có điều kiện |
| --- | --- | --- |
| Tìm thông tin tài liệu | Tìm tài liệu theo tên | Xem chi tiết khi người đọc chọn một kết quả, nếu bạn chọn mô hình hóa việc xem chi tiết là một mở rộng |
| Nhập tài liệu từ nhà cung cấp | Tìm/chọn nhà cung cấp; ghi nhận chi tiết nhập; xác nhận phiếu; in chứng từ và thanh toán theo phạm vi đề | Thêm nhà cung cấp khi chưa có; thêm tài liệu khi chưa có |

Một lựa chọn cho chiều đường nối:

```text
Bạn đọc ------------------------ (Tìm thông tin tài liệu)
(Tìm thông tin tài liệu) --«include»--> (Tìm tài liệu theo tên)
(Xem chi tiết tài liệu) --«extend»----> (Tìm thông tin tài liệu)
                                      [bạn đọc chọn một kết quả]

Nhân viên ---------------------- (Nhập tài liệu từ nhà cung cấp)
(Nhập tài liệu...) --«include»--> (Tìm và chọn nhà cung cấp)
(Thêm nhà cung cấp) --«extend»--> (Tìm và chọn nhà cung cấp)
                                  [chưa có nhà cung cấp phù hợp]
(Nhập tài liệu...) --«include»--> (Ghi nhận chi tiết nhập)
(Ghi nhận chi tiết nhập) --«include»--> (Tìm và chọn tài liệu)
(Thêm tài liệu) --«extend»------> (Tìm và chọn tài liệu)
                                  [chưa có tài liệu phù hợp]
(Nhập tài liệu...) --«include»--> (Xác nhận phiếu nhập)
(Nhập tài liệu...) --«include»--> (In chứng từ và thanh toán)
```

Đây là một phương án phân rã để học cách đặt quan hệ. “Xem chi tiết” cũng có thể được giữ trong luồng tra cứu tổng thể và không tách ellipse riêng. Nếu tách thành extend, phải ghi điều kiện và giữ bước xem chi tiết trong kịch bản khi người dùng lựa chọn; không dùng extend như lý do bỏ mất phần đề hỏi.

Các phần “bắt buộc” ở trên thuộc luồng nhập hoàn tất thành công. Kịch bản hủy hoặc lỗi vẫn có thể kết thúc trước bước in/thanh toán. Biểu đồ use case không mô tả thứ tự hoàn tất ấy bằng vị trí các ellipse.

### 11.3. Câu 1b: dùng bảng mẫu thế nào?

Tạo một bảng theo mục 4.8 cho UC-A, một bảng cho UC-B. Khi điền, chú ý:

| Điều cần kiểm tra | UC-A | UC-B |
| --- | --- | --- |
| Phạm vi nhập liệu | Có từ khóa và mã đối tượng được chọn để xem chi tiết | Có nhà cung cấp, danh sách dòng, số lượng, đơn giá |
| Vòng lặp | Không bắt buộc tự thêm vòng lặp nghiệp vụ nếu chỉ tra cứu một lượt | Phải thể hiện lặp từng tài liệu nhập |
| Ngoại lệ/nhánh thay thế | Kết quả rỗng; đối tượng được chọn không còn khả dụng | Không có nhà cung cấp/tài liệu và chọn thêm mới; số lượng/giá sai; lỗi lưu |
| Hậu điều kiện | Hiển thị thông tin; không sửa dữ liệu nghiệp vụ | Phiếu và chi tiết được ghi, tồn kho cập nhật nếu quản lý tồn, có chứng từ theo yêu cầu |

Không ghi hậu điều kiện “toàn bộ CSDL không đổi nếu hủy” một cách máy móc nếu trước đó đã hoàn thành use case thêm nhà cung cấp độc lập. Cần nêu rõ phạm vi giao dịch: hủy phiếu không ghi phiếu/chi tiết/tồn kho; dữ liệu danh mục đã được tạo và xác nhận riêng có thể vẫn tồn tại.

### 11.4. Câu 2: các lớp và quan hệ có thể chọn

**Hình cho UC-A:** lớp `TaiLieu` là đủ cho phần dữ liệu tra cứu trong mô hình tối giản. Actor Bạn đọc vẫn ở câu 1/3; không bắt buộc thêm entity `BanDoc` chỉ để tìm tên tài liệu.

**Hình cho UC-B:** dùng năm lớp sau:

| Lớp | Thuộc tính mức phân tích | Phương thức mức phân tích minh họa |
| --- | --- | --- |
| `TaiLieu` | `maTaiLieu`, `tenTaiLieu`, `tacGia`, `theLoai`, `soLuongTon` | `layThongTin()`, `tangSoLuong()` |
| `NhaCungCap` | `maNhaCungCap`, `tenNhaCungCap`, `dienThoai`, `diaChi` | `kiemTraHopLe()` |
| `NhanVien` | `maNhanVien`, `hoTen` | `kiemTraHopLe()` |
| `PhieuNhap` | `maPhieuNhap`, `ngayNhap`, `nhaCungCap`, `nhanVien`, `dsChiTiet` | `themChiTiet()`, `kiemTraHopLe()`, `tinhTongTien()` |
| `ChiTietPhieuNhap` | `maChiTiet`, `taiLieu`, `soLuong`, `donGiaNhap` | `kiemTraHopLe()`, `tinhThanhTien()` |

Quan hệ:

```text
NhaCungCap "1" ---------------- "0..*" PhieuNhap
NhanVien  "1" ---------------- "0..*" PhieuNhap
PhieuNhap "1" ◆--------------- "1..*" ChiTietPhieuNhap
TaiLieu   "1" ---------------- "0..*" ChiTietPhieuNhap
```

Giải thích nhanh:

- Thoi đặc sát `PhieuNhap` vì chi tiết thuộc phiếu cụ thể.
- Không đặt thoi đặc ở `TaiLieu`: tài liệu danh mục tồn tại độc lập với một phiếu nhập.
- `soLuong` và `donGiaNhap` thuộc lần nhập, nên nằm ở chi tiết.
- `soLuongTon` là trạng thái tổng hợp hiện tại của danh mục trong phương án có quản lý tồn.

### 11.5. Câu 3a: các đoạn trình tự cần có

**Trình tự UC-A:**

```text
Bạn đọc -> FormTimTaiLieu: nhập từ khóa, nhấn tìm
FormTimTaiLieu -> TimTaiLieuController: timTheoTen(tuKhoa)
TimTaiLieuController -> chính nó: truy vấn tài liệu theo tên
TimTaiLieuController --> FormTimTaiLieu: dsTaiLieu

alt [có kết quả]
    FormTimTaiLieu -> chính nó: hienThiDanhSach(dsTaiLieu)
    opt [bạn đọc chọn một tài liệu]
        Bạn đọc -> FormTimTaiLieu: chọn tài liệu
        FormTimTaiLieu -> TimTaiLieuController: xemChiTiet(maTaiLieu)
        TimTaiLieuController -> chính nó: truy vấn theo mã
        TimTaiLieuController --> FormTimTaiLieu: taiLieu
        FormTimTaiLieu -> chính nó: hienThiChiTiet(taiLieu)
    end
else [không có kết quả]
    FormTimTaiLieu -> chính nó: hienThiThongBao("Không có tài liệu phù hợp")
end
```

Các self-call truy vấn là cách rút gọn phần truy cập dữ liệu ở controller đã giải thích ở mục 6.6. Khi vẽ chi tiết phương thức, đặt tên cho chúng và bổ sung vào chữ ký của controller; hoặc thay chúng bằng một DAO đã được mô hình hóa đầy đủ.

**Trình tự UC-B:**

```text
Nhân viên -> FormNhapTaiLieu: chọn nhập tài liệu
FormNhapTaiLieu -> NhapTaiLieuController: tìm nhà cung cấp

alt [có nhà cung cấp]
    chọn nhà cung cấp từ danh sách
else [chưa có và nhân viên chọn thêm]
    nhập thông tin -> kiểm tra -> thêm nhà cung cấp -> dùng kết quả vừa thêm
end

FormNhapTaiLieu -> NhapTaiLieuController: tạo phiếu tạm với nhà cung cấp, nhân viên

loop [với mỗi dòng tài liệu muốn nhập]
    tìm/chọn tài liệu
    opt [chưa có tài liệu và nhân viên chọn thêm]
        nhập thông tin -> kiểm tra -> thêm tài liệu
    end
    nhập số lượng và đơn giá
    kiểm tra dữ liệu của dòng
    alt [dòng hợp lệ]
        tạo ChiTietPhieuNhap
        controller -> phieu:PhieuNhap: themChiTiet(chiTiet)
    else [dòng không hợp lệ]
        trả thông báo, yêu cầu sửa dòng đang nhập
    end
end

Nhân viên -> FormNhapTaiLieu: xác nhận
FormNhapTaiLieu -> NhapTaiLieuController: xacNhan(phieu)
NhapTaiLieuController -> phieu:PhieuNhap: kiemTraHopLe()
phieu:PhieuNhap --> NhapTaiLieuController: hopLe

alt [phiếu hợp lệ]
    lưu phiếu, các chi tiết và cập nhật tồn trong cùng một giao dịch
    trả kết quả thành công
    in chứng từ và thực hiện thanh toán theo đề
else [phiếu không hợp lệ hoặc không lưu được]
    không ghi dở dang phiếu/chi tiết/tồn; báo lỗi để sửa hoặc kết thúc
end
```

Các dòng “tạo”, “kiểm tra”, “lưu” trong sơ đồ chữ là nhiệm vụ cần triển khai thành message có bên gửi/nhận trên hình. Không chép sơ đồ chữ này thay ảnh trình tự khi nộp.

Ở phần lưu, controller có thể gọi một self-method `luuPhieuVaCapNhatTon(...)` có chú thích giao dịch CSDL. Nếu trong hình tách message tăng tồn đến `TaiLieu.tangSoLuong(...)`, biểu diễn rõ vòng lặp từng chi tiết và ranh giới giao dịch. Không cộng tồn hai lần cho một lần xác nhận.

### 11.6. Câu 3b: thêm gì vào các lớp?

Các lớp phần mềm của hai hình có thể tổ chức như sau:

| Nhóm | UC-A | UC-B |
| --- | --- | --- |
| View | `FormTimTaiLieu` | `FormNhapTaiLieu` |
| Controller | `TimTaiLieuController` | `NhapTaiLieuController` |
| Entity | `TaiLieu` | `TaiLieu`, `NhaCungCap`, `NhanVien`, `PhieuNhap`, `ChiTietPhieuNhap` |

Ví dụ các chữ ký ở hình thiết kế, cần hoàn thiện đủ theo message bạn thực sự vẽ:

```text
FormTimTaiLieu
- tuKhoa: String
- dsTaiLieu: List<TaiLieu>
+ hienThiDanhSach(ds: List<TaiLieu>): void
+ hienThiChiTiet(taiLieu: TaiLieu): void
+ hienThiThongBao(noiDung: String): void

TimTaiLieuController
+ timTheoTen(tuKhoa: String): List<TaiLieu>
+ xemChiTiet(maTaiLieu: String): TaiLieu
- truyVanTheoTen(tuKhoa: String): List<TaiLieu>
- truyVanTheoMa(maTaiLieu: String): TaiLieu

FormNhapTaiLieu
- phieuDangNhap: PhieuNhap
- thongBao: String
+ hienThiPhieu(phieu: PhieuNhap): void
+ hienThiThongBao(noiDung: String): void

NhapTaiLieuController
+ timNhaCungCap(tuKhoa: String): List<NhaCungCap>
+ themNhaCungCap(ncc: NhaCungCap): NhaCungCap
+ timTaiLieu(tuKhoa: String): List<TaiLieu>
+ themTaiLieu(taiLieu: TaiLieu): TaiLieu
+ taoPhieu(ncc: NhaCungCap, nv: NhanVien): PhieuNhap
+ themDong(phieu: PhieuNhap, ct: ChiTietPhieuNhap): void
+ xacNhan(phieu: PhieuNhap): boolean
- luuPhieuVaCapNhatTon(phieu: PhieuNhap): void
+ inChungTu(phieu: PhieuNhap): void
```

Các phương thức xử lý sự kiện của form, constructor, phương thức tra cứu phụ hoặc xử lý thanh toán cần được bổ sung theo mức chi tiết của hình bạn chọn. Không coi danh sách minh họa này là danh sách đã sinh đủ cho một bản trình tự tùy ý khác.

Ví dụ entity:

```text
ChiTietPhieuNhap
- maChiTiet: String
- taiLieu: TaiLieu
- soLuong: int
- donGiaNhap: BigDecimal
+ kiemTraHopLe(): boolean
+ tinhThanhTien(): BigDecimal

PhieuNhap
- maPhieuNhap: String
- ngayNhap: LocalDateTime
- nhaCungCap: NhaCungCap
- nhanVien: NhanVien
- dsChiTiet: List<ChiTietPhieuNhap>
+ themChiTiet(ct: ChiTietPhieuNhap): void
+ kiemTraHopLe(): boolean
+ tinhTongTien(): BigDecimal
```

**Điểm nối cần thấy:** thông điệp `themChiTiet(chiTiet)` ở trình tự đi vào `PhieuNhap`, nên chính lớp `PhieuNhap` có phương thức ấy; dữ liệu số lượng/giá nằm ở `ChiTietPhieuNhap`, nên phép tính từng dòng nằm ở lớp chi tiết.

### 11.7. Câu 4a: hợp nhất bảng

Một lược đồ gọn tương ứng mô hình trên:

```text
TaiLieu(
  maTaiLieu PK, tenTaiLieu, tacGia, theLoai, soLuongTon
)

NhaCungCap(
  maNhaCungCap PK, tenNhaCungCap, dienThoai, diaChi
)

NhanVien(
  maNhanVien PK, hoTen
)

PhieuNhap(
  maPhieuNhap PK, ngayNhap,
  maNhaCungCap FK -> NhaCungCap.maNhaCungCap,
  maNhanVien FK -> NhanVien.maNhanVien
)

ChiTietPhieuNhap(
  maChiTiet PK,
  maPhieuNhap FK -> PhieuNhap.maPhieuNhap,
  maTaiLieu FK -> TaiLieu.maTaiLieu,
  soLuong, donGiaNhap
)
```

Khi vẽ ERD, thêm kiểu dữ liệu thực tế và các ràng buộc cần thiết, chẳng hạn số lượng dương, đơn giá không âm theo giả thiết bạn chọn. Nếu nghiệp vụ không cho đơn giá bằng 0, dùng điều kiện đơn giá dương.

`TaiLieu` dùng ở cả hai chức năng nhưng chỉ có **một bảng**. Không có bảng `FormTimTaiLieu` hay `NhapTaiLieuController`.

Thuộc tính `dsChiTiet` ở Java được biểu diễn bằng các dòng của `ChiTietPhieuNhap` có FK đến phiếu, không phải một cột `List` trong bảng `PhieuNhap`. Phương án này chọn tham chiếu từ phiếu đến danh sách chi tiết trong OO; FK từ chi tiết về phiếu ở CSDL không buộc Java phải lưu thêm tham chiếu ngược nếu thiết kế không cần.

### 11.8. Câu 4b: minh họa phần code cốt lõi

Các khối sau minh họa cách viết **năm entity** khớp mô hình. Chúng thể hiện dữ liệu, tham chiếu, danh sách, kiểm tra và tính tiền; chưa phải ứng dụng nhập kho hoàn chỉnh. Khi làm bài, còn phải viết khung các form/controller ở câu 3 theo phạm vi đề, như mục 9 hướng dẫn.

**Lớp `TaiLieu`:**

```java
public class TaiLieu {
    private String maTaiLieu;
    private String tenTaiLieu;
    private String tacGia;
    private String theLoai;
    private int soLuongTon;

    public TaiLieu(String maTaiLieu, String tenTaiLieu,
                   String tacGia, String theLoai) {
        this.maTaiLieu = maTaiLieu;
        this.tenTaiLieu = tenTaiLieu;
        this.tacGia = tacGia;
        this.theLoai = theLoai;
        this.soLuongTon = 0;
    }

    public String getMaTaiLieu() {
        return maTaiLieu;
    }

    public int getSoLuongTon() {
        return soLuongTon;
    }

    // Cung cấp thông tin để hiển thị chi tiết tài liệu.
    public String layThongTin() {
        return maTaiLieu + " - " + tenTaiLieu + " - " + tacGia;
    }

    // Chỉ được gọi trong xử lý xác nhận nhập hợp lệ.
    public void tangSoLuong(int soLuong) {
        if (soLuong <= 0) {
            throw new IllegalArgumentException("Số lượng phải dương");
        }
        soLuongTon += soLuong;
    }
}
```

**Lớp `NhaCungCap`:**

```java
public class NhaCungCap {
    private String maNhaCungCap;
    private String tenNhaCungCap;
    private String dienThoai;
    private String diaChi;

    public NhaCungCap(String ma, String ten,
                     String dienThoai, String diaChi) {
        this.maNhaCungCap = ma;
        this.tenNhaCungCap = ten;
        this.dienThoai = dienThoai;
        this.diaChi = diaChi;
    }

    public boolean kiemTraHopLe() {
        return maNhaCungCap != null && !maNhaCungCap.isBlank()
                && tenNhaCungCap != null && !tenNhaCungCap.isBlank();
    }
}
```

**Lớp `NhanVien`:**

```java
public class NhanVien {
    private String maNhanVien;
    private String hoTen;

    public NhanVien(String maNhanVien, String hoTen) {
        this.maNhanVien = maNhanVien;
        this.hoTen = hoTen;
    }

    public boolean kiemTraHopLe() {
        return maNhanVien != null && !maNhanVien.isBlank()
                && hoTen != null && !hoTen.isBlank();
    }
}
```

**Lớp `ChiTietPhieuNhap`:**

```java
import java.math.BigDecimal;

public class ChiTietPhieuNhap {
    private String maChiTiet;
    private TaiLieu taiLieu;
    private int soLuong;
    private BigDecimal donGiaNhap;

    public ChiTietPhieuNhap(String maChiTiet, TaiLieu taiLieu,
                           int soLuong, BigDecimal donGiaNhap) {
        this.maChiTiet = maChiTiet;
        this.taiLieu = taiLieu;
        this.soLuong = soLuong;
        this.donGiaNhap = donGiaNhap;
    }

    public boolean kiemTraHopLe() {
        return maChiTiet != null && !maChiTiet.isBlank()
                && taiLieu != null
                && soLuong > 0
                && donGiaNhap != null
                && donGiaNhap.signum() >= 0;
    }

    public BigDecimal tinhThanhTien() {
        if (!kiemTraHopLe()) {
            throw new IllegalStateException("Chi tiết nhập không hợp lệ");
        }
        return donGiaNhap.multiply(BigDecimal.valueOf(soLuong));
    }
}
```

**Lớp `PhieuNhap`:**

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class PhieuNhap {
    private String maPhieuNhap;
    private LocalDateTime ngayNhap;
    private NhaCungCap nhaCungCap;
    private NhanVien nhanVien;
    private List<ChiTietPhieuNhap> dsChiTiet = new ArrayList<>();

    public PhieuNhap(String maPhieuNhap, LocalDateTime ngayNhap,
                     NhaCungCap nhaCungCap, NhanVien nhanVien) {
        this.maPhieuNhap = maPhieuNhap;
        this.ngayNhap = ngayNhap;
        this.nhaCungCap = nhaCungCap;
        this.nhanVien = nhanVien;
    }

    public void themChiTiet(ChiTietPhieuNhap ct) {
        if (ct == null || !ct.kiemTraHopLe()) {
            throw new IllegalArgumentException("Chi tiết nhập không hợp lệ");
        }
        dsChiTiet.add(ct);
    }

    public boolean kiemTraHopLe() {
        if (maPhieuNhap == null || maPhieuNhap.isBlank()
                || ngayNhap == null
                || nhaCungCap == null || !nhaCungCap.kiemTraHopLe()
                || nhanVien == null || !nhanVien.kiemTraHopLe()
                || dsChiTiet.isEmpty()) {
            return false;
        }
        for (ChiTietPhieuNhap ct : dsChiTiet) {
            if (!ct.kiemTraHopLe()) {
                return false;
            }
        }
        return true;
    }

    public BigDecimal tinhTongTien() {
        BigDecimal tong = BigDecimal.ZERO;
        for (ChiTietPhieuNhap ct : dsChiTiet) {
            tong = tong.add(ct.tinhThanhTien());
        }
        return tong;
    }
}
```

Điểm cần học từ code:

- `PhieuNhap` chứa danh sách chi tiết; mỗi chi tiết tham chiếu một `TaiLieu`.
- Phép tính tiền dùng đúng `BigDecimal`; không dùng `*`/`+` như số nguyên.
- Phiếu rỗng không hợp lệ; thêm dòng không hợp lệ bị từ chối.
- Các lớp kiểm tra dữ liệu của chính chúng; controller vẫn phải kiểm tra quyền, sự tồn tại của dữ liệu và điều phối giao dịch.
- `tinhTongTien()` chỉ tính tiền, không tự lưu CSDL và không tự tăng tồn.
- Chưa có cơ chế kiểm tra trùng mã chi tiết, giao dịch DB hoặc chống xác nhận hai lần trong bộ code minh họa này. Chúng thuộc phần xử lý điều phối/lưu trữ cần được nêu khi thiết kế hệ thống, không được giả định rằng đoạn entity đã tự giải quyết.

### 11.9. Câu 5a và 5b lấy lại kết quả thế nào?

**Package Diagram:**

```text
libman.view
    FormTimTaiLieu
    FormNhapTaiLieu

libman.controller
    TimTaiLieuController
    NhapTaiLieuController

libman.entity
    TaiLieu
    NhaCungCap
    NhanVien
    PhieuNhap
    ChiTietPhieuNhap
```

Vẽ dependency `view -> controller`, `controller -> entity`; thêm `view -> entity` vì form dùng kiểu thực thể. Tất cả là nét đứt trong hình gói. `TaiLieu` chỉ nằm một lần trong gói entity.

**Deployment Diagram:** một cấu hình chung có thể là:

```text
Máy bạn đọc có trình duyệt ---- HTTPS ---- Máy chủ J2EE LibMan
Máy nhân viên có trình duyệt -- HTTPS ---- Máy chủ J2EE LibMan
                                                |
                                                | JDBC / TCP-IP
                                                |
                                          Máy chủ CSDL LibMan
```

Trong node máy chủ J2EE ghi web container, thành phần nghiệp vụ và artifact ứng dụng; trong node CSDL ghi DBMS và CSDL chứa năm bảng đã thiết kế. Có thể thêm máy in ở phía nhân viên khi muốn làm rõ bước in; không vì có máy in mà phải tách thành một kiến trúc riêng.

Ví dụ này có hai actor và hai luồng khác nhau nhưng vẫn dùng chung một deployment hợp lý.

### 11.10. Một phép đối chiếu xuyên suốt

| Chi tiết của đề | Câu 1 | Câu 2, 3 | Câu 4 | Câu 5 |
| --- | --- | --- | --- | --- |
| Tìm theo tên và xem chi tiết | Có đủ hai hành vi trong mô tả | Controller tìm/lấy chi tiết; view hiển thị | Dữ liệu danh mục có mã và tên | Form/controller nằm đúng gói, chạy qua ứng dụng |
| Thêm mới nhà cung cấp nếu chưa có | Nhánh mở rộng/thay thế có điều kiện | Có xử lý tạo và kiểm tra NCC | Có bảng NCC và dữ liệu lưu được | Lớp NCC thuộc entity |
| Nhập nhiều tài liệu | Ghi rõ đoạn lặp | `loop`, danh sách chi tiết, quan hệ một-nhiều | Bảng chi tiết có FK | Lớp chi tiết nằm trong gói entity |
| Số lượng và đơn giá mỗi dòng | Có bước nhập và kiểm tra | Thuộc tính, phép tính của chi tiết | Cột `soLuong`, `donGiaNhap` | Không tạo máy riêng cho từng dữ liệu |
| Xác nhận và in chứng từ | Có điểm hoàn tất | Điều phối lưu trước khi thông báo/in | Phiếu, chi tiết và tồn nhất quán | App server xử lý, có thiết bị in nếu cần |

## 12. Thao tác trên Visual Paradigm và tổ chức bài nộp

### 12.1. Chuẩn bị khung bài ngay từ đầu

Theo lời thầy, biểu đồ phải vẽ bằng Visual Paradigm, chụp/xuất ảnh rồi chèn vào DOCX. File Markdown này là tài liệu ôn tập để duyệt, chưa phải file nộp thi.

Khi thi, chuẩn bị:

1. Một project Visual Paradigm có tên rõ; lưu sớm và lưu thường xuyên.
2. Một tài liệu bài làm có các tiêu đề `Câu 1` đến `Câu 5`, trong đó chia ý a/b và hai use case khi cần.
3. Hai bảng kịch bản trống.
4. Vị trí chèn từng hình và vị trí code.

Không dành thời gian làm bìa, trang trí hoặc mục lục dài khi đề không yêu cầu. Giữ tên đề/số đề và thông tin thí sinh theo quy định buổi thi.

### 12.2. Chọn đúng loại biểu đồ và phần tử

Tên menu có thể thay đổi theo phiên bản/ngôn ngữ Visual Paradigm; tìm chức năng tạo biểu đồ mới rồi chọn đúng loại:

| Phần thi | Loại biểu đồ cần tạo | Phần tử chính |
| --- | --- | --- |
| Câu 1a | Use Case Diagram | Actor, System, Use Case, Include, Extend |
| Câu 2 | Class Diagram | Class, Association, Composition/Generalization khi phù hợp |
| Câu 3a | Sequence Diagram | Lifeline/boundary/control/entity, Message, Reply, Combined Fragment |
| Câu 3b | Class Diagram | Class, attribute, operation, dependency, quan hệ entity |
| Câu 4a | Entity Relationship Diagram | Entity/table, column, PK, FK, relationship |
| Câu 5a | Package Diagram | Package, lớp bên trong, dependency |
| Câu 5b | Deployment Diagram | Node/device, execution environment, artifact, communication path |

Với Class Diagram, nhập thuộc tính và operation trong phần đặc tả của lớp để chỉnh visibility, type, parameter và return type. Với quan hệ, mở đặc tả từng đầu để chỉnh multiplicity. Không chỉ gõ `1..*` như một dòng ghi chú xa đường nối.

Với Sequence Diagram, có thể chọn các message rồi dùng lệnh tạo `Combined Fragment` và chọn `loop`/`alt` nếu phiên bản đang dùng hỗ trợ thao tác đó. Kiểm tra khung phủ đúng lifeline và đúng đoạn message. [Hướng dẫn Visual Paradigm về Combined Fragment](https://s.visual-paradigm.com/support/documents/vpuserguide/94/2577/7025_drawingseque.html)

### 12.3. Tái sử dụng mô hình mà không làm hỏng hình trước

Phân biệt hai việc:

- **Đưa cùng model element lên hình khác:** thích hợp khi hai use case dùng chung một lớp thực thể; thay đổi định nghĩa lớp có thể hiện ở cả hai hình.
- **Tạo bản định nghĩa riêng của pha thiết kế:** cần khi muốn giữ hình phân tích đơn giản nhưng thiết kế có nhiều lớp/kiểu/phương thức hơn.

Trong nhiều công cụ UML, sao chép hoặc nhân đôi biểu đồ chỉ tạo một cách nhìn khác vào cùng model, không bảo đảm nhân bản định nghĩa lớp. Trước khi chỉnh câu 3b, kiểm tra thao tác sao chép của phiên bản Visual Paradigm bạn dùng.

Cách tổ chức dễ kiểm soát là tách vùng model/package `analysis` và `design`, sau đó tái tạo/sao chép thành phần theo lựa chọn thật sự tạo bản riêng khi cần. Nếu dùng cùng model cho cả hai pha, dùng tùy chọn hiển thị để lược kiểu/tham số ở hình phân tích thay vì tùy tiện xóa định nghĩa.

Không chạy theo thao tác sao chép phức tạp chưa từng luyện trong phòng thi. Có thể xuất ảnh hình phân tích sau khi kiểm tra để giữ mốc, nhưng project cuối vẫn nên được tổ chức rõ để người xem không nhầm phiên bản.

### 12.4. Xuất/chụp hình đọc được

- Hoàn thành hình nào thì kiểm tra và chèn hình đó, đừng đợi cuối giờ mới gom mọi ảnh.
- Ưu tiên chức năng xuất ảnh biểu đồ nếu thao tác này đã quen; nếu chụp, chỉ lấy vùng biểu đồ cần thiết.
- Phóng đủ để đọc tên lớp, thuộc tính và bội số; tránh lấy cả giao diện ứng dụng làm hình bị bé.
- Sắp xếp lại diagram quá rộng trước khi chèn. Có thể dùng trang ngang riêng trong DOCX nếu phù hợp, không kéo giãn méo hình.
- Mỗi ảnh có tên rõ: loại biểu đồ, tên use case hoặc phạm vi chung.
- Xem lại hình sau khi chèn vào tài liệu, không chỉ nhìn trong Visual Paradigm.

Hình bị cắt đầu mũi tên hoặc mất ký hiệu bội số có thể khiến câu trả lời bị hiểu sai dù project gốc đúng.

### 12.5. Khung sắp xếp nội dung bài nộp

```text
Câu 1
  a. Biểu đồ use case cho hai chức năng
  b. Kịch bản [tên UC-A]
     Kịch bản [tên UC-B]

Câu 2
  Biểu đồ lớp phân tích [UC-A]
  Biểu đồ lớp phân tích [UC-B]

Câu 3
  a. Biểu đồ trình tự [UC-A]
     Biểu đồ trình tự [UC-B]
  b. Biểu đồ lớp thiết kế [UC-A]
     Biểu đồ lớp thiết kế [UC-B]

Câu 4
  a. ERD chung cho hai chức năng
  b. Khung Java, chia theo từng lớp

Câu 5
  a. Biểu đồ gói của các lớp thiết kế
  b. Biểu đồ triển khai J2EE ba tầng của hệ thống
```

Không ghi “xem câu trước” thay cho hình được yêu cầu. Có thể tái sử dụng định nghĩa, nhưng mỗi vị trí cần đủ nội dung để người chấm xác định bạn đã trả lời đúng ý.

## 13. Phân bổ 90 phút và xử lý khi thiếu thời gian

### 13.1. Một lịch làm bài đề xuất

Đây là phương án luyện tập, không phải thời lượng bắt buộc của giảng viên. Cần điều chỉnh sau khi bấm giờ làm thử.

| Khoảng thời gian | Việc làm | Mốc kết quả |
| --- | --- | --- |
| Phút 0–4 | Đọc yêu cầu, chốt hai use case, actor và dữ liệu chính; tạo khung bài | Không còn nhầm phạm vi |
| Phút 4–20 | Câu 1: use case và hai kịch bản | Có luồng chuẩn để dùng tiếp |
| Phút 20–32 | Câu 2: hai hình lớp thực thể | Chốt dữ liệu và quan hệ |
| Phút 32–56 | Câu 3: hai trình tự và hai hình lớp thiết kế | Có message và chữ ký đủ dùng |
| Phút 56–71 | Câu 4: ERD và code khung | Có lưu trữ và ánh xạ Java |
| Phút 71–80 | Câu 5: gói và triển khai | Cả năm câu đều đã có sản phẩm |
| Phút 80–90 | Rà tính nhất quán, đọc ảnh trong DOCX, lưu và kiểm tra nộp | Tránh thiếu hình, mất file, code sai hiển nhiên |

Nếu code nhiều lớp, có thể cần chuyển thêm vài phút từ phần đã quen sang câu 4. Không tiêu hết thời gian dự phòng cho một hình chưa thật đẹp.

Việc chèn hình/lưu file nên thực hiện xen kẽ. Mười phút cuối dành cho kiểm tra cuối, không phải lần đầu tiên bắt đầu đưa ảnh vào bài.

### 13.2. Khi bị chậm, cắt phần nào trước?

| Có thể rút gọn trước | Cần giữ |
| --- | --- |
| Đoạn giải thích lý thuyết dài | Đủ sản phẩm cho hai use case |
| Màu, trang trí, căn chỉnh thật đều | Tên lớp, bội số, mũi tên đọc được |
| Chi tiết kiểu/tham số ở câu 2 | Quan hệ đúng, thuộc tính chính, phương thức theo lời thầy |
| Getter/setter không phục vụ tương tác, khi đề không bắt buộc | Phương thức được gọi ở trình tự và chữ ký thiết kế |
| Cài đặt UI/DB/framework thực tế | Khung lớp, kiểu và ý nghĩa phương thức |
| Vẽ lại cả hai dạng sequence và communication | Một dạng được thầy chấp nhận cho mỗi use case |
| Router/firewall/thiết bị phụ không ảnh hưởng kiến trúc | Ba tầng triển khai, môi trường chạy và giao thức chính |

Không rút gọn bằng cách bỏ lớp chi tiết, bỏ vòng lặp mà đề nêu, bỏ ý b hoặc bỏ hẳn use case thứ hai. Một hình đẹp cho nửa đề không thay được phần còn thiếu.

### 13.3. Thứ tự sửa lỗi có lợi

1. Sai phạm vi hoặc thiếu hẳn một câu/ý/use case.
2. Sai tác nhân, sai mục tiêu, thiếu dữ liệu nghiệp vụ quan trọng.
3. Quan hệ/bội số sai, FK đặt sai phía, bỏ bảng chi tiết.
4. Thông điệp không có phương thức nhận; code không khớp thiết kế hoặc sai cú pháp rõ ràng.
5. Nhánh lỗi vẫn chạy vào lưu thành công, lưu một phần gây mâu thuẫn.
6. Ảnh quá nhỏ, mất nội dung hoặc sai chú thích.
7. Căn chỉnh khoảng cách, màu và trang trí.

Không có mức “bảo đảm điểm cao” chỉ bằng số lượng hình. Tính đúng và nhất quán là phần giúp các sản phẩm hỗ trợ nhau trong thang điểm của ngân hàng.

## 14. Danh sách tự kiểm tra trước khi nộp

### 14.1. Kiểm tra sản phẩm

- [ ] Tôi làm đúng hai chức năng được câu 1a chỉ định.
- [ ] Có biểu đồ use case cho cả hai chức năng, đã phân rã hợp lý theo lời thầy.
- [ ] Có hai bảng kịch bản, đủ sáu mục.
- [ ] Có hai biểu đồ lớp pha phân tích, không lẫn form/controller.
- [ ] Có hai biểu đồ trình tự/cộng tác theo lựa chọn được chấp nhận.
- [ ] Có hai biểu đồ lớp thiết kế với view/controller/entity.
- [ ] Có ERD chung với PK/FK và quan hệ.
- [ ] Có code cho các lớp thuộc phạm vi được hỏi; lớp chung không bị nhân đôi.
- [ ] Có biểu đồ gói của các lớp đã thiết kế.
- [ ] Có biểu đồ triển khai J2EE ba tầng cho hệ thống.

### 14.2. Kiểm tra tính nhất quán

- [ ] Tên actor/use case không bị đổi nghĩa giữa các câu.
- [ ] Include và extend đúng hướng; extend có điều kiện.
- [ ] Luồng chính có “nếu đúng/hợp lệ thì” tại các chỗ có ngoại lệ đối ứng theo lời thầy.
- [ ] Có đủ đoạn lặp, bước xem chi tiết, xác nhận và in nếu đề yêu cầu.
- [ ] Số lượng, đơn giá, trạng thái và ngày giờ nằm đúng đối tượng.
- [ ] Bội số đọc được theo cả hai chiều, không đặt nhầm đầu.
- [ ] Thoi đặc/rỗng đặt ở đúng phía toàn thể, có lý do dùng.
- [ ] Mỗi message gọi quan trọng khớp phương thức của lớp nhận.
- [ ] Kiểu dữ liệu và chữ ký ở thiết kế khớp code.
- [ ] FK và bảng chi tiết khớp quan hệ entity.
- [ ] Lớp thống kê tạm/DTO không bị biến thành bảng vô lý.
- [ ] Package dependency đi từ bên dùng đến bên được dùng.
- [ ] Deployment là máy/môi trường chạy; không phải ba hộp view/controller/entity.
- [ ] Hai chức năng có thể dùng chung hệ thống không bị tách máy chủ tùy tiện.

### 14.3. Kiểm tra file nộp

- [ ] Ảnh đã được chèn đầy đủ, không chỉ nằm trong project Visual Paradigm.
- [ ] Chữ trên ảnh vẫn đọc được sau khi chèn.
- [ ] Không cắt mất đầu mũi tên, PK/FK hoặc bội số.
- [ ] Code có đủ ngoặc, dấu chấm phẩy và import cần thiết.
- [ ] File đúng định dạng, đúng tên và đúng nơi nộp theo quy định.
- [ ] Đã lưu phiên bản cuối; mở/kiểm tra lại bằng công cụ được phép nếu thời gian cho phép.

## 15. Địa chỉ tra cứu trong tài liệu nguồn

### 15.1. Tài liệu trong project

| Nguồn | Vị trí đáng đọc khi ôn | Nội dung dùng cho hướng dẫn |
| --- | --- | --- |
| `HuongDanLamBai.md` | Toàn bộ | Cách trình bày thực tế cho năm câu; ưu tiên thời gian; cho phép sequence ở câu 3a; lưu ý chưa chắc ở câu 5b |
| Ngân hàng, 38 trang | Trang 1; các đề ở trang 2–38 | 37 đề, 90 phút, năm câu hai điểm; phạm vi sản phẩm và nghiệp vụ |
| Ngân hàng | Trang 4, Đề 3 | Ví dụ xuyên suốt ở mục 11 |
| BTL, 146 trang | Trang 23–35 | Use case phân rã và kịch bản |
| BTL | Trang 36–51 | Lớp thực thể, thuộc tính, phương thức, quan hệ |
| BTL | Trang 52–56 và 96–100 | Trình tự pha phân tích và pha thiết kế |
| BTL | Trang 63–64 và 80–95 | Phân bổ view/controller/model và lớp thiết kế |
| BTL | Trang 103–109 | ERD, khóa, kiểu dữ liệu và ràng buộc |
| BTL | Trang 115 | Gói và phụ thuộc giữa các gói |
| BTL | Trang 117–118 | Triển khai chung của hệ thống; cần điều chỉnh công nghệ khi đề yêu cầu J2EE |
| Bài giảng, 271 trang | Trang 11–17; 45–57 | Quan hệ lớp, ký pháp UML, use case, lớp và tương tác |
| Bài giảng | Trang 68–73; 79–90; 107–114 | Kịch bản, trích danh từ, hiện thực hóa use case và trách nhiệm nhận message |
| Bài giảng | Trang 124–130; 137–140 | Kiến trúc ba tầng và góc nhìn phân lớp/phân bố |
| Bài giảng | Trang 144–152 | Công nghệ tầng client, tầng giữa, dữ liệu; J2EE và package |
| Bài giảng | Trang 154–170 | Kiểu/phạm vi trường, ánh xạ quan hệ sang Java và CSDL |

Các chương về tiến trình phát triển, mẫu thiết kế và đặc tả hợp đồng trong bài giảng giúp hiểu nền tảng, nhưng ngân hàng hiện tại không yêu cầu trình bày riêng những chương đó trong bài làm. Không mở rộng bài thi thành báo cáo toàn bộ học phần.

### 15.2. Tài liệu ký pháp và thao tác bổ sung

Những nguồn sau chỉ dùng để kiểm tra ký hiệu/công cụ, không thay thứ tự ưu tiên của lời thầy và tài liệu môn học:

- [Visual Paradigm: Use Case Diagram](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-use-case-diagram/): hướng include/extend và các phần tử của biểu đồ. Phần hướng mũi tên ở mục 4 đã đối chiếu nguồn này.
- [Visual Paradigm: tạo Sequence Diagram](https://s.visual-paradigm.com/support/documents/vpuserguide/94/2577/7025_drawingseque.html): thao tác tạo message và Combined Fragment, được dẫn ở mục 12.2.
- [Visual Paradigm: Package Diagram](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-package-diagram/): biểu đồ tổ chức nhóm phần tử và dependency; phù hợp cách dùng ở mục 10.1.
- [Visual Paradigm: Deployment Diagram](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-deployment-diagram/): node, môi trường chạy và communication path; đối chiếu mục 10.3–10.5.
- [Visual Paradigm: Entity Relationship Diagram](https://www.visual-paradigm.com/guide/data-modeling/what-is-entity-relationship-diagram/): phân biệt thực thể, thuộc tính, khóa, quan hệ và mức mô hình dữ liệu.

Tài liệu này dừng ở phương pháp chung và một ví dụ minh họa. Việc phân nhóm 37 đề, gom các use case có cấu trúc giống nhau và xây dựng công thức riêng cho từng nhóm để ở lượt làm tiếp theo như phạm vi bạn đã đặt ra.
