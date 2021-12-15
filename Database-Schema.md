
<p>
  <a href="https://drawsql.app/lytravis/diagrams/chef-s-kiss">Database Schema</a>
</p>

 ![Database schema](https://cdn.discordapp.com/attachments/920377762068447282/920421269063757824/drawSQL-export-2021-12-14_13_05.png)
  <br>



# `Users`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| firstName        | varchar(50)   | not null              |
| lastName         | varchar(50)   | not null              |
| email            | varchar(50)   | not null, unique      |
| hashedPassword   | varchar(255)  | not null              |
| profilePic       | varchar(255)  | not null              |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |

# `Types`
| column name      | data type     | details               |
|------------------|---------------|-----------------------|
| id               | integer       | not null, primary key |
| name             | varchar(50)   | not null              |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |

# `Events`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| name             | varchar(50)   | not null              |
| description      | varchar(255)  | not null              |
| address          | varchar(50)   | not null              |
| city             | varchar(50)   | not null              |
| state            | varchar(50)   | not null              |
| zipCode          | integer       | not null              |
| latitude         | decimal       | not null              |
| longtitude       | decimal       | not null              |
| userId           | integer       | not null, foreign key |
| typeId           | integer       | not null, foreign key |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |
* `userId ` references `Users(id)` table
* `typeId` references `Types(id)` table

# `Reviews`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| userId           | integer       | not null, foreign key |
| eventId          | integer       | not null, foreign key |
| comment          | varchar(255)  | not null              |
| food             | integer       | not null              |
| experience       | integer       | not null              |
| cleanliness      | integer       | not null              |
| accuracy         | integer       | not null              |
| value            | integer       | not null              |
| communication    | integer       | not null              |
| longtitude       | integer       | not null              |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |
* `userId ` references `Users(id)` table
* `eventId` references `Events(id)` table

# `Reservations`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| userId           | integer       | not null, foreign key |
| eventId          | integer       | not null, foreign key |
| startTime        | datetime      | not null              |
| endTime          | datetime      | not null              |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |
* `userId ` references `Users(id)` table
* `eventsId` references `Events(id)` table

# `Images`
| column name      | data type     | details               |
|----------------  |---------------|-----------------------|
| id               | integer       | not null, primary key |
| eventId          | integer       | not null, foreign key |
| url              | varchar(255)  | not null              |
| createdAt        | timestamp     | not null              |
| updatedAt        | timestamp     | not null              |
* `eventId` references `Events(id)` table