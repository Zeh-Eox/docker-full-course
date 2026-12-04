# Docker Basic Commands --- Practical Exercises

**Level:** Beginner\
**Suggested duration:** 2--3 hours\
**Environment:** A Linux machine with Docker Engine installed\
**Reference chapter:** Docker Basic Commands

## Learning objectives

By completing this worksheet, you should be able to:

- Download and inspect Docker images.
- Create, start, stop, and remove containers.
- Distinguish images from containers and running containers from
  stopped ones.
- Execute commands inside running containers.
- Read container logs and inspect container configuration.
- Understand the relationship between a container and its processes.
- Use Docker cleanup commands carefully.

## Before you start

Make sure Docker is installed and that you can run:

```bash
docker version
docker info
```

If your account does not have permission to access the Docker daemon,
use `sudo` before Docker commands.

**Rules for this worksheet**

1.  Try each exercise before looking up a complete solution.
2.  Use `docker --help` and command-specific help when you are unsure.
3.  Do not delete containers or images until you have checked what they
    are.
4.  Write down the commands you used and briefly explain what happened.
5.  Unless an exercise explicitly asks you to, do not use `--rm`; you
    will need to inspect and reuse some containers.

---

# Part 1 --- Understanding the Docker CLI

### Exercise 1: Explore Docker help

1.  Display Docker's general help page.
2.  Display the help page for `docker run`.
3.  Display the help page for `docker image prune`.
4.  Find the option that allows `docker ps` to display stopped
    containers.
5.  Find the option that makes `docker logs` follow new log entries.

**Questions**

- Why is `--help` useful when learning Docker?
- What is the difference between general Docker help and
  command-specific help?

### Exercise 2: Images and tags

1.  Download the `ubuntu:24.04` image.
2.  Download the `nginx:latest` image.
3.  List all images available locally.
4.  Display only the image IDs.
5.  Identify the repository, tag, image ID, and size of the Ubuntu
    image.

**Questions**

- What happens when you run `docker pull ubuntu` without specifying a
  tag?
- Does the `latest` tag always mean the newest stable release?
- Does downloading an image automatically create a container?

---

# Part 2 --- Container lifecycle

For the following exercises, use the `nginx:latest` image.

### Exercise 3: Create without starting

1.  Create a container named `nginx-lab` from `nginx:latest`.
2.  List running containers.
3.  List all containers, including stopped ones.
4.  Find `nginx-lab` and identify its current status.

**Questions**

- Why does `docker ps` not display the new container?
- What is the difference between `docker create` and `docker run`?

### Exercise 4: Start and stop

1.  Start `nginx-lab`.
2.  List running containers.
3.  Confirm that its status indicates that it is running.
4.  Stop the container gracefully.
5.  List running containers again.
6.  List all containers and confirm that `nginx-lab` still exists.

**Questions**

- Does `docker stop` remove a container?
- What is the purpose of the grace period used by Docker when stopping
  a container?
- What is the difference between `docker stop` and `docker rm`?

### Exercise 5: Restart an existing container

1.  Start `nginx-lab` again.
2.  Stop it.
3.  Start it once more.
4.  Verify its status after each operation.

**Question**

Why can you start the same container multiple times without creating a
new one?

### Exercise 6: Remove a container

1.  Stop `nginx-lab` if it is running.
2.  Remove it.
3.  List all containers and verify that it is gone.
4.  List images and verify that `nginx:latest` is still present.

**Questions**

- Why is the image still available after the container is removed?
- What happens to data stored only in a container's writable layer
  when that container is removed?

---

# Part 3 --- Running and interacting with containers

### Exercise 7: Run a container in detached mode

1.  Create and start a container named `nginx-background` using detached
    mode.
2.  List running containers.
3.  Identify the container ID and name.
4.  Stop the container.
5.  Remove it.

**Questions**

- What does detached mode mean?
- What does Docker print when a container is started in detached mode?

### Exercise 8: Run a temporary command

Run an Ubuntu container that prints:

```text
Hello from Docker!
```

Make sure Docker automatically removes the container after the command
finishes.

Then:

1.  List all containers.
2.  Confirm that the temporary container is no longer present.
3.  List images and check whether the Ubuntu image remains.

**Questions**

- What does `--rm` remove?
- Does `--rm` remove the image too?
- When is automatic container removal useful?

