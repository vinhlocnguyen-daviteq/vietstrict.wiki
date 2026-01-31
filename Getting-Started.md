# Getting Started

Trang này giúp bạn **chạy thử VietStrict nhanh nhất**, nhằm hiểu dự án *làm được gì* trước khi đọc đặc tả chi tiết.

> **Lưu ý quan trọng:**  
> VietStrict là **encoding kỹ thuật**, không phải phương pháp gõ.  
> Trang này chỉ minh hoạ encode / decode, không hướng dẫn IME.

---

## Yêu cầu tối thiểu

- Git
- Python **>= 3.9**

Không cần cài thư viện ngoài.

---

## Clone repository

```bash
git clone https://github.com/vinhlocnguyen-daviteq/vietstrict.git
cd vietstrict
```

## Chạy test xác nhận môi trường

```bash
cd python
python run_tests.py
```

## Kết quả mong đợi:

PASS: 30 cases

Nếu test pass, bạn đã có một reference implementation hoạt động đúng spec.

## Encode một âm tiết

```bash
python vietstrict.py encode tối
```

Kết quả: tozis

Giải thích ngắn gọn:

toz → nguyên âm ô

i → âm cuối

s → thanh sắc (luôn ở cuối)

## Decode một âm tiết

```bash
python vietstrict.py decode quyeznf
```

Kết quả: quyền

## Encode / decode một câu

### Encode

```bash
python vietstrict.py encode "Trăm năm trong cõi người ta"
```

Ví dụ output: travm navm trong coix nguowif ta

### Decode

```bash
python vietstrict.py decode "travm navm trong coix nguowif ta"
```

Kết quả: trăm năm trong cõi người ta


## Ghi chú:
VietStrict không encode thông tin viết hoa.
Decode câu trả về dạng chữ thường theo thiết kế.

## Những gì bạn vừa thấy
Qua ví dụ trên, bạn đã thấy rằng VietStrict:
* Biểu diễn tiếng Việt bằng chuỗi ASCII 1D
* Mỗi âm tiết có một dạng duy nhất
* Encode và decode đảo ngược tuyệt đối
* Không dùng dấu kết hợp Unicode

## Khi nào nên đọc SPEC?

Hãy đọc SPEC.md khi bạn cần:
* hiểu đầy đủ quy tắc âm tiết
* viết encoder / decoder khác (Rust, C++, JS…)
* xây dựng IME backend hoặc NLP pipeline
* đánh giá tính đúng đắn hình thức
SPEC là chuẩn tắc, không phải tài liệu nhập môn.

## Đi tiếp ở đâu?
Sau khi chạy thử thành công, bạn có thể đọc tiếp:
* Core Concepts — mô hình âm tiết & deterministic parsing
* Design: Tone marker as syllable-final — lý do thiết kế quan trọng
* Reference Implementation — cấu trúc code Python
* FAQ — trả lời các phản biện thường gặp

## Ghi chú cuối

Nếu bạn chỉ muốn gõ tiếng Việt hằng ngày, VietStrict không dành cho bạn.
Nếu bạn quan tâm đến biểu diễn kỹ thuật, parse quyết định và xử lý máy,
bạn đang ở đúng chỗ.

---

**Next:** [Core Concepts](https://github.com/vinhlocnguyen-daviteq/vietstrict/wiki/Core-Concepts)
