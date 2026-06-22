# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn
**Đáp án: Phương án B**

---

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B là một ví dụ điển hình của việc áp dụng kỹ thuật **Chain-of-Thought (CoT)** kết hợp với cấu trúc **5 thành phần của một Prompt tối ưu**. Dưới đây là phân tích chi tiết:

### A. Kỹ thuật Chain-of-Thought (CoT)
CoT yêu cầu AI thực hiện suy luận từng bước (Dry-run bằng tay, phân tích công thức) trước khi đưa ra kết quả cuối cùng (mã nguồn Java). Điều này giúp:
- **Giảm thiểu sai sót logic:** AI phải tính toán bằng số liệu cụ thể ở bước 3, giúp tự phát hiện ra lỗi logic (như tính trùng lặp khoảng thu nhập, sai mốc ranh giới bậc thuế) trước khi mã hóa nó thành code.
- **Tách biệt pha thiết kế và pha sinh code:** AI thiết lập thuật toán trước, sau đó mới áp dụng cú pháp ngôn ngữ lập trình, tránh được việc vừa viết cú pháp vừa suy nghĩ thuật toán dẫn đến lỗi mã nguồn.
- **Dễ dàng kiểm thử (Debug):** Người dùng có thể dễ dàng kiểm tra xem AI hiểu đúng nghiệp vụ tính thuế hay không bằng cách xem phần giải trình các bước và kết quả Dry-run ở đầu ra.

### B. Cấu trúc 5 thành phần của Prompt trong Phương án B
1. **Vai trò (Role):** *"Đóng vai trò là một Java Developer chuyên nghiệp kiêm chuyên gia tài chính."* -> Định vị năng lực của AI để vừa hiểu sâu về lập trình Java, vừa hiểu rõ các thuật ngữ nghiệp vụ tài chính/thuế.
2. **Bối cảnh (Context):** Tích hợp từ phần bối cảnh hệ thống quản lý nhân sự Core HR.
3. **Nhiệm vụ (Task):** *"Viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến dựa trên thu nhập chịu thuế."* -> Xác định rõ ràng công việc cần làm.
4. **Ràng buộc (Constraints):** 
   - *"Sử dụng Java 17"* -> Đảm bảo tính hiện đại của code.
   - *"Kiểu dữ liệu BigDecimal để tránh sai số làm tròn tiền tệ"* -> Ràng buộc kỹ thuật tối quan trọng trong tài chính.
   - Định nghĩa rõ ràng 7 bậc thuế giả định để tránh AI tự bịa ra biểu thuế khác.
5. **Định dạng & Quy trình thực hiện (Output Format/CoT):** Yêu cầu cụ thể 4 bước suy luận từ phân tích giảm trừ, công thức bậc thuế, Dry-run bằng tay cho đến sinh code Java hoàn chỉnh.

---

## 3. Phân tích lý do loại trừ các phương án còn lại
### Phương án A:
- **Nhược điểm:** Đây là prompt Zero-shot quá ngắn gọn và mơ hồ.
- **Nguy cơ lỗi:**
  - **Sai lệch dữ liệu lịch sử:** Biểu thuế Việt Nam hiện hành có thể bị AI hiểu sai hoặc dùng dữ liệu cũ (do giới hạn tri thức của AI).
  - **Lỗi làm tròn:** Không chỉ định kiểu dữ liệu sẽ khiến AI sử dụng kiểu `double` hoặc `float`. Các kiểu dữ liệu dấu phẩy động (floating-point) này biểu diễn số dưới dạng nhị phân, dẫn đến các sai số làm tròn nghiêm trọng (ví dụ: `0.1 + 0.2` ra `0.30000000000000004`), điều tối kỵ trong ngành tài chính.
  - **Mơ hồ:** Yêu cầu "tối ưu nhất" không rõ ràng (tối ưu về tốc độ, về bộ nhớ, hay về độ ngắn gọn của code).

