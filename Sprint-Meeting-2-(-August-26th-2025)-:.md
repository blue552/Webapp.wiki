# User story 2 : Laravel 

 Tìm hiểu tổng quát: Laravel là một framework PHP mã nguồn mở hỗ trợ phát triển ứng dụng web hiện đại, được xây dựng theo mô hình MVC (Model – View – Controller).
1. Cấu trúc rõ ràng, dễ bảo trì: Laravel tổ chức mã nguồn theo mô hình MVC, giúp tách biệt phần xử lý logic, giao diện và dữ liệu
2. Cung cấp nhiều tính năng sẵn có: Có các công cụ hỗ trợ định tuyến (Routing), xác thực (Authentication), gửi email, queue, và caching.
3. Eloquent ORM: Cho phép thao tác với cơ sở dữ liệu bằng cú pháp hướng đối tượng thay vì câu lệnh SQL thuần.
4. Blade Template Engine: Hỗ trợ tạo giao diện linh hoạt, dễ sử dụng, có thể chèn mã PHP vào HTML một cách gọn gàng.
5. Migration và Seeder: Giúp quản lý, cập nhật cấu trúc cơ sở dữ liệu dễ dàng, thuận tiện cho làm việc nhóm
6. Bảo mật cao: Tích hợp sẵn các cơ chế chống tấn công như CSRF, XSS, và SQL Injection.
7. Cộng đồng lớn và tài liệu phong phú: Laravel có hệ sinh thái mạnh, nhiều gói mở rộng (packages) và tài liệu hỗ trợ đầy đủ cho người học và lập trình viên.
## Thiết lập môi trường phát triển Laravel
### Yêu cầu : 
- PHP ≥ 8.2: Phiên bản PHP tối thiểu cần thiết để chạy được Laravel và các tính năng hiện đại của framework.
- Composer: Trình quản lý package cho PHP, dùng để cài đặt Laravel và các thư viện phụ thuộc khác.
- Hệ quản trị cơ sở dữ liệu được sử dụng nếu ứng dụng cần lưu trữ dữ liệu.
## Tạo myWeb sử dụng laravel framework (sử dụng compose) :  
1. Bước 1: tạo một project laravel: 
```  
composer project --prefer-dist laravel/laravel myWeb
```
2. Bước 2 : Di chuyển vào dự án : 
```
cd myWeb 
```
3. Bước 3 : Chạy Project 
``` 
php artisan serve
```
giao diện web sau khi server được tạo :
<img width="1920" height="1031" alt="image" src="https://github.com/user-attachments/assets/dbfd19ba-43ed-4b0a-a339-a2bb707891bb" />
## Cấu trúc của dự án sau khi được tạo 
<img width="439" height="862" alt="image" src="https://github.com/user-attachments/assets/70633aee-bba0-4a5d-b8d3-ada4b7c57dcf" />
