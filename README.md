# Multi-environment Ticket Management System

A local Docker Compose deployment of a React frontend, separate Flask development and production backends, and MongoDB. The frontend displays tickets from the selected backend, and MongoDB stores data in a persistent Docker volume.

## Quick start

### Prerequisites

- Windows with Docker Desktop installed and running (or Docker Engine with Compose v2)
- PowerShell

From the repository root:

```powershell
docker --version
docker compose version
docker compose up -d --build
docker compose ps
```

Open the frontend at [http://localhost:3000](http://localhost:3000). Select either environment to view its tickets.

To follow service startup:

```powershell
docker compose logs -f
```

Press `Ctrl+C` to stop following logs; this does not stop the containers. To stop the application:

```powershell
docker compose down
```

The MongoDB data volume is preserved when containers are stopped. To remove the containers **and permanently delete the stored data**, run `docker compose down -v`.

## Services and access URLs

| Service | Host port | URL / purpose |
|---|---:|---|
| React frontend (served by Nginx) | 3000 | [http://localhost:3000](http://localhost:3000) |
| Development backend (Flask) | 3001 | [http://localhost:3001](http://localhost:3001); API: `/api/tickets` |
| Production backend (Flask) | 3002 | [http://localhost:3002](http://localhost:3002); API: `/api/tickets` |
| MongoDB | Internal only | Available to the other Compose services as `mongo:27017` |

The frontend environment pages are [Development](http://localhost:3000/dev) and [Production](http://localhost:3000/prod). Each page fetches tickets from the corresponding backend API.

## Configuration

Compose reads the backend configuration from `backend/dev/.env` and `backend/prod/.env`. Each file needs a port and a MongoDB URI reachable from inside the Compose network. For a local deployment, use the Compose service name `mongo` rather than `localhost`.

Example development configuration:

```dotenv
PORT=3001
MONGO_URI=mongodb://mongo:27017/tickets_dev
```

Example production configuration:

```dotenv
PORT=3002
MONGO_URI=mongodb://mongo:27017/tickets_prod
```

Use distinct database names to keep development and production ticket data separate. Do not put real credentials or other secrets in files that will be pushed to a public repository.

## Deployment and verification

Build and start all four services:

```powershell
docker compose up -d --build
```

Check container status and the backend APIs:

```powershell
docker compose ps
curl.exe http://localhost:3001/api/tickets
curl.exe http://localhost:3002/api/tickets
curl.exe -I http://localhost:3000/
```

The APIs return JSON with an `environment` field and a `tasks` array. The screenshots in [`screenshots/`](screenshots/) record the successful local deployment, API responses, web pages, logs, network, and restart test.

Useful operational commands:

```powershell
# Follow logs for one service
docker compose logs -f backend-dev
docker compose logs -f backend-prod
docker compose logs -f frontend
docker compose logs -f mongo

# Restart services and check status
docker compose restart
docker compose ps

# Check Compose network and connected containers
docker network ls
docker network inspect multienv-deployment-tapaskumarbiswal_multienv-net
```

Compose generates a network name from the project directory and the configured network name. If the `docker network inspect` command does not find it, use the name shown by `docker network ls`.

## Implementation overview

- `docker-compose.yml` builds the two Flask backends and frontend, starts MongoDB, maps ports 3000–3002 to the host, and joins the services to a bridge network.
- `backend/dev/` and `backend/prod/` each contain a Flask app and Dockerfile. Their API endpoints return ticket data from MongoDB; the development app runs with Flask debug enabled, while production debug is disabled.
- `frontend/` builds the React app and serves its static output with Nginx. The `/dev` and `/prod` routes request data from ports 3001 and 3002 respectively.
- The `mongo-data` named volume preserves MongoDB files across container restarts and `docker compose down` (but not `docker compose down -v`).

## Troubleshooting

### A port is already in use

Stop the other process using port 3000, 3001, or 3002, then run `docker compose up -d` again. Check what is running with:

```powershell
docker compose ps
```

### A backend cannot connect to MongoDB

Check that `MONGO_URI` uses `mongo` as the hostname and that the required database name is set. Then inspect startup logs:

```powershell
docker compose logs --tail=50 mongo backend-dev backend-prod
```

### A service is not running or a page/API does not load

Inspect status and logs, then rebuild if you changed a Dockerfile, dependency, or frontend source:

```powershell
docker compose ps
docker compose logs --tail=100
docker compose up -d --build
```

If a host port is unreachable, confirm Docker Desktop is running and that the host port mapping appears in `docker compose ps`.

## Assumptions and limitations

- This evidence documents a local Windows 11 deployment; no EC2 instance or cloud security group was used.
- Docker Compose provides the service network. MongoDB is not published to a host port in the Compose configuration.
- The development Flask server has debug mode enabled and is intended only for local development, not public production use.
- The frontend makes browser requests to the backend ports on the same host. For access from another machine, the host firewall and frontend API addressing would need to be configured accordingly.

## VIVA demonstration

For a live demonstration, start the stack from the repository root and keep it running:

```powershell
docker compose up -d
docker compose ps
```

Then show the following in a browser:

1. Open [http://localhost:3000](http://localhost:3000) and select Development.
2. Show the development tickets at [http://localhost:3000/dev](http://localhost:3000/dev), then open the Production page at [http://localhost:3000/prod](http://localhost:3000/prod).
3. If demonstrating ticket creation, add one from the development backend at [http://localhost:3001](http://localhost:3001) and another from the production backend at [http://localhost:3002](http://localhost:3002), then refresh each matching frontend page.
4. In PowerShell, show the API responses and service logs:

   ```powershell
   curl.exe http://localhost:3001/api/tickets
   curl.exe http://localhost:3002/api/tickets
   docker compose logs --tail=20
   ```

Explain that Compose connects the frontend and both backends on a bridge network, while the named MongoDB volume preserves database files when containers are restarted. Stop the stack after the demonstration with `docker compose down`.

## Deployment evidence

The following screenshots are saved in [`screenshots/`](screenshots/). The main application views are shown here:

| Frontend home | Development tickets | Production tickets |
|---|---|---|
| ![Frontend home page](screenshots/localhost3000.png) | ![Development tickets page](screenshots/localhost3000_dev_1.png) | ![Production tickets page](screenshots/localhost3000_prod_1.png) |

Evidence file index:

| Evidence | Screenshot |
|---|---|
| Windows, Docker, and Compose versions | [`System_Info.png`](screenshots/System_Info.png), [`docker_And_docker_compose_version.png`](screenshots/docker_And_docker_compose_version.png) |
| Build output and Docker Hub | [`Build_OutPut.png`](screenshots/Build_OutPut.png), [`docker_hub.png`](screenshots/docker_hub.png) |
| Running containers and Compose status | [`docker_ps.png`](screenshots/docker_ps.png), [`docker compose ps.png`](screenshots/docker%20compose%20ps.png) |
| Frontend home, dev, and prod pages | [`localhost3000.png`](screenshots/localhost3000.png), [`localhost3000_dev.png`](screenshots/localhost3000_dev.png), [`localhost3000_dev_1.png`](screenshots/localhost3000_dev_1.png), [`localhost3000_prod.png`](screenshots/localhost3000_prod.png), [`localhost3000_prod_1.png`](screenshots/localhost3000_prod_1.png) |
| Backend pages | [`localhost3001.png`](screenshots/localhost3001.png), [`localhost3002.png`](screenshots/localhost3002.png) |
| API responses and network inspection | [`curl_tests_1.png`](screenshots/curl_tests_1.png), [`network-inspect.png`](screenshots/network-inspect.png) |
| Service logs | [`backend_log_dev_prod.png`](screenshots/backend_log_dev_prod.png), [`frontend_logs.png`](screenshots/frontend_logs.png), [`mango_logs.png`](screenshots/mango_logs.png) |
| Restart / persistence check | [`Persistence test.png`](screenshots/Persistence%20test.png) |
