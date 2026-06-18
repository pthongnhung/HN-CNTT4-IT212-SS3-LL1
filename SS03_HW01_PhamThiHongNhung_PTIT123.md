Đáp án: B
Vì sao phương án B là tối ưu nhất?

Phương án B đáp ứng đầy đủ mô hình 5 thành phần cốt lõi của Prompt Engineering:

Thành phần	Thể hiện trong Prompt B	Vai trò
Role (Vai trò)	"Hãy đóng vai trò là một Java Developer chuyên nghiệp"	Định hướng AI hành xử như một lập trình viên có kinh nghiệm, giúp phản hồi sát thực tế hơn.
Goal (Mục tiêu)	"Viết class UserService xử lý đăng ký tài khoản (registerUser)"	Xác định rõ nhiệm vụ cần thực hiện.
Context (Ngữ cảnh)	"Dự án sử dụng Spring Boot 3.x và Java 17"	Cung cấp môi trường kỹ thuật để AI chọn đúng cú pháp, annotation và thư viện phù hợp.
Constraint (Ràng buộc)	"Kiểm tra trùng email qua userRepository.existsByEmail(); nếu trùng ném DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder"	Đảm bảo AI tuân thủ chính xác yêu cầu nghiệp vụ.
Format (Định dạng đầu ra)	"Trình bày dưới dạng mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"	Quy định cách AI trình bày kết quả để dễ đọc và sử dụng ngay.

Nhờ có đủ 5 thành phần, Prompt B giúp AI hiểu chính xác:

Cần đóng vai ai.
Phải làm gì.
Làm trong môi trường nào.
Những quy tắc nào bắt buộc phải tuân thủ.
Kết quả cần được trình bày như thế nào.

Do đó xác suất AI tạo ra mã nguồn đúng ngay từ lần đầu cao hơn đáng kể, giảm thời gian chỉnh sửa thủ công.

Tại sao phương án A chưa đạt chuẩn?

Prompt A:

"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Thành phần có:
Goal (một phần): xử lý đăng ký tài khoản.
Constraint (một phần): mã hóa mật khẩu, kiểm tra email.
Thành phần thiếu:
❌ Role
❌ Context chi tiết (không nêu Java 17, Spring Boot 3.x)
❌ Format
❌ Constraint chưa đầy đủ (không yêu cầu userRepository.existsByEmail(), không yêu cầu DuplicateEmailException)
Hệ quả:

AI có thể:

Dùng phiên bản Spring cũ.
Tự chọn cách kiểm tra email khác.
Ném exception khác.
Không có chú thích tiếng Việt.
Sinh code không đúng chuẩn mong muốn.
Tại sao phương án C chưa đạt chuẩn?

Prompt C:

"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Thành phần có:
Goal
Một phần Constraint
Một phần Format
Thành phần thiếu:
❌ Role
❌ Context kỹ thuật (Java 17, Spring Boot 3.x)
❌ Ràng buộc mã hóa mật khẩu bằng PasswordEncoder
❌ Không yêu cầu chú thích tiếng Việt
❌ Không chỉ rõ dùng userRepository.existsByEmail()
Hệ quả:

AI có thể:

Bỏ qua bước mã hóa mật khẩu.
Tự viết logic kiểm tra email khác.
Sinh code thiếu chuẩn bảo mật.
Thiếu giải thích hoặc chú thích.
Kết luận