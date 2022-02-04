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
| title | string | not null |
| imageUrl | string | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Songs
| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer  | not null, foreign key references Users |
| albumId | integer  | not null, foreign key references Albums |
| title | string | not null |
| url | string | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Comments 
| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer  | not null, foreign key references Users |
| songId | integer  | not null, foreign key references Songs |
| body | text | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

`<iframe width="560" height="315" src='https://dbdiagram.io/embed/61fd940585022f4ee53fbcc6'> </iframe>`