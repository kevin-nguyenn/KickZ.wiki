# Database Schema

## `Users`

| Column Name          | Data Type     | Details  |
| ---------------------|:------------- | :--------|
| `id`                 | integer       | not null, primary key    |
| `username`           | string        | not null, indexed, unique    |
| `email`              | string        | not null, indexed, unique    |
| `password_digest`    | string        | not null |
| `session_token`      | string        | not null, indexed, unique    |
| `created_at`         | datetime      | not null |
| `updated_at`         | datetime      | not null |

## `Shoes`

| Column Name          | Data Type     | Details  |
| ---------------------|:--------------| :--------|
| `id`                 | integer       | not null, primary key    |
| `name`               | string        | not null, indexed        |
| `ticker`             | string        | not null, indexed, unique|
| `created_at`         | datetime      | not null |
| `updated_at`         | datetime      | not null |

## `Transactions`

| Column Name          | Data Type     | Details  |
| ---------------------|:--------------| :--------|
| `id`                 | integer       | not null, primary key    |
| `user_id`            | integer       | not null, indexed, foreign key|
| `shoe_id`            | integer       | not null, indexed, foreign key|
| `price`              | float         | not null |
| `created_at`         | datetime      | not null |
| `updated_at`         | datetime      | not null |

## `Watchlist`

| Column Name          | Data Type     | Details  |
| ---------------------|:--------------| :--------|
| `id`                 | integer       | not null, primary key    |
| `user_id`            | integer       | not null, indexed, foreign key|
| `shoe_id`            | integer       | not null, indexed, foreign key|
| `created_at`         | datetime      | not null |
| `updated_at`         | datetime      | not null |

## `Followers`

| Column Name          | Data Type     | Details  |
| ---------------------|:--------------| :--------|
| `id`                 | integer       | not null, primary key    |
| `follower_id`        | integer       | not null, indexed, foreign key|
| `shoe_followed_id`   | integer       | not null, indexed, foreign key|
| `created_at`         | datetime      | not null |
| `updated_at`         | datetime      | not null |