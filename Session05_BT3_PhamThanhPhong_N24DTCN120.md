# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn code ban đầu tuy chạy được trên môi trường thử nghiệm đơn giản nhưng chứa các lỗ hổng chí mạng khi đưa lên môi trường Production:

1. **Thiếu Quản lý Giao dịch (No Transaction Management):**
   - Chuyển tiền là nghiệp vụ gồm 2 bước cập nhật dữ liệu: trừ tiền tài khoản gửi và cộng tiền tài khoản nhận. Do thiếu `@Transactional`, nếu tiến trình bị sập hoặc gặp lỗi kết nối cơ sở dữ liệu ngay sau khi cập nhật tài khoản gửi nhưng trước khi cập nhật tài khoản nhận, người gửi sẽ bị trừ mất tiền còn người nhận vẫn không nhận được tiền. Điều này vi phạm tính nguyên tử (**Atomicity**) của thuộc tính ACID.
2. **Thiếu Kiểm duyệt Dữ liệu đầu vào (No Data Validation):**
   - Hàm sử dụng phương thức `orElse(null)` nhưng không kiểm tra biến `from` hay `to` có bị `null` hay không trước khi gọi `.getBalance()`. Việc này chắc chắn dẫn đến lỗi sập chương trình `NullPointerException` nếu truyền vào ID tài khoản không tồn tại.
   - Không kiểm tra điều kiện số tiền âm (`amount <= 0`). Người dùng có thể chuyển một số tiền âm để tự tăng số dư của tài khoản gửi (trộm tiền hệ thống).
   - Không kiểm tra điều kiện số dư tài khoản gửi có đủ để chuyển hay không (`from.getBalance() < amount`), dẫn đến việc tài khoản có thể bị âm tiền bất hợp pháp.
3. **Thiếu Xử lý Ngoại lệ (No Exception Handling):**
   - Không bắt ngoại lệ hay ném ra các Custom Exception rõ ràng cho tầng nghiệp vụ (như `DuplicateKeyException`, `NotFoundException`, `InsufficientBalanceException`). Việc này làm cho lớp Controller bên trên không thể trả về mã lỗi HTTP thích hợp (như 400 Bad Request, 404 Not Found) cho client.
4. **Thiếu Nhật ký Hệ thống (No Logging):**
   - Hoàn toàn không ghi nhận vết giao dịch (Logs). Trong hệ thống ngân hàng, việc ghi log chi tiết (thời gian, tài khoản gửi, tài khoản nhận, trạng thái thành công/thất bại) là bắt buộc để phục vụ công tác đối soát và bảo mật thông tin.

---

## 2. Thiết kế chuỗi Prompt cải tiến đầu ra (3 vòng)

### Vòng 1: Cải thiện tính mạnh mẽ (Robustness)
> **Nội dung Prompt:**
> *"Hãy đóng vai trò là một Java Senior Developer. Hãy giúp tôi tối ưu hóa lớp `AccountService` dưới đây để đảm bảo tính mạnh mẽ (Robustness) bằng cách kiểm tra các điều kiện đầu vào chặt chẽ.
> Yêu cầu:
> 1. Kiểm tra nếu tài khoản gửi (`from`) hoặc tài khoản nhận (`to`) không tìm thấy trong cơ sở dữ liệu (kết quả `Optional.findById()` trả về rỗng). Hãy ném ra một ngoại lệ tự định nghĩa có tên là `AccountNotFoundException` kèm thông tin ID tài khoản không tìm thấy.
> 2. Kiểm tra nếu số tiền chuyển (`amount`) nhỏ hơn hoặc bằng 0. Ném ra ngoại lệ `InvalidAmountException` với thông điệp rõ ràng.
> 3. Kiểm tra nếu số dư tài khoản gửi không đủ để thực hiện giao dịch (`from.getBalance() < amount`). Ném ra ngoại lệ `InsufficientBalanceException`.
> 
> Mã nguồn gốc:
> [Dán mã nguồn gốc vào đây]"*

### Vòng 2: Cải tiến cấu trúc và tính dễ bảo trì (Maintainability/Clean Code)
> **Nội dung Prompt:**
> *"Dựa trên mã nguồn Java đã được cải tiến ở vòng 1, hãy tiếp tục tối ưu hóa nó để tăng tính dễ bảo trì và đúng chuẩn Clean Code của dự án Spring Boot lớn:
> Yêu cầu:
> 1. Thêm annotation `@Transactional` (từ gói `org.springframework.transaction.annotation`) cho phương thức `transfer` để đảm bảo tính toàn vẹn giao dịch (ACID), tự động rollback dữ liệu nếu có bất kỳ ngoại lệ Runtime nào xảy ra.
> 2. Sử dụng annotation `@RequiredArgsConstructor` của thư viện Lombok để thực hiện Dependency Injection thông qua constructor cho thuộc tính `AccountRepository`.
> 3. Tích hợp ghi nhật ký hệ thống bằng annotation `@Slf4j` của Lombok. Thực hiện log thông tin dạng log.info khi bắt đầu giao dịch chuyển khoản, log.info khi giao dịch thành công và log.error kèm chi tiết ngoại lệ nếu giao dịch thất bại ở mỗi nhánh kiểm tra."*

