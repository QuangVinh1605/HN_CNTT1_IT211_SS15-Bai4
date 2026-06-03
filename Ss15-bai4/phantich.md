Phần 1 - Phân tích logic
Trong Spring Security, UserDetailsService và PasswordEncoder là hai thành phần quan trọng trong quá trình xác thực người dùng.

UserDetailsService có nhiệm vụ truy xuất thông tin người dùng từ nguồn dữ liệu như database. Khi người dùng gửi yêu cầu đăng nhập, Spring Security sẽ gọi phương thức loadUserByUsername() để tìm kiếm người dùng theo username. Kết quả trả về là một đối tượng UserDetails chứa thông tin tài khoản, mật khẩu đã được mã hóa và danh sách các quyền hoặc vai trò của người dùng.

PasswordEncoder có nhiệm vụ mã hóa mật khẩu và kiểm tra tính hợp lệ của mật khẩu khi đăng nhập. Thay vì so sánh trực tiếp mật khẩu người dùng nhập vào với dữ liệu trong database, Spring Security sẽ sử dụng PasswordEncoder để so sánh mật khẩu gốc với mật khẩu đã được mã hóa lưu trong hệ thống.

Việc lưu trữ mật khẩu dưới dạng plain text hoặc sử dụng NoOpPasswordEncoder là cực kỳ nguy hiểm. Trong trường hợp database bị rò rỉ hoặc bị truy cập trái phép, kẻ tấn công có thể đọc được toàn bộ mật khẩu của người dùng mà không cần thực hiện bất kỳ thao tác giải mã nào. Ngoài ra, nhiều người thường sử dụng cùng một mật khẩu cho nhiều hệ thống khác nhau, vì vậy việc lộ mật khẩu có thể ảnh hưởng đến nhiều tài khoản khác ngoài hệ thống đang quản lý.

Mặc dù database có thể được bảo vệ bằng tường lửa, phân quyền truy cập hoặc các biện pháp an ninh mạng khác, vẫn luôn tồn tại nguy cơ bị tấn công, cấu hình sai hoặc rò rỉ dữ liệu. Vì vậy, không nên xem database là môi trường hoàn toàn an toàn để lưu trữ mật khẩu dưới dạng văn bản thuần túy.

BCryptPasswordEncoder được khuyến nghị sử dụng rộng rãi vì đây là thuật toán băm một chiều được thiết kế riêng cho việc bảo vệ mật khẩu. BCrypt tự động sinh ra giá trị salt ngẫu nhiên cho mỗi mật khẩu, giúp ngăn chặn các cuộc tấn công bằng Rainbow Table. Ngoài ra, BCrypt còn hỗ trợ cơ chế tăng độ phức tạp thông qua cost factor, khiến quá trình dò mật khẩu bằng brute force trở nên khó khăn và tốn nhiều tài nguyên hơn. Nhờ những đặc điểm này, BCrypt hiện là một trong những lựa chọn phổ biến và an toàn cho các ứng dụng web hiện đại.

![img_1.png](img_1.png)