# Docker Architecture and How Docker Works

## 1. Docker Overview

Docker is a software platform that simplifies the process of building, running, managing, and distributing applications using containers.

**Key facts about Docker:**

- **Developed by Docker, Inc.:** Docker was originally created inside dotCloud, a platform-as-a-service company. After Docker was released as open source in 2013, dotCloud renamed itself Docker, Inc. to focus on it.
- **Open Source:** Docker Engine is open source. Its upstream code lives in the **Moby** project, and it relies on other open-source components such as containerd and runc, which we will study in this chapter.
- **OS-Level Virtualization:** Docker uses operating system features to isolate applications. Containers share the host operating system kernel.
- **Application Isolation:** Applications run inside isolated containers with their own processes, filesystems, networking, and configurations.
- **Docker Products:** Docker offers different products and subscription plans. Docker Engine is available as open-source software, while Docker Desktop and other commercial offerings have their own licensing models.

---

## 2. Docker Architecture

### 2.1 Overview: A Client-Server Architecture

Docker uses a **client-server architecture**: a client sends requests, and a server (the Docker Daemon) executes them.

To understand it, it helps to separate two kinds of elements.

**The components (who does the work):**

1. **Docker Client:** sends the requests.
2. **Docker Host:** the machine where the work happens.
3. **Docker Daemon:** the server that runs on the Docker Host and executes the requests.
4. **Docker Registry:** the remote service that stores and distributes images.

**The objects (what is being managed):**

5. **Docker Images:** read-only templates.
6. **Docker Containers:** instances created from images.

The daemon also manages other objects, such as **networks** and **volumes**, which we will study in later chapters.

### 2.2 Docker Client

The **Docker Client** is the interface that allows users and developers to interact with Docker.

The most common way to interact with Docker is through the Command Line Interface (CLI), the `docker` command.

For example:

```bash
docker run nginx
docker ps
docker images
docker stop my_container
```

**How does it work?**

- The user executes a Docker command through the CLI.
- The Docker Client sends a request to the Docker Daemon through the Docker API.
- The Docker Daemon processes the request and performs the requested operation.
- The result is returned to the client.

The client does not create containers, download images, or build anything by itself. It only sends requests and displays the answers.

**Important:** The Docker Client and Docker Daemon do not have to run on the same machine. A Docker Client can communicate with a remote Docker Host. We will see how in Section 2.8.

### 2.3 Docker Host

The **Docker Host** is the physical machine or virtual machine where Docker Engine runs.

It provides the resources needed to build and run containers, such as:

- CPU
- RAM
- Storage
- Network connectivity
- Operating system kernel

The Docker Host runs the Docker Daemon, which manages Docker resources. Images, containers, networks, and volumes are all stored on the Docker Host.

### 2.4 Docker Daemon (dockerd)

The **Docker Daemon (`dockerd`)** is a background service responsible for managing Docker resources.

It is one of the main components of Docker Engine.

Its responsibilities include:

- Listening for Docker API requests from the Docker Client.
- Managing Docker images.
- Creating and managing containers.
- Managing Docker networks and volumes.
- Building Docker images when requested.
- Communicating with Docker registries to pull and push images.
- Managing the container lifecycle (create, start, stop, restart, and remove).

In simple terms, the Docker Daemon receives requests and coordinates the operations needed to fulfill them. As we will see in Section 3, it does not do all of this alone: it delegates the low-level container work to other components.

### 2.5 Docker Images

A **Docker Image** is a read-only template used to create containers.

It contains everything needed to run an application, including:

- Application code.
- Required libraries.
- Dependencies.
- Runtime.
- Configuration files.

**Important characteristics:**

- Images are generally built using a Dockerfile.
- Images are composed of read-only layers.
- Multiple containers can be created from the same image.
- Containers can add their own writable layer without modifying the original image.

Think of an image as a blueprint and a container as an instance created from that blueprint (like a class and an object in OOP).

### 2.6 Docker Containers

A **Docker Container** is an isolated environment created from a Docker Image.

It is used to run an application and its processes.

Key characteristics:

- A container is an instance of a Docker Image.
- When it runs, it runs as one or more isolated processes on the host operating system.
- It has its own isolated filesystem, network configuration, and process environment.
- It shares the host operating system kernel.
- It can be created, started, stopped, restarted, and removed.

**Remember:** A Docker Image is the template; a Docker Container is an instance created from it. A container is not necessarily running: it can also be in the `Created` or `Exited` state.

### 2.7 Docker Registries

A **Docker Registry** is a service used to store and distribute Docker Images.

It allows developers to share images and retrieve them whenever needed.

Popular examples include:

