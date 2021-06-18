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
| created_at  | date/time | not null              |
| updated_at  | date/time | not null              |


### `Locations`
| Column Name | Data Type |        Details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|     name    |   string  |    not null, unique   |
|  region_id  |  integer  | not null, foreign key |
| created_at  | date/time | not null              |
| updated_at  | date/time | not null              |
* `region_id` references `regions` table


### `Inns`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| location_id | integer   | not null, foreign key |
| region_id   | integer   | not null, foreign key |
| host_id     | integer   | not null, foreign key |
| price       | integer   | not null              |
| created_at  | date/time | not null              |
| updated_at  | date/time | not null              |
* `location_id` references `locations` table
* `region_id` references `regions` table
* `host_id` references `users` table


### `Reservations`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| inn_id      | integer   | not null, foreign key |
| start_date  | datetime  | not null              |
| end_date    | datetime  | not null              |
| price       | integer   | not null              |
| created_at  | date/time | not null              |
| updated_at  | date/time | not null              |
* `user_id` references `users` table
* `inn_id` references `inns` table

### `Reviews`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| inn_id         | integer   | not null, foreign key |
| reservation_id | integer   | not null, foreign key |
| rating         | integer   | not null              |
| comment        | string    | not null              |
* `user_id` references `users` table
* `inn_id` references `inns` table
* `reservation_id` references `reservations` table

***
### `Visual Reference`
<img src="https://github.com/cheshirekate8/skyrimINN/blob/main/frontend/src/images/schema.png" />
* `created_at` and `updated_at` are assumed on all tables.