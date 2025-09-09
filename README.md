# Docker and Containers

A Docker container image is a lightweight, standalone, executable package of software that includes everything needed to run an application.

A Docker container is a runtime instance of a Docker image. It runs as an isolated process on the host machine, sharing the host's kernel but with its own filesystem, processes, and network stack.

## Evolution of Virtualization

### Bare Metal (Traditional Setup)
This diagram represents running an application directly on physical hardware (bare metal):

```
Host (Physical) Machine
+-------------------------+
| Application #1          |
+-------------------------+
| Binaries / Libraries    |
+-------------------------+
| Operating System        |
+-------------------------+
| Physical Hardware       |
+-------------------------+
```

Flaws of bare metal:
- **Hellish Dependency Conflict**: Applications may require different versions of libraries or dependencies, leading to conflicts where one app's requirements break another's, making maintenance difficult.
- **Low Utilization Efficiency**: Resources like CPU and memory are underutilized if the app doesn't fully leverage the hardware, wasting capacity.
- **Large Blast Radius**: A failure in one app can affect the entire system, potentially crashing the OS or other processes.
- **Slow Startup and Shutdown Speed**: Booting the full OS and app takes time, as everything loads from scratch.
- **Very Slow Provisioning and Decommissioning (Hours to Days)**: Setting up new hardware or reconfiguring takes significant time due to physical installation and manual setup.

### Virtual Machines
This diagram represents running applications in virtual machines:

```
Host (Physical) Machine
+-----------------------------------+
| Virtual Machine 1   | Virtual Machine 2 |
| +-----------------+ | +-----------------+ |
| | Application #1  | | | Application #2  | |
| +-----------------+ | +-----------------+ |
| | Binaries/Libs   | | | Binaries/Libs   | |
| +-----------------+ | +-----------------+ |
| | Operating System| | | Operating System| |
| +-----------------+ | +-----------------+ |
| | Virtual Hardware| | | Virtual Hardware| |
| +-----------------+ | +-----------------+ |
+-----------------------------------+
| Hypervisor                        |
+-----------------------------------+
| Operating System (if Type 2)      |
+-----------------------------------+
| Physical Hardware                 |
+-----------------------------------+
```

Virtual machine types:
- **Type 1**: Runs directly on hardware (e.g., AWS Nitro System, Microsoft Hyper-V, VMware vSphere).
- **Type 2**: Runs on top of a host OS (e.g., VirtualBox).

Benefits of virtual machines:
- **No Dependency Conflict**: Each VM has its own isolated OS and libraries, preventing conflicts between apps.
- **Better Utilization Efficiency**: Multiple VMs share hardware resources more effectively through the hypervisor.
- **Small Blast Radius**: Failures are isolated to the VM, not affecting the host or other VMs.
- **Faster Startup and Shutdown Speed**: VMs boot quicker than physical machines, though still slower due to full OS loading.
- **Faster Provisioning and Decommissioning (Minutes to Hours)**: VMs can be spun up or down via software, reducing manual effort.

### Containers
This diagram represents running applications in containers:

```
Host (Virtual or Physical) Machine
+-----------------------------------+
| Container 1         | Container 2   |
| +-----------------+ | +-----------------+ |
| | Application #1  | | | Application #2  | |
| +-----------------+ | +-----------------+ |
| | Binaries/Libs   | | | Binaries/Libs   | |
| +-----------------+ | +-----------------+ |
+-----------------------------------+
| Container Runtime                 |
+-----------------------------------+
| Operating System                  |
+-----------------------------------+
| (Virtual or Physical) Hardware    |
+-----------------------------------+
```

Container runtimes:
- **Desktop**: Docker, Podman.
- **Server**: Containerd, CRI-O.

Key difference: Virtual machines run their own kernel copy, while containers share the host's kernel (corrected: yes, containers share the host kernel for efficiency).

Benefits of containers:
- **No Dependency Conflict**: Each container has isolated dependencies, avoiding conflicts.
- **Even Better Utilization Efficiency**: Lighter than VMs, allowing more apps per host with minimal overhead.
- **Small Blast Radius**: Isolation via namespaces and cgroups limits failures to the container.
- **Even Faster Startup and Shutdown Speed**: Containers start in seconds, as they don't boot a full OS.
- **Even Faster Provisioning and Decommissioning (Seconds)**: Instant creation from images.
- **Lightweight Enough to Use in Development**: Easy to run locally without heavy resource use.

Core technologies:
- **Namespaces**: Wrap global resources (e.g., processes, network) for isolation.
- **Control Groups (cgroups)**: Limit and manage resource usage.
- **Union File Systems**: Enable layered, efficient image building.

## Docker on AWS
- Created an AWS account and enabled free tier.
- Created a new IAM user (instead of root) for security:
  1. Go to IAM > Users > Add users.
  2. Set username, enable console access, attach policies (e.g., AdministratorAccess).
  3. Download credentials.
- Created an EC2 role with AmazonEC2RoleForSSM policy:
  1. Go to IAM > Roles > Create role.
  2. Select EC2 as trusted entity.
  3. Attach AmazonEC2RoleForSSM policy.
  4. Name the role (e.g., EC2SSMRole).
