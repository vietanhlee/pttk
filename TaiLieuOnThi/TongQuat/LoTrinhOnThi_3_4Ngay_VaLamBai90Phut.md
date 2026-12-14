# Lộ trình ôn 3–4 ngày và làm bài thi trong 90 phút

**Dành cho:** người bắt đầu chưa nắm chắc cách phân tích, vẽ UML và viết khung Java; cần ôn nhanh từ ngân hàng 37 đề.

**Phương án chính:** 4 ngày, dự kiến khoảng **5 giờ học tập trung/ngày**, tổng 20 giờ, chưa tính nghỉ. Có phương án rút còn 3 ngày, tổng 15 giờ, ở mục 7. Bạn đã chốt còn 3–4 ngày nhưng chưa nêu số giờ mỗi ngày; đây là ngân sách đề xuất để chia việc, không phải thời gian bạn đã xác nhận có sẵn.

**Mục tiêu thực tế:** nhớ được cách dựng bài từ đề, làm đủ hai use case, dùng đúng công cụ, giữ các câu nhất quán và kiểm chứng tốc độ bằng một lần thi thử. Chưa thể bảo đảm điểm số hay việc làm xong 90 phút nếu chưa đo tốc độ thực hành; các mốc kiểm tra dưới đây dùng để xác định phần còn yếu.

**Ba quyết định chính:**

1. Học **theo nhóm use case**, rồi ghép lại qua một số ít đề hoàn chỉnh.
2. Tự làm **3 đề hoàn chỉnh trong phương án 4 ngày**: Đề 3 để học quy trình, Đề 35 để tự dựng lại, Đề 19 để thi thử. Không làm trọn cả 37 đề hoặc mỗi nhóm một đề đủ 5 câu.
3. Khi thi, ưu tiên câu 1, 2 và 5b; làm ERD ngay sau đó; chốt trình tự/lớp thiết kế trước khi viết Java. Biểu đồ gói 5a được hoàn thiện khi tập lớp đã rõ.

## Mục lục

