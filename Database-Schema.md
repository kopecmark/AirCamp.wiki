## `users`

| column_name | data_type | details |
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

## `listings`

| column_name | data_type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `site_title` | string | not null |
| `description` | text | not null |
| `daily_cost` | float | not null |
| `check_in_time` | string | not null |
| `check_out_time` | string | not null |
| `lng` | float | not null |
| `lat` | float | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id` references `users`

## `activities`
| column_name | data_type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `activity` | string | not null |

## `listingActivities`
| column_name | data_type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `listing_id`  | integer | not null, indexed, foreign key|
| `activity_id`  | integer | not null, indexed, foreign key|

* index on foreign key `listing_id` references `listings`
* index on foreign key `activity_id` references `activities`

## `bookings`

| column_name | data_type | details |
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

## `reviews`

| column_name | data_type | details |
| -- |:---:| --|
| `id`  | integer | not null, primary key |
| `user_id`  | integer |  not null, indexed, foreign key |
| `listing_id` | integer | not null, indexed, foreign key |
| `comment`  | text |  not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on foreign key `user_id` references `users`
* index on foreign key `listing_id` references `listings`
