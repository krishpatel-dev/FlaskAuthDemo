# 🐍 Flask User Authentication System - Day 68

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/flask-3.0.0-000000.svg?logo=flask)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0.25-333333.svg?logo=sqlalchemy)](https://www.sqlalchemy.org/)
[![Flask-Login](https://img.shields.io/badge/Flask%20Login-0.6.3-008000.svg)](https://flask-login.readthedocs.io/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

A secure user authentication system built with Flask, featuring user registration, login, logout, and protected routes using Flask-Login and SQLAlchemy.

## 📋 Table of Contents
- [Features](#-features)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [API Endpoints](#-api-endpoints)
- [Contributing](#-contributing)

## ✨ Features

- **User Authentication**
  - User registration with email and password
  - Secure password hashing with Werkzeug
  - User login and logout functionality
  - Protected routes with `@login_required` decorator
  - Session management with Flask-Login

- **Security**
  - Password hashing using PBKDF2 with SHA-256
  - Secure session management
  - CSRF protection
  - Secure file downloads

- **User Experience**
  - Clean, responsive interface
  - Flash messages for user feedback
  - Protected content for authenticated users

## 🛠 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Day-68
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

1. **Initialize the database**
   ```bash
   python
   >>> from main import app, db
   >>> with app.app_context():
   ...     db.create_all()
   ```

2. **Start the development server**
   ```bash
   python main.py
   ```

3. **Open your browser and visit**
   ```
   http://127.0.0.1:5000
   ```

## 📁 Project Structure

```
Day-68/
├── instance/              # Database instance
│   └── users.db          # SQLite database file
├── static/               # Static files (CSS, JS, images)
│   ├── css/              # Stylesheets
│   └── files/            # Protected files for download
├── templates/            # HTML templates
│   ├── base.html         # Base template
│   ├── index.html        # Home page
│   ├── login.html        # Login page
│   ├── register.html     # Registration page
│   └── secrets.html      # Protected content page
├── main.py               # Main application file
└── requirements.txt      # Project dependencies
```

## 🔧 Technologies Used

- **Backend**
  - Flask 3.0.0
  - SQLAlchemy 2.0.25
  - Flask-Login 0.6.3
  - Werkzeug 3.0.0 (for password hashing)

- **Frontend**
  - HTML5
  - CSS3
  - Bootstrap (included via CDN)

## 🌐 API Endpoints

| Method | Endpoint         | Description                          |
|--------|------------------|--------------------------------------|
| GET    | /                | Home page                            |
| GET    | /register        | User registration form               |
| POST   | /register        | Create a new user account            |
| GET    | /login           | User login form                      |
| POST   | /login           | Authenticate user                    |
| GET    | /secrets         | Protected content (requires login)   |
| GET    | /logout          | Log out current user                 |
| GET    | /download        | Download protected file (requires login) |

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>