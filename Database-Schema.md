![Ice Bear List (1)](https://user-images.githubusercontent.com/96046451/177422280-fe8226d3-2119-4d2b-8f74-8ac59e54664e.png)

### `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |

### `Folders`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null, unique |
| userId | integer | not null, fk |

* `userId` references `users` table

### `Activities`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| folderId | integer | not null, fk |
| title | string | not null, unique |
| content | text | not null |
| date | date | not null |
| complete | boolean | not null |

* `folderId` references `folders` table
