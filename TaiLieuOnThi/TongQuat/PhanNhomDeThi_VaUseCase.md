# Phân nhóm đề thi và use case để xây dựng bộ khung giải chung

**Phạm vi:** phân loại toàn bộ 37 đề trong ngân hàng hiện có, giải thích vì sao nhóm như vậy, chỉ ra biến thể và cách nhận diện. Chưa viết đáp án mẫu, biểu đồ, code hoặc công thức giải hoàn chỉnh cho từng nhóm.

**Kết quả đề xuất:** giữ **6 nhóm bối cảnh nghiệp vụ** để tra cứu đề, nhưng dùng **16 nhóm use case có phân nhánh** làm nền cho bộ khung giải sau này. Mỗi đề được nhận diện bằng bối cảnh, nhóm của hai use case và phần dữ liệu chúng dùng chung.

Tài liệu này bổ sung cho [Hướng dẫn làm bài thi tổng quát](HuongDanLamBaiThi_TongQuat.md), giữ ưu tiên cách trình bày trong [lời thầy dặn](../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md). Việc chia nhóm là kết quả phân tích để ôn tập, không phải cách phân loại chính thức của giảng viên.

## Mục lục

1. [Nên nhóm theo đề hay theo use case?](#1-nên-nhóm-theo-đề-hay-theo-use-case)
2. [Tiêu chí xác nhận hai use case cùng nhóm](#2-tiêu-chí-xác-nhận-hai-use-case-cùng-nhóm)
3. [Sáu nhóm đề theo bối cảnh nghiệp vụ](#3-sáu-nhóm-đề-theo-bối-cảnh-nghiệp-vụ)
4. [Bảng tổng quan 16 nhóm use case](#4-bảng-tổng-quan-16-nhóm-use-case)
5. [Giải thích chi tiết từng nhóm use case](#5-giải-thích-chi-tiết-từng-nhóm-use-case)
6. [Phân nhánh riêng cho nhóm thống kê](#6-phân-nhánh-riêng-cho-nhóm-thống-kê)
7. [Bảng nhận diện đầy đủ 37 đề](#7-bảng-nhận-diện-đầy-đủ-37-đề)
8. [Những đề gần nhau và những trường hợp không nên gộp](#8-những-đề-gần-nhau-và-những-trường-hợp-không-nên-gộp)
9. [Mức dùng lại được ở từng câu thi](#9-mức-dùng-lại-được-ở-từng-câu-thi)
10. [Cách nhận diện nhóm khi nhìn một đề](#10-cách-nhận-diện-nhóm-khi-nhìn-một-đề)
11. [Những chỗ phải đọc cẩn thận trong ngân hàng](#11-những-chỗ-phải-đọc-cẩn-thận-trong-ngân-hàng)
12. [Thứ tự xây dựng bộ khung giải ở bước tiếp theo](#12-thứ-tự-xây-dựng-bộ-khung-giải-ở-bước-tiếp-theo)

## 1. Nên nhóm theo đề hay theo use case?

### 1.1. Dùng cả hai, nhưng mục đích khác nhau

**Nhóm theo bối cảnh** trả lời: đề thuộc hệ thống nào, thuật ngữ nào cần dùng, các đối tượng nghiệp vụ nào có thể liên quan nhau?

**Nhóm theo use case** trả lời: chức năng được hỏi thuộc kiểu xử lý nào, có thể tái sử dụng bộ khung nào cho kịch bản, lớp, trình tự và dữ liệu?

Vì vậy, cách học phù hợp là:

```text
Một đề = bối cảnh nghiệp vụ
       + nhóm của use case thứ nhất
       + nhóm của use case thứ hai
       + biến thể và dữ liệu dùng chung giữa hai chức năng.
```

Không cần học 37 bài giải độc lập. Nhưng cũng không nên coi mỗi bối cảnh là một đáp án chỉ thay số đề: các đề cùng hệ thống hỏi những chức năng khác nhau.

### 1.2. Vì sao không chỉ nhóm theo tên hệ thống?

Đề 13 và Đề 15 đều thuộc rạp chiếu phim:

- Đề 13 hỏi thêm thông tin phim và mua vé trực tuyến.
- Đề 15 hỏi tìm phim và lên lịch chiếu.

Mua vé là chọn một suất đã có và ghế của suất đó; lên lịch chiếu là tạo một lần chiếu và chọn phòng phù hợp. Cùng có phim, thời gian, phòng nhưng trách nhiệm xử lý, điều kiện và dữ liệu phát sinh khác nhau.

Ngược lại, Đề 9 thuộc siêu thị và Đề 34 thuộc bán hàng trực tuyến có hai chức năng rất gần nhau: tìm mặt hàng; duyệt đơn và xuất kho. Đây là cặp đáng tái sử dụng hơn nhiều cặp cùng một hệ thống nhưng khác chức năng.

### 1.3. Giới hạn của ý tưởng “chỉ thay tên”

Ý tưởng của bạn đúng với nhiều phần, nhất là luồng tìm kiếm, tạo dữ liệu đơn giản và nhập hàng. Tuy nhiên, thay tên chỉ an toàn khi những điều sau cũng tương đương:

- Vai trò người thao tác.
- Đầu vào và kết quả cuối.
- Thứ tự tương tác quan trọng, vòng lặp và nhánh có điều kiện.
- Đối tượng được tạo mới hay đối tượng đã tồn tại được cập nhật.
- Quan hệ và bội số của dữ liệu.
- Cách hai use case trong cùng đề chia sẻ lớp/bảng.

Nếu một trong các yếu tố này đổi, có thể vẫn dùng **khung có biến thể**, nhưng không nên thay chữ máy móc.

Ngân hàng hiện tại có sáu bối cảnh được liệt kê ở mục 3, **không có đề sân bóng**. Ví dụ phim/sân bóng của bạn là cách suy rộng hợp lý để kiểm tra phương pháp, không được coi là một nhóm đề đã xuất hiện trong file. Nếu gặp đề mới, phải đọc chức năng và dữ liệu thực tế trước khi xếp vào nhóm đã học.

## 2. Tiêu chí xác nhận hai use case cùng nhóm

### 2.1. So sánh cấu trúc xử lý và dữ liệu

| Tiêu chí | Câu hỏi để so sánh | Vì sao ảnh hưởng bộ khung giải? |
| --- | --- | --- |
| Mục tiêu | Tìm thông tin, tạo mới, đặt, nhập, duyệt, thanh toán hay thống kê? | Quyết định loại hành vi chính |
| Điểm bắt đầu | Dữ liệu chưa có, có sẵn trong danh mục hay là một giao dịch đang xử lý? | Phân biệt tạo giao dịch với xử lý giao dịch đã có |
| Đầu vào | Từ khóa, thông tin cá nhân, danh sách dòng, ngày giờ hay chứng từ được chọn? | Quyết định form và tham số |
| Tương tác | Có danh sách kết quả, vòng lặp, chọn nhiều dòng, xem sâu hoặc xác nhận không? | Quyết định phân rã và trình tự |
| Ràng buộc | Trùng mã, trạng thái, chỗ trống, ghế, thời gian, nợ/phạt? | Quyết định nhánh và phương thức kiểm tra |
| Kết quả | Chỉ hiển thị, tạo bản ghi, tạo chứng từ, đổi trạng thái hay hoàn tất giao dịch? | Quyết định hậu điều kiện và thao tác lưu |
| Cấu trúc dữ liệu | Một đối tượng, một giao dịch có nhiều dòng, tài nguyên theo thời điểm hay dữ liệu tổng hợp? | Quyết định lớp, quan hệ và ERD |

**Đăng nhập không phải tiêu chí đủ để xếp nhóm.** Nhiều chức năng có cùng điều kiện đăng nhập nhưng phần xử lý chính khác hẳn nhau. Cũng không gộp mọi chức năng có “tìm kiếm” vào một nhóm nếu tìm kiếm chỉ là một bước bên trong nhập hàng, nhận xe hoặc thanh toán.

### 2.2. Ba mức độ giống nhau

| Mức | Ý nghĩa | Cách dùng khi xây bộ khung sau này |
| --- | --- | --- |
| **Gần như cùng cấu trúc** | Luồng chính và vai trò dữ liệu tương đương; chủ yếu đổi đối tượng, tên trường và một số điều kiện | Có thể chọn một mẫu đại diện rồi lập bảng thay thế |
| **Cùng nhóm, có biến thể** | Cùng mục tiêu/cấu trúc chính nhưng khác một phần luồng, actor hoặc một nhánh dữ liệu quan trọng | Cần mẫu gốc kèm biến thể được chỉ rõ |
| **Chỉ giống một đoạn xử lý** | Cùng tìm kiếm, lặp hoặc xác nhận nhưng mục tiêu/kết quả/quan hệ dữ liệu khác | Chỉ tái sử dụng đoạn nhỏ; giữ nhóm giải riêng |

“Cùng nhóm” trong tài liệu không có nghĩa mọi lớp, bảng, phương thức phải bằng nhau về số lượng. Nhóm là căn cứ tái sử dụng có kiểm soát, không phải cam kết một hình dùng được nguyên vẹn cho tất cả thành viên.

### 2.3. Vì sao chọn 16 nhóm?

Các nhóm lặp rõ ràng được gộp: tra cứu, đăng ký, thêm/sửa danh mục, nhập hàng, đặt nhiều dòng, duyệt đơn, bán vé, đặt lịch và thống kê.

Các nghiệp vụ có kết quả và dữ liệu khác rõ rệt được giữ riêng, dù hiện chỉ xuất hiện một lần: lên lịch chiếu, cho mượn, nhận trả, tạo combo và nhận xe sửa chữa. Gộp chúng chỉ vì cùng có vòng lặp sẽ giảm số nhóm trên giấy nhưng làm bộ khung giải dễ sai.

Đây là mức phân loại thực dụng để chuẩn bị học: đủ gọn để nhận diện, đủ tách biệt để không mất quy tắc quan trọng. Không khẳng định 16 là số nhóm tối thiểu duy nhất có thể có.

## 3. Sáu nhóm đề theo bối cảnh nghiệp vụ

### 3.1. Bảng phạm vi

| Mã bối cảnh | Hệ thống | Các đề | Số đề | Những chức năng thực sự được chọn ở câu 1a |
| --- | --- | --- | --- | --- |
| **LIB** | Thư viện, LibMan | 1–6 | 6 | Tìm tài liệu; đăng ký thẻ; cho mượn; nhận trả; nhập tài liệu; thống kê tài liệu, độc giả, nhà cung cấp |
| **ST** | Siêu thị điện máy, QLST | 7–12 | 6 | Đăng ký thành viên; sửa mặt hàng; tìm hàng; nhập hàng; đặt hàng; duyệt/xuất; thống kê mặt hàng, khách hàng, nhà cung cấp |
| **CINE** | Rạp chiếu phim, CineMan | 13–17 | 5 | Thêm phim; đăng ký thành viên; tìm phim; mua/bán vé; lên lịch chiếu; thống kê phim và khách hàng |
| **REST** | Nhà hàng, RestMan | 18–25 | 8 | Thêm/sửa/tìm món; đặt bàn; đặt món; thanh toán; nhập nguyên liệu; tạo combo; thống kê món, khách hàng, nhà cung cấp |
| **GARA** | Gara ô tô, GaraMan | 26–31 | 6 | Tìm dịch vụ/phụ tùng; đặt lịch hẹn; nhập phụ tùng; nhận xe sửa chữa; thanh toán; thống kê dịch vụ/phụ tùng, khách hàng, nhà cung cấp |
| **SHOP** | Bán hàng bách hóa trực tuyến, ShopMan | 32–37 | 6 | Đăng ký; thêm/tìm hàng; nhập hàng; đặt hàng; duyệt/xuất; theo dõi hóa đơn; thống kê mặt hàng, khách hàng, nhà cung cấp |

Tổng cộng **37 đề**. Đây là phạm vi các use case được câu hỏi lựa chọn; không phải danh sách mọi chức năng có nhắc trong đoạn giới thiệu hệ thống.

### 3.2. Bối cảnh giúp giữ đúng dữ liệu nào?

| Bối cảnh | Đặc điểm phải giữ khi dùng khung chung |
| --- | --- |
| LIB | Thẻ bạn đọc; quan hệ mượn/trả; tài liệu đang mượn; tiền phạt có điều kiện. Phân biệt tài liệu danh mục và bản tài liệu nếu phạm vi đề đòi hỏi |
| ST | Hàng hóa, nhà cung cấp, đơn đặt; nhân viên xử lý và người giao hàng; đơn được đặt khác đơn đã xuất |
| CINE | Phim khác suất chiếu; ghế gắn với phòng và việc bán ghế phải xét suất; đăng ký thành viên khác mua vé |
| REST | Món ăn khác nguyên liệu; bàn đặt khác đơn gọi món; combo là cấu hình thành phần, không phải giao dịch nhập kho |
| GARA | Dịch vụ khác phụ tùng; phiếu tiếp nhận/sửa khác lịch hẹn; phân công nhân viên kỹ thuật; hóa đơn có thể gồm cả dịch vụ và phụ tùng |
| SHOP | Đơn trực tuyến có vòng đời; đặt hàng, duyệt/xuất và xem trạng thái là ba chức năng khác nhau |

Tên hệ thống giúp chọn thuật ngữ và kiểm tra mô hình, nhưng nhóm use case mới là căn cứ chính để chọn khung xử lý.

## 4. Bảng tổng quan 16 nhóm use case

Quy ước:

- **A**: chức năng thứ nhất được nêu ở câu 1a của một đề.
- **B**: chức năng thứ hai được nêu ở câu 1a.
- Ví dụ `21B` là chức năng thứ hai của Đề 21; không phải “câu 1 ý b”.
- Chữ nhỏ sau mã nhóm như `G01a` là biến thể, được giải thích bên dưới.
- “Số lượt” đếm vị trí xuất hiện trong các đề; không phải số chức năng khác nhau về tên.

| Mã nhóm | Nội dung | Các vị trí xuất hiện | Số lượt |
| --- | --- | --- | --- |
| **G01** | Tra cứu và xem chi tiết | 1A, 3A, 5A, 9A, 11A, 15A, 17A, 20A, 21A, 22A, 23A, 24A, 25A, 26A, 28A, 30A, 34A, 36A, 37A | 19 |
| **G02** | Đăng ký hồ sơ/thành viên/thẻ | 2A, 4A, 6A, 7A, 10A, 12A, 14A, 16A, 32A, 35A | 10 |
| **G03** | Thêm mới một đối tượng danh mục | 13A, 18A, 33A | 3 |
| **G04** | Sửa thông tin đối tượng đã có | 8A, 19A | 2 |
| **G05** | Nhập nhiều đối tượng từ nhà cung cấp | 3B, 7B, 21B, 26B, 32B | 5 |
| **G06** | Đặt nhiều dòng hàng/món | 8B, 19B, 33B | 3 |
| **G07** | Duyệt đơn có sẵn và xuất/giao hàng | 9B, 34B | 2 |
| **G08** | Mua/bán vé theo suất và ghế | 13B, 14B | 2 |
| **G09** | Đặt chỗ hoặc lịch hẹn | 18B, 27A, 29A, 31A | 4 |
| **G10** | Tạo lịch chiếu, phân bổ phòng theo thời gian | 15B | 1 |
| **G11** | Cho mượn tài liệu | 1B | 1 |
| **G12** | Nhận trả tài liệu và xử lý phạt nếu có | 2B | 1 |
| **G13** | Chốt/thanh toán giao dịch đã phát sinh | 20B, 28B | 2 |
| **G14** | Tạo combo từ nhiều thành phần | 22B | 1 |
| **G15** | Tiếp nhận sửa chữa và phân công kỹ thuật | 27B | 1 |
| **G16** | Thống kê theo khoảng thời gian và xem sâu | 4B, 5B, 6B, 10B, 11B, 12B, 16B, 17B, 23B, 24B, 25B, 29B, 30B, 31B, 35B, 36B, 37B | 17 |

Tổng **74 lượt = 37 đề × 2 use case**. Mỗi vị trí A/B có đúng một nhóm chính. Một use case có thể sử dụng bước con giống nhóm khác, nhưng không vì thế được tính thêm lần nữa vào tổng này.

## 5. Giải thích chi tiết từng nhóm use case

### 5.1. G01: tra cứu và xem chi tiết

**Hai biến thể phải tách khi làm mẫu:**

| Biến thể | Đối tượng và đề | Dấu hiệu nhận diện |
| --- | --- | --- |
| **G01a: tìm trong danh mục** | Tài liệu: 1, 3, 5; mặt hàng: 9, 11, 34, 36; phim: 15, 17; món ăn: 20–25; dịch vụ, trong mô tả còn có phụ tùng: 26, 28, 30 | Có từ khóa theo tên, danh sách khớp, chọn một đối tượng để xem chi tiết |
| **G01b: theo dõi chứng từ của mình** | Hóa đơn/đơn đang đặt: 37 | Chọn từ danh sách hóa đơn đang đặt; xem chi tiết và trạng thái, không có bước tìm danh mục theo tên được nêu |

**Lý do gộp ở nhóm lớn:** đều chủ yếu đọc và hiển thị dữ liệu, có bước chọn một kết quả để xem sâu, không trực tiếp tạo giao dịch mới.

**Mức dùng lại:** G01a là một trong những nhóm gần nhau nhất về kịch bản và trình tự. Tuy nhiên, đối tượng hiển thị có thể có dữ liệu liên quan khác nhau. G01b chỉ dùng lại phần “danh sách, chọn, chi tiết”; phải có phạm vi dữ liệu của khách hàng và trạng thái giao dịch, nên không dùng nguyên mẫu một entity danh mục.

**Ranh giới:** tìm mặt hàng trong lúc nhập hàng thuộc G05; tìm khách để thanh toán thuộc G13. Chúng là các bước con, không phải toàn bộ chức năng tra cứu độc lập G01.

### 5.2. G02: đăng ký hồ sơ, thành viên hoặc thẻ

| Biến thể | Các đề | Đối tượng |
| --- | --- | --- |
| **G02a: đăng ký làm thẻ** | 2, 4, 6 | Thông tin bạn đọc và thẻ bạn đọc |
| **G02b: đăng ký thành viên** | 7, 10, 12, 14, 16, 32, 35 | Thông tin khách hàng/thành viên trong siêu thị, rạp phim hoặc cửa hàng trực tuyến |

**Dấu hiệu:** người dùng nhập thông tin cá nhân, gửi đăng ký và được báo kết quả tạo mới. Không có một chứng từ nhiều dòng hàng hoặc nhiều đối tượng được chọn lặp lại.

**Lý do gộp:** cùng mục tiêu tạo hồ sơ sử dụng hệ thống; phần tương tác nhập, kiểm tra, ghi nhận và phản hồi tương đối ổn định.

**Phải giữ khác biệt:** đăng ký thẻ có dữ liệu của cả bạn đọc và thẻ theo đề; không tự bỏ thẻ vì mẫu đăng ký khách hàng chỉ có hồ sơ. Đề không nêu tạo tài khoản/mật khẩu thì không mặc định biến mọi đăng ký thành một thiết kế cấp tài khoản giống BTL ExamPTIT.

**Mức dùng lại:** cao trong G02b; giữa G02a và G02b cần điều chỉnh phần dữ liệu. Không đặt tiền điều kiện người đăng ký đã có chính tài khoản/thẻ đang xin tạo.

### 5.3. G03: thêm mới một đối tượng danh mục

**Thành viên:** Đề 13 thêm phim; Đề 18 thêm món ăn; Đề 33 thêm mặt hàng.

**Dấu hiệu:** nhân viên nhập thông tin một đối tượng mới rồi xác nhận lưu; không bắt đầu bằng việc tìm một bản ghi hiện có để sửa.

**Lý do gộp:** cùng thao tác tạo một bản ghi danh mục. Actor vẫn là nhân viên; khác chủ yếu ở cấu trúc thông tin cần điền và điều kiện hợp lệ của loại đối tượng.

**Mức dùng lại:** gần như cùng cấu trúc tương tác. Nhưng thông tin phim, món ăn và mặt hàng không có cùng tập thuộc tính; không giữ nguyên mọi trường rồi chỉ đổi tên lớp.

**Vì sao không gộp hẳn vào G02?** Hai nhóm cùng có thao tác tạo mới, nên sau này dùng được phần kỹ thuật chung. Tuy nhiên, đăng ký hồ sơ có vai trò người dùng/thẻ, còn tạo danh mục có actor và dữ liệu nghiệp vụ khác. Giữ hai mã giúp tránh nhầm khi chọn bộ lớp và quan hệ.

### 5.4. G04: sửa thông tin đối tượng đã có

**Thành viên:** Đề 8 sửa mặt hàng; Đề 19 sửa món ăn.

**Dấu hiệu:** tìm đối tượng theo tên, xác định đúng bản ghi, thay đổi thông tin và lưu cập nhật.

**Lý do gộp:** cùng thao tác cập nhật trên một định danh đã tồn tại. Việc chọn đúng đối tượng trước khi sửa là phần cấu trúc chung quan trọng.

**Mức dùng lại:** rất gần về luồng và trình tự; thay dữ liệu/điều kiện của đối tượng.

**Ranh giới với G03:** cùng là quản lý danh mục nhưng G03 tạo bản ghi mới; G04 phải giữ định danh và cập nhật bản ghi đã có. Không thể xóa bước tìm/chọn chỉ bằng cách đổi tên “thêm” thành “sửa”.

### 5.5. G05: nhập nhiều đối tượng từ nhà cung cấp

| Đề | Đối tượng nhập | Những khác biệt được nêu trong luồng |
| --- | --- | --- |
| 3 | Tài liệu | Có quét/tìm theo mã; thêm mới khi chưa có; nhập số lượng và đơn giá; cuối luồng in và thanh toán |
| 7 | Mặt hàng | Tìm theo tên; thêm mới khi chưa có; nhập số lượng và đơn giá; cuối luồng báo thành công và in hóa đơn, không nêu riêng bước thanh toán |
| 21 | Nguyên liệu | Tìm/chọn và thêm mới khi chưa có; nêu nhập số lượng; cuối luồng in và thanh toán, nhưng không ghi rõ bước nhập đơn giá |
| 26 | Phụ tùng | Tìm/chọn và thêm mới khi chưa có; số lượng, đơn giá; in và thanh toán |
| 32 | Hàng hóa | Tìm/chọn và thêm mới khi chưa có; số lượng, đơn giá; in và thanh toán |

**Dấu hiệu mạnh nhất:** có nhà cung cấp và lặp nhiều dòng nhập; mỗi dòng gắn một đối tượng được nhập với thông tin của lần nhập.

**Lý do gộp:** không chỉ cùng có vòng lặp; cả mục tiêu nhận hàng từ nhà cung cấp, vai trò chứng từ chính/chi tiết và ý nghĩa dữ liệu từng dòng đều gần nhau. Đây là nhóm có giá trị tái sử dụng xuyên bối cảnh cao.

**Phần gần như đổi tên được:** tài liệu, mặt hàng, nguyên liệu và phụ tùng cùng đóng vai trò đối tượng nhập; nhà cung cấp và dòng nhập giữ vai trò tương đương.

**Phần phải điều chỉnh:** cách tìm/quét; đơn vị/số lượng; sự hiện diện của thông tin giá trong đề; bước thanh toán; danh mục nào có quyền thêm mới. Nếu cần bổ sung giả thiết về giá ở Đề 21 thì ghi rõ, không coi đó là câu chữ sẵn có trong đề.

**Không gộp với đặt hàng G06:** đối tác bên nhà cung cấp, chiều nhận hàng và chứng từ nhập khác đơn do khách đặt. Hai nhóm chia sẻ cấu trúc nhiều dòng nhưng không cùng hậu điều kiện và trạng thái.

### 5.6. G06: đặt nhiều dòng hàng hoặc món

| Biến thể | Các đề | Khác biệt cần giữ |
| --- | --- | --- |
| **G06a: giỏ hàng/đơn hàng trực tuyến** | 8, 33 | Tìm hàng, chọn số lượng cho nhiều dòng, xác nhận đơn qua giỏ hàng |
| **G06b: đặt món vào bàn đã đặt** | 19 | Phải tìm bàn đặt theo tên/số điện thoại và chọn bàn đặt của mình trước khi thêm nhiều món |

**Lý do gộp:** người dùng gom nhiều đối tượng và số lượng thành một yêu cầu đặt; có danh sách chi tiết và điểm xác nhận toàn bộ.

**Mức dùng lại:** Đề 8 và 33 rất gần nhau cho use case đặt hàng. Đề 19 dùng lại được phần thêm nhiều dòng nhưng phải giữ quan hệ với bàn đặt, không đổi giỏ hàng thành danh sách món rồi bỏ phần xác định bàn.

**Ranh giới:** lưu đơn đặt chưa đồng nghĩa đã thanh toán hoặc đã xuất kho. Không tự đưa bước thanh toán/in/xuất vào mẫu chỉ vì thấy những bước ấy ở G05, G07 hoặc G13.

### 5.7. G07: duyệt đơn có sẵn và xuất/giao hàng

**Thành viên:** Đề 9 và 34.

**Dấu hiệu:** bắt đầu từ danh sách đơn chưa xuất; chọn một đơn; chọn nhân viên giao hàng; cập nhật trạng thái đã xuất; in và bàn giao hàng cùng chứng từ.

**Lý do gộp:** hai mô tả rất gần nhau cả luồng lẫn vai trò dữ liệu. Đây là một nhóm thích hợp để xây một mẫu đại diện và bảng thay thế thuật ngữ.

**Khác G06:** G06 tạo yêu cầu đặt; G07 xử lý yêu cầu đã có và thay đổi trạng thái. Dù cùng dùng đơn và chi tiết đơn, các form, thông điệp, điều kiện trước/sau khác nhau.

**Điểm cần nhận diện:** người thao tác duyệt không đồng nghĩa người giao hàng. Vai trò nhân viên giao được chọn là dữ liệu phân công; họ chỉ là actor của use case nếu có tương tác trực tiếp được mô tả.

### 5.8. G08: mua/bán vé theo suất và ghế

| Biến thể | Đề | Actor và điểm khác |
| --- | --- | --- |
| **G08a: mua vé trực tuyến** | 13 | Khách hàng tự chọn phim, thời gian, ghế và thực hiện mua |
| **G08b: bán vé tại quầy** | 14 | Nhân viên hỏi/tìm phim và thao tác thay khách |

**Lý do gộp:** lõi nghiệp vụ đều bán quyền sử dụng một ghế tại một lần chiếu cụ thể; đều có lựa chọn phim, thời gian, ghế, thẻ khách hàng nếu có, thanh toán và vé/chứng từ.

**Mức dùng lại:** lõi dữ liệu và đoạn xử lý chọn suất/ghế khá gần. Không chỉ đổi tên actor: giao tiếp ở quầy và giao tiếp trực tuyến có thể làm thay đổi điểm nhận dữ liệu và thành phần triển khai liên quan.

**Không gộp với đặt nhiều hàng:** ghế không phải số lượng hàng tồn thông thường; khả năng sử dụng phụ thuộc suất. Không lấy một mẫu “mặt hàng, số lượng” thay nguyên cho cấu trúc vé.

**Lưu ý phạm vi:** đề nêu mã thẻ nếu có nhưng không quy định một tỷ lệ giảm giá; không tự đặt mức ưu đãi. Cũng không tự thêm cổng thanh toán ngoài hay vòng lặp mua nhiều ghế nếu đề không mô tả hoặc chưa ghi giả thiết.

### 5.9. G09: đặt chỗ hoặc lịch hẹn

| Biến thể | Các đề | Điều thực sự được mô tả |
| --- | --- | --- |
| **G09a: đặt tài nguyên có kiểm tra trống** | 18 | Chọn ngày giờ, tìm bàn trống, chọn bàn, nhập thông tin khách và xác nhận |
| **G09b: ghi nhận lịch hẹn** | 27, 29, 31 | Chọn ngày giờ, nhập thông tin cá nhân và xác nhận; không nêu bước chọn kỹ thuật viên, cầu sửa hoặc thiết bị còn trống |

**Lý do gộp ở mức lớn:** đều ghi nhận nhu cầu của khách vào một thời điểm, kèm thông tin liên hệ và xác nhận.

**Vì sao phải có hai biến thể?** G09a xác định một tài nguyên cụ thể và kiểm tra khả dụng; G09b theo mô tả chỉ ghi lịch hẹn. Nếu ép cùng một hình lớp/ERD, rất dễ bịa tài nguyên cho gara hoặc bỏ mất bàn và kiểm tra trống của nhà hàng.

**Mức dùng lại:** ba lịch hẹn gara gần như cùng cấu trúc. Đặt bàn và lịch hẹn dùng chung cách tổ chức giao tiếp chung, nhưng không nên dùng một mẫu dữ liệu chỉ đổi tên.

### 5.10. G10: tạo lịch chiếu, phân bổ phòng theo thời gian

**Thành viên:** Đề 15B.

**Dấu hiệu:** nhân viên chọn ngày/khung giờ; tìm và chọn phòng rảnh; chọn phim, thêm phim nếu chưa có; tạo lịch chiếu.

**Lý do giữ riêng:** đây là tạo một lần cung cấp dịch vụ của hệ thống. Khách mua vé sau đó chọn lịch đã có, chứ không tạo lịch mới trong G08.

Nó có một đoạn kiểm tra tài nguyên theo thời gian giống đặt bàn G09a, nhưng actor, mục tiêu, quan hệ giữa phim/phòng/lịch và dữ liệu tạo ra khác. Có thể tái sử dụng phần kiểm tra khả dụng khi xây mẫu, không dùng chung toàn bộ bài giải.

### 5.11. G11: cho mượn tài liệu

**Thành viên:** Đề 1B.

**Dấu hiệu:** quét/tìm thẻ độc giả, lặp quét/tìm các tài liệu mượn, xác nhận và in phiếu mượn.

**Lý do giữ riêng:** giao dịch mượn tạo nghĩa vụ trả và trạng thái đang mượn; không phải mua hàng hoặc nhập kho. Đề cũng không yêu cầu nhập giá/số lượng cho từng dòng như G05.

Có thể dùng chung ý tưởng chứng từ có nhiều chi tiết với một số nhóm khác, nhưng cần giữ vai trò người mượn, đối tượng mượn và liên hệ đến lần trả. Nếu đề quản lý từng bản tài liệu, việc định danh từng bản còn làm dữ liệu khác mẫu hàng hóa cộng dồn số lượng.

### 5.12. G12: nhận trả tài liệu và xử lý phạt nếu có

**Thành viên:** Đề 2B.

**Dấu hiệu:** xác định độc giả, lấy danh sách đang mượn, chọn phần đem trả, bổ sung tiền phạt hỏng/chậm nếu có, xác nhận và in phiếu trả.

**Lý do không gộp vào G11:** G11 tạo lần mượn; G12 phải dựa vào nghĩa vụ đang tồn tại và có thể chỉ hoàn tất một phần. Đổi chữ “mượn” thành “trả” không tạo ra được quan hệ với khoản mượn cũ và các nhánh phạt.

**Lý do không gộp vào G13:** có thể thu tiền phạt, nhưng mục tiêu chính vẫn là nhận trả và cập nhật tình trạng mượn. G13 là chốt hóa đơn của giao dịch tiêu dùng/sửa chữa đã phát sinh.

### 5.13. G13: chốt và thanh toán giao dịch đã phát sinh

| Biến thể | Đề | Phạm vi |
| --- | --- | --- |
| **G13a: nhà hàng** | 20 | Tìm/chọn bàn đặt, xem hóa đơn các món đã gọi, xác nhận, in và nhận tiền |
| **G13b: gara** | 28 | Tìm/chọn khách, xem các dịch vụ và phụ tùng đã dùng, có thể bổ sung nếu cần, xác nhận, in và nhận tiền |

**Lý do gộp:** đều không khởi tạo danh sách mua mới từ đầu; chúng lấy phần sử dụng đã phát sinh, kiểm tra/chốt chứng từ và nhận thanh toán.

**Mức dùng lại:** khá cao ở phần điều phối chốt giao dịch, nhưng phải thay đúng đường tìm giao dịch, thành phần hóa đơn và quyền bổ sung trước khi chốt. Hóa đơn gara có cả dịch vụ/phụ tùng, nên không bắt buộc có cùng số loại chi tiết với hóa đơn món ăn.

Không áp dụng mẫu này cho mọi chữ “thanh toán”: thanh toán nhà cung cấp trong G05 là bước cuối của nghiệp vụ nhập; mua vé G08 có ràng buộc suất/ghế; trả tài liệu G12 có nghĩa vụ mượn và phạt.

### 5.14. G14: tạo combo từ nhiều thành phần

**Thành viên:** Đề 22B.

**Dấu hiệu:** tạo combo mới, lặp tìm/chọn các món muốn đưa vào combo, xác nhận lưu cấu hình.

**Lý do giữ riêng:** danh sách được tạo là định nghĩa thành phần một sản phẩm/combo, không phải một lần đặt mua hoặc sử dụng món của khách. Quan hệ giữa combo và món có thể được tái sử dụng qua nhiều lần bán.

Có thể dùng lại thao tác thêm nhiều đối tượng vào danh sách từ các nhóm khác. Không sao chép nhân viên/khách mua, ngày giao dịch, trạng thái đã thanh toán hoặc số lượng/đơn giá từng lần mua chỉ vì có vòng lặp. Đề này không nêu các thông tin đó cho từng dòng combo.

### 5.15. G15: tiếp nhận sửa chữa và phân công kỹ thuật

**Thành viên:** Đề 27B.

**Dấu hiệu:** tìm/chọn khách, thêm khách nếu chưa có, lặp chọn dịch vụ/phụ tùng cần dùng, chọn nhân viên kỹ thuật rồi xác nhận.

**Lý do giữ riêng:** ngoài phần nhiều dòng, còn có hai loại đối tượng phục vụ khác nhau và bước phân công người thực hiện. Kết quả là tiếp nhận công việc sửa chữa, không phải hóa đơn đã nhận tiền hoặc lịch hẹn của khách.

Không tự thêm bước thanh toán vào chức năng này vì đó là nhiệm vụ G13b. Đề 27A là đặt lịch hẹn; 27B là nhận xe vào sửa. Hai use case trong chính một đề đã thuộc hai nhóm khác nhau.

### 5.16. G16: thống kê theo thời gian và xem sâu

**Thành viên:** 17 vị trí B liệt kê ở mục 4; phân nhánh đầy đủ ở mục 6.

**Dấu hiệu:** có khoảng ngày bắt đầu/kết thúc, danh sách đối tượng kèm chỉ tiêu tổng hợp, chọn đối tượng để xem các lần phát sinh và có thể đi tiếp đến chứng từ.

**Lý do gộp ở nhóm lớn:** cách tổ chức giao diện và tương tác tổng hợp rồi xem sâu rất lặp lại giữa các bối cảnh.

**Không thể chỉ đổi tên:** “đếm lượt”, “tổng số lượng” và “doanh thu” là ba loại chỉ tiêu khác nhau. Thống kê phim có thêm mức suất chiếu, thống kê khách cần gắn giao dịch với người, thống kê nhà cung cấp cần dữ liệu phía nhập.

Vì vậy, G16 phải được phân nhánh trước khi viết công thức giải. Một mẫu thống kê duy nhất chỉ đổi tên sẽ dễ sai cả dữ liệu nguồn, phương thức tính lẫn số màn hình/đối tượng tương tác.

## 6. Phân nhánh riêng cho nhóm thống kê

### 6.1. Năm nhánh theo đối tượng và chỉ tiêu

| Mã | Nội dung thống kê | Các đề | Số lượt | Vì sao tách nhánh? |
| --- | --- | --- | --- | --- |
| **G16a** | Tài liệu theo số lần mượn | 4 | 1 | Gom theo tài liệu; chỉ tiêu là lần được mượn, dữ liệu nguồn ở hoạt động mượn |
| **G16b** | Độc giả theo số lần mượn | 5 | 1 | Gom theo người mượn; một lượt người mượn có thể chứa nhiều tài liệu, không mặc định đếm giống G16a |
| **G16c** | Nhà cung cấp theo lượng nhập | 6, 11, 25, 31, 37 | 5 | Dữ liệu phía nhập; phân biệt lượng đối tượng nhập với số phiếu hoặc tiền nhập |
| **G16d** | Đối tượng cung cấp/bán theo doanh thu | 10, 16, 23, 29, 35 | 5 | Gom theo mặt hàng, phim, món ăn hoặc dịch vụ/phụ tùng; cần xác định phần doanh thu thuộc đúng đối tượng |
| **G16e** | Khách hàng theo doanh thu | 12, 17, 24, 30, 36 | 5 | Gom theo khách; dữ liệu nguồn là các giao dịch của khách, không phải chỉ dữ liệu danh mục |

Tổng năm nhánh: **17 lượt**. Chỉ tiêu của từng nhánh là yếu tố phân loại, chưa phải công thức tính được triển khai trong tài liệu này.

### 6.2. G16c: nhà cung cấp theo lượng nhập

| Đề | Bối cảnh | Đối tượng được nhập |
| --- | --- | --- |
| 6 | Thư viện | Tài liệu |
| 11 | Siêu thị | Mặt hàng |
| 25 | Nhà hàng | Nguyên liệu |
| 31 | Gara | Phụ tùng |
| 37 | Cửa hàng trực tuyến | Hàng hóa |

**Lý do nhóm này rất gần nhau:** cùng đi từ nhà cung cấp sang lịch sử các lần nhập, rồi xem chứng từ nhập tương ứng. Cấu trúc nhà cung cấp, lần nhập và các chi tiết nhập có vai trò tương đương dù tên đối tượng khác.

**Phải phân biệt:** lượng nhập khác số lần nhập và khác số tiền thanh toán. Không chỉ thay nhãn “doanh thu” thành “số lượng” trên giao diện mà giữ phương thức tính và dữ liệu nguồn cũ.

Nếu đối tượng nhập có đơn vị đo khác nhau, cách tổng hợp phải theo ngữ nghĩa của đề hoặc giả thiết được nêu, không tự đặt quy đổi giữa các đơn vị khác loại.

### 6.3. G16d: đối tượng theo doanh thu

| Đề | Đối tượng tổng hợp | Mức xem sâu được mô tả trong đề | Điều làm biến thể khác nhau |
| --- | --- | --- | --- |
| 10, 35 | Mặt hàng | Mặt hàng → các lần giao dịch | Đề dừng ở thống kê các lần giao dịch, không nêu thêm lần nhấn để mở hóa đơn |
| 16 | Phim | Phim → các suất chiếu → hóa đơn bán vé của suất | Có mức suất chiếu ở giữa, không được bỏ |
| 23 | Món ăn | Món → các lần được gọi → hóa đơn tương ứng | Doanh thu thuộc món trong các lần gọi, không phải mọi món khác trên cùng hóa đơn |
| 29 | Dịch vụ/phụ tùng | Đối tượng → các lần được dùng → hóa đơn tương ứng | Cần xác định đang thống kê dịch vụ, phụ tùng hay hai lựa chọn; không ép hai loại thành một hàng hóa đồng nhất |

Đề 10 và 35 là cặp đáng dùng chung mẫu trong nhánh này. Đề 16 cần biến thể riêng về mức xem sâu và dữ liệu; không chỉ đổi `MatHang` thành `Phim`.

**Điểm phải giữ khi nhận diện:** hóa đơn có thể chứa nhiều đối tượng. Doanh thu của một đối tượng không tự động bằng toàn bộ giá trị mọi hóa đơn có chứa đối tượng đó. Đây là khác biệt có thể làm thay đổi dữ liệu và phương thức, không chỉ tên tiêu đề.

### 6.4. G16e: khách hàng theo doanh thu

| Đề | Bối cảnh | Mức xem sâu được nêu |
| --- | --- | --- |
| 12 | Siêu thị | Khách hàng → các lần giao dịch |
| 17 | Rạp phim | Khách hàng → các lần giao dịch |
| 24 | Nhà hàng | Khách hàng → các lần gọi → hóa đơn |
| 30 | Gara | Khách hàng → các lần đến sửa xe → hóa đơn chi tiết |
| 36 | Cửa hàng trực tuyến | Khách hàng → các lần mua → hóa đơn chi tiết |

**Lý do gộp:** đều lấy khách làm đối tượng tổng hợp rồi mở lịch sử giao dịch của khách. Phần tương tác chung có thể tái sử dụng.

**Giới hạn:** nội dung một lần giao dịch và quan hệ chi tiết khác theo bối cảnh; không lấy cấu trúc hóa đơn vé thay nguyên cho hóa đơn có dịch vụ và phụ tùng. Điểm dừng xem sâu ở Đề 12/17 cũng không được coi là có đúng số bước như Đề 24/30/36.

### 6.5. Hai nhánh đếm lượt của thư viện

G16a và G16b cùng khai thác lịch sử mượn, nhưng trục tổng hợp khác nhau:

- G16a hỏi đối tượng tài liệu được mượn bao nhiêu lần.
- G16b hỏi một độc giả mượn bao nhiêu lần.

Một lần mượn của độc giả có thể chứa nhiều tài liệu. Vì vậy, không mặc định hai câu đều dùng cùng một phép đếm số dòng chi tiết. Khi xây công thức ở bước sau, phải xác định rõ một “lần” theo đúng đơn vị nghiệp vụ.

Chúng có thể dùng cùng cách bố trí “khoảng ngày, danh sách tổng hợp, lịch sử, phiếu”, nhưng đối tượng nhóm, điều kiện và vị trí lấy dữ liệu không hoàn toàn giống.

### 6.6. Ba thông tin phải đọc cùng tên “thống kê”

```text
Nhánh thống kê = đối tượng được xếp danh sách
               + chỉ tiêu cần tính
               + mức chi tiết phải đi tới.
```

Ví dụ, “phim, doanh thu, đi qua suất chiếu đến hóa đơn” và “mặt hàng, doanh thu, đến các lần giao dịch” cùng thuộc G16d nhưng không cùng biến thể đầy đủ. Đây là thông tin cần ghi cạnh mã nhóm để chọn đúng mẫu sau này.

## 7. Bảng nhận diện đầy đủ 37 đề

Tên chức năng trong bảng được chuẩn hóa dấu và cách viết cho dễ đọc, không thay đổi ý nghĩa yêu cầu. Với các chỗ mô tả chưa khớp nhau, bảng giữ ghi chú và phân tích ở mục 11.

**Cách tra:** tìm số đề, đọc hai mã nhóm, sau đó xem biến thể của từng mã. Số trang PDF của một đề trong file hiện tại bằng **số đề + 1**, vì trang đầu là phần cấu trúc và thang điểm.

### 7.1. Thư viện, Đề 1–6

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **1** | 2 | **G01a**: Bạn đọc tìm thông tin tài liệu | **G11**: Nhân viên cho bạn đọc mượn tài liệu |
| **2** | 3 | **G02a**: Bạn đọc đăng ký làm thẻ bạn đọc | **G12**: Nhân viên nhận trả tài liệu |
| **3** | 4 | **G01a**: Bạn đọc tìm thông tin tài liệu | **G05**: Nhân viên nhập tài liệu từ nhà cung cấp |
| **4** | 5 | **G02a**: Bạn đọc đăng ký làm thẻ bạn đọc | **G16a**: Quản lý thống kê tài liệu theo số lần mượn |
| **5** | 6 | **G01a**: Bạn đọc tìm thông tin tài liệu | **G16b**: Quản lý thống kê độc giả theo số lần mượn |
| **6** | 7 | **G02a**: Bạn đọc đăng ký làm thẻ bạn đọc | **G16c**: Quản lý thống kê nhà cung cấp theo số lượng nhập |

### 7.2. Siêu thị điện máy, Đề 7–12

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **7** | 8 | **G02b**: Khách hàng đăng ký thành viên | **G05**: Nhân viên nhập hàng từ nhà cung cấp |
| **8** | 9 | **G04**: Nhân viên sửa thông tin mặt hàng | **G06a**: Khách hàng đặt hàng trực tuyến |
| **9** | 10 | **G01a**: Khách hàng tìm kiếm mặt hàng | **G07**: Nhân viên duyệt đơn và xuất kho |
| **10** | 11 | **G02b**: Khách hàng đăng ký thành viên | **G16d**: Quản lý thống kê mặt hàng theo doanh thu |
| **11** | 12 | **G01a**: Khách hàng tìm kiếm mặt hàng | **G16c**: Quản lý thống kê nhà cung cấp theo số lượng hàng nhập |
| **12** | 13 | **G02b**: Khách hàng đăng ký thành viên | **G16e**: Quản lý thống kê khách hàng theo doanh thu |

### 7.3. Rạp chiếu phim, Đề 13–17

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **13** | 14 | **G03**: Nhân viên thêm thông tin phim | **G08a**: Khách hàng mua vé trực tuyến |
| **14** | 15 | **G02b**: Khách hàng đăng ký thành viên | **G08b**: Nhân viên bán vé tại quầy |
| **15** | 16 | **G01a**: Khách hàng tìm kiếm thông tin phim | **G10**: Nhân viên lên lịch chiếu |
| **16** | 17 | **G02b**: Khách hàng đăng ký thành viên | **G16d**: Nhân viên thống kê phim theo doanh thu |
| **17** | 18 | **G01a**: Khách hàng tìm kiếm thông tin phim | **G16e**: Nhân viên thống kê khách hàng theo doanh thu |

### 7.4. Nhà hàng, Đề 18–25

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **18** | 19 | **G03**: Nhân viên thêm thông tin món ăn | **G09a**: Khách hàng đặt bàn trực tuyến |
| **19** | 20 | **G04**: Nhân viên sửa thông tin món ăn | **G06b**: Khách hàng đặt món trực tuyến |
| **20** | 21 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G13a**: Nhân viên nhận thanh toán tại nhà hàng |
| **21** | 22 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G05**: Nhân viên nhập nguyên liệu |
| **22** | 23 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G14**: Nhân viên lên menu combo |
| **23** | 24 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G16d**: Nhân viên thống kê món ăn theo doanh thu |
| **24** | 25 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G16e**: Nhân viên thống kê khách hàng theo doanh thu |
| **25** | 26 | **G01a**: Khách hàng tìm kiếm thông tin món ăn | **G16c**: Nhân viên thống kê nhà cung cấp theo số lượng hàng nhập |

### 7.5. Gara ô tô, Đề 26–31

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **26** | 27 | **G01a**: Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | **G05**: Nhân viên nhập phụ tùng |
| **27** | 28 | **G09b**: Khách hàng đặt lịch hẹn trực tuyến | **G15**: Nhân viên nhận xe vào sửa |
| **28** | 29 | **G01a**: Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | **G13b**: Nhân viên nhận thanh toán tại gara |
| **29** | 30 | **G09b**: Khách hàng đặt lịch hẹn trực tuyến | **G16d**: Nhân viên thống kê dịch vụ/phụ tùng theo doanh thu |
| **30** | 31 | **G01a**: Khách hàng tìm kiếm thông tin dịch vụ; mô tả còn nhắc phụ tùng | **G16e**: Nhân viên thống kê khách hàng theo doanh thu |
| **31** | 32 | **G09b**: Khách hàng đặt lịch hẹn trực tuyến | **G16c**: Nhân viên thống kê nhà cung cấp theo lượng nhập |

### 7.6. Bán hàng trực tuyến, Đề 32–37

| Đề | Trang PDF | Use case A và nhóm | Use case B và nhóm |
| --- | --- | --- | --- |
| **32** | 33 | **G02b**: Khách hàng đăng ký thành viên | **G05**: Nhân viên nhập hàng hóa |
| **33** | 34 | **G03**: Nhân viên thêm thông tin mặt hàng | **G06a**: Khách hàng đặt mua hàng trực tuyến |
| **34** | 35 | **G01a**: Khách hàng tìm kiếm mặt hàng | **G07**: Nhân viên duyệt đơn và xuất kho |
| **35** | 36 | **G02b**: Khách hàng đăng ký thành viên | **G16d**: Quản lý thống kê mặt hàng theo doanh thu |
| **36** | 37 | **G01a**: Khách hàng tìm kiếm mặt hàng | **G16e**: Nhân viên thống kê khách hàng theo doanh thu |
| **37** | 38 | **G01b**: Khách hàng tra cứu thông tin và trạng thái hóa đơn đang đặt | **G16c**: Nhân viên thống kê nhà cung cấp theo lượng nhập |

## 8. Những đề gần nhau và những trường hợp không nên gộp

### 8.1. Những cặp có giá trị dùng lại cao

| Đề/cặp use case | Điểm giống đã xác nhận | Mức dùng lại và điều cần kiểm tra |
| --- | --- | --- |
| **Đề 9 và 34** | Đều G01a + G07: tìm mặt hàng; duyệt đơn chưa xuất, chọn người giao, đổi trạng thái, in/bàn giao | Rất gần cả hai chức năng, là một trong những cặp thuận lợi nhất để dùng chung khung toàn đề |
| **Đề 10 và 35** | Đều G02b + G16d với mặt hàng theo doanh thu; mô tả hai luồng rất gần nhau | Có thể xây một cặp mẫu đại diện, thay thuật ngữ hệ thống và kiểm tra tên vai trò/dữ liệu |
| **Đề 7 và 32** | Đều G02b + G05: đăng ký khách; nhập hàng từ nhà cung cấp với nhiều dòng | Rất gần; riêng bước thanh toán ở cuối luồng nhập không được nêu giống nhau, cần ghi thành khác biệt |
| **8B và 33B** | Đều G06a, đặt nhiều mặt hàng qua giỏ hàng rồi xác nhận đơn | Dùng chung khung use case đặt hàng tốt; không suy ra toàn bộ Đề 8 và 33 giống nhau vì 8A là sửa, 33A là thêm |
| **27A, 29A, 31A** | Cùng lịch hẹn gara G09b với mô tả gần như lặp lại | Có thể dùng cùng mẫu cho use case A, nhưng các use case B thuộc ba nhánh khác nhau |
| **3B, 7B, 21B, 26B, 32B** | Cùng nhập từ NCC, danh mục đối tượng nhập và các dòng nhập | Có giá trị tái sử dụng cao xuyên bối cảnh, kèm các biến thể được nêu ở mục 5.5 |
| **6B, 11B, 25B, 31B, 37B** | Cùng nhà cung cấp theo lượng nhập và xem lịch sử đến chứng từ | Gần nhau trong G16c; vẫn phải đổi đúng đối tượng nhập và chỉ tiêu |

Các cặp trong bảng là gợi ý chọn mẫu đại diện, không phải xác nhận rằng một bản code/ERD đã làm cho một đề sẽ nguyên vẹn đúng cho đề còn lại.

### 8.2. Cùng cặp nhóm nhưng quan hệ giữa hai use case khác

Đây là điểm quan trọng nhất khi chuyển từ “mẫu từng use case” sang “mẫu cả đề”, đặc biệt cho ERD chung ở câu 4a và gói lớp chung.

| Các đề | Cặp nhóm | Dữ liệu của use case A liên quan B thế nào? | Kết luận |
| --- | --- | --- | --- |
| 3 | G01a + G05 | A tìm tài liệu, B nhập chính loại tài liệu đó | Đối tượng tra cứu là đối tượng nhập, có lớp danh mục dùng chung rõ ràng |
| 21 | G01a + G05 | A tìm món ăn, B nhập nguyên liệu | Món ăn và nguyên liệu là hai loại đối tượng; không đổi tên một lớp chung của Đề 3 là đủ |
| 26 | G01a + G05 | A được gọi là tìm dịch vụ, mô tả còn nhắc phụ tùng; B nhập phụ tùng | Cần chốt phạm vi A; không coi dịch vụ là phụ tùng nhập kho |
| 11 | G01a + G16c | A tìm mặt hàng, B thống kê NCC từ dữ liệu nhập mặt hàng | Đối tượng tra cứu có thể dùng chung với đối tượng của chi tiết nhập |
| 25 | G01a + G16c | A tìm món ăn, B thống kê NCC theo nguyên liệu nhập | Không phải cùng đối tượng; không tự tạo quan hệ công thức món-nguyên liệu nếu hai chức năng đang xét không cần hoặc đề không cung cấp |

**Hệ quả:** hai đề có thể dùng lại mẫu kịch bản và trình tự của từng use case rất tốt, nhưng ERD gộp vẫn cần xem lại danh sách lớp chung. Số bảng của cả đề không được suy ra chỉ từ cặp mã nhóm.

Tương tự, ở Đề 7/32, khách đăng ký và nhà cung cấp hàng nhập là hai vai trò khác nhau. Không nối khách với phiếu nhập một cách tùy tiện chỉ vì muốn hai nửa ERD phải liên thông.

### 8.3. Những cặp dễ bị gộp nhầm

| Nhìn bề ngoài giống nhau | Vì sao không dùng nguyên một mẫu? |
| --- | --- |
| 13B mua vé và 15B lên lịch chiếu | Một bên chọn suất/ghế đã có để bán; bên kia tạo lịch và phân bổ phòng |
| 18B đặt bàn và 27A đặt lịch gara | Nhà hàng có chọn bàn trống cụ thể; lịch gara theo mô tả không nêu bước chọn tài nguyên |
| 8B đặt hàng và 9B duyệt/xuất | Một bên tạo đơn; bên kia xử lý đơn đã có và đổi trạng thái |
| 9B duyệt/xuất và 37A theo dõi hóa đơn | Một bên ghi cập nhật; bên kia chỉ đọc trạng thái/chứng từ thuộc khách |
| 19B đặt món và 22B tạo combo | Đặt món là nhu cầu của khách trong lần đặt; combo là định nghĩa tập thành phần dùng lại |
| 1B cho mượn và 2B nhận trả | Tạo khoản mượn khác hoàn tất nghĩa vụ cũ; trả có thể một phần và phát sinh phạt |
| 27B nhận xe và 28B thanh toán gara | Tiếp nhận/chọn công việc/phân công khác lấy sử dụng đã phát sinh để chốt tiền |
| 10B/35B thống kê mặt hàng và 16B thống kê phim | Cùng doanh thu nhưng phim đi qua cấp suất chiếu, cấu trúc dữ liệu và độ sâu tương tác khác |
| 6B thống kê lượng nhập và 11B nếu đọc theo chữ “doanh thu” ở một bước | Hai chỉ tiêu không tương đương; Đề 11 cần xử lý mâu thuẫn nguồn thay vì đổi nhánh theo một chữ đơn lẻ |

### 8.4. Những nhóm chỉ nên chia sẻ đoạn xử lý

- **G02 và G03:** chia sẻ kỹ thuật tạo một đối tượng, nhưng không cùng ý nghĩa hồ sơ/danh mục.
- **G05, G06, G11, G14, G15:** đều có ý tưởng gom nhiều đối tượng; khác đối tác, dữ liệu từng dòng, loại quan hệ và kết quả giao dịch.
- **G08, G09a, G10:** đều có yếu tố thời gian/tài nguyên; khác bán một chỗ ở suất đã có, đặt chỗ cho khách và lập lịch cung cấp tài nguyên.
- **G05, G08, G12, G13:** có thể liên quan thanh toán; thanh toán là một đoạn, không đại diện cho cùng toàn bộ nghiệp vụ.

Những đoạn chung này có thể giúp xây thư viện thành phần của mẫu sau này. Chúng chưa đủ để biến các nhóm trên thành một nhóm duy nhất dùng cùng mọi biểu đồ.

## 9. Mức dùng lại được ở từng câu thi

| Phần thi | Điều thường dùng lại tốt trong một nhóm | Điều không được chỉ đổi tên |
| --- | --- | --- |
| **Câu 1a: use case phân rã** | Vai trò các phần việc chính, kiểu quan hệ bắt buộc hoặc có điều kiện | Actor, điều kiện mở rộng, những bước thực sự có trong đề; không tự bắt mọi nhóm phải có cùng số ellipse |
| **Câu 1b: kịch bản** | Bố cục sáu mục, tổ chức phản hồi, đoạn lặp/chọn/xác nhận tương đương | Tiền/hậu điều kiện, điểm bắt đầu, trạng thái cuối, ngoại lệ và điểm xem sâu |
| **Câu 2: lớp thực thể** | Các vai trò dữ liệu tương đương trong cùng biến thể, ví dụ chứng từ nhập và chi tiết nhập | Entity bổ sung, các loại đối tượng khác nhau, lịch sử liên quan, bội số và thuộc tính có nghĩa riêng |
| **Câu 3a: trình tự** | Các vai trò form/controller/entity và thứ tự tương tác của lõi chung | Thêm/tách đối tượng, actor thao tác, nhánh tùy chọn, tầng xem sâu và xử lý cập nhật |
| **Câu 3b: lớp thiết kế** | Cách chia view/controller/entity, kiểu trách nhiệm phương thức | Chữ ký, tham số, collection, kiểu giá trị và các phương thức nhận message cụ thể |
| **Câu 4a: ERD** | Quy tắc ánh xạ, cấu trúc một-nhiều hoặc bảng chi tiết thật sự tương đương | Số bảng, quan hệ dùng chung của hai use case, khóa/ràng buộc và dữ liệu không cùng loại |
| **Câu 4b: Java** | Kỹ thuật khai báo, tham chiếu, danh sách và khung vai trò các lớp | Mọi kiểu/tên/tham số phải khớp thiết kế; hành vi và điều kiện nghiệp vụ không đổi theo tên được |
| **Câu 5a: gói** | Hình tổ chức view/controller/entity và hướng phụ thuộc theo thiết kế | Danh sách lớp thực tế; lớp chung của hai use case phải gộp đúng |
| **Câu 5b: triển khai** | Khung hệ thống J2EE ba tầng có thể dùng chung ở nhiều nhóm | Loại máy khách/thiết bị, nơi chạy phần mềm và tích hợp thật sự cần; không đổi kiến trúc chỉ vì đổi tên nghiệp vụ |

### 9.1. Riêng câu 4 không nên ấn định số lớp/bảng ngay khi nhận nhóm

Một use case tìm danh mục có thể khá gọn. Tìm chứng từ lại cần chi tiết và các bên liên quan. Một giao dịch gara có cả dịch vụ và phụ tùng có thể cần mô hình khác giao dịch chỉ có một loại mặt hàng.

Khi ghép hai use case, cùng một lớp có thể được dùng ở cả hai; cũng có thể hai lớp mang vai trò gần nhau nhưng khác loại đối tượng và phải giữ riêng. Chỉ sau khi chốt dữ liệu chung mới quyết định được tập entity và ERD của cả đề.

Vì vậy, công thức sau này nên ghi **vai trò lớp và điều kiện thêm/bớt**, không chỉ ghi “nhóm này luôn có đúng n lớp/n bảng”.

### 9.2. Riêng câu 5 có thể dùng lại rộng hơn nhóm nghiệp vụ

Kiến trúc J2EE ba tầng không gắn riêng với nhóm mua vé hay nhóm nhập hàng. Nếu điều kiện triển khai giống nhau, khung client, application server và database server có thể dùng cho nhiều bối cảnh.

Biểu đồ gói phụ thuộc tập lớp của hai use case. Biểu đồ triển khai phụ thuộc phần mềm chạy ở đâu, không phụ thuộc việc hai luồng có cùng số bước hay không.

Hai use case khác nhóm không tự làm phát sinh hai deployment riêng. Đây vẫn là điểm cần phân biệt theo giải thích ở tài liệu hướng dẫn chung, nhất là phần lời thầy dặn bạn đã ghi chưa chắc ở câu 5b.

## 10. Cách nhận diện nhóm khi nhìn một đề

### 10.1. Đọc chức năng được hỏi, không chỉ đọc bối cảnh

Thực hiện lần lượt:

1. Khoanh hai chức năng ở câu 1a.
2. Với mỗi chức năng, xác định hành động chính và kết quả cuối.
3. Đối chiếu bảng nhận diện dưới đây để chọn nhóm.
4. Kiểm tra biến thể, actor, chỉ tiêu và điểm xem sâu nếu có.
5. Kiểm tra đối tượng/lớp nào dùng chung giữa hai use case.

Đây là quy trình chọn nhóm, không phải các bước trả lời đủ năm câu.

### 10.2. Dấu hiệu nhận diện nhanh

| Nếu đoạn mô tả chủ yếu nói về… | Nhóm cần xem |
| --- | --- |
| Nhập từ khóa, danh sách kết quả, chọn để xem chi tiết | G01a |
| Chọn hóa đơn đang đặt để xem chi tiết và trạng thái | G01b |
| Khách/bạn đọc đăng ký hồ sơ hoặc thẻ | G02; kiểm tra có thẻ riêng không |
| Nhân viên thêm phim/món/mặt hàng mới | G03 |
| Tìm bản ghi đã có rồi thay đổi thông tin | G04 |
| Nhà cung cấp, nhiều dòng đối tượng nhập, số lượng/giá | G05 |
| Nhiều mặt hàng/món, số lượng, giỏ hàng hoặc bàn đã đặt | G06; kiểm tra biến thể hàng hay món |
| Đơn chưa xuất, chọn người giao, đổi trạng thái đã xuất | G07 |
| Phim, giờ/suất, ghế, thanh toán và vé | G08; kiểm tra khách tự mua hay nhân viên bán |
| Khách chọn ngày giờ để đặt chỗ/hẹn | G09; kiểm tra có chọn tài nguyên trống không |
| Nhân viên chọn ngày giờ, phòng rảnh, phim để tạo lịch | G10 |
| Thẻ độc giả và các tài liệu bắt đầu cho mượn | G11 |
| Danh sách đang mượn, chọn trả, phạt nếu có | G12 |
| Giao dịch đã dùng, xem/chốt hóa đơn và nhận tiền | G13 |
| Định nghĩa combo bằng cách chọn nhiều món | G14 |
| Nhận xe, chọn dịch vụ/phụ tùng, phân công kỹ thuật | G15 |
| Khoảng ngày, danh sách có chỉ tiêu, xem lịch sử | G16; đọc đủ đối tượng, chỉ tiêu và độ sâu |

### 10.3. Nhận diện xong, ghi thêm một dòng về dữ liệu chung

Ví dụ nhận diện, chưa phải công thức giải:

```text
Đề 3:
LIB | A = G01a | B = G05
Đối tượng được tìm ở A là đối tượng nhập ở B.

Đề 21:
REST | A = G01a | B = G05
A tìm món ăn, B nhập nguyên liệu; không coi là cùng một danh mục.

Đề 16:
CINE | A = G02b | B = G16d
Biến thể thống kê: phim, doanh thu, có mức suất chiếu trước hóa đơn.

Đề 27:
GARA | A = G09b | B = G15
Đặt lịch và tiếp nhận sửa là hai việc khác; có thể có dữ liệu khách chung,
nhưng đề không nói mọi lần tiếp nhận bắt buộc phải bắt đầu từ một lịch đã đặt.
```

Một dòng kiểm tra dữ liệu này giúp ngăn sai sót lớn khi gộp ERD và các lớp dùng chung.

## 11. Những chỗ phải đọc cẩn thận trong ngân hàng

### 11.1. Đề 11: số lượng nhập hay doanh thu?

Tên chức năng trong đoạn mô tả và câu 1a chọn **nhà cung cấp theo số lượng hàng nhập**. Một bước ở giữa lại ghi chọn thống kê nhà cung cấp “theo doanh thu”.

Trong bản phân loại này, Đề 11B thuộc **G16c, lượng nhập**, dựa trên yêu cầu câu 1a và tên chức năng. Ghi chú mâu thuẫn được giữ lại; không chuyển đề sang nhánh doanh thu chỉ vì một bước diễn đạt chưa thống nhất. Khi làm một đề thực tế có chỉnh sửa, đọc lại bản được phát.

### 11.2. Đề 26, 28, 30: dịch vụ hay cả dịch vụ và phụ tùng?

Câu 1a gọi chức năng A là tìm thông tin dịch vụ, nhưng mô tả tìm kiếm nhắc “dịch vụ/phụ tùng”. Phân loại hành vi vẫn rõ là **G01a**, song phạm vi entity chưa thể coi hai tên là một đối tượng.

Khi làm mẫu sau này, cần ghi rõ đang theo phạm vi dịch vụ ở tên câu hỏi hay hỗ trợ cả hai theo mô tả. Nếu hỗ trợ cả hai, phải giữ sự khác biệt dữ liệu/nghiệp vụ; không nhập kho dịch vụ như phụ tùng vật lý.

### 11.3. Đề 21: không nêu rõ bước nhập đơn giá

Đề 21B nằm trong G05 vì có nhà cung cấp, lặp nguyên liệu và tạo chứng từ nhập. Tuy nhiên, luồng chỉ ghi nhập số lượng trước khi xác nhận, in và thanh toán.

Một bộ khung có trường giá cần chú thích cách có giá hoặc giả thiết bổ sung, không khẳng định mọi đề trong G05 đều ghi nguyên văn “nhập số lượng và đơn giá”.

### 11.4. Đăng ký và câu mở đầu “sau khi đăng nhập”

Nhiều đề có câu giới thiệu chung về đăng nhập nhưng lại hỏi chức năng đăng ký. Không dùng câu chung đó để đặt điều kiện vòng tròn “phải có chính tài khoản đang đăng ký”. Phân nhóm G02 dựa trên chức năng đăng ký, còn xác thực phải được xử lý phù hợp phạm vi đề thực tế.

### 11.5. Các điểm không nên tự thêm từ một đề sang đề khác

- Gọi là đặt lịch gara chưa có nghĩa đề đã yêu cầu tìm cầu sửa/kỹ thuật viên còn trống.
- Có thẻ thành viên chưa có nghĩa đề đã cho tỷ lệ giảm giá.
- Có thanh toán trực tuyến chưa đủ để khẳng định một cổng thanh toán ngoài cụ thể đã được yêu cầu.
- Có giao dịch nhiều dòng chưa có nghĩa tất cả nhóm đều nhập số lượng và đơn giá; mượn tài liệu, tạo combo và tiếp nhận sửa chữa được mô tả khác nhau.
- Có thống kê chưa có nghĩa điểm cuối luôn là một màn hình chi tiết hóa đơn; phải đọc độ sâu được nêu.
- Có đặt hàng chưa có nghĩa được bỏ qua duyệt rồi tự chuyển sang đã xuất.
- Cùng nhà hàng chưa bắt buộc mọi bài trong phạm vi hai use case phải vẽ đầy đủ công thức chế biến món-nguyên liệu.

Những điều này không cấm bổ sung giả thiết hợp lý. Chúng yêu cầu phân biệt phần đề đã nêu với phần thiết kế bạn tự chọn, đặc biệt khi chuẩn bị một mẫu để dùng lại cho nhiều đề.

## 12. Thứ tự xây dựng bộ khung giải ở bước tiếp theo

### 12.1. Ưu tiên phần lặp nhiều trước

Bốn nhóm G01, G02, G05 và G16 chiếm **51 trong 74 lượt use case**. Đây là cơ sở ưu tiên ôn theo tần suất trong ngân hàng, không phải dự đoán xác suất bốc đề hay điểm số được bảo đảm.

Khi xây mẫu vẫn phải tách các biến thể; 51 lượt không có nghĩa chỉ cần bốn bài giải cố định.

| Ưu tiên | Phần nên chuẩn bị | Mẫu đại diện để nghiên cứu sau này |
| --- | --- | --- |
| 1 | Tra cứu và tạo/cập nhật dữ liệu đơn giản | G01a từ 3A, G01b từ 37A; G02b từ 7A, G02a từ 2A; G03 từ 13A; G04 từ 8A |
| 2 | Nhập hàng và thống kê | G05 từ 3B rồi đối chiếu 7B/21B; G16c từ 6B; G16d từ 10B rồi bổ sung 16B/29B; G16e từ 12B rồi đối chiếu các độ sâu khác; G16a/b từ 4B/5B |
| 3 | Đặt hàng, duyệt/xuất và thanh toán | G06a từ 33B, G06b từ 19B; G07 từ 34B; G13a/b từ 20B/28B |
| 4 | Vé, đặt chỗ/lịch và nghiệp vụ đặc thù | G08a/b từ 13B/14B; G09a/b từ 18B/27A; G10 từ 15B; G11/G12 từ 1B/2B; G14 từ 22B; G15 từ 27B |

Đây chỉ là thứ tự đề xuất để giảm việc học lặp. Không bỏ các nhóm một lần xuất hiện: nếu bốc đúng đề, đó vẫn là một trong hai use case phải trả lời.

### 12.2. Bộ khung sau này nên có những tầng thông tin nào?

Sau khi duyệt cách nhóm, một mẫu dùng lại nên gồm:

1. **Phần cố định của nhóm:** vai trò đối tượng, kiểu tương tác và kết quả chung.
2. **Biến thể bắt buộc:** thẻ hay hồ sơ, hàng hay món gắn bàn, khách tự mua hay nhân viên bán, có chọn tài nguyên trống hay chỉ ghi lịch.
3. **Bảng thay thế theo bối cảnh:** thuật ngữ, tên lớp, thuộc tính và phương thức tương ứng.
4. **Điều kiện thêm/bớt:** dữ liệu quan hệ, nhánh phát sinh, loại chi tiết và mức xem sâu.
5. **Cách ghép hai mẫu trong một đề:** hợp nhất lớp/bảng chung; giữ riêng các đối tượng khác loại; tổ chức gói và triển khai phù hợp.

Tài liệu hiện tại chỉ xác nhận nhóm, thành viên và ranh giới dùng lại. Chưa điền các mẫu đáp án đó.

### 12.3. Phạm vi đối chiếu và số liệu kiểm kê

- Nguồn xác định thành viên: [Ngân hàng câu hỏi 2025, 38 trang](../../TaiLieuGoc/NganHangDe/NHCHT%20-%20Phan%20tich%20thiet%20ke%20HTTT%20-%20theo%20CLO%20-%202025.pdf), hai chức năng được chọn ở câu 1a của từng đề và mô tả luồng tương ứng.
- Quy cách làm bài: [HuongDanLamBai.md](../../TaiLieuGoc/HuongDanGiangVien/HuongDanLamBai.md), đối chiếu với [tài liệu hướng dẫn tổng quát](HuongDanLamBaiThi_TongQuat.md).
- Kết quả kiểm kê: 6 bối cảnh, đủ Đề 1–37, mỗi đề 2 vị trí A/B, tổng 74 lượt; phân vào 16 nhóm chính, không bỏ sót hoặc tính lặp một vị trí.
- Các nhóm/nhánh và mức giống nhau là kết luận phân tích để ôn tập, không phải danh sách đã được giảng viên xác nhận.
