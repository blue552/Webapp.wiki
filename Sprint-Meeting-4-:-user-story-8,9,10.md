# User story 8: Database
* Miêu tả : 
- Database (Cơ sở dữ liệu) là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng: sản phẩm, người dùng, đơn hàng, giỏ hàng,...
- Ta thường thiết kế Model cho mỗi thực thể (entity) như: Product, User, Order, Order_item.
- Mỗi model là 1 class, là kiểu một đối tượng. Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động
* Code : 
- Trong Laravel, nếu bạn muốn tạo Model + Migration cùng lúc thì dùng lệnh:
```
php artisan make:model Product -m
```
<img width="1544" height="148" alt="image" src="https://github.com/user-attachments/assets/bc8bbaeb-ee62-48ae-9368-17d5a26f8ba0" />
- Code ví dụ cho Product model : 
```
// app/Models/Product.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    // Cho phép fill các trường
    protected $fillable = [
        'name',
        'description',
        'price',
        'stock',
    ];
}
```
# User story 9: Migration
* Miêu tả:
- Migration là tính năng trong Laravel giúp quản lý cấu trúc CSDL (schema) bằng code PHP.

- Giống như "version control" (Git) nhưng cho database, giúp bạn dễ dàng tạo bảng, chỉnh sửa bảng, rollback.

- Lợi ích: làm việc nhóm dễ dàng, đồng bộ database trên nhiều máy.
# User story 10: Eloquent ORM
* Miêu tả :
- Eloquent ORM là công cụ trong Laravel giúp làm việc với database bằng Object-Oriented Programming (OOP) thay vì viết SQL thủ công.

- Mỗi bảng trong database sẽ tương ứng với một Model.

- Bạn có thể dùng cú pháp PHP đơn giản để thêm, sửa, xóa, tìm kiếm dữ liệu.
