# Class diagram (Sơ đồ lớp) biểu diễn database

![image](https://github.com/qvan7um/video-game-rental-service/assets/108073174/855d85e8-9101-45d7-9e77-5be5d755216d)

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