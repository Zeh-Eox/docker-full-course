# Docker Basic Commands

> **Learning advice:** Practice each command while reading this chapter. Hands-on repetition is one of the best ways to understand Docker.
>
> It is also useful to browse [Docker Hub](https://hub.docker.com) to learn more about the images you use, including their available tags, supported architectures, and documentation.
>
> **Prerequisites:** A basic understanding of Linux is strongly recommended. You should be comfortable with the terminal, files and directories, processes, and command-line options.
>
> **Naming convention:** Throughout this chapter, we use a container named `my_container` created from the `nginx:latest` image, so that every example can be run as written.

---

## 1. Getting Help: `docker --help`

```bash
docker --help
```

Displays Docker's general help page, including the available commands and a short description of each one.

You can also request help for a specific command:

```bash
docker pull --help
docker run --help
```

**Tip:** Make a habit of using `--help`. Docker has many options, and you do not need to memorize all of them.

## 2. Downloading Images: `docker pull`

```bash
docker pull [OPTIONS] IMAGE[:TAG|@DIGEST]
```

Downloads an image from a container registry. Docker Hub is the default registry when no registry is specified.

A **tag** identifies a particular version or variant of an image. If you omit the tag, Docker uses `latest` by default. Keep in mind that `latest` does not necessarily mean the newest stable release; it is simply a tag chosen by the image publisher.

```bash
docker pull ubuntu                 # Downloads the ubuntu:latest image
docker pull ubuntu:24.04           # Downloads the Ubuntu 24.04 image
docker pull --all-tags ubuntu      # Downloads all available tagged versions of the Ubuntu image
```

> **Warning:** `--all-tags` downloads every tag of the repository. For an image like Ubuntu, this means dozens of images and several gigabytes. Avoid it unless you really need it.

You can also pull an image by its digest when you need to refer to a specific image manifest:

```bash
docker pull ubuntu@sha256:<digest>
```

A tag can be moved to point to a different image over time; a digest always identifies exactly the same image.

## 3. Listing Local Images: `docker images`

```bash
docker images [OPTIONS]
```

Lists the Docker images available locally on the Docker host.

```bash
docker images       # Lists local images
docker images -q    # Displays only image IDs
```

An image must be available locally before Docker can create a container from it. If it is not available, commands such as `docker run` can attempt to pull it from the configured registry.

## 4. Listing Containers: `docker ps`

```bash
docker ps [OPTIONS]
```

Lists containers on the Docker host. By default, it displays **only running containers**.

```bash
docker ps       # Lists running containers
docker ps -a    # Lists all containers, including stopped ones
```

The output typically includes the container ID, image, command, creation time, status, published ports, and container name.

Remember the distinction:

- An **image** is the packaged template used to create containers.
- A **container** is a created instance of an image.

A container can exist without currently running.

## 5. Creating a Container: `docker create`

```bash
docker create [OPTIONS] IMAGE [COMMAND] [ARGS...]
```

Creates a container but does **not** start it. The new container is initially in the `Created` state.

```bash
docker create --name my_container nginx:latest
```

This creates a container named `my_container` from the `nginx:latest` image.

If the image is not available locally, Docker pulls it from the registry before creating the container.

The order of the arguments matters: options come before the image name, while an optional command and its arguments come after the image.

## 6. Starting a Container: `docker start`

```bash
docker start [OPTIONS] CONTAINER [CONTAINER...]
```

Starts one or more containers that have already been created.

```bash
docker start my_container         # Starts a container by name
docker start 3e00b7288853         # Starts a container by ID (example ID)
docker start container1 container2
```

You can obtain a container's name or ID with:

```bash
docker ps -a
```

You do not need to type the full ID: the first few characters are enough, as long as they are unique.

`docker start` does not create a new container. It starts an existing one.

## 7. Stopping a Container: `docker stop`

```bash
docker stop [OPTIONS] CONTAINER [CONTAINER...]
```

Stops one or more running containers gracefully.

Docker sends the container's configured stop signal to its main process and waits for a grace period (10 seconds by default). If the process does not stop before the timeout expires, Docker sends `SIGKILL`.

The stop signal is usually `SIGTERM`, but an image can configure a different one. For example, the NGINX image uses `SIGQUIT`, which asks NGINX to finish serving current requests before exiting. You will see this value in Section 15 with `docker inspect`.

```bash
docker stop my_container
docker stop -t 30 my_container       # Waits up to 30 seconds before sending SIGKILL
docker stop 3e00b7288853             # Stops a container by ID
docker stop container1 container2    # Stops multiple containers
```

The `-t` (or `--time`) option specifies the number of seconds Docker should wait before forcefully terminating the container.

## 8. Removing Containers: `docker rm`

```bash
docker rm [OPTIONS] CONTAINER [CONTAINER...]
```

Removes one or more containers. By default, a running container cannot be removed.

```bash
docker rm my_container
docker rm container1 container2 container3
docker rm -f my_container    # Force-removes a container, including a running one
```

`docker rm -f` on a running container sends `SIGKILL` immediately: the application gets **no grace period** to shut down cleanly. Use `docker stop` before `docker rm` when you want to stop a running container gracefully and then remove it.

**Important:** Removing a container does not automatically remove the image from which it was created. Also, data stored only in the container's writable layer is lost when the container is removed. Use volumes (we'll see them later) or bind mounts when data must persist beyond a container's lifecycle.