- **Docker Hub:** The default public registry, where developers can find and publish Docker images.
- **GitHub Container Registry (GHCR):** A registry provided by GitHub.
- **Amazon Elastic Container Registry (Amazon ECR):** A container image registry provided by AWS.
- **Google Artifact Registry:** A service for storing and managing container images and other artifacts.

Two important operations:

- **Pull:** Download an image from a registry to the Docker Host.
- **Push:** Upload an image from the Docker Host to a registry.

Examples:

```bash
# Download an image from Docker Hub
docker pull nginx

# Upload an image to a registry
docker push username/my-app:latest
```

**Important:** It is the **daemon** that talks to the registry, not the client. When you use a remote Docker Host, `docker pull` downloads the image onto that remote host, not onto your own machine.

### 2.8 How the Client Talks to the Daemon

The Docker API is a **REST API** (HTTP requests and JSON responses). The question is: where does the client send these requests?

**On the same machine (the default on Linux):** the daemon listens on a **Unix socket**, a special file used for communication between processes on the same machine:

```text
/var/run/docker.sock
```

Every `docker` command you type is converted into an HTTP request sent through this socket.

You can prove it by calling the API yourself with `curl`:

```bash
curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

This returns, in JSON, the same list of running containers that `docker ps` displays. The `docker` command is just a convenient client for this API.

**On a remote machine:** the client can reach a remote daemon through SSH (recommended) or TCP, for example:

```bash
docker -H ssh://user@remote-server ps
```

You can also set the `DOCKER_HOST` environment variable, or create a **Docker context** to switch easily between several hosts:

```bash
docker context create my-server --docker "host=ssh://user@remote-server"
docker context use my-server
docker ps    # Now lists the containers on the remote server
```

> **Security warning:** Access to `/var/run/docker.sock` is equivalent to **root access on the host**. Anyone who can talk to the daemon can, for example, start a container that mounts the host's entire filesystem. This is why adding a user to the `docker` group must be done carefully, and why the socket should never be exposed over the network without protection (use SSH, or TCP with TLS). Docker also offers a **rootless mode** that runs the daemon without root privileges.

### 2.9 Connecting the Dots

Here is how the main components interact when you run a container:

1. The user sends a command through the Docker Client.
2. The Docker Client sends an API request to the Docker Daemon (through the Unix socket, or through SSH/TCP for a remote host).
3. The Docker Daemon processes the request.
4. If an image is required and is not available on the Docker Host, the **daemon** pulls it from a registry.
5. The daemon creates and starts a container from that image.
6. The result is returned to the Docker Client.

**Docker Architecture Illustration:**

![Docker Architecture](assets/docker-architecture.png "Docker Architecture")

---

## 3. Inside the Docker Host: How Docker Works

Now that we understand the main components, let's look inside the Docker Host to understand what happens when we run a container.

### 3.1 The Chain of Components

The Docker Daemon does not create containers by itself. It delegates the work to a chain of more specialized components:

```text
docker (CLI)
   │  REST API over /var/run/docker.sock
   ▼
dockerd (Docker Daemon)
   │  gRPC API over /run/containerd/containerd.sock
   ▼
containerd
   │  starts one shim per container
   ▼
containerd-shim-runc-v2
   │  calls runc to create the container
   ▼
runc  ──►  creates the container process, then exits
   │
   ▼
