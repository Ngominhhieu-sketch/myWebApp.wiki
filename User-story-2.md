# ** Laravel Framework Web App**

**1.Cài đặt Laravel bằng Composer**

```composer create-project --prefer-dist laravel/laravel Project_name```

**2.Cú pháp PHP cơ bản trong Laravel**

Cấu trúc mở đầu tệp PHP

```<?php```

Khai báo biến trong Laravel – ví dụ trong Model

Laravel sử dụng các thuộc tính ``$fillable`` và ``$hidden`` trong các Model để kiểm soát dữ liệu:

```
protected $fillable = [
    'name',
    'email',
    'password',
];

protected $hidden = [
    'password',
    'remember_token',
];
```
3.Cấu trúc điều khiển – Ví dụ trong Controller

Bạn có thể dùng các cấu trúc điều kiện như if...else trong Controller để xử lý logic:

```
public function index()
{
    $tuoi = 16;

    if ($tuoi >= 18) {
        echo "Đã đủ tuổi.";
    } elseif ($tuoi == 17) {
        echo "Gần đủ tuổi.";
    } else {
        echo "Chưa đủ tuổi.";
    }

    return view('HaiPhongView');
}
```
4.Hàm trong PHP – Method trong Controller

Trong Laravel, các hàm (method) bên trong Controller giúp định nghĩa hành vi khi người dùng truy cập một route cụ thể:

```
<?php

namespace App\Http\Controllers;

use App\Models\Book;

use Illuminate\Http\Request;

class BookController extends Controller
{
    public function getAllBooks()
    {
        $books = Book::all();

       
        foreach ($books as $book) {
            if (!isset($book->img)) {
               
                $book->img = 'default.jpg'; 
            }
        }
    
        
        return view('books', ['books' => $books]);
    }


    public function getBookById(Book $book)
    {
        return view('book', [
            'book' => $book
        ]);
    }
}
```
 
