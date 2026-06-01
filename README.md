# Interactive Story Generator

A full-stack AI-powered storytelling platform that generates branching choose-your-own-adventure stories from user-provided themes.

## Features

* AI-generated interactive stories
* Branching narrative paths
* Multiple endings (winning and losing)
* Asynchronous story generation
* Job status tracking
* Session-based user management
* RESTful API architecture
* Story persistence using SQLAlchemy ORM

## Tech Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* Pydantic
* LangChain
* LLM Integration

### Frontend

* React
* Vite
* Axios

### Database

* SQLite

## Architecture

React Frontend
      │
      ▼
 FastAPI Backend
      │
      ├── Story APIs
      ├── Job APIs
      ├── Background Tasks
      └── LangChain
              │
              ▼
            LLM
              │
              ▼
        SQLAlchemy ORM
              │
              ▼
          Database

## Project Structure

StoryGenerator/
├── backend/
│   ├── core/
│   ├── db/
│   ├── models/
│   ├── routers/
│   ├── schemas/
│   └── main.py
│
└── frontend/
    ├── src/
    └── public/

## Running Locally

### Backend

```bash
cd backend
uv sync
uv run uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Future Improvements

* JWT Authentication
* PostgreSQL
* WebSocket-based job updates
* Story sharing
* User accounts
* Story history

---
