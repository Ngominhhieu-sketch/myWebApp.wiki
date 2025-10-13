# **User Story 7: Database Model trong Laravel**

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
    use HasFactory;
    protected $gaurded = ["id"];
}
```
# ** User Story 8: Migration**

Khái niệm

Migration là công cụ Laravel dùng để định nghĩa và quản lý cấu trúc CSDL bằng code PHP, thay vì viết câu lệnh SQL thủ công.

Tạo Migration:

```
php artisan make:migration create_books_table

```
```
 Schema::create('book', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
        });
```
 # **User Story 9: ORM – Eloquent**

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
 public function getBookById(Book $book)
    {
        return view('book', [
            'book' => $book
        ]);
    }
}
```
Route
```
Route::get('/books/{book}', [BookController::class, 'getBookById']);
```
View
```
<div class="wrapper">
    <div class="book-details">
    <img src="{{ asset(($book->img ?? 'default.jpg')) }}" alt="Book Image" class="book-image">
        <h1 class="title">{{ $book->title }}</h1>
        <p class="author">By {{ $book->author }}</p>
        <div class="description">
            {{ $book->body }}
        </div>
    </div>
```

 