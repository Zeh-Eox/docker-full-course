# Physical Servers vs. Virtual Machines vs. Containers

## 1. Compute Device Components

A compute device (computer, server, laptop, etc.) is made up of several hardware components that work together to run applications and process data.

- **CPU (Central Processing Unit):** The brain of the computer. It executes instructions and performs calculations required by applications and the operating system.

- **RAM (Random Access Memory):** Temporary memory used to store data and programs while they are running. It is fast but loses its contents when the device is powered off.

- **HDD & SSD (Hard Disk Drive & Solid-State Drive):** Used for permanent data storage, including the operating system, applications, and files. SSDs are generally faster than HDDs.

- **Network Interface Card (NIC):** Connects the computer to a network and allows it to communicate with other devices. Connections can be wired (Ethernet) or wireless (Wi-Fi).

- **GPU (Graphics Processing Unit):** Handles graphics processing and can accelerate tasks such as gaming, video rendering, and machine learning. It can be integrated into the CPU or installed as a separate graphics card.

These are common components found in computing devices.

## 2. What Is a Server?

A server is a computer designed to provide services, resources, or data to other computers (called clients) over a network.

A server typically has:

- One or more CPUs to process instructions.
- RAM to run applications and handle data.
- One or more storage drives (HDDs or SSDs) to store the operating system, applications, and data.
- One or more Network Interfaces to communicate with other devices.
- Optionally, one or more GPUs for graphics processing or other intensive computing tasks.
- An Operating System (Linux, Windows Server, etc.) to manage hardware and software resources.

We can install and run one or more applications on a server.

Here is an illustration of a server:

![Server Illustration](assets/server.png "Server")

### 2.1 Scaling Servers

As the number of users increases, a server may struggle to handle all incoming requests. Its performance may decrease, and users may experience slower response times.

To solve this problem, we can increase the server's capacity or add more servers. This is called **scaling**.

There are two main types of scaling:

- **Vertical Scaling (Scale Up):** Increase the resources of an existing server, such as adding more RAM or CPU power.
- **Horizontal Scaling (Scale Out):** Add more servers to distribute the workload between them.

### 2.2 Resource Optimization and Running Multiple Applications on One Server

To make better use of hardware resources, we can run multiple applications on the same physical server.

However, each application may require different:

- Programming language runtimes.
- Software versions.
- Libraries and dependencies.
- Database systems.
- Environment configurations.

For example, one application might require Python 3.10, while another requires Python 3.12.

**Problems with running multiple applications directly on one server:**

- **Resource Contention:** Applications compete for CPU, RAM, and storage resources, which can affect performance.
- **Dependency Conflicts:** Different applications may require incompatible versions of the same software or libraries.
- **Lack of Isolation:** A problem in one application may affect other applications running on the same server. This can also introduce security risks.
- **Difficult Scaling:** Managing and scaling individual applications becomes more complicated.
- **Deployment and Maintenance Problems:** Updating or configuring one application can unintentionally affect others.
- **Lack of Portability:** Applications may behave differently when moved to another machine because of differences in software and configurations.

These problems led to the development and widespread adoption of **Virtualization**.

## 3. Introduction to Virtualization

Virtualization is a technology that allows us to create multiple virtual computing environments using the resources of a single physical machine.

Instead of using one physical server for one operating system and its applications, we can divide its resources among multiple Virtual Machines (VMs).

Virtualization provides:

- **Isolation:** Each virtual machine operates independently.
- **Flexibility:** Different operating systems can run on the same physical server.
- **Portability:** Virtual machines can be moved between compatible physical servers.
- **Scalability:** Multiple virtual machines can be created to use available hardware resources more efficiently.

Here is an illustration of how virtualization works:

![Virtualization Illustration](assets/virtualization.png "Virtualization")

### 3.1 How Virtualization Works

A software layer called a **Hypervisor** manages the physical server's resources and distributes them among virtual machines.

This allows us to run:

- Multiple virtual machines.
- Different operating systems.
- Different applications on each virtual machine.

**Important characteristics of Virtual Machines:**

- Each VM has its own operating system.
- VMs are isolated from one another.
- We can create snapshots of VMs to save their state and restore them later.
- VM snapshots and backups can require significant storage space because they may include an entire virtual disk and other VM state.
- A VM is generally represented by a collection of files, such as virtual disks and configuration files.

### 3.2 Virtual Machine Resources

The Hypervisor allocates virtual resources to each virtual machine.

Each VM receives its own virtual hardware:

- **vCPU (Virtual CPU):** Virtual processing resources.
- **vRAM (Virtual RAM):** Allocated memory.
- **vDisk (Virtual Disk):** Virtual storage space.
- **vNIC (Virtual Network Interface Card):** Virtual network connection.

These resources are backed by the physical server's actual hardware.

### 3.3 Popular Hypervisors

A Hypervisor is software that creates and manages virtual machines.

Popular examples include:

- VMware vSphere.
- Xen.
- Microsoft Hyper-V.
- Linux KVM.
- Oracle VM VirtualBox.
- VMware Workstation.

### 3.4 Problems with Virtual Machines

Although VMs solve many problems associated with running multiple applications directly on physical servers, they also have some limitations.

