## `Users`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `user_img_url` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `Listings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `site_title` | string | not null |
| `description` | textarea | not null |
| `daily_cost` | float | not null |
| `check_in_time` | string | not null |
| `check_out_time` | string | not null |
| `is_camping` | boolean | not null |
| `local_activities` | array | not null | 
| `check_out_before` | string | not null | 
| `location` | ???? | not null | 
| `icon_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id` references `users`
* consider making activities another table and potentially a table for amenities

## `Listing Photos` 
| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `listing_id` | integer | not null, indexed, foreign key  |
| `image_url` | string | not null | 
| `order` | integer | not null |
* index on foreign key `listing_id` references `listings`

## `Listing Photos` 
| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `listing_id` | integer | not null, indexed, foreign key  |
| `image_url` | string | not null | 
| `order` | integer | not null |


## `Bookings`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `listing_id`  | integer |  not null, indexed, foreign key |
| `start_date` | date | not null |
| `end_date` | date | not null |
| `num_guests` | integer | not null  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id` references `users`
* index on foreign key `listing_id` references `listings`

## `Reviews`

| column name | data type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `listing_id` | integer | not null, indexed, foreign key |
| `comment`  | textarea |  not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id` references `users`
* index on foreign key `listing_id` references `listings`
