# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần)

```text
[Vai trò] Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java chuyên sâu (Senior Java Debugger).

[Bối cảnh] Tôi đang phát triển một module xử lý thanh toán và gặp lỗi runtime nghiêm trọng. Dưới đây là mã nguồn `PaymentProcessor` và dấu vết lỗi (Stack Trace) tương ứng:

- Mã nguồn:
import java.util.Map;
public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo
    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

- Stack Trace:
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null 
    at PaymentProcessor.processPayment(PaymentProcessor.java:7) 
    at Main.main(Main.java:8)

[Mục tiêu] Hãy phân tích Stack Trace, chỉ ra nguyên nhân gây lỗi và cung cấp mã nguồn Java đã sửa lỗi triệt để.

[Ràng buộc]
1. Giải thích ngắn gọn nguyên nhân gốc rễ (Root Cause) của lỗi này.
2. Sửa mã nguồn bằng cách khởi tạo `exchangeRates` sử dụng `ConcurrentHashMap` để đảm bảo tính an toàn luồng (thread-safety) trong môi trường Spring Boot.
3. TUYỆT ĐỐI không làm phá vỡ tính bao đóng (Encapsulation) của OOP; thuộc tính `exchangeRates` phải giữ nguyên modifier là `private`.

[Định dạng] Trình bày nguyên nhân và mã nguồn đã sửa trong khối code markdown.
```

### 2. Phản hồi của AI (Giải thích và Mã nguồn Java hoàn chỉnh)

**Nguyên nhân gốc rễ (Root Cause):**
Lỗi `NullPointerException` (NPE) xảy ra tại dòng 7 vì biến `exchangeRates` được khai báo kiểu `Map` nhưng chưa được khởi tạo (khởi tạo bằng `new`). Do đó, giá trị của nó mặc định là `null`. Khi lệnh `exchangeRates.get(currency)` được thực thi, máy ảo Java cố gắng gọi phương thức `get` trên một tham chiếu đối tượng không tồn tại (null), dẫn đến việc sập chương trình.

**Mã nguồn Java đã sửa an toàn:**

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {
    
    // Sửa lỗi: Khởi tạo biến với ConcurrentHashMap để đảm bảo an toàn luồng (Thread-safety).
    // Giữ nguyên modifier 'private' để bảo toàn tính Encapsulation của OOP.
    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public double processPayment(String currency, double amount) {
        // Kiểm tra an toàn trước khi gọi để tránh các lỗi logic khác (ví dụ: currency không tồn tại trong map)
        Double rate = exchangeRates.get(currency);
        
        if (rate == null) {
            throw new IllegalArgumentException("Không tìm thấy tỷ giá hối đoái cho loại tiền tệ: " + currency);
        }
        
        return amount * rate;
    }
    
    // Cung cấp phương thức để thêm tỷ giá một cách an toàn
    public void addExchangeRate(String currency, double rate) {
        exchangeRates.put(currency, rate);
    }
}
```
