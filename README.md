# Identity and Access Management — Recipe Application

## Overview

A full-stack recipe-sharing application built with Flask and React that implements secure password hashing, session-based authentication, authorization, model relationships, data validation, and serialization.

## Features

- User registration with bcrypt password hashing
- User login and logout
- Automatic login through session persistence
- Protected recipe endpoints
- Recipe creation and listing
- User-to-recipe ownership
- Model validations and database constraints
- JSON serialization with nested user objects
- Error handling and appropriate HTTP status codes

## Technologies

- Python
- Flask
- Flask-RESTful
- Flask-SQLAlchemy
- Flask-Migrate
- Flask-Bcrypt
- Marshmallow
- SQLite
- React
- Pytest

## Database Models

### User

Stores user account information, including username, hashed password, image URL, and bio.

- Usernames must be present and unique.
- Passwords are hashed using bcrypt.
- Direct access through the `password_hash` property raises an `AttributeError`.
- A user can have many recipes.

### Recipe

Stores recipe titles, instructions, preparation times, and user ownership.

- Titles are required.
- Instructions must contain at least 50 characters.
- Each recipe belongs to a user.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/signup` | Register and authenticate a new user |
| GET | `/check_session` | Retrieve the authenticated user |
| POST | `/login` | Authenticate an existing user |
| DELETE | `/logout` | End the user's session |
| GET | `/recipes` | Retrieve all recipes |
| POST | `/recipes` | Create a recipe for the authenticated user |

## Installation and Setup

Clone repository:

```bash
git clone git@github.com:a-gbatie/flask-iam-putting-it-all-together-lab.git
cd flask-iam-putting-it-all-together-lab
```

Install dependencies from the project root:

```bash
pipenv install --python 3.10
pipenv shell
npm install --prefix client
```

Initialize the database using the existing migrations:

```bash
cd server
flask db upgrade
python seed.py
```

Start the Flask backend:

```bash
python app.py
```

Start the React frontend in a separate terminal from the project root:

```bash
npm start --prefix client
```

## Testing

Run the complete test suite from the server directory:

```bash
python -m pytest
```

## Learning Objectives

This project demonstrates:

- Authentication versus authorization
- Secure password storage and verification
- Session-based identity management
- One-to-many SQLAlchemy relationships
- Database constraints and custom validations
- Nested serialization using Marshmallow
- RESTful API development
- Database transaction management and rollback
- Protecting resources from unauthorized access

## Screenshot of Completed Tests

![All 19 Automated Tests Passing](image.png)