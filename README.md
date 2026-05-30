# 🐳 Microservices Containerization — Docker & Docker Compose

[![Docker](https://img.shields.io/badge/Docker-20.10+-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Node.js](https://img.shields.io/badge/Node.js-18%20LTS-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Docker Compose](https://img.shields.io/badge/Docker--Compose-3.8-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

> **Submission for**: Microservices Containerization Assessment  
> **Forked from**: [mohanDevOps-arch/Microservices-Task](https://github.com/mohanDevOps-arch/Microservices-Task)

---

## 📐 Architecture Overview

![Architecture Diagram](./screenshots/architecture-diagram.png)

This project containerizes **4 Node.js microservices** using Docker and orchestrates them with Docker Compose over a shared bridge network (`microservices-network`).

| Service | Port | Description |
|---|---|---|
| **User Service** | `3000` | Returns a list of users |
| **Product Service** | `3001` | Returns a list of products |
| **Order Service** | `3002` | Returns a list of orders |
| **Gateway Service** | `3003` | API Gateway — proxies requests to all services |

---

## 🗂️ Repository Structure

```
submission/
├── user-service/
│   └── Dockerfile              # Dockerfile for User Service (Port 3000)
├── product-service/
│   └── Dockerfile              # Dockerfile for Product Service (Port 3001)
├── order-service/
│   └── Dockerfile              # Dockerfile for Order Service (Port 3002)
├── gateway-service/
│   └── Dockerfile              # Dockerfile for Gateway Service (Port 3003)
├── docker-compose.yml          # Orchestrates all 4 services
├── screenshots/
│   ├── architecture-diagram.png    # System architecture diagram
│   ├── docker-compose-up.png       # docker-compose up output
│   ├── services-running.png        # All containers running (docker ps)
│   ├── user-service-test.png       # curl http://localhost:3000/users
│   ├── product-service-test.png    # curl http://localhost:3001/products
│   ├── order-service-test.png      # curl http://localhost:3002/orders
│   └── gateway-service-test.png    # curl http://localhost:3003/api/users
└── README.md                   # This file
```

---

## ✅ Prerequisites

Before you begin, ensure you have the following installed:

- **Docker** — version 20.10 or later: [Install Docker](https://docs.docker.com/get-docker/)
- **Docker Compose** — version 3.8 or later (included with Docker Desktop)
- **Git** — to clone the repository

```bash
# Verify your installations
docker --version
docker compose version
git --version
```

---

## 🚀 Setup & Running Instructions

### Step 1 — Clone the Forked Repository

```bash
# Clone your forked repo
git clone https://github.com/<YOUR_GITHUB_USERNAME>/Microservices-Task.git

# Navigate into the project directory
cd Microservices-Task
```

### Step 2 — Build and Start All Services

```bash
# Build Docker images and start all 4 services in detached mode
docker compose up --build -d
```

> **Note:** The first run will download the `node:18-alpine` image and install dependencies — this may take 1-2 minutes. Subsequent runs will use cached layers.

### Step 3 — Verify All Containers Are Running

```bash
# Check the status of all running containers
docker ps
```

You should see 4 containers running:
```
CONTAINER ID   IMAGE                   STATUS         PORTS
xxxxxxxxxxxx   gateway-service         Up (healthy)   0.0.0.0:3003->3003/tcp
xxxxxxxxxxxx   user-service            Up (healthy)   0.0.0.0:3000->3000/tcp
xxxxxxxxxxxx   product-service         Up (healthy)   0.0.0.0:3001->3001/tcp
xxxxxxxxxxxx   order-service           Up (healthy)   0.0.0.0:3002->3002/tcp
```

### Step 4 — View Container Logs

```bash
# View logs from all services simultaneously
docker compose logs -f

# View logs from a specific service
docker compose logs -f user-service
docker compose logs -f gateway-service
```

### Step 5 — Stop All Services

```bash
# Stop and remove all containers, networks
docker compose down

# Stop AND remove volumes (if any)
docker compose down -v
```

---

## 🧪 Testing Each Service

### 🟢 User Service — Port 3000

```bash
# List all users
curl http://localhost:3000/users

# Health check
curl http://localhost:3000/health
```

**Expected Response:**
```json
[
  { "id": 1, "name": "John Doe", "email": "john@example.com" },
  { "id": 2, "name": "Jane Smith", "email": "jane@example.com" }
]
```

---

### 🟣 Product Service — Port 3001

```bash
# List all products
curl http://localhost:3001/products

# Health check
curl http://localhost:3001/health
```

**Expected Response:**
```json
[
  { "id": 1, "name": "Product A", "price": 29.99 },
  { "id": 2, "name": "Product B", "price": 49.99 }
]
```

---

### 🟠 Order Service — Port 3002

```bash
# List all orders
curl http://localhost:3002/orders

# Health check
curl http://localhost:3002/health
```

**Expected Response:**
```json
[]
```

---

### 🔵 Gateway Service — Port 3003 (API Gateway)

The gateway proxies all requests to internal services. Access everything through port `3003`:

```bash
# Get users via gateway
curl http://localhost:3003/api/users

# Get products via gateway
curl http://localhost:3003/api/products

# Get orders via gateway
curl http://localhost:3003/api/orders

# Gateway health check
curl http://localhost:3003/health
```

**Or test in browser:**
- http://localhost:3000/users
- http://localhost:3001/products
- http://localhost:3002/orders
- http://localhost:3003/api/users

---

## 🌐 Docker Network

All services communicate over a shared Docker bridge network named `microservices-network`. This allows services to reference each other by **container name** instead of IP address:

| Internal DNS Name | Resolves To |
|---|---|
| `user-service` | User Service container |
| `product-service` | Product Service container |
| `order-service` | Order Service container |
| `gateway-service` | Gateway Service container |

The Gateway uses these internal names: `http://user-service:3000`, `http://product-service:3001`, etc.

---

## 🔍 Useful Docker Commands

```bash
# Rebuild a specific service without stopping others
docker compose up --build -d user-service

# Inspect the shared network
docker network inspect microservices-network

# Execute a shell inside a running container (for debugging)
docker exec -it user-service sh

# Check health status of all containers
docker inspect --format='{{.Name}} - {{.State.Health.Status}}' $(docker ps -q)

# Remove all stopped containers, unused images
docker system prune -f
```

---

## 🛠️ Troubleshooting

### ❌ Port Already in Use

```bash
# Check what's using a port (e.g., 3000)
lsof -i :3000

# Kill the process
kill -9 <PID>
```

### ❌ Container Exits Immediately

```bash
# Check container logs for errors
docker compose logs user-service

# Verify the Dockerfile CMD is correct
docker compose config
```

### ❌ Gateway Cannot Reach Services

This usually means the services are not on the same Docker network.

```bash
# Verify all services are on microservices-network
docker network inspect microservices-network

# Recreate everything from scratch
docker compose down
docker compose up --build -d
```

### ❌ Image Build Fails

```bash
# Clean Docker build cache and rebuild
docker builder prune -f
docker compose build --no-cache

# Check for npm install errors in logs
docker compose logs
```

### ❌ `npm install` fails during build

Ensure `package.json` exists in each service directory. The Dockerfile copies `package*.json` before running `npm install`.

---

## 📸 Screenshots Guide

After running the services, take the following screenshots for submission:

| Screenshot File | What to Capture | How |
|---|---|---|
| `docker-compose-up.png` | Terminal showing `docker compose up --build` output | Run command in terminal |
| `services-running.png` | `docker ps` showing all 4 containers Up | Run `docker ps` |
| `user-service-test.png` | Browser or terminal showing `/users` response | `curl localhost:3000/users` or browser |
| `product-service-test.png` | Browser or terminal showing `/products` response | `curl localhost:3001/products` |
| `order-service-test.png` | Browser or terminal showing `/orders` response | `curl localhost:3002/orders` |
| `gateway-service-test.png` | Browser or terminal showing gateway response | `curl localhost:3003/api/users` |

Save all screenshots to the `screenshots/` folder.

---

## 📦 Dockerfile Summary

Each service uses the same battle-tested Dockerfile pattern:

```dockerfile
FROM node:18-alpine        # Lightweight base image (~50MB vs ~900MB full)
WORKDIR /app               # Set working directory
COPY package*.json ./      # Copy dependency manifest (cache optimization)
RUN npm install --only=production  # Install production deps only
COPY . .                   # Copy source code
EXPOSE <PORT>              # Document the port
CMD ["node", "app.js"]     # Start the service
```

**Why `node:18-alpine`?**
- ✅ LTS version — stable and actively maintained
- ✅ Alpine Linux base — ~50MB image size (vs 900MB+ for `node:18`)
- ✅ Minimal attack surface for production use

---

## 📋 docker-compose.yml Summary

```yaml
version: '3.8'

networks:
  microservices-network:          # Shared bridge network
    driver: bridge

services:
  user-service:
    build: ...
    ports: ["3000:3000"]          # host:container port mapping
    networks: [microservices-network]

  product-service:
    ports: ["3001:3001"]

  order-service:
    ports: ["3002:3002"]

  gateway-service:
    ports: ["3003:3003"]
    depends_on:                   # Start after other services
      - user-service
      - product-service
      - order-service
```

### Docker Execution Status
Below is the screenshot showing the four services running smoothly in Docker

![Docker Execution Status](./screenshots/08-docker-desktop-containers.png)

---

## 👨‍💻 Author

- **GitHub**: [@YOUR_USERNAME](https://github.com/kaushalpatil205)
- **Assessment**: Microservices Containerization Assessment


---

## 📄 License

This project is based on [mohanDevOps-arch/Microservices-Task](https://github.com/mohanDevOps-arch/Microservices-Task), licensed under the [Apache 2.0 License](LICENSE).
