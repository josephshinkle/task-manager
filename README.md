# Task Manager

A full-stack task management web app with session-based authentication and strict per-user data isolation.

---

## What it does

- **User accounts** — register, log in, log out, with sessions backed by a relational schema
- **Full CRUD on tasks** — create, read, update, complete, delete
- **Per-user isolation** — foreign-key constraints guarantee no user can read or modify another user's tasks
- **Server-rendered UI** — Jinja2 templates, responsive, no frontend build step

## Stack

`Python` · `Flask` · `SQLite` · `Jinja2` · `Gunicorn` · previously deployed on `Render`

Structured as Flask MVC with RESTful routes.

---

## Things I learned building it

**Authorization is not authentication.** The first version checked that you were logged in, then loaded whatever task ID was in the URL — so any logged-in user could read any other user's tasks by changing a number. Every query now filters on the owning user, enforced by foreign-key constraints at the schema level rather than trusted at the route level. Getting burned by this once is a good way to learn that access control belongs in the data layer.

**Local success means nothing.** The app ran fine locally and failed immediately on Render — Python's import resolution differs under a WSGI server versus the dev server. Fixing it meant restructuring the package layout properly. The gap between "works on my machine" and "works in production" is mostly this kind of thing.

---

## Running locally

```bash
git clone https://github.com/josephshinkle/task-manager
cd task-manager
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -c "import secrets; print('SECRET_KEY=' + secrets.token_hex(32))" > .env
flask run
```

Visit `http://localhost:5000`.

---

Built by **Joseph Shinkle** — [LinkedIn](https://www.linkedin.com/in/josephshinkle) · [GitHub](https://github.com/josephshinkle)
