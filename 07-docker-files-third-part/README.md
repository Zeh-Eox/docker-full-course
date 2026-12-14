# Dockerfiles — Part 3: WORKDIR, ENV & LABEL Instructions

In Part 2, we learned how to copy files into an image. In this part, we will learn three instructions that help organize and configure images:

- `WORKDIR`, to set the working directory of the build and of the container.
- `ENV`, to define environment variables.
- `LABEL`, to describe an image with metadata.

---

## 1. WORKDIR

```dockerfile
WORKDIR <path>
```

The `WORKDIR` instruction sets the working directory for the instructions that follow it in the Dockerfile, such as `RUN`, `CMD`, `COPY`, and `ADD`.

If the specified directory does not exist, Docker automatically creates it.

For example:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app
```

This creates `/app` inside the image and sets it as the working directory.

### 1.1 What WORKDIR affects

- **`RUN`:** commands are executed from the working directory.
- **`CMD`:** the default command of the container is executed from the working directory.
- **`COPY` and `ADD`:** a **relative destination** is resolved against the working directory. For example, after `WORKDIR /app`, `COPY index.html ./` copies the file to `/app/index.html`.
- **The container:** the working directory is also the default current directory when a container starts from the image.

> **Important:** `WORKDIR` changes the **destination** of `COPY` and `ADD`, never the **source**. Source paths are always relative to the build context, as explained in Part 1 and Part 2.

Other important points:

- The path is a path inside the image/container, not a path on the Docker host.
- The directory becomes part of the image filesystem. When `WORKDIR` creates it, it belongs to `root`.

### 1.2 Multiple WORKDIR instructions

Each `WORKDIR` instruction changes the working directory for the instructions that follow it. A relative path is resolved against the previous working directory:

```dockerfile
WORKDIR /app
WORKDIR src
```

The resulting working directory is `/app/src`, not `/src`.

This works, but it makes the Dockerfile harder to read: to know where you are, you must read all the previous `WORKDIR` instructions. **Prefer absolute paths** in `WORKDIR`.

### 1.3 Why not `RUN cd`?

A common beginner mistake is to try to change directory with `RUN cd`:

```dockerfile
FROM node:22-alpine

COPY package.json package-lock.json /app/
RUN cd /app
RUN npm ci
```

This does **not** work as expected. Each `RUN` instruction is executed in a **new shell**. The `cd` only affects the shell of its own `RUN` instruction; when that shell exits, the change is lost. The second `RUN` starts again from the working directory (here `/`), and `npm ci` fails because there is no `package.json` in `/`.

In Part 2, we worked around this by combining commands in the same `RUN`:

```dockerfile
RUN cd /app && npm ci
```

With `WORKDIR`, the solution is cleaner:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . ./

CMD ["node", "server.js"]
```

Every following instruction, including `CMD`, runs from `/app`. No more `cd`, and no more repeated absolute paths.

### 1.4 WORKDIR at runtime

You can check the working directory of a container:

```bash
docker run --rm my-image pwd
```

And you can override it when starting a container with `-w` (or `--workdir`):

```bash
docker run --rm -w /tmp my-image pwd
```

This prints `/tmp`.

---

## 2. COPY & WORKDIR Together

Let's consider the following project structure:

```text
lab-part3/
├── Dockerfile
└── app/
    ├── main.py
    └── utils/
        └── helper.py
```

Our goal is to copy the application files into the image under `/usr/src/app/code/` and run `main.py`.

### 2.1 Without taking advantage of WORKDIR

```dockerfile
FROM python:3.13-slim

COPY app/utils/ /usr/src/app/code/utils/
COPY app/main.py /usr/src/app/code/

CMD ["python", "/usr/src/app/code/main.py"]
```

This works, but the same long path is repeated three times. If you decide to move the application to another directory, you must change every line, and forgetting one breaks the image.

### 2.2 With WORKDIR

```dockerfile
FROM python:3.13-slim

WORKDIR /usr/src/app/code

COPY app/utils/ ./utils/
COPY app/main.py ./

CMD ["python", "main.py"]
```

### Step-by-step explanation

**1. Set the working directory**

```dockerfile
WORKDIR /usr/src/app/code
```

Docker creates `/usr/src/app/code` inside the image and sets it as the working directory. The path is written **once**.

