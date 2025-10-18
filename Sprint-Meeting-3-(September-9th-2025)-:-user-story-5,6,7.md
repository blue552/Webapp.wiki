# User story 5: Route (Ai sẽ xử lý?)
- Là nơi định nghĩa URL → khi người dùng gõ vào trình duyệt, sẽ biết thông qua Route phải gọi Controller nào để xử lý.
- Code ví dụ 👍 
```
Route::get('/products',[ProductController::class,'index'])->name('products.index');
```
- Review 👍 
<img width="951" height="63" alt="image" src="https://github.com/user-attachments/assets/b16d98bb-9772-49db-ba3b-5793c44ecf05" />


# User story 6: Controller ( Xử lý như thế nào?)
- Nhận yêu cầu từ Route, xử lý logic (lấy dữ liệu từ Model nếu cần) rồi gửi dữ liệu cho View.
- Code ví dụ : 
```
public function index()
    {
        $products = Product::orderByDesc('id')->get();
        return view('products.index', compact('products'));
    }
    public function create()
    {
        return view('products.create');
    }
    public function store(Request $request)
    {
        Product::create($request->all());
        return redirect()->route('products.index')->with('success', 'Thêm sản phẩm thành công!');

    }
    public function destroy($id)
    {
        $product = Product::find($id);
        $product->delete();
        return redirect()->route('products.index')->with('success', 'Xóa sản phẩm thành công!');
    }
    public function show($id)
    {
        $product = Product::findOrFail($id);
        return view('products.show',compact('product'));
        // return view('products.show',['product'->$product]);
        
    }
    public function edit($id){

    }
    public function update(Request $request,$id)
    {

    }
```
# User story 7: View (Hiển thị kết quả ra sao?)
- Chỉ là phần hiển thị cho người dùng (HTML, Blade template).

- Code ví dụ 👍 
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Laravel Bootstrap</title>

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

</head>
<body>
  <div class="container">
      <h1 class="text-primary">Shop Online</h1>
  </div>
  <ul class="nav nav-pills nav-fill gap-2 p-1 small bg-primary rounded-5 shadow-sm" id="pillNav2" role="tablist" style="--bs-nav-link-color: var(--bs-white); --bs-nav-pills-link-active-color: var(--bs-primary); --bs-nav-pills-link-active-bg: var(--bs-white);">
  <li class="nav-item" role="presentation">
    <button class="nav-link active rounded-5" id="home-tab2" data-bs-toggle="tab" type="button" role="tab" aria-selected="true">Home</button>
  </li>
  <li class="nav-item" role="presentation">
    <button class="nav-link rounded-5" id="profile-tab2" data-bs-toggle="tab" type="button" role="tab" aria-selected="false">Products</button>
  </li>
  <li class="nav-item" role="presentation">
    <button class="nav-link rounded-5" id="contact-tab2" data-bs-toggle="tab" type="button" role="tab" aria-selected="false">Contact</button>
  </li>
</ul>

  <!-- Bootstrap JS (Bundle với Popper) -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```
- Review 👍 
<img width="1920" height="1027" alt="image" src="https://github.com/user-attachments/assets/83c31c3b-5df1-44e8-ab97-4e72fd9abebf" />
Sau khi hoàn thiện : 
<img width="1920" height="1029" alt="image" src="https://github.com/user-attachments/assets/fcef460e-fce9-4363-9a43-f6381fa2b046" />

