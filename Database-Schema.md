# Schema of the PostgresQL database

![Sky-BnbV3](https://user-images.githubusercontent.com/61948122/176315469-7b169862-3486-4bfa-8d53-d83113407697.png)




## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
email | email | not null, unique
hashedPassword | string.binary | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* username and email must have unique values


## Reviews
column name | data type | details
-- | -- | --
id | int | not null, primary key
userId | int | not null
locationId | int | not null
review | varchar | not null
rating | int | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null


* userId references users.id
* locationId references location.id

## Images 
column name | data type | details
-- | -- | --
id |int | not null, primary key
locationId | int | not null
url | varchar | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

* locationId references location.id

# Location 
column name | data type | details
-- | -- | --
id | int | not null, primary key
userId |int| not null
address |varchar| not null, unique
city |varchar| not null
state/hold |varchar| not null
country |varchar| not null
name |varchar| not null
price/gold |decimal| not null
createdAt | timestamp | not null
updatedAt | timestamp | not null
* userId references users.id




![Sky-BnbV2](https://user-images.githubusercontent.com/61948122/175617576-a66a10cb-8928-4fae-8f17-9a581a86853f.png)