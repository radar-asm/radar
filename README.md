# Radar

![Frontend pulls](https://img.shields.io/docker/pulls/chmod351/radar-frontend?label=frontend%20pulls) ![Frontend version](https://img.shields.io/docker/v/chmod351/radar-frontend?sort=semver) ![API pulls](https://img.shields.io/docker/pulls/chmod351/radar-api?label=API%20pulls) ![Worker version](https://img.shields.io/docker/v/chmod351/radar?sort=semver)

Radar is a self-hosted attack-surface monitoring platform. It orchestrates reconnaissance scans, collects asset and service observations, and centralizes scan results, history, and contextual exposure information in a web dashboard.

The stack contains a frontend, API, PostgreSQL, and scan workers. The API coordinates scans and persists results; workers run in local Docker or AWS ECS/Fargate. Radar helps inventory externally visible assets and track changes; it does not replace authorization, vulnerability validation, or penetration testing.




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
FRONTEND_URL=https://your-deployed-frontend.example
JWT_SECRET=replace-with-a-long-random-secret
RADAR_WEBHOOK_SECRET=match-the-api-webhook-secret
DATABASE_URL=postgres://radar_user:change-me@postgres:5432/radar
SCAN_WORKER_PROVIDER=local
SCAN_WORKER_IMAGE=chmod351/radar:latest
SCAN_WORKER_NETWORK=radar_net
SELF_HOST_API_URL=http://api:8080
```

Use the same JWT_SECRET in frontend and API. RADAR_WEBHOOK_SECRET must match the API's configured webhook secret. Change database host/credentials to your PostgreSQL endpoint. Never commit .env.

### 3. docker-compose

```bash
docker compose up -d
or
docker compose up -d --force-recreate
```

Dashboard: http://localhost:3000 · API: http://localhost:8080

If PostgreSQL is not external, add a postgres:16-alpine service and pgdata named volume to Compose. Set DATABASE_URL to postgres://USER:PASSWORD@postgres:5432/radar. Use a strong password and persist the volume.

## Cloud worker deployment (AWS ECS/Fargate)

Deploy the frontend and API in your cloud environment. Configure API DATABASE_URL with the PostgreSQL provider's connection URI (RDS or compatible); prefer private networking and provider-required TLS. These settings belong to the API environment:

```dotenv
SCAN_WORKER_PROVIDER=ecs
AWS_REGION=us-east-2
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
ECS_CLUSTER=your-cluster
ECS_TASK_DEFINITION=your-task-definition:revision
ECS_CONTAINER_NAME=worker
ECS_SUBNETS=subnet-aaa,subnet-bbb
ECS_SECURITY_GROUPS=sg-aaa
ECS_ASSIGN_PUBLIC_IP=ENABLED
```

## Troubleshooting and maintenance

```bash
# All Compose services / individual services
docker compose logs -f
docker compose logs -f api
docker compose logs -f frontend

# Worker container (change id with an actual scanId)
docker logs -f radar-worker-scan-{id}

# Stop without deleting database data
docker compose down

# Pull and restart updated images
docker compose pull
docker pull chmod351/radar:latest
docker compose up -d
```

When scans fail, inspect API logs for task scheduling/webhook/database errors, then worker logs for execution and network errors. Confirm API reachability and webhook-secret consistency. `docker compose down -v` deletes named volumes and may permanently remove local PostgreSQL data; back up production databases separately before upgrades.

# Repos
![Backend Public Repository](https://github.com/radar-asm/radar-api)
![Frontend Public Repository](https://github.com/radar-asm/radar-user-platform)
![Worker Public Repository](https://github.com/radar-asm/radar-worker)