- **Heavyweight:** Each VM requires its own operating system, making it relatively large.
- **Slower Startup:** Starting a VM takes longer than starting a typical container.
- **Resource Overhead:** Every VM consumes resources to run its own operating system.
- **Resource Consumption:** Running many VMs requires considerable CPU, RAM, and storage.
- **Image Management:** VM images can be large and more difficult to distribute and manage.
- **Portability Challenges:** Moving VMs between different hypervisors or environments may require additional work.
- **Scaling Complexity:** Creating and managing many VMs can become expensive and complicated.

These limitations encouraged the development of a lighter approach: **Containerization**.

## 4. From Virtualization to Containers

### 4.1 Understanding Linux Processes

Before understanding containers, we need to understand what a process is.

A **process** is a running instance of a program.

For example, when you execute a program such as Nginx, Bash, or Python, the Linux kernel:

1. Loads the program and its required code into memory.
2. Creates a process and assigns it a unique Process ID (PID).
3. Allocates the necessary resources.
4. Schedules the process to execute using the CPU.

Each process has its own virtual memory space and execution context, while sharing the underlying operating system kernel with other processes.

The Linux kernel is responsible for managing processes, memory, CPU scheduling, and other system resources.

### 4.2 What Is a Container?

A **container** is an isolated environment for running an application.

Technically, a container is a group of processes running on a shared operating system kernel, with isolation provided by Linux kernel features.

A container packages an application with the files and dependencies it needs, such as:

- Application code.
- Libraries.
- Runtime.
- Environment variables.
- Configuration files.

Unlike a virtual machine, a container does not need to run a separate operating system kernel.

Here is an illustration of a container:

![Container Illustration](assets/container.png "Container")

### 4.3 Container Features

Containers offer several advantages:

- **Lightweight:** They do not need a separate operating system for each application.
- **Isolation:** Applications run in isolated environments.
- **Fast Startup:** Containers can usually be created and started much faster than virtual machines.
- **Repeatability:** The same container image can be used to reproduce an application environment.
- **Portability:** Container images can run on different compatible environments.
- **Scalability:** Multiple containers can be created to handle increasing workloads.
- **Resource Efficiency:** Containers share the host operating system kernel instead of running separate kernels.

### 4.4 Understanding Containerization

Containerization is the process of packaging an application and its dependencies into a container image so that it can run consistently in different environments.

To build and run containers, we need a **Container Engine or Container Runtime**.

The basic idea:

- The host operating system provides the kernel.
- Containers share the host's operating system kernel.
- Each container runs its own isolated processes.
- A container engine manages the creation and execution of containers.

**Docker** is one of the most popular platforms for building, distributing, and running containers.

Docker Engine is available as open-source software. Docker also offers commercial products and services.

Here is an illustration of how Containerization works:

![Containerization Illustration](assets/containerization.png "Containerization")

### 4.5 Docker Containers: From a Dockerfile to an Application

Docker allows us to describe an application's environment using a file called a **Dockerfile**.

The Dockerfile contains instructions used to build a Docker image.

The image is then used to create and run containers.

The process is:

1. **Dockerfile:** Describes how to build the application environment.
2. **Docker Image:** A packaged, read-only template containing the application and its dependencies.
3. **Docker Container:** A running instance of a Docker image.

This makes it possible to run the same application consistently across different environments.

![From Dockerfile to Docker Container](assets/from-dockerfile-to-docker-container.png "Dockerfile to Container")

## 5. Virtual Machines (VMs) vs. Containers

Both virtual machines and containers provide isolation, but they use different approaches.

![VMs vs Containers Illustration](assets/VMs-vs-Containers.png "VMs vs Containers")

| Virtual Machines (VMs)                                  | Containers                              |
| ------------------------------------------------------- | --------------------------------------- |
| Each VM has its own operating system.                   | Containers share the host OS kernel.    |
| Relatively heavyweight.                                 | Lightweight.                            |
| Generally slower to start.                              | Generally faster to start.              |
| Consume more resources because each VM runs its own OS. | Use resources more efficiently.         |
| VM images can be large.                                 | Container images are generally smaller. |
| Scaling can be resource-intensive.                      | Containers are easier to scale.         |
| Require a Hypervisor.                                   | Require a container engine or runtime.  |
| Provide hardware-level virtualization and OS isolation. | Provide process-level isolation.        |
| Can run different operating systems on one host.        | Must use a compatible host kernel.      |

**Important:** Containers are not a complete replacement for virtual machines. Both technologies can work together. For example, Docker containers can run inside a Linux virtual machine.

## 6. Popular Container Engines and Runtimes

Several technologies are available for creating and running containers.

- **Docker:** A popular platform for building, managing, and running containers.
- **LXC (Linux Containers):** A Linux containerization technology that provides system-level containers.
- **containerd:** A container runtime responsible for managing the container lifecycle, including image management and container execution. It is widely used in Kubernetes environments.
- **CRI-O:** A lightweight container runtime designed specifically for Kubernetes.

**Note:** Docker Engine, containerd, and CRI-O are not exactly the same type of technology. They operate at different levels of the container ecosystem.

---

<p align="right">
  <a href="../02-docker-architecture/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
