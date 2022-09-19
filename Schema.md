# DB Schema

![Schema](https://stack-spill-project.s3.us-east-2.amazonaws.com/Stack+Spill+Project.png)

## `Users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| firstName      | string    | not null              |
| lastName       | string    | not null              |
| email          | string    | not null, unique      |
| username       | string    | not null, unique      |
| password       | string    | not null              |
| profileImage   | string    |                       |
| createdAt      | date      | not null              |
| updatedAt      | date      | not null              |

## `Questions`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| title          | string    | not null              |
| body           | string    | not null              |
| userId         | integer   | not null              |
| createdAt      | date      | not null              |
| updatedAt      | date      | not null              |
* `userId` references `Users.id`

## `Answers`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| body           | string    | not null              |
| questionId     | integer   | not null              |
| userId         | integer   | not null              |
| createdAt      | date      | not null              |
| updatedAt      | date      | not null              |
* `questionId` references `Users.id`
* `userId` references `Users.id`

## `Votes`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | not null              |
| upVote         | string    | not null              |
| downVote       | string    | not null              |
| questionId     | integer   | not null              |
| answerId       | integer   | not null              |
| createdAt      | date      | not null              |
| updatedAt      | date      | not null              |
* `userId` references `Users.id`
* `questionId` references `Questions.id`
* `answerId` references `Answers.id`