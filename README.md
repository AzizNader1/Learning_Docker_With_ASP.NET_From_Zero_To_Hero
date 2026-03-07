# Master Docker & Containerization for .NET from A to Z

## Table of Contents

1. [Introduction to Containers and Docker](#chapter-1-introduction-to-containers-and-docker)
2. [Docker Architecture and Core Concepts](#chapter-2-docker-architecture-and-core-concepts)
3. [Installing and Configuring Docker](#chapter-3-installing-and-configuring-docker)
4. [Docker Images and Containers](#chapter-4-docker-images-and-containers)
5. [Dockerfile Fundamentals](#chapter-5-dockerfile-fundamentals)
6. [Dockerfile for .NET Applications](#chapter-6-dockerfile-for-net-applications)
7. [Multi-Stage Builds for .NET](#chapter-7-multi-stage-builds-for-net)
8. [Docker Compose for Development](#chapter-8-docker-compose-for-development)
9. [Working with Docker Volumes and Networks](#chapter-9-working-with-docker-volumes-and-networks)
10. [Containerizing .NET Web APIs](#chapter-10-containerizing-net-web-apis)
11. [Containerizing .NET MVC and Blazor Applications](#chapter-11-containerizing-net-mvc-and-blazor-applications)
12. [Containerizing Background Services and Workers](#chapter-12-containerizing-background-services-and-workers)
13. [Database Containers for Development](#chapter-13-database-containers-for-development)
14. [Docker Security Best Practices](#chapter-14-docker-security-best-practices)
15. [Optimizing .NET Container Images](#chapter-15-optimizing-net-container-images)
16. [Docker Registry and Image Management](#chapter-16-docker-registry-and-image-management)
17. [CI/CD with Docker and .NET](#chapter-17-cicd-with-docker-and-net)
18. [Docker Swarm and Orchestration Basics](#chapter-18-docker-swarm-and-orchestration-basics)
19. [Kubernetes Fundamentals for .NET Developers](#chapter-19-kubernetes-fundamentals-for-net-developers)
20. [Monitoring and Logging Containers](#chapter-20-monitoring-and-logging-containers)
21. [Troubleshooting Common Issues](#chapter-21-troubleshooting-common-issues)
22. [Quick Reference Cheatsheet](#chapter-22-quick-reference-cheatsheet)
23. [Additional Resources](#chapter-23-additional-resources)

---

## Chapter 1: Introduction to Containers and Docker

### What is Containerization?

Containerization is a lightweight form of virtualization that packages an application along with its dependencies, libraries, and configuration files into a single, isolated unit called a container. Unlike traditional virtual machines that require a full operating system for each instance, containers share the host system's kernel while maintaining isolation at the process level. This makes containers significantly more lightweight, faster to start, and more resource-efficient than virtual machines.

The concept of containerization has evolved over decades, with roots in Unix chroot, FreeBSD jails, and Solaris Zones. However, Docker revolutionized containerization by providing a standardized format, easy-to-use tooling, and a comprehensive ecosystem for building, distributing, and running containers. Today, containers are the de facto standard for deploying applications, especially in cloud-native and microservices architectures.

Containers solve the age-old "works on my machine" problem by ensuring that an application runs identically regardless of where it's deployed—whether on a developer's laptop, a testing server, or a production cluster. This consistency eliminates environment-related bugs and significantly reduces deployment friction. Containers also enable better resource utilization, as multiple containers can run on the same host without the overhead of multiple operating systems.

### Containers vs Virtual Machines

Understanding the difference between containers and virtual machines is fundamental to appreciating containerization's benefits. Virtual machines emulate an entire hardware system, running a complete guest operating system on top of a hypervisor. Each VM includes its own kernel, system libraries, and all the overhead that comes with a full OS. This isolation is strong but comes at a significant cost in terms of memory, storage, and CPU overhead.

Containers, in contrast, share the host's kernel and only package the application and its specific dependencies. This means a container might be megabytes in size while a VM is gigabytes. A single server can run hundreds of containers where it might only support a dozen VMs. Container startup time is measured in seconds or milliseconds, while VMs take minutes to boot.

```
Virtual Machine Architecture:

+------------------+ +------------------+ +------------------+
|      App A       | |      App B       | |      App C       |
|  +------------+  | |  +------------+  | |  +------------+  |
|  | Guest OS   |  | |  | Guest OS   |  | |  | Guest OS   |  |
|  +------------+  | |  +------------+  | |  +------------+  |
+------------------+ +------------------+ +------------------+
|   Hypervisor     | |   Hypervisor     | |   Hypervisor     |
+------------------+ +------------------+ +------------------+
|                  Host Operating System                  |
+---------------------------------------------------------+
|                     Physical Hardware                    |
+---------------------------------------------------------+


Container Architecture:

+----------+ +----------+ +----------+ +----------+ +----------+
|  App A   | |  App B   | |  App C   | |  App D   | |  App E   |
| Libs     | | Libs     | | Libs     | | Libs     | | Libs     |
+----------+ +----------+ +----------+ +----------+ +----------+
|                   Container Runtime                      |
+----------------------------------------------------------+
|                 Host Operating System                    |
+----------------------------------------------------------+
|                    Physical Hardware                      |
+----------------------------------------------------------+
```

### What is Docker?

Docker is an open-source platform that enables developers to build, package, run, and distribute applications as containers. It provides a complete toolset for the entire container lifecycle: building images from Dockerfiles, distributing images through registries, and running containers on any Docker-compatible host. Docker's standardization has made it the industry standard for containerization.

Docker was first released in 2013 by Docker, Inc. and quickly gained adoption due to its simplicity and power. Before Docker, running containers required significant Linux expertise and manual configuration. Docker made containers accessible to every developer with simple commands like `docker run` and `docker build`. This democratization sparked the container revolution and paved the way for modern DevOps practices.

For .NET developers, Docker is particularly valuable because it solves cross-platform deployment challenges. .NET applications can be containerized on Windows or Linux, and containers ensure consistent behavior across development, testing, and production environments. Microsoft has embraced Docker, providing official .NET base images and comprehensive tooling support in Visual Studio and Visual Studio Code.

### Why Containerize .NET Applications?

Containerizing .NET applications provides numerous benefits that align with modern development and deployment practices. First and foremost, containers eliminate environment inconsistencies. A .NET application that works on a developer's Windows machine will behave identically when running in a Linux container in production. This consistency reduces bugs and accelerates development cycles.

Containers also enable microservices architectures, where large monolithic applications are broken into smaller, independently deployable services. Each microservice can be developed, tested, and deployed independently, often using different .NET versions or even different technologies. Containers provide the isolation and lightweight nature needed to run many such services efficiently.

For teams using CI/CD pipelines, containers provide a standardized unit for deployment. The same container image that passes through testing can be deployed to production, ensuring that exactly what was tested is what runs in production. This "immutable infrastructure" approach reduces deployment risks and enables rapid, confident releases.

```
.NET Application Containerization Benefits:

┌─────────────────────────────────────────────────────────────┐
│                    Development Benefits                      │
├─────────────────────────────────────────────────────────────┤
│ • Consistent development environments across team           │
│ • Easy onboarding - new developers start quickly            │
│ • Isolated dependencies per project                          │
│ • Run multiple .NET versions simultaneously                  │
│ • Quick environment reset and cleanup                        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    Deployment Benefits                       │
├─────────────────────────────────────────────────────────────┤
│ • Deploy anywhere - local, cloud, hybrid                     │
│ • Scale horizontally with ease                               │
│ • Blue-green and canary deployments                          │
│ • Rollback to previous versions instantly                    │
│ • Infrastructure as code                                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    Operational Benefits                      │
├─────────────────────────────────────────────────────────────┤
│ • Resource isolation and limits                              │
│ • Health monitoring and auto-restart                         │
│ • Simplified logging and metrics collection                  │
│ • Security through isolation                                 │
│ • Efficient resource utilization                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Chapter 2: Docker Architecture and Core Concepts

### Docker Architecture Overview

Docker uses a client-server architecture where the Docker client communicates with the Docker daemon, which handles building, running, and distributing containers. The client and daemon can run on the same host or connect remotely. This architecture enables powerful workflows where developers build locally while the daemon runs on a remote server.

The Docker daemon (dockerd) is the persistent background process that manages Docker objects: images, containers, networks, and volumes. It listens for API requests from the Docker client and other Docker tools. The daemon can also communicate with other daemons to manage services across multiple hosts.

The Docker client (docker) is the primary way users interact with Docker. When you run commands like `docker run` or `docker build`, the client sends these commands to the daemon, which executes them. The client can communicate with more than one daemon, enabling management of multiple Docker environments.

```
Docker Architecture:

┌─────────────────────────────────────────────────────────────────┐
│                         Docker Host                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Docker Daemon (dockerd)                 │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │              Container Runtime (containerd)          │  │  │
│  │  │  ┌────────────────────────────────────────────────┐ │  │  │
│  │  │  │            runc (OCI Runtime)                   │ │  │  │
│  │  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐       │ │  │  │
│  │  │  │  │Container │ │Container │ │Container │       │ │  │  │
│  │  │  │  │    A     │ │    B     │ │    C     │       │ │  │  │
│  │  │  │  └──────────┘ └──────────┘ └──────────┘       │ │  │  │
│  │  │  └────────────────────────────────────────────────┘ │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Docker Images                           │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Docker Volumes                          │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Docker Networks                         │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │ REST API
                              │
┌─────────────────────────────────────────────────────────────────┐
│                      Docker Client (docker)                      │
│                                                                  │
│  $ docker run, docker build, docker pull, docker push...        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Docker Registry                              │
│           (Docker Hub, Azure Container Registry, etc.)           │
└─────────────────────────────────────────────────────────────────┘
```

### Core Docker Concepts

**Images** are read-only templates used to create containers. An image contains the application code, runtime, libraries, environment variables, and configuration files needed to run an application. Images are built from Dockerfiles, which are text files containing instructions for creating an image. Images are immutable—once created, they don't change. To update an application, you build a new image.

**Containers** are runnable instances of images. When you start a container, Docker adds a writable layer on top of the image's read-only layers. This allows the container to modify files without changing the underlying image. Containers are isolated from each other and the host system through namespaces and control groups (cgroups).

**Registries** store and distribute Docker images. Docker Hub is the default public registry, but organizations typically use private registries like Azure Container Registry, Amazon Elastic Container Registry, or self-hosted solutions. Registries enable teams to share images and implement CI/CD pipelines.

**Dockerfile** is a text file containing instructions for building a Docker image. Each instruction creates a layer in the image. Dockerfiles typically start with a base image, add dependencies, copy application files, and specify how to run the application.

**Docker Compose** is a tool for defining and running multi-container applications. Instead of running multiple `docker run` commands with various flags, you define your entire application stack in a YAML file and start it with a single command.

### Docker Objects

Docker manages several types of objects that work together to run containerized applications:

```yaml
# Docker Objects Overview

Images:
  - Read-only templates for containers
  - Built from Dockerfiles
  - Stored in layers
  - Shared via registries
  - Tagged for versioning

Containers:
  - Runnable instances of images
  - Isolated processes
  - Have their own filesystem, networking, and processes
  - Can be started, stopped, moved, and deleted
  - Include a writable layer on top of image

Networks:
  - Bridge (default): Isolated network for containers
  - Host: Container shares host's network
  - Overlay: Multi-host networking for swarms
  - Macvlan: Container appears as physical device
  - None: No networking

Volumes:
  - Persistent storage for containers
  - Managed by Docker
  - Can be shared between containers
  - Survive container removal
  - Work on both Linux and Windows

Build Cache:
  - Stores intermediate build layers
  - Speeds up subsequent builds
  - Can be cleared to force fresh builds
```

### The Container Lifecycle

Understanding the container lifecycle is essential for managing containerized applications effectively. Containers progress through several states from creation to removal, and each state has implications for application behavior.

```
Container Lifecycle States:

                    docker create
                          │
                          ▼
┌─────────────────────────────────────────┐
│              CREATED                     │
│  Container created but not started       │
└─────────────────────────────────────────┘
                          │
                    docker start
                          │
                          ▼
┌─────────────────────────────────────────┐
│              RUNNING                     │
│  Container is executing                  │
└─────────────────────────────────────────┘
        │                       │
   docker pause            docker stop
        │                       │
        ▼                       ▼
┌──────────────┐      ┌─────────────────────┐
│   PAUSED     │      │      EXITED         │
│  Processes   │      │  Stopped gracefully │
│  suspended   │      │  or forcefully      │
└──────────────┘      └─────────────────────┘
        │                       │
   docker unpause          docker start
        │                  (restart)
        │                       │
        └───────────────────────┘
                          │
                    docker rm
                          │
                          ▼
┌─────────────────────────────────────────┐
│              REMOVED                     │
│  Container deleted from system           │
└─────────────────────────────────────────┘
```

---

## Chapter 3: Installing and Configuring Docker

### Installing Docker on Different Platforms

Docker runs on all major operating systems, but the installation process differs. On Linux, Docker runs natively using the kernel's containerization features. On Windows and macOS, Docker Desktop provides a Linux VM that runs containers, along with a native user experience and integration with the host system.

**Windows Installation:**

Docker Desktop for Windows is the recommended way to run Docker on Windows 10/11. It uses Windows Subsystem for Linux 2 (WSL2) to provide a full Linux kernel for running containers. This means you can run both Linux and Windows containers on Windows.

```powershell
# Install using winget
winget install Docker.DockerDesktop

# Install using Chocolatey
choco install docker-desktop

# Or download from https://www.docker.com/products/docker-desktop

# After installation, verify
docker --version
docker run hello-world

# Enable WSL2 if not already enabled
wsl --install
wsl --update
```

**macOS Installation:**

Docker Desktop for macOS provides a seamless experience using a lightweight Linux VM. It integrates with the Mac's native virtualization framework for optimal performance.

```bash
# Install using Homebrew
brew install --cask docker

# Or download from https://www.docker.com/products/docker-desktop

# After installation, verify
docker --version
docker run hello-world
```

**Linux Installation (Ubuntu/Debian):**

On Linux, Docker runs natively without virtualization. This provides the best performance but requires manual installation and configuration.

```bash
# Update package index
sudo apt-get update

# Install prerequisites
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Start Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group (run without sudo)
sudo usermod -aG docker $USER
# Log out and back in for this to take effect

# Verify installation
docker --version
docker run hello-world
```

### Docker Desktop Configuration

Docker Desktop provides a graphical interface for configuring Docker's behavior. Key settings include resource allocation (CPU, memory, disk), file sharing, network configuration, and Docker Engine settings.

```json
// Docker Desktop Settings (Settings > Docker Engine)
// This configures the Docker daemon
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "features": {
    "buildkit": true
  },
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "registry-mirrors": [
    "https://mirror.gcr.io"
  ],
  "insecure-registries": [],
  "debug": false
}
```

### WSL2 Configuration for Docker on Windows

WSL2 provides the best experience for Docker on Windows. Proper configuration ensures optimal performance and integration.

```bash
# Inside WSL2 distribution

# Install .NET SDK (for development)
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x ./dotnet-install.sh
./dotnet-install.sh --channel 8.0

# Add to PATH
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$DOTNET_ROOT:$DOTNET_ROOT/tools' >> ~/.bashrc
source ~/.bashrc

# Verify
dotnet --version

# Docker should work from WSL2
docker --version
docker ps

# Configure Docker context (if needed)
docker context use default
```

### Visual Studio and VS Code Integration

Both Visual Studio and VS Code provide excellent Docker integration for .NET development.

```xml
<!-- Visual Studio - enable Docker support in .csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UserSecretsId>aspnet-MyApp-12345678-1234-1234-1234-123456789012</UserSecretsId>
    <DockerDefaultTargetOS>Linux</DockerDefaultTargetOS>
    <DockerfileContext>.</DockerfileContext>
  </PropertyGroup>
</Project>
```

```json
// VS Code - settings.json for Docker
{
  "docker.defaultRegistry": "",
  "docker.dockerPath": "docker",
  "docker.buildkit": true,
  "docker.languageserver.formatter.ignoreMultilineInstructions": true,
  "dotnet.docker.enableDotnetRestore": true
}
```

```yaml
# VS Code - launch.json for debugging in container
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Docker .NET Launch",
      "type": "docker",
      "request": "launch",
      "preLaunchTask": "docker-run: debug",
      "netCore": {
        "appProject": "${workspaceFolder}/MyApp.csproj"
      }
    }
  ]
}
```

---

## Chapter 4: Docker Images and Containers

### Understanding Docker Images

A Docker image is a read-only template that contains everything needed to run an application: the runtime, libraries, environment variables, configuration files, and the application code itself. Images are built in layers, where each layer represents a set of filesystem changes. This layered architecture enables efficient storage and transfer—layers are shared between images, and only changed layers need to be pulled or pushed.

Images are identified by their name and tag, forming a unique identifier like `mcr.microsoft.com/dotnet/aspnet:8.0`. The registry prefix (`mcr.microsoft.com`) specifies where the image is stored. The repository name (`dotnet/aspnet`) identifies the image within the registry. The tag (`8.0`) specifies a particular version or variant of the image.

```bash
# Image naming convention
# [registry/][namespace/]repository[:tag][@digest]

# Examples:
mcr.microsoft.com/dotnet/aspnet:8.0
│                 │          │  │
│                 │          │  └── Tag (version)
│                 │          └───── Repository
│                 └──────────────── Namespace
└────────────────────────────────── Registry

# Default registry is Docker Hub (docker.io)
nginx:latest                    # docker.io/library/nginx:latest
myuser/myapp:v1.0              # docker.io/myuser/myapp:v1.0

# Official Microsoft images
mcr.microsoft.com/dotnet/sdk:8.0          # SDK for building
mcr.microsoft.com/dotnet/aspnet:8.0       # Runtime for web apps
mcr.microsoft.com/dotnet/runtime:8.0      # Runtime for console apps
mcr.microsoft.com/dotnet/runtime-deps:8.0 # Minimal runtime dependencies
```

### Working with Images

```bash
# List local images
docker images
docker image ls

# Example output:
# REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
# nginx         latest    a1b2c3d4e5f6   2 weeks ago    142MB
# myapp         v1.0      b2c3d4e5f6g7   1 day ago      220MB

# Pull an image from registry
docker pull nginx:latest
docker pull mcr.microsoft.com/dotnet/aspnet:8.0
docker pull mcr.microsoft.com/dotnet/sdk:8.0

# Pull specific platform
docker pull --platform linux/amd64 nginx:latest
docker pull --platform linux/arm64 nginx:latest

# Inspect image details
docker image inspect nginx:latest
docker image inspect --format='{{.Size}}' nginx:latest
docker image inspect --format='{{.Config.Env}}' nginx:latest

# View image history (layers)
docker history nginx:latest
docker history --human nginx:latest

# Remove images
docker rmi nginx:latest
docker image rm nginx:latest

# Remove dangling images (untagged)
docker image prune

# Remove all unused images
docker image prune -a

# Tag an image
docker tag myapp:v1.0 myregistry.azurecr.io/myapp:v1.0

# Save and load images
docker save -o myapp.tar myapp:v1.0
docker load -i myapp.tar

# Export and import (flattens layers)
docker export mycontainer > mycontainer.tar
docker import mycontainer.tar myapp:imported

# Search for images
docker search nginx
docker search --filter stars=1000 nginx
```

### Working with Containers

```bash
# Run a container
docker run nginx:latest
docker run -d nginx:latest                      # Detached mode
docker run --name mynginx nginx:latest          # Named container
docker run -p 8080:80 nginx:latest              # Port mapping
docker run -e MY_VAR=value nginx:latest         # Environment variable
docker run -v /host/path:/container/path nginx  # Volume mount

# Common run options
docker run -d \
  --name myapp \
  -p 8080:80 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -v $(pwd)/appsettings.json:/app/appsettings.json \
  --restart unless-stopped \
  myapp:v1.0

# List containers
docker ps                  # Running containers
docker ps -a               # All containers
docker ps -q               # Only IDs
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Container lifecycle
docker start mycontainer
docker stop mycontainer
docker restart mycontainer
docker pause mycontainer
docker unpause mycontainer

# Stop gracefully with timeout
docker stop -t 30 mycontainer

# Force stop (SIGKILL)
docker kill mycontainer

# Remove containers
docker rm mycontainer
docker rm -f mycontainer     # Force remove running container
docker rm $(docker ps -aq)   # Remove all containers

# Execute commands in running container
docker exec mycontainer ls /app
docker exec -it mycontainer bash
docker exec -u root mycontainer command

# View container logs
docker logs mycontainer
docker logs -f mycontainer           # Follow (tail)
docker logs --tail 100 mycontainer   # Last 100 lines
docker logs --since 1h mycontainer   # Since 1 hour ago
docker logs -t mycontainer           # With timestamps

# Inspect container
docker inspect mycontainer
docker inspect --format='{{.State.Status}}' mycontainer
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mycontainer

# View container resource usage
docker stats mycontainer
docker stats --no-stream

# Copy files to/from container
docker cp ./localfile.txt mycontainer:/app/
docker cp mycontainer:/app/logs/ ./local-logs/

# View container processes
docker top mycontainer

# View container filesystem changes
docker diff mycontainer

# Export container filesystem
docker export mycontainer > container.tar
```

### .NET-Specific Image Considerations

When working with .NET applications, choosing the right base image is crucial for both functionality and image size. Microsoft provides several image variants optimized for different scenarios.

```bash
# .NET image variants:

# SDK image - largest, includes compilers and tools (for building)
mcr.microsoft.com/dotnet/sdk:8.0              # Full SDK (~700MB)
mcr.microsoft.com/dotnet/sdk:8.0-alpine       # Alpine-based (~150MB)

# ASP.NET runtime - for web applications
mcr.microsoft.com/dotnet/aspnet:8.0           # Full runtime (~200MB)
mcr.microsoft.com/dotnet/aspnet:8.0-alpine    # Alpine-based (~80MB)
mcr.microsoft.com/dotnet/aspnet:8.0-jammy     # Ubuntu-based (~190MB)

# .NET runtime - for console/background apps
mcr.microsoft.com/dotnet/runtime:8.0          # Runtime only (~190MB)
mcr.microsoft.com/dotnet/runtime:8.0-alpine   # Alpine-based (~70MB)

# Runtime dependencies - for self-contained apps
mcr.microsoft.com/dotnet/runtime-deps:8.0     # Minimal (~20MB)
mcr.microsoft.com/dotnet/runtime-deps:8.0-alpine  # Even smaller (~12MB)

# Choose based on scenario:
# - Building code: Use SDK image
# - Running web API: Use aspnet image
# - Running console app: Use runtime image
# - Self-contained deployment: Use runtime-deps image
```

---

## Chapter 5: Dockerfile Fundamentals

### What is a Dockerfile?

A Dockerfile is a text file that contains instructions for building a Docker image. Each instruction creates a layer in the image, and layers are cached for faster subsequent builds. Dockerfiles define the base image, add files, install dependencies, set environment variables, expose ports, and specify the command to run when containers start from the image.

The Dockerfile syntax is straightforward, with each instruction typically on its own line. Instructions are executed in order from top to bottom. The first instruction is usually `FROM`, which specifies the base image to build upon. Other common instructions include `RUN` for executing commands, `COPY` for adding files, `ENV` for setting environment variables, and `CMD`/`ENTRYPOINT` for defining the startup command.

```dockerfile
# Dockerfile - Basic structure and common instructions

# Base image
FROM ubuntu:22.04

# Metadata
LABEL maintainer="dev@example.com"
LABEL version="1.0"
LABEL description="Sample Dockerfile"

# Set environment variables
ENV APP_HOME=/app \
    NODE_VERSION=18

# Set working directory
WORKDIR $APP_HOME

# Copy files (COPY is preferred over ADD)
COPY package*.json ./
COPY src/ ./src/

# Run commands (install dependencies)
RUN apt-get update && apt-get install -y \
    curl \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# Expose port
EXPOSE 3000

# Create volume mount points
VOLUME ["/app/data", "/app/logs"]

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

# Set user (security best practice)
RUN useradd -m appuser && chown -R appuser:appuser $APP_HOME
USER appuser

# Default command
CMD ["node", "src/index.js"]
```

### Dockerfile Instructions Reference

| Instruction | Description | Example |
|-------------|-------------|---------|
| `FROM` | Base image for the build | `FROM mcr.microsoft.com/dotnet/aspnet:8.0` |
| `LABEL` | Add metadata | `LABEL version="1.0"` |
| `ENV` | Set environment variables | `ENV ASPNETCORE_ENVIRONMENT=Production` |
| `WORKDIR` | Set working directory | `WORKDIR /app` |
| `COPY` | Copy files from build context | `COPY . .` |
| `ADD` | Copy with extraction/URL support | `ADD app.tar.gz /app/` |
| `RUN` | Execute commands | `RUN apt-get update` |
| `EXPOSE` | Document ports | `EXPOSE 80 443` |
| `VOLUME` | Create mount points | `VOLUME ["/data"]` |
| `USER` | Set user for subsequent instructions | `USER appuser` |
| `ARG` | Build-time variables | `ARG VERSION=1.0` |
| `CMD` | Default command | `CMD ["dotnet", "app.dll"]` |
| `ENTRYPOINT` | Configure container as executable | `ENTRYPOINT ["dotnet"]` |
| `HEALTHCHECK` | Define health check command | `HEALTHCHECK CMD curl -f http://localhost/` |
| `ONBUILD` | Instructions for downstream builds | `ONBUILD COPY . /app` |
| `SHELL` | Set default shell | `SHELL ["powershell", "-Command"]` |
| `STOPSIGNAL` | Signal to stop container | `STOPSIGNAL SIGTERM` |

### CMD vs ENTRYPOINT

Understanding the difference between CMD and ENTRYPOINT is crucial for creating flexible and usable images. CMD specifies the default command to run, which can be overridden by arguments to `docker run`. ENTRYPOINT configures the container to run as an executable, with CMD providing default arguments.

```dockerfile
# Example 1: CMD only - easily overridden
FROM mcr.microsoft.com/dotnet/aspnet:8.0
CMD ["dotnet", "app.dll"]

# docker run myimage                           # Runs: dotnet app.dll
# docker run myimage dotnet other.dll          # Runs: dotnet other.dll

# Example 2: ENTRYPOINT only - arguments appended
FROM mcr.microsoft.com/dotnet/aspnet:8.0
ENTRYPOINT ["dotnet", "app.dll"]

# docker run myimage                           # Runs: dotnet app.dll
# docker run myimage --environment Production  # Runs: dotnet app.dll --environment Production

# Example 3: ENTRYPOINT + CMD - flexible defaults
FROM mcr.microsoft.com/dotnet/aspnet:8.0
ENTRYPOINT ["dotnet", "app.dll"]
CMD ["--environment", "Production"]

# docker run myimage                           # Runs: dotnet app.dll --environment Production
# docker run myimage --environment Development # Runs: dotnet app.dll --environment Development

# Example 4: Shell form vs Exec form
# Exec form (preferred) - no shell processing
CMD ["dotnet", "app.dll"]
ENTRYPOINT ["dotnet", "app.dll"]

# Shell form - uses /bin/sh -c
CMD dotnet app.dll
ENTRYPOINT dotnet app.dll
```

### Best Practices for Dockerfiles

```dockerfile
# DOCKERFILE BEST PRACTICES EXAMPLE

# 1. Use specific image versions, not :latest
FROM mcr.microsoft.com/dotnet/aspnet:8.0.1-jammy

# 2. Use multi-stage builds (covered in detail later)
# 3. Minimize layers by combining RUN commands
RUN apt-get update && apt-get install -y \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# 4. Use .dockerignore to exclude unnecessary files
# (Create .dockerignore file separately)

# 5. Order instructions by change frequency (least to most)
# Base image and dependencies first, application code last
WORKDIR /app
COPY NuGet.config ./
COPY MyApp.csproj ./
RUN dotnet restore

COPY . ./
RUN dotnet publish -c Release -o /app/publish

# 6. Use COPY instead of ADD when not extracting or downloading
COPY appsettings.json ./

# 7. Leverage build cache with ARG for version
ARG VERSION=1.0.0
LABEL version=$VERSION

# 8. Run as non-root user
RUN adduser --disabled-password --gecos '' appuser
USER appuser

# 9. Use HEALTHCHECK
HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/health || exit 1

# 10. Use explicit port documentation
EXPOSE 8080

# 11. Set environment variables in production
ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production

# 12. Use exec form for CMD
CMD ["dotnet", "MyApp.dll"]
```

```
# .dockerignore file - exclude unnecessary files from build context

# Build outputs
bin/
obj/
out/

# IDE files
.vs/
.vscode/
.idea/
*.user
*.suo

# Git
.git/
.gitignore

# Docker
Dockerfile*
docker-compose*
.docker/

# Documentation
README.md
CHANGELOG.md
docs/

# Test results
TestResults/
*.trx

# NuGet packages
*.nupkg
*.snupkg

# Node modules (if using JS)
node_modules/

# Environment files
.env
.env.local
*.local.json
```

---

## Chapter 6: Dockerfile for .NET Applications

### Basic .NET Dockerfile Structure

Creating an effective Dockerfile for .NET applications requires understanding how .NET applications are built and run. The typical approach involves using the SDK image for building and the runtime image for execution. This pattern ensures the final image is as small as possible while containing everything needed to run the application.

```dockerfile
# Basic .NET 8 Web Application Dockerfile

# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project file and restore dependencies
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj"

# Copy source code and build
COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"
RUN dotnet build "MyApp.csproj" -c Release -o /app/build

# Publish stage
FROM build AS publish
RUN dotnet publish "MyApp.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Final stage - runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Create non-root user
RUN adduser --disabled-password --gecos '' appuser

# Copy published application
COPY --from=publish /app/publish .

# Set ownership
RUN chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Expose port
EXPOSE 8080

# Set environment variables
ENV ASPNETCORE_URLS=http://+:8080

# Entry point
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Dockerfile for Different .NET Project Types

```dockerfile
# Dockerfile for Web API
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyApi/MyApi.csproj", "MyApi/"]
RUN dotnet restore "MyApi/MyApi.csproj"
COPY MyApi/ MyApi/
WORKDIR "/src/MyApi"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENV ASPNETCORE_ENVIRONMENT=Production
ENTRYPOINT ["dotnet", "MyApi.dll"]

# Dockerfile for MVC Application
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyMvcApp/MyMvcApp.csproj", "MyMvcApp/"]
RUN dotnet restore "MyMvcApp/MyMvcApp.csproj"
COPY MyMvcApp/ MyMvcApp/
WORKDIR "/src/MyMvcApp"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENV ASPNETCORE_ENVIRONMENT=Production
ENTRYPOINT ["dotnet", "MyMvcApp.dll"]

# Dockerfile for Console Application
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyConsoleApp/MyConsoleApp.csproj", "MyConsoleApp/"]
RUN dotnet restore "MyConsoleApp/MyConsoleApp.csproj"
COPY MyConsoleApp/ MyConsoleApp/
WORKDIR "/src/MyConsoleApp"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/runtime:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyConsoleApp.dll"]

# Dockerfile for Background Service (Worker)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyWorker/MyWorker.csproj", "MyWorker/"]
RUN dotnet restore "MyWorker/MyWorker.csproj"
COPY MyWorker/ MyWorker/
WORKDIR "/src/MyWorker"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/runtime:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyWorker.dll"]
```

### Dockerfile for Solution with Multiple Projects

Real-world .NET applications typically have multiple projects: the main application, class libraries, and test projects. The Dockerfile must handle these dependencies correctly for efficient builds.

```dockerfile
# Dockerfile for solution with multiple projects

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy all project files first (for layer caching)
COPY ["src/MyApp/MyApp.csproj", "src/MyApp/"]
COPY ["src/MyApp.Core/MyApp.Core.csproj", "src/MyApp.Core/"]
COPY ["src/MyApp.Infrastructure/MyApp.Infrastructure.csproj", "src/MyApp.Infrastructure/"]

# Restore dependencies
RUN dotnet restore "src/MyApp/MyApp.csproj"

# Copy all source code
COPY src/ src/

# Build and publish
WORKDIR "/src/src/MyApp"
RUN dotnet publish "MyApp.csproj" -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Using Dockerignore Effectively

```
# .dockerignore for .NET projects

# Build outputs
**/bin
**/obj
**/out

# IDE and editor files
.vs/
.vscode/
.idea/
*.user
*.suo
*.userosscache
*.sln.docstates

# Git
.git/
.gitignore
.gitattributes

# Docker
Dockerfile*
docker-compose*
.dockerignore

# Documentation
*.md
docs/

# Test projects (not needed in production image)
**/Tests/**
**/*Tests.csproj
TestResults/
*.trx
*.coverage

# NuGet
packages/
*.nupkg
*.snupkg
.nuget/

# Config files with secrets
appsettings.Development.json
appsettings.Local.json
*.local.json
.env
.env.*

# Node modules (if using client-side JS)
node_modules/

# Client app build (if built separately)
ClientApp/dist/

# Scripts
scripts/
*.ps1
*.sh
```

---

## Chapter 7: Multi-Stage Builds for .NET

### Understanding Multi-Stage Builds

Multi-stage builds are one of Docker's most powerful features for creating optimized images. They allow you to use multiple `FROM` statements in a single Dockerfile, where each `FROM` begins a new build stage. Artifacts can be selectively copied from one stage to another, allowing you to include only what's needed in the final image.

For .NET applications, multi-stage builds are essential because the SDK image required for building is significantly larger than the runtime image needed for execution. By using separate stages, the final image contains only the compiled application and runtime dependencies, not the compilers, SDK tools, and intermediate build artifacts.

```dockerfile
# Multi-stage build visualization

# Stage 1: Build (SDK image ~700MB)
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
# ... build steps ...
# This stage contains compilers, SDK, source code, obj/bin folders

# Stage 2: Publish (still SDK)
FROM build AS publish
# ... publish steps ...
# Produces optimized output in /app/publish

# Stage 3: Final (Runtime image ~200MB)
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
COPY --from=publish /app/publish .
# This stage only contains runtime + compiled app
# ~500MB smaller than including SDK!
```

### Advanced Multi-Stage Patterns

```dockerfile
# Comprehensive multi-stage build for .NET 8

# Stage 1: Base for all stages
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS base
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

# Stage 2: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project files for restore
COPY ["Directory.Build.props", "."]
COPY ["Directory.Packages.props", "."]
COPY ["src/MyApp/MyApp.csproj", "src/MyApp/"]
COPY ["src/MyApp.Core/MyApp.Core.csproj", "src/MyApp.Core/"]
COPY ["src/MyApp.Infrastructure/MyApp.Infrastructure.csproj", "src/MyApp.Infrastructure/"]

# Restore
RUN dotnet restore "src/MyApp/MyApp.csproj"

# Copy source code
COPY src/ src/

# Build
WORKDIR "/src/src/MyApp"
RUN dotnet build "MyApp.csproj" -c Release --no-restore -o /app/build

# Stage 3: Publish
FROM build AS publish
RUN dotnet publish "MyApp.csproj" -c Release --no-restore --no-build -o /app/publish /p:UseAppHost=false

# Stage 4: Test (optional)
FROM build AS test
WORKDIR "/src/src/MyApp.Tests"
RUN dotnet test "MyApp.Tests.csproj" -c Release --no-build

# Stage 5: Final runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Install required packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN adduser --disabled-password --gecos '' --uid 1000 appuser

# Copy published application
COPY --from=publish /app/publish .

# Set ownership
RUN chown -R appuser:appuser /app

# Create directories for logs, data
RUN mkdir -p /app/logs /app/data && chown -R appuser:appuser /app/logs /app/data

# Switch to non-root user
USER appuser

# Environment configuration
ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Alpine-based Images for Smaller Size

Alpine Linux provides a minimal base image that significantly reduces container size. However, it requires attention to compatibility and globalization.

```dockerfile
# Alpine-based multi-stage build for minimal size

FROM mcr.microsoft.com/dotnet/sdk:8.0-alpine AS build
WORKDIR /src

# Copy and restore
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj" -r linux-musl-x64

# Build and publish with trimming
COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"
RUN dotnet publish "MyApp.csproj" \
    -c Release \
    -r linux-musl-x64 \
    --self-contained true \
    /p:PublishTrimmed=true \
    /p:TrimMode=partial \
    -o /app/publish

# Final stage - Alpine runtime
FROM mcr.microsoft.com/dotnet/runtime-deps:8.0-alpine AS final
WORKDIR /app

# Install ICU for globalization (optional, increases size)
RUN apk add --no-cache icu-libs

# Create user
RUN adduser --disabled-password --gecos '' appuser

# Copy published app
COPY --from=build /app/publish .

# Set ownership
RUN chown -R appuser:appuser /app

USER appuser

ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

EXPOSE 8080
ENTRYPOINT ["./MyApp"]
```

### Self-Contained Deployments

Self-contained deployments include the .NET runtime with the application, eliminating the need for a runtime base image. This is useful for scenarios where you need complete control over the runtime version or want to minimize the base image dependencies.

```dockerfile
# Self-contained deployment Dockerfile

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj" -r linux-x64

COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"

# Publish as self-contained with trimming
RUN dotnet publish "MyApp.csproj" \
    -c Release \
    -r linux-x64 \
    --self-contained true \
    /p:PublishSingleFile=true \
    /p:PublishTrimmed=true \
    /p:IncludeNativeLibrariesForSelfExtract=true \
    /p:EnableCompressionInSingleFile=true \
    -o /app/publish

# Minimal final stage - using Ubuntu base instead of .NET runtime
FROM ubuntu:22.04 AS final
WORKDIR /app

# Install minimal dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libicu70 \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m appuser
COPY --from=build /app/publish .
RUN chown -R appuser:appuser /app

USER appuser
EXPOSE 8080
ENTRYPOINT ["./MyApp"]
```

---

## Chapter 8: Docker Compose for Development

### What is Docker Compose?

Docker Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application's services, networks, and volumes. Then, with a single command, you create and start all the services from your configuration. This makes it ideal for development environments, automated testing, and single-host deployments.

For .NET developers, Docker Compose simplifies the setup of development environments that include databases, caches, message queues, and other dependencies. Instead of installing and configuring each service manually, developers define everything in a compose file and run one command to start the entire stack.

```yaml
# docker-compose.yml - Basic structure
version: '3.8'

services:
  # Service 1: Web Application
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=db;Database=MyApp;User=sa;Password=YourPassword123;
    depends_on:
      - db
      - redis
    networks:
      - app-network

  # Service 2: Database
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourPassword123
    ports:
      - "1433:1433"
    volumes:
      - db-data:/var/opt/mssql
    networks:
      - app-network

  # Service 3: Redis Cache
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  db-data:
```

### Docker Compose Commands

```bash
# Start all services
docker compose up
docker compose up -d                    # Detached mode

# Build services before starting
docker compose up --build

# Start specific services
docker compose up web redis

# View running services
docker compose ps

# View logs
docker compose logs
docker compose logs web                 # Specific service
docker compose logs -f                  # Follow logs
docker compose logs --tail=100 web      # Last 100 lines

# Stop services
docker compose stop
docker compose stop web                 # Specific service

# Stop and remove containers
docker compose down
docker compose down -v                  # Also remove volumes

# Restart services
docker compose restart
docker compose restart web

# Execute commands in service container
docker compose exec web bash
docker compose exec db /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P YourPassword123

# Run one-off commands
docker compose run --rm web dotnet ef database update

# Scale services
docker compose up --scale web=3

# View service configuration
docker compose config
docker compose config --services        # List services

# Pull images
docker compose pull

# Build images
docker compose build
docker compose build --no-cache

# Validate compose file
docker compose config --quiet && echo "Valid" || echo "Invalid"
```

### Development Docker Compose Configuration

```yaml
# docker-compose.yml - Development environment
version: '3.8'

services:
  # .NET Web API
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: development
    ports:
      - "5000:5000"
      - "5001:5001"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=https://+:5001;http://+:5000
      - ASPNETCORE_Kestrel__Certificates__Default__Password=devpassword
      - ASPNETCORE_Kestrel__Certificates__Default__Path=/https/aspnetapp.pfx
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=MyAppDb;User=sa;Password=YourStrong@Password;TrustServerCertificate=True;
      - Redis__Connection=redis:6379
      - RabbitMQ__Host=rabbitmq
      - RabbitMQ__Username=guest
      - RabbitMQ__Password=guest
    volumes:
      - .:/app
      - ~/.vsdbg:/remote_debugger:rw
      - ~/.aspnet/https:/https:ro
    depends_on:
      sqlserver:
        condition: service_healthy
      redis:
        condition: service_started
      rabbitmq:
        condition: service_healthy
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # SQL Server
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Password
      - MSSQL_PID=Developer
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init-db.sql
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P YourStrong@Password -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - backend
    command: redis-server --appendonly yes

  # RabbitMQ
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"    # AMQP
      - "15672:15672"  # Management UI
    environment:
      - RABBITMQ_DEFAULT_USER=admin
      - RABBITMQ_DEFAULT_PASS=admin123
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - backend
    healthcheck:
      test: ["CMD", "rabbitmqctl", "status"]
      interval: 30s
      timeout: 10s
      retries: 5

  # Seq for structured logging
  seq:
    image: datalust/seq:latest
    ports:
      - "5341:80"
    environment:
      - ACCEPT_EULA=Y
    volumes:
      - seq-data:/data
    networks:
      - backend

  # Redis Commander (Redis GUI)
  redis-commander:
    image: rediscommander/redis-commander:latest
    environment:
      - REDIS_HOSTS=local:redis:6379
    ports:
      - "8081:8081"
    depends_on:
      - redis
    networks:
      - backend

networks:
  backend:
    driver: bridge

volumes:
  sqlserver-data:
  redis-data:
  rabbitmq-data:
  seq-data:
```

### Override Files for Different Environments

Docker Compose allows you to use multiple compose files that override each other, enabling different configurations for different environments.

```yaml
# docker-compose.override.yml - Local development overrides
version: '3.8'

services:
  api:
    build:
      target: development
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
    volumes:
      - .:/app
      - ~/.vsdbg:/remote_debugger:rw
    entrypoint: ["dotnet", "watch", "run", "--urls", "http://0.0.0.0:5000"]
```

```yaml
# docker-compose.prod.yml - Production overrides
version: '3.8'

services:
  api:
    build:
      target: final
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
    volumes: []  # No source mount in production
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3

  # Remove development tools in production
  redis-commander:
    deploy:
      replicas: 0
```

```bash
# Using multiple compose files
docker compose up                              # Uses docker-compose.yml + docker-compose.override.yml
docker compose -f docker-compose.yml up        # Only base file
docker compose -f docker-compose.yml -f docker-compose.prod.yml up  # Production config
docker compose -f docker-compose.yml -f docker-compose.prod.yml config  # View merged config
```

---

## Chapter 9: Working with Docker Volumes and Networks

### Understanding Docker Volumes

Docker volumes are the preferred mechanism for persisting data generated by and used by Docker containers. While containers are ephemeral—designed to be created, destroyed, and recreated—volumes exist independently of containers. This means data in volumes persists even when containers are removed.

Volumes have several advantages over bind mounts: they're easier to back up or migrate, they can be managed with Docker CLI commands, they work on both Linux and Windows containers, and they can be shared between containers more safely. For .NET applications, volumes are essential for storing database files, logs, user uploads, and any data that needs to survive container restarts.

```bash
# Volume management commands

# Create a volume
docker volume create mydata

# List volumes
docker volume ls

# Inspect volume
docker volume inspect mydata

# Remove a volume
docker volume rm mydata

# Remove all unused volumes
docker volume prune

# Use volume in container
docker run -v mydata:/app/data myimage
docker run --mount source=mydata,target=/app/data myimage

# Create volume with specific driver
docker volume create --driver local \
    --opt type=none \
    --opt device=/host/path \
    --opt o=bind \
    myvolume

# Backup a volume
docker run --rm -v mydata:/data -v $(pwd):/backup alpine tar czf /backup/backup.tar.gz -C /data .

# Restore a volume
docker run --rm -v mydata:/data -v $(pwd):/backup alpine sh -c "cd /data && tar xzf /backup/backup.tar.gz"
```

### Volume Types and Use Cases

```yaml
# docker-compose.yml - Volume examples
version: '3.8'

services:
  api:
    image: myapp:latest
    volumes:
      # Named volume (managed by Docker)
      - app-data:/app/data
      
      # Bind mount (maps to host directory)
      - ./logs:/app/logs
      
      # Anonymous volume (for temp data)
      - /app/temp
      
      # Read-only mount
      - ./config:/app/config:ro
      
      # Volume with specific driver
      - type: volume
        source: shared-data
        target: /app/shared
        volume:
          nocopy: true

  worker:
    image: myworker:latest
    volumes:
      # Shared volume between services
      - shared-data:/app/shared

volumes:
  # Named volume with default driver
  app-data:
  
  # Named volume with specific driver
  shared-data:
    driver: local
    driver_opts:
      type: tmpfs
      device: tmpfs
  
  # External volume (created outside compose)
  external-data:
    external: true
```

### Understanding Docker Networks

Docker networking allows containers to communicate with each other and the outside world. By default, Docker provides several network drivers: bridge (default for standalone containers), host (removes network isolation), overlay (for multi-host networking), and none (disables networking). For .NET microservices, understanding networking is crucial for service discovery and load balancing.

```bash
# Network management commands

# List networks
docker network ls

# Create a network
docker network create mynetwork
docker network create --driver bridge mynetwork
docker network create --subnet=172.20.0.0/16 mynetwork

# Inspect network
docker network inspect mynetwork

# Connect container to network
docker network connect mynetwork mycontainer

# Disconnect container from network
docker network disconnect mynetwork mycontainer

# Remove a network
docker network rm mynetwork

# Remove all unused networks
docker network prune

# Run container on specific network
docker run --network mynetwork myimage

# Run with host networking
docker run --network host myimage

# Run with no networking
docker run --network none myimage
```

### Network Configuration for .NET Microservices

```yaml
# docker-compose.yml - Network configuration for microservices
version: '3.8'

services:
  # API Gateway
  gateway:
    image: mygateway:latest
    ports:
      - "80:80"
      - "443:443"
    networks:
      - frontend
      - backend
    environment:
      - Services__Identity=http://identity:5000
      - Services__Catalog=http://catalog:5000
      - Services__Basket=http://basket:5000

  # Identity Service
  identity:
    image: myidentity:latest
    networks:
      - backend
    environment:
      - ASPNETCORE_URLS=http://+:5000
    depends_on:
      - identity-db

  identity-db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    networks:
      - backend
    volumes:
      - identity-db-data:/var/opt/mssql

  # Catalog Service
  catalog:
    image: mycatalog:latest
    networks:
      - backend
    environment:
      - ASPNETCORE_URLS=http://+:5000
    depends_on:
      - catalog-db

  catalog-db:
    image: mongo:latest
    networks:
      - backend
    volumes:
      - catalog-db-data:/data/db

  # Basket Service
  basket:
    image: mybasket:latest
    networks:
      - backend
    environment:
      - ASPNETCORE_URLS=http://+:5000
      - Redis__Connection=basket-redis:6379
    depends_on:
      - basket-redis

  basket-redis:
    image: redis:7-alpine
    networks:
      - backend
    volumes:
      - basket-redis-data:/data

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # Only accessible from connected containers

volumes:
  identity-db-data:
  catalog-db-data:
  basket-redis-data:
```

### Service Discovery with Docker DNS

Docker provides built-in DNS resolution for containers on the same network. Service names become DNS hostnames, enabling automatic service discovery without additional configuration.

```yaml
# Service discovery example
version: '3.8'

services:
  # Web API connects to database using service name as hostname
  api:
    build: .
    environment:
      # API can connect to 'db:1433' - 'db' is the service name
      - ConnectionStrings__DefaultConnection=Server=db;Database=MyApp;User=sa;Password=Password123;
    depends_on:
      - db
    networks:
      - app-network

  # Database is accessible as 'db' on the network
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=Password123
    networks:
      - app-network

  # Redis is accessible as 'redis' on the network
  redis:
    image: redis:7-alpine
    networks:
      - app-network

networks:
  app-network:
```

```bash
# Test DNS resolution from container
docker compose exec api ping db
docker compose exec api ping redis

# Inspect DNS settings
docker compose exec api cat /etc/resolv.conf
```

---

## Chapter 10: Containerizing .NET Web APIs

### Complete API Containerization Example

This chapter provides a comprehensive example of containerizing a .NET Web API, including Dockerfile, compose configuration, and deployment considerations.

```dockerfile
# Dockerfile for Production-Ready .NET Web API
# syntax=docker/dockerfile:1

# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy solution and project files
COPY ["Directory.Build.props", "."]
COPY ["Directory.Packages.props", "."]
COPY ["src/MyApi/MyApi.csproj", "src/MyApi/"]
COPY ["src/MyApi.Core/MyApi.Core.csproj", "src/MyApi.Core/"]
COPY ["src/MyApi.Infrastructure/MyApi.Infrastructure.csproj", "src/MyApi.Infrastructure/"]

# Restore packages
RUN dotnet restore "src/MyApi/MyApi.csproj"

# Copy source code
COPY src/ src/

# Build
WORKDIR "/src/src/MyApi"
RUN dotnet build "MyApi.csproj" -c Release -o /app/build --no-restore

# Publish
FROM build AS publish
RUN dotnet publish "MyApi.csproj" -c Release -o /app/publish /p:UseAppHost=false --no-build

# Final stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Create non-root user
RUN adduser --disabled-password --gecos '' --uid 1000 appuser

# Install curl for health checks
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

# Copy published application
COPY --from=publish /app/publish .
RUN chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Configure ports
EXPOSE 8080
EXPOSE 8081

# Environment configuration
ENV ASPNETCORE_URLS="http://+:8080" \
    ASPNETCORE_ENVIRONMENT=Production \
    DOTNET_RUNNING_IN_CONTAINER=true

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/health/ready || exit 1

# Entry point
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

### Program.cs Configuration for Containers

```csharp
// Program.cs - Container-optimized configuration
var builder = WebApplication.CreateBuilder(args);

// Configure Kestrel for containers
builder.WebHost.ConfigureKestrel(options =>
{
    var port = Environment.GetEnvironmentVariable("PORT") ?? "8080";
    options.ListenAnyIP(int.Parse(port));
});

// Add services
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Add health checks
builder.Services.AddHealthChecks()
    .AddSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")!)
    .AddRedis(builder.Configuration.GetConnectionString("Redis")!);

// Configure for containerized environment
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(30);
});

var app = builder.Build();

// Development-specific configuration
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// Health check endpoints
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        var response = new
        {
            status = report.Status.ToString(),
            checks = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                duration = e.Value.Duration.TotalMilliseconds
            }),
            totalDuration = report.TotalDuration.TotalMilliseconds
        };
        await context.Response.WriteAsync(JsonSerializer.Serialize(response));
    }
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});

app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false
});

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### appsettings.json for Container Environment

```json
// appsettings.json - Base configuration
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

```json
// appsettings.Production.json - Production overrides
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.AspNetCore": "Warning"
    },
    "Console": {
      "FormatterName": "json",
      "FormatterOptions": {
        "IncludeScopes": true,
        "TimestampFormat": "yyyy-MM-dd HH:mm:ss "
      }
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MyApi;User=sa;Password=${DB_PASSWORD};TrustServerCertificate=True;"
  },
  "Redis": {
    "Connection": "localhost:6379"
  },
  "Jwt": {
    "Issuer": "${JWT_ISSUER}",
    "Audience": "${JWT_AUDIENCE}",
    "Secret": "${JWT_SECRET}"
  }
}
```

### Docker Compose for API Development

```yaml
# docker-compose.yml - API development environment
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: build
    ports:
      - "5000:5000"
      - "5001:5001"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=https://+:5001;http://+:5000
      - ASPNETCORE_Kestrel__Certificates__Default__Password=devpassword
      - ASPNETCORE_Kestrel__Certificates__Default__Path=/https/aspnetapp.pfx
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=MyApi;User=sa;Password=YourStrong@Password;TrustServerCertificate=True;
      - ConnectionStrings__Redis=redis:6379
      - Jwt__Secret=YourDevelopmentSecretKeyHere123!
      - Jwt__Issuer=MyApi
      - Jwt__Audience=MyApiClients
    volumes:
      - .:/src
      - ~/.aspnet/https:/https:ro
    working_dir: /src
    entrypoint: ["dotnet", "watch", "run", "--urls", "https://0.0.0.0:5001;http://0.0.0.0:5000"]
    depends_on:
      sqlserver:
        condition: service_healthy
      redis:
        condition: service_started

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Password
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P YourStrong@Password -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  sqlserver-data:
  redis-data:
```

---

## Chapter 11: Containerizing .NET MVC and Blazor Applications

### Containerizing ASP.NET Core MVC

MVC applications have similar requirements to Web APIs but often include static files that need special consideration in container environments.

```dockerfile
# Dockerfile for ASP.NET Core MVC Application
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy and restore
COPY ["MyMvcApp/MyMvcApp.csproj", "MyMvcApp/"]
RUN dotnet restore "MyMvcApp/MyMvcApp.csproj"

# Build and publish
COPY MyMvcApp/ MyMvcApp/
WORKDIR "/src/MyMvcApp"
RUN dotnet publish -c Release -o /app/publish

# Final stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

# Install required packages for static files
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create user
RUN adduser --disabled-password --gecos '' appuser

# Copy application
COPY --from=build /app/publish .
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production

HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/ || exit 1

ENTRYPOINT ["dotnet", "MyMvcApp.dll"]
```

### Containerizing Blazor WebAssembly

Blazor WebAssembly apps require special handling because the server only serves static files—the actual app runs in the browser.

```dockerfile
# Dockerfile for Blazor WebAssembly
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy and restore
COPY ["MyBlazorApp/MyBlazorApp.csproj", "MyBlazorApp/"]
RUN dotnet restore "MyBlazorApp/MyBlazorApp.csproj"

# Build and publish (produces static files in wwwroot)
COPY MyBlazorApp/ MyBlazorApp/
WORKDIR "/src/MyBlazorApp"
RUN dotnet publish -c Release -o /app/publish

# Final stage - use nginx to serve static files
FROM nginx:alpine AS final
WORKDIR /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy published Blazor app (wwwroot contents)
COPY --from=build /app/publish/wwwroot .

# Set proper permissions
RUN chown -R nginx:nginx /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

```nginx
# nginx.conf for Blazor WebAssembly
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        # Gzip compression
        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/wasm;
        gzip_min_length 1000;

        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|wasm)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # Blazor routing - all routes return index.html
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Don't cache index.html
        location = /index.html {
            add_header Cache-Control "no-cache";
        }

        # Health check endpoint
        location /health {
            return 200 "healthy";
            add_header Content-Type text/plain;
        }
    }
}
```

### Containerizing Blazor Server

Blazor Server apps run on the server and use SignalR for UI updates, requiring persistent connections.

```dockerfile
# Dockerfile for Blazor Server Application
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["MyBlazorServer/MyBlazorServer.csproj", "MyBlazorServer/"]
RUN dotnet restore "MyBlazorServer/MyBlazorServer.csproj"

COPY MyBlazorServer/ MyBlazorServer/
WORKDIR "/src/MyBlazorServer"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app

RUN adduser --disabled-password --gecos '' appuser

COPY --from=build /app/publish .
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

# Configure for WebSocket support (required for SignalR)
ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production

HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/ || exit 1

ENTRYPOINT ["dotnet", "MyBlazorServer.dll"]
```

```csharp
// Program.cs - Blazor Server configuration for containers
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();

// Configure SignalR for containerized environment
builder.Services.AddSignalR(options =>
{
    options.MaximumReceiveMessageSize = 102400; // 100 KB
    options.EnableDetailedErrors = builder.Environment.IsDevelopment();
});

// Configure for containers
builder.WebHost.ConfigureKestrel(options =>
{
    var port = Environment.GetEnvironmentVariable("PORT") ?? "8080";
    options.ListenAnyIP(int.Parse(port));
});

// Health checks
builder.Services.AddHealthChecks();

var app = builder.Build();

// Configure HTTP pipeline
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseStaticFiles();
app.UseRouting();

app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.MapHealthChecks("/health");

app.Run();
```

---

## Chapter 12: Containerizing Background Services and Workers

### Containerizing IHostedService Workers

Background services and workers require different considerations than web applications—they typically don't expose HTTP endpoints and may need different health monitoring approaches.

```dockerfile
# Dockerfile for .NET Worker Service
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ["MyWorker/MyWorker.csproj", "MyWorker/"]
RUN dotnet restore "MyWorker/MyWorker.csproj"

COPY MyWorker/ MyWorker/
WORKDIR "/src/MyWorker"
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/runtime:8.0 AS final
WORKDIR /app

RUN adduser --disabled-password --gecos '' appuser

COPY --from=build /app/publish .
RUN chown -R appuser:appuser /app

USER appuser

# No HTTP port needed for worker
ENV DOTNET_ENVIRONMENT=Production

# Worker might run indefinitely without health check
# Use custom health check mechanism if needed
ENTRYPOINT ["dotnet", "MyWorker.dll"]
```

### Worker Service Program Configuration

```csharp
// Program.cs - Container-optimized Worker Service
using Microsoft.Extensions.Hosting;

var builder = Host.CreateDefaultBuilder(args);

builder.ConfigureServices((hostContext, services) =>
{
    services.AddHostedService<QueueProcessorWorker>();
    services.AddHostedService<ScheduledTaskWorker>();
    
    // Configure logging for containers
    services.AddLogging(loggingBuilder =>
    {
        loggingBuilder.AddConsole();
        if (hostContext.HostingEnvironment.IsProduction())
        {
            loggingBuilder.AddJsonConsole();
        }
    });
});

// Configure for graceful shutdown in containers
builder.ConfigureHostOptions(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(30);
});

var host = builder.Build();
await host.RunAsync();

// Worker implementation
public class QueueProcessorWorker : BackgroundService
{
    private readonly ILogger<QueueProcessorWorker> _logger;
    private readonly IServiceProvider _services;
    
    public QueueProcessorWorker(
        ILogger<QueueProcessorWorker> logger,
        IServiceProvider services)
    {
        _logger = logger;
        _services = services;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Queue Processor Worker starting");
        
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await ProcessMessagesAsync(stoppingToken);
                await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                // Graceful shutdown
                _logger.LogInformation("Queue Processor Worker stopping gracefully");
                break;
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing messages");
                await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
            }
        }
    }
    
    private async Task ProcessMessagesAsync(CancellationToken cancellationToken)
    {
        // Process messages from queue
        // This is where your actual work happens
        await Task.CompletedTask;
    }
}

public class ScheduledTaskWorker : BackgroundService
{
    private readonly ILogger<ScheduledTaskWorker> _logger;
    private readonly IServiceProvider _services;
    
    public ScheduledTaskWorker(
        ILogger<ScheduledTaskWorker> logger,
        IServiceProvider services)
    {
        _logger = logger;
        _services = services;
    }
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Scheduled Task Worker starting");
        
        // Run task every hour
        using var timer = new PeriodicTimer(TimeSpan.FromHours(1));
        
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                await ExecuteScheduledTaskAsync();
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error executing scheduled task");
            }
        }
    }
    
    private async Task ExecuteScheduledTaskAsync()
    {
        // Your scheduled task logic
        _logger.LogInformation("Executing scheduled task at {Time}", DateTime.UtcNow);
        await Task.CompletedTask;
    }
}
```

### Docker Compose for Worker Services

```yaml
# docker-compose.yml - Worker services
version: '3.8'

services:
  # Queue processor worker
  queue-processor:
    build:
      context: .
      dockerfile: Dockerfile.worker
    environment:
      - DOTNET_ENVIRONMENT=Production
      - RabbitMQ__Host=rabbitmq
      - RabbitMQ__Username=guest
      - RabbitMQ__Password=guest
      - ConnectionStrings__DefaultConnection=Server=sqlserver;Database=MyApp;User=sa;Password=YourPassword;TrustServerCertificate=True;
    depends_on:
      - rabbitmq
      - sqlserver
    networks:
      - backend
    restart: unless-stopped
    deploy:
      replicas: 2  # Run multiple instances
      resources:
        limits:
          memory: 512M

  # Background service with health endpoint
  health-monitored-worker:
    build:
      context: .
      dockerfile: Dockerfile.health-worker
    ports:
      - "8080:8080"
    environment:
      - ASPNETCORE_URLS=http://+:8080
      - DOTNET_ENVIRONMENT=Production
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"
    networks:
      - backend
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourPassword
    networks:
      - backend
    volumes:
      - sqlserver-data:/var/opt/mssql

networks:
  backend:

volumes:
  rabbitmq-data:
  sqlserver-data:
```

### Health-Monitored Worker Service

```csharp
// Program.cs - Worker with health endpoint
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);

// Add background services
builder.Services.AddHostedService<MyWorkerService>();

// Add health checks
builder.Services.AddHealthChecks()
    .AddCheck<WorkerHealthCheck>("worker_health");

// Configure port
var port = Environment.GetEnvironmentVariable("PORT") ?? "8080";
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(int.Parse(port));
});

var app = builder.Build();

app.MapHealthChecks("/health");
app.MapGet("/", () => "Worker Service Running");

await app.RunAsync();

// Health check implementation
public class WorkerHealthCheck : IHealthCheck
{
    private readonly MyWorkerService _worker;
    
    public WorkerHealthCheck(MyWorkerService worker)
    {
        _worker = worker;
    }
    
    public Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        if (_worker.IsHealthy)
        {
            return Task.FromResult(HealthCheckResult.Healthy("Worker is processing"));
        }
        
        return Task.FromResult(HealthCheckResult.Unhealthy("Worker is not processing"));
    }
}

// Worker service with health status
public class MyWorkerService : BackgroundService
{
    public bool IsHealthy { get; private set; }
    private DateTime _lastSuccessfulRun;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await DoWorkAsync();
                _lastSuccessfulRun = DateTime.UtcNow;
                IsHealthy = true;
            }
            catch
            {
                IsHealthy = DateTime.UtcNow - _lastSuccessfulRun < TimeSpan.FromMinutes(5);
            }
            
            await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);
        }
    }
    
    private async Task DoWorkAsync()
    {
        // Your work here
        await Task.CompletedTask;
    }
}
```

---

## Chapter 13: Database Containers for Development

### SQL Server Container Configuration

SQL Server containers are essential for .NET development, providing consistent database environments that match production.

```yaml
# docker-compose.yml - SQL Server configuration
version: '3.8'

services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: sqlserver
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Password123
      - MSSQL_PID=Developer  # Developer edition
      - MSSQL_AGENT_ENABLED=true
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
      - ./scripts:/scripts
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P YourStrong@Password123 -C -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks:
      - app-network

  # Admin UI for SQL Server
  adminer:
    image: adminer:latest
    ports:
      - "8080:8080"
    environment:
      - ADMINER_DEFAULT_SERVER=sqlserver
    depends_on:
      - sqlserver
    networks:
      - app-network

volumes:
  sqlserver-data:

networks:
  app-network:
```

### Database Initialization Scripts

```bash
#!/bin/bash
# scripts/init-db.sh - Initialize database

/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$SA_PASSWORD" -C -Q "
CREATE DATABASE [MyAppDb];
GO

USE [MyAppDb];
GO

CREATE SCHEMA [App];
GO

CREATE TABLE [App].[Users] (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(50) NOT NULL UNIQUE,
    Email NVARCHAR(255) NOT NULL UNIQUE,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE()
);
GO

CREATE USER [appuser] WITH PASSWORD = 'AppPassword123!';
ALTER ROLE db_datareader ADD MEMBER [appuser];
ALTER ROLE db_datawriter ADD MEMBER [appuser];
GO
"
```

```sql
-- scripts/init-db.sql
-- Create database
IF NOT EXISTS (SELECT * FROM sys.databases WHERE name = 'MyAppDb')
BEGIN
    CREATE DATABASE [MyAppDb];
END
GO

USE [MyAppDb];
GO

-- Create schema
IF NOT EXISTS (SELECT * FROM sys.schemas WHERE name = 'App')
BEGIN
    EXEC('CREATE SCHEMA [App]');
END
GO

-- Create tables
CREATE TABLE [App].[Users] (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(50) NOT NULL UNIQUE,
    Email NVARCHAR(255) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(255) NOT NULL,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 NULL
);
GO

CREATE TABLE [App].[Products] (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Description NVARCHAR(MAX),
    Price DECIMAL(18,2) NOT NULL,
    CreatedAt DATETIME2 DEFAULT GETUTCDATE()
);
GO

-- Create indexes
CREATE INDEX IX_Users_Email ON [App].[Users](Email);
CREATE INDEX IX_Users_Username ON [App].[Users](Username);
GO

-- Create application user
IF NOT EXISTS (SELECT * FROM sys.database_principals WHERE name = 'appuser')
BEGIN
    CREATE USER [appuser] WITH PASSWORD = 'AppPassword123!';
    ALTER ROLE db_datareader ADD MEMBER [appuser];
    ALTER ROLE db_datawriter ADD MEMBER [appuser];
END
GO
```

### PostgreSQL Container for .NET

```yaml
# docker-compose.yml - PostgreSQL for .NET
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: postgres
    environment:
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=AppPassword123
      - POSTGRES_DB=myappdb
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-postgres.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d myappdb"]
      interval: 10s
      timeout: 5s
      retries: 5

  # pgAdmin for management
  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@admin.com
      - PGADMIN_DEFAULT_PASSWORD=admin123
    ports:
      - "5050:80"
    depends_on:
      - postgres

volumes:
  postgres-data:
```

### Redis Container Configuration

```yaml
# docker-compose.yml - Redis configuration
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    container_name: redis
    command: redis-server --appendonly yes --requirepass RedisPassword123
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "RedisPassword123", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Commander (GUI)
  redis-commander:
    image: rediscommander/redis-commander:latest
    environment:
      - REDIS_HOSTS=local:redis:6379:0:RedisPassword123
    ports:
      - "8081:8081"
    depends_on:
      - redis

volumes:
  redis-data:
```

### Multi-Database Development Environment

```yaml
# docker-compose.yml - Complete development database stack
version: '3.8'

services:
  # SQL Server
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=YourStrong@Password123
    ports:
      - "1433:1433"
    volumes:
      - sqlserver-data:/var/opt/mssql
    networks:
      - databases

  # PostgreSQL
  postgres:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=AppPassword123
      - POSTGRES_DB=myappdb
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - databases

  # Redis
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - databases

  # RabbitMQ
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - "5672:5672"
      - "15672:15672"
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - databases

  # MongoDB
  mongodb:
    image: mongo:7
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=admin123
    ports:
      - "27017:27017"
    volumes:
      - mongodb-data:/data/db
    networks:
      - databases

  # Elasticsearch
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
    volumes:
      - elasticsearch-data:/usr/share/elasticsearch/data
    networks:
      - databases

volumes:
  sqlserver-data:
  postgres-data:
  redis-data:
  rabbitmq-data:
  mongodb-data:
  elasticsearch-data:

networks:
  databases:
```

---

## Chapter 14: Docker Security Best Practices

### Container Security Fundamentals

Container security encompasses securing the container runtime, the container images, and the orchestration platform. For .NET developers, understanding these principles is essential for building secure, production-ready containerized applications.

```dockerfile
# Security-focused Dockerfile for .NET
# syntax=docker/dockerfile:1

# Use specific version, not 'latest'
FROM mcr.microsoft.com/dotnet/sdk:8.0.100 AS build
WORKDIR /src

# Copy and build
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj"
COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"
RUN dotnet publish -c Release -o /app/publish

# Final stage with security best practices
FROM mcr.microsoft.com/dotnet/aspnet:8.0.1-jammy AS final

# Create non-root user before copying files
RUN adduser --disabled-password --gecos '' --uid 1000 appuser

WORKDIR /app

# Copy with proper ownership
COPY --from=build --chown=appuser:appuser /app/publish .

# Set directory permissions
RUN chmod -R 755 /app

# Switch to non-root user
USER appuser

# Read-only root filesystem (if supported by orchestration)
# This would be set in the deployment config, not Dockerfile

EXPOSE 8080

# Minimal environment variables
ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production

# Drop all capabilities by default
# These would be configured in the container runtime

HEALTHCHECK --interval=30s --timeout=3s \
    CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Security Configuration in Docker Compose

```yaml
# docker-compose.yml - Security best practices
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      # Read secrets from files, not environment variables
      - ConnectionStrings__DefaultConnection__File=/run/secrets/db_connection_string
    secrets:
      - db_connection_string
    security_opt:
      - no-new-privileges:true  # Prevent privilege escalation
    read_only: true  # Read-only root filesystem
    tmpfs:
      - /tmp  # Writable temp directory
    cap_drop:
      - ALL   # Drop all Linux capabilities
    cap_add:
      - NET_BIND_SERVICE  # Only add needed capabilities
    user: "1000:1000"  # Run as non-root
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3

secrets:
  db_connection_string:
    file: ./secrets/db_connection_string.txt

networks:
  app-network:
    driver: bridge
    internal: false
```

### Docker Scout for Image Security

```bash
# Analyze image for vulnerabilities
docker scout quickview myapp:latest

# Get detailed CVE report
docker scout cves myapp:latest

# Compare images
docker scout compare --from myapp:v1.0 --to myapp:v2.0

# Recommendations
docker scout recommendations myapp:latest
```

### Secrets Management

```yaml
# docker-compose.yml - Secrets management
version: '3.8'

services:
  api:
    image: myapp:latest
    secrets:
      - db_password
      - jwt_secret
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password
      - JWT_SECRET_FILE=/run/secrets/jwt_secret

secrets:
  db_password:
    file: ./secrets/db_password.txt
  jwt_secret:
    external: true  # Created externally (e.g., docker secret create)
```

```csharp
// Program.cs - Reading secrets from files in .NET
var builder = WebApplication.CreateBuilder(args);

// Read secrets from files (Docker secrets pattern)
static string? GetSecretFromFile(string? filePath)
{
    if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath))
        return null;
    
    return File.ReadAllText(filePath).TrimEnd();
}

// Configure from secrets
var dbPasswordFile = Environment.GetEnvironmentVariable("DB_PASSWORD_FILE");
var dbPassword = GetSecretFromFile(dbPasswordFile);

var jwtSecretFile = Environment.GetEnvironmentVariable("JWT_SECRET_FILE");
var jwtSecret = GetSecretFromFile(jwtSecretFile);

// Use in configuration
builder.Services.Configure<DatabaseOptions>(options =>
{
    options.ConnectionString = builder.Configuration.GetConnectionString("DefaultConnection")
        ?.Replace("${DB_PASSWORD}", dbPassword);
});
```

---

## Chapter 15: Optimizing .NET Container Images

### Image Size Optimization Strategies

Optimizing container image size is crucial for faster builds, quicker deployments, and reduced storage costs. For .NET applications, several strategies can significantly reduce image size.

```dockerfile
# Optimized Dockerfile with multiple techniques
# syntax=docker/dockerfile:1

# Use specific version, smaller base
FROM mcr.microsoft.com/dotnet/sdk:8.0.100-alpine AS build
WORKDIR /src

# Copy only what's needed for restore
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj" -r linux-musl-x64

# Copy source and build
COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"

# Publish with optimizations
RUN dotnet publish "MyApp.csproj" \
    -c Release \
    -r linux-musl-x64 \
    --self-contained false \  # Don't include runtime (use base image)
    -o /app/publish \
    /p:PublishTrimmed=false \  # Trimmed only for self-contained
    /p:DebugType=none \  # No debug symbols
    /p:DebugSymbols=false

# Final stage - smallest possible runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0.1-alpine AS final
WORKDIR /app

# Create non-root user
RUN adduser --disabled-password --gecos '' --uid 1000 appuser

# Copy only necessary files
COPY --from=build --chown=appuser:appuser /app/publish .

# Remove unnecessary files
RUN rm -rf /app/publish/*.pdb \
    /app/publish/*.xml \
    /app/publish/ref \
    /app/publish/refs

USER appuser

EXPOSE 8080

ENV ASPNETCORE_URLS=http://+:8080

ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Trimming and AOT Compilation

.NET 8 introduces improved trimming and Native AOT for even smaller images.

```dockerfile
# Native AOT Dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0.100 AS build
WORKDIR /src

COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj"

COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"

# Publish as Native AOT
RUN dotnet publish "MyApp.csproj" \
    -c Release \
    -r linux-x64 \
    --self-contained \
    /p:PublishAot=true \
    /p:StripSymbols=true \
    -o /app/publish

# Minimal final stage
FROM debian:bookworm-slim AS final
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    libicu72 \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m appuser
COPY --from=build --chown=appuser:appuser /app/publish/MyApp .

USER appuser
EXPOSE 8080

ENTRYPOINT ["./MyApp"]
```

### Layer Optimization

```dockerfile
# Layer-optimized Dockerfile
# Each instruction creates a layer - order matters for caching

# Good: Less frequently changed instructions first
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# First: Copy project files (changes rarely)
COPY ["MyApp/MyApp.csproj", "MyApp/"]
COPY ["Directory.Build.props", "."]
COPY ["Directory.Packages.props", "."]

# Second: Restore (changes when project structure changes)
RUN dotnet restore "MyApp/MyApp.csproj"

# Third: Copy source code (changes frequently)
COPY MyApp/ MyApp/

# Fourth: Build (changes when source changes)
WORKDIR "/src/MyApp"
RUN dotnet build -c Release -o /app/build --no-restore

# Fifth: Publish
RUN dotnet publish -c Release -o /app/publish --no-build

# Final: Copy artifacts (always runs, but minimal work)
FROM base AS final
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Build Cache Optimization

```bash
# Use BuildKit for better caching
DOCKER_BUILDKIT=1 docker build -t myapp:latest .

# In Dockerfile, use cache mounts
# syntax=docker/dockerfile:1

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Mount cache for NuGet packages
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN --mount=type=cache,target=/root/.nuget/packages \
    dotnet restore "MyApp/MyApp.csproj"

COPY MyApp/ MyApp/
WORKDIR "/src/MyApp"

# Mount cache for build output
RUN --mount=type=cache,target=/root/.nuget/packages \
    dotnet publish -c Release -o /app/publish

# Multi-platform builds
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest .
```

---

## Chapter 16: Docker Registry and Image Management

### Docker Hub and Container Registries

Container registries store and distribute Docker images. Docker Hub is the default public registry, but organizations typically use private registries for proprietary images.

```bash
# Docker Hub operations
docker login
docker logout

# Tag for Docker Hub
docker tag myapp:latest username/myapp:latest
docker tag myapp:latest username/myapp:v1.0.0

# Push to Docker Hub
docker push username/myapp:latest
docker push username/myapp:v1.0.0

# Pull from Docker Hub
docker pull username/myapp:latest

# Azure Container Registry
az acr login --name myregistry
docker tag myapp:latest myregistry.azurecr.io/myapp:latest
docker push myregistry.azurecr.io/myapp:latest

# AWS ECR
aws ecr get-login-password | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest

# Google Container Registry
gcloud auth configure-docker
docker tag myapp:latest gcr.io/project-id/myapp:latest
docker push gcr.io/project-id/myapp:latest
```

### Private Registry Setup

```yaml
# docker-compose.yml - Local private registry
version: '3.8'

services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
    environment:
      - REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry
      - REGISTRY_AUTH=htpasswd
      - REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd
      - REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm"
    volumes:
      - registry-data:/var/lib/registry
      - ./auth:/auth

  # Registry UI
  registry-ui:
    image: joxit/docker-registry-ui:latest
    ports:
      - "8080:80"
    environment:
      - REGISTRY_TITLE=My Private Registry
      - REGISTRY_URL=http://registry:5000
      - DELETE_IMAGES=true
    depends_on:
      - registry

volumes:
  registry-data:
```

```bash
# Create htpasswd file for registry auth
mkdir auth
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin password123 > auth/htpasswd

# Use private registry
docker tag myapp:latest localhost:5000/myapp:latest
docker push localhost:5000/myapp:latest
docker pull localhost:5000/myapp:latest
```

### Image Tagging Strategy

```
Image Tagging Best Practices:

myregistry.azurecr.io/myapp:v1.2.3
├── Registry: myregistry.azurecr.io
├── Repository: myapp
└── Tag: v1.2.3

Recommended Tags:
├── v1.2.3         - Semantic version (immutable)
├── v1.2           - Minor version (mutable, points to latest patch)
├── v1             - Major version (mutable, points to latest minor)
├── latest         - Latest stable (mutable, use carefully)
├── main-abc123    - Branch-sha (for CI/CD)
├── develop        - Development branch latest
├── 2024-01-15     - Date-based (for releases)
└── sha-abc123     - Git SHA (for traceability)

Tagging Strategy:
1. Every build gets a unique tag (commit SHA or build number)
2. Release builds get semantic version tags
3. 'latest' tag points to the most recent stable release
4. Environment tags (dev, staging, prod) for deployment tracking
```

```bash
# Comprehensive tagging script
#!/bin/bash

REGISTRY="myregistry.azurecr.io"
APP_NAME="myapp"
GIT_SHA=$(git rev-parse --short HEAD)
BRANCH=$(git rev-parse --abbrev-ref HEAD)
DATE=$(date +%Y%m%d)
VERSION="1.2.3"

# Build with multiple tags
docker build \
  -t $REGISTRY/$APP_NAME:$GIT_SHA \
  -t $REGISTRY/$APP_NAME:$BRANCH-$DATE \
  -t $REGISTRY/$APP_NAME:v$VERSION \
  -t $REGISTRY/$APP_NAME:v${VERSION%.*} \
  -t $REGISTRY/$APP_NAME:v${VERSION%%.*} \
  -t $REGISTRY/$APP_NAME:latest \
  .

# Push all tags
docker push --all-tags $REGISTRY/$APP_NAME
```

---

## Chapter 17: CI/CD with Docker and .NET

### GitHub Actions for .NET Docker

```yaml
# .github/workflows/docker-build.yml
name: Docker Build and Push

on:
  push:
    branches: [ main, develop ]
    tags: [ 'v*' ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
    - name: Checkout
      uses: actions/checkout@v4

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Log in to Container Registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=semver,pattern={{major}}.{{minor}}
          type=sha

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        push: ${{ github.event_name != 'pull_request' }}
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
        platforms: linux/amd64,linux/arm64

  test:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
    - name: Checkout
      uses: actions/checkout@v4

    - name: Run tests
      run: |
        docker compose -f docker-compose.test.yml up --abort-on-container-exit --exit-code-from test

  scan:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'

    - name: Upload Trivy scan results
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
```

### Azure DevOps Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
    - main
    - develop
  tags:
    include:
    - v*

variables:
  imageName: 'myapp'
  registry: 'myregistry.azurecr.io'

stages:
- stage: Build
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: UseDotNet@2
      inputs:
        packageType: 'sdk'
        version: '8.0.x'
    
    - script: dotnet build --configuration Release
      displayName: 'Build application'
    
    - script: dotnet test --configuration Release --no-build
      displayName: 'Run tests'

- stage: DockerBuild
  dependsOn: Build
  jobs:
  - job: BuildImage
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: Docker@2
      inputs:
        containerRegistry: 'MyAzureContainerRegistry'
        repository: '$(imageName)'
        command: 'buildAndPush'
        Dockerfile: '**/Dockerfile'
        tags: |
          $(Build.BuildId)
          latest
        buildContext: '$(Build.SourcesDirectory)'

- stage: Deploy
  dependsOn: DockerBuild
  condition: and(succeeded(), startsWith(variables['Build.SourceBranch'], 'refs/tags/v'))
  jobs:
  - deployment: DeployToProduction
    environment: 'production'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: 'myK8sConnection'
              namespace: 'default'
              manifests: |
                kubernetes/deployment.yml
                kubernetes/service.yml
              containers: '$(registry)/$(imageName):$(Build.BuildId)'
```

---

## Chapter 18: Docker Swarm and Orchestration Basics

### Docker Swarm Overview

Docker Swarm is Docker's native clustering and orchestration solution. It turns a pool of Docker hosts into a single virtual Docker host, enabling you to deploy services across multiple nodes with built-in load balancing and high availability.

```bash
# Initialize Swarm cluster
docker swarm init

# Get join token for workers
docker swarm join-token worker

# Join as worker
docker swarm join --token TOKEN MANAGER_IP:2377

# List nodes
docker node ls

# Create a service
docker service create --name web --replicas 3 -p 80:80 nginx

# List services
docker service ls

# Scale service
docker service scale web=5

# Update service
docker service update --image nginx:latest web

# Remove service
docker service rm web

# Leave swarm
docker swarm leave --force
```

### Docker Stack Deployment

```yaml
# docker-stack.yml - Production deployment
version: '3.8'

services:
  api:
    image: myregistry.azurecr.io/myapp:latest
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      rollback_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - app-network
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
    secrets:
      - db_connection_string

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.role == manager
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD_FILE=/run/secrets/sa_password
    volumes:
      - db-data:/var/opt/mssql
    networks:
      - app-network
    secrets:
      - sa_password

networks:
  app-network:
    driver: overlay

volumes:
  db-data:

secrets:
  db_connection_string:
    external: true
  sa_password:
    external: true
```

```bash
# Deploy stack
docker stack deploy -c docker-stack.yml myapp

# List stacks
docker stack ls

# List services in stack
docker stack services myapp

# Remove stack
docker stack rm myapp
```

---

## Chapter 19: Kubernetes Fundamentals for .NET Developers

### Kubernetes Concepts

Kubernetes (K8s) is the industry-standard container orchestration platform. Understanding its core concepts is essential for deploying .NET applications at scale.

```yaml
# kubernetes/deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myregistry.azurecr.io/myapp:latest
        ports:
        - containerPort: 8080
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "Production"
        - name: ConnectionStrings__DefaultConnection
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: connection-string
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
      imagePullSecrets:
      - name: myregistry-secret
```

```yaml
# kubernetes/service.yml
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp
            port:
              number: 80
```

```yaml
# kubernetes/configmap.yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  ASPNETCORE_ENVIRONMENT: "Production"
  LOG_LEVEL: "Information"
  CORS_ORIGINS: "https://example.com"

---
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
type: Opaque
stringData:
  connection-string: "Server=sqlserver;Database=MyApp;User=sa;Password=Password123;"
  jwt-secret: "your-jwt-secret-key-here"
```

---

## Chapter 20: Monitoring and Logging Containers

### Structured Logging for .NET Containers

```csharp
// Program.cs - Container-optimized logging
var builder = WebApplication.CreateBuilder(args);

// Configure logging for containers
builder.Logging.ClearProviders();

if (builder.Environment.IsProduction())
{
    // JSON logging for container environments
    builder.Logging.AddJsonConsole(options =>
    {
        options.IncludeScopes = true;
        options.TimestampFormat = "yyyy-MM-dd HH:mm:ss ";
    });
}
else
{
    builder.Logging.AddConsole();
}

// Add OpenTelemetry
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter(options =>
        {
            options.Endpoint = new Uri(Environment.GetEnvironmentVariable("OTEL_EXPORTER_OTLP_ENDPOINT") ?? "http://localhost:4317");
        }))
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter());

