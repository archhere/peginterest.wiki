## `users`

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id  | integer	not null  | primary key  |
| user_name  | string  | not null indexed  |
| email  | string  | not null indexed  |
| image_url  | string  | null  |
| password_digest  | string  | not null  |
| session_token  | string  | not null  |	, 

## Join table for followers and followed

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| follower_id  | integer  | not null, foreign key (references user)  |
| followee_id  | integer  | not null, foreign key (references user)  |

## PEGS Table

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| url  | string  | not null  |
| title  | string  | not null  |
| description  | string  | null  |	
| author_id  | integer  | not null,foreign key, references(user)  |
| board_id  | integer  | not null,foreign key, references(board)  |		

## BOARDS Table

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| title  | string  | not null  |
| description  | string  | null  |
| author_id  | integer  | not null,foreign key, references(user)  |	
