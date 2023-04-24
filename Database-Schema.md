# Postgres Database Schema


## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ note: may add addresses, phone, not sure how granular to be with this data

## `businesses`
| column name       | data type | details                   |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `name`            | string    | not null, indexed, unique      | 
| `address`         | string    | not null                       | 
| `phone`           | string    | not null, unique               | 
| `email`           | string    | not null, unique               | 
| `website`         | string    | not null, unique               | 
| `cost`            | string    | not null                       |
| `lat`             | float     | not null                       | 
| `lng`             | float     | not null                       | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `name, unique: true`
+ has_many_tags

## `tags`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `tag`             | string    | not null, indexed, unique |  
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `tag, unique: true`
+ has_many_businesses

## `businesses_tags`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `business_id`     | bigint    | not null, foreign_key     |  
| `tag_id`          | bigint    | not null, foreign_key     |  
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `business_id`
+ index on `tag_id`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `author_id`          | integer   | not null, indexed, foreign key |
| `business_id`        | integer   | not null, indexed, foreign key |
| `rating`             | integer   | not null                       |
| `body`               | text      |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `business_id` references `businesses`
+  index on `author_id`
+  index on `business_id`
+ `belongs_to business`
+ `belongs_to author`
+ the `rating` is not null but the `review` text can be left blank




