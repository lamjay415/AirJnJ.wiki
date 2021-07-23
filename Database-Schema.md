## users
| column name     | data    | details                   |
|-----------------|---------|---------------------------|
| id              | integer | not null, primary key     |
| email           | string  | not null, indexed, unique |
| first_name      | string  | not null                  |
| last_name       | string  | not null                  |
| birthdate       | date    | not null                  |
| password_digest | string  | not null                  |
| session_token   | string  | not null, indexed, unique |

## listings
| column name     | data    | details                   |
|-----------------|---------|---------------------------|
| id              | integer | not null, primary key     |
| email           | string  | not null, indexed, unique |
| first_name      | string  | not null                  |
| last_name       | string  | not null                  |
| birthdate       | date    | not null                  |
| password_digest | string  | not null                  |
| session_token   | string  | not null, indexed, unique |

## reservations
| column name     | data    | details                   |
|-----------------|---------|---------------------------|
| id              | integer | not null, primary key     |
| email           | string  | not null, indexed, unique |
| first_name      | string  | not null                  |
| last_name       | string  | not null                  |
| birthdate       | date    | not null                  |
| password_digest | string  | not null                  |
| session_token   | string  | not null, indexed, unique |
