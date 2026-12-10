# API Security Framework

An automated, defensive security assessment framework for REST APIs. It parses an OpenAPI/Swagger specification, discovers endpoints, runs modular checks aligned with the OWASP API Security Top 10 (2023), and produces JSON, HTML, and PDF reports.

> **Authorization required:** Only scan APIs that you own or are explicitly authorized to test. The framework is designed for non-destructive assessment and should be used in a controlled environment.

## Features

- OpenAPI 3.x and Swagger 2.0 specification parsing
- Command-line interface and FastAPI web dashboard
- Asynchronous HTTP scanning with request timeouts and concurrency controls
- Ten OWASP API Security Top 10 (2023) check modules
- Target, scan, and finding persistence with SQLite and SQLAlchemy
- Security scoring and JSON, HTML, and PDF report generation
- Included intentionally vulnerable demo API for local validation
- Pytest unit and integration test suite
- Docker and Docker Compose support

## Technology

Python 3, HTTPX, asyncio, PyYAML, SQLAlchemy, SQLite, FastAPI, Uvicorn, ReportLab, Pytest, and Docker.

## OWASP coverage

| Category | Assessment focus |
|---|---|
| API1 | Broken Object Level Authorization |
| API2 | Broken Authentication |
| API3 | Broken Object Property Level Authorization |
| API4 | Unrestricted Resource Consumption |
| API5 | Broken Function Level Authorization |
| API6 | Unrestricted Access to Sensitive Business Flows |
| API7 | Server-Side Request Forgery |
| API8 | Security Misconfiguration |
| API9 | Improper Inventory Management |
| API10 | Unsafe Consumption of APIs |

Automated checks are indicators, not proof that an API is secure. Findings—especially authorization and business-logic findings—may require manual verification.

## Setup

```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

## Run the vulnerable demo API locally

Terminal 1:

```bash
cd examples/vulnerable-api
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

Terminal 2:

```bash
cd backend
python cli.py add-target --name "Local Vulnerable Demo" --url http://127.0.0.1:8000 --spec ../examples/vulnerable-api/openapi.yaml --authorized
python cli.py list-targets
python cli.py scan --target-id <TARGET_ID> --format all
```

## CLI commands

```bash
python cli.py add-target --name NAME --url URL --spec PATH_OR_URL --authorized
python cli.py list-targets
python cli.py delete-target --target-id ID
python cli.py list-modules
python cli.py scan --target-id ID --format json|html|pdf|all
python cli.py list-scans
python cli.py show-report --scan-id ID --format all
python cli.py dashboard --host 127.0.0.1 --port 8080
```

For authenticated targets, configure the supported authentication type and credential options shown by `python cli.py add-target --help`. Do not commit real API keys, bearer tokens, passwords, or production scan data.

## Web dashboard

```bash
cd backend
python cli.py dashboard
```

Then open http://127.0.0.1:8080.

## Docker

```bash
docker compose up --build asf-dashboard
# Include the demo API:
docker compose --profile demo up --build
```

## Tests

```bash
cd backend
pytest
```

## Safety notes

- Register targets only after confirming ownership or written authorization.
- Do not scan public or third-party systems without permission.
- The default checks are intended to avoid destructive state changes.
- Use conservative request rates and concurrency limits.
- Treat scan output as triage evidence; manually validate findings before remediation decisions.

## Project structure

```text
backend/
  cli.py
  requirements.txt
  app/
    core/
    dashboard/
    database/
    discovery/
    models/
    reporting/
    scanner/
    tests/              # OWASP API1–API10 modules
  tests/                # unit and integration tests
examples/
  vulnerable-api/       # local intentionally vulnerable demo
Dockerfile
docker-compose.yml
```
