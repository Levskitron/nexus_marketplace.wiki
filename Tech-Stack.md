# 🛠️ Tech Stack

This document details the complete technology stack used to develop the Nexus Marketplace, a full-stack web application built using the Python ecosystem.

## 🐍 Backend Core (Python & Flask)

The server-side logic and API handling are powered by Python, utilizing the micro-framework Flask for routing and request processing.

| Component | Technology | Role in Project |
| :--- | :--- | :--- |
| **Language** | **Python 3** (Latest Stable) | Core language for all server-side logic and scripting. |
| **Web Framework** | **Flask** | Lightweight, modular framework used for routing, sessions, and request handling. |
| **Configuration** | **Werkzeug** | The underlying WSGI utility library used by Flask for handling HTTP requests. |

## 💾 Database Layer

The project utilizes a simple, file-based relational database management system for persistent data storage.

| Component | Technology | Role in Project |
| :--- | :--- | :--- |
| **ORM** | **Flask-SQLAlchemy** | The Object Relational Mapper (ORM) extension that integrates SQLAlchemy with Flask, allowing Python objects to interact with the database. |
| **Database** | **SQLite** | A self-contained, serverless database engine used for simplicity and ease of deployment in a development environment. The database file (`nexus.db`) is stored in the `instance/` directory. |

## 🌐 Frontend & Templating

The user interface (UI) and client-side interactions are built using standard web technologies integrated via Flask's templating engine.

| Component | Technology | Role in Project |
| :--- | :--- | :--- |
| **Structure** | **HTML5** | The standard markup language used to build the fundamental structure of all web pages. |
| **Styling** | **CSS3** | Used for all presentation, layout, and visual styling of the user interface. |
| **Templating Engine** | **Jinja2** | Flask's default templating language, used to dynamically render HTML pages by injecting data from the Python backend. |
| **Interactivity** | **JavaScript** | Used for client-side functionality, form validation, and enhancing user experience without requiring full page reloads. |

## 🔧 Workflow & Tools

These are the supplementary tools and libraries used to ensure professional development practices and robust data handling.

| Component | Technology | Role in Project |
| :--- | :--- | :--- |
| **Form Handling** | **Flask-WTF / WTForms** | Used to simplify the creation, processing, and validation of all web forms (e.g., login, registration, selling items) in the application. |
| **Version Control** | **Git & GitHub** | Used for collaborative development, tracking changes, managing feature branches, and hosting the repository. |
| **Development IDE** | **Visual Studio Code (VS Code)** | The primary environment used by the team for coding, debugging, and project management. |