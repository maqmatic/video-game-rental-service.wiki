Các thành phần ở khu vực vực nhãn lọc bao gồm:
* Khu vực nhãn lọc.
* Khu vực lọc chính.

# Khu vực nhãn lọc
Khu vực này bao gồm dòng text "Lọc" nằm ở đầu và một tập có không hoặc nhiều thành phần nhãn lọc có thể xóa được (Tham khảo [Deletable MUI Chip](https://mui.com/material-ui/react-chip/#clickable-and-deletable)). Các thành phần này có chức năng lọc kết quả tìm kiếm của người dùng. Khi người dùng lần đầu thực hiện việc tìm kiếm game khu vực này sẽ trống, các thành phần này chỉ xuất hiện khi người dùng nhấn vào các link trong khu vực lọc. Người dùng có thể thực hiện chọn nhiều link, mỗi link được chọn trong khu vực lọc tương ứng với một nhãn xuất hiện, mỗi link chỉ được chọn 1 lần. Các nhãn được sắp xếp theo chiều ngang, căn lề trái, nếu hết dòng các nhãn sẽ xuất hiện ở dòng dưới. Người dùng cũng có thể bỏ chọn nhãn bằng cách nhấn vào dấu "x" tương ứng với mỗi nhãn lọc.

![image](https://github.com/qvan7um/video-game-rental-service/assets/97494260/37e75097-3c6e-45a3-b2bc-9a364cd761ff)

# Khu vực lọc 
Khu vực lọc, như đã đề cập ở trên, bao gồm các link được hiễn thị đưới dạng danh sách phân cấp theo chiều dọc. Tức là các link sẽ được đặt lồng vào loại của nó như sau:


Các link được phân thành 5 loại: Nền tảng, Thể loại, Khám phá, Rating, Nhà phát hành. Khi người dùng lần đầu tìm kiếm mỗi loại sẽ hiện thị tối đa 3 link, để hiễn thị nhiều hơn có thể nhấn vào nút xem thêm ở từng thể loại.

![image](https://github.com/qvan7um/video-game-rental-service/assets/97494260/c05d61dd-1b26-4092-9914-ca52ca0391fa)

Về chi tiết:
* Nền tảng: đề cập đến loại thiết bị mà để chơi game. Bao gồm: PlayStation 5, PlayStation 4, PlayStaion 3, PlayStation 2, PlayStation Vita, PSP,, Nintendo Switch, Xbox 360.
* Thể loại: đề cập đến thể loại, kiểu game. Bao gồm: Hành động phiêu lưu, Chiến đấu, RPG, Bắn súng, Indie.
* Khám phá: là bộ lọc cho phép người dùng duyệt các danh mục khác nhau. Bao gồm: Phổ biến nhất, Sắp ra mắt, Mới ra mắt, Bán chạy nhất, Còn hàng.
* Nhà phát hành: đề cập đến công ty hay nhà phát phát triển game. Bao gồm: Sega, Capcom, Take-Two, Sony, Paradox.
