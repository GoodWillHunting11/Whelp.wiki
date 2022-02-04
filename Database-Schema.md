# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string       | not null, unique  | 
| username      | string(50)    | not null, unique  |
| zipcode       | integer       | not null | 
| hashedPassword | string       | not null  |
| role | string       | not null, default="member"  |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |


# Businesses
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(255)        | not null | 
| address      | string(255)    | not null |
| city | string(25)       | not null  |
| state | string(2)       | not null |
| zip | string(15)       | not null |
| phone | string(15)       | not null |
| website | string(255)       | not null |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |


# Reviews
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| rating         | integer        | not null | 
| review      | string    | not null |
| user_id | integer       | not null, foreign key  |
| business_id | integer       | not null, foreign key |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table
* `business_id` references `businessess` table

# Photos
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| url         | string        | not null | 
| user_id | integer       | not null, foreign key  |
| business_id | integer       | not null, foreign key |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table
* `business_id` references `businessess` table

# Maps
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| long         | float       | not null | 
| lat      | float    | not null  |
| business_id | integer       | not null, foreign key  |

* `business_id` references `businessess` table

# Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(50)       | not null, unique | 


# Businesses_Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| business_id            | integer       | not null, foreign key  | 
| category_id            | integer       | not null, foreign key  | 

* `business_id` references `businessess` table
* `category_id` references `categories` table