# etl-builder-2

> ETL Builder 2: Visual ETL pipeline builder with connectors and transformation DSL

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Python, Spark, Kafka, MongoDB

## 🏗️ Architecture
Three-tier architecture: Python, Spark backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/etl-builder-2
cd etl-builder-2

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