### Phương án C:
- **Nhược điểm:** Yêu cầu sử dụng Parallel Stream để tính toán các bậc thuế lũy tiến.
- **Nguy cơ lỗi & Phản tác dụng (Over-engineering):**
  - Việc tính thuế lũy tiến cho một cá nhân chỉ gồm tối đa 7 bậc thuế. Đây là một phép toán cực kỳ nhỏ có độ phức tạp thời gian là $O(1)$ hoặc $O(N)$ với $N=7$.
  - Sử dụng Parallel Stream sẽ tạo ra các thread phụ (ForkJoinPool), thực hiện chia nhỏ bài toán và gộp kết quả. Việc quản lý luồng, chuyển ngữ cảnh (context switch) và đồng bộ hóa sẽ tạo ra overhead cực kỳ lớn, làm **giảm hiệu năng nghiêm trọng** thay vì tối ưu hóa.
  - Phép toán tính lũy tiến bậc sau phụ thuộc vào kết quả bậc trước (phép tính tuần tự), việc cố gắng song song hóa nó là sai lầm về mặt tư duy thiết kế kiến trúc thuật toán.
  - Thiếu ràng buộc về độ chính xác tính toán (`BigDecimal`), dễ dẫn đến sai số làm tròn giống Phương án A.

---

## 4. Mã nguồn Java hoàn chỉnh tính thuế TNCN (Sinh ra từ Prompt B)

Dưới đây là mã nguồn Java 17 hoàn chỉnh sử dụng `BigDecimal` để tính toán chính xác thuế TNCN lũy tiến, kèm theo các bước phân tích tự động từ AI:

### Phân tích và Dry-run bằng tay:
1. **Dữ liệu đầu vào:**
   - Tổng thu nhập (Gross): 30,000,000 VND.
   - Người phụ thuộc: 1 người.
   - Bảo hiểm: 0 VND (theo đề bài dry-run không bảo hiểm).
2. **Tính toán các khoản giảm trừ:**
   - Giảm trừ bản thân: 11,000,000 VND.
   - Giảm trừ người phụ thuộc: $1 \times 4,400,000 = 4,400,000$ VND.
   - Tổng giảm trừ: $11,000,000 + 4,400,000 = 15,400,000$ VND.
3. **Thu nhập tính thuế:**
   - Thu nhập tính thuế = Tổng thu nhập - Giảm trừ = $30,000,000 - 15,400,000 = 14,600,000$ VND.
4. **Áp dụng biểu thuế lũy tiến từng phần:**
   - **Bậc 1 (đến 5M):** Thuế suất 5% đối với khoản 5M đầu tiên:
     $$\text{Thuế Bậc 1} = 5,000,000 \times 0.05 = 250,000 \text{ VND}$$
   - **Bậc 2 (trên 5M đến 10M):** Thuế suất 10% đối với khoản 5M tiếp theo:
     $$\text{Thuế Bậc 2} = (10,000,000 - 5,000,000) \times 0.10 = 500,000 \text{ VND}$$
   - **Bậc 3 (trên 10M đến 18M):** Phần thu nhập còn lại rơi vào bậc này là: $14,600,000 - 10,000,000 = 4,600,000$ VND. Thuế suất 15%:
     $$\text{Thuế Bậc 3} = 4,600,000 \times 0.15 = 690,000 \text{ VND}$$
   - **Tổng thuế TNCN phải nộp:**
     $$\text{Tổng Thuế} = 250,000 + 500,000 + 690,000 = 1,440,000 \text{ VND}$$

### Mã nguồn Java:

