**# View**

1 View trong Laravel (Blade Template)

Khái niệm:

View là nơi hiển thị giao diện người dùng. Laravel sử dụng hệ thống template Blade – cho phép nhúng các biến và lệnh điều khiển của PHP vào trong HTML.

Nguyên tắc:

View không được truy vấn cơ sở dữ liệu. View chỉ nhận dữ liệu từ Controller và render giao diện.

ví dụ : 

```
class OrderController extends Controller
{
    public function viewOrder()
    {
        return view('create-order');
    }

    public function storeOrder()
    {
        $order = new order;
        $order->book_name = request('book-name');
        $order->copies_number = request('copies-numbers');
        $order->first_name = request('first-name');
        $order->last_name = request('last-name');
        $order->email = request('email');
        $order->payment_method = request('payment-method');
        $order->credit_number = request('credit-number');
    
        $order->save();

        
        
        return redirect('/')-> with('message', 'Thanks for your order');
    }



    public function allOrder()
    {
        return view('orders', [
            'orders' => Order::all()
        ]);
    }

    public function singleOrder($id)
    {
        $order = Order::findOrFail($id);
        return view('orders-show', ['order' => $order]);
    }

    public function deleteOrder($id)
    {
        $order = Order::findOrFail($id);
        $order->delete();

        return redirect('/orders');
    }

}

```
2.Database Migration

Khái niệm:

Migration giúp bạn quản lý cấu trúc cơ sở dữ liệu bằng code: tạo bảng, thêm cột, xóa bảng,...

Seeder dùng để tạo dữ liệu mẫu cho DB (users, courses, etc.)

ví dụ về Migration : 
```
public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });

public function down()
{
    Schema::dropIfExists('users');
}
```
3. Eloquent ORM

Eloquent là gì?

Eloquent là ORM (Object-Relational Mapping) của Laravel – giúp ánh xạ bảng CSDL thành các Model PHP.

Tạo Model mới:

```
php artisan make:model Course
```
Ví dụ các thao tác với Eloquent:

 Lấy tất cả bản ghi:

```$courses = Course::all();```

 Tìm theo ID:

```$course = Course::find(1);```

 Thêm bản ghi mới:

```Course::create(['name' => 'Laravel cơ bản']);```

Lưu ý: Bạn cần khai báo $fillable trong model Course.php:

```protected $fillable = ['name'];```

Cập nhật:
```$course->update(['name' => 'Laravel nâng cao']);```

Xóa:
```$course->delete();```