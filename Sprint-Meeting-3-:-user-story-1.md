# Khai báo thư viện Php:
* Có 2 cách : thông qua Composer hoặc thủ công ( thường dùng Composer) 
- Ví dụ : không cần import thủ công vì Laravel gọi tới Faker thông qua Service Container và autoload của Composer.
```
<h1>{{ fake()->name() }} is loaded</h1>
```
* Nhiều thư viện dùng namespace. Bạn cần khai báo use để gọi class:
```
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\User;
```