## 1. Layered Architecture

```mermaid
flowchart TD
  subgraph UI["UI Layer — what the user sees"]
    R[posts.py routes<br/>list · view · new · edit · delete]
    T[Templates<br/>form.html · list.html · detail.html]
  end
  subgraph APP["Application Layer — business logic"]
    S[PostService<br/>create_post · update_post · delete_post]
    V[validation.py<br/>validate_post]
  end
  subgraph DATA["Persistence Layer — storage"]
    P[Post model]
    U[User model]
    DB[(SQLite via SQLAlchemy)]
  end
  R --> T
  R --> S
  S --> V
  S --> P
  S --> U
  P --> DB
  U --> DB
```

## 2. Conceptual Class Diagram

```mermaid
classDiagram
  class User {
    name
    email
    role (coach or swimmer)
  }
  class Post {
    program name
    division
    recruiting events
    target times
    graduation year
    message
  }
  User "1" --> "many" Post : creates
```

## 3. Detailed Class Diagram

```mermaid
classDiagram
  class User {
    +int id
    +str name
    +str email
    -str password_hash
    +str role
    +set_password(password)
    +check_password(password) bool
    +is_coach() bool
  }
  class Post {
    +int id
    +int coach_id
    +str program_name
    +str division
    +list recruiting_events
    +dict target_times
    +str course
    +int grad_year
    +str message
    +event_rows() list
    +is_owned_by(user) bool
  }
  class PostService {
    +create_post(coach_id, form) tuple
    +update_post(post, form) dict
    +delete_post(post) void
  }
  class Validation {
    +validate_post(form) tuple
  }
  User "1" --> "0..*" Post : owns
  PostService ..> Post : creates and updates
  PostService ..> Validation : uses
```

## 4. Sequence Diagram — Coach Publishes a Post

```mermaid
sequenceDiagram
  actor Coach
  participant Form as form.html (UI)
  participant Route as new_post (UI)
  participant Service as PostService (Logic)
  participant Valid as validate_post (Logic)
  participant Model as Post (Data)
  participant DB as SQLite
  Coach->>Form: fills in program, events, times
  Form->>Route: POST /posts/new
  Route->>Service: create_post(coach_id, form)
  Service->>Valid: validate_post(form)
  Valid-->>Service: (data, errors)
  alt invalid
    Service-->>Route: (None, errors)
    Route-->>Form: re-render with errors (400)
  else valid
    Service->>Model: Post(coach_id, ...)
    Service->>DB: add + commit
    DB-->>Service: saved
    Service-->>Route: (post, {})
    Route-->>Coach: redirect to post page
  end
```