# Allsabah Backend — Authentication & Account Management API

\<p align="center">
&#x20; \<a href="[https://backend-of-allsabah.onrender.com](https://backend-of-allsabah.onrender.com)">
&#x20;   \<img src="[https://img.shields.io/badge/Live-API-46E3B7?style=for-the-badge&logo=render&logoColor=black](https://img.shields.io/badge/Live-API-46E3B7?style=for-the-badge\&logo=render\&logoColor=black)" alt="Live API" />
&#x20; \</a>
&#x20; \<a href="[https://github.com/md-salhe-allsabah/backend-of-allsabah](https://github.com/md-salhe-allsabah/backend-of-allsabah)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge\&logo=github)" alt="GitHub Repository" />
&#x20; \</a>
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python" />
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)" alt="FastAPI" />
&#x20; \<img src="[https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge)" alt="SQLAlchemy" />
\</p>

**Allsabah Backend** is a Python-based REST API built with FastAPI, designed to provide authentication and account management functionality for the Allsabah platform.

The project follows a modular architecture with separate components for account management, login authentication, database operations, and password handling. It uses SQLAlchemy for database interactions, SQLite for persistent storage, and bcrypt for password hashing.

## Features

- **User Registration:** Create new user accounts with validated input.
- **User Authentication:** Authenticate users using their unique user ID and password.
- **Password Security:** Hash passwords using bcrypt before storing them.
- **Account Management:** Retrieve, update, and delete user accounts.
- **Database Integration:** Manage user records using SQLite and SQLAlchemy ORM.
- **Input Validation:** Validate request payloads using Pydantic models.
- **Modular Architecture:** Separate account management, authentication, database, and utility modules.
- **Interactive API Documentation:** Explore endpoints through Swagger UI and ReDoc.
- **Cloud Deployment:** Hosted on Render.

## Tech Stack

| Technology | Purpose                |
| ---------- | ---------------------- |
| Python     | Backend programming    |
| FastAPI    | REST API framework     |
| SQLAlchemy | Database ORM           |
| SQLite     | Database management    |
| Pydantic   | Data validation        |
| bcrypt     | Password hashing       |
| Uvicorn    | ASGI server            |
| Render     | Deployment and hosting |

## API Endpoints

### General

| Method | Endpoint | Description         |
| ------ | -------- | ------------------- |
| GET    | `/`      | Server health check |

### Account Management

| Method | Endpoint                   | Description                   |
| ------ | -------------------------- | ----------------------------- |
| GET    | `/accounts/`               | Account information           |
| GET    | `/accounts/get_all_user`   | Retrieve all registered users |
| POST   | `/accounts/register`       | Register a new user           |
| GET    | `/accounts/user/{user_id}` | Retrieve a user by ID         |
| PATCH  | `/accounts/user/{user_id}` | Update user information       |
| DELETE | `/accounts/user/{user_id}` | Delete a user account         |

### Authentication

| Method | Endpoint           | Description                             |
| ------ | ------------------ | --------------------------------------- |
| POST   | `/login/pass_auth` | Authenticate using user ID and password |

## Getting Started

### Prerequisites

- Python 3.x
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/md-salhe-allsabah/backend-of-allsabah.git
```

### 2. Navigate to the Project

```bash
cd backend-of-allsabah
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the Development Server

```bash
uvicorn main:app --reload
```

### 6. Access the API

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI automatically generates interactive API documentation.

- **Swagger UI:** `/docs`
- **ReDoc:** `/redoc`

For the deployed application:

- [Swagger UI](https://backend-of-allsabah.onrender.com/docs)
- [ReDoc](https://backend-of-allsabah.onrender.com/redoc)

## Authentication Workflow

1. Register a new account through the registration endpoint.
2. The password is hashed using bcrypt before database storage.
3. Submit the user ID and password to the login endpoint.
4. The backend retrieves the stored password hash.
5. The submitted password is verified against the stored hash.
6. The API returns an authentication response or an authentication error.

## Database

The application uses SQLite with SQLAlchemy ORM to manage user records.

- **Database:** SQLite
- **ORM:** SQLAlchemy
- **Database file:** `users.db`
- **Schema management:** SQLAlchemy metadata-based table creation.

## Deployment

The application is deployed on [Render](https://render.com/).

- **Live API:** [https://backend-of-allsabah.onrender.com](https://backend-of-allsabah.onrender.com)
- **Swagger Documentation:** [https://backend-of-allsabah.onrender.com/docs](https://backend-of-allsabah.onrender.com/docs)
- **ReDoc Documentation:** [https://backend-of-allsabah.onrender.com/redoc](https://backend-of-allsabah.onrender.com/redoc)

## Learning Outcomes

Through this project, I explored:

- Designing modular backend architectures.
- Building RESTful APIs using FastAPI.
- Implementing user registration and authentication.
- Secure password hashing and verification using bcrypt.
- Database management with SQLAlchemy and SQLite.
- Implementing CRUD operations.
- Request and response validation with Pydantic.
- Deploying backend applications using Render.

## Connect

- **GitHub:** [https://github.com/md-salhe-allsabah](https://github.com/md-salhe-allsabah)
- **Repository:** [https://github.com/md-salhe-allsabah/backend-of-allsabah](https://github.com/md-salhe-allsabah/backend-of-allsabah)
- **Live API:** [https://backend-of-allsabah.onrender.com](https://backend-of-allsabah.onrender.com)

---

\<p align="center">   Built with ❤️ using Python and FastAPI \</p>
