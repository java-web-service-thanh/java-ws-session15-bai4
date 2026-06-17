## 📌 Phần 1 - Phân tích logic & Tư duy kiến trúc Security

### 1. Vai trò và chức năng của UserDetailsService và PasswordEncoder trong Spring Security

Trong kiến trúc của Spring Security, hai thành phần này đóng vai trò cốt lõi trong phân hệ **Xác thực danh tính (Authentication)**, cụ thể là phối hợp với `AuthenticationProvider` để kiểm tra thông tin đăng nhập của người dùng.



* **`UserDetailsService` (Bộ nạp thông tin người dùng):**
    * **Vai trò:** Là một Functional Interface đóng vai trò cầu nối trung gian giữa hệ thống bảo mật của Spring Security và kho lưu trữ dữ liệu (Database, LDAP, In-Memory,...).
    * **Chức năng:** Interface này chỉ định nghĩa một phương thức duy nhất là `loadUserByUsername(String username)`. Khi người dùng điền Form đăng nhập, Spring Security sẽ gọi phương thức này, truyền vào `username`. Nhiệm vụ của bạn (khi viết Custom) là truy vấn vào Database của EduLibrary Corp để tìm kiếm thông tin người dùng, sau đó bọc (map) dữ liệu đó thành một đối tượng `UserDetails` (chứa các thông tin: username, mật khẩu mã hóa, trạng thái tài khoản, và danh sách các quyền/vai trò `GrantedAuthority`) rồi trả ngược lại cho Spring Security xử lý tiếp.
* **`PasswordEncoder` (Bộ mã hóa và đối sánh mật khẩu):**
    * **Vai trò:** Chịu trách nhiệm thực hiện các thuật toán mật mã học để bảo vệ mật khẩu của người dùng.
    * **Chức năng:** Gồm hai chức năng chính thông qua 2 phương thức:
        1.  `encode(CharSequence rawPassword)`: Mã hóa mật khẩu thô thành chuỗi băm (hash) trước khi lưu vào Database (áp dụng khi đăng ký hoặc đổi mật khẩu).
        2.  `matches(CharSequence rawPassword, String encodedPassword)`: Đối sánh giữa mật khẩu thô mà người dùng vừa nhập vào Form Login với chuỗi mật khẩu đã được mã hóa lấy ra từ Database (do `UserDetailsService` cung cấp). Phương thức này trả về `true` hoặc `false`.

---

### 2. Sự nguy hiểm của mật khẩu 'Plain text' và NoOpPasswordEncoder

> ⚠️ **MỐI ĐE DỌA AN NINH MẠNG:** > Việc lưu trữ mật khẩu dạng văn bản thuần túy (Plain text) hoặc sử dụng `NoOpPasswordEncoder` (không mã hóa) là một sai lầm chết người, ngay cả khi cơ sở dữ liệu được bảo vệ bằng tường lửa (Firewall) hay các biện pháp an ninh mạng mạnh mẽ nhất.

* **Rủi ro từ bên trong (Insider Threats):** Mật khẩu lưu dạng plain text đồng nghĩa với việc các Quản trị viên hệ thống (DBA), Lập trình viên Backend, Nhân viên vận hành có quyền truy cập vào Database đều có thể nhìn thấy rõ mồn một mật khẩu của người dùng. Điều này vi phạm nghiêm trọng nguyên tắc bảo mật tối thiểu.
* **Kịch bản SQL Injection hoặc Rò rỉ bản sao lưu (Backup Leak):** Nếu hacker khai thác thành công một lỗ hổng ứng dụng (như SQL Injection) hoặc đánh cắp được các tệp sao lưu dữ liệu (.sql, .bak) từ máy chủ lưu trữ, hacker sẽ ngay lập tức sở hữu toàn bộ tài khoản của thư viện số mà không cần tốn công bẻ khóa.
* **Hiệu ứng dây chuyền (Credential Stuffing):** Người dùng có thói quen sử dụng chung một mật khẩu cho nhiều dịch vụ (Email, Facebook, Ngân hàng). Khi database thư viện bị lộ mật khẩu plain text, hacker sẽ dùng danh sách đó để tấn công chiếm đoạt tài khoản của họ ở các nền tảng nhạy cảm khác.

---

### 3. Tại sao BCryptPasswordEncoder là giải pháp tiêu chuẩn hiện nay?

`BCryptPasswordEncoder` là một thuật toán băm mật khẩu (Password Hashing Function) dựa trên thuật toán mã hóa khối Blowfish, được khuyến nghị rộng rãi nhờ các đặc tính kỹ thuật ưu việt sau:

* **Cơ chế Salt tự động (Random Salt):** Mỗi lần gọi hàm `encode()`, BCrypt sẽ tự động sinh ra một chuỗi muối (Salt) ngẫu nhiên và trộn vào mật khẩu trước khi băm. Nghĩa là: **Cùng một mật khẩu `password123`, nếu mã hóa 2 lần hoặc của 2 người dùng khác nhau, BCrypt sẽ cho ra 2 chuỗi băm hoàn toàn khác nhau**. Điều này làm vô hiệu hóa hoàn toàn các cuộc tấn công tra cứu bảng băm sẵn (**Rainbow Table Attacks**).
* **Cơ chế làm chậm chủ đích (Adaptive One-Way Hashing):** BCrypt cho phép cấu hình một tham số gọi là **Work Factor** (độ phức tạp - mặc định là 10). Tham số này quyết định số vòng lặp băm dữ liệu, làm tăng chi phí tính toán phần cứng (CPU/RAM). Khi hacker muốn tấn công dò mã (Brute Force), việc BCrypt mất khoảng 50ms - 100ms để kiểm tra 1 mật khẩu sẽ khiến tốc độ thử của hacker bị kéo chậm lại đáng kể, biến việc dò tìm mật khẩu trở nên bất khả thi về mặt thời gian.
* **Tính toán một chiều (One-Way):** Không thể giải mã ngược chuỗi băm BCrypt để lấy lại mật khẩu ban đầu. Cách duy nhất là đối sánh thông qua hàm `.matches()`.