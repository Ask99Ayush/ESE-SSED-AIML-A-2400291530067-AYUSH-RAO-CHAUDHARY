<div align="center">

# Campus Eats — Online Food Ordering System

**Containerization, Kubernetes Deployment, Performance Monitoring and Alerting** (`AI316B` — Set B)

![Angular](https://img.shields.io/badge/Angular-18.2-DD0031?style=flat-square&logo=angular&logoColor=white) ![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-food--ordering-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-v2.55.1-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-11.3.1-F46800?style=flat-square&logo=grafana&logoColor=white)

**Ayush Rao Chaudhary** (`2400291530067`) • CSE (AI & ML) `AIML-A` • [GitHub](https://github.com/Ask99Ayush/ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY) • [Backend Image](https://hub.docker.com/r/ask99ayush/food-backend) • [Frontend Image](https://hub.docker.com/r/ask99ayush/food-frontend)

</div>

## Table of Contents

[1. Overview](#1-project-overview) • [2. Objectives](#2-objectives) • [3. Features](#3-key-features) • [4. Stack](#4-technology-stack) • [5. Architecture](#5-system-architecture) • [6. Structure](#6-repository-structure) • [7. Prerequisites](#7-prerequisites) • [8. Env Config](#8-environment-configuration) • [9. Docker](#9-docker-containerization) • [10. Docker Hub](#10-docker-hub-publishing) • [11. Kubernetes](#11-kubernetes-deployment) • [12. Access](#12-application-access) • [13. API](#13-api-endpoints) • [14. Q1 Summary](#14-q1--containerization-and-kubernetes-deployment) • [15. Q2 Summary](#15-q2--performance-monitoring-and-alerting) • [16. Actuator](#16-spring-boot-actuator) • [17. Prometheus](#17-prometheus-configuration) • [18. PromQL](#18-promql-queries) • [19. Dashboard](#19-grafana-dashboard) • [20. Alerting](#20-grafana-alerting) • [21. Verification](#21-verification-and-testing) • [22. Troubleshooting](#22-troubleshooting) • [23. Evidence](#23-screenshots-and-evidence) • [24. Submission](#24-github-submission) • [25. Student Info](#25-student-information)

## 1. Project Overview
**Campus Eats** is a containerized three-tier Online Food Ordering System built for the **AI316B Software Systems Engineering and DevOps (Set B)** examination. Users browse a menu, manage an order tray or place instant demo orders, and inspect backend health, backed by full Docker/Kubernetes orchestration (Q1) and Prometheus/Grafana observability with latency alerting (Q2).

## 2. Objectives
- Isolate build and runtime stages via multi-stage Dockerfiles (`food-backend`, `food-frontend`) with non-root backend execution.
- Externalize database and monitoring credentials using `.env`, Kubernetes ConfigMaps, and Secrets.
- Deploy Angular, Spring Boot, and persistent MySQL 8.0 inside Kubernetes namespace `food-ordering` with probes and resource limits.
- Expose Spring Boot Prometheus metrics/histograms, scrape via Prometheus, visualize in Grafana, and alert on P95 latency > `1s`.

## 3. Key Features
- **Angular 18.2 UI:** Responsive Campus Eats navbar (`Menu`, `Order Tray`, `API Status`), mobile menu, instant order & tray checkout.
- **Nginx Reverse Proxy:** Serves `dist/food-ui/browser` on `:80` with SPA fallback and proxies `/api/` and `/actuator/` to `backend:8080`.
- **Spring Boot 3.3.5 API:** REST endpoints (`/api/menu`, `/api/orders`, `/api/health`, `/health`) plus Actuator `/actuator/prometheus`.
- **Persistence & Observability:** MySQL `mysql_data` / `mysql-pvc` (`2Gi`) plus declarative Prometheus and Grafana provisioning.

## 4. Technology Stack
| Layer | Stack / Tag | Role |
|---|---|---|
| Frontend | Angular `18.2`, `nginx:1.27-alpine` | Standalone SPA (`dist/food-ui/browser`) & reverse proxy (`:80`) |
| Backend | Java `17`, Spring Boot `3.3.5` | REST API (`edu.lab:food-api:1.0.0`), JDBC, Actuator & Micrometer (`:8080`) |
| Database | `mysql:8.0` | Relational storage (`food` DB) with persistent volume (`:3306`) |
| Orchestration | Docker Compose, Kubernetes | `food-ordering` namespace (`docker-desktop` context) |
| Monitoring | `prom/prometheus:v2.55.1`, `grafana/grafana:11.3.1` | 15s scraping, PromQL, 4-panel dashboard, 30s latency alert |

## 5. System Architecture
```mermaid
flowchart LR
    U["Browser"] -->|"HTTP :80 / :18000 / :30080"| FE["Nginx + Angular 18.2 (frontend:80)"]
    FE -->|"/api/ & /actuator/"| BE["Spring Boot 3.3.5 (backend:8080)"]
    BE -->|"JDBC :3306"| DB["MySQL 8.0 (mysql:3306/food)"]
    DB --- PVC["Volume (mysql_data / mysql-pvc)"]
    PROM["Prometheus v2.55.1 (:9090)"] -->|"Scrape /actuator/prometheus (15s)"| BE
    GRAF["Grafana 11.3.1 (:3000)"] -->|"PromQL + Alerts (30s)"| PROM
```
Browser requests use relative paths (`/api/...`); Nginx routes them over internal Docker/K8s DNS (`http://backend:8080`).

## 6. Repository Structure
| Path | Contents |
|---|---|
| [`backend/`](./backend/pom.xml) | Spring Boot 3.3.5 source, [`Dockerfile`](./backend/Dockerfile), [`.dockerignore`](./backend/.dockerignore), [`application.properties`](./backend/src/main/resources/application.properties) |
| [`frontend/`](./frontend/package.json) | Angular 18.2 app, [`Dockerfile`](./frontend/Dockerfile), [`nginx.conf`](./frontend/nginx.conf), [`angular.json`](./frontend/angular.json) |
| [`k8s/`](./k8s/00-namespace.yaml) | Q1 manifests (`00-namespace.yaml`–`07-ingress.yaml`) & [`k8s/monitoring/`](./k8s/monitoring/prometheus-deployment.yaml) |
| [`prometheus/`](./prometheus/prometheus.yml) | Prometheus scrape config (`job_name: food-backend`) |
| [`grafana/`](./grafana/dashboards/food-ordering-performance.json) | Exported dashboard JSON & provisioning (`datasources`, `dashboards`, `alerting`) |
| Root | [`.env.example`](./.env.example), [`.gitignore`](./.gitignore), [`docker-compose.yml`](./docker-compose.yml), [`SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf`](./SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf) |

## 7. Prerequisites
Docker Engine `24+` with Compose v2 (`docker compose`), Kubernetes (`docker-desktop`, Minikube, or Kind), `kubectl`, Docker Hub account, and `curl`.

## 8. Environment Configuration
Copy [`.env.example`](./.env.example) to `.env` (git-ignored via [`.gitignore`](./.gitignore); never commit secrets):
```bash
cp .env.example .env
```
| Variables | Template Defaults | Purpose |
|---|---|---|
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER` | `mysql`, `3306`, `food`, `food` | Database connection details |
| `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | `change-me`, `change-root-me` | MySQL credentials (set strong values in `.env`) |
| `BACKEND_PORT`, `FRONTEND_PORT` | `8080`, `80` | Compose host port mappings |
| `DOCKER_REGISTRY`, `BACKEND_IMAGE`, `FRONTEND_IMAGE`, `IMAGE_TAG` | `your-dockerhub-username`, `food-backend`, `food-frontend`, `1.0.0` | Registry & tagging metadata |
| `GF_SECURITY_ADMIN_USER`, `GF_SECURITY_ADMIN_PASSWORD` | `admin`, `change-me-grafana` | Grafana admin credentials for `grafana-secret` |

> **Frontend Lockfile Note:** `frontend/` has no `package-lock.json`; [`frontend/Dockerfile`](./frontend/Dockerfile) uses `npm ci` when present and falls back to `npm install --no-audit --no-fund`.

## 9. Docker Containerization
```bash
docker build --no-cache -t ask99ayush/food-backend:1.0.0 ./backend
docker build --no-cache -t ask99ayush/food-frontend:1.0.0 ./frontend
docker compose config && docker compose up -d
docker compose ps && docker compose down   # preserves mysql_data volume
```

## 10. Docker Hub Publishing
Published images: `ask99ayush/food-backend:1.0.0` and `ask99ayush/food-frontend:1.0.0`.
```bash
docker login
docker push ask99ayush/food-backend:1.0.0 && docker push ask99ayush/food-frontend:1.0.0
```

## 11. Kubernetes Deployment
```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic grafana-secret -n food-ordering \
  --from-literal=GF_SECURITY_ADMIN_USER="$(grep '^GF_SECURITY_ADMIN_USER=' .env | cut -d= -f2-)" \
  --from-literal=GF_SECURITY_ADMIN_PASSWORD="$(grep '^GF_SECURITY_ADMIN_PASSWORD=' .env | cut -d= -f2-)" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f k8s/ && kubectl apply -f k8s/monitoring/
kubectl get all,pvc,configmaps -n food-ordering
```

## 12. Application Access
| Service | In-Cluster DNS | K8s Type | Port-Forward Command | Host URL |
|---|---|---|---|---|
| Frontend | `frontend.food-ordering.svc.cluster.local:80` | `NodePort` (`30080`) | `kubectl port-forward -n food-ordering svc/frontend 18000:80` | `http://localhost:18000` |
| Backend | `backend.food-ordering.svc.cluster.local:8080` | `ClusterIP` (`8080`) | `kubectl port-forward -n food-ordering svc/backend 18080:8080` | `http://localhost:18080` |
| MySQL | `mysql.food-ordering.svc.cluster.local:3306` | `ClusterIP` (`3306`) | Internal only | — |
| Prometheus | `prometheus.food-ordering.svc.cluster.local:9090` | `ClusterIP` (`9090`) | `kubectl port-forward -n food-ordering svc/prometheus 19090:9090` | `http://localhost:19090` |
| Grafana | `grafana.food-ordering.svc.cluster.local:3000` | `ClusterIP` (`3000`) | `kubectl port-forward -n food-ordering svc/grafana 13000:3000` | `http://localhost:13000` |

## 13. API Endpoints
Defined in [`MenuController.java`](./backend/src/main/java/edu/lab/food/MenuController.java) and [`application.properties`](./backend/src/main/resources/application.properties):
`GET /api/menu`, `POST /api/orders`, `GET /api/health`, `GET /health`, `GET /actuator/health`, `GET /actuator/info`, `GET /actuator/prometheus`.

## 14. Q1 — Containerization and Kubernetes Deployment
- **Dockerfiles:** [`backend/Dockerfile`](./backend/Dockerfile) (`maven:3.9.9-eclipse-temurin-17-alpine` -> `eclipse-temurin:17-jre-alpine`, UID `10001`, BusyBox `wget` healthcheck); [`frontend/Dockerfile`](./frontend/Dockerfile) (`node:22-alpine` -> `nginx:1.27-alpine`).
- **Kubernetes (`food-ordering`):** [`00-namespace.yaml`](./k8s/00-namespace.yaml), [`01-configmap.yaml`](./k8s/01-configmap.yaml) (`food-config`), [`02-secret.yaml`](./k8s/02-secret.yaml) (`food-secret`), [`03-database-pvc.yaml`](./k8s/03-database-pvc.yaml) (`mysql-pvc` `2Gi` RWO), [`04-database.yaml`](./k8s/04-database.yaml), [`05-backend.yaml`](./k8s/05-backend.yaml) (`runAsNonRoot`, `/health` probes, CPU `200m`–`500m`, Mem `256Mi`–`512Mi`), [`06-frontend.yaml`](./k8s/06-frontend.yaml) (NodePort `30080`, CPU `50m`–`200m`, Mem `64Mi`–`128Mi`), [`07-ingress.yaml`](./k8s/07-ingress.yaml) (`/api` & `/`).

## 15. Q2 — Performance Monitoring and Alerting
In-cluster Prometheus scrapes `backend.food-ordering.svc.cluster.local:8080/actuator/prometheus` every `15s`; Grafana (`uid: prometheus`) visualizes all 4 panels and evaluates `Food Ordering High API Latency` every `30s`.

## 16. Spring Boot Actuator
[`pom.xml`](./backend/pom.xml) includes `spring-boot-starter-actuator` and `micrometer-registry-prometheus`. [`application.properties`](./backend/src/main/resources/application.properties) and `SPRING_APPLICATION_JSON` in [`01-configmap.yaml`](./k8s/01-configmap.yaml) expose `health,info,prometheus` and enable `percentiles-histogram.http.server.requests=true` (`slo: 100ms,250ms,500ms,1s,2s,5s`) to emit `http_server_requests_seconds_{count,sum,bucket}` without exposing `env` or `configprops`.

## 17. Prometheus Configuration
Configured in [`prometheus.yml`](./prometheus/prometheus.yml) and [`prometheus-config.yaml`](./k8s/monitoring/prometheus-config.yaml) with `scrape_interval: 15s`, `job_name: food-backend`, `metrics_path: /actuator/prometheus`, and target `backend.food-ordering.svc.cluster.local:8080`, deployed via [`prometheus-deployment.yaml`](./k8s/monitoring/prometheus-deployment.yaml) and [`prometheus-service.yaml`](./k8s/monitoring/prometheus-service.yaml).

## 18. PromQL Queries
| Query | PromQL Expression | Purpose & Observed Result |
|---|---|---|
| Query 1 (Req Rate) | `sum(rate(http_server_requests_seconds_count[5m]))` | Total HTTP req/s over 5m (verified: `0.3053 req/s`) |
| Query 2 (P95 Latency) | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` | 95th percentile latency in seconds (verified: `0.0290 s`) |
| Query 3 (5xx Rate) | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))` | HTTP 5xx errors/s (`[]` when 0 errors; Panel 3 adds `or vector(0)` -> `0`) |

## 19. Grafana Dashboard
- **Dashboard:** `Food Ordering Application Performance` ([`grafana/dashboards/food-ordering-performance.json`](./grafana/dashboards/food-ordering-performance.json))
- **Provisioning:** [`datasource.yaml`](./grafana/provisioning/datasources/datasource.yaml), [`dashboards.yaml`](./grafana/provisioning/dashboards/dashboards.yaml), [`grafana-deployment.yaml`](./k8s/monitoring/grafana-deployment.yaml)
- **Panels:** (1) `HTTP Request Rate` (`reqps`), (2) `P95 HTTP Response Latency` (`s`), (3) `HTTP 5xx Response Rate` (`... or vector(0)`, `reqps`), (4) `Backend Pod Availability (Prometheus Target Health)` using `up{job="food-backend"}` (`1=UP`, `0=DOWN`, used because `kube-state-metrics` is not installed).

## 20. Grafana Alerting
- **Rule:** `Food Ordering High API Latency` ([`alert-rules.yaml`](./grafana/provisioning/alerting/alert-rules.yaml), [`grafana-alerting-configmap.yaml`](./k8s/monitoring/grafana-alerting-configmap.yaml))
- **Settings:** Interval `30s`, pending `for: 2m`, `noDataState: OK`, condition `$A > 0.01 && $B > 1` (minimum traffic `> 0.01 req/s` avoids idle false alerts; P95 `> 1s`).
- **Controlled Test & Restore:** Tested with temporary rule `$B > 0.001` while hitting `/api/menu` (`Normal` -> `Pending` -> `Firing` after 2m), then deleted temporary rule so only production rule remains `Normal`.

## 21. Verification and Testing
```bash
kubectl get pods -n food-ordering -o wide && kubectl get svc,pvc -n food-ordering
curl -i http://localhost:18080/health && curl -s http://localhost:18080/actuator/prometheus | head -n 15
curl -s http://localhost:18000/api/menu
curl -s -X POST http://localhost:18000/api/orders -H "Content-Type: application/json" -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
curl -s http://localhost:19090/api/v1/targets
```
- **Implemented & Verified:** Docker multi-stage builds (`319 MB` backend, `73.9 MB` frontend), Compose + MySQL persistence, K8s 5-pod stack (`backend`, `frontend`, `mysql`, `prometheus`, `grafana` `1/1 Running`), `/actuator/prometheus` histogram buckets, `food-backend` target `UP`, PromQL Queries 1–3, Grafana datasource + 4 panels, and controlled alert firing/restoration.
- **Configured Only:** [`k8s/07-ingress.yaml`](./k8s/07-ingress.yaml) (no Ingress controller verified on `docker-desktop`); `kube-state-metrics` not installed.

## 22. Troubleshooting
- **Maven `429` on `docker build ./backend`:** Retry when Maven Central rate-limit clears; K8s/Compose already apply histograms via `SPRING_APPLICATION_JSON`.
- **NodePort `:30080` unreachable on host:** Use `kubectl port-forward` ports (`18000`, `18080`, `19090`, `13000`).
- **Port-forward disconnects on pod restart:** Re-run `kubectl port-forward` for the restarted Service.
- **Query 2 shows `No data`:** Generate requests across at least two 15s Prometheus scrapes (`> 30s`).

## 23. Screenshots and Evidence
Existing repository artifact: [`SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf`](./SSED_AI316B_ESE_2400291530067_Ayush_Rao_Chaudhary.pdf) (standalone `.png` files are not yet stored in a `screenshots/` directory). Capture before submission:
1. `/actuator/prometheus` metrics (`_bucket`, `_count`, `_sum`) — 2. Prometheus `food-backend` `UP` target — 3–5. PromQL Queries 1–3 — 6. Grafana Prometheus datasource connected — 7. 4-panel dashboard — 8–9. Alert rule config & firing demo — 10. `kubectl get all,pods -n food-ordering`.

## 24. GitHub Submission
```bash
git status && git add README.md
git commit -m "docs: redesign concise README for Campus Eats Q1 and Q2"
git push origin master
```
Open a Pull Request from `Ask99Ayush/ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY` (`master`) to `atindeRR/SSED-ESE-Set-B` with your roll number, deployment URLs, and evidence.

## 25. Student Information
**Ayush Rao Chaudhary** • Roll No: `2400291530067` • Branch: CSE (AI & ML), Section `AIML-A` • Course: `AI316B` — Software Systems Engineering and DevOps • [GitHub Fork](https://github.com/Ask99Ayush/ESE-SSED-AIML-A-2400291530067-AYUSH-RAO-CHAUDHARY) • [Instructor Repo](https://github.com/atindeRR/SSED-ESE-Set-B)
