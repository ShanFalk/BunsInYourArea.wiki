
![drawSQL-export-2022-07-07_16_00](https://user-images.githubusercontent.com/99137811/177861610-4415d1bb-6e00-4b5a-a0ac-fe18ef38e560.png)



## Users
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| firstName  | STRING  | not null, min length 2, max length 30  |
| lastName  | STRING  | not null, min length 2, max length 30  |
| userName  | STRING  | not null, unique, min length 3, max length 30  |
| email  | STRING  | not null, unique, min length 3, max length 255  |
| hashedPassword  | STRING.BINARY  | not null  |
| imgUrl | TEXT | |
| city | STRING | not null, min length 2, max length 30 |
| state | STRING | not null, min length 2, max length 30 |
| biography | TEXT | |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |


## Bunnies
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| user_id | INT | not null, foreign key |
| name  | STRING  | not null, min length 2, max length 255  |
| age | NUMERIC | not null, precision (4), scale(2), max 25.00 |
| gender  | STRING  | not null, max length 6 |
| color  | STRING  | not null, max length 30 |
| biography | TEXT | |
| imgUrl | TEXT | not null |
| isAdoptable | BOOLEAN | default false |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `user_id` references `Users`

## Reviews
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| reviewer_id | INT | not null, foreign key |
| reviewee_id | INT | not null, foreign key |
| rating | INT | not null, min 0, max 5 |
| content | TEXT | not null |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `reviewer_id` references `Users`
* `reviewee_id` references `Users`

## Likes
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| user_id | INT | not null, foreign key |
| bunny_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `user_id` references `Users`
* `bunny_id` references `Bunnies`







