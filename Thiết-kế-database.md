# Class diagram biểu diễn database (MongoDB denormalized + normalized)

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/12e14be5-b61c-40c0-8b7b-c19f7fe108f8)

_**Lưu ý**: Có thể thay đổi trong quá trình phát triển._

## Game - Document
| Trường | Kiểu dữ liệu | Nullable | Mô tả |
| ------ | ------------ | -------- | ----- |
| Id | ObjectId | ✅ | Id riêng của document. MongoDB sẽ tự động tạo nếu null. |
| Title | String | ❌ | Tiêu đề của game. |
| Genre | Array | ❌ | Mảng bao gồm các thể loại của game. Ví dụ, Genre: [ "Action", "Adventure" ] |
| Platform | String | ❌ | Nền tảng của game. |
| Explore | Array | ✅ | Mảng bao gồm các nhãn khám phá của game. Ví dụ, Explore: [ "Most popular", "New release" ] |
| ReleaseDate | Date | ❌ | Ngày phát hành của game. |
| Developer | Array | ❌ | Nhà phát triển của game, có thể có nhiều hơn 1. |
| Publisher | String | ❌ | Nhà phát hành của game. |
| Description | String | ✅ | Phần mô tả của game. |
| ESRBRating | String | ❌ | Đánh giá ESRB của game. |
| BoxArt | String | ❌ | Box art của game (sẽ khác nhau đối với từng nền tảng). |
| Media | GameMedia (Array) | ❌ | Subdocument chứa các media của game như trailers, screenshots. |
| Price | RentPrice | ❌ | Giá thuê của game tương ứng với thời hạn thuê. |

- ### GameMedia - Subdocument
| Trường | Kiểu dữ liệu | Nullable | Mô tả |
| ------ | ------------ | -------- | ----- |
| Type | String | ❌ | Loại media của game. Có thể là image hoặc video. |
| URL | String | ❌ | URL dẫn đến nguồn của media. Có thể lấy từ các nguồn trên mạng như Steam, Epic games... |
| Caption | String | ✅ | Mô tả ngắn gọn, có thể không có. |

- ### RentPrice - Subdocument
| Trường | Kiểu dữ liệu | Nullable | Mô tả |
| ------ | ------------ | -------- | ----- |
| ThreeDays | Decimal | ❌ | Giá thuê 3 ngày. |
| SevenDays | Decimal | ❌ | Giá thuê 7 ngày. |
| FourteenDays | Decimal | ❌ | Giá thuê 14 ngày. |
| ThirtyDays | Decimal | ❌ | Giá thuê 30 ngày. |

## Contract - Document
| Trường | Kiểu dữ liệu | Nullable | Mô tả |
| ------ | ------------ | -------- | ----- |
| Id | ObjectId | ✅ | Id riêng của document. MongoDB sẽ tự động tạo nếu null. |
| GameId | ObjectId | ❌ | Id riêng của game document. |
| Status | String | ❌ | Trạng thái của contract. Ví dụ: "Active", "Pending", "Completed"... |
| CustomerInfo | Customer | ❌ | Thông tin của khách hàng thuê game. |
| StartDate | Date | ❌ | Ngày contract bắt đầu có hiệu lực. |
| EndDate | Date | ❌ | Ngày contract hết hạn. Sẽ được tự động tính dựa vào RentalDuration. |
| RentalDuration | Int | ❌ | Thời hạn thuê game. |
| PaymentMethod | String | ❌ | Phương thức thanh toán. |
| ShipmentMethod | String | ❌ | Phương thức nhận game. |
| ShippingFee | Decimal | ✅ | Phí vận chuyển đối với phương thức giao game tận nhà. |
| LateFee | Decimal | ✅ | Phí trễ hạn. Được tính bằng cách lấy ngày hiện tại trừ cho EndDate và nhân với một số tiền không đổi. |
| TotalCost | Decimal | ✅ | Tổng số tiền phải trả cho contract. (ShippingFee + RentPrice.xxxDays) |

- ### Customer - Subdocument
| Trường | Kiểu dữ liệu | Nullable | Mô tả |
| ------ | ------------ | -------- | ----- |
| Name | String | ❌ | Tên khách hàng. |
| PhoneNumber | String | ❌ | Số điện thoại của khách hàng. |
| Email | String | ❌ | Địa chỉ email của khách hàng. |
| Address | String | ❌ | Đỉa chỉ của khách hàng. |

## Account - Document
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| Id | ObjectId | Id riêng của document. |
| Role | String | Vai trò của tài khoản người dùng. Có thể là "User" hoặc "Admin". |
| UserName | String | Tên tài khoản. |
| Password | String | Mật khẩu đăng nhập của tài khoản. |
| Email | String | Tên email đăng nhập của tài khoản. |
| ContractIds | Array | Danh sách các Id của hợp đồng liên kết với tài khoản. |
| Points | Float | Điểm tích lũy của tài khoản. |

<!--
Database được biểu diễn bằng UML class diagram, bao gồm 3 mô hình dữ liệu:
* Account
* Contract (hợp đồng thuê game)
* Game

GameMedia và Customer có thể hiểu là sub-document hay embedded document trong MongoDB.

GameMedia có 3 trường:
* Type
  * Là loại media. Có thể là "BoxArt", "Trailer" hay "Screenshot".
* URL
  * Là link dẫn đến media đó.
* Caption
  * Là mô tả ngắn về media này. VD: "Gameplay trailer".
-->