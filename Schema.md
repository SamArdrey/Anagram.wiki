# Database Schema
## `users`
|  Column Name          |  Data Type    |  Details                           |
|-----------------------|---------------|------------------------------------|
|  `id`                 |  integer      |  not null, primary key             |
|  `profile_body`       |  string       |  not null                          |
|  `Name`               |  string       |  not null                          |
|  `username`           |  string       |  not null                          | 
|  `email`              |  string       |  not null, indexed, unique         |
|  `profile_image_url`  |  url          |  allow null                        |*see note
|  `password_digest`    |  string       |  not null                          |
|  `session_token`      |  string       |  not null, indexed, unique         |
|  `created_at`         |  datetime     |  not null                          |
|  `updated_at`         |  datetime     |  not null                          |
* index on `username, unique: true`
* index on `session_token, unique: true`

## `images` - see note
|  Column Name          |  Data Type    |  Details                           |
|-----------------------|---------------|------------------------------------|
|  `id`                 |  integer      |  not null, indexed                 |
|  `image_url`          |  url          |  not null                          |
|  `body`               |  string       |  allow null                        |
|  `author_id`          |  integer      |  not null, foreign key             |
|  `created_at`         |  datetime     |  not null                          |
|  `updated_at`         |  datetime     |  not null                          |
* index on `author_id`
* `author_id` references `users`

## `image_likes`
|  Column Name          |  Data Type    |  Details                           |
|-----------------------|---------------|------------------------------------|
|  `id`                 |  integer      |  not null, primary key             |
|  `user_id`            |  integer      |  not null. foreign key, indexed    |
|  `image_id`            |  integer      |  not null, foreign key, indexed    |
|  `created_at`         |  datetime     |  not null                          |
|  `updated_at`         |  datetime     |  not null                          |
* index on `user_id, unique: true`
* index on `[user_id, image_id], unique: true`
* `user_id` references `users`
* `image_id` references `images`

## `comments`
|  Column Name          |  Data Type    |  Details                           |
|-----------------------|---------------|------------------------------------|
|  `id`                 |  integer      |  not null, primary key             |
|  `body`               |  string       |  not null                          |
|  `user_id`            |  integer      |  Allow null, foreign key, indexed  |
|  `parent_id`          |  integer      |  Allow null, foreign key, indexed  |
|  `image_id`           |  integer      |  not null, foreign key, indexed    |
|  `created_at`         |  datetime     |  not null                          |
|  `updated_at`         |  datetime     |  not null                          |
* index on `parent_id`
* index on `image_id`
* index on `user_id`
* `parent_id` references `comments`
* `image_id` references `images`
* `user_id` references `user_id`

## `follows`
|  Column Name          |  Data Type    |  Details                           |
|-----------------------|---------------|------------------------------------|
|  `id`                 |  integer      |  not null, primary key             |
|  `followed_id`        |  integer      |  Allow null, foreign key, indexed  |
|  `follower_id`        |  integer      |  not null, foreign key, indexed    |
|  `created_at`         |  datetime     |  not null                          |
|  `updated_at`         |  datetime     |  not null                          |
* index on `followed_id`
* index on `follower_id`
* `followed_id` references `users`
* `follower_id` references `users`

### NOTE: would a photo feed table for each user be necessary?

### NOTE: anything image related may be replaced with active storage. Updating with image tables and references for sake of being thorough.