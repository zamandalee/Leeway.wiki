## ```users```
|   Column Name   | Data Type | Details                   |
|:---------------:|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| display_name    | string    | not null                  |
| img_url         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
- index on ```username```, ```unique: true```
- index on ```session_token```, ```unique: true```

## ```channels```
| Column Name | Data Type | Details               |
|:-----------:|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| private     | boolean   | not null              |

## ```direct_messages```
| Column Name | Data Type | Details               |
|:-----------:|-----------|-----------------------|
| id          | integer   | not null, primary key |

## ```messages```
| Column Name | Data Type | Details                        |
|:-----------:|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| chat_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- ```user_id``` references ```users```
- ```chat_id``` references either ```direct_messages``` or ```channels```