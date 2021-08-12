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

* `type_id` references `CarTypes` Table

# Events
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null, PK  |
| name        | string     | not null      |
| user_Id     | integer    | not null, FK  |
| category_Id | integer    | not null, FK  |
| day         | date       | not null      |
| address     | string     | not null      |
| city        | string     | not null      |
| state       | string     | not null      |
| image       | string     | not null      |
| start       | timestamp  | not null      |
| end         | timestamp  | not null      |

* `userId` references `Users` Table
* `category_id` references `Categories` Table

# RSVPs (Joins Table)
| Column Name |  Data Type |   Details     |
|:-----------:|:----------:|:-------------:|
| id          | integer    | not null, PK  |
| event_Id    | integer    | not null, FK  |
| user_Id     | integer    | not null, FK  |
| username    | string     | not null      |

* `event_Id` refencers `Events` Table
* `user_Id` references `Users` Table

# Comments
| Column Name  | Data Type  |    Details   |
|:------------:|:----------:|:------------:|
| id           |   integer  | not null, PK |
| comment      |   string   |   not null   |
| event_Id     |   integer  | not null, FK |
| user_Id      |   integer  | not null, FK |

`event_Id` references `Events` Table
`user_Id` references `Users` Table

# CarTypes
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|    id        |   integer   | not null, PK |
|    type      |    string   |   not null   |

# Categories
| Column Name  |  Data type  |    Details   |
|:------------:|:-----------:|:------------:|
|    id        |   integer   | not null, PK |
|    category  |    string   |   not null   |
