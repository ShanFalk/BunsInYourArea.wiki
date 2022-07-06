
![drawSQL-export-2022-07-06_12_43](https://user-images.githubusercontent.com/99137811/177601556-4b56f31b-8f2f-401e-b26e-68b6404bf0c4.png)

## Users
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| firstName  | STRING  | not null, unique, min length 2, max length 30  |
| lastName  | STRING  | not null, unique, min length 2, max length 30  |
| userName  | STRING  | not null, unique, min length 3, max length 30  |
| email  | STRING  | not null, unique, min length 3, max length 255  |
| hashedPassword  | STRING.BINARY  | not null  |
| imgUrl | TEXT | |
| city | STRING | not null, min length 2, max length 30 |
| state | STRING | not null, min length 2, max length 30 |
| biography | TEXT | |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |


## Brews
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| title  | STRING  | not null, min length 3, max length 255  |
| description | TEXT | |
| pdfUrl | TEXT | not null |
| price | FLOAT | not null, min 0.01, max 9.99 |
| forSale | BOOLEAN | default true |
| userId | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

* `userId` references `Users`

## Reviews
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| rating | INT | not null, min 0, max 5 |
| content | TEXT | not null |
| userId | INT | not null, foreign key |
| brewId | INT | not null, foreign key |
| createdAt  | DATE  | not null  |
| updatedAt  | DATE  | not null  |

## Purchases
|  Column Name  | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | INT  | not null, primary key  |
| userId | INT | not null, foreign key |
| brewId | INT | not null, foreign key |
| createdAt  | DATE  | not null  |







