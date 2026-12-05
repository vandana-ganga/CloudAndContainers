# Microservices with Docker and Docker Compose

This project runs four Node.js (Express) microservices in Docker containers. Docker Compose starts them together on one shared network.

| Service         | Container port | Host URL                | Purpose                                     |
|-----------------|----------------|-------------------------|---------------------------------------------|
| user-service    | 3000           | http://localhost:3000   | Returns the list of users                    |
| product-service | 3001           | http://localhost:3001   | Returns the list of products                 |
| order-service   | 3002           | http://localhost:3002   | Lists and creates orders (kept in memory)    |
| gateway-service | 3003           | http://localhost:3003   | API gateway that calls the other three       |

The gateway reaches the other services by container name, for example `http://user-service:3000`. This works because every container is on the bridge network `microservices-net`, where Docker's DNS resolves service names.

## Project structure

```
Microservices/
├── user-service/      app.js, package.json, Dockerfile, .dockerignore
├── product-service/   app.js, package.json, Dockerfile, .dockerignore
├── order-service/     app.js, package.json, Dockerfile, .dockerignore
├── gateway-service/   app.js, package.json, Dockerfile, .dockerignore
├── screenshots/       proof that the services run in Docker
├── docker-compose.yml
└── README.md
```

### What each Dockerfile does

| Instruction | Purpose |
|---|---|
| `FROM node:22-alpine` | Small official Node.js 22 LTS base image |
| `WORKDIR /usr/src/app` | Sets the working directory |
| `COPY package*.json ./` then `RUN npm install --omit=dev` | Installs dependencies in a cached layer, so they reinstall only when `package.json` changes |
| `COPY . .` | Copies the source code (`.dockerignore` leaves out `node_modules`) |
| `USER node` | Runs the app as the image's non-root `node` user |
| `EXPOSE <port>` | Declares the service port (3000, 3001, 3002 or 3003) |
| `CMD ["node", "app.js"]` | Starts the service |

### What docker-compose.yml does

- Defines all four services. Each one is built from its own folder and gets an image tag such as `microservices/user-service:1.0`.
- Maps each port to the same port on your machine: `3000:3000`, `3001:3001`, `3002:3002` and `3003:3003`.
- Puts every service on the shared bridge network `microservices-net`.
- Adds a health check that calls each service's `/health` endpoint.
- Makes the gateway wait (`depends_on` with `service_healthy`) until the user, product and order services are healthy.
- Uses `restart: unless-stopped` to restart a container if it crashes.

## Setup instructions

### Prerequisites
- Docker Desktop (Windows/macOS) or Docker Engine with the Compose v2 plugin (Linux)
- Free ports: 3000, 3001, 3002 and 3003

### Steps
```bash
# 1. Clone the repository
git clone https://github.com/vandana-ganga/CloudAndContainers.git
cd CloudAndContainers/Microservices

# 2. Build the images and start every service
docker-compose up --build          # or: docker compose up --build
#    add -d to run in the background: docker-compose up -d --build

# 3. Check that all containers are up and healthy
docker-compose ps

# 4. Stop and remove the containers and the network
docker-compose down
```

## How to test each service

Run these with `curl` in a terminal, or open the GET URLs in a browser.

> On Windows PowerShell, `curl` is an alias for another command. Use `curl.exe` or `Invoke-RestMethod <url>` instead.

### User service (port 3000)
```bash
curl http://localhost:3000/health   # {"status":"User Service is healthy"}
curl http://localhost:3000/users    # [{"id":1,"name":"John Doe"},{"id":2,"name":"Jane Smith"}]
```

### Product service (port 3001)
```bash
curl http://localhost:3001/health
curl http://localhost:3001/products # [{"id":1,"name":"Laptop","price":999},{"id":2,"name":"Phone","price":699}]
```

### Order service (port 3002)
```bash
curl http://localhost:3002/health
curl http://localhost:3002/orders   # [] until an order is created
```

### Gateway service (port 3003)
```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders

# Create an order through the gateway
curl -X POST http://localhost:3003/api/orders \
     -H "Content-Type: application/json" \
     -d '{"userId":1,"productId":2}'
# PowerShell:
# Invoke-RestMethod -Method Post -Uri http://localhost:3003/api/orders -ContentType 'application/json' -Body '{"userId":1,"productId":2}'
```

If the `/api/*` endpoints return data, the gateway is reaching the other services over the shared Docker network.

## Screenshots

**1. Containers running and healthy, images built, and all four containers on the shared network**

![docker compose ps](screenshots/docker-ps.png)

**2. Every service answering on localhost, directly and through the gateway**

![endpoint tests](screenshots/endpoints.png)

**3. Startup logs from each service**

![docker compose logs](screenshots/logs.png)

**4. Gateway endpoint `http://localhost:3003/api/users` opened in a browser**

![browser](screenshots/browser-gateway-users.png)

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `error during connect ... dockerDesktopLinuxEngine` or `Cannot connect to the Docker daemon` | Docker is not running. Start Docker Desktop and wait until it reports "Engine running", then try again. |
| `Bind for 0.0.0.0:3000 failed: port is already allocated` | Another program is using the port. Find it with `netstat -ano \| findstr :3000` (Windows) or `lsof -i :3000` (Linux/macOS) and stop it, or change the host side of the mapping, for example `"4000:3000"`. |
| Gateway returns `{"error":"Error fetching users"}` | The gateway can't reach that service. Check that every container is `healthy` with `docker-compose ps`, and that they share a network with `docker network inspect microservices-net`. Inside the network, use service names (`user-service`), not `localhost`. |
| Container exits right after starting | Read the error with `docker-compose logs <service-name>`. A typical cause is a missing dependency; rebuild with `docker-compose build --no-cache <service-name>`. |
| Code changes don't show up | The image is stale. Rebuild with `docker-compose up --build`. |
| A service stays `unhealthy` | Run `docker inspect --format '{{json .State.Health}}' <container>` to see the health-check output. |
| Orders disappear after a restart | This is expected: the order service keeps orders in memory only. |
| Start completely fresh | Run `docker-compose down --rmi local -v`, then `docker-compose up --build`. |

## Useful commands

```bash
docker-compose logs -f gateway-service   # follow one service's logs
docker-compose restart order-service     # restart one service
docker exec -it user-service sh          # open a shell inside a container
docker network ls                        # list networks (look for microservices-net)
```
