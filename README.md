# Notepad – AI-Powered Notes Application

A full-stack note-taking application built with **FastAPI and React**, featuring database-backed note management and AI assistant integration.

The project explores backend API development, frontend-backend integration, database persistence, and the integration of AI capabilities into a web application.

## Features

- **REST API:** Backend services developed using FastAPI.
- **Note Management:** Application functionality for managing notes.
- **Database Integration:** SQLAlchemy-based database operations.
- **AI Assistant:** Integration of AI-powered assistance into the application.
- **Frontend:** React-based user interface built with Vite.
- **API Integration:** Communication between the frontend and backend through HTTP APIs.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, JavaScript, Vite |
| Database / ORM | SQLite, SQLAlchemy |
| API | REST, JSON |
| Development | Git, npm, Python virtual environments |

## Architecture

The application follows a frontend-backend architecture:

```text
        React Frontend
              |
          HTTP / JSON
              |
        FastAPI Backend
              |
       Application Logic
              |
         SQLAlchemy
              |
           SQLite
              
       AI Assistant Integration
```

## Project Structure

```text
notepad-fastapi-backend/
│
├── backend/
│   ├── application modules
│   ├── API routes
│   └── database integration
│
├── frontend/
│   ├── React application
│   ├── components
│   └── UI functionality
│
└── README.md
```

*Note: Update this structure to match the actual repository directories.*

## Getting Started

### Prerequisites

- Python
- Node.js and npm
- Git

### Clone the Repository

```bash
git clone https://github.com/jacobmathew627/notepad-fastapi-backend.git

cd notepad-fastapi-backend
```

### Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI application using the actual application entry point:

```bash
uvicorn main:app --reload
```

### Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

*Adjust the commands above if your actual project uses different entry points or directory names.*

## API Documentation

FastAPI provides interactive API documentation through:

```text
http://127.0.0.1:8000/docs
```

The available endpoints can be explored through the Swagger UI when the backend is running.

## Engineering Focus

This project provides practical experience with:

- REST API development using FastAPI.
- Database integration using SQLAlchemy.
- Frontend-backend communication.
- Structuring Python backend applications.
- Integrating AI functionality into web applications.
- Managing application configuration and dependencies.

## Future Improvements

- Expand automated unit and integration testing.
- Improve API validation and error handling.
- Add comprehensive API documentation.
- Strengthen authentication and authorisation where required.
- Add containerised development and deployment.
- Improve database migration and schema management.

## Author

**Jacob Mathew**

- GitHub: https://github.com/jacobmathew627
- LinkedIn: https://www.linkedin.com/in/jacobmathew627/
