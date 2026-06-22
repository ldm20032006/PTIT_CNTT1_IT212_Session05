# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

## 1. Phân tích lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn mã của lập trình viên tập sự tuy chạy được nhưng chứa đựng nhiều lỗi bảo mật và vận hành cực kỳ nguy hại ở cấp độ dự án lớn (Production):

1. **Thiếu quản lý giao dịch (No Transaction Management):**
   - Không có annotation `@Transactional` của Spring. Nếu việc cập nhật tài khoản `from` thành công nhưng khi cập nhật tài khoản `to` bị lỗi (ví dụ: mất kết nối DB, khóa ngoại bị lỗi, DB quá tải), tiền sẽ bị trừ ở tài khoản gửi nhưng không được cộng vào tài khoản nhận. Điều này vi phạm tính **Atomicity** (Nguyên tử) của hệ thống giao dịch ACID, gây thất thoát tiền tệ nghiêm trọng.
2. **Lỗi NullPointerException (NPE) tiềm ẩn:**
   - Việc sử dụng `.orElse(null)` trả về thực thể `null`. Khi tài khoản gửi hoặc nhận không tồn tại trong DB, dòng code `from.getBalance()` và `to.getBalance()` sẽ ném ra lỗi `NullPointerException` làm chết luồng xử lý đột ngột mà không có bất kỳ thông báo lỗi nghiệp vụ nào rõ ràng.
3. **Thiếu Validation (Kiểm tra tính hợp lệ đầu vào):**
   - Không kiểm tra tham số đầu vào: `amount` có thể âm hoặc bằng không (nếu âm, tài khoản gửi sẽ được cộng thêm tiền, tài khoản nhận bị trừ tiền - lỗi đảo ngược giao dịch).
   - Không kiểm tra xem số dư tài khoản gửi (`from.getBalance()`) có đủ để thực hiện giao dịch hay không. Cho phép số dư bị âm vô tội vạ.
   - Không kiểm tra xem `fromAccountId` và `toAccountId` có bị trùng nhau hay không (chuyển khoản cho chính mình).
4. **Sai số do kiểu dữ liệu `double`:**
   - Số dư tài khoản và số tiền chuyển dùng kiểu `double`. Kiểu dữ liệu này không phù hợp cho tiền tệ vì gây ra sai số làm tròn khi thực hiện các phép tính cộng/trừ liên tục. Cần thay bằng `BigDecimal` hoặc kiểu `long` (lưu trữ theo đơn vị tiền tệ nhỏ nhất như xu, hào).
5. **Thiếu Logging và Exception Handling chuyên nghiệp:**
   - Không ghi lại nhật ký (log) hành trình giao dịch (ai chuyển cho ai, lúc nào, số tiền bao nhiêu). Khi xảy ra tranh chấp hoặc lỗi, quản trị viên không có manh mối để trace hệ thống.
   - Hệ thống ném ra Exception chung chung của JVM thay vì các Custom Exception rõ ràng cho từng lỗi nghiệp vụ (ví dụ: `AccountNotFoundException`, `InsufficientBalanceException`).
6. **Vấn đề tranh chấp tài nguyên (Concurrency / Race Conditions):**
   - Khi có nhiều giao dịch chuyển/rút tiền đồng thời trên cùng một tài khoản, đoạn code này sẽ gây ra lỗi **Lost Update** (Cập nhật bị ghi đè) do đọc số dư cũ rồi ghi đè số dư mới mà không có cơ chế Locking (như Optimistic Locking `@Version` hoặc Pessimistic Locking).

---

## 2. Chuỗi Prompt cải tiến đầu ra (3 vòng liên tiếp)

### Vòng 1: Cải thiện tính vững chắc (Robustness)
**Nội dung Prompt:**
```text
Hãy đóng vai trò là một Senior Java Developer. Tôi có một hàm chuyển tiền Java cần cải tiến độ tin cậy và kiểm soát lỗi nghiệp vụ.

Nhiệm vụ của bạn trong vòng này:
1. Hãy bổ sung kiểm tra null cho các thực thể Account sau khi tìm kiếm từ Repository. Nếu null, hãy ném ra ngoại lệ tự định nghĩa AccountNotFoundException.
2. Kiểm tra tính hợp lệ của số tiền chuyển (amount): số tiền chuyển phải lớn hơn 0 (không chấp nhận số tiền âm hoặc bằng 0). Nếu không hợp lệ, ném ra InvalidAmountException.
3. Kiểm tra số dư tài khoản gửi: số dư hiện tại của tài khoản gửi phải lớn hơn hoặc bằng số tiền cần chuyển. Nếu không đủ, ném ra InsufficientBalanceException.
4. Chuyển đổi kiểu dữ liệu tiền tệ từ double sang BigDecimal để đảm bảo độ chính xác tài chính tuyệt đối.

Hãy sinh ra mã nguồn của các Custom Exception và cập nhật lại Class AccountService theo các yêu cầu trên.
```

