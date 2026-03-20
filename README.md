# Ramadhan CTF Multi-VPS Infrastructure Guide

> **Author:** A cybersecurity enthusiast who loves building things, gets lost in bugs, and just enjoys doing DevOps (but isn't a DevOps engineer). Always open to advice, help, recommendations, and feedback!

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Networking & Firewall](#networking--firewall)
- [Step-by-Step Setup](#step-by-step-setup)
- [docker-compose.yml Structure](#docker-composeyml-structure)
- [Whale Plugin Settings](#whale-plugin-settings)
- [Troubleshooting & Lessons Learned](#troubleshooting--lessons-learned)
- [References](#references)

---

## Overview

This repo documents a robust, production-grade CTF infrastructure using two VPS nodes (Manager/Worker or Frontend/Backend). The stack is built on CTFd, a hardened Whale plugin fork, and a custom React frontend. Orchestration is handled by Docker Compose and Swarm, with challenge containers spun up on demand.

---

## Architecture

- **Manager Node**: Runs CTFd, Whale plugin, MySQL, Redis, FRPS, and the custom frontend. Initializes Docker Swarm and manages challenge orchestration.
- **Worker Node**: Joins the Swarm, receives and runs challenge containers. No CTFd or frontend here—just muscle.
- **Frontend**: Custom React app ([RamadhanCTF-Frontend](https://github.com/Radhouen911/RamadhanCTF-Frontend)) built and deployed as a CTFd theme.
- **Backend**: CTFd ([ctfd-whale fork](https://github.com/Radhouen911/ctfd-whale-fork)), MySQL, Redis, FRP (for challenge routing), and Docker Compose.

**Directory Layout (Manager):**

```
/opt/CTFd/
  ├── CTFd/CTFd/plugins/ctfd-whale
  ├── CTFd/CTFd/themes/Ramadhan
  ├── conf/frp/
  ├── data/
  ├── docker-compose.yml
  └── .env
```

---

## Networking & Firewall

**Critical Ports:**

| Port(s)     | Protocol | Direction      | Purpose                       |
| ----------- | -------- | -------------- | ----------------------------- |
| 2377        | TCP      | Both           | Docker Swarm control          |
| 7946        | TCP/UDP  | Both           | Swarm node discovery          |
| 4789        | UDP      | Both           | Swarm overlay network         |
| 8000        | TCP      | Manager In     | CTFd web UI                   |
| 8001        | TCP      | Manager In     | FRPS HTTP (challenge routing) |
| 7897        | TCP      | Manager In     | FRPS control                  |
| 7500        | TCP      | Manager In     | FRPS dashboard                |
| 20000-30000 | TCP      | Manager/Worker | Challenge container range     |

**Firewall Checklist:**

- Open all Swarm ports (2377, 7946, 4789) bidirectionally between manager and worker.
- Open 8000, 8001, 7897, 7500 inbound to manager for web, FRP, and dashboard access.
- Ensure 20000-30000 is open for challenge containers (adjust as needed).

---

## Step-by-Step Setup

---

## Step-by-Step Setup

> **Note:** The `setup.sh` script used in production is not provided here. It automated the process below, but for security and reproducibility, you should follow these steps manually and adapt to your environment. The script handled package installs, repo cloning, Docker/Swarm/FRP setup, and permissions.

### 1. Manager Node

1. **Install Docker, Node.js, and base packages.**
2. **Clone CTFd and Whale plugin repos.**
3. **Clone and build the custom frontend as a CTFd theme.**
4. **Generate `.env` secrets if missing.**
5. **Write FRP configs and `docker-compose.yml`.**
6. **Initialize Docker Swarm and create the overlay network.**
7. **Start all services with Docker Compose.**
8. **Generate the worker join command (see `/opt/CTFd/worker-join.txt`).**

### 2. Worker Node

1. **Install Docker and base packages.**
2. **Join the Swarm as a worker using the join command from the manager.**
3. **Get the node info for labeling.**

docker node update --label-add ctfd.worker=true <node-id>

### 3. Label the Worker (on Manager)

```bash
docker node update --label-add ctfd.role=worker <node-id>
docker node update --label-add ctfd.worker=true <node-id>
```

**Why label the worker?**

Labeling nodes in Docker Swarm lets Whale and CTFd target only the intended nodes for challenge container scheduling. This prevents accidental deployment of challenges on the manager or on nodes not meant for running user workloads. The `ctfd.role=worker` and `ctfd.worker=true` labels are used by the Whale plugin to filter eligible nodes.

### 4. Whale Plugin Admin Settings

- Docker API URL: `tcp://socket-proxy:2375`  
  _Why?_ The socket-proxy container exposes a filtered Docker API over TCP, so CTFd/Whale can manage containers without direct access to the Docker socket. This is a security best practice—no raw `/var/run/docker.sock` in the app container, just a tightly scoped proxy.\_
- FRP API URL: `http://frpc:7400`
- FRP network: `frp_containers`
- Domain suffix: `yourdomain.tld`
- FRP HTTP Port: `80` (if Nginx terminates TLS)

### 6. Nginx (TLS Termination & Routing)

- Terminate TLS on 443, proxy to CTFd (8000) and FRPS (8001) as needed.
- Example config:

  ```nginx
  server {
      listen 443 ssl;
      server_name ramadanctf26.espark.tn;
      ssl_certificate /etc/nginx/certs/cert.pem;
      ssl_certificate_key /etc/nginx/certs/privkey.pem;
      location / {
          proxy_pass http://ctfd:8000;
          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-Proto https;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      }
  }

  server {
      listen 443 ssl;
      server_name ~^(?<sub>.+)\.espark\.tn$;
      ssl_certificate /etc/nginx/certs/cert.pem;
      ssl_certificate_key /etc/nginx/certs/privkey.pem;
      location / {
          proxy_pass http://frps:8001;
          proxy_set_header Host $host;
          proxy_set_header X-Forwarded-Proto https;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_http_version 1.1;
          proxy_set_header Connection "";
      }
  }
  ```

---

## docker-compose.yml Structure

```yaml
services:
  socket-proxy:
    image: ghcr.io/tecnativa/docker-socket-proxy:latest
    environment:
      CONTAINERS: 1
      IMAGES: 1
      NETWORKS: 1
      SERVICES: 1
      TASKS: 1
      NODES: 1
      SWARM: 1
      INFO: 1
      POST: 1
      PING: 1
      VERSION: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - internal
    read_only: true
    tmpfs:
      - /run
      - /tmp

  ctfd:
    build: .
    restart: unless-stopped
    user: "1000:1000"
    ports:
      - "8000:8000"
    env_file: .env
    environment:
      DOCKER_HOST: tcp://socket-proxy:2375
      FLASK_SKIP_DOTENV: "1"
    volumes:
      - ./.env:/opt/CTFd/.env:ro
      - ./data/ctfd/logs:/var/log/CTFd
      - ./data/ctfd/uploads:/var/uploads
      - ./CTFd:/opt/CTFd/CTFd
    networks:
      - internal
      - frp_containers
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
      frpc:
        condition: service_started
      socket-proxy:
        condition: service_started

  db:
    image: mysql:8.0
    restart: unless-stopped
    env_file: .env
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-authentication-plugin=mysql_native_password
    volumes:
      - ./data/mysql:/var/lib/mysql
    networks:
      - internal
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 6

  cache:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes
    volumes:
      - ./data/redis:/data
    networks:
      - internal

  frps:
    image: fatedier/frps:v0.61.1
    restart: unless-stopped
    command: -c /etc/frp/frps.toml
    volumes:
      - ./conf/frp/frps.toml:/etc/frp/frps.toml:ro
    ports:
      - "7897:7897"
      - "8001:8001"
      - "7500:7500"
    networks:
      - internal
      - frp_containers

  frpc:
    image: fatedier/frpc:v0.61.1
    restart: unless-stopped
    command: -c /etc/frp/frpc.toml
    volumes:
      - ./conf/frp/frpc.toml:/etc/frp/frpc.toml
    depends_on:
      - frps
    networks:
      - frp_containers

networks:
  internal:
    driver: bridge
  frp_containers:
    external: true # created as overlay so Whale challenge containers can join it
```

---

## Whale Plugin Settings

| Setting        | Value                     |
| -------------- | ------------------------- |
| Docker API URL | `tcp://socket-proxy:2375` |
| FRP API URL    | `http://frpc:7400`        |
| FRP network    | `frp_containers`          |
| Domain suffix  | `yourdomain.tld`          |
| FRP HTTP Port  | `80`                      |

---

## Troubleshooting & Lessons Learned

### 1. `.env` Permission Denied

- **Symptom:** CTFd container throws `PermissionError: /opt/CTFd/.env`.
- **Fix:** Ensure `.env` is owned by UID/GID 1000 and is world-readable:
  ```bash
  sudo chown 1000:1000 /opt/CTFd/.env
  sudo chmod 644 /opt/CTFd/.env
  ```

### 2. Whale Admin Docker 403

- **Symptom:** Whale admin panel fails to save Docker settings, `/info` returns 403.
- **Fix:** Set `INFO: 1` in socket-proxy env, then restart `socket-proxy` and `ctfd` containers.

### 3. HTTP Request Sent to HTTPS Port

- **Symptom:** Challenge URLs fail with protocol mismatch.
- **Fix:** Keep Whale FRP HTTP port at `80` if Nginx terminates TLS on 443. Don’t set it to 443 unless you know exactly what you’re doing.

---

## References

- [ctfd-whale fork](https://github.com/Radhouen911/ctfd-whale-fork)
- [RamadhanCTF-Frontend](https://github.com/Radhouen911/RamadhanCTF-Frontend)
- [FRP (Fast Reverse Proxy)](https://github.com/fatedier/frp)
- [Docker Swarm Networking](https://docs.docker.com/engine/swarm/networking/)

---

**If you made it this far without breaking prod, congrats. If not, welcome to the club.**