### Vòng 3: Tinh chỉnh đặc thù (Context-specific Tuning)
> **Nội dung Prompt:**
> *"Từ mã nguồn đã hoàn thiện ở vòng 2, hãy thực hiện tinh chỉnh đầu ra cuối cùng để khớp với yêu cầu hệ thống thực tế:
> Yêu cầu:
> 1. Thay đổi kiểu trả về của phương thức `transfer` từ `void` sang một đối tượng có tên là `TransactionResult`. Hãy thiết kế class `TransactionResult` này sử dụng Lombok chứa các trường: `transactionId` (String), `status` (String - SUCCESS/FAILED), `message` (String), `timestamp` (LocalDateTime) và `newSourceBalance` (double).
> 2. Viết một JUnit 5 Test Case sử dụng thư viện Mockito để kiểm thử trường hợp chuyển tiền thất bại do tài khoản nguồn không đủ số dư. Cần cấu hình mock hành vi của `AccountRepository` và kiểm chứng phương thức `transfer` ném ra ngoại lệ `InsufficientBalanceException` một cách chính xác."*

---

## 3. Mã nguồn Java và JUnit Test Case đã tối ưu hoàn chỉnh

Dưới đây là toàn bộ các lớp ngoại lệ, thực thể, mã nguồn dịch vụ và test case hoàn chỉnh được sinh ra sau chuỗi 3 lượt prompt cải tiến liên tiếp:

### 1. Định nghĩa các ngoại lệ nghiệp vụ tự tạo
```java
// AccountNotFoundException.java
public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) {
        super(message);
    }
}

// InvalidAmountException.java
public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(String message) {
        super(message);
    }
}

// InsufficientBalanceException.java
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

### 2. Lớp kết quả giao dịch (`TransactionResult.java`)
```java
import lombok.Builder;
import lombok.Getter;
import lombok.ToString;
import java.time.LocalDateTime;

@Getter
@Builder
@ToString
public class TransactionResult {
    private final String transactionId;
    private final String status;
    private final String message;
    private final LocalDateTime timestamp;
    private final double newSourceBalance;
}
```

### 3. Thực thể tài khoản giả lập (`Account.java`)
```java
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private Long id;
    private double balance;
}
```

### 4. Lớp dịch vụ xử lý chuyển khoản hoàn chỉnh (`AccountService.java`)
```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.LocalDateTime;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    /**
     * Thực hiện chuyển tiền giữa hai tài khoản ngân hàng.
     * Phương thức được bảo vệ bằng Spring Transaction để đảm bảo tính ACID.
     */
    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TxId: {}] Bắt đầu xử lý chuyển khoản từ tài khoản {} sang tài khoản {} với số tiền: {}", 
                 txId, fromAccountId, toAccountId, amount);

        // 1. Kiểm tra số tiền chuyển lệ phí hợp lệ
        if (amount <= 0) {
            log.error("[TxId: {}] Giao dịch thất bại: Số tiền chuyển phải lớn hơn 0 (amount = {})", txId, amount);
            throw new InvalidAmountException("Số tiền chuyển khoản phải lớn hơn 0.");
        }

        // 2. Tìm kiếm và kiểm tra sự tồn tại của tài khoản gửi
        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.error("[TxId: {}] Giao dịch thất bại: Không tìm thấy tài khoản nguồn {}", txId, fromAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản nguồn với ID: " + fromAccountId);
                });

        // 3. Tìm kiếm và kiểm tra sự tồn tại của tài khoản nhận
        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.error("[TxId: {}] Giao dịch thất bại: Không tìm thấy tài khoản đích {}", txId, toAccountId);
                    return new AccountNotFoundException("Không tìm thấy tài khoản đích với ID: " + toAccountId);
                });

        // 4. Kiểm tra số dư tài khoản gửi
        if (from.getBalance() < amount) {
            log.error("[TxId: {}] Giao dịch thất bại: Tài khoản nguồn {} không đủ số dư (Số dư hiện tại: {}, Số tiền chuyển: {})", 
                      txId, fromAccountId, from.getBalance(), amount);
            throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch.");
        }

        // 5. Thực hiện trừ tiền tài khoản gửi và cộng tiền tài khoản nhận
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        // 6. Lưu trữ thông tin thay đổi vào cơ sở dữ liệu
        accountRepository.save(from);
        accountRepository.save(to);

        log.info("[TxId: {}] Giao dịch chuyển khoản thành công từ {} sang {} số tiền {}. Số dư mới của tài khoản gửi: {}", 
                 txId, fromAccountId, toAccountId, amount, from.getBalance());

        // 7. Trả về kết quả giao dịch
        return TransactionResult.builder()
                .transactionId(txId)
                .status("SUCCESS")
                .message("Chuyển tiền thành công.")
                .timestamp(LocalDateTime.now())
                .newSourceBalance(from.getBalance())
                .build();
    }
}
```

### 5. Mã nguồn JUnit 5 và Mockito Test Case (`AccountServiceTest.java`)
```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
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
        // Khởi tạo các đối tượng tài khoản mẫu trước mỗi test case
        fromAccount = new Account(1L, 500.0); // Tài khoản nguồn có 500$
        toAccount = new Account(2L, 200.0);   // Tài khoản đích có 200$
    }

    @Test
    void testTransfer_InsufficientBalance_ThrowsException() {
        // Cấu hình hành vi giả lập cho Repository
        when(accountRepository.findById(1L)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(toAccount));

        double transferAmount = 600.0; // Yêu cầu chuyển 600$ (vượt quá số dư 500$)

        // Thực hiện chạy thử nghiệm và kiểm chứng ngoại lệ được ném ra
        InsufficientBalanceException exception = assertThrows(
            InsufficientBalanceException.class,
            () -> accountService.transfer(1L, 2L, transferAmount)
        );

        // Kiểm tra thông điệp ngoại lệ trả về
        assertEquals("Số dư tài khoản không đủ để thực hiện giao dịch.", exception.getMessage());

        // Kiểm tra xem Repository không gọi lưu thông tin khi bị lỗi
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```
