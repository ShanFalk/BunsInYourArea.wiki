
![drawSQL-export-2022-08-11_10_16](https://user-images.githubusercontent.com/99137811/184154750-6312c8ca-2256-412b-88be-72d3d7027910.png)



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
| city | STRING | not null, min length 2, max length 50 |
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
| age | FLOAT | not null, max 25.00 |
| sex  | STRING  | not null, max length 6 |
| breed  | STRING  | not null, max length 30 |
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

## Conversations
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| creator_id | INT | not null, foreign key |
| participant_id | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `creator_id` references `Users`
* `participant_id` references `Users`

## Messages
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| conversation_id | INT | not null, foreign key |
| sender_id | INT | not null, foreign key |
| content | TEXT | not null| max length 1,000 |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `conversation_id` references `Conversations`
* `sender_id` references `Users`







