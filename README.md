# Docker Compose Lab

A hands-on Docker Compose project demonstrating how to deploy and manage an Nginx web server using Docker Compose, Bind Mounts, Port Mapping, and Health Checks.

## Project Architecture

```text
docker-compose-lab/
├── compose.yaml
└── website/
    └── index.html
```

### Technologies Used

- Docker Engine
- Docker Compose
- Nginx (Alpine)
- Linux (Ubuntu on AWS EC2)

## Configuration

The project uses the following Docker Compose configuration:

```yaml
services:
  web:
    image: nginx:alpine
    container_name: compose-web
    ports:
      - "8086:80"
    volumes:
      - ./website:/usr/share/nginx/html
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

## Key Concepts Practiced

### 1. Docker Compose

Used Docker Compose to define and manage the Nginx service through a YAML configuration file.

### 2. Port Mapping

Mapped host port `8086` to container port `80`.

Access the application locally on the EC2 instance:

```bash
curl http://localhost:8086
```

### 3. Bind Mount

Mounted the host directory `./website` into the Nginx document root:

```yaml
volumes:
  - ./website:/usr/share/nginx/html
```

This allows changes to the website files on the EC2 host to appear immediately inside the container without rebuilding the image or restarting the service.

### 4. Health Check

Configured a health check to verify that Nginx responds successfully.

- Interval: 30 seconds
- Timeout: 5 seconds
- Retries: 3
- Start period: 10 seconds

Verified the container health using:

```bash
sudo docker inspect compose-web --format '{{json .State.Health}}'
```

Expected status:

```text
healthy
```

## Docker Compose Commands Practiced

| Command | Purpose |
|---|---|
| `docker compose config` | Validate Compose configuration |
| `docker compose up -d` | Create and start services |
| `docker compose ps` | Check service status |
| `docker compose logs` | View service logs |
| `docker compose stop` | Stop services |
| `docker compose start` | Start stopped services |
| `docker compose down` | Remove containers and project networks |

## How to Run

Clone the repository, then navigate to the project directory:

```bash
cd docker-compose-lab
```

Start the application:

```bash
sudo docker compose up -d
```

Check the service:

```bash
sudo docker compose ps
```

Test the application:

```bash
curl http://localhost:8086
```

Stop and remove the project containers and networks:

```bash
sudo docker compose down
```

## Learning Outcomes

Through this project, I practiced:

- Container orchestration using Docker Compose.
- Managing services through YAML configuration.
- Port mapping and container networking.
- Bind Mounts and persistent host files.
- Live application updates without rebuilding images.
- Docker Health Checks and container health inspection.
- Managing the Docker Compose lifecycle.

---

**Project Type:** Hands-on Cloud & Docker Engineering Lab  
**Environment:** AWS EC2 – Ubuntu Linux
