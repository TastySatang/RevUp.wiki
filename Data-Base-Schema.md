# Users
|   Column Name   | Data Type  |   Details    |
|:---------------:|:----------:|:------------:|
| id              | integer    | not null, PK |
| username        | string     | not null     |
| email           | string     | not null     |
| hashedPassword  | string     | not null     |
| description     | string     | not null     |
| vehicle         | string     |              |
| vehicle_pic     | string     |              |
| type_id         | integer    |           FK |


# Events
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null, PK  |
| name        | string     | not null      |
| user_Id     | integer    | not null, FK  |
| catagory_Id | integer    | not null, FK  |
| day         | date       | not null      |
| address     | string     | not null      |
| city        | string     | not null      |
| state       | string     | not null      |
| image       | string     | not null      |
| start       | timestamp  | not null      |
| end         | timestamp  | not null      |


# RSVPs
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null, PK  |
| event_Id    | integer    | not null, FK  |
| user_Id     | integer    | not null, FK  |

# Comments
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
| id           |   integer  | not null, PK |
| comment      |   string   |   not null   |
| event_Id     |   integer  | not null, FK |
| user_Id      |   integer  | not null, FK |

# CarType
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|    id        |   integer   | not null, PK |
|    type      |    string   |   not null   |

# EventCatagory
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|    id        |   integer   | not null, PK |
|    category  |    string   |   not null   |
