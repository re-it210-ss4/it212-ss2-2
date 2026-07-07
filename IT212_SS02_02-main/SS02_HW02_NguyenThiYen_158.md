# BÀI 2: Tối ưu Prompt – Bảo mật thông tin nhạy cảm

## 1. Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một lập trình viên Java chuyên phát triển hệ thống thanh toán trực tuyến.

Hãy viết một class VNPayPaymentService bằng Java để xử lý các chức năng thanh toán qua VNPay.

Yêu cầu bảo mật bắt buộc:
- Tuyệt đối không hardcode API Key, HASH_SECRET hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng biến môi trường (Environment Variable) thông qua phương thức System.getenv() để lấy khóa bí mật VNPay.
- Sử dụng tên biến môi trường là VNPAY_HASH_SECRET.
- Nếu biến môi trường không tồn tại, có giá trị null hoặc là chuỗi rỗng, phải ném ra một ngoại lệ phù hợp (ví dụ IllegalStateException) để ngăn hệ thống chạy với cấu hình không an toàn.
- Mã nguồn cần rõ ràng, dễ bảo trì và tuân thủ các nguyên tắc bảo mật trong phát triển phần mềm.

Hãy trả về mã nguồn Java hoàn chỉnh của lớp VNPayPaymentService.
```

---

## 2. Mã nguồn Java an toàn do AI sinh ra

```java
import java.util.Objects;

public class VNPayPaymentService {

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    /**
     * Đọc khóa bí mật từ biến môi trường.
     * Không lưu trữ trực tiếp khóa trong mã nguồn.
     */
    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                "VNPay HASH_SECRET chưa được cấu hình trong biến môi trường VNPAY_HASH_SECRET."
            );
        }

        return secret;
    }

    /**
     * Ví dụ phương thức xử lý tạo yêu cầu thanh toán.
     */
    public void createPayment(String orderId, double amount) {
        System.out.println("Đang tạo giao dịch VNPay cho đơn hàng: " + orderId);

        // Thực hiện logic tạo chữ ký (signature)
        // bằng hashSecret được lấy từ Environment Variable
        String secretUsed = hashSecret;

        // Các bước tiếp theo:
        // 1. Tạo dữ liệu request gửi VNPay
        // 2. Sinh chữ ký bảo mật bằng secretUsed
        // 3. Gửi request đến VNPay API
        // 4. Xử lý kết quả trả về

        System.out.println(
            "Giao dịch có số tiền: " + amount + " đã được khởi tạo."
        );
    }
}
```

---

## 3. Giải thích cải tiến bảo mật

Prompt mới đã loại bỏ hoàn toàn việc gửi API Key thật cho AI công cộng, tránh nguy cơ rò rỉ thông tin nhạy cảm.

Mã nguồn được sinh ra tuân thủ các nguyên tắc bảo mật:

* Không hardcode HASH_SECRET trong source code.
* Sử dụng `System.getenv()` để lấy khóa bí mật từ môi trường chạy ứng dụng.
* Thực hiện kiểm tra giá trị trả về, nếu biến môi trường bị thiếu hoặc rỗng sẽ ném `IllegalStateException` nhằm ngăn hệ thống hoạt động với cấu hình không an toàn.
* Giúp việc triển khai trên các môi trường Development, Testing và Production an toàn và dễ quản lý hơn.

```
```
