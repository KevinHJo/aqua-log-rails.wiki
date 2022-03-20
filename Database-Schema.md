## **`users`**
| column name           | datatype | details                   |
|-----------------------|----------|---------------------------|
| **`id`**              | integer  | not null, primary key     |
| **`username`**        | string   | not null, indexed, unique |
| **`email`**           | string   | not null, indexed, unique |
| **`password_digest`** | string   | not null                  |
| **`session_token`**   | string   | not null, indexed, unique |
| **`created_at`**      | datetime | not null                  |
| **`updated_at`**      | datetime | not null                  |
+ index on `username`, unique: true
+ index on `email`, unique: true
+ index on `session_token`, unique: true

## **`tanks`**
| column name       | datatype | details                        |
|-------------------|----------|--------------------------------|
| **`id`**          | integer  | not null, primary key          |
| **`name`**        | string   | not null                       |
| **`owner_id`**    | integer  | not null, indexed, foreign key |
| **`created_at`**  | datetime | not null                       |
| **`updated_at`**  | datetime | not null                       |
+ `owner_id` references `users`
+ index on [`owner_id`, `name`], unique: true

## **`logs`**
| column name    | datatype | details                        |
|----------------|----------|--------------------------------|
| **`id`**         | integer  | not null, primary key          |
| **`user_id`**    | string   | not null, indexed, foreign key |
| **`tank_id`**    | integer  | not null, indexed, foreign key |
| **`log_type`**   | string   | not null                       |
| **`value`**      | float    | not null                       |
| **`date`**       | datetime | not null                       |
| **`created_at`** | datetime | not null                       |
| **`updated_at`** | datetime | not null                       |
+ `user_id` references `users`
+ `tank_id` references `tanks`

## **`posts`**
| column name       | datatype | details                        |
|-------------------|----------|--------------------------------|
| **`id`**          | integer  | not null, primary key          |
| **`body`**        | string   | not null                       |
| **`channel_id`**  | integer  | not null, foreign key          |
| **`author_id`**   | integer  | not null, indexed, foreign key |
| **`parent_id`**   | integer  | not null, indexed, foreign key |
| **`created_at`**  | datetime | not null                       |
| **`updated_at`**  | datetime | not null                       |
+ `channel_id` references `channels`
+ `author_id` references `users`
+ `parent_id` references `posts`
+ index on [`:channel_id`, `:author_id`, `parent_id`]