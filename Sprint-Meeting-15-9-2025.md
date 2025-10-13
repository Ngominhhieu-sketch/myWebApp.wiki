**# User Story 7: Database Model trong Laravel**

Khái niệm

Database model (mô hình cơ sở dữ liệu) là cách tổ chức logic dữ liệu trong hệ quản trị cơ sở dữ liệu (CSDL). Trong Laravel, mô hình này được ánh xạ thông qua các Model Eloquent.


Thành phần | Mô tả
-- | --
Table | Lưu trữ dữ liệu theo dạng hàng – cột
Attribute | Cột dữ liệu (ví dụ: bookID, bookName)
Entity | Thực thể đại diện – như Book, User, Course
Relationship | Mối liên kết giữa các bảng (hasOne, hasMany, belongsTo...)


Ví dụ về Database : 

```
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    protected $fillable = [
        'bookID',
        'bookName',
        'NXB',
    ];
}

```
**# User Story 8: Migration**

Khái niệm

Migration là công cụ Laravel dùng để định nghĩa và quản lý cấu trúc CSDL bằng code PHP, thay vì viết câu lệnh SQL thủ công.

Tạo Migration:

```
php artisan make:migration create_books_table

```
```
Schema::create('books', function (Blueprint $table) {
    $table->id(); // Tự động tăng
    $table->timestamps(); // created_at & updated_at
    $table->string('bookID');
    $table->string('bookName');
    $table->string('NXB');
});

```
**# User Story 9: ORM – Eloquent**

ORM là gì?

ORM (Object Relational Mapping): Cho phép bạn thao tác với CSDL như đang làm việc với đối tượng trong PHP (thay vì SQL thủ công).

Bước 1: Generate Application Key
```
php artisan key:generate
```
Bước 2: Migrate bảng CSDL
```
php artisan migrate
```
Bước 3: Seed – thêm dữ liệu mẫu
```
php artisan db:seed
```
Controller – Đọc dữ liệu từ DB
```
public function book() {
    $books = Book::all(); // Lấy tất cả sách
    return view('books', compact('books')); // Truyền sang view
}

```
Route
```
Route::get('/book', 'App\Http\Controllers\ThuVienController@book');
```
View
```
<div>
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">Mã sách: {{$book->bookID}}</div>
        <div class="row">Tên sách: {{$book->bookName}}</div>
        <div class="row">Nhà xuất bản: {{$book->NXB}}</div>
        <hr>
    @endforeach
</div>
```

 