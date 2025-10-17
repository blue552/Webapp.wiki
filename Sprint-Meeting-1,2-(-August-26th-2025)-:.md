# week coursera review
## User story 1
1.  Giới thiệu về Php
* Thường dùng để viết backend xây dựng ứng dụng Web động .

* Điều khiển Kết nối và làm việc với cơ sở dữ liệu quan hệ và không quan hệ (ví dụ: MySQL).

* Tạo API, hệ thống backend.
2. Php Cơ bản
* Code trong php đều nằm trong thẻ <?php kết thúc là ?>
ví dụ
```
<?php
// Code PHP viết trong đây
?> 
```
* Cú pháp in ra màn hình 
```
echo "";

```
* Cú pháp chú thích 

***

// Đây là cách chú thích 1 dòng

***

/*
  Chú thích nhiều dòng
*/
### Biến
Bắt đầu bằng ký tự $, không cần khai báo kiểu 
```
$name = "Bao";
$age = 20;
```
* Kiểu dữ liệu cơ bản : String, interger, float, boolean, array, object, null.
* Toán tử : 
   - Số học + - * / %
   - Gán = += *= /=
   - So sánh == != <= >= < >
   - logic %% || !
### Cấu trúc điều kiện
- ( if-else)
```
if ($age >= 18) {
    echo "Người lớn";
} else {
    echo "Trẻ em";
}
```

- switch-case : 
```
switch (var) {
    case value1:
        // Khối lệnh khi biến = val1;
        break;
    case value2:
        // Khối lệnh khi biến = val2;
        break;
    default:
        // Khối lệnh khi không trùng giá trị nào;
}
```
### Vòng lặp 
- Dùng for
```
for ($i = 0; $i < 5; $i++) {
    echo $i;
}
```
- Dùng while
```
$i = 0;
while ($i < 5){
      echo $i;
      $i++;
}
```
- Dùng do - while :
```
do {
     echo "in ra man hinh";
} while (i>10)
```

- Dùng foreach( dùng cho mảng)
```
$fruits = ["Táo", "Cam", "Chuối"];
foreach ($fruits as $fruit) {
    echo $fruit;
}

```
### Cú pháp hàm : 
- Hàm có thể có hoặc không có tham số
- Có thể có giá trị trả về (return)
```
function tên_hàm(tham_số_1, tham_số_2 = giá_trị_mặc_định, ...) {
    // Khối lệnh
    return giá_trị;
}
```
- Ví dụ :
```
function sayHello($name) {
    return "Xin chào, $name!";
}
```
### Vai trò của PHP trong phát triển ứng dụng Web
- PHP đóng vai trò quan trọng trong phát triển ứng dụng web vì là ngôn ngữ lập trình phía máy chủ (server-side) chuyên dùng để xây dựng các trang web động.
- PHP cho phép xử lý logic ứng dụng, tương tác với cơ sở dữ liệu để truy xuất và lưu trữ thông tin, quản lý phiên làm việc (session) và cookie, đồng thời tạo ra nội dung HTML động gửi về cho trình duyệt người dùng.
- Ngoài ra, PHP dễ tích hợp với HTML, JavaScript và các công nghệ web khác, hỗ trợ nhiều framework như Laravel, CodeIgniter giúp tăng tốc độ và hiệu quả phát triển.