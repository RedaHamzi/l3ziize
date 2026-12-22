# l3ziize

A two-part DevFest/DRIF project: a Flask user-management API and a Vue 3 dashboard prototype for browsing industrial machine categories.

## Overview

The repository contains two independent applications:

- **`devfest_backend`** - a small Flask + SQLAlchemy API for creating, listing, filtering, updating, deleting, and logging in users. It issues its own HS256 JWT on login.
- **`drif_project`** - a Vue 3 + Vite + Bootstrap single-page dashboard with a login screen, an add-user form, six machine categories, category pages, and a machine-detail view with sample sensor readings.

The backend is the only live data service in the repository. Most machine data in the dashboard is currently hardcoded sample data, while login and user creation call the Flask API.

## Tech stack

- **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Migrate, Flask-CORS, PyJWT, SQLite
- **Frontend:** Vue 3, Vite 5, Vue Router 4, Bootstrap 5, Sass, Axios, `jwt-decode`, `vue-toastification`, Font Awesome

## Repository structure

```text
l3ziize/
|-- devfest_backend/
|   |-- app.py                  Flask application and SQLite configuration
|   |-- models/                 User model and SQLAlchemy instance
|   |-- routes/                 /api/user blueprint
|   |-- controllers/            User CRUD and login logic
|   |-- migrations/             Flask-Migrate history
|   `-- instance/               Development SQLite database
`-- drif_project/
    |-- src/
    |   |-- views/              Home, category, machine, login, add-user, 404
    |   |-- components/         Sidebar and logout confirmation
    |   |-- router/             Routes and client-side auth guard
    |   |-- store.js            Axios base URL, token storage, current user
    |   `-- assets/             SCSS, Bootstrap, Font Awesome, machine images
    `-- package.json
```

## Backend API

Base URL: `http://127.0.0.1:5000`

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/user/get-users` | List users; optional filters: `is_admin`, `is_operator`, `gender`, `study_level`, `user_id` |
| `POST` | `/api/user/add-user` | Create a user; requires `last_name`, `first_name`, and `gender` (`m` or `f`), plus optional profile/role fields |
| `GET` | `/api/user/get-user/<id>` | Fetch one user |
| `PUT` | `/api/user/update-user/<id>` | Update fields present on the user model |
| `DELETE` | `/api/user/delete-user/<id>` | Delete a user |
| `POST` | `/api/user/login` | Validate `username` and `password`; return a JWT |

When a user is created, the backend builds the username as `first_name + " " + last_name` and generates a 16-character alphanumeric password. The login token contains `user_id`, `username`, `is_operator`, `is_admin`, and `is_blocked` claims.

## Frontend features

- **Login and guarded routes:** the login view posts to `/api/user/login`, stores the JWT in `localStorage`, and decodes it with `jwt-decode`. Protected routes redirect to `/login` when no token is stored. Blocked users are rejected by the login view.
- **Add-user form:** a client-validated form for name, contact details, gender, birth date, education level, and operator/manager flags; it posts to `/api/user/add-user`.
- **Category dashboard:** six cards linking to `avg`, `pm`, `wr`, `ltm`, `cnc`, and `sp` category routes.
  - `avg` - AVG's
  - `pm` - Painting Machines
  - `wr` - Welding Robots
  - `ltm` - Leak Test Machine
  - `cnc` - CNC Machines
  - `sp` - Stamping Press
- **Category and machine views:** category pages render a sample machine list; machine pages display sample sensor readings such as spindle speed, tool wear, and cut depth.
- **Shell and styling:** sidebar navigation, dark blue gradient theme, Bootstrap layout, Sass partials, and Font Awesome icons.

Some sidebar links (for example `/tasks`, `/alerts`, and `/profile`) and the "add a machine" link do not have matching routes/views, so they are not functional yet. The machine list, sensor values, and category description are placeholders rather than data loaded from the backend.

## Getting started

### 1. Run the backend

There is no `requirements.txt` in `devfest_backend`; install the packages imported by the code:

```powershell
cd devfest_backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install flask flask-sqlalchemy flask-migrate flask-cors pyjwt
python app.py
```

The API starts on `http://127.0.0.1:5000` in debug mode. A development database is checked in at `devfest_backend/instance/yourdatabase.db`.

### 2. Run the frontend

```powershell
cd drif_project
npm install
npm run dev
```

Vite serves the dashboard on its default local port. The Axios `baseUrl` is hardcoded to `http://127.0.0.1:5000` in `src/store.js`, so start the backend first.

Production build:

```bash
npm run build
npm run preview
```

## Security notes

This is an educational prototype and should not be deployed as-is:

- `user_controller.py` contains a hardcoded JWT `SECRET_KEY`, and `app.py` runs with `debug=True` and permissive `CORS(app)`.
- Passwords are generated with Python's `random` module, stored in plaintext, compared with `==`, and included in serialized user payloads.
- The backend issues JWTs but its user routes do not require or verify a token; any caller can list, create, update, or delete users. The auth guard exists only in the frontend.
- The frontend keeps the token in `localStorage`.
- Development data and Python bytecode are committed: `devfest_backend/instance/yourdatabase.db`, `__pycache__/`, and `.pyc` files.

Before any real use: move secrets to environment variables, hash passwords with a slow password hash, add server-side authorization on every route, restrict CORS, turn off debug mode, and remove databases/bytecode from version control.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate license from the copyright holder. Bundled third-party dependencies remain under their respective licenses.
