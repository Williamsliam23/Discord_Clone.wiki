#users

|  column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| username  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

#servers

|  column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, foreign key, indexed  |
| title  | string  | not null  |
| description  | string  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

#channels

|  column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| server_id  | integer  | not null, foreign key, indexed  |
| title  | string  | not null  |
| user_id  | string  | not null, foreign key, indexed  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

#messages

|  column name | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| server_id  | integer  | not null, foreign key, indexed  |
| channel_id  | integer  | not null, foreign key, indexed  |
| user_id  | integer  | not null, foreign key, indexed  |
| body  | string  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |