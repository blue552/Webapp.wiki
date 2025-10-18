# Thêm category cho sản phẩm
## Tạo migration cho bảng Categories và bảng Categories_Products
- Code : 
1. Tạo file migration
```
php artisan make:migration create_categories_table
php artisan make:migration create_category_product_table --create=category_product
```
2. Nội dung migration
- bảng Categories : 
```
public function up(): void
    {
        Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('name')->unique();
            $table->string('slug')->unique();
            $table->text('description')->nullable();
            $table->timestamps();
        });
    }
```
- bảng Categories_Products : 
```
public function up(): void
    {
        Schema::create('category_product', function (Blueprint $table) {
            $table->id();
            $table->foreignId('category_id')->constrained('categories')->cascadeOnDelete();
            $table->foreignId('product_id')->constrained('products')->cascadeOnDelete();
            $table->unique(['category_id', 'product_id']);
            $table->timestamps();
        });
    }
```
3. Chạy migration
```
php artisan migrate
```
- Kết quả : 
<img width="1210" height="152" alt="image" src="https://github.com/user-attachments/assets/fe7e389b-98eb-4875-9526-a43edbee21e4" />

***

<img width="1215" height="129" alt="image" src="https://github.com/user-attachments/assets/ed028bf1-df30-43cd-be7d-ead56586b480" />

## Tạo Model Category
- Code : 
1.  Tạo model
```
php artisan make:model Category
```
2. Nội dung Model : 
```
class Category extends Model
{
    protected $fillable = ['name', 'slug', 'description'];

    public function products()
    {
        return $this->belongstoMany(Product::class);    

    }
    public function getRouteKeyName()
    {
        return 'slug';
    }
    protected static function boot()
    {
        static::creating(function ($category) {
            if (empty($category->slug)) {
            $category->slug = Str::slug($category->name);
            }
        });
        static::updating(function ($category) {
            if ($category->isDirty('name')) {
                $category->slug = Str::slug($category->name);
            }
        });
    }
}
```
3. Thêm vào Model Product : 
```
public function categories()
    {
        return $this->belongstoMany(Category::class);
    }
    public function scopeByCategorySlug($query, $slug)
    {
    return $query->whereHas('categories', function ($q) use ($slug) {
        $q->where('slug', $slug);
    });
    }
```
- Kết quả : 
<img width="1288" height="194" alt="image" src="https://github.com/user-attachments/assets/e55bfa54-f031-4a0d-a6c3-d5105032c827" />

## Tạo Seeder
- Code : 
```
php artisan make:seeder CategorySeeder
```
1.  Nội dung CategorySeeder 
```
class CategorySeeder extends Seeder
{
    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        Category::firstOrCreate(
            ['name' => 'Bánh Gato'],
            ['description' => 'Bánh Gato là bánh đặc biệt cho người yêu thích vị béo']
        );
        Category::firstOrCreate(
            ['name' => 'Bánh Tiramisu'],
            ['description' => 'Bánh Tiramisu là bánh đặc biệt cho người yêu thích vị ngọt và vị cafe']
        );
        Category::firstOrCreate(
            ['name' => 'Bánh Mochi'],
            ['description' => 'Bánh Mochi là bánh đặc biệt cho người yêu thích vị ngon và dẻo']
        );
    }
}
```
2. Chạy Seeder : 
```
php artisan db:seed --class=CategorySeeder
```
- Kết quả : 
<img width="1153" height="71" alt="image" src="https://github.com/user-attachments/assets/df6a8973-29e9-443d-a94b-524a1c27109b" />
<img width="1172" height="91" alt="image" src="https://github.com/user-attachments/assets/9cf7437d-bdf5-40c6-b0ac-f61bd05a28bb" />

## Tạo Controller 
- Code : 
1. Tạo file Controller : 
```
php artisan make:controller CategoryController
```
2. Nội dung Controller 
```
class CategoryController extends Controller
{
    public function index()
    { 
       $categories = Category::orderByDesc('id')->get();
       return view('categories.index',compact('categories'));
    }
    public function show($slug)
    {
        $categories = Category::where('slug',$slug)->firstOrFail();
        if(!$categories) {
            return redirect()->route('categories.index')->with('error', 'Không tìm thấy danh mục');
        }
        $products = Product::byCategorySlug($slug)->orderByDesc('id')->get();
        return view('categories.show',compact('categories','products'));
    }
}
```
- Kết quả  : 
<img width="1403" height="257" alt="image" src="https://github.com/user-attachments/assets/46614840-40dd-4249-baa0-138b2e1d99e0" />

## Tạo Routes : 
- Code : 
```
Route::prefix('categories')->name('categories.')->middleware('auth')->group(function () {
    Route::get('/',[CategoryController::class,'index'])->name('index');
    Route::get('/{slug}',[CategoryController::class,'show'])->name('show');
});
```


