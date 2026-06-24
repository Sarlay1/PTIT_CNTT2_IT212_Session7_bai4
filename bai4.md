# BÀI 4: PHÂN TÍCH & LỰA CHỌN (PROMPT YÊU CẦU THÊM TEST CASE, KIỂM THỬ LOGIC)

# 1. Đáp án lựa chọn

## Chọn: PHƯƠNG ÁN B

Phương án B là prompt tối ưu nhất vì cung cấp đầy đủ:

* Vai trò chuyên gia kiểm thử (Senior QA Engineer)
* Công nghệ kiểm thử (JUnit 5)
* Kỹ thuật kiểm thử (Parameterized Test)
* Các trường hợp biên cần bao phủ
* Định dạng đầu ra mong muốn

Đây là prompt duy nhất định hướng AI sinh ra bộ test case có độ bao phủ cao và phù hợp với mục tiêu kiểm thử logic.

---

# 2. Phân tích theo kỹ năng đặt Prompt kiểm thử logic

## 2.1 Xác định rõ vai trò (Role)

Prompt B quy định:

```text
Hãy đóng vai trò là Senior QA Engineer
```

Điều này khiến AI tập trung vào:

* Thiết kế test case
* Phân tích boundary testing
* Kiểm thử logic nghiệp vụ

thay vì chỉ viết code đơn thuần.

---

## 2.2 Xác định rõ nhiệm vụ (Task)

Prompt B yêu cầu:

```text
Viết class unit test sử dụng JUnit 5
```

AI biết chính xác:

* Không cần sửa PasswordValidator
* Không cần refactor code
* Chỉ tập trung tạo test

---

## 2.3 Chỉ rõ kỹ thuật kiểm thử

Prompt yêu cầu:

```java
@ParameterizedTest
```

```java
@ValueSource
```

Lợi ích:

* Giảm code lặp
* Dễ mở rộng dữ liệu test
* Tuân thủ best practice của JUnit 5

Ví dụ:

```java
@ParameterizedTest
@ValueSource(strings = {
    "Password1@",
    "Secure123#"
})
```

Một test có thể kiểm thử nhiều dữ liệu.

---

## 2.4 Bao phủ Edge Cases

Đây là điểm mạnh nhất của phương án B.

Prompt chỉ rõ:

### Null

```java
null
```

---

### Empty

```java
""
```

---

### Khoảng trắng

```java
"Password 1@"
```

---

### Quá ngắn

```java
"Abc1@xy"
```

7 ký tự.

---

### Quá dài

```java
21 ký tự
```

---

### Thiếu chữ hoa

```java
password1@
```

---

### Thiếu chữ thường

```java
PASSWORD1@
```

---

### Thiếu số

```java
Password@
```

---

### Thiếu ký tự đặc biệt

```java
Password1
```

Nhờ đó AI có thể bao phủ hầu hết lỗi logic phổ biến.

---

## 2.5 Quy định đầu ra rõ ràng

Prompt yêu cầu:

```text
Mã nguồn Java JUnit 5 hoàn chỉnh
```

và

```text
Giải thích bằng tiếng Việt
```

Kết quả sinh ra có thể sử dụng ngay.

---

# 3. Lý do loại trừ các phương án còn lại

# 3.1 Loại phương án A

Prompt:

```text
Hãy viết unit test cho class PasswordValidator của tôi,
test các trường hợp mật khẩu hợp lệ và không hợp lệ.
```

## Nhược điểm

### Không chỉ rõ framework

AI có thể sinh:

* JUnit 4
* JUnit 5
* TestNG

---

### Không yêu cầu Parameterized Test

AI có thể viết:

```java
@Test
void test1() {}

@Test
void test2() {}

@Test
void test3() {}
```

rất dài và lặp.

---

### Không yêu cầu Edge Cases

AI dễ bỏ sót:

* null
* rỗng
* quá dài
* khoảng trắng

---

### Độ bao phủ thấp

Có thể chỉ test:

```text
1 mật khẩu đúng
1 mật khẩu sai
```

---

# 3.2 Loại phương án C

Prompt:

```text
Hãy viết lại PasswordValidator
sử dụng regex ngắn hơn
để tôi không phải viết unit test.
```

## Sai mục tiêu đề bài

Đề bài yêu cầu:

```text
Viết Unit Test
```

Prompt C lại:

```text
Refactor Code
```

---

## Vi phạm nguyên tắc kiểm thử

Không có unit test đồng nghĩa:

* Không xác minh logic
* Không phát hiện regression

---

## Nguy cơ cao

Regex mới có thể:

```text
Tối ưu hơn
```

nhưng:

```text
Sai logic
```

mà không có test kiểm chứng.

---

# 4. Mã nguồn JUnit 5 Test Class sinh từ Prompt B

Giả sử class cần kiểm thử:

```java
public class PasswordValidator {

    public boolean isValid(String password) {
        ...
    }
}
```

---

## PasswordValidatorTest.java

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1@",
            "Secure123#",
            "Welcome9$",
            "StrongPwd5%"
    })
    @DisplayName("Valid passwords")
    void shouldReturnTrueForValidPasswords(
            String password) {

        assertTrue(
                validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    @DisplayName("Null or empty password")
    void shouldReturnFalseForNullOrEmptyPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@xyz"
    })
    @DisplayName("Too short password")
    void shouldReturnFalseForShortPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "VeryLongPassword12345@"
    })
    @DisplayName("Too long password")
    void shouldReturnFalseForLongPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@",
            "welcome9#"
    })
    @DisplayName("Missing uppercase letter")
    void shouldReturnFalseWhenMissingUppercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@",
            "WELCOME9#"
    })
    @DisplayName("Missing lowercase letter")
    void shouldReturnFalseWhenMissingLowercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@",
            "Welcome#"
    })
    @DisplayName("Missing digit")
    void shouldReturnFalseWhenMissingDigit(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1",
            "Welcome9"
    })
    @DisplayName("Missing special character")
    void shouldReturnFalseWhenMissingSpecialCharacter(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password 1@",
            "Welcome 9#"
    })
    @DisplayName("Password contains whitespace")
    void shouldReturnFalseWhenContainsWhitespace(
            String password) {

        assertFalse(
                validator.isValid(password));
    }
}
```

---