var app = builder.Build();

app.MapGet("/", () => "Hello from container!");

app.Run();
```

### Docker Compose for Monitoring Stack

```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
  # Prometheus for metrics
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'

  # Grafana for visualization
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

  # Loki for logs
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - loki-data:/loki

  # OpenTelemetry Collector
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
    volumes:
      - ./otel-config.yml:/etc/otelcol-contrib/config.yaml

volumes:
  prometheus-data:
  grafana-data:
  loki-data:
```

---

## Chapter 21: Troubleshooting Common Issues

### Common Container Issues and Solutions

```bash
# Container won't start
docker logs container-name
docker inspect container-name

# Container crashes immediately
docker run --rm -it image-name sh  # Interactive shell
docker run --rm --entrypoint sh image-name  # Override entrypoint

# Network issues
docker network inspect network-name
docker exec container-name ping other-container
docker exec container-name nslookup other-container

# Volume issues
docker volume inspect volume-name
docker run --rm -v volume-name:/data alpine ls -la /data

# Performance issues
docker stats
docker system df

# Clear everything and start fresh
docker system prune -a --volumes

# Debug .NET container
docker exec -it container-name /bin/bash
dotnet --info
cat /etc/os-release

# View environment variables
docker exec container-name env

# Copy files from container
docker cp container-name:/app/logs ./logs
```

### .NET-Specific Troubleshooting

```bash
# Enable debugging in container
docker run -e COMPlus_EnableDiagnostics=1 -p 5000:5000 myapp

