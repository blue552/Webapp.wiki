# User story 11: CRUD
### Requirement (yêu cầu):
Understanding the Hyper Text Transfer Protocol (HTTPs)
* Request
* Response
### Introduction
- Client Server Architecture
<img width="927" height="597" alt="image" src="https://github.com/user-attachments/assets/f86892a1-4d8a-4fcd-9489-639114ed1ed3" />


## Request
### GET Request
- Client send a request to receive data
#### Example: READ method
* Controller
```
public function show($id)
    {
        $product = Product::findOrFail($id);
        return view('products.show',compact('product'));
        // return view('products.show',['product'->$product]);
        
    }
```
* Route:
```
Route::get('/{id}',[ProductController::class,'show'])->name('show');
```
* Example GET Request: Edit
```
public function edit($id){
        $product = Product::findOrFail($id);
        return view('products.edit',compact('product'));
    }
```
* Route GET Request Edit
```
Route::get('/{id}/edit',[ProductController::class,'edit'])->name('edit');
```

### POST Request
- Client send a request to post Data
#### Exaple POST request: store 
```
public function store(Request $request)
    {
        
        $request->validate([
            'name' => 'required|string|max:255',
            'description' => 'nullable|string',
            'price' => 'required|numeric|min:0',
            'stock' => 'required|integer|min:0',
            'image' => 'nullable|image|mimes:jpeg,png,jpg,gif|max:2048'
        ]);
        
        $data = $request->only(['name', 'description', 'price', 'stock']);

        // Handle image upload
        if ($request->hasFile('image')) {
            $image = $request->file('image');
            $imageName = time() . '_' . $image->getClientOriginalName();
            $image->move(public_path('images/products'), $imageName);
            $data['image'] = $imageName;
        }

        Product::create($data);
        return redirect()->route('products.index')->with('success', 'Thêm sản phẩm thành công!');
    }
```
***
#### Route POST Request store
```
Route::post('/',[ProductController::class,'store'])->name('store');
```
## RESPONSE
- Server sends a RESPONSE (Code notification and Data) to Client 
### Example Server Response of 200 OK and Data of GET request
<img width="1633" height="982" alt="image" src="https://github.com/user-attachments/assets/7c56c463-877e-4318-a0a1-8ab72ab2b005" />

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