## 9. Removing Images: `docker rmi`

```bash
docker rmi [OPTIONS] IMAGE [IMAGE...]
```

Removes one or more images from the local Docker host.

```bash
docker rmi my-image
docker rmi image1 image2 image3
docker rmi -f my-image
```

Docker normally prevents you from removing an image that is referenced by existing containers. The `-f` option forces the removal or untagging operation, but it does **not** mean that dependent containers are automatically deleted.

Even with `-f`, Docker refuses to remove an image used by a **running** container. Stop and remove the container first.

You can identify local images with:

```bash
docker images
```

## 10. Reading Container Logs: `docker logs`

```bash
docker logs [OPTIONS] CONTAINER
```

Displays the logs collected from a container's main process (`stdout` and `stderr`, depending on the logging configuration).

This is useful for troubleshooting, debugging, and checking what an application is doing.

```bash
docker logs my_container       # Displays the container's existing logs
docker logs -f my_container    # Follows the logs as new messages are produced
```

The `-f` (or `--follow`) option keeps the command running and displays new log messages as they arrive. Press `Ctrl+C` to stop following the logs; this does not stop the container.

You can also limit the output:

```bash
docker logs --tail 100 my_container
```

This displays only the last 100 log lines.

## 11. Cleaning Up Unused Images: `docker image prune`

```bash
docker image prune [OPTIONS]
```

Removes unused images to help free disk space.

By default, this command removes **dangling images**: images that are not tagged and are not referenced by a container.

```bash
docker image prune
```

To remove all images that are not used by any existing container, including tagged images, use:

```bash
docker image prune -a
```

Be careful with cleanup commands. An image removed by pruning may need to be downloaded again before it can be used.

---

## 12. Running Commands Inside a Container: `docker exec`

```bash
docker exec [OPTIONS] CONTAINER COMMAND [ARGS...]
```

Runs a command inside an **already running container**. You can use it to inspect files, run utilities, or interact with processes in the container.

To try the examples in this section, make sure `my_container` is running:

```bash
docker start my_container
```

For example:

```bash
docker exec my_container ls /usr/share/nginx/html
```

This runs `ls /usr/share/nginx/html` inside the running container named `my_container`. This directory contains the default web pages served by NGINX, so you should see files such as `index.html`.

> **Note:** `docker exec` only works on a running container. On a stopped container, Docker returns an error.

### 12.1 Understanding `-i` and `-t`

Two options are especially useful when working with interactive commands:

- `-i` (`--interactive`) keeps the command's standard input (`stdin`) open.
- `-t` (`--tty`) allocates a pseudo-terminal (TTY).

They serve different purposes:

**Use `-i` when the command needs to receive input through standard input.**

