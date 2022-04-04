# Users
|     Column     |     Type    |      Restriction     | PK or FK |
|:--------------:|:-----------:|:--------------------:|:--------:|
| id             | int         | not nullable         | PK       |
| first_name     | string(25)  | not nullable         |          |
| last_name      | string(25)  | not nullable         |          |
| username       | string(30)  | not nullable, unique |          |
| profile_image  | string      |                      |          |
| bio            | text        |                      |          |
| email          | string(255) | not nullable, unique |          |
| hashedpassword | string(50)  | not nullable         |          |
| createdAt      | timestamp   |                      |          |
| updatedAt      | timestamp   |                      |          |

# Posts
| Column    | Type          | Restriction  | PK or FK |
|-----------|---------------|--------------|----------|
| id        | int           | not nullable | PK       |
| user_id   | int           | not nullable | FK       |
| caption   | text          |              |          |
| image     | array(string) | not nullable |          |
| createdAt | timestamp     |              |          |
| updatedAt | timestamp     |              |          |

# Comments
| Column    | Type      | Restriction  | PK or FK |
|-----------|-----------|--------------|----------|
| id        | int       | not nullable | PK       |
| post_id   | int       | not nullable | FK       |
| user_id   | int       | not nullable | FK       |
| content   | text      | not nullable |          |
| createdAt | timestamp |              |          |
| updatedAt | timestamp |              |          |

# Likes
| Column    | Type      | Restriction  | PK or FK |
|-----------|-----------|--------------|----------|
| id        | int       | not nullable | PK       |
| user_id   | int       | not nullable | FK       |
| post_id   | int       | not nullable | FK       |
| createdAt | timestamp |              |          |
| updatedAt | timestamp |              |          |