```java
package com.corehr.payroll;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;

public class PersonalIncomeTaxCalculator {

    // Các hằng số giảm trừ gia cảnh
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION_RATE = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105"); // 10.5%

    // Cấu trúc định nghĩa bậc thuế
    private static class TaxBracket {
        final BigDecimal limit;      // Hạn mức tối đa của bậc (null nếu là vô hạn)
        final BigDecimal rate;       // Thuế suất (ví dụ: 0.05 cho 5%)

        TaxBracket(BigDecimal limit, BigDecimal rate) {
            this.limit = limit;
            this.rate = rate;
        }
    }

    // Định nghĩa biểu thuế lũy tiến từng phần
    private static final List<TaxBracket> TAX_TABLE = List.of(
        new TaxBracket(new BigDecimal("5000000"), new BigDecimal("0.05")),   // Bậc 1
        new TaxBracket(new BigDecimal("10000000"), new BigDecimal("0.10")),  // Bậc 2
        new TaxBracket(new BigDecimal("18000000"), new BigDecimal("0.15")),  // Bậc 3
        new TaxBracket(new BigDecimal("32000000"), new BigDecimal("0.20")),  // Bậc 4
        new TaxBracket(new BigDecimal("52000000"), new BigDecimal("0.25")),  // Bậc 5
        new TaxBracket(new BigDecimal("80000000"), new BigDecimal("0.30")),  // Bậc 6
        new TaxBracket(null, new BigDecimal("0.35"))                         // Bậc 7
    );

    /**
     * Hàm tính toán thuế TNCN lũy tiến từ tổng thu nhập, số người phụ thuộc và có tính bảo hiểm hay không.
     *
     * @param grossIncome       Tổng thu nhập (VND)
     * @param numberOfDependents Số người phụ thuộc
     * @param includeInsurance  Có tính bảo hiểm bắt buộc (10.5%) hay không
     * @return Thuế TNCN phải nộp (VND)
     */
    public static BigDecimal calculateTax(BigDecimal grossIncome, int numberOfDependents, boolean includeInsurance) {
        if (grossIncome == null || grossIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 1. Tính khoản giảm trừ bảo hiểm (10.5% tổng thu nhập nếu có)
        BigDecimal insuranceDeduction = BigDecimal.ZERO;
        if (includeInsurance) {
            insuranceDeduction = grossIncome.multiply(INSURANCE_RATE);
        }

        // 2. Tính giảm trừ gia cảnh người phụ thuộc
        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION_RATE.multiply(new BigDecimal(numberOfDependents));

        // 3. Tổng các khoản giảm trừ
        BigDecimal totalDeductions = PERSONAL_DEDUCTION.add(dependentDeduction).add(insuranceDeduction);

        // 4. Xác định thu nhập tính thuế (Taxable Income)
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);

        // Nếu thu nhập tính thuế nhỏ hơn hoặc bằng 0 thì không phải nộp thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        // 5. Tính toán thuế lũy tiến từng phần
        for (TaxBracket bracket : TAX_TABLE) {
            if (bracket.limit == null) {
                // Bậc cuối cùng (Bậc 7 - Không giới hạn trên)
                BigDecimal taxableAmountInBracket = taxableIncome.subtract(previousLimit);
                if (taxableAmountInBracket.compareTo(BigDecimal.ZERO) > 0) {
                    BigDecimal taxInBracket = taxableAmountInBracket.multiply(bracket.rate);
                    totalTax = totalTax.add(taxInBracket);
                }
                break; // Đã đạt bậc cuối, kết thúc vòng lặp
            }

            // Các bậc từ 1 đến 6
            if (taxableIncome.compareTo(bracket.limit) > 0) {
                // Thu nhập vượt quá hạn mức bậc này -> tính thuế trần của bậc này
                BigDecimal bracketRange = bracket.limit.subtract(previousLimit);
                BigDecimal taxInBracket = bracketRange.multiply(bracket.rate);
                totalTax = totalTax.add(taxInBracket);
                previousLimit = bracket.limit;
            } else {
                // Thu nhập nằm trong bậc này -> tính thuế trên phần chênh lệch và dừng lại
                BigDecimal taxableAmountInBracket = taxableIncome.subtract(previousLimit);
                if (taxableAmountInBracket.compareTo(BigDecimal.ZERO) > 0) {
                    BigDecimal taxInBracket = taxableAmountInBracket.multiply(bracket.rate);
                    totalTax = totalTax.add(taxInBracket);
                }
                break; // Đã tính hết phần thu nhập chịu thuế
            }
        }

        return totalTax.setScale(2, RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {
        // Ví dụ Dry-run: gross 30 triệu VND, 1 người phụ thuộc, không bảo hiểm
        BigDecimal gross = new BigDecimal("30000000");
        int dependents = 1;
        boolean includeInsurance = false;

        BigDecimal tax = calculateTax(gross, dependents, includeInsurance);
        System.out.println("Tổng thu nhập: 30,000,000 VND");
        System.out.println("Số người phụ thuộc: 1");
        System.out.println("Tính bảo hiểm: Không");
        System.out.println("Thuế TNCN phải nộp: " + tax.toPlainString() + " VND");
    }
}
```