**2. Copy the utils directory**

```dockerfile
COPY app/utils/ ./utils/
```

- The source `app/utils/` is relative to the **build context**.
- The destination `./utils/` is relative to the **working directory**, so it resolves to `/usr/src/app/code/utils/`.

**3. Copy the main.py file**

```dockerfile
COPY app/main.py ./
```

The destination `./` is the working directory itself: the file is copied to `/usr/src/app/code/main.py`.

**4. Define the default command**

```dockerfile
CMD ["python", "main.py"]
```

When a container is started from this image, Docker executes `python main.py` from `/usr/src/app/code`. Because `main.py` is in that directory, Python finds it.

### 2.3 Even shorter

Remember from Part 2 that copying a directory copies its **contents**. Since we want the contents of `app/` (`main.py` and `utils/`) directly in the working directory, a single instruction is enough:

```dockerfile
FROM python:3.13-slim

WORKDIR /usr/src/app/code

COPY app/ ./

CMD ["python", "main.py"]
```

### Resulting image filesystem

In all three versions, the relevant part of the image filesystem looks like this:

```text
/
└── usr/
    └── src/
        └── app/
            └── code/             <-- WORKDIR
                ├── main.py
                └── utils/
                    └── helper.py
```

**Key takeaway:** `WORKDIR` lets you write the application path once, use short relative destinations in `COPY`, and run `CMD` from the right directory.

---

## 3. ENV

```dockerfile
ENV <key>=<value> [<key>=<value> ...]
```

The `ENV` instruction sets environment variables in the image.

### 3.1 What is an environment variable?

An environment variable is a named value made available to a running process through its environment.

It allows applications and processes to access configuration values without having to hardcode them directly into their source code.

For example, an application might use environment variables to configure:

- Application settings (`NODE_ENV=production`)
- Network ports (`PORT=3000`)
- Database connection information (`DATABASE_URL=...`)
- File paths
- Feature flags
- Other runtime configurations

Environment variables are particularly useful because they allow you to change an application's configuration **without modifying its source code or rebuilding its image**.

By convention, environment variable names are written in **uppercase**, with underscores between words (`APP_NAME`, `LOG_LEVEL`).

### 3.2 Setting environment variables in a Dockerfile

```dockerfile
FROM ubuntu:24.04

ENV NAME=TestName

CMD ["sh", "-c", "echo \"$NAME\""]
```

Here:

- `ENV NAME=TestName` defines an environment variable called `NAME`.
- The variable is available to processes running inside containers created from this image.
- The shell expands `$NAME` when executing the command.

The output will be:

```text
TestName
```

You can define several variables in one instruction:

```dockerfile
ENV APP_NAME="My App" \
    LOG_LEVEL=info \
    PORT=3000
```

Use quotes when a value contains spaces.

> **Note:** you may see the older syntax `ENV KEY value` (without `=`) in existing Dockerfiles. It still works but is discouraged: always use `KEY=value`.

### 3.3 Where are variables expanded?

This is a frequent source of confusion. There are two different moments.

**At build time, in Dockerfile instructions.** Docker itself replaces `$VAR` or `${VAR}` with the value of variables defined earlier with `ENV`, in instructions such as `WORKDIR`, `COPY`, `ADD`, `ENV`, `LABEL`, `EXPOSE`, and `USER`:

```dockerfile
ENV APP_HOME=/usr/src/app

WORKDIR $APP_HOME
COPY app/ ${APP_HOME}/
```

The path is now defined in one place. You can also provide a fallback value with `${VAR:-default}`.

**At runtime, in commands.** For `RUN` and `CMD`, Docker does **not** replace variables itself. The expansion is done by a **shell**, if there is one:

- In **shell form** (`CMD echo $NAME`), Docker runs the command through `/bin/sh -c`, so the shell expands `$NAME`.
- In **exec form** (`CMD ["echo", "$NAME"]`), there is no shell, so nothing expands the variable. This prints the literal text `$NAME`.

This is why the example in Section 3.2 explicitly calls `sh -c` inside the exec form: it keeps the exec form, but gives a shell the job of expanding the variable.

### 3.4 ENV is also available during the build

Variables defined with `ENV` are available to all the following `RUN` instructions, and they **persist in the image**: every container created from it inherits them.

