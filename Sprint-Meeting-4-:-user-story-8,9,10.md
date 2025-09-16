# User story 8: Database
* Miêu tả : 
- Database (Cơ sở dữ liệu) là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng: sản phẩm, người dùng, đơn hàng, giỏ hàng,...
- Trong Laravel, ta thường thiết kế Model cho mỗi thực thể (entity) như: Product, User, Order, Order_item.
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