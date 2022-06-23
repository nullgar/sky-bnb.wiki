# Schema of the PostgresQL database

![Sky-Bnb](https://user-images.githubusercontent.com/61948122/175429221-ab1c8237-cb30-4261-b615-756cef349520.png)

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


## Owner
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
email | email | not null, unique
hashedPassword | string.binary | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* username and email must have unique values

## Reservation
column name | data type | details
-- | -- | --
id | int | not null, primary key
locationId | int | not null
userId | int | not null
startDate | datetime | not null
endDate | datetime | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null


* userId references users.id
* locationId references location.id

* Images 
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
ownerId |int| not null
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
* ownerId references owner.id
