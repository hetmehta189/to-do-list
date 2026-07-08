# 📝 Flask To-Do List Application

A simple, modular, and secure task management web application built with **Flask**, **SQLAlchemy ORM**, and **Custom CSS**. The application uses Flask Blueprints to separate authentication and task routing logic, and operates on an **SQLite** database backend.

---

## 🚀 Features

* **Task View Dashboard**: Clear view of all tasks with statuses.
* **Add Tasks**: Instantly create new tasks that default to a `Pending` status.
* **Interactive Status Toggling**: Cycle task states dynamically from `Pending` ➡️ `Working` ➡️ `Done` ➡️ `Pending` with a single click.
* **Bulk Delete**: Reset and clear the entire dashboard with a single "Clear Tasks" action.
* **Admin Login Barrier**: Secure pages with session-based administrative authentication (uses default credentials: `admin` / `1234`).
* **Automated Database Setup**: SQLite tables are automatically generated on application startup.
* **Modular Blueprint Architecture**: Code is structured into isolated modules (`auth` and `tasks`) using Flask Blueprints for better maintainability.

---

## 🛠️ Tech Stack & Badges

[![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flask Version](https://img.shields.io/badge/Flask-3.0%2B-lightgrey?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red?logo=sqlite&logoColor=white)](https://www.sqlalchemy.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-blueviolet?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

---

## 📂 Project Directory Structure

```text
├── app/
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── auth.py       # Authentication routes (login, logout, session management)
│   │   └── tasks.py      # Tasks operation routes (add, toggle, clear, view)
│   ├── static/
│   │   └── css/
│   │       └── style.css # Custom frontend styling
│   ├── templates/        # Jinja2 HTML Templates
│   │   ├── base.html     # Global layout (header, nav, flash alerts, footer)
│   │   ├── login.html    # Admin login page
│   │   ├── register.html # Registration placeholder (Coming Soon)
│   │   └── task.html     # Main dashboard view containing lists and task forms
│   ├── __init__.py       # App factory config (DB init, register blueprints)
│   └── models.py         # SQLAlchemy data models definition
├── instance/             # Local database directory (created automatically)
│   └── todo.db           # SQLite database file
├── .gitignore            # Git ignore specification
├── run.py                # Main entrypoint script to launch the app
└── requirements.txt      # List of dependencies
```

---

## 🗄️ Database Schema

The SQLite schema is managed automatically by SQLAlchemy through the `Task` model.

### `task` Table
| Column Name | Data Type | Modifiers | Description |
| :--- | :--- | :--- | :--- |
| `id` | `Integer` | Primary Key, Auto-increment | Unique identifier for each task |
| `title` | `String(100)` | Nullable=False | Description/Title of the task |
| `status` | `String(20)` | Default='Pending' | Task progress state (`Pending`, `Working`, `Done`) |

---

## ⚙️ Setup and Installation

Follow these steps to set up and run the application locally:

### 1. Clone the Repository
```bash
git clone https://github.com/hetmehta189/to-do-list.git
cd to-do-list
```

### 2. Create and Activate a Virtual Environment
**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```
**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
Run the startup script:
```bash
python run.py
```
Open **`http://127.0.0.1:5000`** in your browser.

---

## 🔑 Default Credentials
* **Username**: `admin`
* **Password**: `1234`

---

## 🔮 Future Roadmap
* Implement user registration so multiple users can register and manage their own notes separately (currently shows a placeholder in `register.html`).
* Database integration for user accounts.
