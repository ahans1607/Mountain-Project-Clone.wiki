# User
***
| column name     | data type | details                         |
|-----------------|-----------|---------------------------------|
| id              | integer         | not null, primary key     |
| username        | integer         | not null, unique          |
| firstName       | VARCHAR         | not null,                 |
| lastName        | VARCHAR         | not null,                 |
| email           | string          | not null, unique          |
| created_at      | datetime        | not null                  |
| updated-at      | datetime        | not null                  |
| hashedPassword  | string.binary   | not null                  |

# Spot
***
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, UNIQUE             |
| picture     | string    | not null              |
| description | string    | not null              |
| location    | string    | not null,             |
| type        | string    | not null,             |
| grade       | string    | not null,             |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

#
