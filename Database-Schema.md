# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `Journals`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `category_id` references `categories`
+ index on `author_id`
+ index on `category_id`
  
## `Comments`
| column name           | data type | details                        |
|:----------------------|:---------:|:-------------------------------|
| `id`                  | integer   | not null, primary key          |
| `body`                | integer   | not null, primary key          |
| `user_id`             | integer   | not null, indexed, foreign key |
| `journal_id`          | integer   | not null, indexed, foreign key |             
| `parent_comment_id`   | integer   | not null, indexed, foreign key |             
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

+ `user_id` references `users`  
+ `journal_id` references `Journals`
+ index on `[:journal_id, :user_id], unique: true`
+ index on `:parent_comment_id`


## `Upvotes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `journal_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `journal_id` references `Journals`
+ index on `[:journal_id, :user_id], unique: true`


## `Categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null                       |
| `description`     | integer   | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
