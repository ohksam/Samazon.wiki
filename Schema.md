# Samazon Database Schema

## `Users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | primary key, not null     |
| `name`            | string        | not null                  |
| `email`           | string        | indexed, not null, unique |
| `session token`   | string        | indexed, not null, unique |
| `password digest` | string        | not null                  |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |
* `has_many cart_items`
* `has_many reviews`
* indexes on `email, session_token` - unique

## `Products`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | primary key, not null     |
| `name`          | string        | indexed, not null         |
| `description`   | string        | not null                  |
| `price`         | float         | not null                  |
| `category`      | string        | not null                  |
| `created at`    | datetime      | not null                  |
| `updated at`    | datetime      | not null                  |
* `has_many reviews`
* `has_many cart_items`
* ~~index on `name` (maybe price? if we're sorting/filtering by price on listings pages?)~~


## `Reviews`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | primary key, not null     |
| `title`         | string        | indexed, not null         |
| `body`          | string        | indexed, not null         |
| `rating`        | integer       | not null                  |
| `product_id`    | integer       | not null, foreign key     |
| `reviewer_id`   | integer       | not null, foreign key     |
| `created at`    | datetime      | not null                  |
| `updated at`    | datetime      | not null                  |
* `belongs_to reviewer`
* `belongs_to product`
* indexes on `title, body`
* index on `[product_id, reviewer_id], unique: true`


## `Cart Items`
| **column name** | **data type** | **details**             |
|-----------------|---------------|-------------------------|
| `id`            | bigint        | primary key, not null   |
| `purchased`     | boolean       | not null, default: false|
| `product_id`    | integer       | foreign key, not null   |
| `consumer_id`   | integer       | foreign key, not null   |
| `created at`    | datetime      | not null                |
| `updated at`    | datetime      | not null                |
* `belongs_to product`
* `belongs_to user`
* index on `[product_id, consumer_id], unique: true`