# User story 8: Database
* Miêu tả :  
- Database (Cơ sở dữ liệu) là nơi lưu trữ toàn bộ dữ liệu cho ứng dụng: sản phẩm, người dùng, đơn hàng, giỏ hàng,...  
- Ta thường thiết kế Model cho mỗi thực thể (entity) như: Product, User, Order, Order_item.  
- Mỗi model là 1 class, là kiểu một đối tượng. Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động.  
- Model giúp bạn tương tác với DB thông qua Eloquent ORM mà không cần viết SQL trực tiếp. ví dụ: Người dùng, tài khoản,...
* Code : Tạo model Product   
- Trong Laravel, nếu bạn muốn tạo Model + Migration cùng lúc thì dùng lệnh:
```bash
php artisan make:model Product -m
```


<img width="1544" height="148" alt="image" src="https://github.com/user-attachments/assets/bc8bbaeb-ee62-48ae-9368-17d5a26f8ba0" />
<?php
- Code ví dụ :

```bash
class Product extends Model
{
        protected $fillable = [
        'name',
        'description',
        'price',
        'image',
    ];
}
```
* Review :
<img width="1834" height="715" alt="image" src="https://github.com/user-attachments/assets/9bbb5bc0-4968-49a2-ba69-528a46d700f3" />


# User story 9: Migration
* Miêu tả:
- Để chuyển từ kiểu dữ liệu đối tượng sang sequent trong quản trị cơ sở dữ liệu như SQL, mySQL
- Migration là tính năng trong Laravel giúp quản lý cấu trúc CSDL (schema) bằng code PHP.

- Giống như "version control" (Git) nhưng cho database, giúp bạn dễ dàng tạo bảng, chỉnh sửa bảng, rollback.

- Lợi ích: làm việc nhóm dễ dàng, đồng bộ database trên nhiều máy.
* Code: Các câu lệnh tạo bảng
```
php artisan make:migration create_users_table
php artisan migrate
php artisan migrate:rollback
```
- Code ví dụ cho migration sau khi tạo 👍 
```
return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name'); 
            $table->text('description')->nullable(); 
            $table->decimal('price', 10, 2); 
            $table->string('image')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};
```
- Sau đó chạy lệnh
```bash
php artisan migrate
```

# User story 10: Eloquent ORM
* Miêu tả :
- Eloquent ORM là công cụ trong Laravel giúp làm việc với database bằng Object-Oriented Programming (OOP) thay vì viết SQL thủ công.

- Mỗi bảng trong database sẽ tương ứng với một Model.

- Bạn có thể dùng cú pháp PHP đơn giản để thêm, sửa, xóa, tìm kiếm dữ liệu.
* Code ( sử dụng key generate, migrate, db:feed)
- Key - generate:
```
PS C:\Users\MY PC\Documents\Php\laravel-projects\myWebShop> php artisan key:generate

   INFO  Application key set successfully.  
```
- Migrate
```
PS C:\Users\MY PC\Documents\Php\laravel-projects\myWebShop> php artisan migrate

   INFO  Nothing to migrate.
```
- Db::seed
```
 Product::firstOrCreate(
            ['name' => 'San pham 1'],
            ['description' => 'San pham ra mat dau tien', 'price' => 100]
        );
```
```

PS C:\Users\MY PC\Documents\Php\laravel-projects\myWebShop> php artisan db:seed

   INFO  Seeding database.
```