## Truy xuất games từ database
### Truy xuất tất cả các games
Gửi GET request đến endpoint `/api/games` sẽ được trả về danh sách các `Game` documents.

Có thể gửi GET request kèm theo truy vấn `sorts` (sắp xếp), `filters` (lọc), `page` (số trang) và `pageSize` (kích thước trang, hay số lượng kết quả có thể hiển thị ở 1 trang). Ví dụ:
```
GET /api/games

?sorts=     popularity                 // Sắp xếp theo mức độ phổ biến
&filters=   platform@=PlayStation 5    // Lọc games có platform là "PlayStation 5"
&page=      1                          // Đi đến trang số 1
&pageSize=  10                         // và hiển thị tối đa 10 item
```
* `sorts` có thể sắp xếp theo:
  * `popularity`: Mức độ phổ biến, được xác định dựa trên số lượng `Contract` thuê cùng một `Game`.
  * `releaseDate`
* `filters` có thể lọc theo:
  * `genre`
  * `platform`
  * `developer`
  * `publisher`

### Truy xuất game dựa trên Id của game đó
Gửi GET request đến endpoint `/api/game/<id>`, trong đó `<id>` là Id của `Game`.

## Tìm kiếm game theo title
Gửi GET request đến endpoint `api/games/search` kèm theo truy vấn `searchTerm`. Ví dụ: `GET /api/games/search?searchTerm=god` sẽ được trả về một danh sách bao gồm các games có chứa "god" trong `Title`.

Ngoài ra, cũng có thể sử dụng truy vấn `sorts`, `filters`, `page` và `pageSize` tương tự như trên để nối vào truy vấn `searchTerm` để có thể lọc hoặc sắp xếp kết quả tìm kiếm.

## Thêm game
Thêm game bằng cách gửi POST request đến endpoint `/api/game/create`, trong Body của POST request là thông tin của `Game` document dưới dạng JSON. Tham khảo những trường nào `Game` có thể và không thể null trong [thiết kế database](https://github.com/qvan7um/video-game-rental-service/wiki/Thi%E1%BA%BFt-k%E1%BA%BF-database).

## Sửa game
Sửa game bằng cách gửi PUT request đến endpoint `/api/game/update/{id}`, trong đó `{id}` là `Id` của game muốn sửa trong database. Trong Body của PUT request bắt buộc phải có thêm `Id` của game muốn sửa.

## Xóa game
Xóa game bằng cách gửi DELETE request đến endpoint `/api/game/delete/{id}`, trong đó `{id}` là `Id` của game muốn xóa khỏi database.