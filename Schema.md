
## `Users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `first_name`      |  string   | not null                  |
| `last_name`       |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `session_token, unique: true`
- `has_many listings, reservations, reviews`

## `Listing`

| column name   | data type | details                        |
| :-----------  | :-------: | :----------------------------- |
| `id`          |  integer  | not null, primary key          |
| `price`       |  float    | not null                       |
| `title`       |  string   | not null                       |
| `description` |  text     | not null                       |
| `location`    |  string   | not null                       |
| `owner_id`    |  integer  | not null, foreign_key          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `index on `owner_id`
- `belongs_to user`

## `Reviews`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `listing_id` |  integer  | not null              |
| `user_id`    |  integer  | not null              |
| `review`     |  text     | not null              |
| `rating`     |  integer  | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `index on user_id`
- `index on listing_id`
- `belongs_to user`


## `Reservations`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `listing_id` |  integer  | not null              |
| `guest_id`   |  integer  | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


- `index on `guest_id`
- `index on `listing_id`
- `belongs_to user`


