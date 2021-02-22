# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| username | varchar | Not Null, Unique, 20 chars or less |
| displayname | varchar | Not Null, 30 chars or less |
| email | varchar | Not Null, Unique, 50 chars or less |
| hashed_password | string.binary | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`
* Sequelize `hasMany` `Bookings` association.
* Sequelize `hasMany` `Spots` association.
* Sequelize `hasMany` `Reviews` association.
* Sequelize `belongsTo` `Admins` association.

***

## Admins

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userid | integer | Foreign Key, Not Null |
| spotid | integer | Foreign Key, Not Null |
| fiveRating | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userid` references `Users` table.
* Sequelize `hasMany` `Spots` association
* Sequelize `belongsTo` `Users` association

***

## Spots

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| head | varchar | Not Null, 60 chars or less |
| body | text | Not Null |
| units | integer | Not Null |
| URL | text | Not Null |
| tracker | point | Not Null |
| firstAddress | varchar | Not Null, 80 chars or less |
| secondAddress | varchar | Not Null, 80 chars or less |
| city | varchar | Not Null, 20 chars or less |
| state | varchar | Not Null, 20 chars or less |
| country | varchar | Not Null, 30 chars or less |
| zip | integer | Not Null |
| dailyCost | numeric | Not Null |
| type | integer | Not Null |
| altSite | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Reviews` association.
* Sequelize `belongsTo` `Users` association. 
* Sequelize `hasMany` `Bookings` association.  

***

## Bookings

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userid | integer | Foreign Key, Not Null |
| spotid | integer | Foreign Key, Not Null |
| startDate | date | Not Null |
| endDate | date | Not Null |
| tenRating | integer | Not Null |
| cost | numeric | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `belongsTo` `Users` association.
* Sequelize `belongsTo` `Spots` association.

***

## Reviews

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userid | integer | Foreign Key, Not Null |
| spotid | integer | Foreign Key, Not Null |
| header | varchar | Not Null, 60 chars or less |
| body | text | Not Null |
| threeRating | integer | Not Null |
| publicVote | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `belongsTo` `Users` association.
* Sequelize `belongsTo` `Spots` association.

***

## Visual Aid
![](https://i.postimg.cc/sgmwc0WB/snowschemfinal2.png)
![](https://i.postimg.cc/sgmwc0WB/snowschemfinal2.png)