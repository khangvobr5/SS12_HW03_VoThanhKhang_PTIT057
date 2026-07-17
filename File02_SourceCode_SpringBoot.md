# BÀI TẬP 03: MÃ NGUỒN SPRING BOOT & SƠ ĐỒ KIẾN TRÚC

Tài liệu này bao gồm Sơ đồ kiến trúc (Architecture Diagram) theo chuẩn luồng dữ liệu 3 lớp và toàn bộ Mã nguồn API (Source Code) được viết bằng Spring Boot (Java) cho chức năng "Đăng ký mở tài khoản cơ bản".

---

## 1. Sơ đồ kiến trúc hệ thống (Architecture Diagram)
Mô tả luồng đi của dữ liệu từ Client gửi Request đăng ký tài khoản cho đến khi lưu trữ xuống Database và trả về Response.

```mermaid
flowchart LR
    %% Định dạng style
    classDef client fill:#f9ca24,stroke:#f0932b,stroke-width:2px,color:#222,shape:rect,rx:10
    classDef controller fill:#badc58,stroke:#6ab04c,stroke-width:2px,color:#222,shape:rect,rx:10
    classDef service fill:#7ed6df,stroke:#22a6b3,stroke-width:2px,color:#222,shape:rect,rx:10
    classDef repo fill:#e056fd,stroke:#be2edd,stroke-width:2px,color:#fff,shape:rect,rx:10
    classDef db fill:#ff7979,stroke:#eb4d4b,stroke-width:2px,color:#fff,shape:cylinder

    Client(("📱 Client\n(Mobile/Web)")):::client
    Controller["🎛️ AccountController\n(REST API)"]:::controller
    Service["⚙️ AccountService\n(Business Logic)"]:::service
    Repository["💾 AccountRepository\n(Spring Data JPA)"]:::repo
    Database[("🗄️ Database\n(MySQL/PostgreSQL)")]:::db

    Client -- "1. POST /api/v1/accounts/register\n(Request DTO)" --> Controller
    Controller -- "2. Validate Request\n3. Call Service" --> Service
    Service -- "4. Xử lý logic & Map DTO -> Entity\n5. Save Entity" --> Repository
    Repository -- "6. Insert Record" --> Database
    Database -- "7. Return Saved Entity" --> Repository
    Repository -- "8. Return Entity" --> Service
    Service -- "9. Map Entity -> Response DTO" --> Controller
    Controller -- "10. Return 200 OK\n(Response DTO)" --> Client
```

---

## 2. Mã nguồn (Source Code) Spring Boot

Dưới đây là mã nguồn tổng hợp đầy đủ các thành phần theo thiết kế 3 lớp (MVC) trong Spring Boot.

### 2.1. Lớp Entity: `Account.java`
Đại diện cho bảng `accounts` trong cơ sở dữ liệu.

```java
package com.abcbank.ekyc.entity;

import jakarta.persistence.*;
import lombok.*;
import java.time.LocalDateTime;

/**
 * Entity class đại diện cho thông tin tài khoản của khách hàng trong cơ sở dữ liệu.
 */
@Entity
@Table(name = "accounts")
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "full_name", nullable = false)
    private String fullName;

    @Column(name = "phone", nullable = false, unique = true)
    private String phone;

    @Column(name = "email", nullable = false, unique = true)
    private String email;

    @Column(name = "citizen_id", nullable = false, unique = true, length = 12)
    private String citizenId;

    @Column(name = "account_number", unique = true)
    private String accountNumber;

    @Column(name = "status")
    private String status;

    @Column(name = "created_at")
    private LocalDateTime createdAt;
}
```

### 2.2. Lớp DTO (Data Transfer Object)

**`RegisterAccountRequest.java`** - Payload từ Client gửi lên.
```java
package com.abcbank.ekyc.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.Data;

/**
 * DTO chứa dữ liệu yêu cầu từ Client để mở tài khoản.
 * Được tích hợp Data Validation để kiểm tra tính hợp lệ của Request.
 */
@Data
public class RegisterAccountRequest {

    @NotBlank(message = "Họ và tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(0[3|5|7|8|9])+([0-9]{8})$", message = "Số điện thoại không hợp lệ")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Định dạng email không hợp lệ")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    // Custom validation cho citizenId: Bắt buộc phải là chuỗi đúng 12 chữ số
    @Pattern(regexp = "^\\d{12}$", message = "Số CCCD phải bao gồm chính xác 12 chữ số")
    private String citizenId;
}
```

