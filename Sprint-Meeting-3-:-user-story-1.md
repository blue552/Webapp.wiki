# Khai báo thư viện Php:
* Có 2 cách : thông qua Composer hoặc thủ công ( thường dùng Composer) 
- Ví dụ : không cần import thủ công vì Laravel gọi tới Faker thông qua Service Container và autoload của Composer.
```
<h1>{{ fake()->name() }} is loaded</h1>
```