This can have unwanted side effects. A classic example:

```dockerfile
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y tzdata
```

The goal was to prevent `apt-get` from asking interactive questions **during the build**. But `DEBIAN_FRONTEND=noninteractive` now remains set in every container, which can surprise anyone who later runs `apt-get` interactively inside it.

When a variable is only needed during the build, set it for that single command instead:

```dockerfile
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y tzdata
```

A later part will introduce the `ARG` instruction, which defines variables that exist **only during the build**.

### 3.5 Using ENV to define default configuration values

You can use environment variables to define default values that users can change when they start a container.

For example:

```dockerfile
FROM alpine:3.20

ENV TARGET=8.8.8.8
ENV COUNT=4

CMD ["sh", "-c", "exec ping -c \"$COUNT\" \"$TARGET\""]
```

Let's understand this example:

- `ENV TARGET=8.8.8.8` defines the default host to ping.
- `ENV COUNT=4` defines the default number of pings, so that the container stops on its own instead of pinging forever.
- `CMD` runs `ping` with these values. The `ping` command is already included in Alpine (provided by BusyBox), so nothing needs to be installed.

Build the image:

```bash
docker build -t my-ping .
```

Run a container without overriding the environment variables:

```bash
docker run --rm my-ping
```

The command executed inside the container is equivalent to:

```bash
ping -c 4 8.8.8.8
```

### 3.6 Overriding ENV values at runtime

You can override environment variables when starting a container using the `-e` or `--env` option:

```bash
docker run --rm -e TARGET=1.1.1.1 -e COUNT=2 my-ping
```

Now, the command executed inside the container is equivalent to:

```bash
ping -c 2 1.1.1.1
```

The values supplied through `docker run -e` take precedence over the default values defined by `ENV` in the Dockerfile. Variables you do not override keep their default value.

If you write `-e VAR` **without a value**, Docker uses the value of `VAR` from your current host shell:

```bash
export TARGET=9.9.9.9
docker run --rm -e TARGET my-ping
```

You can also use `--env-file` to load multiple environment variables from a file:

```bash
docker run --rm --env-file ping.env my-ping
```

With `ping.env`:

```text
# Lines starting with # are comments
TARGET=1.1.1.1
COUNT=3
```

> **Warning about `--env-file`:** the format is simpler than a shell script. Each line is `KEY=VALUE`, and **quotes are kept literally**: `TARGET="1.1.1.1"` gives the value `"1.1.1.1"`, quotes included. There is no variable expansion either. A `.env` file written for another tool may therefore not behave as expected.

### 3.7 Understanding `sh -c` and `exec`

In the following instruction:

```dockerfile
CMD ["sh", "-c", "exec ping -c \"$COUNT\" \"$TARGET\""]
```

- `sh` starts a shell inside the container.
- `-c` tells the shell to execute the command provided as a string.
- `$COUNT` and `$TARGET` are expanded by the shell using the environment variables.
- `exec` **replaces** the shell process with `ping`.

Why `exec`? Remember from Part 1 that the main process of a container receives the signals sent by Docker, for example when you run `docker stop`. Without `exec`, the shell stays as the main process (PID 1) and `ping` runs as its child: the signal is sent to the shell, not to the application. With `exec`, `ping` becomes PID 1 and receives the signals directly.

### 3.8 Never put secrets in ENV

Environment variables defined with `ENV` are stored in the **image configuration** and inherited by every container created from that image. Anyone who has access to the image can read them:

```bash
docker image inspect --format '{{json .Config.Env}}' my-image
docker history --no-trunc my-image
```

Both commands display the values in clear text. Avoid putting passwords, API keys, tokens, or other secrets in Dockerfile `ENV` instructions. Pass them at runtime instead (with `-e` or `--env-file`, kept out of the image and out of version control), or use a dedicated secrets-management mechanism. You will see this for yourself in the lab (Section 6.4).

---

## 4. LABEL

```dockerfile
LABEL <key>="<value>" [<key>="<value>" ...]
```

We briefly introduced `LABEL` in Part 1. Let's look at it in more detail.

The `LABEL` instruction adds metadata to a Docker image.

Metadata is information describing the image. It can include:

- Image name or title
- Version
- Description
- Author or maintainer information
- Source code repository
- License
- Other custom information

### 4.1 Standard OCI labels

