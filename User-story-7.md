**# View**

1 View trong Laravel (Blade Template)

Khái niệm:

View là nơi hiển thị giao diện người dùng. Laravel sử dụng hệ thống template Blade – cho phép nhúng các biến và lệnh điều khiển của PHP vào trong HTML.

Nguyên tắc:

View không được truy vấn cơ sở dữ liệu. View chỉ nhận dữ liệu từ Controller và render giao diện.

ví dụ : 

```
<!DOCTYPE html>
<html>
<head>
    <title>Thông tin người dùng</title>
</head>
<body>
    <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>

```
2.Database Migration

Khái niệm:

Migration giúp bạn quản lý cấu trúc cơ sở dữ liệu bằng code: tạo bảng, thêm cột, xóa bảng,...

Seeder dùng để tạo dữ liệu mẫu cho DB (users, courses, etc.)

ví dụ về Migration : 
```
public function up()
{
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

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