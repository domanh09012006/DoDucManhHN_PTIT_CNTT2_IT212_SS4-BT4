# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án

**Chọn phương án B.**

---

## Phân tích lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì phản hồi rất cụ thể và áp dụng đúng kỹ thuật **Iterative Prompting**. Thay vì chỉ nói chương trình chạy chậm, prompt đã chỉ rõ nguyên nhân và đưa ra yêu cầu cải tiến rõ ràng.

Các điểm nổi bật của phương án B:

- Chỉ rõ thuật toán hiện tại là **đệ quy cổ điển** có độ phức tạp **O(2ⁿ)** nên hoạt động kém khi `n = 50`.
- Yêu cầu AI sử dụng **Dynamic Programming** (Tabulation hoặc Memoization), là giải pháp phù hợp cho bài toán Fibonacci.
- Đặt mục tiêu rõ ràng về hiệu năng:
  - Độ phức tạp thời gian **O(N)**.
  - Độ phức tạp không gian **O(1)** hoặc **O(N)**.
- Yêu cầu giữ nguyên kiểu trả về `long`, giúp AI không làm thay đổi giao diện của hàm.

Nhờ có đầy đủ nguyên nhân, mục tiêu và ràng buộc kỹ thuật, AI sẽ dễ sinh ra lời giải đúng ngay từ lần chỉnh sửa đầu tiên.

---

## Nhược điểm của phương án A

Prompt:

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Hạn chế

- Không chỉ rõ nguyên nhân gây chậm.
- Không nêu thuật toán cần sử dụng.
- Không đặt mục tiêu về độ phức tạp.
- Không có ràng buộc về kiểu dữ liệu hay cách cài đặt.

### Hệ quả

AI có thể chọn nhiều cách tối ưu khác nhau, nhưng chưa chắc đạt hiệu năng mong muốn hoặc vẫn chưa phải là giải pháp tốt nhất.

---

## Nhược điểm của phương án C

Prompt:

> "Hãy viết lại code tính Fibonacci bằng Java Stream API để code chạy song song."

### Hạn chế

- Java Stream API không phải là giải pháp tối ưu cho bài toán Fibonacci đệ quy.
- Chạy song song không giải quyết nguyên nhân cốt lõi là số lượng lời gọi đệ quy bị lặp lại.
- Có thể làm chương trình phức tạp hơn và tốn thêm chi phí quản lý luồng.

### Hệ quả

Hiệu năng có thể không được cải thiện đáng kể, thậm chí còn giảm trong nhiều trường hợp.

---

## Kết luận

Phương án **B** là lựa chọn đúng nhất vì xác định rõ vấn đề, chỉ định thuật toán cần áp dụng và đưa ra các ràng buộc kỹ thuật cụ thể. Đây là cách sử dụng **Iterative Prompting** hiệu quả, giúp AI cải thiện chất lượng mã nguồn và tối ưu hiệu năng đúng theo yêu cầu.