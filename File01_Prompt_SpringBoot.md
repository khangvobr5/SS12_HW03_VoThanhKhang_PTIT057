# Prompt sinh mã nguồn API Spring Boot cho hệ thống eKYC

Dưới đây là câu lệnh (Prompt) được thiết kế để yêu cầu AI (như ChatGPT, Gemini) đóng vai Senior Backend Developer và tự động sinh ra mã nguồn API Spring Boot.

**Nội dung Prompt:**

```text
Đóng vai là một Senior Backend Developer. Dựa vào tài liệu SRS phần đăng ký mở tài khoản (eKYC), hãy xây dựng mã nguồn (source code) Java sử dụng framework Spring Boot để tạo API endpoint cho chức năng "Đăng ký mở tài khoản cơ bản".

1. Thông tin API:
- Input (Request): fullName, phone, email, citizenId (Số CCCD).
- Output (Response): accountId, accountNumber, status (PENDING/ACTIVE).

2. Cấu trúc thiết kế 3 lớp (MVC): 
Sinh đầy đủ các class chuẩn chỉnh của Spring Boot, bao gồm:
- Entity (JPA Entity ánh xạ xuống Database).
- DTO (Request/Response object riêng biệt).
- Repository (Sử dụng Spring Data JPA).
- Service (Tạo Interface và Class Implementation).
- Controller (Xây dựng REST API, sử dụng Mapping phù hợp).

3. Yêu cầu chất lượng code:
- Thêm JavaDoc giải thích mục đích cho các class và method quan trọng.
- Thêm comment bằng tiếng Việt trong các đoạn logic xử lý bên trong method để giải thích nghiệp vụ.
- Áp dụng Data Validation đầy đủ cho Request DTO thông qua các Annotation của jakarta.validation. Ví dụ: @NotBlank, @Email, và sử dụng @Pattern với Regex để bắt buộc trường citizenId phải đúng 12 chữ số.

4. Bonus - Sơ đồ kiến trúc:
Hãy sinh một sơ đồ kiến trúc hệ thống (Architecture Diagram) bằng ngôn ngữ Mermaid để diễn giải trực quan luồng đi của dữ liệu từ: Client -> Controller -> Service -> Repository -> Database.
```
