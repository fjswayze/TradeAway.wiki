users 

| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null                  |
| first_name      | string   | not null                  |
| last_name       | string   | not null                  |
| email           | string   | not null                  |
| session_token   | string   | not null                  |
| available_funds | float    | not null                  |
| created_at      | datetime | not null, indexed, unique |
| updated_at      | datetime | not null, indexed, unique |

companies 

| column name | datatype | details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| symbol      | string   | not null, indexed, unique |
| created_at  | datetime |                           |
| updated_at  | datetime | not null, indexed, unique |

shares

| column name | datatype | details                   |
|-------------|----------|---------------------------|
|      id     | integer  | not null, primary key     |
| company_id  | integer  | not null, foreign key     |
| user_id     | integer  | not null, foreign key     |
| num_owned   | integer  | not null                  |
| created_at  | datetime | not null, indexed, unique |
| updated_at  | dateime  | not null, indexed, unique |

watchlist 

| column name | datatype | details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| user_id     | integer  | not null, foreign key     |
| company_id  | integer  | not null, foreign key     |
| created_at  | datetime | not null, indexed, unique |
| updated_at  | datetime | not null, indexed, unique |



