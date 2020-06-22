# Postgres Database Schema
## `conurbations`
**column name** | **data type** | **details** 
:-|:-:|:-
`id` | integer| not null, primary key
`name` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `name, unique: true`
## `confidants`
**column name** | **data type** | **details**
:-|:-:|:-
`id` | integer| not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`location_id` | integer | not null, indexed, foreign key
`is_host` | boolean | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `location_id`
* `location_id` references `conurbations`
## `confabs`
**column name** | **data type** | **details**
:-|:-:|:-
`id` | integer| not null, primary key
`host_id` | integer | not null, indexed, foreign key
`description` | text | not null
`max_capacity` | integer | not null
`start_time` | datetime | not null, indexed
`end_time` | datetime | not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `[:host_id, :start_time], unique: true`
* index on `start_time`
* index on `end_time`
* `host_id` references `confidants`
## `conflations`
**column name** | **data type** | **details**
:-|:-:|:-
`id` | integer| not null, primary key
`attendee_id` | integer | not null, indexed, foreign key
`confab_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
* index on `[:confab_id, :attendee_id], unique: true`
* `attendee_id` references `confidants`
* `confab_id` references `confabs`

