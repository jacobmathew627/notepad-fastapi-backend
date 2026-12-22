# Notepad — Full-Stack Task Manager with AI Assistance

A full-stack task-management application built with **FastAPI, React, and SQLite**. It includes user registration and login, user-scoped task management, progress statistics, and an AI assistant for task summaries, priority suggestions, natural-language task drafts, and task-related chat.

The project demonstrates REST API development, JWT-based authentication, relational data modelling, frontend/backend integration, automated testing, and an external AI service integration.

## Features

### Task management
- Create, list, edit, complete, reopen, and delete tasks.
- Store task titles, optional descriptions, statuses, due dates, and timestamps.
- Filter tasks by overdue, today, and upcoming due dates.
- View total, completed, and pending tasks plus completion percentage.

### Authentication and user data
- Register with a unique username and email address.
- Hash passwords with Passlib and bcrypt.
- Authenticate using signed JWT bearer tokens.
- Scope task queries and task mutations to the authenticated user.

### AI assistant
- **Task summary:** generate a readable summary from the current user's tasks.
- **Priority suggestions:** provide advisory suggestions for pending tasks.
- **Natural-language task draft:** extract a draft title, description, due date, and confidence value from a text prompt. The user can review the draft before creating a task through the normal task endpoint.
- **Task chat:** respond to questions with context from the user's recent tasks.
- **Daily plan:** generate a planning response.

AI functionality is implemented in `backend/ai_assistant.py`. The current implementation calls a configurable OpenAI-compatible chat-completions endpoint when configured and has a Pollinations service fallback. AI output is generated assistance; the backend remains responsible for persisting task data.

## Architecture

```text
React + Vite frontend
        |
        | HTTP / JSON (Axios)
        | JWT bearer token
        v
FastAPI application
   |          |           |
   |          |           +----> AI assistant integration
   |          |
   |          +----------------> Authentication / JWT validation
   |
   +---------------------------> SQLAlchemy ORM
                                      |
                                    SQLite
                                  users / tasks
```

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Request / response models | Pydantic |
| Authentication | JWT, python-jose, Passlib, bcrypt |
| Database | SQLite, SQLAlchemy |
| AI integration | OpenAI-compatible API, Pollinations fallback |
| Frontend | React 19, React Router, Vite |
| HTTP client | Axios |
| Testing | pytest, HTTPX, Vitest, Testing Library, Playwright |
| Code quality | ESLint |

## Project Structure

```text
.
├── backend/
│   ├── main.py                 # FastAPI app and API routes
│   ├── models.py               # SQLAlchemy User and Task models
│   ├── schema.py               # Pydantic request / response models
│   ├── database.py             # Engine, session factory, DB dependency
│   ├── auth.py                 # JWT bearer authentication
│   ├── security.py             # Password hashing and token creation
│   ├── config.py               # Environment-based settings
│   ├── ai_assistant.py         # AI provider calls and assistant functions
│   ├── requirements.txt
│   └── test_*.py               # Backend tests
│
└── frontend/
    ├── src/
    │   ├── api/                # Axios API client
    │   ├── auth/               # JWT token storage and helpers
    │   ├── components/         # Task UI, statistics, AI assistant
    │   ├── pages/              # Login, registration, dashboard
    │   └── tests/              # Component tests
    ├── e2e/                    # Playwright end-to-end test
    ├── package.json
    └── vite.config.js
```

## Getting Started

### Prerequisites
- Python 3.10 or newer
- Node.js and npm

### 1. Clone the repository

```bash
git clone https://github.com/jacobmathew627/notepad-fastapi-backend.git
cd notepad-fastapi-backend
```

### 2. Set up the backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the backend dependencies:

```bash
pip install -r requirements.txt
```

Create a `backend/.env` file. Generate a strong JWT signing key with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Example configuration:

```env
SECRET_KEY=replace-with-your-generated-secret
ACCESS_TOKEN_EXPIRE_MINUTES=30
DATABASE_URL=sqlite:///mydatabase.db
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Start the API from the `backend` directory:

```bash
uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`. FastAPI's interactive Swagger UI is available at `http://127.0.0.1:8000/docs`.

The application creates the SQLAlchemy tables during FastAPI startup.

### 3. Set up the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
```

The frontend defaults to `http://127.0.0.1:8000` for its API base URL. To override it, create `frontend/.env`:

```env
VITE_API_URL=http://127.0.0.1:8000
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## API Overview

The registration, login, and health endpoints are public. Task and AI endpoints require a valid JWT bearer token.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Create a user account |
| POST | `/login` | Verify credentials and return an access token |

Pass the returned token in the request header:

```http
Authorization: Bearer <access_token>
```

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| POST | `/tasks/` | Create a task |
| GET | `/tasks` | List the authenticated user's tasks |
| PATCH | `/tasks/{task_id}` | Partially update a task |
| DELETE | `/tasks/{task_id}` | Delete a task |
| PATCH | `/tasks/{task_id}/complete` | Mark a task as completed |
| PATCH | `/tasks/{task_id}/reopen` | Reopen a completed task |
| GET | `/tasks/progress` | Return task progress statistics |

The task-list endpoint supports these query filters:

- `GET /tasks?overdue=true`
- `GET /tasks?today=true`
- `GET /tasks?upcoming=7`

### AI assistant

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ai/task-summary` | Summarise the user's tasks |
| GET | `/ai/priorities` | Return priority suggestions |
| POST | `/ai/task-draft` | Parse natural language into a task draft |
| POST | `/ai/chat` | Chat with recent task context |
| GET | `/ai/daily-plan` | Generate a planning response |

### Health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Return a basic health status |

For request and response schemas, use the interactive API documentation at `/docs`.

## Configuration

Backend settings are loaded from environment variables (a local `.env` file is supported).

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Secret used to sign JWTs. Set a strong, private value. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime in minutes (default: 30). |
| `DATABASE_URL` | SQLAlchemy database URL (defaults to local SQLite). |
| `CORS_ORIGINS` | Comma-separated list of allowed frontend origins. |
| `AI_API_KEY` | Optional key for the configured AI API. |
| `AI_BASE_URL` | Base URL for the OpenAI-compatible API. |
| `AI_MODEL` | Model identifier sent to the AI API. |
| `HF_API_TOKEN` | Also defined in configuration, but not read by the current AI assistant implementation. |

The frontend supports `VITE_API_URL` for its backend URL.

**Security:** Do not commit `.env` files or API keys. Replace the development JWT secret with a securely generated value before running outside a local development environment.

## Testing and Quality Checks

The repository includes:
- Backend API tests under `backend/`.
- Frontend component tests under `frontend/src/tests/` with Vitest and Testing Library.
- A Playwright end-to-end test under `frontend/e2e/`.

The frontend package defines these scripts:

```bash
npm run lint
npm run build
```

The backend test files use pytest, HTTPX, and pytest-asyncio. Install those test packages in your backend virtual environment before running the test suite:

```bash
pip install pytest pytest-asyncio httpx
pytest
```

## Engineering Notes

- Task state is persisted by the backend; AI-generated text is not automatically treated as task data.
- Task operations are filtered by the authenticated user's ID.
- Passwords are hashed before being stored.
- The task-draft workflow returns a draft; the user reviews it and submits it through the task creation endpoint.
- The SQLite database is the default development database. The configuration accepts a SQLAlchemy database URL for another supported database.

## Author

**Jacob Mathew**

- [GitHub](https://github.com/jacobmathew627)
- [LinkedIn](https://www.linkedin.com/in/jacobmathew627/)
