# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật & Kiểm chứng đầu ra)

---

## 1. Đáp án lựa chọn

**B**

---

## 2. Phân tích phương án B (đúng chuẩn học thuật và kỹ thuật)

Phương án B thể hiện đúng vai trò của một người học có trách nhiệm vì:

### 2.1. Nhận diện rủi ro kỹ thuật

* Người học nhận ra hạn chế của `double` trong tính toán tài chính:

    * Sai số biểu diễn nhị phân
    * Lỗi tích lũy qua nhiều chu kỳ tính lãi
* Đây là vấn đề quan trọng trong hệ thống tài chính thực tế.

---

### 2.2. Sử dụng giải pháp chuẩn trong Java

* `BigDecimal` là lựa chọn đúng trong Java cho bài toán tài chính:

    * Độ chính xác cao
    * Kiểm soát được làm tròn bằng `RoundingMode`
* Đây là thực hành chuẩn trong:

    * hệ thống ngân hàng
    * fintech
    * kế toán phần mềm

---

### 2.3. Kiểm chứng (verification mindset)

* Không chỉ sửa code mà còn:

    * viết prompt tối ưu lại yêu cầu AI
    * tự kiểm thử bằng các giá trị biên:

        * số tiền lớn
        * lãi suất nhỏ
        * số tháng dài

➡ Điều này thể hiện tư duy:

* kiểm duyệt đầu ra (output validation)
* không phụ thuộc mù quáng vào AI

---

## 3. Nhược điểm các phương án còn lại

### ❌ Phương án A: Sao chép nguyên văn code dùng double

* Sai về mặt kỹ thuật tài chính
* Phụ thuộc vào AI mà không kiểm chứng
* Nguy cơ sai số tích lũy gây sai kết quả nghiêm trọng
* Vi phạm nguyên tắc “verify before use”

---

### ❌ Phương án C: Đổi sang float để tiết kiệm bộ nhớ

* Sai hoàn toàn về bản chất:

    * `float` còn kém chính xác hơn `double`
* Không giải quyết vấn đề sai số
* Không có kiểm chứng tài liệu hoặc best practice
* Thể hiện hiểu sai về yêu cầu bài toán tài chính

---

## 4. Kết luận

Phương án B là lựa chọn đúng vì:

* Đúng chuẩn kỹ thuật Java cho tài chính (`BigDecimal`)
* Có tư duy kiểm chứng và test biên
* Thể hiện trách nhiệm học thuật và năng lực đánh giá đầu ra AI
* Phù hợp với tiêu chuẩn phát triển phần mềm thực tế
