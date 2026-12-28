# FastAPI Blog Application

A full-stack blog application built with **FastAPI**, **JavaScript**, and **SQLite**. The project provides a REST API for managing users and blog posts, alongside a server-rendered web interface.

## Features

- **Blog Posts**
  - Create new posts.
  - View all posts.
  - View individual posts.
  - Update existing posts.
  - Delete posts.
  - View posts by individual users.

- **User Management**
  - Create users.
  - Retrieve user information.
  - Associate blog posts with their authors.
  - Check for duplicate usernames and email addresses.

- **Frontend**
  - HTML templates rendered with Jinja2.
  - JavaScript for asynchronous API requests.
  - Bootstrap for responsive styling and UI components.
  - Interactive modals for editing and deleting posts.

- **Database**
  - SQLite for persistent storage.
  - SQLAlchemy ORM.
  - Asynchronous database operations using `aiosqlite`.
  - Automatic database table creation during application startup.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API and web application |
| SQLAlchemy | Database ORM |
| SQLite | Database |
| aiosqlite | Asynchronous SQLite driver |
| JavaScript | Frontend interactions |
| Jinja2 | HTML templating |
| Bootstrap | Frontend styling |

## Project Structure

```text
FastApi-Project/
│
├── routers/
│   ├── posts.py
│   └── users.py
│
├── static/
│   ├── css/
│   ├── js/
│   └── ...
│
├── templates/
│   ├── layout.html
│   ├── home.html
│   ├── post.html
│   └── ...
│
├── database.py
├── main.py
├── models.py
├── schemas.py
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/pashmakkhor/FastApi-Project.git
cd FastApi-Project
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install fastapi "uvicorn[standard]" sqlalchemy aiosqlite jinja2
```

### 4. Run the application

Ensure the `media/` directory exists, then run:

```bash
mkdir -p media
uvicorn main:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

### 5. Explore the API

FastAPI automatically generates interactive API documentation.

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## API Endpoints

### Posts

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/posts` | Retrieve all posts |
| POST | `/api/posts` | Create a post |
| GET | `/api/posts/{post_id}` | Retrieve a specific post |
| PUT | `/api/posts/{post_id}` | Update a post |
| PATCH | `/api/posts/{post_id}` | Partially update a post |
| DELETE | `/api/posts/{post_id}` | Delete a post |

### Users

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users` | Create a user |
| GET | `/api/users/{user_id}` | Retrieve a user |
| GET | `/api/users/{user_id}/posts` | Retrieve a user's posts |

## Database

The application uses SQLite with an asynchronous SQLAlchemy engine.

The database URL is configured in `database.py`:

```python
sqlite+aiosqlite:///./blog.db
```

Database tables are automatically created when the application starts.

## Current Development Status

The core blog functionality and API structure are implemented.

Authentication and authorization are planned for future development.

## Future Improvements

- User authentication and authorization.
- Secure password hashing.
- User-specific post ownership and access control.
- Improved user profile management.
- Image upload functionality.
- Automated testing.

---

**Built with Python, FastAPI, and JavaScript.**
