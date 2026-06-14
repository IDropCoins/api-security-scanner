# API Security Scanner

[![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![React](https://img.shields.io/badge/React-18+-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![OWASP](https://img.shields.io/badge/OWASP-API_Top_10-orange?style=for-the-badge)](https://owasp.org/API-Security/)

An enterprise-grade, full-stack automated security scanning platform designed to audit and validate web APIs against critical vulnerabilities, with a specific focus on the **OWASP API Security Top 10**. Equipped with custom scanning engines, the platform sends crafted payloads to test API robustness, evaluates server responses, and displays comprehensive risk assessments via a real-time React-based dashboard.

---

## 🔍 Features

*   **OWASP API Top 10 Scanning Engine**: Automated assessment modules targeting:
    *   **SQL Injection (SQLi)**: Automated detection of input validation bypasses and database leakage.
    *   **Broken Authentication**: Evaluation of session token vulnerabilities, weak authentication endpoints, and lack of credential rotation.
    *   **Insecure Direct Object References (IDOR/BOLA)**: Testing authorization boundaries by attempting resource access manipulation across identifier spaces.
    *   **Rate Limiting Vulnerabilities**: Automated load testing to verify API threshold handling and protection against denial-of-service (DoS).
*   **Real-time Monitoring & Dashboard**: React/TypeScript dashboard displaying active scan telemetry, request counters, vulnerability severity charts, and historical statistics.
*   **Actionable Reporting**: Instantly generates structural remediation reports containing affected endpoints, request/response headers, evidence payloads, and risk ratings (Critical, High, Medium, Low, Info).
*   **Interactive API Documentation**: Embedded FastAPI Swagger/ReDoc interface for testing individual endpoints.
*   **Fully Dockerized Architecture**: Single-command multi-container environment configured for developer workflow and production deployments.

---

## 🏗️ Architecture

The platform uses a decoupled, three-tier architecture orchestrated via Docker Compose:

1.  **Frontend (React/Vite)**: Clean client dashboard styled using vanilla CSS, connecting to the gateway reverse proxy.
2.  **API Gateway (Nginx)**: Handles reverse proxying and path routing, serving static files and routing API traffic to the backend.
3.  **Backend (FastAPI)**: Asynchronous Python REST API utilizing a modular scanner engine, SQLAlchemy ORM, and alembic migrations.
4.  **Database (PostgreSQL)**: Persistent store for user authentication, scan definitions, and execution reports.

```mermaid
graph TD
    Client[React/Vite Client] -->|HTTP / JSON| Nginx{Nginx Reverse Proxy}
    Nginx -->|Route: /| Client
    Nginx -->|Route: /api| FastAPI[FastAPI Backend]
    FastAPI -->|Async DB Queries| Postgres[(PostgreSQL DB)]
    FastAPI -->|Crafted Payloads| TargetAPI[Target Target API]
    TargetAPI -->|HTTP Responses| FastAPI
```

---

## 📸 User Interface Showcase

> [!IMPORTANT]
> To display screenshots, capture screenshots of the running application and save them to `docs/screenshots/` with the designated filenames listed below.

### 1. Dashboard Overview
*Real-time overview of scan executions, vulnerability distributions, and overall risk posture.*
![Dashboard](docs/screenshots/dashboard.png)

### 2. Scanner Configuration
*Target endpoint configuration interface, allowing custom payload selections and scan velocity limits.*
![Scan Config](docs/screenshots/scan-config.png)

### 3. Vulnerability Reporting
*Comprehensive vulnerability list displaying severity classifications, HTTP payload evidence, and remediation advice.*
![Scan Results](docs/screenshots/scan-results.png)

### 4. Interactive API Documentation
*FastAPI Swagger documentation for auditing the scanner's API gateway.*
![API Docs](docs/screenshots/api-docs.png)

---

## 🛠️ Technology Stack

| Layer | Technology | Key Capabilities |
|---|---|---|
| **Frontend** | React 18, TypeScript 5, Vite, TanStack Query | Type-safe UI, state caching, real-time polling, modern layouts |
| **Backend** | FastAPI, Python 3.13, Pydantic v2, HTTPX | Asynchronous operations, request validation, structured security scanning |
| **Database** | PostgreSQL 16, SQLAlchemy ORM, Alembic | Transaction management, relational schema, schema migrations |
| **Proxy & Servers** | Nginx, Uvicorn | Reverse proxying, request routing, ASGI server |
| **DevOps** | Docker, Docker Compose | Container isolation, reproducible runtime |

---

## 📂 Project Structure

```
├── backend/                   # FastAPI Application Source
│   ├── core/                  # Database connections, JWT security, global config
│   ├── models/                # SQLAlchemy database models
│   ├── schemas/               # Pydantic schemas for request/response serialization
│   ├── api/                   # Router endpoints (auth, scans)
│   ├── scanners/              # Vulnerability assessment modules (SQLi, IDOR, etc.)
│   └── migrations/            # Alembic schema versioning scripts
├── frontend/                  # React Application Source
│   ├── src/
│   │   ├── components/        # Layout, charts, status indicators
│   │   ├── pages/             # Login, Dashboard, Scan details, Config
│   │   ├── config/            # Constants and URL configuration
│   │   └── hooks/             # Fetch and state wrappers
│   └── public/                # Static assets and webmanifests
├── conf/                      # Deployment Configuration
│   ├── docker/                # Dockerfiles for development and production environments
│   └── nginx/                 # Nginx configurations for reverse proxy routing
├── compose.yml                # Production multi-container composition
├── dev.compose.yml            # Development multi-container composition (Vite HMR, volumes)
└── .env.example               # Config template for secret keys and PostgreSQL details
```

---

## 🚀 Installation & Setup

### Prerequisites
*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) (v20.10+)
*   [Node.js](https://nodejs.org/) (v20+) & [pnpm](https://pnpm.io/) (for local frontend dev)
*   [Python](https://www.python.org/) (v3.13+) (for local backend dev)

---

### Quick Start (Docker Compose - Recommended)

The simplest way to spin up the entire application stack is using Docker.

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/IDropCoins/api-security-scanner.git
    cd api-security-scanner
    ```

2.  **Configure Environment Variables**:
    Copy the example environment file:
    ```bash
    cp .env.example .env
    ```
    *Modify `.env` to customize keys and passwords if needed.*

3.  **Run with Docker Compose**:
    *   **Development Mode** (includes frontend hot reloading and local volume mounting):
        ```bash
        docker compose -f dev.compose.yml up --build
        ```
    *   **Production Mode** (optimized production-ready images):
        ```bash
        docker compose -f compose.yml up --build -d
        ```

4.  **Access the Application**:
    *   **Frontend Dashboard**: [http://localhost](http://localhost) (mapped on Port 80)
    *   **Backend API Swagger Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)

---

### Local Development Setup (Manual)

If you prefer to run the applications directly on your host machine without Docker:

#### 1. Setup PostgreSQL Database
Ensure you have a PostgreSQL server running locally, create a database named `apisecurity`, and configure the corresponding credentials in your local `.env` file.

#### 2. Run Backend
1.  Navigate to the backend directory:
    ```bash
    cd backend
    ```
2.  Create and activate a virtual environment:
    ```bash
    python -m venv venv
    .\venv\Scripts\Activate  # On Windows
    source venv/bin/activate  # On Linux/macOS
    ```
3.  Install dependencies:
    ```bash
    pip install -r requirements.txt  # Or install hatchling-based pyproject
    pip install -e .
    ```
4.  Run database migrations:
    ```bash
    alembic upgrade head
    ```
5.  Launch the FastAPI server:
    ```bash
    uvicorn main:app --reload --port 8000
    ```

#### 3. Run Frontend
1.  Navigate to the frontend directory:
    ```bash
    cd frontend
    ```
2.  Install dependencies:
    ```bash
    pnpm install
    ```
3.  Start the Vite dev server:
    ```bash
    pnpm run dev
    ```
4.  Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🔒 Core Security Features

This platform is engineered with built-in defenses to secure the dashboard and backend scanners:
*   **State-of-the-Art Authentication**: Secure login flows utilizing **JSON Web Tokens (JWT)** and password hashing with **bcrypt**.
*   **Granular CORS Controls**: Strict origin restriction rules to protect backend endpoints from Cross-Origin Resource Sharing (CORS) exploits.
*   **Database Security**: Database isolation behind the gateway proxy; scanners run securely in isolated networks.
*   **Input Sanitization**: Extensive request validations powered by **Pydantic** validation models.

---

## 🚀 Future Roadmap

*   **Custom Payload Constructor**: Form builder for constructing tailored security scanning payloads.
*   **CI/CD Pipeline Security Integration**: CLI-based runner to run API security scans inside GitHub Actions pipelines.
*   **Detailed PDF Report Exporter**: Generate recruiter-ready security assessment PDFs directly from the scan results interface.
*   **Scheduled Scans**: Add cron-based scheduling for continuous security monitoring of production APIs.

---

## 👤 Author

*   **Shivay Bajaj**
    *   GitHub: [@IDropCoins](https://github.com/IDropCoins)