### Vòng 2: Tối ưu hóa Clean Code & Tính toàn vẹn giao dịch (Maintainability & Clean Code)
**Nội dung Prompt:**
```text
Tiếp tục phát triển từ mã nguồn ở Vòng 1. Bây giờ chúng ta cần nâng cấp cấu trúc code lên chuẩn Spring Boot và đảm bảo an toàn giao dịch.

Nhiệm vụ của bạn trong vòng này:
1. Sử dụng Spring Transaction Management bằng cách thêm annotation @Transactional để đảm bảo tính nguyên tử (Atomicity) cho toàn bộ hành vi chuyển tiền. Giải thích ngắn gọn cơ chế rollback khi có lỗi xảy ra.
2. Tích hợp thư viện Lombok để loại bỏ boilerplate code (sử dụng @RequiredArgsConstructor thay vì viết Constructor thủ công).
3. Sử dụng annotation @Slf4j của Lombok để cấu hình logging chuyên nghiệp. Hãy log đầy đủ các sự kiện quan trọng: Bắt đầu giao dịch, thực hiện trừ tiền tài khoản gửi, cộng tiền tài khoản nhận, hoàn tất giao dịch, và log lỗi chi tiết (error log) khi xảy ra ngoại lệ.

Hãy cập nhật mã nguồn Java của Class AccountService.
```

### Vòng 3: Tinh chỉnh nghiệp vụ & Viết Unit Test (Context-specific Tuning)
**Nội dung Prompt:**
```text
Đây là vòng tinh chỉnh cuối cùng cho chức năng chuyển khoản. 

Nhiệm vụ của bạn trong vòng này:
1. Định nghĩa đối tượng kết quả trả về chuẩn TransactionResult chứa các trường: transactionId (String UUID), status (Enum: SUCCESS, FAILED), amount (BigDecimal), message (String), và timestamp (LocalDateTime). Hàm transfer lúc này sẽ trả về TransactionResult thay vì void.
2. Viết một lớp kiểm thử JUnit 5 (JUnit Test) hoàn chỉnh sử dụng thư viện Mockito để kiểm thử trường hợp chuyển tiền thất bại do "không đủ số dư" (Insufficient Balance). Hãy mock AccountRepository và đảm bảo test case kiểm chứng được: exception được ném ra đúng loại và dữ liệu số dư không bị thay đổi.

Hãy sinh ra toàn bộ mã nguồn Java của Service, DTO, Entity giả lập và Test Case tương ứng.
```

---

## 3. Mã nguồn Java và Test Case JUnit đã tối ưu (Sinh từ vòng 3)

Dưới đây là cấu trúc mã nguồn hoàn chỉnh đã được tinh chỉnh qua 3 vòng:

### 3.1. Các Class Ngoại lệ Tự định nghĩa (Custom Exceptions)

```java
package com.bank.exception;

public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.bank.exception;

public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(String message) {
        super(message);
    }
}
```

```java
package com.bank.exception;

public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

### 3.2. DTO Kết quả Giao dịch & Thực thể (Models)

```java
package com.bank.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionResult(
    String transactionId,
    TransactionStatus status,
    BigDecimal amount,
    String message,
    LocalDateTime timestamp
) {
    public enum TransactionStatus {
        SUCCESS, FAILED
    }
}
```

```java
package com.bank.entity;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.math.BigDecimal;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private Long id;
    private BigDecimal balance;
}
```

### 3.3. Tầng Repository Interface

```java
package com.bank.repository;

import com.bank.entity.Account;
import java.util.Optional;

public interface AccountRepository {
    Optional<Account> findById(Long id);
    Account save(Account account);
}
```

### 3.4. Lớp Dịch vụ đã Cải tiến (AccountService.java)

```java
package com.bank.service;