**Use `-t` when you want terminal behavior**, such as a terminal-like interface, prompts, and interactive display.

For example, `-t` alone does not make a command receive input from your keyboard. Similarly, `-i` alone does not allocate a terminal.

### 12.2 Opening an interactive shell

You can combine both options with `-it`:

```bash
docker exec -it my_container /bin/sh
```

This opens an interactive shell inside the running container. Type `exit` to leave it; the container keeps running, because the shell was an additional process, not the container's main process.

If Bash is installed in the image, you can use:

```bash
docker exec -it my_container /bin/bash
```

The shell available depends on the image. Minimal images often include `/bin/sh` but not Bash.

To inspect the shells listed in the container:

```bash
docker exec my_container cat /etc/shells
```

The `/etc/shells` file may not exist in every image, and its contents do not guarantee that every listed shell is installed.

### 12.3 Examples

```bash
docker exec my_container ls /usr/share/nginx/html
docker exec -i my_container sh -c 'read value; echo "You entered: $value"'
docker exec -it my_container /bin/sh
```

In the second example, `-i` keeps standard input open so the `read` command can receive input: type a word and press `Enter`. In the third example, `-it` provides an interactive terminal session.

> **Practice task:** Use `my_container` to compare the behavior of `docker exec`, `docker exec -i`, `docker exec -t`, and `docker exec -it`. Try commands that do and do not require input (for example `/bin/sh` and the `read` example above). Observe what changes.

---

## 13. Creating and Starting a Container: `docker run`

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARGS...]
```

Creates a container from an image and starts it in one command. In other words, `docker run` is roughly `docker create` + `docker start`.

If the image is not available locally, Docker attempts to pull it first. Conceptually, the process is:

1. Find the image locally.
2. Pull it from the configured registry if it is missing.
3. Create a container from the image.
4. Start the container.

### 13.1 Basic examples

```bash
docker run nginx
```

Creates and starts a container from `nginx:latest`. The container is **attached** to your terminal: you see NGINX's logs and you cannot type other commands. Press `Ctrl+C` to get your terminal back. Unlike `Ctrl+C` with `docker logs -f`, this **stops the container**, because the signal is forwarded to its main process.

```bash
docker run -d nginx
```

Runs NGINX in **detached** mode, in the background. The `-d` (or `--detach`) option prints the container ID and gives your terminal back immediately.

```bash
docker run -it ubuntu:24.04 /bin/bash
```

Starts Ubuntu and opens an interactive Bash shell.

### 13.2 Why did my container stop immediately?

Try this command:

```bash
docker run --name ubuntu-container ubuntu:24.04
```

It returns immediately, and `docker ps` does not show the container. `docker ps -a` shows it with an `Exited (0)` status.

The command did not fail. Here is what happened:

1. The default command of the Ubuntu image is `/bin/bash`.
2. We did not use `-it`, so Bash had no terminal and no input to read.
3. Bash had nothing to do, so it exited normally.
4. When the main process of a container exits, the container stops.

**Key rule:** a container runs only as long as its main process runs. NGINX keeps running because it is a server waiting for requests; Bash without a terminal ends immediately.

### 13.3 Publishing a port with `-p`

By default, a container's ports are not reachable from the host. To make NGINX accessible, publish its port with `-p HOST_PORT:CONTAINER_PORT`:

```bash
docker run -d --name web -p 8080:80 nginx
```

Then open `http://localhost:8080` in your browser, or run:

```bash
curl http://localhost:8080
```

You should see the NGINX welcome page. Requests sent to port `8080` on the host are forwarded to port `80` inside the container.

Clean up when you are done:

```bash
docker rm -f web
```

### 13.4 Automatically removing a container with `--rm`

```bash
docker run --rm ubuntu:latest echo "This container will be removed"
```

This command:

1. Creates a container from `ubuntu:latest` (pulling the image first if necessary).
2. Runs the `echo` command.
3. Removes the container automatically after the command exits.

The `--rm` option is useful for short-lived containers, such as one-off tests or utility commands.

