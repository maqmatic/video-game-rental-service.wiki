![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/6f732d1b-eb17-4086-a6f3-d47b2465210a)

Các thành phần ở khu vực này bao gồm:
* Thanh tìm kiếm
* Thanh lọc
* Thanh sắp xếp
* Khu vực hiển thị các nhãn lọc

# Thanh tìm kiếm

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/5c8eb7de-3930-4ee7-9eca-615e7128df5f)

* Khi nhập từ khóa vào thanh tìm kiếm và nhấn Enter, hê thống sẽ bắt đầu truy xuất database và hiện thị các game tìm thấy ở [danh sách game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-qu%E1%BA%A3n-l%C3%BD-game_Khu-v%E1%BB%B1c-danh-s%C3%A1ch-game).
* Từ khóa có thể là ID game, tiêu đề game, nền tảng, thể loại, nhà phát hành... Hệ thống sẽ lần lượt kiểm tra từng thuộc tính của game trong database.
* Nếu không có game trùng khớp với kết quả tìm kiếm, sẽ không có game nào được hiển thị

# Thanh lọc

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/8d66589f-45ed-4353-91bf-efe17fe2ba54)

## Menu các mục để lọc

<img src="https://github.com/qvan7um/video-game-rental-service/assets/108073174/9d4ba569-93cd-4777-b67e-3635da2a4e11" width="200" />

* Khi nhấn vào thanh "Lọc" một menu sẽ hiện ra bên dưới thanh (như hình), menu sẽ gồm các mục (tương ứng với các thuộc tính của game) như:
  * Nền tảng
  * Thể loại
  * Nhà phát hành
  * ...

### Danh sách các nhãn lọc tương ứng với các mục

* Khi nhấn chọn 1 trong các mục trong menu đó, một danh sách bao gồm các nhãn lọc tướng ứng với mục đó sẽ xuất hiện. Ví dụ, nếu nhấn chọn mục thể loại, danh sách các nhãn lọc bao gồm các thể loại:

<img src="https://github.com/qvan7um/video-game-rental-service/assets/108073174/a2b1c0fb-0b8f-43b4-a03e-20061ab17b40" width="400" />

Các game có giá trị thuộc tính khớp với nhãn lọc đã chọn sẽ được hiện thị trong [danh sách game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-qu%E1%BA%A3n-l%C3%BD-game_Khu-v%E1%BB%B1c-danh-s%C3%A1ch-game).

# Khu vực hiển thị các nhãn lọc

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/43c68ffd-9e78-4763-bef2-450402d4225c)

Các nhãn lọc sau khi được chọn sẽ được hiển thị ở đây. Mỗi thuộc tính lọc chỉ hiển thị trên 1 nhãn lọc

Các game có thuộc tính khớp với các nhãn lọc này sẽ được hiển thị trong [danh sách game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-qu%E1%BA%A3n-l%C3%BD-game_Khu-v%E1%BB%B1c-danh-s%C3%A1ch-game).

# Thanh sắp xếp

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/b1458408-688c-4670-944e-e625227d55c8)

Khi nhấn chọn thanh sắp xếp, một menu bao gồm các lựa chọn để sắp xếp theo sẽ xuất hiện bên dưới:

<img src="https://github.com/qvan7um/video-game-rental-service/assets/108073174/21f14198-515b-43a4-8942-88b28dba8d6f" width="400" />