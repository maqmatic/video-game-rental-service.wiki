# Thiết kế giao diện trang thuê game

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/a0e26450-26c0-4211-9022-5a738b1e35af)

# Các thành phần chính

## Thanh chức năng trên

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/f0b5923c-5a43-450e-85c9-a30cfb20d991)

Ở thanh này có biểu tượng mũi tên quay lại để có thể:
* Quay lại trang [trang thông tin game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-th%C3%B4ng-tin-game) nếu được chuyển hướng từ trang này
* Quay lại trang [trang khám phá game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-kh%C3%A1m-ph%C3%A1-games) nếu được chuyển hướng từ trang này

## Khu vực thông tin khách hàng

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/8bc92829-331e-4bcb-a9aa-706f678c4719)

Các thông tin khách hàng bao gồm:
* Họ tên
   * Họ tên khách hàng phải ghi hoa chữ cái đầu của mỗi từ, không được chứa kí tự số hay kí tự đặc biệt
* Email
* Số điện thoại
   * Số điện thoại phải là kí tự số
* Địa chỉ
* Thời hạn thuê 
   * Để chọn thời hạn thuê, khách hàng ấn vào dấu mũi tên bên phải ô thời hạn thuê. Một list các thời hạn thuê tương ứng với phí thuê sẽ được mở xuống như hình

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/52c327a5-3b01-496a-9f4b-ec67d0a475bc)

   Sau đó, khách hàng chọn thời gian thuê phù hơp với nhu cầu của mình

## Khu vực thông tin game muốn thuê

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/53212417-1028-4cb0-8c49-36973be248f3)

Các thông tin bao gồm:
* Các thông tin chính của game như hình ảnh trailer, tên game, thể loại game. Để có thể xem chi tiết game cần thuê, khách hàng di chuột tới khu vực tên game và click trái chuột, [trang thông tin game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-th%C3%B4ng-tin-game) sẽ hiện ra
* Thông tin thành tiền 
   * Phí vận chuyển được tính theo km (nếu khách hàng chọn phương thức giao tận nhà)
   * Tiền thuê game
   * Tổng thành tiền
## Khu vực phương thức nhận hàng và thanh toán

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/3a7ebcce-6173-4b86-bb7d-6285b0a7c8d4)


Các thông tin bao gồm 
* Phương thức nhận hàng
     * Nhận tại cửa hàng
      Khi khách hàng tích chọn nhận tại cửa hàng, sẽ xuất hiện cửa sổ ngày đến nhận bên dưới. Khách hàng click vào biểu tưởng chiếc lịch để chọn ngày

      ![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/1901a243-ada1-48f4-bc76-3433a950e1b6)

      Cửa sổ lịch sẽ mở ra

      ![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/f46550b2-719e-4c06-8a0d-54eb3b36879f)

      Khách hàng sử dụng mũi tên và các nút chức năng để chọn ngày đến nhận thích hợp.

    * Giao tận nhà

* Phương thức thanh toán 
    
    Khách hàng chọn một trong hai hình thức thanh toán
    * Thanh toán qua thẻ tín dụng/ ghi nợ
    * Thanh toán sau khi nhận hàng
## Thanh chức năng dưới

![image](https://github.com/qvan7um/video-game-rental-service/assets/127719218/52ebda32-ae08-4ee3-b577-dd78970337fd)

Thanh chức năng này gồm hai nút với hai chức năng khác nhau

* Xác nhận
   Sau khi hoàn thành xong các thông tin, khách hàng ấn Xác nhận để tạo hợp đồng thuê. Hợp đồng thuê sẽ được thêm với trạng thái đang chờ

* Hủy
   Khi khách hàng không muốn tiếp tục thuê, ấn vào nút Hủy để trở lại trang trước [trang thông tin game](https://github.com/qvan7um/video-game-rental-service/wiki/Trang-th%C3%B4ng-tin-game) 
