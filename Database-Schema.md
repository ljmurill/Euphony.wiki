## Users 
| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| email | string | not null, unique |
| hashPassword| string | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Albums 
| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer  | not null, foreign key references Users |
| title | string(150) | not null |
| imageUrl | string | nullable|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Songs
| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer  | not null, foreign key references Users |
| albumId | integer  | nullable, foreign key references Albums |
| title | string(150) | not null |
| url | string | not null|
| imageUrl | string | nullable|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


![Image](https://user-images.githubusercontent.com/72574258/152619361-775088ad-5fe7-4bc7-9d65-592aac1664fb.png)