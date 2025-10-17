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
# MVC
## Routing
* Chức năng: Định tuyến yêu cầu HTTP đến Controller.

* Khai báo: Trong file routes/web.php (cho web) hoặc routes/api.php (cho API).
```
Route::get('/home', [HomeController::class, 'index']);
```
## Controllers
* Chức năng: Xử lý logic nghiệp vụ, nhận dữ liệu từ Model và trả về View hoặc JSON.
* Tạo Controller:
```
php artisan make:controller HomeController

```
ví dụ phương thức của Controller
```
public function index() {
    return view('home');
}
```
## Views
* Chức năng: Hiển thị giao diện cho người dùng, sử dụng Blade template.

* Vị trí: Thư mục resources/views.
ví dụ :
```
<h1>{{ $title }}</h1>
```
## Database Migration
* Chức năng: Quản lý cấu trúc CSDL bằng mã nguồn.
* Tạo Migration:
```
php artisan make:migration create_users_table
```
* Chạy Migration:
```
php artisan migrate
```
* Trong Migration có 2 phương thức chính là up() và down()
- up() : Chức năng: Xác định các thay đổi áp dụng vào CSDL (thường là tạo bảng, thêm cột, chỉnh sửa cấu trúc).
ví dụ
```
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->timestamps();
    });
}
```
- down() : Chức năng: Xác định cách quay lại (undo) thay đổi trong up() (thường là xóa bảng hoặc hoàn tác thao tác).
ví dụ: 
```
public function down() {
    Schema::dropIfExists('users');
}
```
## Models & Eloquent ORM
* Chức năng: Đại diện cho bảng trong CSDL, cung cấp phương thức tương tác với dữ liệu.
* Tạo Model:
```
php artisan make:model course
```
ví dụ : 
```
class Course extends Model
{
    use HasFactory;
    protected $table = 'course'; // bảng thật trong DB
}
```

## Phần mềm trung gian (Middleware)
* Chức năng: Lọc các request HTTP trước khi tới Controller (ví dụ: kiểm tra đăng nhập, quyền truy cập, headers...).
* Cách tạo middleware :
```
php artisan make:middleware CheckHeaders
```
* vi du trong handle() : 
```
public function handle(Request $request, Closure $next)
{
    Log::debug("CheckHeaders middleware");
    $ua = $request->header('user-agent');
    if(str_contains($ua,'Mozilla')){
        return redirect('unauth');
    }
    return $next($request);
}

```
* Đăng kí middleware:
- Toàn cục (Global): Phiên bản Laravel mới được cấu hình HTTP/console trong bootstrap/app.php
- Theo route : 
```
Route::get('/profile', [UserController::class, 'show'])->middleware('check.headers');
```
# Xác thực ( Authencation)
Authentication với Laravel/UI
* Chức năng: Tạo nhanh hệ thống đăng nhập, đăng ký, reset mật khẩu bằng Blade + Bootstrap.
- Bước 1: Cài đặt laravel/UI
```
composer require laravel/ui
```
- Bước 2: Sinh scaffolding Auth
```
php artisan ui bootstrap --auth
```
- Bước 3: Cài đặt
```
npm install
npm run dev
```
- Bước 4: Migration database
```
php artisan migrate
```
- Bước 5: Sử dụng Middleware auth 
Ví dụ: Chỉ user đăng nhập mới vào được home
```
Auth::routes();

Route::get('/home', [App\Http\Controllers\HomeController::class, 'index'])->name('home');
```
Bước 6: Layout sẵn có

File resources/views/layouts/app.blade.php sẽ có menu login/logout được Laravel/UI sinh ra sẵn, bạn chỉ cần chỉnh lại giao diện theo nhu cầu.

# Hệ thống tạo mẫu Blade:
* Khái niệm : Blade là công cụ tạo mẫu của Laravel và nó đóng một vai trò quan trọng trong việc tạo các chế độ xem động và dựa trên dữ liệu cho ứng dụng web của bạn.
* Cú pháp cơ bản:
```
<h1>Xin chào, {{ $name }}</h1>   <!-- In biến -->
<p>{{ strtoupper($title) }}</p> <!-- Gọi hàm PHP -->
```
* Cấu trúc điều hiển :
```
@if($user)
       <p> Xin chao {{ $user->name}} </p>
@else
       <p> Ban chua dang nhap <p>
@endif
```
* Mở rộng layout : File layout resources/views/layouts/app.blade.php
```
<html>
  <head>
    <title>@yield('title')</title>
  </head>
  <body>
    <header>Menu</header>
    <div>
       @yield('content')
    </div>
  </body>
</html>
```
- View phụ : 
```
@include('partials.header')
@include('partials.footer')
```
- View con resources/views/home.blade.php
```
@extends('layouts.app')

@section('title', 'Trang chủ')

@section('content')
   <h1>Chào mừng đến với Laravel</h1>
@endsection

```