# Thiết kế giao diện trang thêm game

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/85cf528d-4929-4226-8bf6-f6b43ad260cb)

# Các thành phần chính:

## [Thanh điều hướng](https://github.com/qvan7um/video-game-rental-service/wiki/Qu%E1%BA%A3n-l%C3%BD_Thanh-%C4%91i%E1%BB%81u-h%C6%B0%E1%BB%9Bng)

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/876e7114-d817-4309-890d-3c5183bff137)

## Biểu mẫu thêm game

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/763ba518-e75e-47e3-a922-fa13d045520e)

Hiển thị một biểu mẫu với các trường thông tin cần thiết để Admin nhập thông tin game mới. Các trường thông tin bao gồm:

* Thumbnail 
  
  Admin click vào dấu cộng để tiến hành thêm Thumbnail cho game muốn thêm 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/32bfa9ca-72a3-4231-b0ee-fbc90394d5d0)
 
  Khi click vào dấu cộng, một form thêm media sẽ hiện lên 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/f4fa5f00-1816-4e66-bbb6-35412ad93ef4)
 
  Form media sẽ gồm tiêu đề và 3 trường thông tin:

   Type: loại media, có 2 giá trị là image và video, admin có thể chọn bằng cách ấn vào để hiển thị 1 dropdown gồm 2 lựa chọn

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/458059e5-1e55-42f0-b640-186e46ab8301)
  
   URL: tại đây admin sẽ nhập đường dẫn tới hình ảnh hoặc video mình muốn thêm vào

   Caption: Caption sẽ là lời chú thích cho ảnh hoặc video

* Ảnh/Video 

  Admin click vào dấu cộng để tiến hành thêm ảnh hoặc video cho game muốn thêm 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/55100fd8-fcc2-4e5e-88ab-938060d20e49)
* Tiêu đề game 

  Admin có thể điền tên game muốn thêm vào ô Tiêu đề

* Thể loại game 
   
  Admin có thể điền thể loại của game muốn thêm vào ô Thể loại, đối với các game thuộc nhiều thể loại, thông tin các thể loại điền vào ô Thể loại được cách nhau bởi ", "

* Nền tảng

  Admin có thể điền nền tảng của game muốn thêm vào ô Nền tảng, đối với các game được hỗ trợ trên nhiều nền tngar, thông tin các nền tảng điền vào ô Nền tảng được cách nhau bởi ", "

* Nhà phát triển

  Tên nhà phát triển sẽ được điền trong ô Nhà phát triển

* Nhà phát hành
  
  Tên nhà phát triển sẽ được điền trong ô Nhà phát triển

* Ngày phát hành 
  
  Admin có thể click vào biểu tượng quyển lịch để chọn ngày phát hành 
  
![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/caca87da-b476-4d67-a8b0-5ec9439bea59)


* Thẻ

  Các thẻ dùng để phân loại game vào các nhóm có thể là Phổ biến nhất, Nổi bật, Mới, Sắp ra mắt (Có thể chọn một hoặc không chọn) 

* Esrb Rating

  Ô này dùng để nhập Esrb rating của game

* Mô tả
  
  Mô tả của game muốn thêm sẽ được điền vào ô mô tả

Sau khi điền đầy đủ các trường thông tin, Admin có thể click vào nút "Thêm" để hoàn thành việc thêm game vào hệ thống, game sẽ được thêm vào database

Khi game được thêm thành công, một thông báo sẽ hiện lên để thông báo về việc thêm game thành công 

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/04bfaeac-0f68-4325-aa6b-45679bf412cb) 

Để hủy bỏ việc thêm game, Admin có thể click vào nút "Hủy", trang web sẽ trở lại trang quản lí game

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/6280a609-68db-4a23-8410-7dbc929d8572)








