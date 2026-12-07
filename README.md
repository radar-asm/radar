# Radar

Radar is a self-hosted attack-surface monitoring platform. It orchestrates reconnaissance scans, collects asset and service observations, and centralizes scan results, history, and contextual exposure information in a web dashboard.

The stack contains a frontend, API, PostgreSQL, and scan workers. The API coordinates scans and persists results; workers run in local Docker or AWS ECS/Fargate. Radar helps inventory externally visible assets and track changes; it does not replace authorization, vulnerability validation, or penetration testing.

![Frontend pulls](https://img.shields.io/docker/pulls/chmod351/radar-frontend?label=frontend%20pulls) ![Frontend version](https://img.shields.io/docker/v/chmod351/radar-frontend?sort=semver) ![API pulls](https://img.shields.io/docker/pulls/chmod351/radar-api?label=API%20pulls) ![Worker version](https://img.shields.io/docker/v/chmod351/radar?sort=semver)

**Coverage:** No verified coverage report or CI upload configuration was confirmed during this documentation review. Do not display a numeric coverage badge until CI generates and publishes a report (e.g. Codecov).

## Requirements
- Docker Engine and Docker Compose v2
- PostgreSQL 16 or compatible managed PostgreSQL
- Local scans: Docker socket access
- Cloud scans: AWS ECS/Fargate, task definition, VPC subnets, security group, and IAM permissions

## Local deployment (Docker Compose)

### 1. Clone

```bash
git clone https://github.com/radar-asm/radar.git
cd radar
```

### 2. Configure .env

```dotenv
JWT_SECRET=replace-with-a-long-random-secret
RADAR_WEBHOOK_SECRET=match-the-api-webhook-secret
DATABASE_URL=postgres://radar_user:change-me@postgres:5432/radar
SCAN_WORKER_PROVIDER=local
SCAN_WORKER_IMAGE=chmod351/radar:latest
SCAN_WORKER_NETWORK=radar_net
SELF_HOST_API_URL=http://api:8080
```

Use the same JWT_SECRET in frontend and API. RADAR_WEBHOOK_SECRET must match the API's configured webhook secret. Change database host/credentials to your PostgreSQL endpoint. Never commit .env.

### 3. docker-compose.yml

Create this file in the deployment directory:

```yaml
services:
  frontend:
    image: chmod351/radar-frontend:latest
    pull_policy: always
    ports: ["3000:3000"]
    environment:
      JWT_SECRET: ${JWT_SECRET}
    networks: [radar_net]
    depends_on: [api]
  api:
    image: chmod351/radar-api:latest
    pull_policy: always
    ports: ["8080:8080"]
    environment:
      PORT: 8080
      JWT_SECRET: ${JWT_SECRET}
      DATABASE_URL: ${DATABASE_URL}
      SCAN_WORKER_PROVIDER: ${SCAN_WORKER_PROVIDER:-local}
      SCAN_WORKER_IMAGE: ${SCAN_WORKER_IMAGE:-chmod351/radar:latest}
      SCAN_WORKER_NETWORK: ${SCAN_WORKER_NETWORK:-radar_net}
      SELF_HOST_API_URL: ${SELF_HOST_API_URL:-http://api:8080}
      RADAR_WEBHOOK_SECRET: ${RADAR_WEBHOOK_SECRET}
      ALLOWED_ORIGIN: http://localhost:3000
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks: [radar_net]
networks:
  radar_net:
    name: ${SCAN_WORKER_NETWORK:-radar_net}
    driver: bridge
```

The frontend image must be built with NEXT_PUBLIC_API_URL=http://api:8080. Then start the stack:

```bash
docker pull chmod351/radar:latest
docker compose pull
docker compose up -d
```

Dashboard: http://localhost:3000 · API: http://localhost:8080

If PostgreSQL is not external, add a postgres:16-alpine service and pgdata named volume to Compose. Set DATABASE_URL to postgres://USER:PASSWORD@postgres:5432/radar. Use a strong password and persist the volume.

## Cloud worker deployment (AWS ECS/Fargate)

Deploy the frontend and API in your cloud environment. Configure API DATABASE_URL with the PostgreSQL provider's connection URI (RDS or compatible); prefer private networking and provider-required TLS. These settings belong to the API environment:

```dotenv
SCAN_WORKER_PROVIDER=ecs
FRONTEND_URL=https://your-deployed-frontend.example
AWS_REGION=us-east-2
# Prefer the API's attached IAM role; omit static keys when possible
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
ECS_CLUSTER=your-cluster
ECS_TASK_DEFINITION=your-task-definition:revision
ECS_CONTAINER_NAME=worker
ECS_SUBNETS=subnet-aaa,subnet-bbb
ECS_SECURITY_GROUPS=sg-aaa
ECS_ASSIGN_PUBLIC_IP=ENABLED
```

Use actual resource IDs and the task definition's exact container name. Subnets and security groups accept comma-separated IDs. Set public IP according to the routing design; private subnets generally need NAT or other outbound access. The task definition must be Fargate-compatible, configure CPU/memory/networking and task roles, and allow the worker to reach the API and scan targets. The API IAM identity needs ECS run-task and iam:PassRole permissions for the referenced roles. Store credentials in a secret manager or use IAM roles; never commit keys.

## Troubleshooting and maintenance

```bash
# All Compose services / individual services
docker compose logs -f
docker compose logs -f api
docker compose logs -f frontend

# Worker container (substitute the actual container name)
docker logs -f radar-worker-scan-id

# Stop without deleting database data
docker compose down

# Pull and restart updated images
docker compose pull
docker pull chmod351/radar:latest
docker compose up -d
```

When scans fail, inspect API logs for task scheduling/webhook/database errors, then worker logs for execution and network errors. Confirm API reachability and webhook-secret consistency. `docker compose down -v` deletes named volumes and may permanently remove local PostgreSQL data; back up production databases separately before upgrades.