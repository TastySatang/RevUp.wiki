# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| email           | string     | not null     |
| hashedPassword  | string     | not null     |
| hashedPassword  | string     | not null     |
| hashedPassword  | string     | not null     |
| hashedPassword  | string     | not null     |
* username:Unique, email:unique 

# listings
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null , PK |
| title       | string     | not null      |
| userId      | integer    | not null, FK  |
| typeId      | integer    | not null, FK  |
| address     | string     | not null      |
| city        | string     | not null      |
| state       | string     | not null      |
| country     | string     | not null      |
| lat         | decimal    | not null      |
| long        | decimal    | not null      |
| price       | number     | not null      |
* userId references Users, typeId references Types

# Bookings ( joins table )
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null , PK |
| spotId      | integer    | not null, FK  |
| userId      | integer    | not null ,FK  |
| startDate   | date       | not null      |
| endDate     | date       | not null      |
* spotId references Spots, userId references Users

# Images
| Column Name  |           Data Type           |    Details   |
|:------------:|:-----------------------------:|:------------:|
|  id          |            integer            | not null ,PK |
|  spotId      |            integer            | not null, FK |
|  imgSrc      |             text              |   not null   |
* ownerCount default value is zero ( 0 ), genreId references Genres

# Reviews ( joins table )
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
|   id         |   integer  | not null, PK |
|   comment    |   string   |   not null   |
|   rating     |   integer  |              |
|   spotId     |   integer  | not null ,FK |
|   userId     |   integer  | not null, FK |
* spotId references Spots , userId references Users
* rating: min = 0, max = 10

# Type
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|    id        |   integer   | not null, PK |
|    type      |    string   |   not null   |
* name is Unique