Container process (for example, nginx)
```

Each component has a narrower job than the previous one. We already covered the CLI (Section 2.2) and the daemon (Section 2.4). Let's look at the others.

> **Linux only:** this chain runs directly on Linux hosts. With Docker Desktop on Windows or macOS, the same components run inside a lightweight Linux virtual machine managed by Docker Desktop.

### 3.2 dockerd: The Coordinator

Inside this chain, the role of `dockerd` is to provide the Docker-specific, high-level features:

- The Docker API used by the CLI.
- Image builds (`docker build`).
- Networking: creating networks, assigning IP addresses, configuring port publishing.
- Volumes.
- Communication with registries.

When it needs to create or run a container, it asks **containerd** to do it.

### 3.3 containerd

**containerd** is a container runtime responsible for managing the container lifecycle. It runs as its own service, separate from `dockerd`.

Its responsibilities include:

- Managing container lifecycles (create, start, stop, delete).
- Managing container storage snapshots (the filesystems of containers).
- Managing images and their content (see the note below).
- Starting and supervising container processes through shims.

containerd is not specific to Docker. It is also widely used in Kubernetes environments, where Kubernetes talks to containerd directly, without `dockerd`.

containerd organizes its resources into **namespaces** (not to be confused with Linux namespaces). Docker uses the containerd namespace called `moby`. This is why other tools using the same containerd do not see Docker's containers by default, and vice versa.

> **Note about image management:** historically, `dockerd` stored and managed images itself, using its own storage drivers (such as `overlay2`). Recent versions of Docker Engine use the **containerd image store** by default on new installations, which delegates image storage to containerd. This is why the previous chapter's `docker inspect` output showed `"Driver": "overlayfs"` (a containerd snapshotter) rather than `overlay2`. You can check which one your installation uses with `docker info`.

### 3.4 containerd-shim

For each container, containerd starts a small process called a **shim** (`containerd-shim-runc-v2`).

The shim:

- Calls runc to create and start the container.
- Becomes the **parent process** of the container once runc has exited.
- Keeps the container's standard input and output open (this is what makes `docker logs` and `docker attach` possible).
- Collects the container's exit code when it stops, and reports it to containerd.

**Why does this matter?** Because the shim, not containerd or dockerd, is the parent of the container process, you can restart or upgrade containerd without killing running containers. With the `live-restore` option enabled in Docker's configuration, the same applies to `dockerd`.

**Link with the previous chapter:** in the `docker top my_container` output, the NGINX master process had a PPID (parent PID) of `13028`. That parent process is the containerd shim of `my_container`. You will verify it in the lab (Section 5).

### 3.5 runc

**runc** is a low-level container runtime that creates and runs containers according to the Open Container Initiative (OCI) specifications.

It is responsible for setting up the container's isolated execution environment, using two Linux kernel features.

**Namespaces** isolate what a process can **see**. Each type of namespace isolates one kind of resource:

| Namespace | Isolates                                | Effect for the container                                              |
| --------- | --------------------------------------- | --------------------------------------------------------------------- |
| `pid`     | Process IDs                             | Its main process is PID 1; it sees only its own processes.            |
| `net`     | Network interfaces, IP addresses, ports | Its own network stack and IP address.                                 |
| `mnt`     | Mount points                            | Its own filesystem tree.                                              |
| `uts`     | Hostname                                | Its own hostname (the container ID by default).                       |
| `ipc`     | Inter-process communication             | Cannot use shared memory of other containers.                         |
| `user`    | User and group IDs                      | Can map root inside to a normal user outside (used by rootless mode). |
| `cgroup`  | View of the cgroup hierarchy            | Sees only its own cgroup.                                             |

You already observed the `pid` namespace in the previous chapter: the NGINX master process was PID 13049 on the host, but PID 1 inside the container.

**Control Groups (cgroups)** limit and measure what a process can **use**: CPU, memory, number of processes, disk I/O. When you run `docker run --memory 512m`, Docker configures a cgroup that limits the container to 512 MB of RAM.

In simple terms: **namespaces control what the container sees; cgroups control how much it can use.**

Once the container process has started, **runc exits**. It is not a long-running service: the shim takes over as the container's parent process.

### 3.6 The OCI Specifications

The **Open Container Initiative (OCI)** is an industry standard that defines, among other things:

- The **runtime specification:** how a container must be created and run. runc is the reference implementation.
- The **image specification:** the format of container images.
- The **distribution specification:** how images are pushed to and pulled from registries.

Thanks to these standards, an image built with Docker can also run with other tools, such as Podman or Kubernetes, and can be stored in any compliant registry.

---

## 4. How Everything Works Together

Let's imagine that you execute:

```bash
docker run -d -p 8080:80 nginx
```

Here is what happens behind the scenes:

1. **Docker CLI:** Converts the command into an API request and sends it to `dockerd` through `/var/run/docker.sock`.
2. **dockerd:** Checks whether the `nginx:latest` image is available on the Docker Host. If not, it pulls it from the configured registry (Docker Hub by default).
3. **dockerd:** Prepares the container configuration and the networking: it connects the container to the default `bridge` network, reserves an IP address, and sets up the rules that forward host port `8080` to container port `80`.
4. **containerd:** Receives the request from `dockerd`, prepares the container's filesystem snapshot from the image layers, and starts a shim for the container.
5. **containerd-shim:** Calls runc.
6. **runc:** Creates the namespaces and cgroups, starts the NGINX process inside them, then exits.
7. **Container:** NGINX is running. The shim is its parent process and keeps watching it.
8. **dockerd → CLI:** The container ID is returned to the CLI, which prints it.

### 4.1 Docker Engine Architecture Summary

| Component       | Main Responsibility                                                | Runs as                          |
| --------------- | ------------------------------------------------------------------ | -------------------------------- |
| Docker CLI      | Converts commands into API requests and displays the results.      | A command you run                |
| dockerd         | Docker API, builds, networking, volumes, registries; coordination. | A service (`docker.service`)     |
| containerd      | Container lifecycle, snapshots, images.                            | A service (`containerd.service`) |
| containerd-shim | Parent of one container; keeps its I/O open; collects exit code.   | One process per container        |
| runc            | Creates namespaces and cgroups and starts the container process.   | Short-lived, exits after start   |

Together, these components form the foundation of Docker Engine.

---

## 5. Lab: Observe the Architecture

> **Linux only:** run these commands on a Linux host where Docker Engine is installed. Some commands require `sudo`, unless your user is in the `docker` group.

### 5.1 Client and server versions

```bash
docker version
```

Example output (simplified; your versions will differ):

```text
Client: Docker Engine - Community
 Version:           29.1.2
 API version:       1.52
 ...

