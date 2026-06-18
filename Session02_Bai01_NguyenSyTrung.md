# BÀI 1: Phân tích & Lựa chọn

## Lựa chọn công cụ tối ưu & hạn chế chuyển đổi ngữ cảnh

### Đáp án lựa chọn

**Chọn phương án C.**

### Phân tích chi tiết

Phương án C là tối ưu nhất vì mỗi loại công cụ được sử dụng đúng với thế mạnh và phạm vi ngữ cảnh của nó. Với tài liệu hướng dẫn API, Web Chat phù hợp để phác thảo nội dung Markdown, diễn giải nghiệp vụ, tổ chức bố cục tài liệu và trình bày rõ ràng cho lập trình viên khác trong nhóm. Đây là tác vụ thiên về ngôn ngữ, lập luận và cấu trúc hóa thông tin nên Web Chat có thể hỗ trợ tốt nếu người dùng cung cấp đủ bối cảnh nghiệp vụ.

Đối với việc refactor lớp dữ liệu `Book`, cần hiểu quan hệ phụ thuộc giữa nhiều tệp như `Book.java`, `BookService.java`, `BookController.java` và `BookRepository.java`. Đây không còn là một thay đổi cục bộ mà là thay đổi có ảnh hưởng toàn dự án. Vì vậy, Trợ lý lập trình cấp cao dạng Agentic hoặc Repository-wide Assistant là lựa chọn phù hợp hơn, vì nó có khả năng đọc nhiều file, phân tích quan hệ giữa các lớp, cập nhật đồng bộ logic và giảm rủi ro sửa thiếu ở một tệp nào đó.

Với lỗi cú pháp nhỏ như thiếu dấu chấm phẩy `;` hoặc khai báo sai kiểu dữ liệu tại một dòng cụ thể, Inline Code Assistant trong IDE là đủ nhanh và hiệu quả. Tác vụ này có phạm vi ngữ cảnh rất nhỏ, không cần đưa toàn bộ dự án vào Web Chat hay khởi động một agent lớn. Việc sửa ngay tại chỗ giúp tiết kiệm thời gian và tránh chuyển đổi ngữ cảnh không cần thiết.

Nhìn chung, phương án C quản lý ngữ cảnh tốt nhất vì chia công việc theo đúng độ rộng của context cần thiết:

- Tác vụ viết tài liệu: cần khả năng diễn đạt và tổ chức nội dung.
- Tác vụ refactor nhiều file: cần hiểu ngữ cảnh toàn repository.
- Tác vụ sửa lỗi nhỏ: chỉ cần ngữ cảnh tại dòng hoặc đoạn code đang mở.

Cách phân bổ này giúp lập trình viên giảm việc sao chép qua lại giữa IDE và công cụ bên ngoài, hạn chế mất tập trung do chuyển đổi ngữ cảnh, đồng thời tăng năng suất vì không dùng công cụ quá mạnh cho việc quá nhỏ hoặc công cụ quá hẹp cho việc cần hiểu toàn dự án.

### Vì sao phương án A chưa tốt

Phương án A sử dụng Web Chat cho cả 3 tác vụ nên gây chuyển đổi ngữ cảnh rất nhiều. Lập trình viên phải liên tục sao chép code từ IDE sang trình duyệt, rồi sao chép kết quả ngược lại. Việc này vừa tốn thời gian, vừa dễ thiếu file, thiếu đoạn code liên quan hoặc dán nhầm nội dung.

Ngoài ra, Web Chat thường không tự nắm được toàn bộ cấu trúc repository nếu người dùng không cung cấp đầy đủ. Khi refactor `Book` trên nhiều file phụ thuộc lẫn nhau, mô hình có thể đưa ra gợi ý đúng ở từng đoạn riêng lẻ nhưng thiếu đồng bộ trên toàn dự án. Với lỗi cú pháp nhỏ, dùng Web Chat cũng quá nặng và không cần thiết.

### Vì sao phương án B chưa tốt

Phương án B dùng Inline Code Assistant cho cả 3 tác vụ nên chưa phù hợp với các công việc cần ngữ cảnh rộng. Inline suggestion rất mạnh khi sửa nhanh một dòng, hoàn thành một hàm nhỏ hoặc gợi ý đoạn code gần vị trí con trỏ. Tuy nhiên, nó bị giới hạn khi phải hiểu toàn bộ luồng nghiệp vụ, cấu trúc API hoặc quan hệ giữa nhiều file trong repository.

Nếu dùng Inline Assistant để viết API Guide, tài liệu có thể thiếu bố cục tổng quan và thiếu diễn giải nghiệp vụ. Nếu dùng nó để refactor `Book` trên nhiều file, rủi ro sửa không đồng bộ khá cao vì công cụ này thường chỉ nhìn tốt ở phạm vi file hoặc đoạn code gần hiện tại. Do đó, phương án B phù hợp cho Quick Fix nhưng chưa đủ mạnh cho tài liệu API và refactor đa tệp.

### Kết luận

Phương án C là lựa chọn hợp lý nhất vì kết hợp đúng công cụ cho đúng phạm vi công việc. Cách làm này tận dụng được sức mạnh của Web Chat trong viết tài liệu, Repository-wide Assistant trong xử lý thay đổi toàn dự án và Inline Code Assistant trong sửa lỗi nhanh tại chỗ. Đây là cách giúp giảm context switching, quản lý context window hiệu quả và nâng cao năng suất lập trình trong thời gian ngắn.
