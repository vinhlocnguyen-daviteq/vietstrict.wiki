# VietStrict (VS1D)

**VietStrict (VS1D)** là một **đặc tả biểu diễn 1D strict cho tiếng Việt**, được thiết kế cho mục đích **xử lý kỹ thuật** (NLP, compiler, IME backend, AI preprocessing), **không nhằm thay thế chữ Quốc ngữ trong đời sống thường ngày**.

VietStrict tập trung vào việc cung cấp một **biểu diễn tuyến tính, xác định và đảo ngược tuyệt đối** cho mỗi âm tiết tiếng Việt.

---

## Mục tiêu thiết kế

VietStrict được xây dựng với các mục tiêu cốt lõi sau:

- **Không dấu kết hợp** (no combining diacritics)
- **Biểu diễn 1D thuần ASCII**
- **Parse quyết định (deterministic parsing)**
- **Dạng chuẩn duy nhất (canonical form) cho mỗi âm tiết**
- **Encode / decode đảo ngược tuyệt đối (round-trip safe)**

VietStrict **không phải** là:
- một phương pháp gõ (IME)
- một cải cách chính tả
- một hệ chữ thay thế Quốc ngữ

---

## VietStrict dùng để làm gì?

VietStrict phù hợp cho các ngữ cảnh mà chữ Quốc ngữ hiện tại gây khó khăn cho xử lý máy:

- NLP / tokenization / text normalization
- Huấn luyện và tiền xử lý dữ liệu AI
- Compiler / parser / static analysis
- IME backend representation
- Lưu trữ, so sánh, hash, diff chuỗi tiếng Việt

---

## VietStrict không làm gì?

- Không thay thế chữ Quốc ngữ trong giao tiếp người–người
- Không tối ưu cho tốc độ gõ bàn phím
- Không cố “giữ hình dáng” chữ viết 2D

---

## Cấu trúc tài liệu

> **Quy ước quan trọng:**  
> - **SPEC.md** là *chuẩn kỹ thuật (normative)*  
> - **Wiki** là *giải thích và phân tích (explanatory)*

### 📄 Tài liệu chính
- **SPEC.md** — đặc tả chính thức của VietStrict (chuẩn tắc)
- **tests/** — test vectors và invariants
- **python/** — reference implementation (Python)

### 📘 Wiki (giải thích & rationale)

Nếu bạn mới tiếp cận VietStrict, **nên đọc Wiki theo thứ tự sau**:

1. **Getting Started** — chạy thử VietStrict và quan sát hành vi encode/decode
2. **Core Concepts** — hiểu mô hình âm tiết, dạng chuẩn và parse quyết định
3. **Design: Tone marker as syllable-final** — lý do thiết kế quan trọng nhất
4. **Orthography Notes** — các điểm đặc thù và dễ nhầm của tiếng Việt
5. **Reference Implementation** — cấu trúc code và nguyên tắc triển khai
6. **FAQ** — giải đáp các câu hỏi và phản biện thường gặp

Wiki mang tính **giải thích và phân tích**, trong khi **SPEC.md** là tài liệu **chuẩn tắc** để triển khai.

---

## Bài viết trọng tâm

Một số bài quan trọng trong Wiki:

- **Why tone markers are syllable-final**  
  Phân tích khoa học lý do VietStrict đặt ký tự thanh điệu ở cuối âm tiết.
- **Why strict canonical form matters**  
  Vì sao VietStrict không cho nhiều cách viết cho một âm tiết.
- **Deterministic parsing by design**  
  Khác biệt giữa heuristic parsing và parse quyết định.

---

## Ai nên đọc VietStrict?

- Kỹ sư NLP / AI
- Người xây dựng IME hoặc compiler
- Nhà nghiên cứu biểu diễn ngôn ngữ
- Người quan tâm đến encoding / text processing

Nếu bạn chỉ quan tâm đến cách gõ tiếng Việt hằng ngày, VietStrict **không nhắm tới bạn** — và điều đó là chủ ý.

---

## Trạng thái dự án

- Spec: **v1.1**
- Reference implementation: **Python (đã qua test)**
- License: **MIT**
- Dự án đang mở cho:
  - thảo luận kỹ thuật
  - phản biện
  - test vectors
  - benchmark

---

## Tham gia & đóng góp

- Đọc **CONTRIBUTING.md** trước khi mở issue hoặc PR
- Tranh luận kỹ thuật được hoan nghênh
- Thảo luận cảm tính hoặc ngoài phạm vi kỹ thuật sẽ được điều hướng sang FAQ

---

## Liên kết nhanh

- 📦 Repository: https://github.com/vinhlocnguyen-daviteq/vietstrict
- 📜 SPEC: `SPEC.md`
- 🧪 Tests: `tests/`
- 🐍 Python impl: `python/`

---

## Ghi chú cuối

VietStrict không cố “làm đẹp” chữ viết,  
mà cố **làm rõ cấu trúc** để máy có thể xử lý tiếng Việt một cách nghiêm ngặt và hiệu quả.

Nếu bạn quan tâm đến *representation hơn là presentation*,  
VietStrict được thiết kế cho bạn.

---

**Next:** [Getting Started](https://github.com/vinhlocnguyen-daviteq/vietstrict/wiki/Getting-Started)
