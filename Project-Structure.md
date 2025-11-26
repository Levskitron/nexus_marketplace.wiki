# 📁 Project Structure

This document outlines the directory structure of the Nexus Marketplace codebase, explaining the role of core files and the organization of the Flask application using Blueprints.

## 🌳 Directory Tree Overview

The project follows a standard Flask application layout, emphasizing separation of concerns for maintainability.

```
nexus_marketplace/
│
├── app.py
├── models.py
├── forms.py
├── database.py
├── config.py
├── requirements.txt
├── .gitignore
│
├── blueprints/
│ ├── auth/
│ ├── home/
│ ├── shop/
│ └── account/
│
├── templates/
│ ├── base.html
│ ├── components/
│ ├── auth/
│ ├── home/
│ ├── shop/
│ └── account/
│
├── static/
│ ├── css/
│ ├── js/
│ └── images/
│
├── instance/
│ └── nexus.db
```

## 📜 Core Files Explained

| File | Role | Description |
| :--- | :--- | :--- |
| `app.py` | **Application Entry Point** | Initializes the Flask application, loads configuration, sets up extensions (like SQLAlchemy), and registers all the Blueprints from the `blueprints/` directory. |
| `models.py` | **Database Schemas** | Defines all Python classes that map to the database tables using Flask-SQLAlchemy (the ORM). This includes models for users, PC parts, games, and service requests. |
| `forms.py` | **Web Forms** | Contains all form classes using Flask-WTF/WTForms for robust server-side validation (e.g., LoginForm, RegisterForm, SellItemForm). |
| `database.py` | **Database Utilities** | Contains functions for managing the database, such as creating tables, seeding initial data, and handling connection logic. |
| `config.py` | **Configuration** | Stores application-wide settings, including database URI, secret keys, and development/production environment flags. |
| `requirements.txt`| **Dependencies** | Lists all necessary Python packages and their required versions for environment setup. |

## 🧩 Blueprints (Modular Architecture)

The core logic of the application is organized into modular units called Blueprints, which helps segment the application into logical areas.

| Blueprint | Functionality | Key Focus |
| :--- | :--- | :--- |
| `auth/` | **Authentication** | Handles user registration, login, logout, and session management. |
| `home/` | **General Pages** | Manages the main index page, "About Us" information, and general, non-functional site pages. |
| `shop/` | **Marketplace Logic** | Contains all routes related to browsing products, viewing listings, searching, and submitting new items for sale/purchase. |
| `account/`| **User Dashboard** | Manages user-specific information, order history, pending sales, and the service request submission interface. |

## 📂 Assets & Data Storage

| Directory | Purpose | Key Content |
| :--- | :--- | :--- |
| `templates/` | **HTML & Jinja2 Templates** | Contains all the HTML files (`.html`) rendered by Flask routes. Includes the base layout (`base.html`) and reusable fragments (`components/`). |
| `static/` | **Static Assets** | Stores publicly accessible files like CSS stylesheets, JavaScript files for client-side functionality, and images/icons. |
| `instance/` | **Runtime Data** | Used by Flask to store configuration files and, most importantly, the **`nexus.db`** SQLite database file. |