![Data-model](https://cdn.discordapp.com/attachments/868646887102775326/915517816264876042/unknown.png?width=1083&height=670)

## `Users`
| Users | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, PK |
| userName| varchar(50) | not null, unique |
| email | varchar(255) | not null, unique |
| hashedPassword | binary string | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* User has many notes
* User has many notebooks

## `Notebooks`
| Notebook | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, PK |
| userId | integer | not null, foreign key |
| title | varchar(255) | not null, unique |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* notebooks belongs to a user
* notebook has many notes


## `Notes`
| Notes | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, PK |
| userId | integer | not null, foreign key |
| notebookId | integer | not null, foreign key |
| title | varchar(255) | not null |
| content | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `notebookId` references `notebooks` table
* notes belong to a user
* notes belong to a notebook