import com.bank.dto.TransactionResult;
import com.bank.entity.Account;
import com.bank.exception.AccountNotFoundException;
import com.bank.exception.InsufficientBalanceException;
import com.bank.exception.InvalidAmountException;
import com.bank.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    /**
     * Thực hiện chuyển tiền giữa hai tài khoản ngân hàng một cách an toàn.
     * Transactional đảm bảo rollback tự động nếu xảy ra bất kỳ RuntimeException nào.
     */
    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TX-{}] Khởi chạy giao dịch chuyển khoản từ TK {} -> TK {}, Số tiền: {}", 
                 txId, fromAccountId, toAccountId, amount);

        // 1. Kiểm tra số tiền hợp lệ
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            log.error("[TX-{}] Giao dịch thất bại: Số tiền chuyển phải lớn hơn 0", txId);
            throw new InvalidAmountException("Số tiền chuyển khoản phải lớn hơn 0 VND.");
        }

        // Kiểm tra chuyển cho chính mình
        if (fromAccountId.equals(toAccountId)) {
            log.error("[TX-{}] Giao dịch thất bại: Tài khoản nguồn và tài khoản đích trùng nhau", txId);
            throw new InvalidAmountException("Không thể tự chuyển khoản cho chính mình.");
        }

        // 2. Tìm kiếm và kiểm tra tài khoản nguồn
        Account fromAccount = accountRepository.findById(fromAccountId)
            .orElseThrow(() -> {
                log.error("[TX-{}] Không tìm thấy tài khoản gửi với ID: {}", txId, fromAccountId);
                return new AccountNotFoundException("Tài khoản gửi không tồn tại.");
            });

        // 3. Tìm kiếm và kiểm tra tài khoản đích
        Account toAccount = accountRepository.findById(toAccountId)
            .orElseThrow(() -> {
                log.error("[TX-{}] Không tìm thấy tài khoản nhận với ID: {}", txId, toAccountId);
                return new AccountNotFoundException("Tài khoản nhận không tồn tại.");
            });

        // 4. Kiểm tra số dư tài khoản gửi
        if (fromAccount.getBalance().compareTo(amount) < 0) {
            log.error("[TX-{}] Tài khoản gửi {} không đủ số dư. Số dư hiện có: {}, Số tiền yêu cầu: {}", 
                      txId, fromAccountId, fromAccount.getBalance(), amount);
            throw new InsufficientBalanceException("Số dư tài khoản gửi không đủ để thực hiện giao dịch.");
        }

        // 5. Thực hiện trừ/cộng tiền trực tiếp
        fromAccount.setBalance(fromAccount.getBalance().subtract(amount));
        toAccount.setBalance(toAccount.getBalance().add(amount));

        // 6. Ghi dữ liệu xuống DB
        accountRepository.save(fromAccount);
        log.info("[TX-{}] Đã cập nhật trừ tiền thành công tài khoản gửi: {}", txId, fromAccountId);

        accountRepository.save(toAccount);
        log.info("[TX-{}] Đã cập nhật cộng tiền thành công tài khoản nhận: {}", txId, toAccountId);

        log.info("[TX-{}] Giao dịch hoàn tất thành công.", txId);
        
        return new TransactionResult(
            txId,
            TransactionResult.TransactionStatus.SUCCESS,
            amount,
            "Giao dịch chuyển tiền thực hiện thành công.",
            LocalDateTime.now()
        );
    }
}
```

### 3.5. JUnit 5 Test Case (AccountServiceTest.java)

```java
package com.bank.service;

import com.bank.entity.Account;
import com.bank.exception.InsufficientBalanceException;
import com.bank.repository.AccountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account fromAccount;
    private Account toAccount;

    @BeforeEach
    void setUp() {
        // Khởi tạo các tài khoản giả lập
        fromAccount = new Account(1L, new BigDecimal("500000")); // Số dư: 500k
        toAccount = new Account(2L, new BigDecimal("100000"));   // Số dư: 100k
    }

    @Test
    @DisplayName("Ném lỗi InsufficientBalanceException khi tài khoản gửi không đủ số dư")
    void testTransfer_InsufficientBalance_ThrowsException() {
        // Arrange (Chuẩn bị dữ liệu và mock hành vi)
        Long fromId = 1L;
        Long toId = 2L;
        BigDecimal transferAmount = new BigDecimal("600000"); // Yêu cầu chuyển 600k (vượt quá 500k hiện có)

        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        // Act & Assert (Thực hiện hành động và kiểm chứng lỗi)
        InsufficientBalanceException exception = assertThrows(
            InsufficientBalanceException.class,
            () -> accountService.transfer(fromId, toId, transferAmount),
            "Mong đợi hàm ném ra InsufficientBalanceException do số dư không đủ"
        );

        assertEquals("Số dư tài khoản gửi không đủ để thực hiện giao dịch.", exception.getMessage());

        // Kiểm chứng số dư của hai tài khoản không được thay đổi (không bị trừ/cộng tiền)
        assertEquals(new BigDecimal("500000"), fromAccount.getBalance());
        assertEquals(new BigDecimal("100000"), toAccount.getBalance());

        // Kiểm chứng không có hành động save nào được gọi lên DB khi xảy ra lỗi validation số dư
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```
