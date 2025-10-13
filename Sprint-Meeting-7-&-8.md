# **User story 13: Restful API Requed Get**

API GET là phương thức dùng để lấy dữ liệu từ máy chủ.

Dữ liệu được truyền qua URL (thông qua query parameters).

GET không làm thay đổi dữ liệu trên server và có thể được cache.

ví dụ code :
```
public function bookStore(Request $request)
    {
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    }
```
# ** User story 14: Restful API Request Post**

POST là gì?

POST là một trong các HTTP methods dùng để gửi dữ liệu từ form hoặc request lên server.

Ví dụ 
```
public function postBook(Request $request)
    {
        //form value 
        //body http form value

        $bookID = $request->input('id');
        $bookName = $request->input('bookName');
        $bookCode = $request->input('bookCode');
        $bookAuthor = $request->input('bookAuthor');

 

        Book::create([
            "bookName" => $bookName,
            "bookCode" => $bookCode,
            "bookAuthor" => $bookAuthor
        ]);



        return response()->json(
            [
                'Post success ' => true,
                "bookName" => $bookName,
                "bookCode" => $bookCode,
                "bookAuthor" => $bookAuthor
            ]
        );
    }
```
# **User story 15: Restful API Requed PUT**
Trong PHP, phương thức PUT thường được dùng khi bạn làm việc với API (RESTful API) — cụ thể là khi bạn muốn cập nhật (update) dữ liệu trên server.
```
<?php
// Chỉ xử lý nếu request là PUT
if ($_SERVER['REQUEST_METHOD'] === 'PUT') {
    // Lấy dữ liệu từ body của request
    $data = file_get_contents("php://input");

    // Giả sử client gửi dữ liệu dạng JSON
    $input = json_decode($data, true);

    // Kiểm tra dữ liệu
    if ($input && isset($input['id'])) {
        echo "Cập nhật sách có ID: " . $input['id'] . "\n";
        echo "Tên sách: " . $input['name'] . "\n";
        echo "Tác giả: " . $input['author'];
    } else {
        echo "Dữ liệu không hợp lệ!";
    }
}
?>
```
