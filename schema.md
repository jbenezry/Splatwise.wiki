# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null,                 |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `friendships`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| inviter_id      | integer   | not null, indexed         |
| invitee_id      | integer   | not null, indexed         |

* `inviter_id ` references `users`
* `invitee_id ` references `users`
* index on `inviter_id` (not explicitly needed, taken care of by joint index)
* index on `invitee_id` (not explicitly needed, taken care of by joint index)
* joint index on `inviter_id` and `invitee_id`, `unique: true`
* joint index on `invitee_id` and `inviter_id`, `unique: true`

## `expenses`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| amount           | float     | not null                       |
| description      | string    | not null                       |
| date             | datetime  | not null                       |
| involved_friends | array     | not null                       |
| payer            | string    | not null, check                |
| originator_id    | integer   | not null, indexed, foreign key |
| created_at  	   | datetime  | not null                       |
| updated_at  	   | datetime  | not null                       |

* `originator_id` references `users`
* index on `originator_id`
* check on `split_type`


## `comments`

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| body        	| text      	| not null                       	|
| author_id   	| integer   	| not null, indexed, foreign key 	|
| expense_id  	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* `author_id` references `users`
* `expense_id` references `expenses`
* index on `author_id`
* index on `expense_id`
