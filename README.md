# Radar

![Frontend pulls](https://img.shields.io/docker/pulls/chmod351/radar-frontend?label=frontend%20pulls) ![Frontend version](https://img.shields.io/docker/v/chmod351/radar-frontend?sort=semver) ![API pulls](https://img.shields.io/docker/pulls/chmod351/radar-api?label=API%20pulls) ![Worker version](https://img.shields.io/docker/v/chmod351/radar?sort=semver)

Radar is a self-hosted attack-surface monitoring platform. It orchestrates reconnaissance scans, collects asset and service observations, and centralizes scan results, history, and contextual exposure information in a web dashboard.

The stack contains a frontend, API, PostgreSQL, and scan workers. The API coordinates scans and persists results; workers run in local Docker or AWS ECS/Fargate. Radar helps inventory externally visible assets and track changes; it does not replace authorization, vulnerability validation, or penetration testing.


https://github.com/user-attachments/assets/492b89f5-bde5-4918-9ca2-110b62355d84





<img width="3837" height="3929" alt="diagram" src="https://github.com/user-attachments/assets/eef5655d-79dc-4a12-abf6-24f03e743936" />

## Requirements

- Docker Engine and Docker Compose v2
- PostgreSQL 16 or compatible managed PostgreSQL
- Local scans: Docker socket access
- Cloud scans: AWS ECS/Fargate, task definition, VPC subnets, security group, and IAM permissions
## Organizations and Team Management
Radar is designed for self-hosted, single-instance deployments. Each installation manages its own users and organizations within its local environment.
## Organization Creation and Ownership
When a user registers for the first time in a Radar instance, an organization is created automatically based on the user's corporate email domain.

The first user who registers can manually claim ownership of that organization. This initial ownership claim does not require an email challenge or organization token.

Once ownership has been claimed, the owner can create and manage additional organizations (workspaces) within the same Radar instance.
Automatic Membership
Users who register in the same self-hosted Radar instance are automatically associated with the default organization.

The organization owner can view and manage users belonging to that organization. No invitation is required for users to join the default organization.
## Workspaces and Team Separation
Organization owners can create additional organizations to separate teams, projects, or business units.

Each workspace has its own membership. Users assigned to a workspace can only access the organization and resources they are authorized to access.

This allows a single Radar installation to manage multiple teams while keeping their organizational data separated.
Privacy and Telemetry
Radar does not collect or transmit telemetry. The application does not send usage analytics, behavioral tracking, or telemetry data to external services.
## Local deployment (Docker Compose)

### 0. Install Docker and configure user permissions

#### Linux (Arch Linux / systemd distributions)

1. **Install Docker and Compose:**
   On Arch Linux, install the official packages from `pacman`:
   ```bash
   sudo pacman -Syu docker docker-compose docker-buildx
   ```
   *(On Debian/Ubuntu/Fedora, install Docker Engine, Compose, and Buildx from the official Docker repositories).*

   **Verification:** Run `docker --version` and `docker compose version` and confirm both print installed version numbers.

2. **Start and enable the Docker daemon:**
   ```bash
   sudo systemctl enable docker.service --now
   ```
   **Verification:** Run `systemctl is-active docker` and confirm it outputs `active`.

3. **Grant user permissions (run `docker` without `sudo`):**
   Add your user to the `docker` group and reload the session group membership (or log out and back in):
   ```bash
   sudo usermod -aG docker "$USER"
   newgrp docker
   ```
   **Verification:** Run `docker run --rm hello-world` without `sudo` and verify the test container outputs the confirmation message without `/var/run/docker.sock` permission errors.

> [!WARNING]
> Membership in the `docker` group grants effective root-level control over the host because the Docker daemon runs with root privileges and can mount host paths into containers. Only add trusted users.

#### Windows (Windows 10/11 with WSL 2)

1. **Enable virtualization and WSL 2:**
   Ensure hardware virtualization is enabled in BIOS/UEFI and WSL 2 is installed (run `wsl --install` in an elevated PowerShell window if needed).

   **Verification:** Run `wsl -l -v` in PowerShell and confirm the WSL version is `2`.

2. **Install and start Docker Desktop:**
   Install Docker Desktop for Windows, launch it from the Start menu, and accept the terms.
   - Under **Settings -> General**, confirm **Use the WSL 2 based engine** is enabled.
   - If using a Linux terminal via WSL, enable your distribution under **Settings -> Resources -> WSL Integration**.

   **Verification:** Wait until the Docker tray icon stops animating, then run `docker info` in PowerShell or your WSL shell and confirm it connects to the daemon.

3. **User permissions on Windows:**
   Docker Desktop configures user access automatically for your Windows account and any integrated WSL 2 distributions upon sign-in; no manual group creation or `sudo` is required for `docker` commands. Restart any open terminal windows after installation or WSL integration changes so environment variables refresh.

### 1. Clone

```bash
git clone https://github.com/radar-asm/radar.git
cd radar
```

### 2. Configure `.env`

```dotenv
FRONTEND_URL=https://your-deployed-frontend.example
JWT_SECRET=replace-with-a-long-random-secret-at-least-32-chars
RADAR_WEBHOOK_SECRET=match-the-api-webhook-secret
DATABASE_URL=postgres://radar_user:change-me@postgres:5432/radar
SCAN_WORKER_PROVIDER=local
SCAN_WORKER_IMAGE=chmod351/radar:latest
SCAN_WORKER_NETWORK=radar_net
SELF_HOST_API_URL=http://api:8080
```

Use the same `JWT_SECRET` in frontend and API. `RADAR_WEBHOOK_SECRET` must match the API's configured webhook secret. Change database host and credentials to your PostgreSQL endpoint.

### 3. Start with Docker Compose

```bash
`docker compose up -d`
# Or force container recreation:
# docker compose up -d --force-recreate
```
if you wanna deploy your backend and run it in the cloud
`docker compose -f docker-compose.cloud.yml`

Dashboard: `http://localhost:3000` · API: `http://localhost:8080`

### SEED

docker compose exec api bun run src/seed.ts

username: owner@radar-demo.test
password:Password123!

If PostgreSQL is not external, add a `postgres:16-alpine` service and `pgdata` named volume to Compose. Set `DATABASE_URL` to `postgres://USER:PASSWORD@postgres:5432/radar`. Use a strong password and persist the volume.

## Cloud worker deployment (AWS ECS/Fargate)

Deploy the frontend and API in your cloud environment. Configure API `DATABASE_URL` with the PostgreSQL provider's connection URI (RDS or compatible); prefer private networking and provider-required TLS. These settings belong to the API environment:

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

# Worker container (replace {id} with an actual scanId)
docker logs -f radar-worker-scan-{id}

# Stop without deleting database data
docker compose down

# Pull and restart updated images
docker compose pull
docker pull chmod351/radar:latest
docker compose up -d
```

When scans fail, inspect API logs for task scheduling, webhook, or database errors, then worker logs for execution and network errors. Confirm API reachability and webhook-secret consistency. `docker compose down -v` deletes named volumes and may permanently remove local PostgreSQL data; back up production databases separately before upgrades.


### Known issue: Bulk `scans` status update (`status = 'running'`)

A query may fail or over-match when updating scan state globally without scoping by scan ID:

```sql
-- Failed query:
UPDATE scans
SET
  status = 'completed',
  last_activity_at = CURRENT_TIMESTAMP
WHERE status = 'running';
```
- Impact: Can mark concurrent active scans as completed prematurely or fail under lock contention when multiple scans run in parallel.

- Mitigation: Scope updates explicitly by primary key / scan_id (and expected state) inside a transaction rather than updating every row with status = 'running'

## Repositories

- [Backend Public Repository](https://github.com/radar-asm/radar-api)
- [Frontend Public Repository](https://github.com/radar-asm/radar-platform)
- [Worker Public Repository](https://github.com/radar-asm/radar-worker)
