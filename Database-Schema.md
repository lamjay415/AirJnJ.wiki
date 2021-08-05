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
| column name         | data    | details                        |
|---------------------|---------|--------------------------------|
| id                  | integer | not null, primary key          |
| user_id             | integer | not null, foriegn key, indexed |
| property_type_group | string  | not null                       |
| property_type       | string  | not null                       |
| privacy_type        | string  | not null                       |
| price               | decimal | not null                       |
| location            | string  | not null                       |
| max_guests          | integer | not null                       |
| num_beds            | integer | not null                       |
| num_bedrooms        | integer | not null                       |
| num_bathrooms       | integer | not null                       |
| amenities           | string  | optional                       |
| title               | string  | not null                       |
| description         | text    | not null                       |

## reservations
| column name | data    | details                        |
|-------------|---------|--------------------------------|
| id          | integer | not null, primary key          |
| user_id     | integer | not null, foriegn key, indexed |
| listing_id  | integer | not null, foriegn key, indexed |
| start_date  | date    | not null                       |
| end_date    | date    | not null                       |
| price       | float   | not null                       |
| total       | float   | not null                       |
| guests      | integer | not null                       |
