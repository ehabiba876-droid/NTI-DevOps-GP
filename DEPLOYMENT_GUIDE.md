# Deployment Guide

## 1. Project Overview

This project runs a Python Flask web application connected to a PostgreSQL database using Docker Compose.

The application runs with Gunicorn on port 3000.

## 2. Prerequisites

- Docker Desktop
- Git
- A terminal (PowerShell, Linux, or macOS)

## 3. Clone the Repository

```bash
git clone https://github.com/ehabiba876-droid/NTI-DevOps-GP.git
cd NTI-DevOps-GP
```

## 4. Configure Environment Variables

Create a local `.env` file from the example:

**Linux / macOS:**
```bash
cp .env.example .env
```

**Windows PowerShell:**
```powershell
Copy-Item .env.example .env
```

Make sure the database credentials are configured in `.env`.

Never commit the `.env` file to GitHub.

## 5. Start the Application

Run:

```bash
docker compose up --build -d
```

This command builds the application image and starts both the Flask application and PostgreSQL database.

## 6. Verify the Containers

Run:

```bash
docker compose ps
```

Both services should be running and should report a `healthy` status.

## 7. Access the Application

- Home: http://localhost:3000/
- Application health: http://localhost:3000/healthz
- Database connectivity: http://localhost:3000/db-check

Expected responses:

- `/`: Welcome to the Python App!
- `/healthz`: OK
- `/db-check`: DB connection successful

## 8. Database Persistence

PostgreSQL data is stored in a named Docker volume called `postgres_data`.

The volume preserves database data when containers are removed and recreated.

To stop the containers without deleting the database data:

```bash
docker compose down
```

To start them again:

```bash
docker compose up -d
```

**Warning:** Avoid `docker compose down -v` if you want to preserve database data. The `-v` option removes the named volume.

## 9. Stop the Application

```bash
docker compose down
```

## 10. Configuration and Security

Application configuration is passed through environment variables in `docker-compose.yml`.

Never commit real passwords or secrets to GitHub. The `.env` file is excluded using `.gitignore` and `.dockerignore`.

The `.env.example` file provides a template for local configuration and should contain only placeholder credentials.
