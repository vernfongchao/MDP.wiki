### Database Schema
![image](https://user-images.githubusercontent.com/91238232/190269375-d050899c-4df2-4ae2-993a-738e038921e4.png)

# Tables

## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| first_name | integer | not null |
| last_name | integer | not null |
| email | string | not null, indexed, unique |
| username | string | not null, max_length: 40, indexed, unique |
| hashed_password | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- Index on `email, unique: true`
- Index on `username, unique: true`

## hosts

| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key|
| bio | string | not null |
| city | string | not null |
| state | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table

## spots
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| host _id | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| country | string | not null |
| name | string | not null |
| price | decimal | not null |
| description | string | not null |
| guest | integer | not null |
| bedrooms | integer | not null |
| bathrooms | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `host_id` references `hosts` Table

## reviews
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key  |
| spot_id | integer | not null, foreign key  |
| ratings | integer | not null |
| reviews | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table
- `spot_id` references `spots` Table

## images
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| image | string | not null |
| spot_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `spot_id` references `spots` Table

## favorite
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| spot_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `spot_id` references `spots` Table
- `user_id` references `users` Table

## bookings
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| spot_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| start_date | datetime | not null |
| end_date | datetime | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `spot_id` references `spots` Table
- `user_id` references `users` Table

## amenities
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| spot _id | integer | not null |
| parking | boolean | not null |
| kitchen | boolean | not null |
| patio | boolean | not null |
| pool | boolean | not null |
| hot_tub | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `spot_id` references `spots` Table
