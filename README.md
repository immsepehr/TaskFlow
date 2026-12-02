# TaskFlow

A Django-powered project and task management application. TaskFlow gives authenticated users a focused workspace to organize projects, manage tasks, and monitor progress.

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/License-MIT-informational.svg)](LICENSE)

## Overview

TaskFlow is a learning and portfolio project built to practice Django fundamentals and ship a complete, maintainable web application. It includes authentication, user-scoped data access, CRUD workflows, filtering, pagination, dashboard summaries, and automated tests.

## Features

- **Authentication:** user registration, login, and logout
- **Project management:** create, view, update, and delete personal projects
- **Task management:** full task lifecycle with status, priority, and due date
- **Dashboard:** at-a-glance project and task statistics
- **Search and filtering:** search tasks by title and filter by status
- **Pagination:** paginated task list
- **Access control:** users can only access projects and tasks in their own workspace
- **Static assets:** production static-file serving with WhiteNoise and compressed, manifest-based storage
- **Automated tests:** coverage for authentication, CRUD operations, filtering, pagination, and ownership boundaries

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python 3.13 |
| Web framework | Django 5.2 |
| Database | SQLite (development default) |
| Front end | Django Templates, HTML, CSS |
| Static files | WhiteNoise |
| Testing | Django test framework |

## Quick start

### Prerequisites

- Python 3.13 (Python 3.12+ may also work)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/immsepehr/TaskFlow.git
cd TaskFlow
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

TaskFlow reads its configuration directly from environment variables. It does not load a `.env` file automatically.

**Windows PowerShell**

```powershell
$env:DJANGO_SECRET_KEY = "replace-with-a-long-random-secret"
$env:DJANGO_DEBUG = "True"
$env:DJANGO_ALLOWED_HOSTS = "localhost,127.0.0.1,[::1]"
```

**macOS / Linux**

```bash
export DJANGO_SECRET_KEY="replace-with-a-long-random-secret"
export DJANGO_DEBUG="True"
export DJANGO_ALLOWED_HOSTS="localhost,127.0.0.1,[::1]"
```

Generate a secure secret for production and store it in your hosting provider's secret/environment-variable manager. Never commit real secrets.

### 5. Run database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

## Tests

Run the automated test suite:

```bash
python manage.py test accounts tasks -v 2
```

## Production deployment

WhiteNoise is configured to serve Django's collected static assets. Before deploying:

1. Set `DJANGO_SECRET_KEY` to a unique, high-entropy secret.
2. Set `DJANGO_DEBUG=False`.
3. Set `DJANGO_ALLOWED_HOSTS` to your production hostname(s), separated by commas.
4. Set `DJANGO_CSRF_TRUSTED_ORIGINS` to the full HTTPS origin(s), e.g. `https://your-domain.example`.
5. Configure a persistent production database. **SQLite is currently the development default; use a managed PostgreSQL database for a typical production deployment.**
6. Install dependencies with `pip install -r requirements.txt`.
7. Run migrations: `python manage.py migrate`.
8. Collect static files: `python manage.py collectstatic --noinput`.
9. Run Django's deployment checks: `python manage.py check --deploy`.
10. Configure your hosting platform's production application server and start command. Do not use Django's `runserver` in production.

The static files are collected into `staticfiles/` and served by WhiteNoise using compressed, manifest-based storage. Ensure the deployment build runs `collectstatic` and that the generated static directory is retained in the deployed release.

### Current deployment scope

The repository is prepared for static-file handling and environment-based configuration, but it is **not yet tied to a specific hosting provider or production database**. A production launch still requires choosing those services and configuring the platform's process/start command.

## Project structure

```text
TaskFlow/
├── accounts/       # Registration and authentication
├── config/         # Django settings, URLs, WSGI and ASGI
├── tasks/          # Project/task models, forms, views, templates and static assets
├── manage.py
├── requirements.txt
└── README.md
```

## Roadmap

- [x] Authentication and user-scoped workspaces
- [x] Project and task CRUD
- [x] Dashboard, search, filters, and pagination
- [x] Automated tests
- [x] WhiteNoise static-file configuration
- [ ] Production database configuration
- [ ] Deployment to a selected hosting provider
- [ ] CI workflow and deployment smoke tests

## Deutsch — Kurzbeschreibung

**TaskFlow** ist eine Webanwendung zur Verwaltung von Projekten und Aufgaben, entwickelt mit **Python und Django**. Die Anwendung bietet Registrierung und Anmeldung, projekt- und aufgabenbezogene CRUD-Funktionen, Status- und Prioritätsverwaltung, Suche, Filter, Paginierung sowie ein Dashboard mit Fortschrittsübersicht. Der Zugriff auf Projektdaten ist benutzerbezogen geschützt. Statische Dateien werden für die Bereitstellung mit **WhiteNoise** ausgeliefert.

Das Projekt dient als Lern- und Portfolioarbeit mit Schwerpunkt auf Python, Django, Webentwicklung und sauberer Projektstruktur. Die lokale Entwicklungsumgebung verwendet standardmäßig SQLite; die Konfiguration einer Produktionsdatenbank und das Deployment auf einer Hosting-Plattform sind noch geplant.

---

Built by [Sepehr Goharinia](https://github.com/immsepehr).
