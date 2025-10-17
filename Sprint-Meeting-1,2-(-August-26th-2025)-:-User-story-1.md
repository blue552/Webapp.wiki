# week coursera review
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
### Cấu trúc điều kiện ( if-else)
```
if ($age >= 18) {
    echo "Người lớn";
} else {
    echo "Trẻ em";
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
- Dùng foreach( dùng cho mảng)
```
$fruits = ["Táo", "Cam", "Chuối"];
foreach ($fruits as $fruit) {
    echo $fruit;
}

```
### Cú pháp hàm
```
function sayHello($name) {
    return "Xin chào, $name!";
}
```