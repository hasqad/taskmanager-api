# Task Manager API

A REST API built with FastAPI and PostgreSQL. Supports full task CRUD with JWT authentication.

**Live demo:** `https://your-app.up.railway.app`

---

## Tech stack

- **FastAPI** — Python web framework
- **PostgreSQL** — relational database via SQLAlchemy ORM
- **JWT** — stateless authentication with python-jose and bcrypt
- **Railway** — cloud deployment

---

## Endpoints

### Auth
| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/register` | Create a new user |
| POST | `/auth/login` | Get a JWT token |
| GET | `/auth/me` | Get current user info |

### Tasks (requires JWT)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/tasks/` | Create a task |
| GET | `/tasks/` | List your tasks (filter by `completed`, `priority`) |
| GET | `/tasks/{id}` | Get a single task |
| PATCH | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |

### Health
| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | API status |
| GET | `/health` | Health check (used by Railway) |

---

## Local development

**Prerequisites:** Python 3.12, PostgreSQL running locally

```bash
# Clone and enter project
git clone https://github.com/hasqad/taskmanager-api.git
cd taskmanager-api

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your local database credentials

# Start the server
uvicorn main:app --reload
```

API docs available at `http://localhost:8000/docs`

---

## Deploy to Railway

1. Push the project to GitHub
2. Go to [railway.app](https://railway.app) and create a new project
3. Click **Deploy from GitHub repo** and select this repo
4. Add a **PostgreSQL** plugin to the project (Railway does this in one click)
5. Set these environment variables in Railway dashboard:
   - `DATABASE_URL` — Railway fills this automatically from the Postgres plugin
   - `SECRET_KEY` — a long random string (e.g. run `openssl rand -hex 32`)
6. Railway deploys automatically on every push to main

---

## Example usage

```bash
# Register a user
curl -X POST https://your-app.up.railway.app/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "username": "hassan", "password": "secret123"}'

# Login and get token
curl -X POST https://your-app.up.railway.app/auth/login \
  -F "username=hassan" -F "password=secret123"

# Create a task (replace TOKEN with your JWT)
curl -X POST https://your-app.up.railway.app/tasks/ \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Deploy this API", "priority": "high"}'

# List tasks
curl https://your-app.up.railway.app/tasks/ \
  -H "Authorization: Bearer TOKEN"

# Filter by priority
curl "https://your-app.up.railway.app/tasks/?priority=high" \
  -H "Authorization: Bearer TOKEN"
```