```dockerfile
FROM nginx:alpine

LABEL org.opencontainers.image.title="My Nginx App" \
      org.opencontainers.image.description="A simple Nginx web application" \
      org.opencontainers.image.version="1.0.0" \
      org.opencontainers.image.authors="Arnold Convolbo" \
      org.opencontainers.image.source="https://github.com/example/my-nginx-app" \
      org.opencontainers.image.licenses="MIT"
```

The `org.opencontainers.image.*` keys follow conventions from the Open Container Initiative (OCI), which defines standard metadata keys for container images. Tools and registries recognize them: for example, GitHub Container Registry uses `org.opencontainers.image.source` to link an image to its repository.

### 4.2 Custom labels

You can also define your own labels:

```dockerfile
LABEL environment="production" \
      team="backend" \
      project="my-app"
```

For your own keys in shared environments, a common convention is to prefix them with a reverse domain name you control (for example `com.example.team`) to avoid collisions with labels from other tools.

### 4.3 Inspecting image labels

After building the image:

```bash
docker build -t my-nginx-app .
```

Display only the labels:

```bash
docker image inspect --format '{{json .Config.Labels}}' my-nginx-app
```

You will probably see **more labels than you defined**: labels are **inherited from the base image**. For example, `nginx:alpine` defines its own `maintainer` label. If you define a label with the same key, your value replaces the inherited one.

### 4.4 Filtering by label

Labels become really useful when you have many images or containers. You can filter on them:

```bash
docker images --filter "label=team=backend"
docker images --filter "label=org.opencontainers.image.licenses"
```

The first command lists images whose `team` label is `backend`. The second lists images that have a `licenses` label, whatever its value.

Labels can also be attached to containers at runtime, then used to filter them:

```bash
docker run -d --name labeled-web --label environment=test nginx:alpine
docker ps --filter "label=environment=test"
```

**Important points:**

- Labels are metadata; they do not change how the application runs.
- They are stored in the image configuration and inherited by images built on top of it.
- Labels help identify, organize, filter, and manage images, containers, and other Docker objects.

---

## 5. WORKDIR vs ENV vs LABEL

| Instruction | Main purpose                 | Visible to the application? | Example                 |
| ----------- | ---------------------------- | --------------------------- | ----------------------- |
| `WORKDIR`   | Set the working directory    | Yes (current directory)     | `WORKDIR /app`          |
| `ENV`       | Define environment variables | Yes (environment)           | `ENV PORT=3000`         |
| `LABEL`     | Add image metadata           | No                          | `LABEL version="1.0.0"` |

These instructions serve different purposes:

- `WORKDIR` determines where commands are executed by default.
- `ENV` provides configuration values to the build and to the processes of the container.
- `LABEL` adds descriptive metadata to the image, for people and tools.

---

## 6. Lab

### 6.1 A Python application configured with ENV

Create the following structure:

```text
lab-part3/
├── Dockerfile
└── app/
    ├── main.py
    └── utils/
        └── helper.py
```

`app/utils/helper.py`:

```python
def greet(name):
    return f"Hello, {name}!"
```

`app/main.py`:

```python
import os

from utils.helper import greet

name = os.environ.get("APP_NAME", "World")
print(greet(name))
print("Running from:", os.getcwd())
```

`Dockerfile`:

```dockerfile
FROM python:3.13-slim

ENV APP_NAME="Docker learner"

WORKDIR /usr/src/app/code

COPY app/ ./

CMD ["python", "main.py"]
```

Build and run:

```bash
cd lab-part3
docker build -t greet-app .
docker run --rm greet-app
```

Expected output:

```text
Hello, Docker learner!
Running from: /usr/src/app/code
```

Now override the variable, then check the working directory:

```bash
docker run --rm -e APP_NAME=Arnold greet-app
docker run --rm greet-app pwd
docker run --rm -w /tmp greet-app pwd
```

**Question:** in the last command, the working directory is `/tmp`. What would happen if you ran `docker run --rm -w /tmp greet-app` (with the default `CMD`)?

<details>
<summary>Answer</summary>

It would fail: `python main.py` is executed from `/tmp`, where there is no `main.py`. The default `CMD` relies on the working directory defined by `WORKDIR`.

</details>

### 6.2 `RUN cd` vs `WORKDIR`

