# Reference Implementation

VietStrict (VS1D) đi kèm với một reference implementation bằng Python nhằm làm rõ cách đặc tả trong SPEC được hiện thực hoá ở mức thuật toán. Mục đích của implementation này không phải là hiệu năng hay tối ưu hoá sản xuất, mà là cung cấp một điểm tựa rõ ràng, có thể kiểm chứng, để các triển khai khác ở ngôn ngữ hoặc môi trường khác đối chiếu và so sánh.

Reference implementation được xây dựng với tinh thần “spec-first”. Mọi hành vi của code đều bắt nguồn trực tiếp từ các quy tắc được mô tả trong SPEC.md. Khi có mâu thuẫn giữa trực giác, thói quen gõ phím hoặc cảm giác “quen mắt” với đặc tả, code luôn ưu tiên đặc tả. Điều này đảm bảo rằng implementation đóng vai trò như một chuẩn tham chiếu, chứ không phải một phiên bản linh hoạt hay giàu heuristic.

Ở mức khái niệm, implementation được chia thành ba lớp logic rõ ràng. Lớp đầu tiên là các bảng và tập hữu hạn mô tả cấu trúc âm tiết, bao gồm các onset hợp lệ, các cụm nguyên âm được cho phép và các phụ âm cuối. Các bảng này phản ánh trực tiếp phạm vi ngôn ngữ mà VietStrict hỗ trợ và được thiết kế để dễ đọc, dễ rà soát hơn là tối ưu về tốc độ.

Lớp thứ hai là logic phân tích và tổng hợp âm tiết, bao gồm các hàm encode và decode ở mức một âm tiết. Các hàm này được viết theo phong cách thuần hàm, không phụ thuộc trạng thái toàn cục và không dựa vào ngữ cảnh bên ngoài. Một nguyên tắc xuyên suốt là: nếu một chuỗi đầu vào không thể được phân tích theo các quy tắc của VietStrict, implementation sẽ thất bại một cách rõ ràng, thay vì cố đoán hay tự sửa. Điều này giúp phát hiện lỗi sớm và giữ cho hành vi của hệ thống có thể dự đoán được.

Lớp thứ ba là xử lý ở mức văn bản, nơi các âm tiết được ghép lại thành câu thông qua khoảng trắng và dấu câu. Reference implementation hiện tại xử lý văn bản theo cách tối giản, tập trung vào việc áp dụng encode và decode cho từng token, đồng thời bảo toàn những thông tin không thuộc về âm tiết như khoảng trắng. Những xử lý nâng cao hơn, chẳng hạn như phân tách dấu câu phức tạp hoặc chuẩn hoá chữ hoa, được xem là trách nhiệm của tầng trên và không phải là trọng tâm của đặc tả cốt lõi.

Một điểm quan trọng cần lưu ý là reference implementation được thiết kế để thoả mãn các bất biến hình thức của VietStrict. Cụ thể, mọi test vector hợp lệ đều phải thoả mãn hai điều kiện: encode(decode(x)) = x với mọi chuỗi VietStrict hợp lệ, và decode(encode(y)) = y với mọi chuỗi Quốc ngữ hợp lệ trong phạm vi spec. Bộ test đi kèm đóng vai trò như một tập kiểm chứng cho các bất biến này, và mọi thay đổi đối với code hoặc đặc tả đều phải được phản ánh bằng việc cập nhật test tương ứng.

Reference implementation không nhằm bao phủ mọi biến thể hay mọi từ vay mượn có thể xuất hiện trong thực tế. Phạm vi của nó được giới hạn có chủ ý để giữ cho mô hình âm tiết rõ ràng và không mơ hồ. Những mở rộng ngoài phạm vi này, nếu cần thiết, nên được thảo luận ở mức đặc tả trước khi được hiện thực hoá trong code.

Cuối cùng, cần nhấn mạnh rằng reference implementation không phải là “cách duy nhất đúng” để triển khai VietStrict. Nó là một bản hiện thực tối giản, minh bạch và dễ đọc, nhằm giúp người đọc hiểu rõ đặc tả đang yêu cầu điều gì. Các triển khai khác có thể được viết bằng ngôn ngữ khác, với cấu trúc khác, miễn là chúng tuân thủ SPEC và vượt qua cùng bộ test vector. Trong bối cảnh đó, reference implementation đóng vai trò như một điểm neo chung, giúp đảm bảo rằng mọi triển khai VietStrict đều nói cùng một ngôn ngữ hình thức.

**Next:** [FAQ](https://github.com/vinhlocnguyen-daviteq/vietstrict/wiki/FAQ)
