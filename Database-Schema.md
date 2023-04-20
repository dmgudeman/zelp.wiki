# Postgres Database Schema


## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `lat`             | float     | not null                  | 
| `lng`             | float     | not null                  | 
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
| `type_id`         | integer   | not null, foreign key          | 
| `address`         | string    | not null                       | 
| `phone`           | string    | not null, unique               | 
| `email`           | string    | not null, unique               | 
| `website`         | string    | not null, unique               | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `name, unique: true`
+ has_one `type`
+ note: TYPE is to define which business types can be filtered
+ note: not certain how to deal with ADDRESSES at this point
+ especially if needs to interface with google maps


## `business_types`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `type`            | string    | not null, indexed, unique |  
| `sub_type_id`.    | bigint    | not null, indexed, unique |
| `sub_type`        | string    | not null, indexed, unique | 
| `cost`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `type, unique: true`
+ index on `type, unique: true`
+ index on `sub_type, unique: true`
+ question about the best way to integrate sub_type, another table?

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `author_id`          | integer   | not null, indexed, foreign key |
| `business_id`        | integer   | not null, indexed, foreign key |
| `body`               | text      | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `business_id` references `businesses`
+  index on `author_id`
+  index on `business_id`
+ `belongs_to business`
+ `belongs_to author`




