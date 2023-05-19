# Samazon Database Schema

## `Users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | primary key, not null     |
| `username`        | string        | indexed, not null, unique |
| `email`           | string        | indexed, not null, unique |
| `session token`   | string        | indexed, not null, unique |
| `password digest` | string        | not null                  |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |

## `Products`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | primary key, not null     |
| `name`          | string        | indexed, not null         |
| `description`   | string        | not null                  |
| `price`         | string        | not null                  |
| `created at`    | datetime      | not null                  |
| `updated at`    | datetime      | not null                  |

## `Reviews`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | primary key, not null     |
| `title`         | string        | indexed, not null, unique |
| `body`          | string        | indexed, not null, unique |
| `rating`        | integer       | not null                  |
| `product_id`    | integer       | not null, foreign key     |
| `reviewer_id`   | integer       | not null, foreign key     |
| `created at`    | datetime      | not null                  |
| `updated at`    | datetime      | not null                  |

## `Cart Items`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | primary key, not null |
| `product_id`    | integer       | foreign key, not null |
| `user_id`       | integer       | foreign key, not null |
| `created at`    | datetime      | not null              |
| `updated at`    | datetime      | not null              |