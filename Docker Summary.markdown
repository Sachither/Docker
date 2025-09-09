# Docker and Containers Summary

This summary covers the essentials of Docker and containers, including motivation, history, technical foundations, practical usage, and advanced workflows for development and deployment, with relevance to ethical hacking (e.g., running pentesting tools like `nmap` or `theHarvester` in containers).

## Motivation and History of Containers
Containers ensure consistency between development and production environments, simplifying setup and deployment by packaging applications with dependencies. A single command like `docker compose up` creates standardized environments.

- **Key Concepts**:
  - **Container Image**: Lightweight, standalone package with app, dependencies, and runtime.
  - **Container**: Isolated runtime instance of an image, sharing the host kernel.
- **Evolution**:
  - **Bare Metal**: Apps run directly on hardware, causing dependency conflicts (e.g., library version clashes), low resource utilization, large failure impact (system-wide crashes), slow startups (full OS boot), and slow provisioning (manual setup, days).
  - **Virtual Machines (VMs)**: Hypervisor isolates apps with dedicated OS, improving utilization and reducing failure impact but with overhead from full OS.
  - **Containers**: Share host kernel, offering lightweight, fast (seconds to start), and efficient resource use, ideal for dev/prod parity and pentesting tools (e.g., `docker run nmap`).
- **Tradeoffs**:
  | Aspect                  | Bare Metal          | VMs                  | Containers          |
  |-------------------------|---------------------|----------------------|---------------------|
  | Dependency Management   | High conflicts      | Isolated             | Isolated            |
  | Utilization             | Low                 | Medium               | High                |
  | Isolation (Blast Radius)| Large               | Small                | Small               |
  | Startup Speed           | Slow (minutes)      | Medium (minutes)     | Fast (seconds)      |
  | Provisioning            | Slow (days)         | Faster (hours)       | Instant (seconds)   |
  | Performance             | Highest             | Overhead             | Near-native         |
  | Complexity              | Low                 | Medium               | Medium              |

Containers often run on VMs in clouds, orchestrated by Kubernetes, Docker Swarm, or Nomad.

## Linux Kernel Features Enabling Containers
- **Namespaces**: Isolate processes (PID, network, mount, user).
- **Control Groups (cgroups)**: Limit resources (CPU, memory, I/O).
- **Union File Systems (e.g., OverlayFS)**: Layered filesystems for efficient image building.
- Docker integrates these with CLI, daemon, Desktop app, and registries (e.g., Docker Hub).

## Installing and Running Docker
- Docker Desktop (Mac/Windows/Linux) provides CLI, GUI, and optional Kubernetes.
- Examples:
  - `docker run nmap -p 80 example.com`: Runs `nmap` for pentesting.
  - PostgreSQL: `docker run -e POSTGRES_PASSWORD=pass -p 5432:5432 -v pgdata:/var/lib/postgresql/data postgres`.
- Storage: Containers are ephemeral; writes are discarded unless using:
  - **Volumes**: Docker-managed (e.g., `docker volume create pgdata`).
  - **Bind Mounts**: Host-linked (e.g., `-v /host/kali:/tools` for pentesting scripts).

## Using Third-Party Containers
- Databases: Postgres, MongoDB, MySQL with volumes/env vars.
- Pentesting: Run tools like `theHarvester` or `sublist3r` without local installs (e.g., `docker run theharvester -d target.com -b bing`).
- CLI Tools: jq, yq, AWS CLI in containers.
- Aliases: Simplify complex `docker run` for pentesting workflows.

## Building a Sample Application
- Three-tier app: React frontend, Node.js/Go API, PostgreSQL database.
- Shows interpreted (Node) vs. compiled (Go) handling.
- Containers simplify multi-service setups, useful for pentesting labs (e.g., hosting vulnerable apps).

## Writing Dockerfiles and Building Images
- Syntax: FROM, RUN, COPY, CMD/ENTRYPOINT, ENV, EXPOSE.
- Best Practices:
  - Minimal bases (e.g., `python:slim` for `theHarvester`).
  - Multi-stage builds for smaller images.
  - Pin versions, cache dependencies, use `.dockerignore`, run non-root.
- Example: Dockerfile for pentesting tool:
  ```dockerfile
  FROM python:3.9-slim
  RUN pip install theHarvester
  CMD ["theHarvester", "-d", "example.com", "-b", "bing"]
  ```
- Buildx for multi-arch images.

## Container Registries
- Repos: Docker Hub, GitHub CR, AWS ECR.
- Auth: `docker login`.
- Tagging: Use semantic/commit tags, avoid `latest`.
- Push: `docker push username/repo:tag`.

## Running Containers and Docker Compose
- `docker run` Flags: `-d` (detached), `-e` (env), `-v` (mounts), `-p` (ports), `--network`.
- Compose: YAML for multi-container apps (services, networks, volumes).
  - Example for pentesting lab:
    ```yaml
    services:
      kali:
        image: kalilinux/kali-rolling
        volumes:
          - ./tools:/tools
        ports:
          - "8080:8080"
    ```
  - Commands: `up`, `down`, `build`, `run`.
- Networks: Isolate services (e.g., separate DB and attack tools).

## Container Security
- **Image**: Use minimal bases, scan with Trivy, avoid secrets, non-root (critical for pentesting containers).
- **Runtime**: Drop capabilities, user namespaces, limit resources, read-only FS, AppArmor/SELinux.
- Pentesting Relevance: Secure containers prevent privilege escalation during tests.

## Docker CLI Reference
- Images: `build`, `history`, `inspect`, `ls`, `prune`, `pull`, `push`, `rm`, `scan`.
- Containers: `run`, `exec`, `attach`, `stop`, `kill`, `logs`, `top`, `prune`, `rm`.
- Volumes: `create`, `inspect`, `ls`, `prune`, `rm`.
- Networks: `create`, `inspect`, `ls`, `prune`, `rm`, `connect`, `disconnect`.

## Improving Developer Experience
- Goals: Easy setup, fast iteration, debugging, testing, CI, ephemeral envs.
- Techniques:
  - Bind mounts for live script updates (e.g., `-v $(pwd):/tools`).
  - Dev stages: Hot reload for Python scripts.
  - Debugging: VS Code with containerized tools.
  - CI: GitHub Actions for building/scanning pentesting images.
  - Ephemeral Envs: Shipyard for per-PR test labs.

## Deploying Containers to the Cloud
- Options: AWS (17+ methods), consider security, scalability, storage, cost.
- Demo: Single-node Docker Swarm on VM.
  - Setup: VM, Docker, Swarm init.
  - Stack: Images, replicas, healthchecks, secrets (not env vars).
  - Deploy: `docker stack deploy`.
  - Features: Zero-downtime updates, Nginx routing, Cloudflare HTTPS.
- Limitations: Multi-node needs volume plugins (CSI support emerging).
- Alternatives: Railway (PaaS), Kubernetes (advanced).

## Pentesting Applications
- Run tools like `nmap`, `sublist3r`, or `theHarvester` in containers for isolation.
- Example: `docker run --rm kalilinux/kali-rolling nmap -sS target.com`.
- Benefits: No local dependency conflicts, portable pentesting environments.