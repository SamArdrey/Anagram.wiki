# [Database Schema](https://github.com/SamArdrey/ThisIsNotInstagram/wiki/Schema#Database)
## [`users`](https://github.com/SamArdrey/ThisIsNotInstagram/wiki/Schema#users)

|    Column Name      |  Data Type    |  Details                    |
|---------------------|---------------|-----------------------------|
|  `id`               |  integer      |  not null, primary key      |
|  `username`         |  string       |  not null                   | 
|  `email`            |  string       |  not null, indexed, unique  |
|  `password_digest`  |  string       |  not null                   |
|  `session_token`    |  string       |  not null, indexed, unique  |
|  `created_at`       |  datetime     |  not null                   |
|  `updated_at`       |  datetime     |  not null                   |

* index on `username, unique: true`
* index on `session_token, unique: true`

#