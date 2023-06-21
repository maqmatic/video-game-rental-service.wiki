Khu vực hiển game bao gồm:
* Dòng Text.
* Nút sắp xếp
* Một danh sách các game.

# Dòng text
Nếu kết quả danh sách các game trả về dựa theo từ khóa nhập vào của người dùng lớn hơn 0, thì dòng text có giá trị là "Kết quả cho" cộng với từ khóa mà người dùng nhập. Chẳng hạn người dùng nhập "God", thì dòng text có giá trị là "Kết quả cho "God"".
![image](https://github.com/qvan7um/video-game-rental-service/assets/97494260/acdb8954-4c03-41f4-af3e-c4c15b4a8fe2)

Nếu không thể tìm được bất kì kết quả nào dựa trên từ khóa mà người dùng nhập thì dòng text sẽ có giá trị là "Không tìm thấy game".
![image](https://github.com/qvan7um/video-game-rental-service/assets/97494260/d94c44ee-ef24-40ef-b861-732c134384db)


# Nút sắp xếp
Nút sắp xếp nằm ở đầu khu vưc tìm kiếm.
Khi click vào nút sắp xếp một menus sẽ hiện ra. menus này bao gồm:
* Độ phổ biến: Sắp xếp danh sách game theo độ phổ biến giảm dần (Độ phổ biến được tính theo lượt thuê từ lúc game được thêm vào cơ sở dữ liệu)
* Ngày phát hành - mới nhất: Sắp xếp danh sách game theo ngày phát hành, game mới hơn sẽ được hiễn thị trước, game cũ hơn sẽ được hiễn thị sau.
* Ngày phát hành - cũ nhất: Sắp xếp danh sách game theo ngày phát hành, game cũ hơn sẽ được hiễn thị trước, game mới hơn sẽ được hiễn thị sau.
* Đánh giá - cao nhất: Sắp xếp danh sách game theo điểm đánh giá, game có điểm đánh giá cao hơn sẽ được hiễn thị trước, game có điểm đánh giá thấp hơn sẽ được hiễn thị sau.
* Đánh giá - thấp hơn: Sắp xếp danh sách game theo điểm đánh giá, game có điểm đánh giá thấp hơn sẽ được hiễn thị trước, game có điểm đánh cao hơn sẽ được hiễn thị sau.
* A - Z: Sắp xếp game theo thứ tự bảng chữ cái tăng dần.
* Z - A: Sắp xếp game theo thứ tự bảng chữ cái giảm dần.  
(tham thảo [Lexicographic order](https://en.wikipedia.org/wiki/Lexicographic_order))

![image](https://github.com/qvan7um/video-game-rental-service/assets/97494260/a0077bc5-f952-4fa9-85d7-d90ce9f64b70)

# Danh sách các game
Danh sách các game là kết quả của việc tìm kiếm, danh sách game có thể bao gồm 1 game hoặc nhiều game được truy xuất từ cơ sở dữ liệu, nếu không thể tìm thấy game dựa trên từ khóa mà người dùng gõ vào thanh tìm kiếm, khi đó khu vực hiễn game sẽ trống.
Trong trường hợp tìm thấy game. Danh sách game sẽ được hiễn thị trên trang game theo dạng bảng gồm các đối tượng game. Trong đó mỗi đối tượng game sẽ có:
- Một thẻ game (có thể click): Bao gồm hình ảnh của game, khi click vào người dùng sẽ được dẫn tới trang thông tin chi tiết của đối tượng game đó.
- Một dòng tiêu đề game (có thể click): Bao gồm một link (là tên của game), khi click vào link sẽ được dẫn tới trang thông tin chi tiết của đối tượng game đó.

![image](https://github.com/qvan7um/video-game-rental-service/assets/99972405/0a124741-bfb1-4ffd-9b93-da4c69ed7501)

Số lượng thẻ game tối đa hiển thị trên 1 trang là 24 thẻ

Ấn vòa mũi tên bên phải để chuyển sang trang tiếp theo (Nếu người dùng đang ở trang cuối cùng, khi ấn vào mũi tên bên phải người dùng sẽ không được chuyển hướng tới trang khác) và ấn vào mũi tên bên trái để trở về trang trước đó (Nếu người dùng đang ở trang đầu tiên, khi ấn vào mũi tên bên trái, người dùng sẽ không được chuyển hướng tới trang khác) 

Text thể hiện số trang hiện tại được hiển thị góc dưới bên phải trang



