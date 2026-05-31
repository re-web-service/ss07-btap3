# PHÂN TÍCH BÀI TOÁN

## 1. Input / Output của hệ thống

### Input

Các hàm giao dịch nhận:

* thông tin giao dịch
* mã OTP từ người dùng

Ví dụ:

```java id="fq10h5"
withdraw(double amount, String otp)
transfer(String toUser, double amount, String otp)
```

---

### Output

* Nếu OTP hợp lệ:

  * giao dịch thành công
* Nếu OTP sai / null / rỗng:

  * ném exception hoặc trả lỗi bảo mật

---

## 2. Vấn đề của cách làm cũ

Logic:

```java id="9d2r0k"
if (!verifyOtp(otp))
```

được copy-paste ở nhiều method.

Điều này gây ra:

* Code duplication
* Code tangling
* Khó bảo trì
* Dễ quên validate khi tạo chức năng mới

---

## 3. Vì sao dùng Custom Annotation tối ưu hơn Pointcut theo tên hàm?

### Cách cũ: Pointcut theo tên hàm

Ví dụ:

```java id="k3yxj8"
execution(* *withdraw(..))
execution(* *transfer(..))
```

Nhược điểm:

* Phụ thuộc vào tên method
* Đổi tên hàm sẽ làm hỏng bảo mật
* Không linh hoạt
* Dễ quét nhầm method không cần OTP
* Khó mở rộng

Ví dụ:

```java id="k1p7aa"
withdrawMoney()
sendTransfer()
```

có thể bị bỏ sót hoàn toàn.

---

### Cách mới: Custom Annotation

Ví dụ:

```java id="5syk8j"
@RequiresOTP
```

Ưu điểm:

* Rõ ràng mục đích bảo mật
* Không phụ thuộc tên method
* Dev chỉ cần gắn annotation
* Dễ bảo trì và mở rộng
* Tách biệt security concern khỏi business logic
* Hạn chế lỗi khi refactor code

---

## 4. Kiến trúc sau khi refactor

### Service

Chỉ xử lý nghiệp vụ:

* rút tiền
* chuyển khoản
* xem số dư

### Aspect

Xử lý:

* kiểm tra OTP
* validate dữ liệu
* chặn truy cập

### Annotation

Đánh dấu method nào cần OTP.

---

## 5. Xử lý bẫy dữ liệu

Hệ thống bắt buộc kiểm tra:

* OTP null
* OTP rỗng
* OTP chỉ chứa khoảng trắng

Ví dụ:

```java id="f85v9i"
otp == null || otp.trim().isEmpty()
```

Nếu gặp trường hợp này phải chặn ngay lập tức bằng Exception.
