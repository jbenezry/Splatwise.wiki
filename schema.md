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
| requester_id    | integer   | not null, indexed, unique |
| requestee_id    | integer   | not null, indexed, unique |
| accepted        | boolean   | not null                  |

* `requester_id` references `users`
* index on `requester_id`
* `requestee_id` references `users`
* index on `requestee_id`


## `expenses`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| amount           | float     | not null                       |
| description      | string    | not null                       |
| category         | string    | not null, check                |
| date             | datetime  | not null                       |
| image_url        | string    | not null                       |
| involved_friends | array     | not null                       |
| payer            | string    | not null, check                |
| split_type       | string    | not null, check                |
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
