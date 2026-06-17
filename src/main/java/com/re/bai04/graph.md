graph TD
%% Định nghĩa các thực thể tham gia
Client[1. Client / Giao diện Đăng nhập] -->|Gửi username + password thô| Filter[2. UsernamePasswordAuthenticationFilter]

    Filter -->|Chuyển giao dữ liệu| AM[3. AuthenticationManager]
    AM -->|Ủy nhiệm xác thực| AP[4. DaoAuthenticationProvider]
    
    %% Tương tác với CustomUserDetailsService
    AP -->|Gọi loadUserByUsername username| UDS[5. CustomUserDetailsService]
    UDS -->|Query SQL: SELECT * FROM users| DB[(6. Database EduLibrary)]
    DB -->|Trả về thông tin User dữ liệu thô| UDS
    UDS -->|Đóng gói thành đối tượng UserDetails| AP
    
    %% Tương tác với PasswordEncoder để đối sánh
    AP -->|Gọi matches pass_thô, pass_băm| PE[7. BCryptPasswordEncoder]
    PE -->|Thực hiện băm mật khẩu thô + Salt để so sánh| PE
    PE -->|Trả về kết quả: Khớp / Không khớp| AP
    
    %% Kết quả cuối cùng
    AP -->|Xác thực THÀNH CÔNG: Trả về Authentication Object| AM
    AM -->|Lưu thông tin đăng nhập vào Context| Context[8. SecurityContextHolder]
    Context -->|Phản hồi cho người dùng| Client Success[9. Đăng nhập thành công / Vào thư viện]

    classDef core fill:#f9f,stroke:#333,stroke-width:2px;
    classDef custom fill:#bbf,stroke:#333,stroke-width:2px;
    classDef db fill:#f96,stroke:#333,stroke-width:2px;
    
    class UDS,PE custom;
    class DB db;
    class AM,AP,Filter core;