1. [Đánh giá thứ tự làm bài bạn đề xuất](#1-đánh-giá-thứ-tự-làm-bài-bạn-đề-xuất)
2. [Lịch làm bài 90 phút](#2-lịch-làm-bài-90-phút)
3. [Học từ đầu: cần biết gì, theo thứ tự nào?](#3-học-từ-đầu-cần-biết-gì-theo-thứ-tự-nào)
4. [Bạn tự làm phần nào, phần nào dùng bài mẫu?](#4-bạn-tự-làm-phần-nào-phần-nào-dùng-bài-mẫu)
5. [Thứ tự học nhóm và đề đại diện](#5-thứ-tự-học-nhóm-và-đề-đại-diện)
6. [Lịch 4 ngày, phương án ưu tiên](#6-lịch-4-ngày-phương-án-ưu-tiên)
7. [Lịch rút còn 3 ngày](#7-lịch-rút-còn-3-ngày)
8. [Cách dùng công thức mà vẫn tự làm được khi thi](#8-cách-dùng-công-thức-mà-vẫn-tự-làm-được-khi-thi)
9. [Kiểm tra mức sẵn sàng và xử lý khi bị chậm](#9-kiểm-tra-mức-sẵn-sàng-và-xử-lý-khi-bị-chậm)
10. [Bước bắt đầu ngay và tài liệu đi kèm](#10-bước-bắt-đầu-ngay-và-tài-liệu-đi-kèm)

## 1. Đánh giá thứ tự làm bài bạn đề xuất

### 1.1. Ý tưởng làm 1, 2, 5 trước là hợp lý ở điểm nào?

Câu 1 và 2 tạo phần nền nghiệp vụ, dữ liệu cho toàn bài. Câu 5b có một khung triển khai dùng lại được ở nhiều đề, thường có thể hoàn thành tương đối nhanh sau khi hiểu đúng kiến trúc. Làm những phần này sớm giúp tránh dành gần hết giờ cho trình tự rồi bỏ trống nhiều ý cuối.

Tuy nhiên, cần phân biệt hai ý của câu 5:

| Phần | Có thể làm sớm đến đâu? | Lý do |
| --- | --- | --- |
| **5b: triển khai** | Có thể làm sau câu 2, khi đã biết kiểu client, ứng dụng và dữ liệu cần dùng | Ít phụ thuộc vào danh sách phương thức cụ thể |
| **5a: gói** | Có thể dựng khung sớm, nhưng nên hoàn thiện sau khi chốt tập lớp câu 3 | Phải chứa đúng form, controller và entity thực sự tham gia |

Vì vậy, tôi **không chọn mặc định hoàn thiện cả câu 5 trước câu 3**. Không phải vì không được làm, mà vì dễ phải sửa danh sách lớp trong gói hoặc bỏ sót lớp phát sinh sau đó.

### 1.2. Câu 4a và 4b không nên xếp cùng nhau chỉ vì cùng số câu

Trong ví dụ bạn gõ 4b hai lần. Để thống nhất cách gọi:

- **4a là ERD:** chủ yếu dựa vào entity và quan hệ câu 2, nên có thể làm sớm.
- **4b là Java:** phải khớp kiểu và chữ ký lớp thiết kế, nên làm sau 3b.

Viết code sớm khi tên lớp, phương thức, tham số chưa rõ có thể làm bạn sửa lại code lẫn hình. Ngược lại, ERD làm ngay sau câu 2 giúp kiểm tra lớp chi tiết, khóa và quan hệ khi dữ liệu còn đang rõ trong đầu.

### 1.3. Thứ tự mặc định tôi đề xuất

```text
Đọc đề và dựng khung bài
  -> Câu 1
  -> Câu 2
  -> Câu 5b
  -> Câu 4a
  -> Câu 3a
  -> Câu 3b
  -> Câu 5a
  -> Câu 4b
  -> Kiểm tra và nộp.
```

Đây là cách giữ ý tưởng làm phần gọn trước của bạn, đồng thời giảm việc sửa lại:

- Câu 1 chốt nghiệp vụ; câu 2 chốt dữ liệu.
- Câu 5b lấy phần kiến trúc tương đối ổn định.
- Câu 4a dùng ngay dữ liệu câu 2.
- Câu 3a xác định tương tác, câu 3b chốt chữ ký phương thức.
- Câu 5a gom tập lớp vừa chốt; câu 4b chuyển thiết kế thành Java.

Trong thực tế có thể điều chỉnh qua lại một vài tên/phương thức giữa 3a và 3b. Không cần nghĩ mô hình phải đúng hoàn toàn ngay lần vẽ đầu tiên; cần tránh đổi cả bộ tên hoặc kiến trúc ở cuối giờ.

**Lưu ý:** làm trước ba câu có tổng điểm tối đa là 6 không đồng nghĩa chắc chắn đạt 6 điểm. Mỗi câu vẫn phải đủ nội dung đúng của cả hai use case và đáp ứng tiêu chí chấm.

### 1.4. Nếu bạn vẫn muốn đưa cả 5a lên trước

Có thể thử thứ tự `1 → 2 → chốt danh sách form/controller/entity → 5b → 5a → 4a → 3a → 3b → 4b` trong một buổi luyện.

Điều kiện là bạn viết được tập lớp dự kiến nhanh và dành một lượt rà lại gói sau 3b. Nếu phải thêm/bớt nhiều lớp hoặc sửa cả hình, quay về thứ tự mặc định. Chọn bằng thời gian đo được khi luyện, không chỉ bằng cảm giác câu nào dễ.

## 2. Lịch làm bài 90 phút

### 2.1. Mốc thời gian đề xuất

Các khoảng dưới đây **bao gồm kiểm tra và chèn ảnh của phần vừa làm**. Không dồn toàn bộ việc xuất/chụp ảnh đến phút cuối.

| Phút | Công việc | Thời lượng | Kết quả phải có khi chuyển phần |
| --- | --- | --- | --- |
| **0–4** | Đọc đề, nhận hai nhóm use case, chốt actor và dữ liệu chung; dựng tiêu đề bài | 4 phút | Đúng phạm vi; biết hai chức năng cần giải |
| **4–18** | Câu 1: use case và hai bảng kịch bản | 14 phút | Đủ hai chức năng; luồng chính, ngoại lệ, lặp và kết quả rõ |
| **18–30** | Câu 2: hai hình lớp thực thể | 12 phút | Entity, thuộc tính chính, phương thức, quan hệ và bội số |
| **30–34** | Câu 5b: triển khai ba tầng | 4 phút | Client, ứng dụng J2EE, CSDL và các kết nối phù hợp |
| **34–42** | Câu 4a: ERD chung | 8 phút | Không trùng bảng chung; PK/FK và quan hệ đúng |
| **42–56** | Câu 3a: hai biểu đồ trình tự | 14 phút | Đúng vai trò đối tượng; đủ đoạn lặp/nhánh nghiệp vụ chính |
| **56–68** | Câu 3b: hai hình lớp thiết kế | 12 phút | Có view/controller/entity, kiểu và chữ ký khớp thông điệp |
| **68–72** | Câu 5a: gói lớp | 4 phút | Đủ lớp thực tế, đúng nhóm và hướng phụ thuộc |
| **72–84** | Câu 4b: khung Java | 12 phút | Các lớp thuộc phạm vi đề; trường, phương thức và chú thích phù hợp |
| **84–90** | Đọc lại ảnh, kiểm tra liên kết giữa các câu, lưu và nộp | 6 phút | File cuối có đủ nội dung, đúng tên và định dạng được yêu cầu |

Đây là **ngân sách cần luyện đạt**, không phải khẳng định người mới làm được ngay. Đề có nhiều lớp hoặc độ sâu thống kê lớn có thể cần chuyển vài phút giữa các phần. Giữ mốc kết thúc và thời gian kiểm tra/nộp.

### 2.2. Kiểm soát thời gian bằng ba mốc

- **Phút 30:** phải có câu 1 và 2 ở mức nộp được. Nếu còn đang chỉnh màu hoặc căn ellipse, dừng phần đó.
- **Phút 42:** đã có kiến trúc 5b và ERD 4a; bắt đầu phần tương tác, không mở rộng thêm bảng ngoài phạm vi hai chức năng.
- **Phút 72:** chuyển sang code. Nếu thiết kế còn thiếu, làm rõ ngay các chữ ký cần viết, không tiếp tục trang trí hình.

Đến mốc chuyển phần, dừng bổ sung chi tiết ít giá trị. Nếu còn thiếu dữ liệu/nhánh nghiệp vụ cốt lõi, sửa ngắn hoặc đánh dấu để quay lại, không coi một sản phẩm sai bản chất là đã hoàn thành chỉ vì hết giờ.

### 2.3. Tránh để Java trắng dù làm cuối

Ngay khi hoàn tất 3b, phải biết những lớp nào cần viết và mỗi lớp có những chữ ký nào. Khi vào 4b:

1. Viết khung cho **tất cả lớp thuộc phạm vi đề**, lớp chung chỉ một lần.
2. Thêm trường và chữ ký khớp thiết kế, rồi chú thích nhiệm vụ của phương thức.
3. Viết phần thân ngắn và quan trọng; phần chỉ yêu cầu khung có thể thể hiện rõ là chưa triển khai, với cú pháp hợp lệ.

Không dành toàn bộ 12 phút viết chi tiết một entity rồi thiếu form/controller hoặc các lớp còn lại. Không dùng `return true` cho mọi thao tác để giả là đã xử lý. Mức code cần đáp ứng đề thực tế và hướng dẫn thầy, không phải viết một ứng dụng chạy hoàn chỉnh.

### 2.4. Khi bị chậm trong phòng thi

**Cắt trước:** giải thích lý thuyết dài, màu sắc, căn chỉnh hoàn hảo, getter/setter không cần theo yêu cầu, cài đặt UI/SQL/framework đầy đủ, router/firewall không cần thiết.

**Giữ:** hai use case, vòng lặp đề đã nêu, điều kiện nghiệp vụ chính, lớp chi tiết, bội số, PK/FK, kiểu và chữ ký thiết kế, các phần được yêu cầu trong bài nộp.

Đặc biệt, không bỏ toàn bộ use case thứ hai để làm use case đầu thật đẹp. Không tự ý bỏ hẳn một ý bắt buộc; nếu không kịp hoàn thiện, trình bày phần đúng đã làm được và tiếp tục phần khác.

Lịch này thay thế cách phân bổ theo thứ tự số câu ở mục 13 của tài liệu tổng quát khi bạn chọn chiến thuật làm bài mới. Không cần cố theo cả hai lịch cùng lúc.

## 3. Học từ đầu: cần biết gì, theo thứ tự nào?

### 3.1. Học một chuỗi chuyển đổi, không học thuộc các hình rời

```text
Đọc câu mô tả
  -> Ai thực hiện, muốn kết quả gì?
  -> Viết được luồng và các điều kiện
  -> Dữ liệu nào phải tồn tại?
  -> Đối tượng nào nhận từng yêu cầu?
  -> Lớp cần những thuộc tính/phương thức nào?
  -> Lưu thành bảng thế nào, viết thành Java thế nào?
```

Mục tiêu không phải nhớ một hình có bao nhiêu hộp. Bạn cần giải thích được mỗi hộp, đường nối và phương thức xuất hiện để phục vụ bước nào trong đề.

### 3.2. Bộ kỹ năng nền cần học ngay ngày đầu

| Kỹ năng | Chỉ cần nắm gì trước? | Bài tự kiểm ngắn |
| --- | --- | --- |
| Đọc đề | Tách hai chức năng, actor, dữ liệu nhập/kết quả, đoạn lặp, nhánh có điều kiện | Tóm tắt mỗi use case trong vài dòng, không chép cả đề |
| Use case | Biên hệ thống, actor, include/extend đúng hướng | Tự vẽ một quan hệ bắt buộc và một mở rộng có điều kiện |
| Kịch bản | Sáu mục theo lời thầy; luồng chính và ngoại lệ đối ứng | Viết tên sáu mục và một cặp “nếu đúng/nếu sai” khi đã đóng mẫu |
| Lớp thực thể | Lớp khác thuộc tính; một-nhiều; lớp chi tiết; bội số | Giải thích số lượng/đơn giá thuộc danh mục hay từng dòng giao dịch |
| Trình tự | Actor, boundary, control, entity; call/reply; loop/alt | Chỉ ra phương thức của lớp nhận một message cụ thể |
| Lớp thiết kế | Kiểu, tham số, kiểu trả về; ba nhóm lớp | Chuyển một lớp phân tích thành lớp có chữ ký rõ |
| ERD | PK, FK, FK ở phía nhiều; bảng chi tiết | Chuyển một quan hệ một-nhiều và giải thích vị trí FK |
| Java | `class`, trường private, hàm public, constructor, return, tham chiếu và `List` | Tự gõ một lớp có trường, constructor và một phương thức |
| Gói/triển khai | Gói gom lớp; triển khai đặt phần mềm vào môi trường chạy | Giải thích vì sao entity không phải máy chủ CSDL |

Không cần học toàn bộ Java hoặc mọi loại biểu đồ UML trong 3–4 ngày. Nhưng cũng không trì hoãn việc gõ code đến cuối lộ trình: học cú pháp nhỏ từ ngày đầu, rồi dùng lại trong các bài đang luyện.

### 3.3. Thứ tự kỹ năng trong một bài đại diện

Lần học đầu, đi theo chuỗi phụ thuộc để hiểu: `1 → 2 → 4a → 3a → 3b → 4b → 5a/5b`. Sau khi hiểu, luyện thứ tự thi ở mục 2 để tiết kiệm thời gian.

Thứ tự **học để hiểu** và thứ tự **làm để kịp giờ** không nhất thiết giống nhau. Đừng học mẹo vẽ nhanh biểu đồ gói trước khi biết những lớp trong gói có nhiệm vụ gì.

## 4. Bạn tự làm phần nào, phần nào dùng bài mẫu?

### 4.1. Chỉ ba đề hoàn chỉnh trong phương án 4 ngày

| Đề | Vai trò trong lộ trình | Cách thực hiện |
| --- | --- | --- |
| **Đề 3** | Bài nền: G01a tra cứu và G05 nhập từ NCC | Học từng phần có hướng dẫn, tự thao tác và tự viết; chưa ép 90 phút |
| **Đề 35** | Bài tự dựng lại: G02b đăng ký và G16d thống kê mặt hàng theo doanh thu | Sau khi học hai nhóm, làm cả đề không mở đáp án; cho tối đa 105 phút lần luyện này |
| **Đề 19** | Thi thử: G04 sửa món và G06b đặt món gắn bàn đặt | Làm trọn 90 phút, không gợi ý; chưa xem nguyên bài giải trước lần thi thử |

Đề 19 được chọn để kiểm tra chuyển từ mẫu hàng hóa sang món gắn bàn, đồng thời kiểm tra câu 4a/5a khi ghép hai chức năng. Bạn có thể đã đọc đề và biết khác biệt của nhóm, nhưng giữ lại bản giải hoàn chỉnh đến sau thi thử.

Ba đề này không bao phủ mọi biến thể. Các nhóm còn lại được học bằng bài mẫu và bài tự kiểm nhỏ, không thêm hàng chục bài đủ năm câu.

### 4.2. Đối với các đề còn lại

Khi đi đến một nhóm, bạn yêu cầu tôi chuẩn bị một bộ mẫu ngắn cho nhóm đó. Bạn đọc mẫu đại diện và **chỉ đối chiếu phần khác biệt của các đề tương tự**, thay vì đọc lại toàn bộ năm câu nhiều lần.

Sau khi xem, đóng tài liệu và làm một việc trong 5–8 phút:

- Tóm tắt luồng chính và một nhánh đặc thù.
- Phác các vai trò entity và quan hệ quan trọng.
- Viết một đoạn message hoặc hai chữ ký phương thức.
- Nêu rõ cái gì phải đổi so với mẫu trước.

Chỉ cần chọn phần thể hiện khác biệt quan trọng, không vẽ đủ mọi biểu đồ cho mỗi nhóm. Nhưng **không có nhóm mới nào chỉ đọc lướt rồi đánh dấu đã biết**.

Việc tự nhớ và dựng lại giúp phát hiện chỗ tưởng hiểu nhưng không làm được. Đây là lý do lộ trình có các bài đóng tài liệu, phù hợp với cách tự kiểm bằng trang trắng được Cornell giới thiệu trong [hướng dẫn học hiệu quả](https://lsc.cornell.edu/how-to-study/studying-for-and-taking-exams/effective-study-strategies/).

### 4.3. Ai làm gì?

| Công việc | Tôi hỗ trợ khi bạn yêu cầu đến chặng | Bạn cần tự làm |
| --- | --- | --- |
| Cô đọng nhóm | Mẫu gốc, biến thể, lỗi thường gặp, ví dụ đại diện | Giải thích lại được điểm nhận diện |
| Bài mẫu | Giải thích lựa chọn lớp, quan hệ, message; đối chiếu lời thầy | Tự vẽ/gõ lại phần được giao khi không mở đáp án |
| Đề tương tự | Bảng thay tên và các chỗ không được chỉ thay tên | Chọn đúng biến thể và phát hiện dữ liệu dùng chung |
| Luyện tốc độ | Chia mốc, đọc sản phẩm bạn đã làm, chỉ ra lỗi | Tự thao tác bằng Visual Paradigm và công cụ được phép |
| Thi thử | Chỉ đối chiếu/chữa sau khi hết giờ | Làm đủ 90 phút, bắt đầu từ file/project trống |

Các bài mẫu/công thức này **chưa được tạo trong lượt lập lộ trình**. Chúng sẽ được chuẩn bị lần lượt theo chặng bạn chọn, không cần làm sẵn tất cả rồi đọc dồn.

## 5. Thứ tự học nhóm và đề đại diện

Quy ước `3A` là use case thứ nhất được chọn ở câu 1a của Đề 3, không phải câu 3 ý a. Các mã nhóm theo [file phân nhóm](PhanNhomDeThi_VaUseCase.md).

| Chặng | Nhóm | Mẫu đại diện | Mức tự làm và điểm phải giữ |
| --- | --- | --- | --- |
| **Nền** | G01a tra cứu | 3A | Tự làm trong Đề 3; giữ danh sách và bước xem chi tiết |
| **Nền** | G02 đăng ký | 35A; đối chiếu 2A | Tự làm 35A; xem và tự chỉ ra phần thẻ bạn đọc khác đăng ký khách |
| **Nền** | G03 thêm mới | 33A | Một bài nhỏ; đối chiếu đổi sang phim 13A, không làm cả Đề 13 ở chặng này |
| **Nền** | G04 sửa | 8A | Một bài nhỏ; giữ bước tìm/chọn bản ghi trước cập nhật; áp dụng lại ở Đề 19 |
| **Chứng từ** | G05 nhập từ NCC | 3B | Tự làm trong Đề 3; chỉ đọc khác biệt 7B/21B/26B/32B |
| **Thống kê** | G16c NCC theo lượng nhập | 6B | Dùng dữ liệu nhập đã hiểu để học cách đọc lịch sử và tổng hợp |
| **Thống kê** | G16d đối tượng theo doanh thu | 35B | Tự làm trong Đề 35; đối chiếu thêm suất chiếu ở 16B, dịch vụ/phụ tùng ở 29B |
| **Thống kê** | G16e khách theo doanh thu | 36B | Bài nhỏ đổi trục tổng hợp sang khách; so với mức xem sâu 12B/24B/30B |
| **Thống kê** | G16a/b đếm lượt | 4B, 5B | So sánh ngắn: lượt tài liệu khác lượt độc giả; không cần làm cả hai đề |
| **Đơn đặt** | G06a/b đặt nhiều dòng | 33B; đọc yêu cầu 19B | Tự phác phần nhiều dòng từ 33B; nhận diện quan hệ bàn đặt của 19B, chưa xem cả bài giải Đề 19 |
| **Đơn đặt** | G07 duyệt/xuất | 34B | Bài nhỏ: phân biệt tạo đơn với đổi trạng thái đơn đã có |
| **Chốt giao dịch** | G13a/b thanh toán | 20B; đối chiếu 28B | Đọc mẫu rồi tự nêu khác biệt hóa đơn món và hóa đơn dịch vụ/phụ tùng |
| **Thời gian/chỗ** | G08a/b vé | 13B; đối chiếu 14B | Tự phác quan hệ và một nhánh về suất/ghế; đổi actor mua trực tuyến sang nhân viên bán |
| **Thời gian/chỗ** | G09a/b đặt bàn/hẹn | 18B; đối chiếu 27A | Tự chỉ rõ có chọn tài nguyên trống hay chỉ ghi lịch hẹn |
| **Thời gian/chỗ** | G10 lên lịch chiếu | 15B | Bài nhỏ tách tạo suất với mua vé suất đã có |
| **Đặc thù** | G11 cho mượn | 1B | Đọc mẫu, tự phác khoản mượn và chi tiết cần theo dõi |
| **Đặc thù** | G12 nhận trả | 2B | So sánh với cho mượn: dựa vào khoản đang mượn, trả một phần, phạt nếu có |
| **Đặc thù** | G14 combo | 22B | Bài nhỏ phân biệt định nghĩa thành phần với một lần đặt món |
| **Đặc thù** | G15 tiếp nhận sửa | 27B | Bài nhỏ nêu dịch vụ/phụ tùng và phân công kỹ thuật; không tự ghép thanh toán |
| **Đối chiếu cuối** | G01b theo dõi hóa đơn | 37A | Bài nhỏ phân biệt đọc trạng thái với duyệt/xuất hoặc tìm danh mục |

Bảng này có nhiều **vị trí use case đại diện**, nhưng chỉ ba đề được làm hoàn chỉnh. Không hiểu mỗi dòng là thêm một bài thi 90 phút.

## 6. Lịch 4 ngày, phương án ưu tiên

Chia thời gian học tập trung thành các đợt khoảng 45–60 phút, có nghỉ giữa đợt và nghỉ dài giữa buổi. Một ngày 5 giờ thực học có thể cần khoảng 6 giờ hoặc hơn trên đồng hồ. Không dồn học liên tục đến mất tập trung hoặc lấy giờ ngủ để bù việc đọc thêm bài lặp.

### Ngày 1: biết công cụ và hiểu trọn một đề

| Thời lượng | Việc làm | Sản phẩm tự làm |
| --- | --- | --- |
| 20 phút | Đọc bản đồ sản phẩm 5 câu và thứ tự làm bài; nhận G01/G05 trong Đề 3 | Ghi được phải nộp những gì và hai chức năng cần giải |
| 55 phút | Luyện thao tác Visual Paradigm và chèn hình: use case, class, sequence, ERD, package, deployment | Một project thử có các phần tử cần dùng; xuất/chụp và chèn được một hình đọc rõ |
| 35 phút | Java nền và chuyển UML sang chữ ký Java | Tự gõ một lớp có trường, constructor, hàm trả kết quả; một trường tham chiếu và một `List` |
| 30 phút | Đối chiếu G01, G02, G03, G04; dành hai lượt ngắn tự phác phần thêm ở 33A và sửa ở 8A | Phân biệt tra cứu, đăng ký, thêm, sửa; có một phần tự làm nhỏ cho thêm/sửa, chưa yêu cầu thành thạo cả bốn |
| 135 phút | Làm Đề 3 theo từng phần có hướng dẫn, tự vẽ và gõ; đi theo chuỗi phụ thuộc ở mục 3.3 | Một bài đủ năm câu do bạn thao tác; ghi lỗi thực sự gặp |
| 25 phút | Đóng mẫu, dựng lại phần nền và tự giải thích các quyết định | Viết sáu mục kịch bản, quan hệ chính của nhập và hai chữ ký phương thức |

**Chốt ngày 1:** không yêu cầu thuộc nguyên hình Đề 3. Cần giải thích được số lượng/đơn giá nằm ở đâu, vì sao có chi tiết nhập, một message thuộc phương thức của lớp nào, ERD và Java lấy từ hình nào.

Nếu 135 phút chưa đủ hoàn thành lần đầu, ghi phần bị vướng và xử lý đầu ngày 2 bằng cách giảm thời gian đọc các ví dụ lặp. Không cắt bỏ luôn phần chưa hiểu rồi chuyển sang học thuộc hình khác.

### Ngày 2: học thống kê và tự dựng lại một đề

| Thời lượng | Việc làm | Sản phẩm tự làm |
| --- | --- | --- |
| 20 phút | Nhắc lại ngày 1 từ trí nhớ; sửa điểm nền còn thiếu | Một luồng nhập ngắn, một quan hệ và một chữ ký không nhìn mẫu |
| 90 phút | Học G16 theo thứ tự NCC theo lượng nhập → đối tượng theo doanh thu → khách theo doanh thu → hai nhánh đếm lượt; nhận diện thêm mức suất chiếu | Với mỗi nhánh nêu được đối tượng, chỉ tiêu, dữ liệu nguồn và mức xem sâu |
| 105 phút | Tự làm trọn Đề 35, không mở đáp án; ghi thời gian từng phần | Bài đủ 5 câu; biết mình chậm ở công cụ, phân tích hay gõ code |
| 35 phút | Đối chiếu và chữa bài Đề 35 | Danh sách tối đa 5 lỗi quan trọng; tự sửa lỗi, không chỉ xem bản đúng |
| 20 phút | G02a thẻ ở 2A và G01b hóa đơn ở 37A | Mỗi biến thể một ghi chú về dữ liệu/luồng khác mẫu đơn giản |
| 30 phút | Tự làm ngắn G16e từ 36B và gõ lại phần code yếu nhất | Một đoạn thống kê đổi sang khách; vài phương thức khớp thiết kế |

**Chốt ngày 2:** chọn đúng nhánh thống kê, không thay nhãn rồi giữ nguyên phép tính/dữ liệu. Biết toàn đề của mình mất bao nhiêu phút và ba phần cần rút thời gian.

### Ngày 3: mở rộng các nhóm giao dịch và biến thể

| Thời lượng | Việc làm | Tự kiểm sau khi đóng mẫu |
| --- | --- | --- |
| 15 phút | Nhớ lại phần nền, các mốc 90 phút và nhánh thống kê | Nhận diện vài use case trộn khác bối cảnh |
| 50 phút | G06 đặt nhiều dòng và G07 duyệt/xuất: lấy 33B và 34B; đọc yêu cầu biến thể 19B | Phác được dữ liệu đơn/chi tiết; phân biệt tạo đơn với xử lý đơn có sẵn, chỉ ra bàn đặt ở 19B |
| 35 phút | G13 thanh toán: 20B và khác biệt 28B | Nêu được dữ liệu đã phát sinh và bước chốt; không biến thành tạo đơn mới |
| 65 phút | G08 vé và G10 lịch chiếu: 13B, 14B, 15B | Phác được vai trò phim, suất, ghế/phòng; phân biệt bán vé với tạo lịch |
| 40 phút | G09 đặt bàn/lịch hẹn: 18B và 27A | Chỉ ra chỗ cần kiểm tra trống và chỗ đề chưa nêu tài nguyên cụ thể |
| 40 phút | G11/G12 mượn và trả: 1B, 2B | Tách tạo khoản mượn khỏi nhận trả khoản cũ; giữ nhánh phạt và phần trả |
| 35 phút | G14/G15 combo và tiếp nhận sửa: 22B, 27B | Nêu được hai điểm đặc thù mỗi nhóm và một quan hệ/đoạn message quan trọng |
| 20 phút | Trộn nhóm, đóng tài liệu và tự giải thích | Với một mô tả ngắn: gọi đúng nhóm, nêu kết quả cuối, một điều không được sao chép từ nhóm gần |

Đây là ngày **học mẫu có đối chiếu và làm ngắn**, không phải ngày vẽ đủ năm câu cho mọi nhóm. Các lần tự kiểm 5–8 phút được tính trong thời lượng từng đợt.

**Chốt ngày 3:** mỗi nhóm đã được chạm đến, kể cả nhóm chỉ xuất hiện một lần; biết ranh giới giữa các nhóm dễ nhầm. Nhóm nào không tự giải thích được phải được đánh dấu để xử lý ngày cuối.

### Ngày 4: thi thử và sửa phần làm mình mất thời gian

| Thời lượng | Việc làm | Kết quả |
| --- | --- | --- |
| 20 phút | Viết lại bản đồ sản phẩm và thứ tự thi; chỉ ôn lỗi ngắn | Sẵn sàng bắt đầu từ project trống |
| 90 phút | Thi thử trọn Đề 19, theo đúng mốc mục 2 | Một bài hoàn chỉnh trong điều kiện không gợi ý |
| 35 phút | Chữa bài và đối chiếu thời gian thực tế | Xác định ba nguyên nhân mất điểm/thời gian chính |
| 45 phút | Tự làm lại hai phần yếu nhất của bài vừa thi | Ví dụ một trình tự và phần Java liên quan, không làm lại cả đề chỉ để hình đẹp |
| 50 phút | Ôn biến thể nguy hiểm: 16B phim, 29B dịch vụ/phụ tùng, 21B hoặc 25B dữ liệu khác danh mục tra cứu; thêm nhóm đã đánh dấu | Tự nêu được phần phải đổi, không chỉ tên lớp |
| 30 phút | Lập rồi đóng bản tóm tắt một trang, dựng lại nội dung từ trí nhớ | Nhớ quy tắc, dấu hiệu và lỗi; không học thuộc nguyên bài giải |
| 30 phút | Kiểm tra ngắn có giờ phần yếu còn lại, thường là 3b/4b; xác nhận thao tác lưu/chèn/nộp | Có một lần cải thiện tốc độ thật trước khi kết thúc ôn |

**Điều kiện thi thử:** chỉ dùng đề và những phần mềm/chức năng được phép trong phòng thi. Có thể dùng Visual Paradigm và công cụ soạn bài nếu đó là công cụ thi quy định; không mở các file hướng dẫn, bài mẫu, AI, Internet hay project chứa sẵn đáp án. Không giả định được mang bộ khung vào thi nếu chưa có quy định cho phép.

Việc mô phỏng đúng thời lượng và tài nguyên được phép cũng là cách Cornell khuyến nghị trong [hướng dẫn sử dụng đề luyện tập](https://lsc.cornell.edu/how-to-study/studying-for-and-taking-exams/what-to-do-with-practice-exams/). Danh sách đề và cách chia phút ở đây là lựa chọn riêng cho ngân hàng môn học của bạn.

## 7. Lịch rút còn 3 ngày

Giữ khoảng 5 giờ thực học/ngày, tổng 15 giờ. Giảm số lần làm trọn đề, không xóa hẳn các nhóm đặc thù hoặc bỏ buổi thi thử.

### Ngày 1: giữ nguyên nền và Đề 3

Thực hiện lịch ngày 1 của phương án 4 ngày, tổng 300 phút. Không bỏ Java nền hoặc thao tác công cụ để dành thời gian đọc thêm nhiều đề; nếu hai phần này yếu, tốc độ thi sẽ bị ảnh hưởng ở mọi nhóm.

### Ngày 2: học nhóm nhanh và luyện có chọn phần

| Thời lượng | Nội dung |
| --- | --- |
| 15 phút | Nhớ lại ngày 1 và sửa một lỗi nền |
| 70 phút | Các nhánh G16, trong đó có mức xem sâu của phim và dữ liệu gara |
| 45 phút | G06, G07, G13: đặt nhiều dòng, duyệt/xuất, chốt thanh toán |
| 45 phút | G08, G09, G10: vé, đặt chỗ/hẹn, tạo lịch |
| 35 phút | G11, G12, G14, G15: mượn/trả, combo, tiếp nhận sửa |
| 60 phút | Đề 35 có chọn phần: tự làm 1, 2, 5; thêm đoạn trình tự và chữ ký của nhánh thống kê khó nhất |
| 30 phút | Chữa phần vừa làm, gõ lại Java ở phần chưa nhớ |

Tổng 300 phút. G02b được áp dụng ở Đề 35; G03/G04 đã được nhận diện từ ngày 1 và dùng lại khi thi thử. Mỗi đợt mới vẫn có một bài tự kiểm ngắn trong thời lượng đã chia.

### Ngày 3: thi thử, chữa và giữ các biến thể dễ bỏ quên

| Thời lượng | Nội dung |
| --- | --- |
| 30 phút | Nhớ lại quy tắc; đối chiếu riêng G02a ở 2A và G01b ở 37A |
| 90 phút | Thi thử trọn Đề 19 không gợi ý |
| 40 phút | Chữa bài và đối chiếu mốc thời gian |
| 50 phút | Làm lại phần yếu nhất, gồm Java nếu chưa tự gõ được |
| 45 phút | Đối chiếu các biến thể đã đánh dấu: nhánh thống kê, chỗ dùng chung entity, nhóm đặc thù chưa nhớ |
| 25 phút | Luyện một đoạn khó có giờ, không mở mẫu |
| 20 phút | Viết lại bản tóm tắt từ trí nhớ và chốt thao tác nộp |

Tổng 300 phút. Phương án 3 ngày có **hai bài hoàn chỉnh**: Đề 3 học có hướng dẫn và Đề 19 thi thử; Đề 35 chỉ luyện chọn phần. Không coi 60 phút làm vài phần của Đề 35 là một lần đã luyện đủ cả đề.

Phương án này ít thời gian củng cố và dễ hụt ở biến thể hơn phương án 4 ngày. Nếu có ngày thứ tư, dùng nó để tự làm và sửa phần yếu, không chỉ đọc thêm bài mẫu.

## 8. Cách dùng công thức mà vẫn tự làm được khi thi

### 8.1. Mỗi nhóm chỉ học một tờ khung trước

Khi đến một nhóm, bộ tài liệu tôi chuẩn bị nên có tối đa các phần cốt lõi sau ở lớp đọc nhanh; chi tiết giải thích có thể để sau:

1. Dấu hiệu nhận diện nhóm và kết quả cuối.
2. Vai trò actor, dữ liệu đầu vào và đối tượng nghiệp vụ.
3. Luồng chung, đoạn lặp, nhánh đặc thù.
4. Vai trò lớp và quan hệ phải giữ, không áp số bảng cứng.
5. Điểm nối thông điệp, phương thức và dữ liệu lưu.
6. Biến thể: điều được đổi tên, điều phải thêm/bớt.

Lượt này chỉ quy định cách học những tờ khung đó, chưa tạo đáp án riêng cho từng nhóm.

### 8.2. Một vòng học ngắn

```text
Đọc đề đại diện
  -> xem mẫu và hỏi “vì sao có phần này?”
  -> đóng mẫu
  -> tự dựng phần được giao
  -> đối chiếu và sửa
  -> hôm sau nhớ lại một lần ngắn trước khi xem tiếp.
```

Không học bằng cách mở mẫu và gõ theo từ đầu đến cuối. Cách đó có thể giúp làm quen công cụ ở lần đầu, nhưng phải có lượt đóng mẫu để biết mình thực sự tự dựng được gì.

### 8.3. Đọc một bài biến thể bằng bốn câu hỏi

- So với mẫu trước, actor hoặc điểm bắt đầu đổi ở đâu?
- Có thêm/bớt vòng lặp, nhánh hoặc cấp xem sâu nào?
- Có entity/quan hệ nào phải giữ riêng hoặc dùng chung khác trước?
- Nếu đổi phần đó, ERD, chữ ký và code nào cũng phải đổi theo?

Bạn chỉ cần ghi phần chênh lệch, không chép lại toàn bộ bài. Với một biến thể như đặt món gắn bàn, nếu không nêu được quan hệ với bàn đặt thì chưa đạt mức chỉ cần đổi tên rồi làm được.

### 8.4. Bản tóm tắt một trang để ôn trước thi

Nội dung nên là: sản phẩm 5 câu; hướng include/extend; ý nghĩa bội số; cách đặt FK; cú pháp thuộc tính/phương thức UML và Java; thứ tự/mốc phút; các cặp dễ nhầm.

Một trang này giúp luyện trí nhớ, không mặc định là tài liệu được mang vào phòng thi. Sau khi viết, thử đóng lại và dựng lại được từ đầu.

## 9. Kiểm tra mức sẵn sàng và xử lý khi bị chậm

### 9.1. Không đánh giá bằng số trang đã đọc

| Mức kiểm tra | Dấu hiệu đã đạt để chuyển trọng tâm |
| --- | --- |
| **Hiểu nhiệm vụ** | Kể được sản phẩm của từng câu và nhận đúng hai chức năng đang hỏi |
| **Hiểu nhóm** | Từ mô tả mới, chọn được nhóm/biến thể và chỉ ra một khác biệt quan trọng |
| **Tự dựng được** | Không nhìn mẫu vẫn viết luồng, chọn entity, đặt quan hệ và gắn message vào lớp nhận |
| **Dùng công cụ được** | Tự tạo đúng diagram/connector, sửa bội số/kiểu và đưa hình vào bài |
| **Java không phụ thuộc chép mẫu** | Từ chữ ký UML tự viết được khung Java tương ứng, có kiểu và return/throw hợp lệ |
| **Kịp thời gian** | Có bài trọn 90 phút trong điều kiện gần phòng thi, không còn phần bắt buộc bị quên vì thao tác |

Đạt bảng này không thay thế việc chấm đúng nội dung. Sau thi thử vẫn cần đối chiếu các giả thiết, bội số, dữ liệu và yêu cầu thật của đề.

### 9.2. Ghi tối đa năm lỗi cần sửa sau mỗi bài

Ví dụ: thiếu lớp chi tiết; đảo extend; một lời gọi không có phương thức nhận; FK đặt phía một; 4b mất quá nhiều thời gian vì chưa nhớ cú pháp. Với mỗi lỗi, ghi **một hành động sửa có thể làm lại được**.

Không viết chung chung “cần học kỹ hơn”. Nếu lỗi là gõ Java, dành lượt gõ ngắn; nếu lỗi là không hiểu lịch/ghế, quay lại quan hệ nghiệp vụ; nếu lỗi là xuất ảnh, luyện thao tác xuất ảnh. Đọc thêm đề khác không tự sửa được những lỗi này.

### 9.3. Nếu lịch 90 phút chưa đạt

- **Chậm ở công cụ:** giảm trang trí, luyện lại đúng thao tác gây chậm; không đổi loại biểu đồ sang loại chưa quen.
- **Chậm ở phân tích:** dùng bảng nhận diện nhóm và tập trung luồng, dữ liệu, quan hệ trước khi vẽ.
- **Chậm ở trình tự/lớp thiết kế:** chốt tên lớp sớm; chỉ đưa đối tượng thật sự cần; gắn mỗi message vào một phương thức nhận.
- **Chậm ở Java:** luyện chuyển từ chữ ký có sẵn, viết đủ tập lớp trước khi mở rộng thân hàm; không tự xây ứng dụng đầy đủ.
- **Chậm vì sửa qua lại:** xem lại thứ tự làm bài, nhất là gói sớm hoặc code trước thiết kế.

Không điều chỉnh bằng cách bỏ câu 3 hoặc 4 khỏi kế hoạch. Chúng vẫn có điểm và thể hiện mạch xử lý của bài; cần rút đúng mức chi tiết, không xóa yêu cầu.

### 9.4. Nếu số giờ thật ít hơn lịch đề xuất

Giảm theo thứ tự: đọc lại nhiều đề tương tự → làm đẹp sản phẩm luyện → lần làm lại cả đề phụ. Giữ nền công cụ, ít nhất một bài nối đủ năm câu, các điểm khác biệt của nhóm và một lần thi thử có chữa lỗi.

Nếu chỉ có khoảng 2 giờ/ngày trong 3 ngày và bắt đầu từ đầu, không nên coi đó là tương đương lộ trình 15–20 giờ này. Khi đó phải ưu tiên theo phần đã làm được và chấp nhận mức bao phủ hạn chế; không thể chỉ nén mọi buổi còn một nửa rồi giữ nguyên lời hứa kết quả.

## 10. Bước bắt đầu ngay và tài liệu đi kèm

### 10.1. Việc đầu tiên

**Bắt đầu ngày 1, dùng Đề 3.** Trước khi yêu cầu công thức của nhiều nhóm, cần đi xong một chuỗi từ mô tả đến bài đủ năm câu và biết tự thao tác công cụ.

Yêu cầu tiếp theo có thể là: “Bắt đầu chặng nền ngày 1: hướng dẫn đọc Đề 3, nhận G01a/G05, dạy thao tác và cho tôi từng bài tự làm ngắn; chưa đưa nguyên bài giải để tôi chép.” Sau đó mới cô đọng công thức nhóm đã hiểu.

### 10.2. Cách dùng các file hiện có

| File | Dùng khi nào? |
| --- | --- |
| [HuongDanLamBai.md](../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md) | Căn cứ ưu tiên về lời thầy và quy cách bài thi |
| [HuongDanLamBaiThi_TongQuat.md](HuongDanLamBaiThi_TongQuat.md) | Tra cách làm một câu/ký hiệu khi vướng; không cần đọc lại tuần tự toàn bộ mỗi ngày |
| [PhanNhomDeThi_VaUseCase.md](PhanNhomDeThi_VaUseCase.md) | Nhận nhóm, chọn biến thể và đối chiếu đề tương tự |
| File lộ trình này | Quyết định hôm nay học gì, tự làm gì, khi nào chuyển phần và cách luyện 90 phút |

Các con số 90 phút, 5 câu và 2 điểm/câu lấy từ [ngân hàng đề hiện có](../../TaiLieuGoc/NganHangDe/NHCHT%20-%20Phan%20tich%20thiet%20ke%20HTTT%20-%20theo%20CLO%20-%202025.pdf). Việc chọn đề đại diện, số giờ học và thứ tự làm bài là đề xuất ôn tập để kiểm chứng qua thực hành, không phải chỉ dẫn mới của giảng viên.

Tất cả tài liệu ở bước này vẫn là Markdown. Không tạo DOCX/PDF và không làm sẵn các công thức/đáp án từng nhóm trong lượt lập kế hoạch.
