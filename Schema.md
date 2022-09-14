# DB Schema

![Schema](https://stack-spill-project.s3.us-east-2.amazonaws.com/Stack+Spill+Project.png)

## `Users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| first_name     | string(50)| not null              |
| last_name      | string(50)| not null              |
| email          | string    | not null, unique      |
| username       | string(30)| not null, unique      |
| password       | string    | not null              |
| bio            | string    |                       |
| session token  | string    | not null              |
| profile_image  | string    |                       |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |