# Core E-Commerce Engine: A Deep Dive into Python OOP & PostgreSQL

A high-performance, strictly typed e-commerce backend built entirely without web frameworks. This project serves as an architectural sandbox to deeply explore core software engineering principles, raw database mechanics, and asynchronous data pipelines—foundational skills for advanced AI and Data Engineering.

## 🎯 Objective
To construct a robust MVC application from the ground up, enforcing business logic directly at the database layer while handling high-throughput operations (ETL, background tasks) via asynchronous Python.

## ⚙️ Tech Stack & Tooling

### Core Language & Architecture
* **Python 3.x:** Strict Object-Oriented Programming (OOP), explicit type hinting, and SOLID principles.
* **Asynchronous I/O:** `asyncio` for non-blocking file processing, email dispatches, and database operations.
* **Architecture Pattern:** Strict Model-View-Controller (MVC) separation supporting both CLI and raw HTTP interfaces.

### Database Layer
* **PostgreSQL (v15):** Relational data modeling and ACID compliance.
* **Database Driver:** `psycopg` (v3) for async connection pooling.
* **Native SQL Logic:** Implementation of custom Triggers (for inventory management) and Stored Procedures (for atomic checkout transactions).

### Infrastructure & Operations
* **Docker & Docker Compose:** Containerized database management with auto-initializing SQL volumes.
* **Environment Management:** `uv` for lightning-fast virtual environments and dependency resolution.
* **Code Quality:** `ruff` configured for aggressive linting, complexity checks, and docstring enforcement.
* **Testing:** `pytest` and `pytest-asyncio` for comprehensive unit and integration testing.
* **Templating:** `Jinja2` with Bootstrap (rendered via a hand-rolled HTTP server).

## ✨ Key Features

1. **ACID-Compliant Checkout:** Cart processing and stock deductions are handled via native PostgreSQL stored procedures and triggers, ensuring zero data anomalies.
2. **Dual-Interface View Layer:** * A rich Terminal/CLI interface for direct interaction.
   * A hand-rolled Python HTTP server rendering Jinja/Bootstrap templates—demonstrating how frameworks like Flask operate under the hood.
3. **Bulk ETL Operations:** Efficient CSV generation and batch database ingestion (`psycopg` `copy_from`/`execute_batch`) for simulating high-volume operations.
4. **Asynchronous Reporting:** Background report generation and automated SMTP email dispatching without blocking the main application thread.

## 📂 Architecture Structure

```text
ecommerce_project/
├── docker-compose.yml     # Infrastructure configuration
├── requirements.txt       # Project dependencies
├── pyproject.toml         # ruff strict config
├── db_init/               # Auto-executed SQL on first Docker boot
│   ├── 01_schema.sql      # Tables, Types, and Constraints
│   └── 02_logic.sql       # Triggers and Stored Procedures
├── src/
│   ├── models/            # Data Classes & Database Interfaces
│   ├── controllers/       # Business Logic & Async execution
│   ├── services/          # CSV I/O, Background Tasks, Email
│   ├── views/
│   │   ├── cli/           # Terminal UI router
│   │   └── web/           # Raw HTTP Server & Jinja templates
│   └── main.py            # Application Entry Point
└── tests/
    ├── unit/              # Mocks for DB and IO
    └── integration/       # Tests against live test-DB container
```

## 🚀 How to Run the Project (Quick Start Guide)

This project is containerized and uses modern Python tooling to ensure it runs seamlessly on any machine — no manual database setup or dependency hunting required. The steps below assume no prior experience with Docker or `uv`.

### Prerequisites
Before starting, ensure you have the following installed:
* **Git**: To clone the repository.
* **Docker Desktop**: To run the PostgreSQL database locally, fully isolated from your machine.
* **Python 3.11+**: The core programming language.
* **uv**: A lightning-fast Python package manager (install via `pip install uv`, or see the [official install guide](https://docs.astral.sh/uv/getting-started/installation/) if you don't have `pip` either).

### Step 1: Clone the Repository
Open your terminal or command prompt and download the project:
```bash
git clone https://github.com/jonasrocha189/ecommerce-oop.git
cd ecommerce-oop
```

### Step 2: Start the Database (Docker)
The application relies on a PostgreSQL database. This single command downloads the Postgres image and automatically runs the initialization scripts in `db_init/`, creating all tables, triggers, and stored procedures for you:
```bash
docker compose up -d
```
To confirm the database is up and healthy:
```bash
docker ps
```
You should see a container running and mapped to port `5432`.

### Step 3: Configure Environment Variables
Copy the example environment file — the defaults are already wired up to match `docker-compose.yml`, so no edits are required to get started:
```bash
cp .env.example .env
```

### Step 4: Install Dependencies
With `uv`, dependency resolution and virtual environment creation happen in a single step, reading straight from `pyproject.toml`:
```bash
uv sync
```

If you'd rather stick to plain `pip`, a `requirements.txt` is provided as well:
```bash
python -m venv .venv
.venv\Scripts\activate      # On macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### Step 5: Run the Application
```bash
uv run python -m src.main
```
You'll be prompted to choose how you want to interact with the store:
* **CLI** — a terminal-based shopping and admin experience.
* **Web** — starts the hand-rolled HTTP server at `http://localhost:8000`, rendering the Jinja/Bootstrap views.

### Step 6: Run the Test Suite (Optional)
To verify everything is wired up correctly, including the live database triggers and stored procedures:
```bash
uv run pytest
```

### Stopping the Project
When you're done, shut the database container down:
```bash
docker compose down
```
Add the `-v` flag if you also want to remove the database volume and start from a clean slate next time.