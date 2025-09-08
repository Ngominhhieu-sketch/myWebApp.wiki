1.Route trong lavalel là gì ?

-Routing là quá trình ánh xạ các yêu cầu từ trình duyệt đến một đoạn mã cụ thể trong ứng dụng.

-Laravel có hệ thống định tuyến mạnh mẽ và đơn giản, sử dụng Route class để định nghĩa cách các HTTP requests như GET, POST... được xử lý.

2.Ví dụ về định tuyến Get

Khi sử dụng `Route::get('/', function() { return 'Hello world'; });` thì khi truy cập vào trang chủ (`/`), thì sẽ hiển thị dòng chữ Hello world.

3.Cấu trúc thư mục route trong laravel

- Các file định tuyến nằm trong thư mục `routes/`.

- `web.php`: Dành cho các tuyến web, có middleware như session và CSRF.

- `api.php`: Dành cho các API, không có trạng thái (stateless), dùng middleware API và có thể tích hợp xác thực & phân quyền.

4.Chạy server Laravel:

Sử dụng lệnh `php artisan serve` để khởi động server cục bộ (mặc định cổng 8000).

Artisan là công cụ dòng lệnh mạnh mẽ của Laravel.

5.Hiển thị View thay vì chỉ trả về văn bản:

Thay vì trả về text, bạn có thể dùng `return view('user');` để trả về `file user.blade.php` trong thư mục `resources/views/`.

File Blade này chứa HTML và có thể hiển thị dữ liệu từ controller hoặc database.
