# Entity-Relationship Diagram (ERD)

> Simplified conceptual ERD highlighting the tables supporting user registration, posts, likes, and reports. Adjust column names to match your original repo schema exactly before publishing.

```mermaid
erDiagram
    USERS ||--o{ POSTS : creates
    USERS ||--o{ LIKES : submits
    POSTS ||--o{ LIKES : receives
    USERS ||--o{ REPORTS : files
    POSTS ||--o{ REPORTS : targets

    USERS {
        int id PK
        string username UK
        string email UK
        string password_hash
        datetime created_at
    }

    POSTS {
        int id PK
        int author_id FK
        string title
        text content
        int like_count
        datetime created_at
    }

    LIKES {
        int id PK
        int user_id FK
        int post_id FK
        datetime created_at
    }

    REPORTS {
        int id PK
        int reporter_id FK
        int post_id FK
        string reason
        string status
        datetime created_at
    }
```

## Key Database Constraints

- `LIKES`: Unique composite constraint on `(user_id, post_id)` prevents double-liking under concurrent requests.
- `REPORTS`: Foreign keys to `USERS` and `POSTS`, plus enum/check validation for `reason` and `status`.
- `USERS`: Unique indexes on `username` and `email` backing registration validation.
