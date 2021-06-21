# Database Schema

***
## `users`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| username   | string    | not null, unique |
| email      | string    | not null, indexed, unique |
| hashedPassword | string | not null | 
| createdAt | datetime  | not null | 
| updatedAt | datetime  | not null | 


* index on `email, unique: true`

## `Albums`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| name       | string    | not null | 
| userId     | integer    | not null, fk |
| createdAt | datetime  | not null | 
| updatedAt | datetime  | not null | 

* `userId` references `Users` table

## `Song`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| albumId     | integer   | not null, fk |
| userId     | integer   | not null, fk | 
| createdAt | datetime  | not null | 
| updatedAt | datetime  | not null | 

* `albumId` references `Albums` table
* `userId` references `Users` table

## `Comment`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| content    | text      | not null |
| songId     | integer   | not null, fk |
| userId     | integer   | not null, fk | 
| createdAt | datetime  | not null | 
| updatedAt | datetime  | not null |

* `userId` references `Users` table
* `songId` references `Songs` table

![](https://github.com/Dedotsero/react_solo_project/main/images/database_schema.jpg)
Screenshot 2021-06-21 135430.jpg