Server: Docker Engine - Community
 Engine:
  Version:          29.1.2
  API version:      1.52 (minimum version 1.44)
  ...
 containerd:
  Version:          v2.2.0
 runc:
  Version:          1.3.3
 docker-init:
  Version:          0.19.0
```

This single command shows the whole architecture: the **Client** section describes the CLI, and the **Server** section describes the daemon (Engine) and the components it relies on: containerd and runc.

If the daemon is not running, the Client section still appears, but the Server section is replaced by an error such as `Cannot connect to the Docker daemon`. This proves that the client and the daemon are two separate programs.

### 5.2 Two separate services

```bash
systemctl status docker
systemctl status containerd
```

`dockerd` and `containerd` are two independent services, each with its own status and logs.

You can also display general information about the daemon:

```bash
docker info
```

Look for the number of containers and images, the storage driver, and the `Default Runtime: runc` line.

### 5.3 The socket and the API

Look at the socket file:

```bash
ls -l /var/run/docker.sock
```

Example output:

```text
srw-rw---- 1 root docker 0 Dec  3 10:00 /var/run/docker.sock
```

The `s` at the beginning means it is a socket. It belongs to the `docker` group: this is why members of that group can use Docker without `sudo`.

Now call the API directly, without the `docker` command:

```bash
curl --unix-socket /var/run/docker.sock http://localhost/version
curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

The first request returns the same information as `docker version` (server part); the second returns the running containers, like `docker ps`.

### 5.4 Find the shim

Start an NGINX container:

```bash
docker run -d --name arch_demo nginx
```

Display the process tree of the host:

```bash
ps -ef --forest | grep -A 3 containerd-shim
```

Example output (simplified):

```text
root   13028      1  0 12:00 ?  00:00:00 /usr/bin/containerd-shim-runc-v2 -namespace moby -id 5f2c1a... -address /run/containerd/containerd.sock
root   13049  13028  0 12:00 ?  00:00:00  \_ nginx: master process nginx -g daemon off;
101    13101  13049  0 12:00 ?  00:00:00      \_ nginx: worker process
101    13102  13049  0 12:00 ?  00:00:00      \_ nginx: worker process
```

Observe:

- The NGINX master process is a **child of the shim**, not of `dockerd` or `containerd`.
- The shim's own parent is PID 1 (the init system of the host).
- The shim was started with `-namespace moby`: the containerd namespace used by Docker.
- **runc does not appear**: it exited right after starting the container.

### 5.5 Look at the container from containerd's point of view

containerd comes with a low-level debugging tool called `ctr`:

```bash
sudo ctr --namespace moby containers list
```

The output lists the containers that Docker asked containerd to create, identified by their full container IDs. Compare them with `docker ps --no-trunc`.

> `ctr` is a debugging tool. Never use it to modify containers managed by Docker: always go through the `docker` command.

### 5.6 Look at the namespaces

Get the host PID of the container's main process:

```bash
PID=$(docker inspect --format '{{.State.Pid}}' arch_demo)
```

List the namespaces of that process:

```bash
sudo lsns -p $PID
```

You will see the `pid`, `net`, `mnt`, `uts`, `ipc`, and `cgroup` namespaces created by runc for this container. Run the same command on a regular process of the host (for example `sudo lsns -p 1`) and compare the namespace IDs: they are different, because the container lives in its own namespaces.

### 5.7 Clean up

```bash
docker rm -f arch_demo
```

---

## 6. Key Takeaways

- Docker uses a **client-server architecture**: the `docker` CLI sends REST API requests to the `dockerd` daemon, through `/var/run/docker.sock` locally, or through SSH/TCP remotely.
- The **daemon**, not the client, pulls images and creates containers, on the Docker Host.
- Access to the Docker socket is equivalent to **root access** on the host.
- `dockerd` delegates container work to **containerd**, which starts a **shim** per container, which uses **runc** to create the container.
- **runc** creates **namespaces** (what the container sees) and **cgroups** (what it can use), starts the process, and exits.
- The **shim** stays as the container's parent process, which allows containerd and dockerd to restart without killing containers.
- The **OCI** standards make images and runtimes interoperable between Docker, Podman, Kubernetes, and other tools.

---

<p align="right">
  <a href="../03-setting-up-docker/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
