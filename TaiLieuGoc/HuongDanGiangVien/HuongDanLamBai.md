PTTK HTTT
đây là lời thầy giáo dặn ở buổi cuối, mọi người lưu ý và làm theo khi đi thi

câu 1: 
- ý a usecase nên trình bày include/extend cho luồng đi, tự thêm các usecase con sao cho hợp lý và phù hợp với nghiệp vụ.
- ý b kịch bản chỉ cần tên usecase, tác nhân chính, tiền điều kiện, hậu điều kiện, luồng cơ bản, luồng ngoại lệ (bạn có thể đặt tên kiểu khác sao cho hợp lệ và phổ biến)
- ở kịch bản chính trình bày trong luồng cơ bản thì sẽ là trường hợp đúng, còn ngoại lệ là trường hợp sai, hay trường hợp nếu xảy ra gì đó. nên khi viết nếu có ngoại lệ ở bước nào thì luồng cơ bản ở bước đó cần có từ nếu (nếu đúng, nếu…thì) còn ở luồng ngoại lệ bên dưới mở đầu cũng bằng nếu (nếu sai…thì…)

câu 2: 
- ta có 2 ý là xác định và xây dựng biểu đồ lớp thực thể (class diagram), nhưng chỉ việc vẽ 2 biểu đồ lớp phân tích (class diagram) cho 2 usecase là được. không cần viết quá trình xác định, hay phân tích ra.
- ở bước biểu đồ này thì không cần nêu quá chi tiết các thuộc tính, hàm của lớp, chỉ cần nêu tên ra chưa cần ghi rõ kiểu, hay tham số, đối số ở hàm
- nhưng cần khá là đầy đủ thuộc tính và hàm (không ưu tiên, viết vừa đủ và ít nhất 1 hàm nếu thời gian không kịp), và viết đúng về mối quan hệ, số lượng.

câu 3: 
- ý a cần vẽ biểu đồ giao tiếp, có thể chọn biểu đồ cộng tác hoặc trình tự (thầy giáo bảo ưu tiên chọn biểu đồ trình tự, nhưng chọn tùy loại nếu cần ưu tiên thời gian).
- ý b cần xây dựng biểu đồ lớp thiết kế cho 2 usecase, dựa vào 2 biểu đồ lớp phân tích ở câu 2, ta bổ sung và vẽ thêm cho ra thành biểu đồ lớp thiết kế (cần 3 tầng view, controller, entity, đầy đủ kiểu thuộc tính, tham số, đối số, kiểu hàm…)

câu 4: 
- ý a dựa vào lớp thực thể, ta vẽ lược đồ quan hệ thực thể ERD cho cả 2 usecase trong 1 biểu đồ
- ý b viết code java để tạo ra các lớp tương ứng, ta không cần viết trên file .java mà viết thẳng vào docx, sao cho cú pháp chuẩn là được. từ public class ten_lop, rồi đến private cac_thuoc_tinh, và public cac_ham (đối số, tham số) và return nếu có.

câu 5: 
- ý a vẽ biểu đồ gói cho các lớp xác định trong câu 3, thường là sẽ trùng với 3 tầng lần lượt là view, controller, entity.
- ý b vẽ biểu đồ triển khai 3 tầng, nhưng tùy đề và 2 usecase được trong đề, nếu mà việc thực 2 usecase lại không đồng bộ, hơi khác thì có thể phải vẽ 2 biểu đồ tương ứng cho 2 usecase. 

lưu ý: 
- mọi biểu đồ ta vẽ phải tuân theo quy tắc, cách vẽ trên visual paradigm. và cũng dùng paradigm để làm, sau đó chụp ảnh biểu đồ chèn vào docx rồi nộp file docx.

- ưu tiên thời gian, có thể linh hoạt, làm sao cho tối ưu làm kịp thời gian hơn làm chuẩn chỉ, đúng ý hệt.

- cách vẽ, cách viết nên làm theo hướng dẫn thầy dặn ở file nà (ở câu 5, tôi lúc đó chép cái thầy hướng dẫn không rõ lắm, tôi ghi như vậy nhưng chưa chắc đúng thầy dặn không), sau đó có thể tham khảo file BaoCao_BTL_Nhom5_ExamPTIT.pdf sau đó là file giáo trình PhanTich&ThietKe.pdf, ưu tiên file báo cáo trước do đó là chính thầy hướng dẫn, có thể hơi sai hoặc không giống bản chuẩn ở giáo trình nhưng thầy bảo chấp nhận được và đúng ý thầy. Sau đó ta mới làm theo giáo trình nếu trong file báo cáo không có phần biểu đồ, nội dung ta cần.