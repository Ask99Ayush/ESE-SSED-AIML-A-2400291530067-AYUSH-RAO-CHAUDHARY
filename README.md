# Online Food Ordering System — Containerization & Deployment Guide

## Application Architecture

The Online Food Ordering System ("Campus Eats") is a three-tier containerized web application:

- **Frontend (`frontend/`)**: Angular `18.2` standalone single-page application built with `@angular-devkit/build-angular:application` (`dist/food-ui/browser`) and served by **Nginx `1.27-alpine`** on port `80`. Browser code uses relative API paths (`/api/menu`, `/api/orders`), which Nginx reverse-proxies to `http://backend:8080/api/` (and `/actuator/` to `http://backend:8080/actuator/`).
- **Backend (`backend/`)**: Java `17` / Spring Boot `3.3.5` REST API (`edu.lab:food-api:1.0.0`, executable JAR `food-api-1.0.0.jar`) running on port `8080` as non-root user `10001` (`appuser`) on `eclipse-temurin:17-jre-alpine`, with Spring Boot Actuator and Micrometer Prometheus registry enabled.
- **Database (`mysql`)**: MySQL `8.0` storing data in a persistent volume (`mysql_data` in Docker Compose; `mysql-pvc` in Kubernetes). The backend connects via environment-configured JDBC (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`).

```text
Browser ──(HTTP :80)──▶ Nginx (frontend:80)
                           ├── /          ──▶ Angular SPA (dist/food-ui/browser)
                           ├── /api/      ──▶ Spring Boot (backend:8080/api/)
                           └── /actuator/ ──▶ Spring Boot (backend:8080/actuator/)
                                                 └── JDBC :3306 ──▶ MySQL 8.0 (mysql:3306/food)
```

## Prerequisites

- **Docker Engine** (`24+`) and **Docker Compose v2** (`docker compose`)
- Optional for cluster deployment: **Minikube** / **Kind** / **Kubernetes** and **`kubectl`**
- Optional for registry publishing: **Docker Hub** (or another OCI container registry) account

## Environment Configuration

1. Copy the template environment file to a local `.env` file (do **not** commit `.env`):
   ```bash
   cp .env.example .env
   ```
2. Review and customize `.env` values if needed:

| Variable | Default (`.env.example`) | Description |
|---|---|---|
| `MYSQL_HOST` | `mysql` | MySQL service hostname |
| `MYSQL_PORT` | `3306` | MySQL service port |
| `MYSQL_DATABASE` | `food` | Application database name |
| `MYSQL_USER` | `food` | Application MySQL username |
| `MYSQL_PASSWORD` | `change-me` | Application MySQL password |
| `MYSQL_ROOT_PASSWORD` | `change-root-me` | MySQL root user password |
| `BACKEND_PORT` | `8080` | Host port mapped to backend `:8080` |
| `FRONTEND_PORT` | `80` | Host port mapped to frontend `:80` |
| `DOCKER_REGISTRY` | `your-dockerhub-username` | Container registry namespace for pushing images |
| `BACKEND_IMAGE` | `food-backend` | Backend image repository name |
| `FRONTEND_IMAGE` | `food-frontend` | Frontend image repository name |
| `IMAGE_TAG` | `1.0.0` | Image tag |

> **Note on Frontend Dependencies:** `frontend/` currently does not include a `package-lock.json` file. `frontend/Dockerfile` runs `npm ci` automatically if a lockfile is present and falls back to `npm install` when absent. For strict bit-for-bit npm dependency reproducibility, generate and commit `frontend/package-lock.json`.

## Docker Image Build Commands

Build individual multi-stage images locally:

```bash
docker build --no-cache -t food-backend:1.0.0 ./backend
docker build --no-cache -t food-frontend:1.0.0 ./frontend
```

## Docker Compose Commands

Validate configuration, build images, and start the full stack:

```bash
docker compose config
docker compose build
docker compose up -d
```

If running without creating a `.env` file (using the placeholder template directly):

```bash
docker compose --env-file .env.example up -d
```

Inspect status and logs:

```bash
docker compose ps
docker compose logs -f --tail=100
```

Stop containers (preserving `mysql_data` volume):

```bash
docker compose down
```

## Service URLs (Local Docker Compose)

- **Frontend (Campus Eats UI):** `http://localhost/` (or `http://localhost:${FRONTEND_PORT}`)
- **Frontend via Nginx API Proxy:** `http://localhost/api/menu`
- **Backend Direct API:** `http://localhost:8080/` (or `http://localhost:${BACKEND_PORT}`)
- **MySQL:** Internal Docker network only (`mysql:3306`, not published to the host)

## API Endpoints Supported by the Code

| Method | Endpoint | Source | Description |
|---|---|---|---|
| `GET` | `/api/menu` | `MenuController` | Returns the sample menu JSON list (Margherita Pizza, Veg Burger, Pasta Alfredo) |
| `POST` | `/api/orders` | `MenuController` | Accepts `{"items": [...]}` and returns a demo order confirmation with generated `orderId` |
| `GET` | `/api/health` | `MenuController` | Returns `{"status":"ok"}` |
| `GET` | `/health` | `HealthController` | Returns `{"status":"ok"}` (used by Docker `HEALTHCHECK` and Kubernetes probes) |
| `GET` | `/actuator/health` | Spring Boot Actuator | Actuator health status (`liveness` and `readiness` probes enabled) |
| `GET` | `/actuator/info` | Spring Boot Actuator | Application info endpoint |
| `GET` | `/actuator/prometheus` | Micrometer Prometheus | Prometheus-format application and HTTP metrics |

## Health & Functional Verification

```bash
# 1. Frontend HTTP check
curl -i http://localhost/

# 2. Backend health & Actuator checks
curl -s http://localhost:8080/health
curl -s http://localhost:8080/actuator/health

# 3. Menu retrieval through Nginx reverse proxy
curl -s http://localhost/api/menu

# 4. Demo order submission through Nginx reverse proxy
curl -s -X POST http://localhost/api/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'

# 5. Prometheus metrics endpoint
curl -s http://localhost/actuator/prometheus | head -n 20
```

## Image Tagging & Registry Push Instructions

Tag and push both images to Docker Hub (replace `<username>` with your Docker Hub username):

```bash
docker login
docker tag food-backend:1.0.0 <username>/food-backend:1.0.0
docker tag food-frontend:1.0.0 <username>/food-frontend:1.0.0
docker push <username>/food-backend:1.0.0
docker push <username>/food-frontend:1.0.0
```

When deploying to Kubernetes with registry images, update `image:` in `k8s/05-backend.yaml` and `k8s/06-frontend.yaml` to `<username>/food-backend:1.0.0` and `<username>/food-frontend:1.0.0`.

## Troubleshooting

- **Port `80` or `8080` already in use:** Update `FRONTEND_PORT` or `BACKEND_PORT` in `.env` (for example `FRONTEND_PORT=8081`) and re-run `docker compose up -d`.
- **MySQL authentication or `Public Key Retrieval is not allowed` errors:** Ensure `SPRING_DATASOURCE_URL` includes `allowPublicKeyRetrieval=true&useSSL=false` (already configured in `docker-compose.yml` and `k8s/01-configmap.yaml`) and verify `.env` passwords match the initialized `mysql_data` volume. If credentials changed after initial volume creation, recreate the volume with `docker compose down -v` (destroys local DB data).
- **Backend cannot connect on startup:** Verify `food-mysql` is `healthy` via `docker compose ps` and check `docker compose logs mysql backend`.
- **Frontend returns `Backend unavailable`:** Verify `food-backend` is running and healthy, and check `docker compose logs frontend` for Nginx upstream errors.

---

# Q2 — Performance Monitoring, Dashboarding & Alerting (AI316B)

## Monitoring Architecture

Prometheus (`prom/prometheus:v2.55.1`) and Grafana (`grafana/grafana:11.3.1`) are deployed inside the Kubernetes `food-ordering` namespace alongside the existing Q1 application workloads:

```text
Spring Boot Backend (backend.food-ordering.svc.cluster.local:8080/actuator/prometheus)
        ▲
        │  Scrapes every 15s (job: food-backend)
        │
Prometheus (ClusterIP :9090) ◀── port-forward :19090
        ▲
        │  PromQL queries & Alert evaluation (every 30s)
        │
Grafana (ClusterIP :3000) ◀───── port-forward :13000
  ├── Provisioned Datasource: Prometheus (uid: prometheus)
  ├── Provisioned Dashboard:  Food Ordering Application Performance
  └── Provisioned Alert Rule: Food Ordering High API Latency
```

## Required Spring Boot Dependencies

Configured in `backend/pom.xml` (managed by `spring-boot-starter-parent:3.3.5`):

- `org.springframework.boot:spring-boot-starter-actuator`
- `io.micrometer:micrometer-registry-prometheus`

## Actuator & Histogram Configuration

Configured in `backend/src/main/resources/application.properties` and injected into the Kubernetes `backend` Deployment via `SPRING_APPLICATION_JSON` in `k8s/01-configmap.yaml`:

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.health.probes.enabled=true
management.prometheus.metrics.export.enabled=true
management.metrics.distribution.percentiles-histogram.http.server.requests=true
management.metrics.distribution.slo.http.server.requests=100ms,250ms,500ms,1s,2s,5s
```

This exposes `http_server_requests_seconds_count`, `http_server_requests_seconds_sum`, and `http_server_requests_seconds_bucket` at `/actuator/prometheus` without exposing sensitive `env` or `configprops` endpoints, while keeping `/health` operational.

## Prometheus & Grafana Deployment Instructions

1. Ensure Q1 manifests (`k8s/00-namespace.yaml` through `k8s/07-ingress.yaml`) are applied and running in namespace `food-ordering`.
2. Create the `grafana-secret` Kubernetes Secret directly from your local `.env` file (so no Grafana password is ever hardcoded in Git):
   ```bash
   kubectl create secret generic grafana-secret -n food-ordering \
     --from-literal=GF_SECURITY_ADMIN_USER="$(grep '^GF_SECURITY_ADMIN_USER=' .env | cut -d= -f2-)" \
     --from-literal=GF_SECURITY_ADMIN_PASSWORD="$(grep '^GF_SECURITY_ADMIN_PASSWORD=' .env | cut -d= -f2-)" \
     --dry-run=client -o yaml | kubectl apply -f -
   ```
3. Apply updated backend configuration (`SPRING_APPLICATION_JSON` histogram buckets) and all monitoring manifests:
   ```bash
   kubectl apply -f k8s/01-configmap.yaml -f k8s/05-backend.yaml
   kubectl rollout status deployment/backend -n food-ordering
   kubectl apply -f k8s/monitoring/
   kubectl rollout status deployment/prometheus -n food-ordering
   kubectl rollout status deployment/grafana -n food-ordering
   ```
4. Verify cluster monitoring resources:
   ```bash
   kubectl get all -n food-ordering
   kubectl get pods -n food-ordering -o wide
   kubectl get services -n food-ordering
   kubectl get configmaps -n food-ordering
   ```

## Local Access & Port-Forwarding Commands

Run each port-forward in a separate terminal (or background process):

```bash
kubectl port-forward -n food-ordering svc/frontend 18000:80
kubectl port-forward -n food-ordering svc/backend 18080:8080
kubectl port-forward -n food-ordering svc/prometheus 19090:9090
kubectl port-forward -n food-ordering svc/grafana 13000:3000
```

| Service | Local Access URL | Notes |
|---|---|---|
| Frontend (Angular + Nginx) | `http://localhost:18000` | Also exposed as NodePort `30080` |
| Backend REST API & Health | `http://localhost:18080` | Health endpoint at `http://localhost:18080/health` |
| Backend Prometheus Metrics | `http://localhost:18080/actuator/prometheus` | Scraped by Prometheus as `food-backend` |
| Prometheus UI & API | `http://localhost:19090` | Targets page at `http://localhost:19090/targets` |
| Grafana UI | `http://localhost:13000` | Credentials stored in local `.env` (`GF_SECURITY_ADMIN_USER` / `GF_SECURITY_ADMIN_PASSWORD`) and applied to `grafana-secret` |

## Prometheus Target Verification

1. Verify `http://localhost:18080/health` and `http://localhost:18080/actuator/prometheus`.
2. Generate sample traffic:
   ```bash
   curl -s http://localhost:18000/api/menu
   curl -s -X POST http://localhost:18000/api/orders -H "Content-Type: application/json" -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
   ```
3. Check `http://localhost:19090/targets` (or `curl -s http://localhost:19090/api/v1/targets`) and confirm job `food-backend` (`http://backend.food-ordering.svc.cluster.local:8080/actuator/prometheus`) is `UP`.

## Required PromQL Queries

1. **HTTP Request Rate (`req/s`)**
   ```promql
   sum(rate(http_server_requests_seconds_count[5m]))
   ```
   Measures total HTTP requests per second across all Spring Boot endpoints over the previous 5 minutes.

2. **95th Percentile HTTP Response Latency (`seconds`)**
   ```promql
   histogram_quantile(
     0.95,
     sum by (le) (
       rate(http_server_requests_seconds_bucket[5m])
     )
   )
   ```
   Computes the 95th percentile response latency from Micrometer histogram buckets.

3. **HTTP 5xx Error Rate (`req/s`)**
   ```promql
   sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
   ```
   Measures HTTP `5xx` server errors per second. When no `5xx` responses have occurred, Prometheus returns an empty vector; in Grafana Panel 3, `... or vector(0)` is used so the panel cleanly renders `0` req/s.

## Grafana Dashboard & Panels

- **Dashboard Name:** `Food Ordering Application Performance`
- **Exported JSON Location:** `grafana/dashboards/food-ordering-performance.json`
- **Provisioning Files:** `grafana/provisioning/datasources/datasource.yaml`, `grafana/provisioning/dashboards/dashboards.yaml`

| Panel | Title | Visualization | Query | Unit |
|---|---|---|---|---|
| 1 | HTTP Request Rate | Time series | `sum(rate(http_server_requests_seconds_count[5m]))` | `reqps` |
| 2 | P95 HTTP Response Latency | Time series | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` | `s` |
| 3 | HTTP 5xx Response Rate | Time series | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) or vector(0)` | `reqps` |
| 4 | Backend Pod Availability (Prometheus Target Health) | Time series | `up{job="food-backend"}` | `short` (`1=UP`, `0=DOWN`) |

> **Note on Panel 4 (`kube-state-metrics`):** `kube-state-metrics` is not installed in the `docker-desktop` cluster. Panel 4 uses Prometheus's built-in `up{job="food-backend"}` scrape health metric (`1` when `backend` is reachable on `:8080/actuator/prometheus`, `0` when unavailable). If `kube-state-metrics` is installed later, `kube_pod_status_ready{namespace="food-ordering", pod=~"backend-.*"}` can be used alongside or in place of `up`.

## Grafana Alert Rule Configuration

- **Rule Name:** `Food Ordering High API Latency` (`grafana/provisioning/alerting/alert-rules.yaml`, ConfigMap `grafana-alerting`)
- **Evaluation Interval:** `30s`
- **Pending Duration (`for`):** `2m`
- **Queries & Condition (`C`):**
  - `A`: `sum(rate(http_server_requests_seconds_count[5m]))` (traffic rate)
  - `B`: `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` (P95 latency)
  - `C`: `$A > 0.01 && $B > 1` (minimum traffic > `0.01` req/s prevents false alerts during idle windows; latency threshold > `1` second)
- **NoData / Error Handling:** `noDataState: OK`, `execErrState: OK`

### Controlled Alert Testing & Restoration

1. Use Grafana Alerting UI (`Alerting` -> `Alert rules` -> `Food Ordering High API Latency` -> `Edit` or create a temporary test copy) or Grafana's `/api/v1/eval` endpoint with a lowered latency threshold (for example `$A > 0.01 && $B > 0.001`) while sending light requests to `http://localhost:18000/api/menu`.
2. Observe the rule transition from `Normal` -> `Pending` -> `Firing` after the 2-minute pending period.
3. Restore the threshold back to `$A > 0.01 && $B > 1` (or delete the temporary test rule) and verify the rule returns to `Normal`.

## Q2 Troubleshooting

- **`http_server_requests_seconds_bucket` missing from `/actuator/prometheus`:** Ensure `SPRING_APPLICATION_JSON` in `k8s/01-configmap.yaml` is mounted into `backend` and `deployment/backend` was restarted (`kubectl rollout restart deployment/backend -n food-ordering`).
- **Prometheus target `DOWN`:** Check `kubectl get endpoints backend -n food-ordering` and verify `prometheus/prometheus.yml` targets `backend.food-ordering.svc.cluster.local:8080`.
- **Port-forward closed after pod restart:** Re-run the `kubectl port-forward` command for the restarted Service.
- **Query 2 returns `No data` initially:** Generate at least two requests across two 15-second Prometheus scrape intervals (`> 30s`) so `rate(...[5m])` has >= 2 samples.

---

# SET B — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Food Ordering System |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Food Ordering application** supplied in the Set B starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied Angular frontend, Java Spring Boot backend, and MySQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing commands and URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Food Ordering System (50 Marks)

## Scenario

A food delivery company wants to deploy an Online Food Ordering System. Customers can browse a sample menu, select food items, and place demo orders.

The supplied starter application contains:

- **Frontend:** Angular application.
- **Backend:** Java Spring Boot REST API.
- **Database:** MySQL configuration and service.
- **API endpoints:** `/api/menu`, `/api/orders`, `/health`, and `/actuator/prometheus`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied Angular and Spring Boot source code.
2. Create or optimize Dockerfiles for the Angular frontend and Spring Boot backend.
3. Use multi-stage builds to separate build-time and runtime environments.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Configure the backend's MySQL connection using environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `food-ordering`.
2. Create Deployments for frontend, backend, and MySQL.
3. Create ClusterIP Services for backend and MySQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for MySQL credentials.
7. Create a PVC for MySQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the Spring Boot backend using `/health`.
10. Configure the backend to use Kubernetes Service DNS to connect to MySQL.
11. Verify that the frontend can retrieve the menu and submit a demo order through the backend.

### Verification

- `kubectl get pods -n food-ordering` shows the application Pods Running/Ready.
- `kubectl get svc -n food-ordering` shows the expected Services.
- `kubectl get pvc -n food-ordering` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The menu loads and a demo order request returns a successful response.

### Q1 Deliverables

- Angular and Spring Boot Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for menu retrieval and demo order submission.

**Expected Outcome:** The Online Food Ordering frontend, backend, and MySQL database are containerized and deployed on Kubernetes, with working service connectivity, configuration, health probes, and persistent database storage.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| MySQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Performance Monitoring, Dashboarding and Alerting for the Online Food Ordering System (50 Marks)

## Scenario

The Online Food Ordering System has been deployed successfully. The company wants to monitor API traffic, response latency, and server errors to ensure a responsive customer experience.

Continue working with the **same Online Food Ordering deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the Spring Boot application exposes Prometheus-compatible metrics at `/actuator/prometheus`.
2. Ensure Spring Boot Actuator and the Micrometer Prometheus registry are enabled.
3. Configure Prometheus to scrape the backend Service in the `food-ordering` Namespace.
4. Verify that the backend scrape target is `UP`.
5. Execute and explain these PromQL queries. The metric names below are standard Micrometer HTTP server metric names; adapt them only if the deployed instrumentation differs.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```

**Query 2 — 95th percentile HTTP response latency**
```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

**Query 3 — HTTP 5xx response rate**
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Food Ordering Application Performance**.

Include the following panels:

1. HTTP request rate over time.
2. 95th percentile HTTP response latency.
3. HTTP 5xx response rate.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: 95th percentile HTTP response latency exceeds 1 second for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when there are no requests.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Spring Boot metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Food Ordering application is monitored through Prometheus, visualized in Grafana, and protected by a latency alert rule.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Spring Boot Actuator and Prometheus metrics | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

## Examiner Notes

1. Students may use `kube-prometheus-stack` or manually deployed Prometheus and Grafana.
2. Prometheus must be able to reach the Spring Boot metrics endpoint through a Kubernetes Service or another documented in-cluster target.
3. Micrometer metric names and labels may vary with application versions and configuration. Accept equivalent working PromQL queries when students document the metrics exposed by their application.
4. Pod readiness metrics may require kube-state-metrics. If it is not available in the examination cluster, assess the application metrics panels and allow students to document the missing cluster-level exporter.
5. HPA is not required in this Set B paper.
6. Use the cluster's default StorageClass for PVC provisioning where available. If dynamic provisioning is unavailable, assess the PVC manifest and documented storage limitation fairly.
7. Award marks for working, verifiable configurations rather than the mere presence of YAML files.
