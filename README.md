
# Radar — Self-hosted Setup

## 1. Requirements

- Docker
- Docker Compose
- PostgreSQL 16 or compatible PostgreSQL instance

## 2. Download the configuration

Create a directory for the deployment and add the following files:

- `docker-compose.yml`
- `.env`

Copy `.env.example` to `.env` and complete the values.

## 3. Environment variables

```dotenv
# Authentication
JWT_SECRET=

# PostgreSQL connection
DATABASE_URL=

# Worker configuration
SCAN_WORKER_PROVIDER=local
SCAN_WORKER_IMAGE=chmod351/radar:latest
SCAN_WORKER_NETWORK=radar_net

# API URL used by worker containers
SELF_HOST_API_URL=http://api:8080

# Webhook authentication
RADAR_WEBHOOK_SECRET=
```

Use the same `JWT_SECRET` in the frontend and API containers.

Set `RADAR_WEBHOOK_SECRET` to the webhook secret configured in the API.

## 4. Docker Compose

```yaml
services:
  frontend:
    image: chmod351/radar-frontend:latest
    pull_policy: always
    ports:
      - "3000:3000"
    environment:
      JWT_SECRET: ${JWT_SECRET}
    networks:
      - radar_net
    depends_on:
      - api

  api:
    image: chmod351/radar-api:latest
    pull_policy: always
    ports:
      - "8080:8080"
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
    networks:
      - radar_net

networks:
  radar_net:
    name: ${SCAN_WORKER_NETWORK:-radar_net}
    driver: bridge
```

The frontend image must be built with:

```text
NEXT_PUBLIC_API_URL=http://api:8080
```

## 5. Worker image

Download the worker image before starting Radar:

```bash
docker pull chmod351/radar:latest
```

## 6. PostgreSQL

If PostgreSQL is already available, set `DATABASE_URL` in `.env`.

If you want to run PostgreSQL through Docker Compose, add this service to `docker-compose.yml`:

```yaml
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: radar
      POSTGRES_USER: radar_user
      POSTGRES_PASSWORD: radar_pass
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U radar_user -d radar"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - radar_net
```

Add the volume at the end of the file:

```yaml
volumes:
  pgdata:
```

Set the database URL in `.env`:

```dotenv
DATABASE_URL=postgres://radar_user:radar_pass@postgres:5432/radar
```

## 7. Start Radar

```bash
docker compose pull
docker compose up -d
```

Open:

- Frontend: http://localhost:3000
- API: http://localhost:8080

## 8. Logs

All services:

```bash
docker compose logs -f
```

Frontend:

```bash
docker compose logs -f frontend
```

API:

```bash
docker compose logs -f api
```

## 9. Stop Radar

```bash
docker compose down
```

To stop Radar and remove the PostgreSQL data volume:

```bash
docker compose down -v
```

## 10. Update Radar

```bash
docker compose pull
docker pull chmod351/radar:latest
docker compose up -d
```

## 11. AWS ECS Fargate deployment

Radar also supports running scan workers on **Amazon ECS with AWS Fargate**. In this mode, the API launches worker tasks in your ECS cluster instead of starting worker containers through the local Docker socket.

Set the worker provider to `ecs` in your deployment's `.env` file and configure the AWS and ECS values below:

```dotenv
SCAN_WORKER_PROVIDER=ecs

# Public URL of the frontend
FRONTEND_URL=http://localhost:3000

# AWS credentials for the API to call ECS
AWS_REGION=us-east-2
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=

# ECS/Fargate task configuration
ECS_CLUSTER=
ECS_TASK_DEFINITION=
ECS_CONTAINER_NAME=
ECS_SUBNETS=
ECS_SECURITY_GROUPS=
ECS_ASSIGN_PUBLIC_IP=ENABLED
```

Replace the example region with the AWS region where your ECS cluster, task definition, subnets, and security groups are configured. Use the exact cluster name, task definition (including revision if applicable), and container name from your ECS task definition.

Provide subnet and security-group IDs as comma-separated values if you configure more than one. Set `ECS_ASSIGN_PUBLIC_IP` to `ENABLED` or `DISABLED` according to your task's network configuration.

The ECS task definition must use the Fargate launch type (or be Fargate-compatible), define the worker container, and have the required CPU, memory, networking, and IAM permissions. The API's AWS identity must be allowed to run ECS tasks and pass the task/execution roles used by the task definition.

Keep AWS credentials in your local `.env` or a secrets manager. **Do not commit credentials to the repository.** For production, prefer an IAM role or temporary credentials over long-lived access keys.

The local Docker deployment remains supported with `SCAN_WORKER_PROVIDER=local`; ECS Fargate is an alternative worker execution provider.
