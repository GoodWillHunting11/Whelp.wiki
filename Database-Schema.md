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
| name         | string        | not null | 
| address      | string(50)    | not null |
| city | string       | not null  |
| state | string       | not null |
| zip | string       | not null |
| phone | string       | not null |
| website | string       | not null |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |


# Reviews
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| rating         | integer        | not null | 
| review      | string    | not null |
| userId | integer       | not null, foreign key  |
| businessId | integer       | not null, foreign key |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `userId` references `users` table
* `businessId` references `businessess` table

# Maps
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| long         | float       | not null | 
| lat      | float    | not null  |
| businessId | integer       | not null, foreign key  |

* `businessId` references `businessess` table

# Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(50)       | not null, unique | 


# Businesses_Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| businessId            | integer       | not null, foreign key  | 
| categoryId            | integer       | not null, foreign key  | 

* `businessId` references `businessess` table
* `categoryId` references `categories` table