# View .NET environment
docker exec container-name dotnet --info
docker exec container-name dotnet --list-runtimes
docker exec container-name dotnet --list-sdks

# Memory issues
docker exec container-name cat /proc/1/status | grep -i mem

# Thread dump
docker exec container-name dotnet-dump collect -p 1

# Common issues:

# 1. HTTPS certificate issues
# Solution: Use development certificates
dotnet dev-certs https -ep ${HOME}/.aspnet/https/aspnetapp.pfx -p devpassword

# 2. Connection string issues
# Solution: Verify network connectivity and connection string format
docker exec container-name curl -v sqlserver:1433

# 3. Permission denied
# Solution: Check user permissions and file ownership
docker exec container-name ls -la /app

# 4. Out of memory
# Solution: Increase container memory limit
docker update --memory 1g container-name
```

---

## Chapter 22: Quick Reference Cheatsheet

### Essential Docker Commands

| Command | Description |
|---------|-------------|
| `docker build -t name:tag .` | Build image from Dockerfile |
| `docker run -d -p 8080:80 image` | Run container in detached mode |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List local images |
| `docker logs container` | View container logs |
| `docker exec -it container bash` | Execute shell in container |
| `docker stop container` | Stop container |
| `docker rm container` | Remove container |
| `docker rmi image` | Remove image |
| `docker compose up -d` | Start compose stack |
| `docker compose down` | Stop and remove compose stack |
| `docker system prune` | Remove unused data |
| `docker stats` | View resource usage |

### .NET Docker Commands

| Command | Description |
|---------|-------------|
| `docker build -t myapp .` | Build .NET app image |
| `docker run -p 8080:8080 myapp` | Run .NET container |
| `docker run -e ASPNETCORE_ENVIRONMENT=Development myapp` | Run with environment |
| `docker compose up --build` | Rebuild and run compose |
| `docker exec container dotnet --info` | View .NET info |

### Dockerfile Instructions

| Instruction | Description |
|-------------|-------------|
| `FROM image:tag` | Set base image |
| `WORKDIR /path` | Set working directory |
| `COPY src dest` | Copy files |
| `RUN command` | Execute command |
| `ENV KEY=value` | Set environment variable |
| `EXPOSE port` | Document port |
| `ENTRYPOINT ["cmd"]` | Set entry point |
| `CMD ["arg"]` | Set default arguments |

---

## Chapter 23: Additional Resources

### Official Documentation

- [Docker Documentation](https://docs.docker.com/)
- [.NET Docker Guide](https://docs.microsoft.com/en-us/dotnet/core/docker/)
- [Docker Hub .NET Images](https://hub.docker.com/_/microsoft-dotnet/)

### Tools

| Tool | Purpose |
|------|---------|
| Docker Desktop | GUI for Docker on Mac/Windows |
| Docker Compose | Multi-container orchestration |
| Docker Scout | Security scanning |
| BuildKit | Enhanced build engine |
| Portainer | Docker management UI |
| LazyDocker | Terminal UI for Docker |

### Best Practices Summary

1. Use multi-stage builds to minimize image size
2. Run containers as non-root user
3. Use specific image versions, not `:latest`
4. Leverage build cache for faster builds
5. Use Docker Compose for local development
6. Implement health checks for all services
7. Use secrets for sensitive configuration
8. Optimize images with Alpine or distroless bases
9. Use structured logging in containers
10. Implement proper signal handling for graceful shutdown

---

## Conclusion

Mastering Docker and containerization is essential for modern .NET development. This guide has covered everything from fundamental concepts to advanced production practices, providing you with the knowledge to effectively containerize .NET applications of all types.

Key takeaways:

1. **Containers provide consistency** - Same behavior across development, testing, and production
2. **Multi-stage builds are essential** - Separate build and runtime environments for optimal images
3. **Security matters** - Run as non-root, use minimal base images, scan for vulnerabilities
4. **Compose simplifies development** - Define entire stacks in a single file
5. **Optimize for production** - Smaller images mean faster deployments and lower costs
6. **CI/CD integration is crucial** - Automate builds, tests, and deployments
7. **Orchestration scales** - Docker Swarm for simple needs, Kubernetes for complex ones
8. **Monitoring and logging are not optional** - Implement structured logging and health checks

Continue practicing these concepts to build production-ready containerized .NET applications.
