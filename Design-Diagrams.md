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



## Browse & Filter Coach Posts

Functionality: swimmers browse coach recruiting posts and narrow them by division, course and grad year (User Story #2, storyboard panels 4–5).

Refactor: the filter rules and database queries were inside the `list_posts()` route (UI layer). They now live in the service layer (`backend/services/posts.py`), so the route only reads the request and renders the page.

### 5. Layered Architecture — Browse & Filter

```mermaid
flowchart TD
  subgraph UI["UI Layer — what the user sees"]
    T[posts/list.html<br/>filter dropdowns · post cards · count]
    R[routes/posts.py<br/>list_posts]
  end
  subgraph APP["Application Layer — business logic"]
    S[services/posts.py<br/>parse_post_filters · search_posts<br/>available_grad_years · count_active_filters]
  end
  subgraph DATA["Persistence Layer — storage"]
    P[Post model]
    DB[(SQLite via SQLAlchemy)]
  end
  T -- "GET /posts/?division=&course=&grad_year=" --> R
  R --> S
  S --> P
  P --> DB
  R --> T
```

### 6. Conceptual Class Diagram — Browse & Filter

```mermaid
classDiagram
  class Swimmer {
    name
  }
  class Coach {
    name
  }
  class Post {
    program name
    division
    course
    graduation year
  }
  class FilterCriteria {
    division
    course
    graduation year
  }
  Coach "1" --> "many" Post : publishes
  Swimmer "1" --> "1" FilterCriteria : chooses
  FilterCriteria "1" --> "many" Post : matches
```

### 7. Detailed Class Diagram — Browse & Filter

```mermaid
classDiagram
  class PostsRoutes {
    <<routes/posts.py>>
    +list_posts() Response
  }
  class PostService {
    <<services/posts.py>>
    +parse_post_filters(division: str, course: str, grad_year: str) dict
    +search_posts(filters: dict) list~Post~
    +available_grad_years() list~int~
    +count_active_filters(filters: dict) int
  }
  class Post {
    <<models/post.py>>
    +id: int
    +coach_id: int
    +program_name: str
    +division: str
    +course: str
    +grad_year: int
    +created_at: datetime
  }
  PostsRoutes ..> PostService : calls
  PostService ..> Post : queries
```

### 8. Sequence Diagram — Swimmer Filters Coach Posts

```mermaid
sequenceDiagram
  actor Swimmer
  participant UI as posts/list.html
  participant Route as list_posts()
  participant Service as PostService
  participant Model as Post (SQLAlchemy)
  participant DB as SQLite

  Swimmer->>UI: choose Division = NCAA D2, Grad year = 2027, click Filter
  UI->>Route: GET /posts/?division=NCAA D2&grad_year=2027
  Route->>Service: parse_post_filters(division, course, grad_year)
  Service-->>Route: filters (unknown values become "All")
  Route->>Service: search_posts(filters)
  Service->>Model: select(Post).where(...).order_by(newest)
  Model->>DB: SELECT ... FROM posts WHERE ...
  DB-->>Model: matching rows
  Model-->>Service: list of Post
  Service-->>Route: posts
  Route->>Service: available_grad_years()
  Service-->>Route: [2027, 2028, ...]
  Route->>Service: count_active_filters(filters)
  Service-->>Route: 2
  Route-->>UI: render list.html(posts, filters, count)
  UI-->>Swimmer: narrowed list + "2 filters active"
```

**Design principles applied**
- **Separation of concerns / Single Responsibility:** the route only handles HTTP (read the URL, render the page); the service owns the filter rules and queries.
- **Layered dependencies flow downward:** UI → Application → Persistence. The route no longer touches the database directly.
- **Testability:** the filter logic is now tested on its own in `tests/test_post_search.py`.