It is generally not appropriate when you need to keep the container around after it stops for inspection or later reuse.

You can also combine `--rm` with an interactive shell:

```bash
docker run -it --rm ubuntu:latest /bin/bash
```

This starts an Ubuntu container and opens an interactive Bash shell. When you exit the shell, the container stops and Docker automatically removes it.

Notice the difference with Section 12.2: here, Bash **is** the main process of the container, so exiting it stops the container.

**Important:** `--rm` removes the container, not the image. The downloaded image remains available locally.

---

## 14. How Docker Finds an Image

`docker run` and `docker pull` both work with images, but they do not behave in the same way.

**With `docker run` (and `docker create`):**

1. Docker checks the local image store.
2. If the image is available locally, Docker uses it, **without contacting the registry**.
3. If it is not available, Docker attempts to download it from the configured registry (Docker Hub by default).
4. If the image cannot be found in the registry, the operation fails.
5. If the download succeeds, Docker creates (and, for `docker run`, starts) a container from the image.

**With `docker pull`:**

1. Docker **always contacts the registry**, even if an image with the same tag exists locally.
2. If the local image is the same as the one in the registry, Docker reports `Image is up to date` and downloads nothing.
3. If the tag now points to a newer image, Docker downloads it.
4. If the image cannot be found in the registry, the operation fails.

This is why `docker pull` is the command to use when you want to refresh an image such as `nginx:latest`: `docker run` will happily reuse an old local copy.

The following diagram illustrates the workflow:

![Docker Workflow](assets/docker-workflow.png "Docker Workflow Visualisation")

---

## 15. A Container Is a Process: Let's Investigate

Now that you know `docker create`, `docker start`, and `docker exec`, let's look at what a container really is from the host's point of view.

You can follow along using the commands in the [Docker Commands YAML file](docker-commands.yaml).

> **Linux only:** this lab assumes Docker runs directly on a Linux host. With Docker Desktop on Windows or macOS, containers run inside a small virtual machine, so their processes are not visible from your host's `ps` command.

### 15.1 The `ps` command

The `ps` command is a Linux command, not a Docker command. It is nevertheless essential here, because containers rely on Linux process and isolation features.

```bash
ps [OPTIONS]
```

The `ps` command displays information about processes. It accepts two option styles: BSD style (without a dash, like `ps aux`) and UNIX style (with a dash, like `ps -ef`).

Common options include:

```bash
ps a       # Shows processes associated with terminals, including those of other users
ps -A      # Shows all processes
ps x       # Includes processes that are not attached to a terminal
ps u       # Uses a user-oriented output format
```

A commonly used combination is:

```bash
ps aux
```

This displays a detailed, user-oriented list of processes from all users, including processes without a controlling terminal.

> **Note:** `ps aux -A` is unnecessary. Use `ps aux` or `ps -ef` for a general process listing.

### 15.2 Create and inspect an NGINX container

If you already created `my_container` earlier in this chapter, remove it first so you can follow the lab from the beginning:

```bash
docker rm -f my_container
```

Now create the container:

```bash
docker create --name my_container nginx:latest
```

If the image is not already present locally, Docker downloads it first. The following is an example of the output from the lab environment:

```text
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
96b93a1524c5: Pull complete
9c2c223cd436: Pull complete
40748add9f4f: Pull complete
7863f34d5b18: Pull complete
cf84a1d9ec18: Pull complete
0e963785aec6: Pull complete
2930fe57ac18: Pull complete
49964ceee462: Download complete
93dea5ffef3a: Download complete
Digest: sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3
Status: Downloaded newer image for nginx:latest
3e00b728885302fcc04832c9014388799babcb352f43cdd372c83d98dcea3c5f
```

The long hexadecimal value at the end is the ID of the newly created container.

Now list the local images:

```bash
docker images
```

Example output:

```text
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   1e4c05b897a7       25.9kB         9.49kB    U
nginx:latest         6a3df739b631        243MB         66.8MB    U
```

The exact columns and values may differ depending on your Docker version and image store.

Next, list running containers:

```bash
docker ps
```

Example output:

