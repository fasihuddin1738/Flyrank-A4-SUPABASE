# Flyrank CRUD API - Task Management

A containerized, fully persistent RESTful API built with FastAPI and PostgreSQL, orchestrated using Docker Compose. 

## 🏗️ Architecture
* **Backend Framework:** FastAPI (Python 3.10)
* **Database:** PostgreSQL 16
* **Containerization:** Docker & Docker Compose
* **ORM / Driver:** psycopg (Parameterized Queries)

## 🚀 Quick Start Guide

Follow these steps to run the application locally. You do not need to install Python or PostgreSQL on your host machine—Docker handles everything.

### Prerequisites
* [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.
* Git installed.

### 1. Clone the Repository
```bash
git clone <your-github-repo-url>
cd flyrank-crud-api

```

### 2. Environment Variables

This project requires a connection string to link the API to the database. A template is provided in the repository.
Copy the example file to create your active `.env` file:

```bash
cp .env.example .env

```

*(Note: The provided example URL uses local throwaway credentials specifically configured for this Docker Compose stack).*

### 3. Launch the Application

Build and start the services using Docker Compose:

```bash
docker compose up --build

```

*Note: The API container is configured with a healthcheck. It will wait for the PostgreSQL database to fully initialize before starting Uvicorn.*

## 🌐 API Endpoints

Once the containers are running, you can access the interactive Swagger UI documentation at:
**http://localhost:8000/docs**

| Method | Endpoint | Description | Success Code |
| --- | --- | --- | --- |
| GET | `/tasks` | Retrieve a list of all tasks. | 200 OK |
| GET | `/tasks/{id}` | Retrieve a specific task by its ID. | 200 OK |
| POST | `/tasks` | Create a new task (defaults to `done: false`). | 201 Created |
| PUT | `/tasks/{id}` | Update a task's title or completion status. | 200 OK |
| DELETE | `/tasks/{id}` | Delete a task from the database. | 204 No Content |

## 📸 Screenshots

### 1. Interactive API Documentation (Swagger UI)
![Swagger UI](Screenshots/SwaggerUI.png)

### 2. Containerized Stack (Docker Desktop)
![Docker Desktop](Screenshots/DockerDesktop.png)
---

**Author:** Fasih Lodhi