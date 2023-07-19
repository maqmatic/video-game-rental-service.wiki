## Truy xuất contracts từ database
Gửi GET request đến endpoint `/api/contracts` sẽ được trả về danh sách các `Contract` documents.

Có thể gửi GET request kèm theo truy vấn `sorts` (sắp xếp), `filters` (lọc), `page` (số thứ tự trang) và `pageSize` (kích thước trang, hay số lượng kết quả có thể hiển thị ở 1 trang). Ví dụ:
```
GET /api/contracts

?sorts=     id                         // Sắp xếp theo id
&filters=   status@=Active             // Lọc status có giá trị là Active
&page=      1                          // Đi đến trang số 1
&pageSize=  10                         // và hiển thị tối đa 10 item
```
* `sorts` có thể sắp xếp theo:
  * `id`: id của Contract.
* `filters` có thể lọc theo:
  * `Status`

## Tìm kiếm contract
Contract có thể được tìm kiếm bằng cách gửi GET request đến enpoint `api/contracts/search` kèm theo truy vấn `searchTerm`. Giá trị của `searchTerm` có thể được dùng để tìm kiếm bằng cách kiểm tra những :
* Tìm kiếm Contract theo `Title` của Game.
* Tìm kiếm Contract theo `Username` của Account.
* Tìm kiếm Contract theo `CustomerInfo` (Thông tin khách hàng).

Ví dụ: 

`GET /api/contracts/search?searchTerm=Chung` khi đó hệ thống sẽ tìm kiếm Contract theo từng trường hợp trên:
- Trả về danh sách các Contract của Game có `Title` chứa "Chung".
- Trả về danh sách các Contract của Account mà Account có `Username` chứa "Chung".
- Tương tự như trên cho `CustomerInfo`. Lưu ý cần tìm kiếm theo 4 trường `Name`, `Email`, `Address` và `PhoneNumber`.

Ngoài ra, cũng có thể sử dụng truy vấn `sorts`, `filters`, `page` và `pageSize` tương tự như trên để nối vào truy vấn `searchTerm` để có thể lọc hoặc sắp xếp kết quả tìm kiếm.

## Thêm contract
Thêm game bằng cách gửi POST request đến endpoint `/api/contract/create`, trong Body của POST request là thông tin của `Contract` document dưới dạng JSON. Tham khảo những trường nào `Contract` có thể và không thể null trong [thiết kế database](https://github.com/qvan7um/video-game-rental-service/wiki/Thi%E1%BA%BFt-k%E1%BA%BF-database).

## Sửa contract
Sửa game bằng cách gửi PUT request đến endpoint `/api/contract/update/{id}`, trong đó `{id}` là `Id` của contract muốn sửa trong database. Trong Body của PUT request bắt buộc phải có thêm `Id` của contract muốn sửa.

## Xóa contract
Xóa contract bằng cách gửi DELETE request đến endpoint `/api/contract/delete/{id}`, trong đó `{id}` là `Id` của contract muốn xóa khỏi database.

## Đánh dấu contract là hoàn thành (Completed)

Để đánh dấu contract là hoàn thành gửi UPDATE request đến endpoint `/api/contract/complete/{id}`, trong đó `{id}` là `Id` của contract muốn đánh dấu là Completed.

## Đánh dấu contract là đã hủy (Canceled)

Để đánh dấu contract là đã hủy gửi Update request đến endpoint `/api/contract/cancel/{id}`, trong đó `{id}` là `Id` của contract muốn đánh dấu là Canceled.

## Kích hoạt contract (activate) chuyển trạng thái của contract thành Active

Để kích hoạt contract gửi Update request đến endpoint `/api/contract/activate/{id}`, trong đó `{id}` là `Id` của contract muốn kích hoạt.