```text
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

The list is empty because we created the container but have not started it yet.

To see stopped and newly created containers as well, run:

```bash
docker ps -a
```

Example output:

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS                    PORTS     NAMES
3e00b7288853   nginx:latest   "/docker-entrypoint.…"   5 minutes ago   Created                             my_container
33a630bf670c   hello-world    "/hello"                 42 hours ago    Exited (0) 42 hours ago             optimistic_jennings
```

Notice the `Created` status of `my_container`: the container exists, but its main process has not started.

Start it and check the running containers:

```bash
docker start my_container
docker ps
```

Example output:

```text
# docker start my_container
my_container

# docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS     NAMES
3e00b7288853   nginx:latest   "/docker-entrypoint.…"   9 minutes ago   Up 5 seconds   80/tcp    my_container
```

The `Up` status indicates that the container is running. The `80/tcp` entry indicates that the image declares or the container exposes port 80 internally; it does **not** mean that port 80 has been published on the host. Port publishing is configured with `-p`, as seen in Section 13.3.

### 15.3 Find the container's processes on the host

A container is not a virtual machine with its own separate kernel. It runs processes using the host's kernel, while Linux isolation mechanisms (such as namespaces and cgroups) provide separation and resource controls.

**First, a common mistake.** A container's Docker name is not the name of a Linux process. This command does not find the NGINX process:

```bash
ps aux | grep my_container
```

You will probably see only the `grep` command itself, because no process is called `my_container`.

**Now search for the real process name:**

```bash
ps aux | grep nginx
```

Example output (simplified; PIDs, users, and values will differ):

```text
root       13049  0.0  0.0  11404  7552 ?   Ss   12:00   0:00 nginx: master process nginx -g daemon off;
101        13101  0.0  0.0  11868  2868 ?   S    12:00   0:00 nginx: worker process
101        13102  0.0  0.0  11868  2868 ?   S    12:00   0:00 nginx: worker process
```

These are the processes of our container, visible directly in the host's process list, like any other process. This is the most direct proof that **a container is a process running on the host**.

**Docker can show you the same processes:**

```bash
docker top my_container
```

Example output:

```text
UID     PID     PPID    C   STIME   TTY   TIME       CMD
root    13049   13028   0   12:00   ?     00:00:00   nginx: master process nginx -g daemon off;
101     13101   13049   0   12:00   ?     00:00:00   nginx: worker process
101     13102   13049   0   12:00   ?     00:00:00   nginx: worker process
```

The PIDs are the same as in `ps aux`: `docker top` shows the container's processes with their **host** PIDs.

**And `docker inspect` gives the PID of the main process:**

```bash
docker inspect --format '{{.State.Pid}}' my_container
```

Example output:

```text
13049
```

Same process, seen from three different places.

### 15.4 The same process, seen from inside

Now look at the processes from inside the container. Note that the `nginx:latest` image does **not** include the `ps` command (the `procps` package is not installed), so running `ps` inside it fails with `ps: not found`.

We can still list processes by reading `/proc`, the virtual filesystem that the kernel uses to expose process information. Each numeric directory is a process ID:

```bash
docker exec my_container ls /proc
```

Among the output, you should see a small number of numeric directories, such as `1`, `29`, and `30`, instead of the hundreds of processes running on the host.

Check which program is PID 1:

```bash
docker exec my_container cat /proc/1/cmdline
```

Example output:

```text
nginx: master process nginx -g daemon off;
```

The NGINX master process is **PID 13049 on the host**, but **PID 1 inside the container**. This is the effect of the **PID namespace**: the container has its own isolated view of process IDs, and it only sees its own processes.

> **Alternative:** the `nginx:alpine` image includes `ps` (provided by BusyBox). With a container created from it, `docker exec <container> ps` works directly.

The important idea is that a container is a group of isolated processes managed by the container runtime. It is not a complete virtual machine.

Keep `my_container` running: we will inspect it in the next section.

---

## 16. Additional Useful Docker Commands

These commands go beyond the absolute basics, but they are important to know.

