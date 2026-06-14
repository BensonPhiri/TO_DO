# TaskFlow — Full Django To-Do App

A full-featured to-do list built with Django, DRF, and SQLite.

## Features

- **User auth** — register, login, logout; each user sees only their own data
- **Tasks** — title, description, priority (high/medium/low), due date, category
- **Categories** — colour-coded, per-user
- **Search & filter** — search by text, filter by priority / category / status
- **Admin dashboard** — `/admin/` with full CRUD and filters
- **REST API** — full CRUD + JWT auth at `/api/`

## Quick Start

```bash
# 1. Create & activate a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Apply migrations  (already included — no need to makemigrations)
python manage.py migrate

# 4. Create a superuser for the admin panel
python manage.py createsuperuser

# 5. Run
python manage.py runserver
```

Open **http://127.0.0.1:8000/**

## Pages

| URL | Description |
|-----|-------------|
| `/` | Task list with search & filters |
| `/tasks/add/` | Add task |
| `/tasks/<id>/edit/` | Edit task |
| `/categories/` | Manage categories |
| `/auth/login/` | Login |
| `/auth/register/` | Register |
| `/admin/` | Django admin |

## REST API

Base URL: `http://127.0.0.1:8000/api/`

### Auth

```bash
# Get JWT token
POST /api/token/
{ "username": "...", "password": "..." }

# Refresh token
POST /api/token/refresh/
{ "refresh": "..." }

# Register
POST /api/register/
{ "username": "...", "email": "...", "password": "...", "password2": "..." }

# Current user
GET /api/me/
```

### Tasks

```bash
GET    /api/tasks/               # list (supports ?search=, ?done=, ?priority=, ?category=)
POST   /api/tasks/               # create
GET    /api/tasks/<id>/          # retrieve
PUT    /api/tasks/<id>/          # update
PATCH  /api/tasks/<id>/          # partial update
DELETE /api/tasks/<id>/          # delete
POST   /api/tasks/<id>/toggle/   # toggle done
GET    /api/tasks/stats/         # counts: total, done, pending, high_priority
```

### Categories

```bash
GET    /api/categories/          # list
POST   /api/categories/          # create
GET    /api/categories/<id>/     # retrieve
PUT    /api/categories/<id>/     # update
DELETE /api/categories/<id>/     # delete
```

### Example API call

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | python -c "import sys,json; print(json.load(sys.stdin)['access'])")

curl http://127.0.0.1:8000/api/tasks/ \
  -H "Authorization: Bearer $TOKEN"
```

## Project Structure

```
todo_project/
├── manage.py
├── requirements.txt
├── templates/
│   ├── base.html
│   └── registration/
│       ├── login.html
│       └── register.html
├── todo_project/
│   ├── settings.py
│   └── urls.py
└── tasks/
    ├── models.py          Task, Category
    ├── views.py           Web views
    ├── forms.py           TaskForm, CategoryForm, RegisterForm
    ├── urls.py            Web routes
    ├── auth_urls.py       /auth/register/
    ├── admin.py           Admin config
    ├── migrations/
    └── api/
        ├── serializers.py
        ├── views.py       ViewSets + JWT register/me
        └── urls.py        DRF router
```
