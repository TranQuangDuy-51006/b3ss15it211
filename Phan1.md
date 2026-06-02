Phần 1 - Phân tích logic 

Khi truy cập /products, người dùng vẫn xem được danh sách sản phẩm mà
không cần đăng nhập vì ứng dụng chưa tích hợp Spring Security. Do đó,
các request được chuyển trực tiếp đến Controller để xử lý mà không trải qua
bước xác thực người dùng. Vì không có cơ chế bảo mật nào được áp dụng nên mọi
endpoint đều có thể truy cập công khai, dẫn đến nguy cơ lộ thông tin sản phẩm.