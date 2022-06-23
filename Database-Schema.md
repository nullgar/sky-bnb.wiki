# Schema of the PostgresQL database

## Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string(100) | not null, unique
email | email | not null, unique
hashedPassword | string.binary | not null
isOwner | boolean | not null
createdAt | datetime | not null
updatedAt | datetime | not null
* username and email must have unique values