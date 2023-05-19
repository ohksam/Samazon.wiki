# Samazon Database Schema

## `Users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | primary key, not null     |
| `username`        | string        | indexed, not null, unique |
| `session token`   | string        | indexed, not null, unique |
| `password digest` | string        | not null                  |
| `email`           | string        | indexed, not null, unique |
| `created at`      | datetime      | not null                  |
| `updated at`      | datetime      | not null                  |