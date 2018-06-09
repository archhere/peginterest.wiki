## `users`

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| `id` | integer | not null primary key  |
| `firstname`  | string  | not null |
| `lastname`  | string  | not null |
| `username`  | string  | not null |
| `email`  | string  | not null|
| `image_url`  | string  |   |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null  |	, 

* index on `username`, `unique: true`
* index on `session_token`, `unique: true`

## `Join table for followers and followed`

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null primary key |
| `follower_id`  | integer  | not null, foreign key |
| `followee_id`  | integer  | not null, foreign key |

* index on `follower_id` and `followee_id`
* `follower_id` and `followee_id` references `user`
* index on `[:follower_id, :followee_id]`, `unique: true`

## `PEGS Table`

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `url`  | string  | not null  |
| `title`  | string  | not null  |
| `description`  | text  | null  |	
| `author_id`  | integer  | not null,foreign key, references(user)  |
| `board_id`  | integer  | not null,foreign key, references(board)  |		

* index on `author_id` and `board_id`
* `author_id` references `user`
* `board_id` references `board`

## `BOARDS Table`

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `title`  | string  | not null  |
| `description`  | text  | null  |
| `author_id`  | integer  | not null,foreign key, references(user)  |	

* index on `author_id`
* `author_id` references `user`