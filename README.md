# Expense Tracker

A full-stack personal finance and expense management web application built with **Django**. Designed to help users log daily income and expenses, categorize transactions, analyze spending patterns across weekly, monthly, and yearly intervals, and manage account profiles with secure authentication and password recovery.

---

## Core Functionality

* **Authentication & Account Security:** User registration, login/logout session handling, profile image uploads, and SMTP-based password reset workflows.
* **Transaction Management (CRUD):** Log income and expense entries with custom descriptions, monetary amounts, dates, and category tags (`Food`, `Travel`, `Shopping`, `Necessities`, `Entertainment`, `Others`), with full edit and delete support.
* **Interactive Analytics & Reporting:** Dynamic visual breakdowns of spending distribution and historical trends across daily, weekly, monthly, and annual views, alongside searchable, paginated transaction tables.
* **Environment-Driven Configuration:** Sensitive credentials (`SECRET_KEY`, SMTP mail settings) isolated via environment variables rather than hardcoded in source files.

---

## Tech Stack

* **Backend:** Python 3, Django
* **Database:** SQLite3 (Django ORM)
* **Frontend:** HTML5, CSS3, JavaScript, Chart.js / Bootstrap
* **Configuration & Security:** `python-dotenv`, Django Auth & CSRF Protection

---

## Project Architecture

```text
Expense-Tracker/
├── ExpenseTracker/        # Project configuration (settings, root URL routing, WSGI/ASGI)
├── home/                  # Core application (models, views, forms, URL routes, migrations)
├── static/                # Custom stylesheets, client-side scripts, and static assets
├── templates/             # Base layouts and modular Django HTML templates
├── manage.py              # Django CLI utility
└── requirements.txt       # Project dependencies