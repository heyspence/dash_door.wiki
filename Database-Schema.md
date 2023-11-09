## `users`

| Column Name       | Data Type   | Details                          |
|-------------------|-------------|----------------------------------|
| `id`              | bigint      | not null, primary key            |
| `first_name`      | string      | not null                         |
| `last_name`       | string      | not null                         |
| `email`           | string      | not null, unique, indexed        |
| `phone_number`    | string      | not null, unique                 |
| `country`         | string      | not null                         |
| `password_digest` | string      | not null                         |
| `session_token`   | string      | not null                         |
| `created_at`      | datetime    | not null                         |
| `updated_at`      | datetime    | not null                         |

+ index on `email, unique: true`
+ index on `session_token , unique: true`

## `restaurants`

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

+ `has_many :menu_items`

## `menu_items`

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null              |
| `price`         | float     | not null              |
| `restaurant_id` | integer   | not null, foreign key |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

+ `belongs_to :restaurant`