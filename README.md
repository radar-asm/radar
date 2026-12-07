# Radar

Radar is a self-hosted attack-surface monitoring platform. It coordinates reconnaissance scans, collects asset and service observations, and centralizes scan results, history, and contextual exposure information in a dashboard.

The application is split into frontend, API, PostgreSQL, and scan-worker components. The API manages scan lifecycle and persists results; workers execute scans locally in Docker or through AWS ECS/Fargate. Radar supports asset inventory and change tracking, but does not replace authorization, vulnerability validation, or a penetration test.

![Frontend pulls](https://img.shields.io/docker/pulls/chmod351/radar-frontend?label=frontend%20pulls) ![Frontend version](https://img.shields.io/docker/v/chmod351/radar-frontend?sort=semver) ![API pulls](https://img.shields.io/docker/pulls/chmod351/radar-api?label=API%20pulls) ![Worker version](https://img.shields.io/docker/v/chmod351/radar?sort=semver)

**Coverage:** No verified coverage report or CI publishing configuration was confirmed. Add a coverage badge only after CI generates and publishes a real report.

## System requirements
- Docker Engine and Docker Compose v2
- PostgreSQL 16 or compatible PostgreSQL, running separately or provided by your infrastructure
- Local worker execution: Docker socket access (already mounted by the repository Compose file)
- Cloud worker execution: AWS ECS/Fargate, task definition, VPC subnets, security group, and IAM permissions

## Run locally

### 1. Clone the orchestrator repository

```bash
git clone https://github.com/radar-asm/radar.git
cd radar
```

### 2. Configure environment variables

The repository already contains `docker-compose.yml` and `.env.example`. **Do not recreate or copy the Compose definition into a separate file.** Create your local environment file from the provided template:

```bash
cp .env.example .env
```

Edit `.env` and set the required values:

```dotenv
JWT_SECRET=generate-a-long-random-secret
DATABASE_URL=postgres://USER:PASSWORD@HOST:5432/DATABASE
RADAR_WEBHOOK_SECRET=the-secret-configured-in-the-api
SCAN_WORKER_PROVIDER=local
SCAN_WORKER_NETWORK=radar_net
SELF_HOST_API_URL=http://api:8080
```

Use the same `JWT_SECRET` for frontend and API. `RADAR_WEBHOOK_SECRET` must match the API webhook configuration. Use the actual reachable PostgreSQL host, credentials, and database name. The current Compose stack does not provision PostgreSQL; configure an existing/local database separately. Keep `.env` out of version control.

### 3. Pull and start the existing Compose stack

```bash
docker compose pull
docker compose up -d
```

Open the frontend at http://localhost:3000. The API is available at http://localhost:8080. Compose already defines the frontend, API, and worker services, their images, ports, network, and Docker socket mount.

## Cloud deployment — AWS ECS/Fargate workers

For cloud worker execution, deploy the frontend and API to your cloud hosting environment and use a managed PostgreSQL instance (for example, RDS or a compatible provider). Set the API's `DATABASE_URL` to the database connection URI; prefer private VPC connectivity and the provider's required TLS parameters. These variables are configured in the **API service environment**, not in the frontend:

```dotenv
SCAN_WORKER_PROVIDER=ecs
FRONTEND_URL=https://your-frontend-domain.example
DATABASE_URL=postgres://USER:PASSWORD@YOUR_DB_HOST:5432/DATABASE
AWS_REGION=us-east-2
# Prefer an attached IAM role or workload identity over long-lived keys
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
ECS_CLUSTER=your-ecs-cluster
ECS_TASK_DEFINITION=your-task-definition:revision
ECS_CONTAINER_NAME=worker
ECS_SUBNETS=subnet-aaa,subnet-bbb
ECS_SECURITY_GROUPS=sg-aaa
ECS_ASSIGN_PUBLIC_IP=ENABLED
```

Replace placeholders with real resource identifiers. The task definition must be Fargate-compatible, define the exact worker container, CPU/memory, networking, and task/execution roles. Subnet and security-group IDs are comma-separated. Choose public-IP assignment according to the VPC route design; private tasks need outbound connectivity (such as NAT) when accessing public targets or endpoints. The worker must be able to reach the API callback URL.

The API's AWS identity requires permission to run ECS tasks and pass the task roles (`iam:PassRole`). Store secrets in a secrets manager or use IAM roles; never commit cloud credentials. The existing local Compose file configures the local provider and Docker-socket execution; do not assume it automatically switches to ECS merely by adding cloud variables. Configure the cloud API deployment's environment explicitly for `SCAN_WORKER_PROVIDER=ecs`.

## Debugging and operations

```bash
# Compose stack
 docker compose logs -f
 docker compose logs -f api
 docker compose logs -f frontend

# Worker container; substitute its actual generated container name/ID
 docker logs -f radar-worker-scan-id

# Stop containers (retains external PostgreSQL data)
 docker compose down

# Update published images and recreate services
 docker compose pull
 docker compose up -d
```

For failed scans, check API logs for scheduling, database, or webhook failures, then inspect worker logs for scan execution and network errors. Verify API reachability and webhook-secret consistency. `docker compose down -v` removes named Compose volumes; inspect the Compose file before using it and never run it casually against persistent data. Back up production PostgreSQL independently.