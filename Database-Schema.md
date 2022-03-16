# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| username      | string(50)    | not null, unique  |
| email         | string        | not null, unique  | 
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Listings (Rentals)
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| userId        | integer       | not null, foreign key  |
| address       | varchar       | not null  |
| city          | varchar       | not null  |
| state         | varchar       | not null  |
| country       | varchar       | not null  |
| lat           | decimal       | not null  |
| lng           | decimal       | not null  |
| name          | varchar       | not null  |
| description   | text          | not null  |
| price         | decimal       | not null  |
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `userId` references `Users` table

# BONUS: Images
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| listingId      | integer       | not null, foreign key  | 
| url           | varchar       | not null  | 
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `listingId` references `Listings` table

# BONUS: Amenities
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| listingId     | integer       | not null, foreign key  |
| pets allowed  | boolean       | default false  |
| water         | boolean       | default false  |
| electricity   | boolean       | default false  |
| kitchen       | boolean       | default false  |
| shower        | boolean       | default false  |
| toilet        | boolean       | default false  |

* `listingId` references `Listings` table