Create `Dockerfile.cd`:

```dockerfile
FROM alpine:3.20

RUN mkdir -p /demo && cd /demo
RUN pwd > /tmp/where.txt

CMD ["cat", "/tmp/where.txt"]
```

And `Dockerfile.workdir`:

```dockerfile
FROM alpine:3.20

WORKDIR /demo
RUN pwd > /tmp/where.txt

CMD ["cat", "/tmp/where.txt"]
```

Build and compare:

```bash
docker build -f Dockerfile.cd -t demo-cd .
docker build -f Dockerfile.workdir -t demo-workdir .

docker run --rm demo-cd
docker run --rm demo-workdir
```

Expected result: `demo-cd` prints `/`, because the `cd` was lost when its `RUN` ended. `demo-workdir` prints `/demo`.

### 6.3 Default values and overrides

Create `Dockerfile.ping` with the example from Section 3.5:

```dockerfile
FROM alpine:3.20

ENV TARGET=8.8.8.8
ENV COUNT=4

CMD ["sh", "-c", "exec ping -c \"$COUNT\" \"$TARGET\""]
```

Build and run it with different configurations:

```bash
docker build -f Dockerfile.ping -t my-ping .

docker run --rm my-ping
docker run --rm -e COUNT=2 my-ping
docker run --rm -e TARGET=1.1.1.1 -e COUNT=1 my-ping
```

Then create `ping.env`:

```text
TARGET=1.1.1.1
COUNT=3
```

And run:

```bash
docker run --rm --env-file ping.env my-ping
```

**Bonus:** change the first line of `ping.env` to `TARGET="1.1.1.1"` (with quotes) and run the command again. What happens, and why?

<details>
<summary>Answer</summary>

`ping` fails to resolve the host, because the value of `TARGET` is `"1.1.1.1"`, quotes included. `--env-file` keeps quotes literally.

</details>

### 6.4 See why secrets do not belong in ENV

Create `Dockerfile.secret`:

```dockerfile
FROM alpine:3.20

ENV API_KEY=super-secret-123

CMD ["echo", "My app is running"]
```

Build it, then try to find the "secret" without running any container:

```bash
docker build -f Dockerfile.secret -t leaky-image .

docker image inspect --format '{{json .Config.Env}}' leaky-image
docker history --no-trunc leaky-image | grep API_KEY
```

Both commands reveal `API_KEY=super-secret-123`. Anyone who can pull this image can do the same. Now imagine pushing it to a public registry.

### 6.5 Labels and filters

Create `Dockerfile.labels`:

```dockerfile
FROM nginx:alpine

LABEL org.opencontainers.image.title="My Nginx App" \
      org.opencontainers.image.version="1.0.0" \
      team="backend"
```

Build it and inspect its labels:

```bash
docker build -f Dockerfile.labels -t my-nginx-app .
docker image inspect --format '{{json .Config.Labels}}' my-nginx-app
docker image inspect --format '{{json .Config.Labels}}' nginx:alpine
```

**Question:** which labels of `my-nginx-app` did you not define yourself?

Then filter:

```bash
docker images --filter "label=team=backend"
```

Only `my-nginx-app` should appear.

### 6.6 Clean up

```bash
docker rm -f labeled-web 2>/dev/null
docker rmi greet-app demo-cd demo-workdir my-ping leaky-image my-nginx-app
```

---

## 7. Conclusion

In this part, we learned how to organize and configure images.

**Key takeaways:**

- `WORKDIR` sets the working directory for the following instructions and for the container. It affects the **destination** of `COPY`, never its source. Prefer absolute paths.
- `RUN cd` does not persist between instructions; use `WORKDIR` instead.
- `ENV` defines environment variables that are available during the build and persist in the image. They can be overridden at runtime with `-e` or `--env-file`.
- Docker expands variables in instructions such as `WORKDIR` and `COPY` at build time. In `CMD` exec form, a shell (`sh -c`) is needed to expand them at runtime; use `exec` so the application becomes PID 1.
- Never store secrets in `ENV`: they are visible with `docker image inspect` and `docker history`.
- `LABEL` adds metadata, inherited from the base image, that you can use to identify and filter images and containers.

---

<p align="right">
  <a href="../08-how-to-write-good-dockerfiles/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
