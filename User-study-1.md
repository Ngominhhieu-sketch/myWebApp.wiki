1. Giới thiệu về PHP

PHP (viết tắt của Hypertext Preprocessor) là một ngôn ngữ lập trình kịch bản (scripting language) phía server, được sử dụng phổ biến trong phát triển web. PHP chủ yếu được nhúng trực tiếp vào mã HTML để tạo ra các trang web động và tương tác.

Đặc điểm nổi bật của PHP:

Chạy trên server: PHP xử lý mã trên máy chủ và chỉ gửi kết quả (HTML, dữ liệu) về trình duyệt.

Tính năng động: PHP có khả năng thay đổi nội dung trang web dựa trên tương tác của người dùng.

Kết nối cơ sở dữ liệu: PHP dễ dàng kết nối với các hệ quản trị cơ sở dữ liệu như MySQL, PostgreSQL, SQLite...

2. Cú pháp của PHP

2.1 Mã PHP luôn được đặt trong thẻ `<?php ... ?>`

Khi viết mã PHP, bạn cần sử dụng cặp thẻ PHP:

`<?php
 
    // code PHP

?>`

2.2 Khai báo biến trong PHP

Biến trong PHP bắt đầu với ký tự $ và không cần khai báo kiểu dữ liệu trước khi sử dụng.

Một số kiểu dữ liệu phổ biến trong PHP:

String (Chuỗi): "Hello" hoặc 'Hello'

Integer (Số nguyên): 1, -20, 999

Float/Double (Số thực): 3.14, -0.5

Boolean (Giá trị logic): true hoặc false

3. Cấu trúc điều khiển
3.1 Cấu trúc rẽ nhánh (Conditional Statements)

if: Kiểm tra điều kiện đơn giản.

`<?php

$age = 18;

if ($age >= 18) {

    echo "Bạn đủ tuổi trưởng thành";

}

?>`


if...else: Kiểm tra và thực hiện 2 hành động dựa trên điều kiện.

`<?php
$diem = 7;
if ($diem >= 5) {
    echo "Đậu";
} else {
    echo "Rớt";
}
?>`


switch...case: Dùng để so sánh giá trị của một biến với nhiều trường hợp.

`<?php
$day = 3;
switch ($day) {
    case 1:
        echo "Thứ Hai";
        break;
    case 2:
        echo "Thứ Ba";
        break;
    case 3:
        echo "Thứ Tư";
        break;
    default:
        echo "Không xác định";
}
?>`

3.2 Cấu trúc lặp (Loops)

for: Lặp qua một số lần xác định.

<?php
for ($i = 1; $i <= 5; $i++) {
    echo "Số: $i <br>";
}
?>


while: Lặp khi điều kiện đúng.

<?php
$i = 1;
while ($i <= 5) {
    echo "Số: $i <br>";
    $i++;
}
?>


do...while: Lặp ít nhất một lần trước khi kiểm tra điều kiện.

<?php
$i = 1;
do {
    echo "Số: $i <br>";
    $i++;
} while ($i <= 5);
?>

4. Hàm (Function)

Hàm là một khối lệnh có tên, dùng để thực hiện một nhiệm vụ nhất định. Cú pháp định nghĩa hàm trong PHP như sau:

Cú pháp định nghĩa hàm:
function tenHam($thamso1, $thamso2, ...) {
    // Khối lệnh thực hiện
    return $giatri;  // có thể có hoặc không
}


Ví dụ hàm đơn giản:

<?php
function xinChao() {
    echo "Xin chào PHP!";
}
xinChao(); // Gọi hàm
?>

5. Vai trò của PHP trong phát triển ứng dụng web
PHP thực hiện các vai trò chính sau trong phát triển ứng dụng web:

Xử lý phía server (Server-side scripting): PHP xử lý tất cả các yêu cầu từ trình duyệt và trả về kết quả dưới dạng HTML, JSON, hoặc dữ liệu khác.

Tạo trang web động: PHP giúp tạo các trang web thay đổi nội dung dựa trên dữ liệu người dùng.

Kết nối và thao tác với cơ sở dữ liệu: PHP rất mạnh mẽ trong việc kết nối với MySQL và các hệ quản trị cơ sở dữ liệu khác, giúp truy xuất và lưu trữ dữ liệu.

Xử lý form và dữ liệu người dùng nhập: PHP có khả năng tiếp nhận dữ liệu từ form và xử lý chúng (ví dụ: gửi email, lưu trữ trong cơ sở dữ liệu).

Quản lý session và cookie: PHP có thể lưu trữ thông tin người dùng (session) để theo dõi các phiên làm việc và sử dụng cookie để lưu trữ thông tin trên trình duyệt.

Tích hợp dễ dàng với HTML, CSS, JavaScript: PHP có thể nhúng mã HTML và JavaScript trong các script PHP, làm việc mượt mà với các ngôn ngữ khác.