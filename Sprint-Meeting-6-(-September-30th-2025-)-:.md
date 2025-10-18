# User story 13: Connect Database Cloud
## Database 
- sử dụng Aiven 
### Sử dụng Cloud SQL Database Aiven
- Aiven in Laravel Connection : 
- Thay đổi trong .env : Create your own Cloud Database
```
DB_CONNECTION=mysql
DB_HOST=mysql-23724b18-myweb1.l.aivencloud.com
DB_PORT=22997
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=AVNS_1JtY8igCDfAWSsZlhFG
DB_SSL_CA=
DB_SSL_VERIFY=true
AIVEN_API_TOKEN=UTzv8MTwT8U+OdC+KzAIu0C3FgFMWJfgX8wMShLh8siAmGmSUyRqxcyDzo7uk968n9hGaZn/1knXsHpLu7Q6DNGkvnUClRLCCRLNXa8fBvCUcIQPLXuuwFOYlIPZxa2VTD9tyrZhP1oS6kb6tnxFzhiDOg/FNA/CV0Vx/xzV5+R2Vi1tcjZSnLoZUtFw3Zf5K80JENB86DYwwgjayQ9gL8Z96s9oc8OSmmOvkhE2RoFtlm3JH5PGFwXVYs2WPW0RMp4top2h23RoziCcmWHdyq6swsaOrxlVFp2K5Dzfu0JeRUlFYJVV6HHJJv+jcfR4/BpOR0PdczbakmrIh/ai9FtL/Z9Ywt3jd6iUo95vnSfBpqoTS77KTdd9/ugyyg==
AIVEN_DEFAULT_PROJECT=myweb1
```
<img width="1584" height="827" alt="image" src="https://github.com/user-attachments/assets/9d2c78d2-fbcb-4e4f-936f-685ee6fa3c5c" />

## Aiven cho Laravel Project
1. Tải aiven-laravel bằng composer
```
composer require aiven/aiven-laravel
```
- Sau khi tạo tài khoản Aiven và tạo project : tạo Token và tạo dự án 
```
AIVEN_API_TOKEN=UTzv8MTwT8U+OdC+KzAIu0C3FgFMWJfgX8wMShLh8siAmGmSUyRqxcyDzo7uk968n9hGaZn/1knXsHpLu7Q6DNGkvnUClRLCCRLNXa8fBvCUcIQPLXuuwFOYlIPZxa2VTD9tyrZhP1oS6kb6tnxFzhiDOg/FNA/CV0Vx/xzV5+R2Vi1tcjZSnLoZUtFw3Zf5K80JENB86DYwwgjayQ9gL8Z96s9oc8OSmmOvkhE2RoFtlm3JH5PGFwXVYs2WPW0RMp4top2h23RoziCcmWHdyq6swsaOrxlVFp2K5Dzfu0JeRUlFYJVV6HHJJv+jcfR4/BpOR0PdczbakmrIh/ai9FtL/Z9Ywt3jd6iUo95vnSfBpqoTS77KTdd9/ugyyg==
AIVEN_DEFAULT_PROJECT=myweb1
```
2. Lấy list dịch vụ Aiven khả dụng : 
```
php artisan aiven:list
```
- Đặt mã API AIVEN token là AIVEN_API_TOKEN trong môi trường
<img width="1253" height="117" alt="image" src="https://github.com/user-attachments/assets/826ba873-2e07-46c0-88b9-beef99bcdbe5" />

 
3. Lấy các biến môi trường để xuất hoặc dán vào .env cho một dịch vụ cụ thể
```
php artisan aiven:getconfig --service mysql-23724b18
``` 
- Kết quả : 
<img width="1229" height="204" alt="image" src="https://github.com/user-attachments/assets/58724ebe-be4f-45b3-a2d7-b02334602620" />


4. Kiểm tra trạng thái service
php artisan aiven:state --service  mysql-23724b18
- Kết quả  : 
<img width="1221" height="37" alt="image" src="https://github.com/user-attachments/assets/812d157b-6960-4987-8996-a47b2b0927e0" />


## Database Connection Success
<img width="1226" height="675" alt="image" src="https://github.com/user-attachments/assets/179c437e-5d96-4c83-8bbb-925fe71f7f15" />
