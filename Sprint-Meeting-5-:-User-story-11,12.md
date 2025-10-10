# User story 11: CRUD
Create
Read
Edit
Delete

# User story 12: Authencation 
- Sử dụng AUTHENTICATION BREEZE
1. Cài đặt breeze 

***
Yêu cầu : 
* Node.js

* NPM (đi kèm Node)

* Composer

* Laravel Breeze
## Bước 1: Cài đặt Node.js
- Truy cập:
🔗 https://nodejs.org/en/download
- Chọn Windows Installer (.msi) → tải và cài đặt.
- Kiểm tra: 
```
node -v
npm -v
```
<img width="1073" height="261" alt="image" src="https://github.com/user-attachments/assets/8595e370-31e4-454a-82a7-536607cc79ac" />

## Bước 2 : Cài đặt breeze sử dụng Composer Install
```
composer require laravel/breeze --dev
```
<img width="1620" height="856" alt="image" src="https://github.com/user-attachments/assets/02f9852d-2c04-4e88-a1ea-ecd0430b111b" />
Cài đặt Breeze (Tùy thuộc phiên bản, sử dụng php artisan list để xem lệnh)
<img width="1525" height="759" alt="image" src="https://github.com/user-attachments/assets/6ba755a4-7236-4b6f-be5e-7d093e080959" />

```
php artisan breeze:install
```
<img width="1573" height="933" alt="image" src="https://github.com/user-attachments/assets/750e43f7-92f0-4f5d-b0f2-c76a86a2fda8" />

## Remove Package 
- để xóa package
- sử dụng Composer Remove
```
composer remove vendor/package
```
- ví dụ : 
```
composer remove laravel/breeze --dev
```
## Build assets
```
npm run build
```
<img width="1703" height="803" alt="image" src="https://github.com/user-attachments/assets/3ab91701-5b17-49b6-a38d-12c7cd7ebbd1" />

# Kết quả: 
## Register : 
<img width="951" height="1042" alt="image" src="https://github.com/user-attachments/assets/94894aec-72d3-4fc1-9108-3e85b64a3344" />

## Login : 
<img width="959" height="1042" alt="image" src="https://github.com/user-attachments/assets/7f9f6c06-fcc9-4be1-acee-9b59aaacc4df" />

### Hanoi, Update by October 10 2025