# 🍔 Campus Eats — Online Food Ordering System
### Containerization | Kubernetes | Performance Monitoring | Alerting

**Developed by:** Ayush Rao Chaudhary · **Roll No:** `2400291530067` · **Section:** `AIML-A`  
**Branch:** CSE (AI & ML) · **Course:** AI316B — Software Systems Engineering and DevOps  
**Assignment:** End Semester Examination — Set B  
**GitHub:** [Campus Eats](https://github.com/Ask99Ayush/ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY) · **Docker Hub:** [Backend](https://hub.docker.com/r/ask99ayush/food-backend) · [Frontend](https://hub.docker.com/r/ask99ayush/food-frontend)

---

# Table of Contents
1. [Project Overview](#1-project-overview)
2. [Features and Technology Stack](#2-features-and-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Repository Structure](#4-repository-structure)
5. [Prerequisites and Environment](#5-prerequisites-and-environment)
6. [Q1 — Docker](#6-q1--docker)
7. [Q1 — Kubernetes](#7-q1--kubernetes)
8. [API Documentation](#8-api-documentation)
9. [Q2 — Monitoring Architecture, Actuator, Micrometer](#9-q2--monitoring-architecture-actuator-micrometer)
10. [Q2 — Prometheus and PromQL](#10-q2--prometheus-and-promql)
11. [Q2 — Grafana Dashboard and Alerting](#11-q2--grafana-dashboard-and-alerting)
12. [Verification and Testing](#12-verification-and-testing)
13. [Troubleshooting](#13-troubleshooting)
14. [Security Considerations](#14-security-considerations)
15. [Evidence, Deliverables and Submission](#15-evidence-deliverables-and-submission)
16. [Student Information](#16-student-information)

---

# 1. Project Overview

**Campus Eats** is a containerized three-tier Online Food Ordering System built for the AI316B Software Systems Engineering and DevOps examination. Users browse food items, manage an order tray and place demonstration orders. The project demonstrates deployment and observability with Docker, Kubernetes, Prometheus and Grafana.

1. **Frontend:** Angular application served through Nginx.
2. **Backend:** Java Spring Boot REST API.
3. **Database:** MySQL relational database.

The app is containerized with Docker and deployed in a Kubernetes namespace. Spring Boot Actuator and Micrometer expose metrics, Prometheus collects them, and Grafana provides dashboards and alerting.

**Problem statement:** Deployment without containerization and orchestration is inconsistent and hard to maintain, and without monitoring there is no visibility into traffic, API latency, server errors or backend availability. Campus Eats addresses this by combining containerization, orchestration and observability.

**Scope**
- **Q1 — Containerization and Kubernetes:** multi-stage Docker builds, Docker Compose, Docker Hub publishing, namespace/ConfigMap/Secret, MySQL persistent storage, backend and frontend deployments, services, probes and resource limits.
- **Q2 — Monitoring and Alerting:** Actuator, Micrometer registry, HTTP histograms, Prometheus scraping, PromQL queries, Grafana data source, four-panel dashboard, high API latency alert and controlled alert testing.

---

# 2. Features and Technology Stack

| Area | Features |
|---|---|
| Frontend | Responsive UI, menu browsing, order tray, instant demo ordering, API status section, mobile-friendly navigation |
| Backend | REST API, menu and order endpoints, health checks, Actuator health, Prometheus metrics endpoint |
| Database | Relational persistence, Docker volume, Kubernetes PVC |
| DevOps | Multi-stage Dockerfiles, Compose, Docker Hub, Deployments, Services, ConfigMaps, Secrets, probes, resource limits |
| Monitoring | Actuator, Micrometer, Prometheus, PromQL, Grafana dashboards, latency/error/availability monitoring, alerting |

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Frontend | Angular | 18.2 | User interface |
| Web Server | Nginx | 1.27-alpine | Static hosting and reverse proxy |
| Backend | Java / Spring Boot | 17 / 3.3.5 | Runtime and REST API |
| Database | MySQL | 8.0 | Data persistence |
| Build Tool | Maven | 3.9.9 image | Backend build |
| Containerization | Docker | Engine 24+ | Container images |
| Orchestration | Kubernetes | Docker Desktop | Application deployment |
| Monitoring | Prometheus | 2.55.1 | Metrics collection |
| Visualization | Grafana | 11.3.1 | Dashboards and alerting |
| Metrics Library | Micrometer | Spring Boot managed | Instrumentation |

---

# 3. System Architecture

```mermaid
flowchart TB
    USER["User / Browser"]

    subgraph APPLICATION["Campus Eats Application"]
        FRONTEND["Angular 18.2 + Nginx"]
        BACKEND["Spring Boot 3.3.5"]
        DATABASE["MySQL 8.0"]
        STORAGE[("Persistent Storage")]

        FRONTEND -->|"REST API"| BACKEND
        BACKEND -->|"JDBC"| DATABASE
        DATABASE --- STORAGE
    end

    subgraph MONITORING["Monitoring Stack"]
        PROMETHEUS["Prometheus 2.55.1"]
        GRAFANA["Grafana 11.3.1"]

        PROMETHEUS --> GRAFANA
    end

    USER --> FRONTEND
    PROMETHEUS -->|"Scrapes Actuator Metrics"| BACKEND
```

- **Frontend:** Angular provides the UI; Nginx serves static files and forwards API and Actuator requests to the backend.
- **Backend:** Spring Boot handles API requests and communicates with MySQL.
- **Database:** MySQL stores data on persistent storage.
- **Monitoring:** Prometheus scrapes backend metrics; Grafana queries Prometheus, visualizes metrics and evaluates alert rules.

**Request flow:** browser → Nginx serves Angular → frontend calls API → Nginx forwards to Spring Boot → backend uses MySQL as needed → response returns to the frontend.

**Monitoring flow:** Spring Boot generates metrics → Micrometer exposes Prometheus format → Prometheus scrapes every 15s and stores time series → Grafana queries with PromQL, shows panels and evaluates alerts.

---

# 4. Repository Structure

```text
ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY/
├── backend/          # src/main/{java,resources/application.properties}, pom.xml, Dockerfile, .dockerignore
├── frontend/         # src/, package.json, angular.json, Dockerfile, nginx.conf
├── k8s/
│   ├── 00-namespace.yaml        ├── 04-database.yaml
│   ├── 01-configmap.yaml        ├── 05-backend.yaml
│   ├── 02-secret.yaml           ├── 06-frontend.yaml
│   ├── 03-database-pvc.yaml     ├── 07-ingress.yaml
│   └── monitoring/
│       ├── prometheus-config.yaml, prometheus-deployment.yaml, prometheus-service.yaml
│       └── grafana-deployment.yaml, grafana-alerting-configmap.yaml
├── prometheus/prometheus.yml
├── grafana/
│   ├── dashboards/food-ordering-performance.json
│   └── provisioning/{datasources,dashboards,alerting}/
├── .env.example, .gitignore, docker-compose.yml, README.md
└── SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf
```

---

# 5. Prerequisites and Environment

Required: Docker Engine, Docker Compose v2, Kubernetes, `kubectl`, a Docker Hub account and `curl`.

```bash
docker --version && docker compose version
kubectl version --client && kubectl cluster-info
cp .env.example .env
```

| Variable | Default | Description |
|---|---|---|
| `MYSQL_HOST` / `MYSQL_PORT` | `mysql` / `3306` | Database host and port |
| `MYSQL_DATABASE` | `food` | Database name |
| `MYSQL_USER` / `MYSQL_PASSWORD` | `food` / `change-me` | Database credentials |
| `MYSQL_ROOT_PASSWORD` | `change-root-me` | MySQL root password |
| `BACKEND_PORT` / `FRONTEND_PORT` | `8080` / `80` | Application ports |
| `DOCKER_REGISTRY` | `your-dockerhub-username` | Image registry |
| `BACKEND_IMAGE` / `FRONTEND_IMAGE` | `food-backend` / `food-frontend` | Image names |
| `IMAGE_TAG` | `1.0.0` | Image tag |
| `GF_SECURITY_ADMIN_USER` / `_PASSWORD` | `admin` / `change-me-grafana` | Grafana credentials |

**Important:** Replace example credentials with strong values before deployment. Do not commit `.env` to GitHub.

---

# 6. Q1 — Docker

Multi-stage builds separate build-time from runtime dependencies.

**Backend:** build `maven:3.9.9-eclipse-temurin-17-alpine`, runtime `eclipse-temurin:17-jre-alpine`, non-root user (UID `10001`), health check using BusyBox `wget`.  
**Frontend:** build `node:22-alpine`, runtime `nginx:1.27-alpine`, Angular production build, Nginx static hosting and reverse proxy.

```bash
docker build --no-cache -t ask99ayush/food-backend:1.0.0 ./backend
docker build --no-cache -t ask99ayush/food-frontend:1.0.0 ./frontend
docker images        # expect ask99ayush/food-backend:1.0.0 and ask99ayush/food-frontend:1.0.0
```

## Docker Compose

Compose manages frontend, backend, MySQL, persistence, connectivity and environment configuration.

```bash
docker compose config          # validate
docker compose up -d           # start
docker compose ps              # status
docker compose logs [backend|frontend|mysql]
docker compose down            # stop (mysql_data volume is preserved)
```

## Docker Hub Publishing

```bash
docker login
docker push ask99ayush/food-backend:1.0.0
docker push ask99ayush/food-frontend:1.0.0
```

---

# 7. Q1 — Kubernetes

All resources run in the namespace `food-ordering`: Namespace, ConfigMap, Secret, Deployments (frontend, backend, MySQL, Prometheus, Grafana), Services, PersistentVolumeClaim and Ingress. Internal DNS follows `<service>.food-ordering.svc.cluster.local` (`frontend`, `backend`, `mysql`, `prometheus`, `grafana`).

## Deployment Steps

```bash
# 1. Namespace
kubectl apply -f k8s/00-namespace.yaml

# 2. Grafana secret
kubectl create secret generic grafana-secret \
  -n food-ordering \
  --from-literal=GF_SECURITY_ADMIN_USER="$(grep '^GF_SECURITY_ADMIN_USER=' .env | cut -d= -f2-)" \
  --from-literal=GF_SECURITY_ADMIN_PASSWORD="$(grep '^GF_SECURITY_ADMIN_PASSWORD=' .env | cut -d= -f2-)" \
  --dry-run=client -o yaml | kubectl apply -f -

# 3. Application resources
kubectl apply -f k8s/

# 4. Monitoring resources
kubectl apply -f k8s/monitoring/

# 5. Verify
kubectl get all -n food-ordering
kubectl get pods -n food-ordering -o wide
kubectl get svc,pvc,configmaps -n food-ordering
```

## Services and Access

| Service | Type | Port |
|---|---|---|
| Frontend | NodePort | `80:30080` |
| Backend | ClusterIP | `8080` |
| MySQL | ClusterIP | `3306` (internal only) |
| Prometheus | ClusterIP | `9090` |
| Grafana | ClusterIP | `3000` |

Use port-forwarding (one terminal each):

```bash
kubectl port-forward -n food-ordering svc/frontend   18000:80     # http://localhost:18000
kubectl port-forward -n food-ordering svc/backend    18080:8080   # http://localhost:18080
kubectl port-forward -n food-ordering svc/prometheus 19090:9090   # http://localhost:19090
kubectl port-forward -n food-ordering svc/grafana    13000:3000   # http://localhost:13000
```

## Q1 Implementation Summary

- **Docker:** multi-stage Dockerfiles, separate runtimes, non-root backend, Nginx frontend, Compose.
- **Kubernetes:** namespace, ConfigMap, database Secret, MySQL PVC and deployment, backend/frontend deployments, services, probes (`/health`), `runAsNonRoot`, requests and limits.

| Component | CPU Request / Limit | Memory Request / Limit |
|---|---|---|
| Backend | `200m` / `500m` | `256Mi` / `512Mi` |
| Frontend | `50m` / `200m` | `64Mi` / `128Mi` |

| Database | Configuration |
|---|---|
| Engine / PVC | MySQL 8.0 / `mysql-pvc` |
| Capacity / Access | `2Gi` / `ReadWriteOnce` |

**Outcome:** frontend, backend and database are containerized and deployed on Kubernetes, with monitoring in the same namespace.

---

# 8. API Documentation

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/menu` | Retrieves food menu |
| POST | `/api/orders` | Creates an order |
| GET | `/api/health` | Application health |
| GET | `/health` | Backend health check |
| GET | `/actuator/health` | Actuator health |
| GET | `/actuator/info` | Application information |
| GET | `/actuator/prometheus` | Prometheus metrics |

```bash
curl http://localhost:18000/api/menu
curl http://localhost:18080/health
curl http://localhost:18080/actuator/health
curl http://localhost:18080/actuator/prometheus
curl -X POST http://localhost:18000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
```

---

# 9. Q2 — Monitoring Architecture, Actuator, Micrometer

```mermaid
flowchart LR
    APP["Spring Boot Backend"] --> ACT["Spring Boot Actuator"]
    ACT --> MIC["Micrometer Prometheus Registry"]
    MIC -->|"Metrics Endpoint"| PROM["Prometheus"]
    PROM --> QUERY["PromQL"]
    QUERY --> GRAF["Grafana Dashboard"]
    QUERY --> ALERT["Grafana Alerting"]
```

**Tracked:** HTTP request rate, P95 response latency, HTTP 5xx error rate, backend target availability.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

Endpoints: `/actuator/prometheus`, `/actuator/health`, `/actuator/info`. Sensitive endpoints (`env`, `configprops`) are not exposed. **SLO buckets:** `100ms`, `250ms`, `500ms`, `1s`, `2s`, `5s`.

| Metric | Description |
|---|---|
| `http_server_requests_seconds_count` | Number of HTTP requests |
| `http_server_requests_seconds_sum` | Total request duration |
| `http_server_requests_seconds_bucket` | Histogram bucket counts |

```bash
curl -s http://localhost:18080/actuator/prometheus | grep http_server_requests_seconds
```

---

# 10. Q2 — Prometheus and PromQL

Files: `prometheus/prometheus.yml`, `k8s/monitoring/prometheus-{config,deployment,service}.yaml`.

| Parameter | Value |
|---|---|
| Job Name | `food-backend` |
| Scrape Interval | `15s` |
| Metrics Path | `/actuator/prometheus` |
| Target | `backend.food-ordering.svc.cluster.local:8080` |

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: food-backend
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - backend.food-ordering.svc.cluster.local:8080
```

Verify at http://localhost:19090/targets (`food-backend` should be `UP`) or `curl -s http://localhost:19090/api/v1/targets`.

## Query 1 — HTTP Request Rate

```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

Total request rate over five minutes (`rate()` = per-second increase, `sum()` aggregates series). **Verified:** `0.3053 requests/second`.

## Query 2 — P95 HTTP Response Latency

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

`rate()` computes bucket rates, `sum by (le)` aggregates buckets, `histogram_quantile(0.95, ...)` yields P95. **Verified:** `0.0290 seconds`.

## Query 3 — HTTP 5xx Error Rate

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

`status=~"5.."` selects 5xx codes. With no errors the result may be empty, so the dashboard appends `or vector(0)` to display zero:

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)
```

---

# 11. Q2 — Grafana Dashboard and Alerting

**Version:** `11.3.1` · **Access:** http://localhost:13000 (credentials from environment and Kubernetes Secret)  
**Data source:** `http://prometheus:9090` (internal service), UID `prometheus`

```text
grafana/provisioning/
├── datasources/datasource.yaml
├── dashboards/dashboards.yaml
└── alerting/alert-rules.yaml
```

The Grafana deployment and alert configuration live under `k8s/monitoring/`.

## Dashboard — `Food Ordering Application Performance`

JSON: `grafana/dashboards/food-ordering-performance.json`

| Panel | Unit | Query |
|---|---|---|
| 1. HTTP Request Rate | req/s | `sum(rate(http_server_requests_seconds_count[5m]))` |
| 2. P95 HTTP Response Latency | seconds | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` |
| 3. HTTP 5xx Response Rate | req/s | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)` |
| 4. Backend Pod Availability | 1 = UP, 0 = DOWN | `up{job="food-backend"}` |

Panel 3 at zero means no 5xx errors in the window. Panel 4 uses Prometheus target health because `kube-state-metrics` is not installed.

## Alerting — `Food Ordering High API Latency`

| Setting | Value |
|---|---|
| Evaluation Interval | `30s` |
| Pending Duration | `2m` |
| No Data State | `OK` |
| Request Rate Threshold | `0.01 req/s` |
| P95 Latency Threshold | `1 second` |

```text
$A > 0.01 && $B > 1
```

`$A` is request rate, `$B` is P95 latency. The alert fires only when traffic exceeds `0.01 req/s` **and** P95 latency exceeds one second for two minutes, avoiding alerts from brief spikes and idle traffic. Files: `grafana/provisioning/alerting/alert-rules.yaml`, `k8s/monitoring/grafana-alerting-configmap.yaml`.

**Controlled alert testing:** a temporary rule using `$B > 0.001` was used while generating requests through `/api/menu`. The lifecycle `Normal → Pending → Firing` was verified, then the temporary rule was deleted and the production alert stayed `Normal`.

## Q2 Implementation Summary

| Component | Implementation | Verified Observation |
|---|---|---|
| Actuator / Micrometer | Health, info, Prometheus endpoints; HTTP histograms | Metrics exposed |
| Prometheus | 15s scrape interval | Backend target `UP` |
| PromQL | Three performance queries | `0.3053 req/s`, P95 `0.0290 s`, 5xx zero |
| Grafana | Data source and four-panel dashboard | Connected |
| Alerting | High API latency rule | Normal → Pending → Firing |

These are observed values from the documented verification session, not guaranteed performance values.

---

# 12. Verification and Testing

```bash
kubectl get pods -n food-ordering -o wide
kubectl get svc,pvc -n food-ordering
kubectl get all -n food-ordering
curl -i http://localhost:18080/health
curl -s http://localhost:18080/actuator/prometheus | head -n 15
curl -s http://localhost:18000/api/menu
curl -s -X POST http://localhost:18000/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
curl -s http://localhost:19090/api/v1/targets
docker compose ps
```

**Implemented and verified:** Docker multi-stage builds, Compose orchestration, MySQL persistence configuration, Kubernetes application and monitoring deployment (five pods running), Actuator metrics, HTTP histogram buckets, Prometheus target availability, three PromQL queries, Grafana data source, four-panel dashboard, controlled alert firing and restoration.

**Configured but not verified:** Kubernetes Ingress (no Ingress controller verified on Docker Desktop) and pod-level metrics via `kube-state-metrics` (not installed).

---

# 13. Troubleshooting

| # | Issue | Cause | Solution |
|---|---|---|---|
| 1 | Maven HTTP 429 during Docker build | Maven Central rate-limiting | Retry the backend build after the limit clears |
| 2 | Frontend NodePort not accessible | NodePort unreachable from host | Use port-forwarding |
| 3 | Port forwarding disconnects | Pod restarted or process ended | Restart the port-forward command |
| 4 | P95 query shows no data | Too few histogram samples | Generate traffic for 30+ seconds (multiple 15s scrapes) |
| 5 | Backend pod not running | See status and logs | Commands below |
| 6 | Prometheus target down | Service or endpoint issue | Commands below |
| 7 | Grafana dashboard has no data | Data source, connectivity, query or time range | Checklist below |

```bash
docker build -t ask99ayush/food-backend:1.0.0 ./backend            # issue 1
kubectl port-forward -n food-ordering svc/frontend 18000:80        # issue 2
kubectl get pods -n food-ordering                                  # issue 5
kubectl logs deployment/backend -n food-ordering                   # issue 5
kubectl logs deployment/prometheus -n food-ordering                # issue 6
kubectl get svc backend -n food-ordering                           # issue 6
```

Kubernetes and Compose already apply the histogram configuration through `SPRING_APPLICATION_JSON`. **Issue 7 checklist:** Grafana data source configuration, Prometheus connectivity, Prometheus target status, PromQL validity, metric availability in the selected time range.

---

# 14. Security Considerations

- Database credentials are externalized; Kubernetes Secrets hold sensitive configuration.
- `.env` is excluded from Git through `.gitignore`.
- The backend container runs as a non-root user.
- Sensitive Actuator endpoints are not exposed.
- Components communicate through Kubernetes services.
- Grafana credentials come from environment configuration and a Kubernetes Secret.

**Production consideration:** Kubernetes Secrets need access controls and encryption-at-rest. Replace example credentials before production use.

---

# 15. Evidence, Deliverables and Submission

Final report: [`SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf`](./SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf). PNG screenshots can go in a `screenshots/` directory.

| No. | Screenshot | Evidence |
|---:|---|---|
| 1 | Actuator Prometheus endpoint | Backend metrics |
| 2 | Prometheus Targets | Backend target UP |
| 3–5 | PromQL Queries 1–3 | Request rate, P95 latency, 5xx rate |
| 6 | Grafana Data Source | Prometheus connection |
| 7 | Grafana Dashboard | Four monitoring panels |
| 8 | Alert Configuration | Alert threshold |
| 9 | Alert Firing Test | Normal, Pending and Firing |
| 10 | Kubernetes Resources | Application deployment |

**Deliverables**
- **Application:** Angular frontend, Spring Boot backend, MySQL database, REST API.
- **Containerization:** Dockerfiles, Compose configuration, Docker Hub images.
- **Kubernetes:** namespace, ConfigMap, Secret, PVC, deployments, services, monitoring deployments.
- **Monitoring:** Actuator, Micrometer registry, Prometheus configuration, PromQL queries, Grafana data source, dashboard and alert rule.
- **Documentation:** README, examination report PDF, deployment and verification instructions.

## GitHub Submission

- [Student repository](https://github.com/Ask99Ayush/ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY)
- [Instructor repository — SSED-ESE-Set-B](https://github.com/atindeRR/SSED-ESE-Set-B)

```bash
git status
git add README.md
git commit -m "docs: expand Campus Eats Q1 and Q2 documentation"
git push origin master
```

**Pull Request:** open a PR from the student repository's `master` branch to the instructor repository's `master` branch, including student name, roll number, course code, project description, deployment details and examination evidence.

---

# 16. Student Information

| Field | Details |
|---|---|
| Student Name | Ayush Rao Chaudhary |
| Roll Number | `2400291530067` |
| Branch / Section | CSE (AI & ML) / `AIML-A` |
| Course | `AI316B` — Software Systems Engineering and DevOps |
| Examination | End Semester Examination, Set B |
| Project Title | Campus Eats — Online Food Ordering System |

**Acknowledgement:** This project applies software engineering and DevOps practices to a practical food ordering application, combining development, database integration, containerization, Kubernetes orchestration, monitoring and alerting.

---

<div align="center">

### Campus Eats

**Built with Angular, Spring Boot, MySQL, Docker, Kubernetes, Prometheus and Grafana.**

**Developed by Ayush Rao Chaudhary** · CSE (AI & ML) | KIET Group of Institutions

**AI316B — Software Systems Engineering and DevOps**

</div>