### Exercise 9: Open an interactive shell

1.  Start an Ubuntu container named `ubuntu-shell`.
2.  Open an interactive Bash shell inside it.
3.  Once inside the container, display the current directory.
4.  List the files in the current directory.
5.  Display the running processes.
6.  Exit the shell.
7.  Check the container's status from the host.

**Questions**

- What is the purpose of `-i`?
- What is the purpose of `-t`?
- Why are `-it` commonly used together?
- What happens to the container when you exit its main shell?

> If Bash is unavailable in an image, try `/bin/sh`.

### Exercise 10: Execute a command inside a running container

1.  Start a detached NGINX container named `nginx-exec`.
2.  Use `docker exec` to display the contents of `/etc/nginx`.
3.  Use `docker exec` to display the contents of
    `/usr/share/nginx/html`.
4.  Open an interactive shell inside the container.
5.  Run a Linux process-listing command from inside the container.
6.  Exit the shell without stopping the container.
7.  Verify from the host that NGINX is still running.

**Question**

What is the difference between opening a shell with `docker exec` and
starting a container with an interactive shell using `docker run -it`?

---

# Part 4 --- Logs, processes, and inspection

### Exercise 11: Read container logs

1.  Start a detached NGINX container named `nginx-logs`.
2.  Display its logs.
3.  Display only the last 20 log lines.
4.  Follow the logs in real time.
5.  In another terminal, run a command that generates a request to the
    NGINX server from inside the container or from an available
    host-side HTTP client.
6.  Observe whether new log entries appear.
7.  Stop following the logs with `Ctrl+C`.
8.  Verify that the container is still running.

**Questions**

- What information can container logs provide?
- Does pressing `Ctrl+C` while following logs stop the container?
- Which streams are commonly collected by Docker's default logging
  configuration?

### Exercise 12: Investigate container processes

1.  Start a detached NGINX container named `nginx-processes`.
2.  Use `docker top` to display its processes.
3.  Open a shell inside the container.
4.  Run `ps` inside the container.
5.  Compare the process information shown by the two commands.
6.  Exit the shell and stop the container.

**Questions**

- Is a container a virtual machine?
- Does a container have its own kernel?
- Why might process IDs shown inside a container differ from those
  shown on the host?
- Why is searching the host's process list for the container name not
  a reliable way to find NGINX?

### Exercise 13: Inspect a container

1.  Create and start a detached NGINX container named `nginx-inspect`.
2.  Inspect the container and save or review the JSON output.
3.  Find the following fields:
    - `Id`
    - `Created`
    - `State.Status`
    - `State.Running`
    - `State.Pid`
    - `Image`
    - `Name`
    - `RestartCount`
    - `HostConfig.NetworkMode`
    - `HostConfig.RestartPolicy`
    - `Config.Env`
    - `Config.Cmd`
    - `Config.Entrypoint`
    - `NetworkSettings`
4.  Use `--format` to display only the container's status.
5.  Use `--format` to display its IP address on the Docker network.
6.  Stop and remove the container when finished.

**Questions**

- What does `State.Running` tell you?
- What does a memory limit of `0` mean in `HostConfig.Memory`?
- What does it mean if a container port has no host binding?
- Why should you not assume that an IP address or PID will be the same
  on every machine?

---

# Part 5 --- Cleanup and safe Docker administration

### Exercise 14: Remove an image safely

1.  List local images.
2.  Identify an image that is not needed by any existing container.
3.  Remove that image.
4.  Verify that it is no longer listed.
5.  Try to remove an image that is still referenced by a container, but
    do not force the operation.

**Questions**

- Why can Docker refuse to remove an image?
- Does `docker rmi -f` automatically delete containers that reference
  the image?
- What is the difference between removing an image by name and
  removing it by ID?

### Exercise 15: Understand image pruning

Before running any cleanup command, inspect your local images and
containers.

1.  Run `docker image prune` and read the confirmation prompt carefully.
2.  Review which images Docker proposes to remove.
3.  If you are comfortable with the proposed cleanup, confirm it.
4.  Run `docker images` again.
5.  Explain what `docker image prune -a` would remove differently.

**Safety note:** Do not run `docker image prune -a` on a machine where
you need to preserve locally cached images. It can remove any image not
referenced by an existing container, including tagged images.

