## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## restaurants
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| creator_id  | integer   | not null              |
| city        | string    | not null              |
| price       | integer   | not null              |
| rating      | integer   |                       |
| description | text      | not null              |
| image_url   | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## restaurant_images
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| restaurant_id | integer   | not null, indexed, foreign key |
| image_url     | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

## reservations
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| res_time      | datetime  | not null                       |
| party_size    | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

## reviews
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| body          | text      |                                |
| rating        | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

## Favorites
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |