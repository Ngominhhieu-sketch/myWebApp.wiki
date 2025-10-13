**# User story 13: Restful API Requed Get**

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
**# User story 14: Restful API Request Post**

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