**`RegisterAccountResponse.java`** - Dữ liệu trả về cho Client.
```java
package com.abcbank.ekyc.dto;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * DTO chứa dữ liệu phản hồi (Response) cho Client sau khi mở tài khoản thành công.
 */
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class RegisterAccountResponse {
    private Long accountId;
    private String accountNumber;
    private String status;
}
```

### 2.3. Lớp Repository: `AccountRepository.java`
Giao tiếp với Database sử dụng Spring Data JPA.

```java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Repository interface để thực hiện các thao tác kết nối Database cho bảng Account.
 * Tự động kế thừa các hàm CRUD từ JpaRepository.
 */
@Repository
public interface AccountRepository extends JpaRepository<Account, Long> {
    
    // Khai báo các hàm kiểm tra sự tồn tại của số điện thoại, email, hoặc CCCD
    boolean existsByPhone(String phone);
    boolean existsByEmail(String email);
    boolean existsByCitizenId(String citizenId);
}
```

### 2.4. Lớp Service: Chứa Business Logic

**`AccountService.java`** (Interface)
```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;

/**
 * Interface định nghĩa các dịch vụ (nghiệp vụ) liên quan đến tài khoản khách hàng.
 */
public interface AccountService {
    RegisterAccountResponse registerNewAccount(RegisterAccountRequest request);
}
```

**`AccountServiceImpl.java`** (Implementation)
```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.Random;

/**
 * Lớp cài đặt (Implementation) xử lý logic nghiệp vụ mở tài khoản.
 */
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public RegisterAccountResponse registerNewAccount(RegisterAccountRequest request) {
        
        // 1. Kiểm tra điều kiện nghiệp vụ (Business validation)
        // Ném exception nếu số điện thoại, email hoặc CCCD đã được sử dụng bởi khách hàng khác
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new IllegalArgumentException("Số điện thoại đã được đăng ký.");
        }
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException("Số CCCD đã tồn tại trên hệ thống.");
        }
        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException("Email đã được đăng ký.");
        }

        // 2. Chuyển đổi dữ liệu từ DTO (Request) sang Entity để chuẩn bị lưu Database
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                // Gán trạng thái ban đầu của tài khoản khi tạo mới
                .status("PENDING") 
                .createdAt(LocalDateTime.now())
                .build();

        // 3. Giả lập logic sinh số tài khoản (Trong thực tế sẽ gọi API sang Core Banking)
        String generatedAccountNumber = generateMockAccountNumber();
        account.setAccountNumber(generatedAccountNumber);

        // 4. Lưu đối tượng Account vào Database thông qua Repository
        Account savedAccount = accountRepository.save(account);

        // 5. Chuyển đổi Entity vừa lưu thành DTO (Response) để trả về cho Client
        return RegisterAccountResponse.builder()
                .accountId(savedAccount.getId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }

    /**
     * Phương thức giả lập sinh ngẫu nhiên số tài khoản ngân hàng.
     */
    private String generateMockAccountNumber() {
        Random random = new Random();
        // Sinh số tài khoản có 10 chữ số
        long accNum = 1000000000L + random.nextInt(900000000);
        return String.valueOf(accNum);
    }
}
```

### 2.5. Lớp Controller: `AccountController.java`
Tiếp nhận Request và cung cấp API.

```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.RegisterAccountRequest;
import com.abcbank.ekyc.dto.RegisterAccountResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Lớp REST Controller tiếp nhận các HTTP Request từ Client liên quan đến Tài khoản (eKYC).
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    /**
     * API Endpoint: Đăng ký tài khoản mới.
     * 
     * @param request Payload (body) chứa thông tin đăng ký gửi từ Client. 
     *                Sử dụng @Valid để kích hoạt validation các trường theo ràng buộc trong DTO.
     * @return ResponseEntity bọc dữ liệu Response DTO cùng mã trạng thái HTTP 200 OK.
     */
    @PostMapping("/register")
    public ResponseEntity<RegisterAccountResponse> registerAccount(
            @Valid @RequestBody RegisterAccountRequest request) {
            
        // Chuyển tiếp Request xuống tầng Service để xử lý nghiệp vụ chính
        RegisterAccountResponse response = accountService.registerNewAccount(request);
        
        // Trả về kết quả thành công kèm thông tin tài khoản cho Client
        return new ResponseEntity<>(response, HttpStatus.OK);
    }
}
```
