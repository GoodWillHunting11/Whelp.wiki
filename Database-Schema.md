# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string       | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| role | string       | not null, default="member"  |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

#### A User has many reviews.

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

#### A business has many reviews.
#### A business has a map.
#### A business has many categories.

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

#### A review belongs to a business.

# Maps
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| long         | float       | not null | 
| lat      | float    | not null  |
| businessId | integer       | not null, foreign key  |

#### A map belongs to a business.

# Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(50)       | not null, unique | 

#### A category has many businesses.

# Catjoins
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| businessId            | integer       | not null, foreign key  | 
| categoryId            | integer       | not null, foreign key  | 