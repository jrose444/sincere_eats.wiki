USER

| Column Name     | Date Type | Details                   |
|-----------------|-----------|---------------------------|
| Id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

POSTS


| Column Name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| author_id   | integer   | not null                  |
| body        | string    | not null                  |

- Author_id references user

Comments


| Column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| post_id     | integer   | not null              |
| author_id   | integer   | not null              |
| body        | string    | not null              |
|             |           |                       |

- author_id references the comment's author
- post_id reference the post the comment is nested under

| Column Name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| comment_id     | integer   | not null              |
| liker_id       | integer   | not null              |

- comment_id refers to the comment being liked
- liker_id refers to the person liking the comment