### 16.1 Inspecting Docker Objects: `docker inspect`

```bash
docker inspect [OPTIONS] OBJECT [OBJECT...]
```

Returns detailed, low-level information about Docker objects in JSON format. You can inspect containers, images, volumes, networks, and other supported objects.

```bash
docker inspect my_container    # Inspects a container
docker inspect nginx:latest    # Inspects an image
```

You can inspect both running and stopped containers.

The output can be very large. You do not need to understand every field immediately. Focus first on the fields that help you investigate a container's state and configuration.

#### Important fields in a container inspection result

The following fields are taken from the running NGINX container of the lab in Section 15. The excerpt is shortened for readability; the complete output contains many more fields.

```json
[
  {
    "Id": "3e00b728885302fcc04832c9014388799babcb352f43cdd372c83d98dcea3c5f",
    "Created": "2026-11-30T11:51:20.147512486Z",
    "Path": "/docker-entrypoint.sh",
    "Args": ["nginx", "-g", "daemon off;"],
    "State": {
      "Status": "running",
      "Running": true,
      "Paused": false,
      "Restarting": false,
      "OOMKilled": false,
      "Dead": false,
      "Pid": 13049,
      "ExitCode": 0,
      "Error": "",
      "StartedAt": "2026-11-30T12:00:57.711405092Z",
      "FinishedAt": "0001-01-01T00:00:00Z"
    },
    "Image": "sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3",
    "Name": "/my_container",
    "RestartCount": 0,
    "Driver": "overlayfs",
    "HostConfig": {
      "NetworkMode": "bridge",
      "RestartPolicy": {
        "Name": "no",
        "MaximumRetryCount": 0
      },
      "Runtime": "runc",
      "Memory": 0,
      "NanoCpus": 0
    },
    "Mounts": [],
    "Config": {
      "Hostname": "3e00b7288853",
      "User": "",
      "ExposedPorts": {
        "80/tcp": {}
      },
      "Env": [
        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
        "NGINX_VERSION=1.31.10"
      ],
      "Cmd": ["nginx", "-g", "daemon off;"],
      "Image": "nginx:latest",
      "Entrypoint": ["/docker-entrypoint.sh"],
      "StopSignal": "SIGQUIT"
    },
    "NetworkSettings": {
      "Ports": {
        "80/tcp": null
      },
      "Networks": {
        "bridge": {
          "Gateway": "172.17.0.1",
          "IPAddress": "172.17.0.2",
          "IPPrefixLen": 16
        }
      }
    }
  }
]
```

Here are some of the most useful fields:

| Field                      | Meaning                                                                                   |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| `Id`                       | The full ID of the container.                                                             |
| `Created`                  | The date and time when the container was created.                                         |
| `Path` and `Args`          | The executable and arguments used to start the container's main process.                  |
| `State.Status`             | The current state of the container, such as `created`, `running`, or `exited`.            |
| `State.Running`            | Indicates whether the container is currently running.                                     |
| `State.Pid`                | The host PID of the container's main process, as reported by Docker.                      |
| `State.ExitCode`           | The exit code from the container's process when it has exited.                            |
| `State.OOMKilled`          | Indicates whether the container was stopped because it ran out of memory.                 |
| `Image`                    | The image ID used to create the container.                                                |
| `Name`                     | The container's name.                                                                     |
| `RestartCount`             | The number of times Docker has restarted the container.                                   |
| `HostConfig.NetworkMode`   | The network mode configured for the container.                                            |
| `HostConfig.RestartPolicy` | The restart policy configured for the container.                                          |
| `HostConfig.Runtime`       | The runtime configured to create and run the container.                                   |
| `HostConfig.Memory`        | The configured memory limit in bytes; `0` means no container-specific limit was set here. |
| `Mounts`                   | The volumes and bind mounts attached to the container.                                    |
| `Config.Env`               | Environment variables configured for the container.                                       |
| `Config.Cmd`               | The default command configured for the image/container.                                   |
| `Config.Entrypoint`        | The executable configured as the container entrypoint.                                    |
| `Config.StopSignal`        | The signal sent by `docker stop` to the main process.                                     |
| `NetworkSettings`          | Network information assigned to the container.                                            |
| `NetworkSettings.Ports`    | Container port information and any host port bindings.                                    |

