# Thiết kế gioa diện trang thêm hợp đồng

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/729e16d7-4560-4fdb-93db-74c17729730e)

# Các thành phần chính

## [Thanh điều hướng](https://github.com/qvan7um/video-game-rental-service/wiki/Qu%E1%BA%A3n-l%C3%BD_Thanh-%C4%91i%E1%BB%81u-h%C6%B0%E1%BB%9Bng)

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/876e7114-d817-4309-890d-3c5183bff137)

## Biểu mẫu thêm hợp đồng

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/5a5a8cdf-818f-4d62-bd00-7a2da1de8148)

Hiển thị một biểu mẫu với các trường thông tin cần thiết để Admin nhập thông tin hợp đồng mới. Các trường thông tin bao gồm:

  * Game được thuê

    Admin có thể thêm tên game được thuê vào ô Game

  * Tên người thuê 

    Admin có thể thêm tên người thuê vào ô Tên người thuê
  * SĐT người thuê

    Admin có thể thêm SĐT người thuê vào ô SĐT
  * Email người thuê

    Admin có thể thêm email người thuê vào ô Email
  * Địa chỉ người thuê

    Admin có thể thêm địa chỉ người thuê vào ô SĐT  
  * Ngày thuê

    Admin có thể click vào biểu tượng quyển lịch để chọn ngày thuê
 
![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/caca87da-b476-4d67-a8b0-5ec9439bea59)
  * Kỳ hạn

    Admin có thể chọn kỳ hạn số ngày thuê, ngày kết thúc sẽ được tự động cập nhật = ngày thuê + kỳ hạn
  * Phương thức thanh toán

    Admin có thể tick chọn một trong các phương thức thanh toán 
  * Phương thức nhận game

    Admin có thể tick chọn một trong các phương thức nhận game
  
  * Tình trạng hợp đồng

    Admin có thể tick vào checkbox để chọn tình trạng hợp đồng

Sau khi điền đầy đủ các trường thông tin, Admin có thể click vào nút "Thêm" để hoàn thành việc thêm game vào hệ thống, game sẽ được thêm vào database

Để hủy bỏ việc thêm game, Admin có thể click vào nút "Hủy" 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/6280a609-68db-4a23-8410-7dbc929d8572)
