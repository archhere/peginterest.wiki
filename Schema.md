**USERS TABLE**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |

user id | integer | not null, unique true
description | string | 

id | integer | not null, primary key
user_name | string | not null, indexed
email |	string | not null, indexed, unique
image_url | string | not null
password_digest | string | not null
session_token |	string | not null
 