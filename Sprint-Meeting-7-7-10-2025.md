User story 14: Phát triển Restful API trong Laravel
+ Miêu tả :
RESTful API là một kiểu kiến trúc dùng để xây dựng các dịch vụ web trong Laravel, cho phép client (web, mobile, IoT, v.v.) truy cập dữ liệu của hệ thống thông qua các phương thức HTTP như GET, POST, PUT, DELETE.

Nói cách khác, RESTful API là “cổng giao tiếp” giữa client và server — giúp truyền nhận dữ liệu dạng JSON, thay vì HTML như các trang web thông thường.

+ code ( đầu vào và đầu ra)
- Tạo Controller 👍 
```
php artisan make:controller Api/ProductApiController --api
```
- Trong route 👍 
```
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\ProductApiController;

// Route::apiResource('products', ProductApiController::class);
Route::get('/products',[ProductApiController::class,'index']);
Route::get('/products/{id}',[ProductApiController::class,'show']);
Route::post('/products',[ProductApiController::class,'store']);
```

+ Demo:
<img width="1649" height="986" alt="image" src="https://github.com/user-attachments/assets/cb28c929-84f8-4261-80ff-d886341c4a6a" />
<img width="1860" height="1039" alt="image" src="https://github.com/user-attachments/assets/b839f518-411f-40d0-9501-41da1c99631b" />
<img width="1880" height="1029" alt="image" src="https://github.com/user-attachments/assets/2468edae-8a33-423a-9bce-fa0ae582aaeb" />



User story 15: API Controller
+ Miêu tả : 
API Controller là một loại Controller đặc biệt trong Laravel, chuyên dùng để xử lý các yêu cầu API.
Khác với controller thông thường (dùng cho web view), API Controller:

Không trả về view (.blade.php),

Chỉ trả về JSON response,

Thường dùng trong routes/api.php.

+ code 
 ```
class ProductApiController extends Controller
{
    public function index()
    {
        $products = Product::all();
        $jsonProducts = json_decode($products,true);
        return response()->json($jsonProducts);
    }
   

    public function show(int $id)
    {
        $product = Product::find($id);
        if (!$product) {
            return response()->json(['message' => 'Product not found'], Response::HTTP_NOT_FOUND);
        }
        return response()->json($product);
    }
    public function store(Request $request)
    {
        $request->validate([
            'name' => 'required|string|max:255',
            'description' => 'nullable|string',
            'price' => 'required|numeric|min:0',
            'stock' => 'required|integer|min:0',
            
        ]);
        
        $data = $request->only(['name', 'description', 'price', 'stock']);
        $product = Product::create($data);
        return response()->json([
            'json_post_success' => true,
            'product' => $product,
        ], 201);
    }
    
}
```
 
+ Demo:
<img width="1872" height="1001" alt="image" src="https://github.com/user-attachments/assets/ff17545a-b161-4901-b880-23aa5538ad43" />
