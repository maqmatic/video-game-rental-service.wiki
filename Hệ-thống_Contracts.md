Contract là hợp đồng thuê game của GameRental. Khi thuê một game, một contract tương ứng sẽ được tạo ra trong hệ thống. Nó sẽ đóng vai trò vừa là đơn đặt thuê game vừa là "hóa đơn" sau khi thuê game xong, tất cả nhờ vào trang thái (status) của contract.
## Các trạng thái của contract
Gồm có 5 trạng thái:
* **Pending**
* **Active**
* **Overdue**
* **Completed**
* **Canceled**
### Các trạng thái do hệ thống tự động cập nhật dựa trên ngày hiện tại
* **Pending**
  * Nếu ngày hiện tại `currentDate` sớm hơn ngày bắt đầu `StartDate` của contract thì nó sẽ ở trong trạng thái "Pending".
* **Canceled**
  * Nếu ngày hiện tại `currentDate` trễ hơn ngày bắt đầu `StartDate` và sớm hơn hoặc bằng ngày kết thúc `EndDate` của contract và khách hàng chưa đến nhận game (admin chưa nhấn vào nút "Activate") thì nó sẽ có trạng thái "Canceled".
* **Overdue**
  * Nếu ngày hiện tại `currentDate` trễ hơn ngày kết thúc `EndDate` của contract thì nó sẽ có trạng thái "Overdue".
### Các trạng thái do Admin cập nhật
* **Active**
  * Nếu ngày hiện tại `curentDate` bằng với ngày bắt đầu `StartDate` thì Admin có thể kích hoạt (activate) contract và contract sẽ chuyển sang trạng thái "Active".
* **Completed**
  * Nếu user trả lại game trước ngày kết thúc `EndDate` thì Admin sẽ thay đổi trạng thái contract thành "Completed".
* **Canceled**
  * Khi contract đang ở trạng thái "Active" (do hệ thống tự động cập nhật) nhưng trong thực tế, user vẫn chưa trả tiền và nhận game mặc dù `currentDate` đã trễ hơn `StartDate` thì Admin có thể hủy bỏ contract, và nó sẽ có trạng thái "Canceled".