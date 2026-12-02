# Backend with FastAPI

My backend development learning journey: from a simple in-memory CRUD API to a database-backed REST API with authentication, migrations, tests, Docker and CI.

The final project is a small social-media-style API where users can register, log in, create posts and vote on them.

## Contents

- [Tech Stack](#tech-stack)
- [Learning Path](#learning-path)
- [What I Learned](#what-i-learned)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Running Tests](#running-tests)

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Framework | FastAPI, Uvicorn |
| Database | PostgreSQL |
| DB access | psycopg2 (raw SQL), SQLAlchemy (ORM) |
| Migrations | Alembic |
| Validation and config | Pydantic, pydantic-settings |
| Authentication | OAuth2 password flow, JWT (python-jose), bcrypt (passlib) |
| Testing | pytest, FastAPI TestClient |
| DevOps | Docker, Docker Compose, GitHub Actions |

## Learning Path

| Stage | Where | Focus |
|---|---|---|
| 1. In-memory CRUD | `apps/main.py` | Routes, request bodies, status codes, errors |
| 2. Raw SQL | `apps/databaseConnect.py` | Connecting to PostgreSQL with psycopg2 |
| 3. Full application | `apps/Connection_Through_ORM/` | ORM, routers, authentication, relationships |

## What I Learned

### 1. FastAPI basics
- Path operations: `GET`, `POST`, `PUT`, `DELETE`
- Route order matters: the first matching path wins
- Path parameters with type validation (`/posts/{id}`)
- Status codes (`201`, `204`, `401`, `403`, `404`, `409`) and `HTTPException`
- Interactive API docs generated automatically at `/docs`

### 2. Data validation with Pydantic
- Request and response schemas, kept separate from database models
- Schema inheritance (`PostBase` → `PostCreate`, `Post`)
- Default and optional fields, email validation with `EmailStr`
- Filtering output with `response_model`, so password hashes are never returned

### 3. PostgreSQL with raw SQL
- `SELECT`, `INSERT`, `UPDATE`, `DELETE` with `RETURNING`
- Parameterized queries to prevent SQL injection
- Committing transactions, and retrying a failed connection

### 4. SQLAlchemy ORM
- Defining tables as Python classes
- One session per request using a dependency (`get_db`)
- Foreign keys with `ON DELETE CASCADE`
- Relationships (each post includes its owner)
- A composite primary key for votes (one vote per user per post)
- `LEFT OUTER JOIN`, `GROUP BY` and `COUNT` to return vote totals

### 5. API design
- Splitting routes with `APIRouter`, prefixes and tags
- Dependency injection with `Depends`
- Query parameters for pagination (`limit`, `skip`) and title search (`search`)
- CORS middleware

### 6. Authentication and authorization
- Hashing passwords with bcrypt
- Issuing and verifying JWT access tokens with an expiry time
- Protecting routes with `OAuth2PasswordBearer`
- Ownership checks: only the author can update or delete a post

### 7. Configuration
- Reading settings from environment variables and a `.env` file
- Keeping `.env` out of version control

### 8. Database migrations with Alembic
- Writing revisions by hand and with autogenerate
- Adding tables, columns and foreign keys
- `upgrade` and `downgrade` functions

### 9. Testing with pytest
- Fixtures and `conftest.py`
- Parametrized tests and testing for exceptions
- A separate test database, swapped in with `dependency_overrides`
- Testing authorized and unauthorized requests

### 10. Docker and CI
- Writing a Dockerfile
- Defining API and database services in Docker Compose
- A GitHub Actions workflow that runs tests against a PostgreSQL service on every push and pull request
- Storing credentials as GitHub secrets

## Project Structure

```
.
├── apps/
│   ├── main.py                  # Stage 1: in-memory CRUD
│   ├── databaseConnect.py       # Stage 2: raw SQL
│   └── Connection_Through_ORM/  # Stage 3: full application
│       ├── main.py              # App entry point and CORS
│       ├── config.py            # Environment settings
│       ├── database.py          # Engine and session
│       ├── models.py            # SQLAlchemy models
│       ├── schemas.py           # Pydantic schemas
│       ├── oauth2.py            # JWT handling
│       ├── utils.py             # Password hashing
│       ├── calculations.py      # pytest practice code
│       └── routes/              # auth, posts, users, vote
├── Tests/                       # pytest test suite
├── alembic/                     # Migration scripts
├── .github/workflows/           # CI pipeline
├── dockerfile
├── docker-compose.yml
└── requirements.txt
```

## API Endpoints

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/` | Welcome message | No |
| POST | `/users/` | Register a user | No |
| GET | `/users/{id}` | Get a user | No |
| POST | `/login` | Log in and get a token | No |
| GET | `/posts/` | List posts with vote counts | Yes |
| POST | `/posts/` | Create a post | Yes |
| GET | `/posts/{id}` | Get one post | Yes |
| PUT | `/posts/{id}` | Update your post | Yes |
| DELETE | `/posts/{id}` | Delete your post | Yes |
| POST | `/vote/` | Add (`dir: 1`) or remove (`dir: 0`) a vote | Yes |

## Getting Started

### Prerequisites
- Python 3.13 or later
- PostgreSQL

### 1. Clone and install

```bash
git clone https://github.com/a4-adityaa/Backend-with-FastAPI.git
cd Backend-with-FastAPI
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
DATABASE_HOSTNAME=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password
DATABASE_NAME=FastAPI
SECRET_KEY=your_long_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Then create the `FastAPI` database in PostgreSQL.

### 3. Run migrations

`alembic.ini` is not committed, so create it in the project root:

```ini
[alembic]
script_location = alembic
prepend_sys_path = .

[loggers]
keys = root

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARNING
handlers = console

[handler_console]
class = StreamHandler
args = (sys.stderr,)
formatter = generic

[formatter_generic]
format = %(levelname)s [%(name)s] %(message)s
```

```bash
alembic upgrade head
```

> **Note:** on a fresh database, first remove the `op.drop_table('products')` and `op.drop_table('posts')` lines from `alembic/versions/97b46df628f6_auto_generating_vote_tables.py`. Those tables only existed in my local database.

### 4. Start the server

```bash
uvicorn apps.Connection_Through_ORM.main:app --reload
```

Open http://127.0.0.1:8000/docs to try the API.

## Running Tests

Create a second database named `FastAPI_test`, then run:

```bash
pytest -v
```

The tests drop and recreate all tables, so never point them at a database with real data.

## Author

**Aditya Kushwaha**, AI Engineer · [GitHub](https://github.com/a4-adityaa)