A few details are worth remembering:

- `State.Pid` is `13049`: the same PID we found with `ps aux` and `docker top` in Section 15.3. Inside the container, this process is PID 1.
- `Config.StopSignal` is `SIGQUIT`: this is the signal `docker stop` sends to NGINX, as mentioned in Section 7.
- `80/tcp` with a value of `null` under `NetworkSettings.Ports` means that the container port is not published to a host port in this example.
- `IPAddress` is the container's address on its Docker network. It is generally better for containers on the same user-defined network to communicate using container or service names rather than relying on fixed IP addresses.
- `Memory: 0` does not mean the container uses no memory. It means no specific memory limit was configured through that field.
- Values such as the storage driver, runtime, IP address, image version, and timestamps depend on the Docker environment. They are examples from this lab, not universal values.

You can also use `--format` to extract a specific value instead of reading the entire JSON document:

```bash
docker inspect --format '{{.State.Status}}' my_container
docker inspect --format '{{.Config.StopSignal}}' my_container
```

The IP address is stored per network, under `NetworkSettings.Networks`, so you need to loop over the networks to extract it:

```bash
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my_container
```

Finally, stop the container:

```bash
docker stop my_container
```

After stopping it:

- `docker ps` should no longer list it.
- `docker ps -a` should still list it, usually with an `Exited` status.
- `docker inspect --format '{{.State.Status}}' my_container` should return `exited`.

Stopping a container does not remove it.

### 16.2 Classic and Management Command Syntax

Docker commands exist in two forms. The commands used in this chapter are the classic, shorter form. Docker also provides **management commands**, grouped by object type (`container`, `image`, `network`, `volume`...). The official documentation uses both.

| Classic syntax  | Management command syntax |
| --------------- | ------------------------- |
| `docker ps`     | `docker container ls`     |
| `docker create` | `docker container create` |
| `docker start`  | `docker container start`  |
| `docker stop`   | `docker container stop`   |
| `docker rm`     | `docker container rm`     |
| `docker exec`   | `docker container exec`   |
| `docker run`    | `docker container run`    |
| `docker logs`   | `docker container logs`   |
| `docker images` | `docker image ls`         |
| `docker pull`   | `docker image pull`       |
| `docker rmi`    | `docker image rm`         |

Both forms do exactly the same thing. Use whichever you prefer, but be able to recognize both.

---

## 17. Practice Before Moving On

> **Important:** If you are new to Docker or Linux, this chapter may feel challenging. That is normal. Do not rush through it.
>
> Practice the commands repeatedly and experiment with different options. Use `docker --help` and command-specific help pages to discover features that are not covered here.
>
> These commands are the foundation for the chapters that follow. Make sure you understand what each command does, when to use it, and how it affects images and containers before moving on.

I will add practical exercises in the [Docker exercises file](exercices/docker-basic-commands-exercises.md) to help reinforce these concepts.

**Suggested self-check:** Before continuing, make sure you can do the following without copying a tutorial:

1. Pull an image and list the images available locally.
2. Create a container without starting it.
3. Start, inspect, stop, and remove a container.
4. Explain the difference between `docker ps` and `docker ps -a`.
5. Run a command inside a running container with `docker exec`.
6. Open and exit an interactive shell inside a container.
7. Explain the difference between `docker run`, `docker create`, and `docker start`.
8. Explain why a container started with `docker run ubuntu` stops immediately.
9. Publish a container port on the host and access it.
10. Read the important parts of a `docker inspect` result.
11. Find a container's processes on the host, and explain why their PIDs differ inside the container.
12. Explain why a container is not a virtual machine.

---

## Notes and References

- [Docker Hub](https://hub.docker.com/)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [Docker `run` reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker `inspect` reference](https://docs.docker.com/reference/cli/docker/inspect/)

---

<p align="right">
  <a href="../05-docker-files-first-part/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
