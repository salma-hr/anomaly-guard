# anomaly-guard

> Real-time anomaly detection platform for industrial sensor data: streaming ingestion, ML-based detection, alerting, a live dashboard, and a secured, containerized, CI/CD-deployed architecture.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
<!-- Add once the pipeline exists: ![CI](https://github.com/salma-hr/anomaly-guard/actions/workflows/ci.yml/badge.svg) -->

**Live demo:** _coming soon_ · **Demo video:** _coming soon_

---

## Overview

Machines and sensors continuously produce measurements (temperature, vibration, pressure, current). A drift or failure detected too late means downtime and cost.

**anomaly-guard** ingests sensor readings as a stream, scores each reading or time window with a machine-learning model, raises alerts when the score crosses a configurable threshold, and shows machine health and alerts in a web dashboard. It is designed as a set of independent services that can be deployed and scaled separately.

The project builds on an Isolation Forest anomaly-detection microservice originally developed for an industrial quality-management platform, and extends it into a complete, deployable, end-to-end system.

## Features

- Streaming ingestion of sensor readings with validation and cleaning
- Anomaly scoring with a machine-learning model served through a REST API
- Configurable alert thresholds and an alert lifecycle (new, in progress, resolved, false alarm)
- Live dashboard with machine status and sensor curves
- JWT authentication with role-based access control (admin, site manager, technician, data scientist)
- Model explainability: per-sensor contribution to an anomaly score (SHAP)
- Experiment tracking and model versioning (MLflow)
- Monitoring with Prometheus and Grafana
- One-command local setup with Docker Compose, automated tests and CI/CD with GitHub Actions

> Features are being built in phases. See the [Roadmap](#roadmap) for the current status.

## Architecture

```mermaid
flowchart LR
    SIM[Sensor simulator] --> BUS[(Message broker)]
    BUS --> ING[Ingestion service]
    ING --> TS[(Time-series DB)]
    ING --> ML[ML detection service<br/>FastAPI]
    ML --> ALR[Alert service]
    ALR --> API[Core API<br/>Spring Boot]
    API --> PG[(PostgreSQL)]
    API --> UI[React dashboard]
    MON[Prometheus + Grafana] -.-> ING
    MON -.-> ML
    MON -.-> API
```

The first version connects the simulator directly to the detection service. The message broker is introduced once the end-to-end flow works.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Core API | Spring Boot, Spring Security, JWT |
| ML service | Python, FastAPI, scikit-learn, SHAP |
| Model tracking | MLflow |
| Messaging | Kafka or RabbitMQ |
| Databases | PostgreSQL, TimescaleDB or InfluxDB |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus, Grafana |

## Getting started

### Prerequisites

- Docker and Docker Compose
- Git

### Run locally

```bash
git clone https://github.com/salma-hr/anomaly-guard.git
cd anomaly-guard
cp .env.example .env      # adjust the values, never commit real secrets
docker compose up --build
```

Once the services are up:

| Service | URL |
|---|---|
| Dashboard | http://localhost:3000 |
| Core API docs (OpenAPI) | http://localhost:8080/swagger-ui.html |
| ML service docs | http://localhost:8000/docs |
| Grafana | http://localhost:3001 |

> Ports and commands will be updated as the services are implemented.

### Run the tests

```bash
# ML service
cd services/ml-service && pytest

# Core API
cd services/core-api && ./mvnw test

# Frontend
cd frontend && npm test
```

## Project structure

```
anomaly-guard/
├── services/
│   ├── core-api/          # Spring Boot: auth, roles, data access
│   ├── ml-service/        # FastAPI: anomaly scoring
│   ├── ingestion/         # Validation and storage of readings
│   └── alerts/            # Thresholds, alert lifecycle, notifications
├── frontend/              # React dashboard
├── simulator/             # Sensor data generator with injected anomalies
├── notebooks/             # Data exploration and model comparison
├── monitoring/            # Prometheus and Grafana configuration
├── docs/                  # Architecture diagrams, security audit, reports
├── .github/workflows/     # CI/CD pipelines
├── docker-compose.yml
└── README.md
```

## Machine learning

- **Data:** a public industrial maintenance dataset (for example NASA C-MAPSS) or simulated sensor data with labeled anomalies
- **Models compared:** Isolation Forest (baseline), One-Class SVM, and an autoencoder or LSTM if time allows
- **Metrics:** precision, recall, F1-score, false-alarm rate, detection delay
- **Explainability:** SHAP values shown in the alert details

Results and model comparison will be documented in `notebooks/` and `docs/`.

## Security

- JWT authentication with short-lived tokens and hashed passwords
- Role-based access control scoped by site and machine
- Input validation on the API and the ingestion service
- HTTPS in production, secrets kept out of the repository
- Dependency and container image scanning in the CI pipeline
- OWASP Top 10 audit of the platform, with findings and fixes documented in `docs/`

## Roadmap

- [ ] Phase 1: scoping, architecture diagram, dataset choice
- [ ] Phase 2: repository, Docker Compose, basic CI, databases, authentication
- [ ] Phase 3: data exploration, model training, FastAPI scoring service
- [ ] Phase 4: streaming ingestion and alert service
- [ ] Phase 5: dashboard (live monitoring, alert management, PDF reports)
- [ ] Phase 6: security hardening and OWASP audit
- [ ] Phase 7: cloud deployment, HTTPS, monitoring, load test
- [ ] Phase 8: documentation and demo video

## Screenshots

_Add dashboard screenshots here once the interface is available._

## Author

**Salma Hrabi**
[GitHub](https://github.com/salma-hr) · hrabisalma9@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
