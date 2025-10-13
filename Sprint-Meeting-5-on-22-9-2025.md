# **User story 10: Middleware**

Middleware (dịch nôm na: “phần trung gian”) là lớp trung gian nằm giữa request của người dùng và response của server.

Nó giúp xử lý hoặc kiểm tra dữ liệu trước khi request đến controller, hoặc trước khi response gửi về client.
```
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CheckAge
{
    public function handle(Request $request, Closure $next)
    {
        if ($request->age < 18) {
            return redirect('no-access');
        }

        return $next($request);
    }
}
```
# **User story 11: Authentication**

Authentication (xác thực) là quá trình kiểm tra xem người dùng có thật sự là họ không — nói cách khác, là bước đăng nhập (login).

Sau khi xác thực thành công, hệ thống sẽ tạo một “chứng minh thư” (token, session, cookie...) để người dùng không cần đăng nhập lại liên tục.
```

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use Illuminate\Foundation\Auth\AuthenticatesUsers;

class LoginController extends Controller
{
 
    use AuthenticatesUsers;
 
   protected $redirectTo = '/home';


    public function __construct()
    {
        $this->middleware('guest')->except('logout');
    }
}
require __DIR__.'/auth.php';
```
# **User story 12: Blade temple**
Blade là template engine (bộ máy mẫu) của Laravel — giúp bạn viết HTML + PHP logic dễ đọc hơn, ngắn gọn hơn và bảo mật hơn.
```
<div class="container">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header">{{ __('Verify Your Email Address') }}</div>

                <div class="card-body">
                    @if (session('resent'))
                        <div class="alert alert-success" role="alert">
                            {{ __('A fresh verification link has been sent to your email address.') }}
                        </div>
                    @endif

                    {{ __('Before proceeding, please check your email for a verification link.') }}
                    {{ __('If you did not receive the email') }},
                    <form class="d-inline" method="POST" action="{{ route('verification.resend') }}">
                        @csrf
                        <button type="submit" class="btn btn-link p-0 m-0 align-baseline">{{ __('click here to request another') }}</button>.
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
```
