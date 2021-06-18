### `Users`
|   Column Name   | Data Type |        Details        |
|:---------------:|:---------:|:---------------------:|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed_password | string    | not null              |
| created_at      | date/time | not null              |
| updated_at      | date/time | not null              |

### `Regions`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |

### `Locations`
| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|     name    |   string  |    not null, unique   |
|  region_id  |  integer  | not null, foreign key |

### Next
***
### `Visual Reference`
<img src="https://github.com/cheshirekate8/skyrimINN/blob/main/frontend/src/images/schema.png">