**1. Controllers là gì ?**

-Controller là lớp PHP trong Laravel, chịu trách nhiệm xử lý các yêu cầu HTTP từ người dùng gửi đến.

-Controller đóng vai trò là “trung gian” giữa Route (định tuyến) và Model (xử lý dữ liệu) cũng như View (giao diện).

-Khi người dùng truy cập một URL (ví dụ: /sinhvien/1), route sẽ gọi controller tương ứng để thực thi logic, lấy dữ liệu và trả về kết quả (thường là một view).

Chúng ta phải dùng controllers bởi vì:

-Tổ chức code rõ ràng hơn: thay vì viết logic xử lý ngay trong file route (ví dụ web.php), controller giúp bạn tách riêng phần xử lý ra thành các phương thức riêng biệt.

-Dễ bảo trì và mở rộng: code controller dễ đọc, dễ sửa, dễ thêm tính năng mới.

-Tái sử dụng code: nhiều route có thể gọi chung một controller, hoặc cùng một phương thức với các tham số khác nhau.

**2. Ví dụ trong controllers **
```
<?php

namespace App\Http\Controllers;

use App\User;
use App\Http\Controllers\Controller;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     *
     * @param  int  $id
     * @return View
     */
    public function show($id)
    {
        return view('user.profile', ['user' => User::findOrFail($id)]);
    }
}
```
Controller sẽ lấy dữ liệu từ database (thông qua model User) và truyền dữ liệu đó vào view (ví dụ view user/profile) để hiển thị.
**3. Tổng kết **

-Controller giúp phân tách rõ ràng giữa các phần trong ứng dụng web.

-Nó xử lý request, gọi model lấy dữ liệu, sau đó trả về view với dữ liệu cần thiết.

-Việc sử dụng controller giúp code sạch, dễ bảo trì, mở rộng và tái sử dụng.
