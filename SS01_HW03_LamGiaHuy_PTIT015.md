# Bài 3: Sửa lỗi logic hàm tính thuế VAT

## 1. Prompt tối ưu

```text
Dưới đây là một đoạn code Java viết hàm tính thuế VAT (10%) cho hóa đơn sản phẩm:

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}

Đoạn code trên đang có một lỗi logic nghiêm trọng: không kiểm tra giá trị hóa đơn đầu vào. Nếu `amount` là số âm hoặc bằng 0, hàm vẫn tiến hành tính toán và trả về một giá trị thuế (âm hoặc 0) không hợp lệ, gây rủi ro sai lệch về nghiệp vụ hệ thống.

Hãy đóng vai là một chuyên gia lập trình Java. Nhiệm vụ của bạn là:
1. Chỉnh sửa lại đoạn code trên để chặn lỗi này. Cụ thể, nếu `amount <= 0`, hãy ném ra ngoại lệ `IllegalArgumentException` với thông báo lỗi rõ ràng.
2. Cung cấp một đoạn giải thích ngắn gọn về cách bạn đã xử lý và lý do tại sao lại thiết kế như vậy.
```

## 2. Phần minh chứng (Kết quả sinh ra từ AI)

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra tính hợp lệ của đầu vào (Fail-fast validation)
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn không hợp lệ. Số tiền phải lớn hơn 0, giá trị nhận được: " + amount);
        }
        return amount * 0.1;
    }
}
```

**Giải thích cách xử lý:**
- **Kiểm tra đầu vào sớm (Fail-fast):** Tôi đã bổ sung điều kiện `if (amount <= 0)` ngay đầu phương thức để chặn đứng lập tức các giá trị không hợp lệ trước khi máy tính thực hiện bất kỳ phép toán nào.
- **Ném ngoại lệ phù hợp:** Việc sử dụng `IllegalArgumentException` là cách chuẩn mực trong Java để báo hiệu một tham số truyền vào không đúng với yêu cầu. Điều này giúp ngăn ngừa các lỗi nghiệp vụ bị ẩn giấu (silent errors) và cảnh báo trực tiếp đến module đang gọi hàm này.
- **Thông báo lỗi tường minh:** Ngoại lệ được đi kèm với câu thông báo chi tiết (bao gồm cả giá trị lỗi thực tế) sẽ giúp các lập trình viên khác trong team dễ dàng debug và phát hiện vấn đề nếu gặp phải.
