# Core Concepts

VietStrict (VS1D) được xây dựng trên một số khái niệm cốt lõi nhằm đảm bảo rằng mỗi âm tiết tiếng Việt có thể được biểu diễn bằng một chuỗi ký tự tuyến tính duy nhất, có thể phân tích một cách xác định và đảo ngược tuyệt đối. Trang này trình bày các khái niệm đó ở mức nền tảng, nhằm giúp người đọc hiểu VietStrict đang mô hình hoá tiếng Việt như thế nào trước khi đi vào các quy tắc chi tiết trong SPEC.

Đơn vị cơ bản trong VietStrict là **âm tiết**, đúng như trong ngôn ngữ học tiếng Việt. Mỗi âm tiết được xem là một cấu trúc gồm bốn thành phần trừu tượng: phụ âm đầu (onset), phần nguyên âm (vowel part), phụ âm cuối (coda) và thanh điệu (tone). Đây không phải là một phát minh mới của VietStrict, mà là cách phân tích đã quen thuộc trong mô tả tiếng Việt, chỉ được làm rõ và chuẩn hoá để phục vụ biểu diễn kỹ thuật.

Trong VietStrict, phụ âm đầu là phần xuất hiện ở đầu âm tiết và có thể rỗng. Phần nguyên âm là hạt nhân của âm tiết và có thể là một nguyên âm đơn hoặc một cụm nguyên âm. Phụ âm cuối, nếu có, thuộc một tập hữu hạn các âm cuối tiếng Việt. Thanh điệu là thuộc tính của toàn bộ âm tiết, không gắn cố định với một ký tự cụ thể trong chuỗi.

Điểm khác biệt quan trọng của VietStrict nằm ở cách ánh xạ cấu trúc âm tiết hai chiều này sang một chuỗi ký tự một chiều. Thay vì phân tán thông tin thanh điệu vào bên trong phần nguyên âm như chữ Quốc ngữ, VietStrict mã hoá thanh điệu bằng một ký tự hậu tố duy nhất, luôn đặt ở cuối âm tiết. Cách làm này phản ánh đúng bản chất siêu đoạn tính của thanh điệu và cho phép tách thanh điệu ra khỏi phần thân âm tiết một cách rõ ràng.

Một khái niệm trung tâm khác của VietStrict là **dạng chuẩn duy nhất (canonical form)**. Trong VietStrict, mỗi âm tiết hợp lệ chỉ có đúng một cách viết. Không tồn tại các biểu diễn tương đương khác nhau cho cùng một âm tiết. Quyết định này loại bỏ hoàn toàn sự mơ hồ trong biểu diễn và là tiền đề để đảm bảo các tính chất hình thức như so sánh chuỗi, hash, hay kiểm chứng tự động.

Từ dạng chuẩn duy nhất này, VietStrict đạt được **parse quyết định (deterministic parsing)**. Khi đọc một chuỗi VietStrict hợp lệ từ trái sang phải, bộ phân tích luôn xác định được duy nhất một cách phân tách thành các thành phần của âm tiết mà không cần thử–sai, không cần backtracking và không phụ thuộc ngữ cảnh. Nói cách khác, việc phân tích VietStrict không dựa trên heuristic hay xác suất, mà là một quá trình hình thức có thể mô tả bằng các quy tắc hữu hạn.

Một hệ quả trực tiếp của parse quyết định là **tính đảo ngược tuyệt đối (round-trip reversibility)**. Với VietStrict, hai mệnh đề sau luôn đúng trong phạm vi đặc tả: encode(decode(x)) = x với mọi chuỗi VietStrict hợp lệ, và decode(encode(y)) = y với mọi chuỗi Quốc ngữ hợp lệ trong phạm vi spec. Điều này có nghĩa là VietStrict không làm mất thông tin ngôn ngữ học ở mức âm tiết, và việc chuyển đổi qua lại là thuần hàm, không phụ thuộc trạng thái.

VietStrict cũng phân biệt rõ giữa **biểu diễn (representation)** và **nhập liệu (input)**. Các phương pháp gõ như Telex hay VNI được thiết kế để phục vụ con người khi nhập văn bản, cho phép linh hoạt và sửa ngược chuỗi đã gõ. VietStrict không nằm ở tầng đó. VietStrict là dạng biểu diễn nội bộ, nơi mọi linh hoạt đều đã được chuẩn hoá thành một dạng duy nhất để máy có thể xử lý hiệu quả và nhất quán.

Một điểm cần nhấn mạnh là VietStrict không cố gắng giữ lại hình dáng trực quan của chữ Quốc ngữ trong không gian hai chiều. Thay vào đó, VietStrict bảo toàn cấu trúc trừu tượng của âm tiết và trình tự nhận thức của việc viết, rồi ánh xạ chúng sang chuỗi ký tự 1D. Việc hy sinh một phần “quen mắt” là chủ ý, nhằm đổi lấy tính rõ ràng, chặt chẽ và khả năng xử lý máy ở quy mô lớn.

Tóm lại, các khái niệm cốt lõi của VietStrict có thể được hiểu như sau: âm tiết là đơn vị trung tâm, mỗi âm tiết có một dạng viết chuẩn duy nhất, thanh điệu được mã hoá như một hậu tố, và toàn bộ hệ thống được thiết kế để phân tích một cách xác định và đảo ngược tuyệt đối. Những nguyên tắc này tạo nền tảng cho mọi quyết định thiết kế chi tiết hơn trong VietStrict, và là lý do vì sao VietStrict phù hợp cho các hệ thống xử lý kỹ thuật hơn là cho mục đích gõ văn bản thông thường.

---

**Next:** [Design: Tone marker as syllable-final](https://github.com/vinhlocnguyen-daviteq/vietstrict/wiki/Design:-Tone-marker-as-syllable%E2%80%90final)