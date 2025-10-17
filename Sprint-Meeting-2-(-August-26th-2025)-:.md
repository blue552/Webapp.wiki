# User story 2
## Tạo myWeb sử dụng laravel framework (sử dụng compose) :  
###  tạo một project laravel: 
```  
composer project --prefer-dist laravel/laravel myWeb
```
### Chạy Project :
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