- SSM (AWS Systems Manager): Allows secure management of instances (e.g., SSH-less access via Session Manager). Important here for secure, easy connection to EC2 without key pairs.
- Launched an Ubuntu EC2 instance:
  1. Go to EC2 > Launch instance.
  2. Select Ubuntu AMI, t2.micro (free tier eligible).
  3. Attach IAM role (EC2SSMRole).
  4. Configure security group (allow SSH, HTTP).
  5. Launch.
- Connected via SSM first (browser-based shell), then set up SSH keys.
- Installed Docker on Ubuntu using official docs: https://docs.docker.com/engine/install/ubuntu.

Commands for SSH key permissions (on Windows):
- `icacls "Docker.pem" /inheritance:r`: Removes inheritance from the file.
- `icacls "Docker.pem" /grant:r "%username%":"(R)"`: Grants read permission to the current user.

## Docker Commands
- `docker info`: Displays system-wide Docker info.
- `docker version`: Shows Docker client and server versions.
- `docker pull`: Pulls an image from a registry.
  - `docker pull ubuntu`: Pulls the latest Ubuntu image.
  - `docker pull ubuntu:20.04`: Pulls a specific tag.
  - `docker pull --all-tags ubuntu`: Pulls all tags.
- `docker images`: Lists local images.
  - `docker images -q`: Lists image IDs only.
- `docker ps`: Lists running containers.
  - `docker ps -a`: Lists all containers (including stopped).
- `docker create`: Creates a container but doesn't start it.
  - `docker create --name my-container nginx`: Creates from Nginx image.
- `docker start`: Starts a container.
  - `docker start my-container`: Starts by name.
  - `docker start ab123`: Starts by ID.
  - `docker start my-container container2`: Starts multiple.
- `docker stop`: Stops a container.
  - `docker stop my-container`: Stops by name.
  - `docker stop -t 30 my-container`: Sets timeout.
  - `docker stop my-container container2`: Stops multiple.
- `ps aux`: Shows all processes (containers appear as host processes).
- `docker exec`: Runs a command in a running container.
  - `docker exec my-container ls /usr/src/app`: Lists files (non-interactive).
  - `docker exec -t my-container ls /app`: Allocates TTY for interactive use.
- `docker login`: Authenticates to a registry.
- `docker tag`: Tags an image.
  - `docker tag SOURCE_IMAGE REGISTRY_HOST/USERNAME/REPO:TAG`.
- `docker push`: Pushes an image to a registry.
  - `docker push REGISTRY_HOST/USERNAME/REPO:TAG`.

## Docker Bridge Networks
- Bridge networks use a software bridge for container communication on the host.
- Default: `docker0` (subnet 172.17.0.0/16, gateway 172.17.0.1).
- Containers on the same bridge can communicate; isolated from others.
- Supports NAT for outbound traffic via iptables.
- Network modes:
  - **Bridge (default)**: Standard isolation.
  - **Host**: No isolation from host.
  - **None**: Full isolation.
  - **Overlay**: For multi-host (e.g., Swarm).
  - **Macvlan**: Assigns MAC addresses.
- Commands:
  - `ip a`: Shows network interfaces.
  - `docker network ls`: Lists networks.
  - `docker network create <name>`: Creates a network.
  - `docker network create --subnet 10.0.0.0/16 <name>`: Custom subnet.
  - `docker network inspect <name>`: Details.
  - `docker run --network <name> <image>`: Runs in network.
  - `docker network connect <name> <container>`: Connects running container.
  - `docker network disconnect <name> <container>`: Disconnects.

## Persisting Data in Docker
Benefits: Persist data (e.g., databases), share between containers, separate code from data, avoid loss on container stop/delete.

Methods:
- **Volumes**: Managed by Docker (/var/lib/docker/volumes/<name>/_data).
  - Commands:
    - `docker volume create <name>`: Creates.
    - `docker volume ls`: Lists.
    - `docker volume inspect <name>`: Details.
    - `docker volume rm <name>`: Deletes.
  - Mount: `docker run -v <volume>:/path <image>` (or `:ro` for read-only).
  - Share: Multiple containers can use the same volume.
  - Example: `docker run --rm -v volume1:/_data ubuntu bash -c "echo 'hello' > /_data/hello.txt"`.
- **Bind Mounts**: Links host path to container path.
  - Example: `docker run -v /host/path:/container/path <image>`.
  - Useful for dev (live code sync).
  - `docker run -v $(pwd):/app <image>`: Current directory.

Volumes are better for production: Safer, portable, easier to backup.

## Docker Compose
Manages multi-container apps via YAML (docker-compose.yaml).
- Defines services, networks, volumes.
- YAML Structure:
  - `services`:
    - `<service-name>`: e.g., database, frontend, backend.
    - `image: <image>`: From registry.
    - `build: .`: Builds from Dockerfile.
    - `container_name: <name>`: Custom name.
    - `ports: ["host:container"]`: Port mapping.
    - `volumes: ["host:container" or "volume:container"]`: Mounts.
  - `volumes: <volume-name>`: Declares named volumes.
- Commands:
  - `docker compose build`: Builds images.
  - `docker compose run <service>`: Runs a service.
  - `docker compose up`: Builds and starts (-d for detached).
  - `docker compose -f <file> up`: Custom file.
  - `docker compose down`: Stops/removes.
  - `docker compose down --volumes`: Removes volumes.
  - `docker compose down --remove-orphans`: Removes orphans.