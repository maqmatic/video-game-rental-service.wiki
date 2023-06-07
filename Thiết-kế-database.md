# Class diagram biểu diễn database (MongoDB denormalized + normalized)

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/2082e848-2d75-4521-87b9-8dfea33b6bf5)

_**Lưu ý**: Có thể thay đổi trong quá trình phát triển._

## Game - Document
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| Id | ObjectId | Id riêng của document. |
| Title | String | Tiêu đề của game. |
| Genre | Array | Mảng bao gồm các thể loại của game. Ví dụ, Genre: [ "Action", "Adventure" ] |
| Platform | String | Nền tảng của game. |
| Explore | Array | Mảng bao gồm các nhãn khám phá của game. Ví dụ, Explore: [ "Most popular", "New release" ] |
| ReleaseDate | Date | Ngày phát hành của game. |
| Developer | Array | Nhà phát triển của game, có thể có nhiều hơn 1. |
| Publisher | String | Nhà phát hành của game. |
| Description | String | Phần mô tả của game. |
| ESRBRating | String | Đánh giá ESRB của game. |
| Media | GameMedia (Array) | Subdocument chứa các media của game như trailers, screenshots. |
| TotalContracts | Int | Tổng số lương contract thuê game này. |
| Price | RentPrice | Giá thuê của game tương ứng với thời hạn thuê. |

- ### GameMedia - Subdocument (_Có thể thay đổi_)
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| Type | String | |
| URL | String | |
| Caption | String | |

- ### RentPrice - Subdocument (_Có thể thay đổi_)
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| ThreeDays | Decimal | |
| SevenDays | Decimal | |
| FourteenDays | Decimal | |
| ThirtyDays | Decimal | |

## Contract - Document
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| Id | ObjectId | Id riêng của document. |
| GameId | ObjectId | Id riêng của game document. |
| Status | String | Trạng thái của contract. Ví dụ: "Active", "Pending", "Completed"... |
| CustomerInfo | Customer | Thông tin của khách hàng thuê game. |
| StartDate | Date | Ngày contract bắt đầu có hiệu lực. |
| EndDate | Date | Ngày contract hết hạn. |
| PaymentMethod | String | Phương thức thanh toán. |
| ShipmentMethod | String | Phương thức nhận game. |
| ShippingFee | Decimal | Phí vận chuyển đối với phương thức giao game tận nhà. |
| LateFee | Decimal | Phí trễ hạn |
| TotalCost | Decimal | Tổng số tiền phải trả cho contract. |

- ### Customer - Subdocument
| Trường | Kiểu dữ liệu | Mô tả |
| ------ | ------------ | ----- |
| Name | String | |
| PhoneNumber | String | |
| Email | String | |
| Address | String | |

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