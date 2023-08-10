# `users`
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `phone_number`    | string    | not null, indexed, unique |

- index on `email, unique: true`
- index on `session_token, unique: true`
- index on `phone_number, unique: true`
- `has_many :reservations`
- `has_many :reviews, through: :reservations`

# `restaurants`
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `name`            | string    | not null, indexed     |
| `address`         | string    | not null              |
| `description`     | text      | not null, limit: 280  |
| `phone`           | string    | not null              |
| `cuisine`         | string    | not null              |
| `price`           | string    | not null              |
| `rating`          | float     |                       |
| `neighborhood`    | array     | not null              |
| `hours`           | string    |                       |
| `dining_style`    | string    |                       |
| `dress_code`      | string    |                       |
| `parking_details` | string    |                       |
| `website`         | string    |                       |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

- index on `name`
- index on `cuisine`
- index on `neighborhood`
- `has_many :reservations`
- `has_many :reviews` //please confirm if through :reservations is not needed

# `reservations`
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | bigint    | not null, primary key          |
| restaurant_id   | integer   | not null, foreign key, indexed |
| user_id         | integer   | not null, foreign key, indexed |
| date            | string    | not null                       |
| time            | string    | not null                       |
| party_size      | integer   | not null                       |
| occasion        | string    |                                |
| special_request | string    |                                |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

add review_id

- index on `restaurant_id`
- index on `user_id`
- index on [user_id, restaurant_id], unique: true // ask how to fix this - Is this just logic i should check later just not as a validation?
- `belongs_to user`
- `belongs_to restaurant`
- `belongs_to review`

# reviews
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | bigint    | not null, primary key |
| user_id         | integer   | not null, foreign key |
| restaurant_id   | integer   | not null, foreign key |
| body            | string    |                       |
| overall_rating  | integer   | not null              |
| food_rating     | integer   | not null              |
| service_rating  | integer   | not null              |
| ambience_rating | integer   | not null              |
| value_rating    | integer   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

- index on `user_id`
- index on `restaurant_id`
- `belongs_to user`
- `belongs_to restaurant`