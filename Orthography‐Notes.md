# Orthography Notes

VietStrict (VS1D) được thiết kế dựa trên cấu trúc âm tiết thực sự tồn tại trong tiếng Việt, chứ không dựa trên cảm giác thị giác của chữ Quốc ngữ hay các thói quen gõ phím hiện đại. Trang này nhằm làm rõ một số điểm dễ gây nhầm lẫn khi chuyển từ cách nhìn chữ viết truyền thống sang cách nhìn mang tính ngôn ngữ học và hình thức hơn, đồng thời giải thích vì sao VietStrict lựa chọn cách biểu diễn “strict” cho các cụm âm và nguyên âm.

Một nguyên tắc xuyên suốt của VietStrict là chỉ mô hình hoá những gì thực sự tồn tại trong tiếng Việt. Ví dụ, trong tiếng Việt có cụm nguyên âm “oe” như trong “khoe”, “hoe”, “toè loe”, chứ không tồn tại một âm vị độc lập “oê” theo nghĩa tách rời khỏi chữ viết. Vì vậy, VietStrict coi “oe” là một cụm nguyên âm hợp lệ và tránh việc phát minh ra các đơn vị âm không có cơ sở trong hệ thống tiếng Việt.

Tương tự, trong tiếng Việt không tồn tại cụm nguyên âm “uo” thuần tuý. Những gì thường được viết là “uô” hoặc “uôi”, như trong “buôn”, “muốn”, “đuôi”, “chuối”. VietStrict phản ánh thực tế này bằng cách chỉ cho phép các cụm nguyên âm tương ứng với “uô” và “uôi”, thay vì cho phép một chuỗi “uo” mơ hồ. Điều này giúp loại bỏ những phân tích sai ngay từ tầng biểu diễn.

Một điểm đặc thù khác là các cụm có chữ “y” như “uyê”. Trong các từ như “quyền”, “huyền”, “tuyên”, “Uyên”, phần nguyên âm thực sự là “uyê”, chứ không phải “uiê” hay “uê”. VietStrict giữ nguyên vai trò của “y” trong các cụm này để phản ánh đúng cấu trúc âm tiết, tránh việc giản lược tuỳ tiện chỉ để thuận tiện cho ký tự hoá. Quyết định này giúp việc phân tích và đảo ngược luôn nhất quán với tiếng Việt thực tế.

Các trường hợp liên quan đến “qu” và “gi” cũng thường gây nhầm lẫn. Trong chữ Quốc ngữ, “qu” và “gi” là các digraph mang tính chính tả lịch sử, không phải lúc nào cũng phản ánh trực tiếp hai âm vị riêng rẽ. VietStrict không cố gắng “sửa” hay “đơn giản hoá” các trường hợp này theo cảm giác hiện đại, mà xử lý chúng như những đơn vị onset đặc thù, được định nghĩa rõ trong đặc tả để tránh mơ hồ khi phân tích.

Một nguyên tắc quan trọng khác của VietStrict là không cho phép các biểu diễn tương đương cho cùng một âm tiết. Trong chữ Quốc ngữ và trong các phương pháp gõ, cùng một âm tiết có thể được nhập theo nhiều cách khác nhau, dẫn đến việc cùng một nội dung ngôn ngữ có nhiều chuỗi ký tự khác nhau. VietStrict chủ ý loại bỏ điều này bằng cách áp đặt một dạng chuẩn duy nhất, ngay cả khi điều đó làm chuỗi ký tự trông “lạ mắt” đối với người quen với Quốc ngữ.

Cần nhấn mạnh rằng các quyết định trên không nhằm “cải cách” hay “sửa lỗi” chữ Quốc ngữ. VietStrict không đánh giá đúng sai về mặt văn hoá hay giáo dục. Nó chỉ lựa chọn một tập con rõ ràng và có thể kiểm chứng của các cấu trúc âm tiết tiếng Việt, rồi ánh xạ chúng sang một biểu diễn tuyến tính phục vụ xử lý máy. Mọi sự giản lược hoặc giữ nguyên đều dựa trên tiêu chí nhất quán, không mơ hồ và đảo ngược được.

Do đó, khi một số chuỗi VietStrict trông khác với kỳ vọng trực giác ban đầu, đó thường là dấu hiệu cho thấy trực giác đó xuất phát từ thói quen nhìn chữ viết hai chiều hoặc thói quen gõ phím, chứ không phải từ cấu trúc âm tiết thực sự. Trang này nên được đọc như một lời nhắc rằng VietStrict ưu tiên mô hình ngôn ngữ học và hình thức hơn là sự quen mắt, và rằng sự “lạ” ban đầu chính là hệ quả của việc bỏ đi các lớp mơ hồ vốn tồn tại lâu nay trong biểu diễn chữ viết tiếng Việt.

Tóm lại, Orthography Notes không nhằm dạy cách viết tiếng Việt, mà nhằm làm rõ ranh giới giữa những gì là cấu trúc âm tiết có thật và những gì chỉ là quy ước trình bày. Việc hiểu rõ ranh giới này là điều kiện cần để đánh giá VietStrict một cách công bằng và sử dụng nó đúng mục đích trong các hệ thống xử lý kỹ thuật.

**Next:** [Reference Implementation](https://github.com/vinhlocnguyen-daviteq/vietstrict/wiki/Reference-Implementation)