# Docker Lab Environment Setup

## 1. Why Use a Cloud VM for Learning?

A Cloud Virtual Machine (VM) provides a remote Linux environment where we can practice Docker and other DevOps tools.

**Why use a Cloud VM?**

- **Real-World Experience:** Practice in an environment similar to what is used in real companies and production infrastructure.
- **Easy Setup and Cleanup:** Create, configure, stop, and delete virtual machines when needed.
- **Remote Access:** Learn how to connect to and manage servers remotely using SSH or cloud management tools.
- **Tool Integration:** Understand how different tools work together, such as Linux, Docker, Git, networking, and cloud services.
- **Linux Experience:** Become more comfortable working with Linux servers through the command line.
- **Career Preparation:** Gain practical cloud experience that can be useful in technical interviews and on your resume.
- **Cost:** Some cloud providers offer free plans or credits that allow beginners to experiment with cloud services.

The goal is not just to learn Docker commands, but also to become comfortable working with a real remote server.

## 2. Alternatives If You Cannot Create an AWS Account

If you cannot create an AWS account or do not want to use a cloud VM, you can practice Docker locally.

### Option 1: Docker Desktop

Docker Desktop provides a graphical interface and tools for building and managing containers.

It is available for:

- Windows
- macOS
- Linux

Download: [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Option 2: Oracle VirtualBox

VirtualBox is virtualization software that allows you to create and run virtual machines on your computer.

You can install Ubuntu Linux inside a VM and then install Docker Engine.

Available for Windows, macOS, and Linux.

Download: [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)

### Option 3: VMware Workstation

VMware Workstation is another virtualization solution that allows you to create and manage virtual machines.

Available for Windows and Linux.

Download: [VMware Workstation](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

You can also use any other virtualization software you prefer.

## 3. Creating an AWS Account

AWS (Amazon Web Services) is a Cloud Computing platform that provides services such as virtual machines, storage, databases, networking, and more.

You can create an AWS account here:

[Create an AWS Account](https://aws.amazon.com/)

### AWS Free Plan

AWS offers a Free account plan for eligible new customers.

Under the current offer:

- You receive $100 in credits when creating an account.
- You can earn up to another $100 in credits by completing eligible activities.
- The Free plan can be used for up to six months or until the credits are exhausted, whichever comes first.
- You won't be charged while using the Free plan, unless you upgrade to a Paid plan.

**Important:** AWS may request payment information during registration. Always check the current Free plan conditions, service eligibility, and billing settings before creating resources.

For the account creation walkthrough, refer to the course:

[FreeCodeCamp Docker Course](https://youtu.be/rjjES5IsPdg?si=4Mh1qeDVzgYucRaW)

**Video timestamps:**

- 1:17:40 – 1:28:35: AWS account creation and basic configuration.

## 4. Launching an AWS EC2 Instance (Ubuntu Linux)

### What is Amazon EC2?

**Amazon EC2 (Elastic Compute Cloud)** is an AWS service that allows us to create and manage virtual machines in the cloud.

An EC2 Instance is essentially a virtual machine running on AWS infrastructure.

For this course, our EC2 instance will act as our **Docker Host**.

### Steps to Create an EC2 Instance

1. Open the AWS Management Console.
2. Navigate to the EC2 service.
3. Choose **Launch Instance**.
4. Give your instance a name.
5. Select Ubuntu Server as the operating system (Amazon Machine Image).
6. Choose an instance type with sufficient resources.
7. Create or select a Key Pair for SSH access.
8. Configure the network settings and Security Group.
9. Configure the storage.
10. Launch the instance.

### Understanding the Security Group

A **Security Group** acts as a virtual firewall for an EC2 instance.

It controls which network connections are allowed to reach the instance (inbound traffic) and which connections can leave it (outbound traffic).

For a basic Docker lab, you should not allow all inbound traffic.

A safer configuration is:

| Type  | Port | Source    | Purpose                                      |
| ----- | ---: | --------- | -------------------------------------------- |
| SSH   |   22 | My IP     | Connect to the server using SSH              |
| HTTP  |   80 | 0.0.0.0/0 | Access a web application, when needed        |
| HTTPS |  443 | 0.0.0.0/0 | Access a secure web application, when needed |

Only open ports when your application or exercise requires them.

If you use AWS Systems Manager (SSM) and configure it correctly, you can connect without opening inbound SSH access.

**Security reminder:** Never expose every port to the internet. Restrict access to the minimum required ports and trusted sources.

For the complete instance creation and initialization walkthrough, see:

[FreeCodeCamp Docker Course](https://youtu.be/rjjES5IsPdg?si=4Mh1qeDVzgYucRaW)

**Video timestamps:**

- 1:31:00 – 1:55:30: EC2 instance creation, initialization, and connection using AWS SSM.

### 4.1 Connecting to an Ubuntu EC2 Instance Using SSH (Linux and macOS)

When creating your EC2 instance, you may download a private key file with the `.pem` extension.

This file is used to authenticate your SSH connection to the instance.

**Step 1: Set the correct permissions on your private key**

```bash
sudo chmod 400 /path/to/your-key.pem
```

This ensures that the private key can only be read by its owner.

**Step 2: Connect to your EC2 instance**

```bash
ssh -i /path/to/your-key.pem ubuntu@PUBLIC_IP
```

Replace:

- `/path/to/your-key.pem` with the actual path to your private key.
- `PUBLIC_IP` with your EC2 instance's public IPv4 address.

**What does this command mean?**

- `ssh`: Starts a Secure Shell connection.
- `-i`: Specifies the private key used for authentication.
- `ubuntu`: The default username for many Ubuntu EC2 images.
- `PUBLIC_IP`: The public IP address of your EC2 instance.

Once connected, you are working directly on your remote Ubuntu server through the terminal.

## 5. Installing Docker on Ubuntu

Docker Engine must be installed on the EC2 instance before we can create and run containers.

Follow the official installation instructions:

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

The recommended installation method uses Docker's official APT repository.

### 5.1 Verify the Docker Installation

After installation, run:

```bash
sudo docker run hello-world
```

**What does this command do?**

- `sudo`: Executes the command with administrative privileges.
- `docker run`: Creates and starts a container.
- `hello-world`: Specifies the Docker image to use.

If the image is not available locally, Docker downloads it from a registry (usually Docker Hub).

Docker then creates a container from the image, runs it, displays a confirmation message, and exits.

If you see the message:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Your Docker installation is working!

## 6. Understanding the `docker version` Command

To display the installed Docker component versions, run:

```bash
docker version
```

This command displays information about the Docker Client and Docker Server.

### 6.1 Understanding the Output

**Example output:**

```text
Client: Docker Engine - Community
 Version:           29.10.1
 API version:       1.57
 Go version:        go1.27.4
 Git commit:        c48360f
 Built:             Tue Nov 24 19:44:17 2026
 OS/Arch:           linux/amd64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          29.10.1
  API version:      1.57 (minimum version 1.40)
  Go version:       go1.27.4
  Git commit:       54cd494
  Built:            Tue Nov 24 19:44:40 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.4.2
 runc:
  Version:          1.5.3
 docker-init:
  Version:          0.19.0
```

### 6.2 Understanding the Important Fields

**Client:**

The Client section describes the Docker CLI installed on your machine.

- **Version:** The installed Docker CLI version.
- **API Version:** The Docker API version supported by the client.
- **Go Version:** The version of Go used to build the Docker component.
- **OS/Arch:** The operating system and CPU architecture of the client.
- **Context:** Identifies which Docker endpoint the client is currently configured to communicate with.

**Server:**

The Server section describes the Docker Engine running on the Docker Host.

- **Engine Version:** The installed Docker Engine version.
- **API Version:** The API version supported by the server.
- **Minimum API Version:** The oldest API version the server accepts.
- **containerd:** The version of containerd used by Docker Engine.
- **runc:** The version of the low-level container runtime.
- **docker-init:** The version of Docker's initialization process helper.

**Important distinction:**

The Client is responsible for sending commands, while the Server (Docker Engine) processes those requests and manages Docker resources.

They can run on different machines.

## 7. Understanding the `docker info` Command

The `docker info` command provides detailed information about the Docker installation and the environment in which Docker Engine is running.

Run:

```bash
docker info
```

Unlike `docker version`, which focuses on software versions, `docker info` gives us an overview of the Docker environment.

### 7.1 Understanding the Important Fields

Here are the most useful fields from the output.

**Client Information**

```text
Client:
 Context: default
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx
  compose: Docker Compose
```

- **Context:** The Docker endpoint currently selected.
- **Debug Mode:** Indicates whether additional debugging information is enabled.
- **Plugins:** Lists installed Docker CLI plugins.

Two important plugins:

- **Buildx:** Provides advanced Docker image-building capabilities.
- **Compose:** Allows us to define and manage multi-container applications using a YAML configuration file.

**Server Information**

```text
Server:
 Containers: 1
 Running: 0
 Paused: 0
 Stopped: 1
 Images: 1
```

These fields provide a quick overview of the Docker resources available on the host.

- **Containers:** Total number of containers.
- **Running:** Number of containers currently running.
- **Paused:** Number of paused containers.
- **Stopped:** Number of stopped containers.
- **Images:** Number of Docker images stored locally.

In this example, there is one container, but it is stopped. There is also one Docker image.

**Storage Driver**

```text
Storage Driver: overlayfs
```

The Storage Driver manages how Docker stores and handles image layers and container filesystems.

In this example, Docker uses `overlayfs`, which allows containers to share read-only image layers while maintaining their own writable layers.

**Logging Driver**

```text
Logging Driver: json-file
```

The Logging Driver determines how Docker collects and stores container logs.

The `json-file` driver stores container logs in JSON-formatted files on the host.

**Cgroup Driver and Version**

```text
Cgroup Driver: systemd
Cgroup Version: 2
```

Control Groups (cgroups) are Linux kernel features used to manage and monitor resource consumption.

They allow Docker to control resources such as:

- CPU usage.
- Memory consumption.
- Other system resources.

In this example:

- `systemd` manages the cgroup hierarchy.
- Version `2` means the host uses the unified cgroup hierarchy.

**Network Plugins**

```text
Plugins:
 Network: bridge host ipvlan macvlan null overlay
```

These are Docker network drivers used to configure communication between containers and external networks.

Some examples:

- **bridge:** Allows containers to communicate through a virtual network bridge.
- **host:** Allows a container to share the host's network namespace.
- **overlay:** Connects containers across multiple Docker hosts.
- **macvlan:** Assigns containers their own MAC addresses.
- **ipvlan:** Provides network connectivity using the host's network interface.
- **null (none):** Disables normal container networking.

**Runtimes**

```text
Runtimes: io.containerd.runc.v2 runc
Default Runtime: runc
```

This section displays the container runtimes available to Docker.

- `runc` is a low-level runtime used to create and start containers.
- `io.containerd.runc.v2` is a containerd runtime integration using runc.

**Operating System and Hardware Information**

```text
Kernel Version: 7.0.0-1018-aws
Operating System: Ubuntu 24.04.5 LTS
OSType: linux
Architecture: x86_64
CPUs: 2
Total Memory: 1.861GiB
```

This information describes the Docker Host:

- **Kernel Version:** The Linux kernel version.
- **Operating System:** The installed Linux distribution.
- **OSType:** The operating system type.
- **Architecture:** The CPU architecture.
- **CPUs:** The number of CPUs available to Docker.
- **Total Memory:** The memory available to the Docker Host.

**Docker Root Directory**

```text
Docker Root Dir: /var/lib/docker
```

This is the directory where Docker stores its local data, including images, container-related data, and other Docker resources.

We will explore this directory in the next section.

**Note:** The values shown above are examples. Your output may differ depending on your Docker version, Linux distribution, hardware, and configuration.

## 8. Understanding the Docker Root Directory

By default, Docker Engine stores its data in:

```bash
/var/lib/docker
```

This directory is commonly called the **Docker Root Directory** or **Docker Data Directory**.

It contains data used by Docker to manage images, containers, volumes, and other resources.

**Important:** Avoid manually modifying or deleting files inside this directory. Docker manages these files, and changing them directly can damage your Docker environment or cause data loss.

### 8.1 Inspecting the Docker Root Directory

You can inspect its contents using:

```bash
sudo ls -l /var/lib/docker
```

**Breaking down the command:**

- `sudo`: Runs the command with administrative privileges.
- `ls`: Lists files and directories.
- `-l`: Displays detailed information, including permissions, ownership, size, and modification date.
- `/var/lib/docker`: Specifies the directory to inspect.

### 8.2 Understanding the Directory Structure

Example output:

```text
total 44
drwx--x--x 4 root root 4096 Nov 28 18:05 buildkit
drwx--x--- 3 root root 4096 Nov 28 18:05 containers
-rw------- 1 root root   36 Nov 28 18:05 engine-id
drwx------ 2 root root 4096 Nov 28 18:05 image
drwxr-x--- 3 root root 4096 Nov 28 18:05 network
drwx------ 4 root root 4096 Nov 28 18:05 plugins
drwx--x--- 3 root root 4096 Nov 28 18:05 rootfs
drwx------ 2 root root 4096 Nov 28 18:05 runtimes
drwx------ 2 root root 4096 Nov 28 18:05 swarm
drwx------ 2 root root 4096 Nov 28 18:05 tmp
drwx-----x 2 root root 4096 Nov 28 18:05 volumes
```

Here is what some of these directories are used for:

| Directory    | Purpose                                                                        |
| ------------ | ------------------------------------------------------------------------------ |
| `buildkit`   | Stores data related to Docker image building.                                  |
| `containers` | Stores container metadata and configuration.                                   |
| `image`      | Stores image-related metadata.                                                 |
| `network`    | Stores Docker network configuration and metadata.                              |
| `plugins`    | Stores Docker plugin data.                                                     |
| `rootfs`     | Contains root filesystem-related data, depending on the storage configuration. |
| `runtimes`   | Stores runtime-related information.                                            |
| `swarm`      | Stores Docker Swarm cluster-related data.                                      |
| `tmp`        | Stores temporary Docker files.                                                 |
| `volumes`    | Stores data associated with Docker-managed volumes.                            |

The exact directory structure may vary depending on your Docker version and storage configuration.

**Important:** On newer Docker installations using the containerd image store, some image and snapshot data may be stored under `/var/lib/containerd` instead of the traditional Docker data directory.

---

<p align="right">
  <a href="../04-docker-basic-commands/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
