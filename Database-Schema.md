## Users
| Column Name   | Data Type |    Details          |
|---------------|-----------|---------------------|
|       id      | Integer   | PK, Not Null        |
|      email    | String    | Not Null, Unique    |
|   username    | String    | Not Null, Unique    |
| hashedPassword| String    | Not Null            |
| firstName     | String    | Not Null            |
| lastName      | String    | Not Null            |


***

## Images
| column name 	| data type 	| details      	|
|-------------	|-----------	|--------------	|
| id          	| integer    	| PK, NOT NULL 	|
| userId      	| integer   	| FK, NOT NULL  |
| albumId     	| integer     	| FK, NOT NULL  |
| imageUrl     	| string    	| NOT NULL 	|
| caption     	| string     	| NOT NULL     	|
| location      | string        | NOT NULL      |
- userId references Users table
- albumId references Albums table

***
### Saved
| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | integer      | PK, Not Null |
| userId      | integer      | FK, NOT NULL |
| imageId     | integer      | FK, NOT NULL |
- userId references Users table
- imageId references Images table

***
### Albums
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| userId      | integer   | FK, NOT NULL |
| title       | string    | NOT NULL     |
- userId references Users table

***
### Comments
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| userId      | integer   | FK, NOT NULL |
| imageId     | integer   | FK, NOT NULL |
| comment     | text      | NOT NULL     |
- userId references Users table
- imageId references Images table