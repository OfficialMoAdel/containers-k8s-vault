---
title: Docker Complete Notes
aliases:
  - Docker Notes
  - ملاحظات دوكر
tags:
  - docker
  - devops
  - containers
  - study-notes
date: 2026-11-07
status: in-progress
---
# Docker Complete Notes (Beginner to Advanced)

## Resources & References

| Type                            | Resource                                                                                                                        |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Official docs                   | [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)                                                           |
| Official docs                   | [What is a Dockerfile? (GeeksforGeeks)](https://www.geeksforgeeks.org/cloud-computing/what-is-dockerfile/)                      |
| Runtime                         | [containerd releases](https://github.com/containerd/containerd/releases)                                                        |
| Course notes                    | [MuhanedAhmed — Notes on Docker (PDF)](https://github.com/MuhanedAhmed/Courses-Notes/blob/main/Notes%20on%20Docker.pdf)         |
| Course notes                    | [xavki — devopsland/docker](https://gitlab.com/xavki/devopsland/-/tree/master/docker)                                           |
| Course notes                    | [ahmedsami76 — containers](https://github.com/ahmedsami76/containers)                                                           |
| Tools                           | [traefik-manager](https://github.com/chr0nzz/traefik-manager) — Traefik UI                                                      |
| Tools                           | [dockerfile-roast](https://github.com/immanuwell/dockerfile-roast) — lint/review Dockerfiles                                    |
| Tools                           | [DevPod](https://devpod.sh/) — dev environments as containers                                                                   |
| Tools                           | [lazyjournal](https://github.com/Lifailon/lazyjournal) — TUI for journal & container logs                                       |
| Sample app                      | [atsea-sample-shop-app — docker-stack.yml](https://github.com/dockersamples/atsea-sample-shop-app/blob/master/docker-stack.yml) |
| A small, fast container runtime | https://github.com/libracoder/kiri                                                                                              |

## Table of Contents
- [[#Docker Big Picture]]
- [[#Docker Basics]]
- [[#Docker Setup & Post-Install]]
- [[#Docker Architecture]]
- [[#Image vs Container vs Dockerfile]]
- [[#Dockerfile Explained]]
- [[#Docker Image Layers]]
- [[#Docker Container Lifecycle]]
- [[#Docker Networking and Storage]]
- [[#Docker Compose]]
- [[#Hands-on Lab — Flask App]]
- [[#Docker Commands Cheat Sheet]]
- [[#Docker Interview Questions]]
- [[#Resources & References]]
- [[#To Be Continued]]

---

## Docker Big Picture

> [!abstract] Docker Complete Notes — Beginner to Advanced
> Docker is an open-source platform to **Build, Ship, and Run** applications in containers.

| Concept      | Key Points |
| ------------ | ---------- |
| **Containers** | Isolated Environment • Lightweight • Portability |
| **Images** | Read-only template • Built using Dockerfile • Layers |
| **Dockerfile** | Build your own image • Set instructions • Define environment |
| **Docker** | Open source platform • Build, Ship, Run • Manage containers |
| **Compose** | Run multi-container app • `docker-compose.yml` • Manage services |
| **Networking** | Bridge network • Host network • Custom network |
| **Volumes** | Persistent storage • Share data • Not lost on container delete |
| **Linux** | Base OS • Namespaces • cgroups |
| **Cloud** | Deploy on cloud • Docker Hub • ACR, ECR, GCR |
| **Terminal** | Docker CLI • Important Commands • Troubleshooting |
| **CI/CD** | Automated build • Test & Deploy • Integrate with Jenkins |
| **Kubernetes** | Container Orchestration • Scale & Manage • Deploy Containers |

> [!info] What You Will Learn
> - [x] 8 Detailed Notes
> - [x] Step by Step Examples
> - [x] Real-time Use Cases
> - [x] Architecture & Concepts
> - [x] Interview Ready Topics
> - [x] Important Docker Commands Cheat Sheet

---

## Docker Basics

> [!abstract] 1. What is Docker?
> Docker is an **open-source platform** to build, ship, and run applications in containers. Containers help applications **run consistently** across environments.

### 2. Why was Docker created?
- "Works on my machine" problem
- Different environments
- Heavy virtual machines
- Complex configuration
- Slow deployment

### 3. Benefits of Docker
- **Lightweight** — Uses fewer resources.
- **Portable** — Build once, run anywhere.
- **Consistent** — Same environment across systems.
- **Fast deployment** — Starts quickly.
- **Isolation** — Containers run separately.
- **Scalability** — Scale applications easily.

### The Docker Stack

| Layer | Notes |
| ----- | ----- |
| **Application** | Our Application • Code • Runs inside container |
| **Docker Container** | Lightweight • Portable • Isolated • Consistent |
| **Host OS** | Provides OS resources • Linux / Windows • Runs Docker Engine |
| **Infrastructure** | Laptop • Server • Cloud (AWS, Azure, GCP etc.) |

### 4. VM vs Docker

```mermaid
flowchart TB
    subgraph VM["Virtual Machine (VM) — Heavy & Slow"]
        A["Apps 1-3 + Bins/Libs"] --> B["Guest OS (per app)"] --> C["Hypervisor"] --> D["Host OS"]
    end
    subgraph DC["Docker (Container) — Lightweight & Fast"]
        E["Apps 1-3 + Bins/Libs"] --> F["Docker Engine"] --> G["Host OS"]
    end
    D --> H["Infrastructure (Laptop / Server / Cloud)"]
    G --> H
```

> [!note] Key difference
> VMs virtualize the **hardware** (each app carries a full Guest OS over a Hypervisor). Docker virtualizes the **OS** — all containers share one Host OS through the **Docker Engine**, so they are lightweight and fast.

---


## Docker Setup & Post-Install

> [!abstract]
> On Linux, Docker commands fail with ==permission denied== unless you use `sudo`. The fix: add your user to the ==docker group==.

1. Why `sudo` is needed
The CLI talks to the daemon via the Unix socket `/var/run/docker.sock` (owned by `root:docker`).
No group membership → every command needs `sudo`.

2. Add your user to the docker group
```bash
getent group docker                  # check the group + its members
groups                               # show your current groups
sudo usermod -aG docker <username>   # append user to the docker group
newgrp docker                        # apply now (or log out / log in)
docker info                          # verify: works without sudo
```

> [!warning] Security note
> The docker group is ==root-equivalent== — members fully control the daemon. Only add trusted users.
> Always use ==`-aG`== — without `-a` the user is removed from all other groups.
> See [[archive/Linux Fundamentals#16. User & Group Management]].

3. Verify the daemon is running
```bash
docker info                  # client + server information
ps -elf | grep dockerd       # the Docker daemon
ps -elf | grep containerd    # the container runtime
```

> [!tip] Remember
> `getent group docker` → who is in the group.
> `groups` → which groups you belong to.
> Group changes need a ==new login== (or `newgrp docker`).

## Docker Architecture

> [!abstract]
> Docker follows a **Client–Server Architecture**.

### 1. Docker Client
- User interacts with Docker using Docker CLI (Command Line Interface) or REST API.
- Sends commands like build, run, pull, push etc. to Docker Daemon.

### 2. Docker Daemon (dockerd)
- Listens to Docker API requests and manages Docker objects like images, containers, networks and volumes.
- Runs in the background on the host machine.

### 3. Docker Images
- Read-only templates used to create containers.
- Built using a Dockerfile.
- Stored in Docker Hub or local system.

### 4. Containers
- Runnable instances of images.
- Lightweight, isolated and portable.
- Each container has its own filesystem, process space and network.

### 5. Networks
- Enable communication between containers.
- Provide network isolation.
- Types: bridge, host, overlay, macvlan etc.

### 6. Volumes
- Used to persist data generated by containers even if the container is removed.
- Helps in data sharing between containers.

### 7. Docker Hub
- A cloud registry service to store, share and distribute Docker images.
- Public and private repositories available.
### 8.containerd & runc (The Runtime Stack)
`dockerd` does not run containers itself — it delegates to ==containerd==, which uses ==runc== to create them.
containerd manages the container lifecycle (`start | stop | pause | rm`), image pulls and storage.
Initially developed by ==Docker, Inc.==, then donated to the ==CNCF==.

```mermaid
flowchart LR
    CLI["Docker CLI"] --> D["dockerd (Daemon)"]
    D --> C["containerd (Runtime Manager)"]
    C --> R["runc (OCI Runtime)"]
    R --> CT["Container"]
```

```bash
ps -elf | grep containerd    # runs as a background process
```

> [!info] Releases
> [containerd — latest release information](https://github.com/containerd/containerd/releases)
> 
### Architecture Flow

```mermaid
flowchart TB
    Dev["Developer (You) — writes Docker commands using CLI or API"]
    Client["Docker Client (CLI) — sends commands (build, run, pull, push)"]
    Daemon["Docker Daemon (dockerd) — manages all Docker objects"]
    Engine["Docker Engine — core component that builds and runs containers"]
    Images["Images — read-only templates"]
    Containers["Containers — runnable instances"]
    Networks["Networks — enable communication"]
    Volumes["Volumes — persistent data storage"]
    Hub["Docker Hub — store, share and distribute images"]
    Dev --> Client --> Daemon --> Engine
    Engine --> Images
    Engine --> Containers
    Engine --> Networks
    Containers --> Volumes
    Images --> Hub
```

> [!success] Key Points
> - Docker uses a client–server architecture.
> - Docker Daemon (dockerd) is the core of Docker.
> - Images are used to create containers.
> - Containers are lightweight and portable.
> - Networks enable communication between containers.
> - Volumes provide persistent data storage.
> - Docker Hub stores and distributes images.

> [!tip] Remember
> - Build once
> - Run anywhere
> - Share easily
> - Scale as per requirement
> - Persistent data using volumes

---

## Image vs Container vs Dockerfile

### 1. Image
- An image is a **read-only template** that contains the application, dependencies, libraries, tools and other files required to run the app.
- Images are used to create containers.

### 2. Container
- A container is a **running instance** of an image.
- Containers are lightweight, isolated and portable.
- Each container has its own filesystem, process space and network.

### 3. Dockerfile
- A Dockerfile is a **text file** that contains a set of instructions to build a Docker image.
- It is used by Docker to automate the image creation process.

### 4. Comparison Table

| Feature | Image | Container | Dockerfile |
| ------- | ----- | --------- | ---------- |
| Definition | Read-only template | Running instance | Instruction file |
| State | Static | Dynamic | N/A |
| Purpose | To create containers | To run applications | To build images |
| Change | Cannot be changed | Can be changed (temporary) | Can be edited |
| Life Cycle | Permanent until deleted | Temporary (can be stopped/removed) | Persistent |
| Size | Larger | Smaller (only required layers) | Very small |
| Example | `mysql:8.0`, `nginx:latest` | Running nginx container | `Dockerfile` |

### 5. Overview Diagram

```mermaid
flowchart TB
    DF["Dockerfile — contains instructions to build an image"] -->|docker build| IMG["Image — built using Dockerfile (read-only template)"]
    IMG -->|docker run| CTR["Container — running instance of image"]
    CTR --> HOST["Host OS — runs containers on the host OS"]
```

### 6. Docker Lifecycle

```mermaid
flowchart LR
    A["Dockerfile (Instruction file)"] -->|docker build| B["Image (Read-only template)"]
    B -->|docker run| C["Container (Running instance)"]
    C -->|docker stop| D["Stopped Container"]
    D -->|docker rm| E["Removed"]
```

> [!quote] Key Takeaway
> Build once → Run anywhere → Lightweight → Portable → Consistent

---

## Dockerfile Explained

> [!abstract] 1. What is Dockerfile?
> - A Dockerfile is a **text file** that contains a set of instructions to build a Docker image automatically.
> - It defines the environment, dependencies, configuration and commands to run the app.
>
> **Dockerfile → Image → Container**

### 2. Sample Dockerfile

```dockerfile
FROM ubuntu:22.04                      # Base image
WORKDIR /app                           # Set working directory
COPY . /app                            # Copy files to image
RUN apt update && apt install -y python3   # Install python
RUN pip3 install flask                 # Install flask
ENV FLASK_ENV=production               # Set environment
EXPOSE 5000                            # Expose port
CMD ["python3", "app.py"]              # Default command
```

### 3. Important Instructions

| Instruction | Purpose |
| ----------- | ------- |
| `FROM` | Specifies the base image. |
| `WORKDIR` | Sets the working directory inside the container. |
| `COPY` | Copies files or directories from host to container. |
| `ADD` | Similar to COPY, also supports URLs and auto-extracts `.tar` files. |
| `RUN` | Executes commands during image build (e.g. install packages). |
| `ENV` | Sets environment variables inside the container. |
| `EXPOSE` | Informs Docker that the container listens on the given port. |
| `CMD` | Specifies the default command to run when container starts. |
| `ENTRYPOINT` | Configures a container that will run as an executable. |

### 4. CMD vs ENTRYPOINT

| Feature | CMD | ENTRYPOINT |
| ------- | --- | ---------- |
| Purpose | Provides default command and arguments | Configures the container to run as executable |
| Can be overridden | Yes (can be overridden) | No (cannot be overridden easily) |
| Instruction limit | Only one CMD allowed | Only one ENTRYPOINT allowed |
| Use case | Default behaviour | When container must always run a specific program |
| Example | `CMD ["python3", "app.py"]` | `ENTRYPOINT ["python3", "app.py"]` |

5. Instruction Reference (Variants & Forms)

FROM — choosing the base
```dockerfile
FROM python                                       # latest (avoid in production)
FROM ubuntu:18.04                                 # specific tag
FROM python@sha256:9b3ddbce639cac9ada09...        # pinned digest (immutable)
FROM mcr.microsoft.com/mssql/server:2019-latest   # registry other than Docker Hub
FROM private-registry.somecompany.com:5000/someimage   # private registry
FROM scratch                                      # empty base (static binaries)
```

COPY / ADD — patterns
```dockerfile
WORKDIR /app
COPY hello.py /app/hello.py
COPY hello.py startup.sh /app/        # multiple sources → destination ends with /
COPY *.py /app/                       # wildcards
COPY ["name with spaces.py", "/app/"] # JSON form for spaces
ADD https://example.com/file.tar.gz /app/   # downloads from URL
ADD archive.tar.gz /app/                    # auto-extracts local tar
```

> [!tip] COPY vs ADD
> Prefer ==COPY== always; use ==ADD== only for URLs or tar auto-extraction.
> Use a ==`.dockerignore`== file (like `.gitignore`) to keep the build context small: `Dockerfile*`, `*.pyc`, `!important.pyc`.

RUN & SHELL — shell form vs exec form
```dockerfile
RUN apt update && apt install -y wget vim   # shell form: /bin/sh -c
RUN ["pip", "install", "flask"]             # exec form: no shell
SHELL ["/bin/bash", "-c"]                   # change the default shell
```

> [!tip] Layers
> Chain commands with `&&` in ==one RUN== → one layer instead of many. See [[#Docker Image Layers]].

ENV vs ARG
```dockerfile
ENV SQL_USER=sa SQL_PASSWORD="P@ssw0rd"       # runtime variables
ENV PATH="/usr/local/hadoop/bin:${PATH}"
ARG PYTHON_IMAGE_TAG=3.8.17                   # build-time variable
FROM python:${PYTHON_IMAGE_TAG}               # ARG before FROM → usable in FROM
```

| Feature | ARG | ENV |
| --- | --- | --- |
| Available | Build time only | Build + runtime (inside container) |
| Override | `--build-arg NAME=value` | `-e NAME=value` at `docker run` |
| Persists in image | No | Yes |
| Use case | Image tag, build options | App configuration |

> [!warning] Secrets
> Never bake real passwords into `ENV` — they stay in the image history. Use secrets or runtime `-e` / `.env` files.

USER & LABEL
```dockerfile
RUN groupadd hadoop && useradd -g hadoop hduser
USER hduser                          # drop root (best practice)
LABEL maintainer="Ahmed Sami" description="Spark 3 Container" is_dev="true"
```

CMD — the 3 forms & the ENTRYPOINT combo
```dockerfile
CMD ["python", "app.py"]     # exec form (recommended)
CMD python app.py            # shell form (runs via /bin/sh -c)
CMD ["-c", "3", "localhost"] # default args passed to ENTRYPOINT
ENTRYPOINT ["ping"]
```
`docker run img` → `ping -c 3 localhost` · `docker run img -c 5 google.com` → CMD is overridden, ENTRYPOINT stays.

> [!success] Key Takeaways
> - Dockerfile builds the image.
> - Image is a read-only blueprint.
> - Container is the running instance.
> - Build once, run anywhere!

```mermaid
flowchart LR
    DF["Dockerfile"] -->|Build| IMG["Image"] -->|Run| CTR["Container"]
```

> [!info] See also
> Each instruction creates a layer — see [[#Docker Image Layers]].

---

## Docker Image Layers

> [!abstract]
> Docker images are built using a layered architecture. Each instruction in the Dockerfile adds a new layer on top of the previous one.

| Layer | Instruction | Purpose |
| ----- | ----------- | ------- |
| Layer 6 — Top Layer (Latest) | `CMD` | Default command to run container |
| Layer 5 | `COPY` | Copy files from host to image |
| Layer 4 | `RUN` | Run commands (install software) |
| Layer 3 | `WORKDIR` | Set working directory |
| Layer 2 | `FROM` | Base image selection |
| Layer 1 — Base Layer (Oldest) | Base Image | Base OS (e.g. ubuntu) |

### Layer Caching

> [!info]
> Docker caches each layer. If a layer does not change, it is reused from cache during build.

**Example — change happens in Layer 6:**

| Layer | Build Status |
| ----- | ------------ |
| Layer 6 | ❌ Rebuilt (changes here) |
| Layer 5 | ✅ Cached (reused) |
| Layer 4 | ✅ Cached (reused) |
| Layer 3 | ✅ Cached (reused) |
| Layer 2 | ✅ Cached (reused) |
| Layer 1 | ✅ Cached (reused) |

> [!warning] Cache Rule
> If a layer changes, **all layers above it are rebuilt**. Layers below it are reused from cache.

> [!success] Key Takeaways
> - Understand container states and commands.
> - Docker images are built in layers.
> - Cache makes Docker builds faster.
> - Use smaller layers for better performance.

---

## Docker Container Lifecycle

> [!abstract]
> A Docker container goes through different states during its lifetime.

### The 5 States

1. **Created**
   - Container is created but not started.
   - It has a filesystem, configuration and metadata.
2. **Running**
   - Container is up and running.
   - Main process (PID 1) is executing.
3. **Paused**
   - Container is running but all processes are paused.
   - Resources are frozen (CPU, memory etc.).
4. **Stopped**
   - Container is stopped but still exists.
   - It can be started again.
5. **Removed**
   - Container is deleted and cannot be recovered.
   - All data inside the container is lost (except volumes).

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Created : docker create
    [*] --> Running : docker run (creates + starts)
    Created --> Running : docker start
    Running --> Paused : docker pause
    Paused --> Running : docker unpause
    Running --> Stopped : docker stop
    Paused --> Stopped : docker stop
    Stopped --> Running : docker start
    Stopped --> Removed : docker rm
    Running --> Removed : docker rm -f (force remove)
    Removed --> [*]
```

### Transition Commands

| Transition | Command |
| ---------- | ------- |
| → Created | `docker create` — creates container (in created state) |
| → Running (create + start) | `docker run` — creates and starts (in running state) |
| Created / Stopped → Running | `docker start` |
| Running → Paused | `docker pause` |
| Paused → Running | `docker unpause` |
| Running / Paused → Stopped | `docker stop` |
| Stopped → Removed | `docker rm` |
| Running → Removed (force) | `docker rm -f` |

> [!tip] Remember
> - `docker stop` → stops the container.
> - `docker start` → starts the stopped container.
> - `docker rm` → removes the container.
> - `docker rm -f` → force removes the container.

---

## Docker Networking and Storage

> [!abstract]
> Docker containers can communicate with each other and with the external world using different types of networks.

### Network Types

1. **Bridge (Default)**
   - Containers on the same bridge network can communicate with each other.
   - Default network created by Docker.
   - Suitable for most use cases.
2. **Host**
   - Container shares the host network.
   - No network isolation (container uses host's network).
   - Best performance.
3. **None**
   - No network access.
   - Useful for complete isolation.
4. **Overlay**
   - Used to connect containers across multiple Docker hosts (Swarm mode).
   - Useful for multi-host applications.

### Network Types Diagrams

**1. Bridge Network (Default)** — Containers communicate with each other and access to external network.

```mermaid
flowchart LR
    subgraph Host["Docker Host"]
        C1["C1"] <--> C2["C2"]
        C1 --> B["docker0 (Bridge) 172.17.0.1"]
        C2 --> B
    end
    B -.-> Internet["Internet"]
```

**2. Host Network** — Containers share the host network. Best performance.

```mermaid
flowchart LR
    C1["C1"] --> S["Host Network Stack (No Isolation)"]
    C2["C2"] --> S
```

**3. None Network** — No network access. Complete isolation. ❌

**4. Overlay Network (Swarm)** — Connect containers across multiple hosts. Requires Docker Swarm.

```mermaid
flowchart LR
    subgraph H1["Host 1"]
        C1["C1"]
        C2["C2"]
    end
    subgraph H2["Host 2"]
        C3["C3"]
        C4["C4"]
    end
    O["Overlay Network"]
    C1 --> O
    C2 --> O
    C3 --> O
    C4 --> O
```

### 5. Storage in Docker
- Docker provides storage options to persist data generated by containers.

### 6. Volumes
- Managed by Docker.
- Stored in Docker host (`/var/lib/docker/volumes`).
- Recommended for production.

### 7. Bind Mounts
- Uses a directory from the host.
- Platform dependent.
- Good for development (code changes reflect immediately).

```mermaid
flowchart TB
    C["Docker Container"] --> V["Volumes — managed by Docker"]
    C --> BM["Bind Mounts — use host directories"]
```

> [!info] Storage facts
> - Data persists even if container is removed.
> - Volumes are managed by Docker.
> - Bind Mounts use host directories.

### Volumes vs Bind Mounts

| Feature | Volumes | Bind Mounts |
| ------- | ------- | ----------- |
| Managed by | Docker | Host |
| Location | Inside Docker host (`/var/lib/docker/volumes`) | Anywhere on host system |
| Portability | High | Lower (depends on host path) |
| Backup | Easy (`docker volume backup`) | Manual |
| Best for | Production | Development |
| Performance | Better (Docker optimized) | Good |

> [!success] Key Takeaway
> - Use Volumes for production and persistent data.
> - Use Bind Mounts for development.
> - Choose the right network based on isolation and communication needs.

---

## Docker Compose

> [!abstract]
> Docker Compose is a tool for defining and running multi-container Docker applications.

### 1. What is Docker Compose?
- Docker Compose allows us to define and run **multi-container Docker applications**.
- It uses a **YAML file** to configure services, networks and volumes.
- With a **single command**, we can start, stop and manage the entire application.

### 2. `docker-compose.yml` (Example)

```yaml
version: '3.8'                       # Compose file version
services:                            # All services
  app:                               # Application service
    build: ./app                     # Build from ./app
    container_name: myapp            # Name of container
    ports:
      - "8080:8080"                  # Port mapping (host:container)
    depends_on:
      - db                           # Depends on db service
    environment:
      - DB_HOST=db                   # Environment variable

  db:                                # Database service
    image: mysql:8                   # Use MySQL image
    container_name: mysql            # Name of container
    environment:
      - MYSQL_ROOT_PASSWORD=root     # Set root password
```

### 3. Important Commands

| Command | Description |
| ------- | ----------- |
| `docker compose up` | Build (if needed) and start all services |
| `docker compose down` | Stop and remove containers, networks, volumes |
| `docker compose logs` | View logs of all services |
| `docker compose ps` | List all running services |
| `docker compose build` | Build or rebuild services |

### 4. How it Works?

1. **Developer** → creates `docker-compose.yml` to define services, networks & volumes.
2. **docker-compose.yml** → YAML file with configuration (services, networks, volumes).
3. **Docker Compose** → reads the config and orchestrates containers.
4. **App Container** → application service (e.g. Node.js).
5. **MySQL Container** → database service.
6. **Redis Container** → cache service.

### 5. Multi Container Architecture (Example)

```mermaid
flowchart LR
    User["User (Browser)"] -->|Request| App["App Container (Node.js)\nPort: 8080"]
    App -->|Connects| DB["MySQL Container\nPort: 3306"]
    DB -->|Connects| Cache["Redis Container\nPort: 6379"]
    Net["Docker Network (Default)"] --- App
    Net --- DB
    Net --- Cache
```

> [!success] Key Takeaways
> - Docker Compose simplifies multi-container applications.
> - Uses a single YAML file for configuration.
> - Manages services, networks and volumes.
> - Build once, run everything with a single command.

---
## Hands-on Lab — Flask App

  

> [!abstract]

> Apply everything end-to-end: ==Dockerfile → Image → Container==, then test from the host.

  

1. Project files

  

`hello.py`

```python

from flask import Flask

app = Flask(__name__)

  

@app.route('/')

def hello_world():

    return 'Flask Hello world!'

  

@app.route('/aboshaymaa')

def test():

    return 'A7la mesa on you from Abushaymaa ;)'

  

if __name__ == '__main__':

    app.run(debug=False, host='0.0.0.0', port=5000)

```

  

`requirements.txt`

```

flask

```

  

`Dockerfile`

```dockerfile

FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY hello.py .

EXPOSE 5000

CMD ["python", "hello.py"]

```

  

2. Build & run

```bash

docker build -t asami/pyflask:v1.1 .

docker image ls

docker container run -d -p 5001:5000 --name pyflask2 asami/pyflask:v1.1

```

  

3. Test & cleanup

```bash

curl http://localhost:5001              # → Flask Hello world!

curl http://localhost:5001/aboshaymaa

docker logs pyflask2

docker stop pyflask2 && docker rm pyflask2

```

  

> [!tip] Why COPY requirements.txt first?

> ==Layer caching==: the pip layer rebuilds only when `requirements.txt` changes — editing `hello.py` reuses it. See [[#Docker Image Layers]].

  

> [!note] Two gotchas

> Flask must listen on ==`0.0.0.0`== (not `127.0.0.1`) or port mapping won't reach it.

> Port mapping is ==host:container== → `5001` on your machine, `5000` inside.

> The original lab used `python:latest` — pin a tag + use `-slim` (see Best Practices).
## Docker Commands Cheat Sheet

> [!abstract]
> Most commonly used Docker commands with examples.

| # | Command | Description | Example |
| - | ------- | ----------- | ------- |
| 1 | `docker version` | Show Docker version information | `docker version` |
| 2 | `docker info` | Display system-wide information | `docker info` |
| 3 | `docker login` | Log in to Docker Hub | `docker login` |
| 4 | `docker logout` | Log out from Docker Hub | `docker logout` |
| 5 | `docker search` | Search images on Docker Hub | `docker search nginx` |
| 6 | `docker pull` | Pull an image from Docker Hub | `docker pull nginx` |
| 7 | `docker images` | List all local Docker images | `docker images` |
| 8 | `docker build` | Build an image from a Dockerfile | `docker build -t myapp .` |
| 9 | `docker run` | Run a container from an image | `docker run -d --name myctr nginx` |
| 10 | `docker ps` | List running containers | `docker ps` |
| 11 | `docker stop` | Stop a running container | `docker stop myctr` |
| 12 | `docker start` | Start a stopped container | `docker start myctr` |
| 13 | `docker restart` | Restart a container | `docker restart myctr` |
| 14 | `docker rm` | Remove a container | `docker rm myctr` |
| 15 | `docker logs` | View logs of a container | `docker logs myctr` |
| 16 | `docker exec` | Execute a command in a container | `docker exec -it myctr bash` |
| 17 | `docker inspect` | Inspect a container or image | `docker inspect myctr` |
| 18 | `docker cp` | Copy files/folders between container and host | `docker cp myctr:/app ./app` |
| 19 | `docker network ls` | List all Docker networks | `docker network ls` |
| 20 | `docker volume ls` | List all Docker volumes | `docker volume ls` |
| 21 | `docker compose up` | Start services defined in docker-compose.yml | `docker compose up -d` |
| 22 | `docker compose down` | Stop and remove services, containers, networks | `docker compose down` |
| 23 | `docker compose logs` | View logs from services | `docker compose logs -f` |
| 24 | `docker compose ps` | List services defined in compose file | `docker compose ps` |
Management Commands (Object-Based Syntax)

`docker image ...` and `docker container ...` are the ==modern, explicit== forms of the classic short commands.

| Object command | Classic alias | Purpose |
| --- | --- | --- |
| `docker image ls` | `docker images` | List images |
| `docker image pull ubuntu:latest` | `docker pull` | Pull an image |
| `docker image build -t test:latest .` | `docker build` | Build from Dockerfile |
| `docker image inspect fb91` | `docker inspect` | Details by ID prefix or name |
| `docker image rm test:latest` | `docker rmi` | Remove an image |
| `docker container run -it ubuntu:latest /bin/bash` | `docker run` | New container + interactive shell |
| `docker container exec -it web1 bash` | `docker exec` | Shell inside a ==running== container |
| `docker container stop web1` | `docker stop` | Stop a ==running== container |
| `docker container start web1` | `docker start` | Start a ==stopped== container |
| `docker container rm web1` | `docker rm` | Remove a stopped container |
| `docker container ls -a` | `docker ps -a` | List all containers |

Examples
```bash
docker container run --name ctr1 -it alpine:latest sh
docker container run -d --name web1 --publish 8080:8080 test:latest
docker container exec -it web1 bash
docker image inspect fb91
```

Bulk Cleanup
```bash
docker container rm $(docker container ls -aq) -f   # remove ALL containers
docker system prune                                 # safer routine cleanup
docker system prune -a --volumes                    # deep clean — careful!
```

> [!warning] Be careful
> `$(docker container ls -aq)` targets ==every== container — with `-f` even running ones.
> Prefer `docker system prune` for routine cleanup.


> [!tip] Quick Tips
> - Use `-d` to run containers in detached mode (background).
> - Use `docker --help` to see all available commands.
> - Use `docker <command> --help` for command-specific help.
> - Use `docker ps -a` to list all containers (running + stopped).
> - Use `docker images -a` to list all images.

> [!note] Note
> Replace `myctr`, `myapp`, `nginx` with your own container or image name.

---

## Docker Interview Questions

> [!faq]- 1.What is Docker?
> **Ans:** Docker is an **open-source platform** that allows developers to build, package and run applications in **containers**. It ensures consistency across different environments (development, testing, production).

> [!faq]- 2.Difference between Image and Container?
> **Ans:**
> - **Image:** Read-only template with instructions to create a container.
> - **Container:** Running instance of an image. It is writable and has a lifecycle.

> [!faq]- 3.CMD vs ENTRYPOINT?
> **Ans:**
> - **CMD:** Provides default command and arguments. Can be overridden.
> - **ENTRYPOINT:** Configures a container that will always run as an executable. CMD can be passed as arguments to ENTRYPOINT.

> [!faq]- 4.COPY vs ADD?
> **Ans:**
> - **COPY:** Copies files/directories from host to container.
> - **ADD:** Same as COPY, but also supports URLs and automatically extracts tar files.

> [!faq]- 5.Volume vs Bind Mount?
> **Ans:**
> - **Volume:** Managed by Docker, stored in Docker host (`/var/lib/docker/volumes`). Recommended for production.
> - **Bind Mount:** Maps a file or directory from the host to the container. Good for development (code changes reflect immediately).

> [!faq]- 6.Bridge vs Host Network?
> **Ans:**
> - **Bridge:** Default network. Containers communicate via Docker bridge (NAT). Suitable for most use cases.
> - **Host:** Container shares the host's network namespace. No isolation.

> [!faq]- 7.What is Docker Compose?
> **Ans:** Docker Compose is a tool for defining and running **multi-container Docker applications** using a `docker-compose.yml` file. It helps to configure services, networks and volumes with a single command.
> - ✅ Services
> - ✅ Networks
> - ✅ Volumes

> [!faq]- 8.What are Dockerfile Layers?
> **Ans:** Each instruction in a Dockerfile creates a new layer on top of the previous one. Layers are **cached** and reused to make builds faster and smaller.

> [!faq]- 9.What is Docker Hub?
> **Ans:** Docker Hub is a cloud-based container registry service provided by Docker to store, share and distribute Docker images publicly or privately.
> - ✅ Store images
> - ✅ Share images
> - ✅ Public / Private registry

> [!faq]- 10.What is Docker Registry?
> **Ans:** A Docker Registry stores Docker images. Docker Hub is a public registry. You can also run a private registry (e.g., Harbor, Nexus, or self-hosted).
> - ✅ Store images
> - ✅ Versioned images
> - ✅ Public / Private

> [!faq]- 11.Docker Best Practices?
> **Ans:**
> - [x] Use official base images.
> - [x] Keep images small (use `.dockerignore`).
> - [x] Don't run containers as root.
> - [x] Use specific image tags (avoid `:latest`).
> - [x] Use multi-stage builds.
> - [x] Clean up unused images, containers, volumes regularly.
> - [x] Use Docker secrets for sensitive data (not in Dockerfile).
> - [x] Scan images for vulnerabilities (e.g., Trivy, Snyk).
> - [x] Use health checks to monitor containers.
> - [x] Use volumes for persistent data.
> - [x] Follow least privilege and security best practices.

> [!quote] KEY TAKEAWAY
> **Build Secure, Small & Reliable Containers!**

---



## 🗺️ Map of Content (MOC)

- [[Kubernetes]]
- [[Github Action]]
- [[Nginx]]
- [[Traefik v3 docker & kubernetes|Traefik v3 Complete Guide]]