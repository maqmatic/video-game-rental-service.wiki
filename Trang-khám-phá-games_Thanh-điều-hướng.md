![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/105403df-d1fa-4c3d-bfdc-4e8750633990)

Các thành phần trên thanh điều hướng trang khám phá games bao gồm:
* Logo GameRental
* Thanh tìm kiếm
* Liên kết đến trang tài khoản

# Logo GameRental 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/eb39341e-f686-4c24-98ec-f77f8a291b9d)

Khi nhấn vào logo GameRental người dùng sẽ được chuyển hướng về [trang chủ](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-ch%E1%BB%A7).

# Thanh tìm kiếm 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/3c36ecd2-510a-4ae6-bb23-8b54fec403a0)

Có 2 cách để tìm kiếm game:
* Nhập từ khóa vào thanh tìm kiếm, một danh sách gợi ý game sẽ xuất hiện bên dưới thanh tìm kiếm
* Nhập từ khóa vào thanh tìm kiếm và nhấn Enter, khi đó ta sẽ được chuyển hướng đến [trang tìm kiếm game](), tham số là từ khóa đã nhập sẽ được truyền vào hàm tìm kiếm

## Danh sách gợi ý game

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/78854ca4-4f90-4379-b45f-c2e39e2d617b)

Khi nhập từ khóa vào thanh tìm kiếm, hệ thống sẽ truy xuất database để tìm tất cả các game có tiêu đề khớp với từ khóa và hiển thị trong sách danh sách gợi ý (như hình trên):
* Các thông tin game hiển thị trong danh sách bao gồm:
  * Thumbnail game
  * Tiêu đề game
  * Nền tảng
  * Nhà phát hành
* Số lượng item trong danh sách tối đa là 16
* Khi nhấn chọn vào game trong danh sách sẽ được chuyển hướng sang [trang thông tin game]() tương ứng với game đó

Nếu không có game nào trong database có tiêu đề khớp với từ khóa thì danh sách gợi ý trên sẽ không hiện ra.

# Liên kết đến trang tài khoản

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/abdfeaf9-09d4-457c-a91a-f0cba177dab9)

Khi click vào biểu tượng này sẽ có 2 trường hợp xảy ra:
* Nếu chưa đăng nhập thì [form đăng nhập]() sẽ xuất hiện.
* Nếu đã đăng nhập thì sẽ được chuyển hướng đến [trang tài khoản]().