---

# Part 6 --- Troubleshooting scenarios

For each situation, identify the most appropriate command or sequence of
commands. Explain why.

### Scenario 1

You started a container yesterday, but you cannot find it with
`docker ps`.

- What command should you run next?
- Give two possible reasons why the container is not listed by
  `docker ps`.

### Scenario 2

You have a container named `web-test`, and you need to know whether it
is running.

- Which command can show its current state?
- How can you display only its status?

### Scenario 3

An application inside a container is not behaving as expected.

- Which command would you use to read its logs?
- How would you display only the last 50 lines?
- How would you follow new log entries?

### Scenario 4

You need to inspect a configuration file inside a running container
without opening an interactive shell.

- Which command should you use?
- Write an example command to display `/etc/hosts` inside a container
  named `web-test`.

### Scenario 5

A container is stopped, and you want to start it again without creating
a new container.

- Which command should you use?
- How can you find the container's name or ID if you do not know it?

### Scenario 6

You want to remove a container, but Docker refuses because it is
running.

- What is the recommended graceful sequence?
- Which option can force removal, and why should you use it carefully?

### Scenario 7

You see `80/tcp` in the `PORTS` column of `docker ps`, but you cannot
access NGINX through `localhost:80`.

- Does `80/tcp` prove that the port is published on the host?
- What Docker option is used to publish a container port?
- If you wanted to map host port `8080` to container port `80`, what
  option would you use when creating the container?

---

# Part 7 --- Final practical challenge

## Challenge: Manage a small NGINX lab

You are responsible for a small NGINX test environment. Complete the
following tasks without copying commands from the chapter.

### Requirements

1.  Make sure the `nginx:latest` image is available locally.
2.  Create and start a detached container named `web-lab`.
3.  Publish container port `80` on host port `8080`.
4.  Confirm that the container is running.
5.  Inspect the container and identify its IP address, restart policy,
    and published port mapping.
6.  Read its logs.
7.  Execute a command inside it to inspect the NGINX configuration
    directory.
8.  Display the processes running inside it.
9.  Stop the container gracefully.
10. Confirm that it is stopped but still exists.
11. Start it again and verify that it is running.
12. Stop and remove it.
13. Confirm that the container no longer exists.
14. Confirm that the NGINX image is still available locally.

### Final questions

Answer in your own words:

1.  What is the difference between an image and a container?
2.  What is the difference between `docker create`, `docker start`, and
    `docker run`?
3.  What is the difference between `docker stop` and `docker rm`?
4.  What is the difference between `docker exec` and `docker logs`?
5.  What does `docker inspect` provide that `docker ps` does not?
6.  Why is a container considered an isolated process rather than a
    virtual machine?
7.  What is the difference between an exposed container port and a
    published host port?
8.  Why should cleanup commands be used carefully?

---

# Personal progress checklist

Do not mark an item as complete just because you understand the
explanation. Mark it only after performing the task yourself.

- [ ] I can find help for Docker commands without relying on a
      tutorial.
- [ ] I can pull and list images.
- [ ] I understand image names and tags.
- [ ] I can create a container without starting it.
- [ ] I can start, stop, restart, and remove containers.
- [ ] I understand the difference between `docker ps` and
      `docker ps -a`.
- [ ] I can run a temporary container with `--rm`.
- [ ] I can open a shell inside a running container.
- [ ] I understand the difference between `-i` and `-t`.
- [ ] I can execute a command inside a running container.
- [ ] I can read and follow container logs.
- [ ] I can inspect processes with `docker top` and `ps`.
- [ ] I can find useful information with `docker inspect`.
- [ ] I understand the difference between exposed and published ports.
- [ ] I can remove unused images without deleting resources
      accidentally.
- [ ] I completed the final challenge without following a step-by-step
      tutorial.

## Reflection

**What was the hardest exercise, and why?**

_Write your answer here._

**Which commands can you now use without looking at your notes?**

_Write your answer here._

**What do you still need to practice?**

_Write your answer here._

**One thing I learned today:**

_Write your answer here._

---

**Reminder:** The goal is not to memorize every Docker option. The goal
is to understand the lifecycle of images and containers, know how to
investigate what is happening, and become comfortable using the CLI
independently.
