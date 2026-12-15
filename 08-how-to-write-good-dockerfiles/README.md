# How to Write Good Dockerfiles

Writing a Dockerfile is not just about making an application run inside a container. A good Dockerfile should produce images that are:

- **Small:** Avoid unnecessary packages, files, and dependencies.
- **Secure:** Minimize the attack surface and avoid exposing sensitive information.
- **Reproducible:** Make builds predictable and consistent.
- **Efficient:** Take advantage of Docker's build cache and avoid unnecessary rebuilds.
- **Maintainable:** Keep instructions clear, organized, and easy to understand.

This chapter covers some of the most important practices for writing better Dockerfiles.

---

## 1. Choose the Right Base Image

Every Dockerfile starts with a `FROM` instruction that specifies the base image.

The base image has a significant impact on the final image size, security, and compatibility.

For example:

```dockerfile
FROM ubuntu:24.04
```

This uses a general-purpose Ubuntu image. However, if your application only needs Python, you might prefer:

```dockerfile
FROM python:3.12-slim
```

The Python image already includes the Python runtime, without requiring you to install it manually.

### Use minimal base images when appropriate

Consider the following options:

| Base image          | Description                                                           |
| ------------------- | --------------------------------------------------------------------- |
| `ubuntu:24.04`      | General-purpose Linux distribution                                    |
| `python:3.12-slim`  | Python runtime with a smaller Debian-based environment                |
| `node:22-slim`      | Node.js runtime with a smaller Debian-based environment               |
| `alpine:3.21`       | Minimal Linux distribution using musl libc                            |
| `distroless` images | Minimal runtime images without a traditional shell or package manager |

Smaller images generally mean:

- Faster image downloads and deployments.
- Less storage consumption.
- Potentially fewer packages and vulnerabilities to manage.

**Important:** Smaller does not automatically mean better.

For example, Alpine uses musl libc instead of glibc. Some applications and native dependencies may not work correctly without additional compatibility adjustments.

Choose a base image that meets your application's requirements rather than choosing one based on size alone.

### Pin your base image versions

Avoid relying on an unqualified image tag:

```dockerfile
FROM python
```

This implicitly uses the `latest` tag, which can change over time.

Prefer an explicit version:

```dockerfile
FROM python:3.12-slim
```

For stronger reproducibility, you can pin the image by its digest:

```dockerfile
FROM python:3.12-slim@sha256:<image-digest>
```

A digest identifies a specific image content. This prevents an image tag moving to a different image without your Dockerfile changing.

---

## 2. Use a .dockerignore File

When you run:

```bash
docker build -t my-app .
```

Docker uses the current directory as the build context.

By default, files and directories in that context can be made available to the builder. Sending unnecessary files increases the amount of data Docker must process and can negatively affect build performance.

A `.dockerignore` file tells Docker which files and directories to exclude from the build context.

For example, in a Node.js project:

```text
node_modules
.git
.env
.env.*
npm-debug.log
coverage
dist
```

You can also exclude editor and operating-system files:

```text
.vscode
.idea
.DS_Store
Thumbs.db
```

### Why is .dockerignore important?

- Reduces the build context size.
- Improves build performance.
- Prevents unnecessary files from entering the build process.
- Helps prevent accidental inclusion of sensitive files.

**Security note:** A `.dockerignore` file is not a complete secrets-management solution. BuildKit secrets should be used when build-time operations need access to credentials. Never copy secrets into an image.

---

## 3. Minimize the Number of Layers and Optimize RUN Instructions

Docker images are built using a sequence of filesystem changes and image configuration metadata.

Instructions such as `RUN`, `COPY`, and `ADD` generally create filesystem layers. Other instructions, such as `ENV` and `LABEL`, modify image configuration rather than creating ordinary filesystem layers.

A good Dockerfile should avoid unnecessary filesystem changes and keep related operations together.

### Bad practice

Consider this Dockerfile:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get install -y vim
```

There are several problems:

- Multiple `RUN` instructions create unnecessary build steps and filesystem layers.
- Package indexes may become stale or remain in the image.
- The Dockerfile is less efficient than it could be.

### Better practice

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        git \
        vim && \
    rm -rf /var/lib/apt/lists/*
```

Here:

1. `apt-get update` refreshes the package indexes.
2. `apt-get install` installs all required packages in one operation.
3. `rm -rf /var/lib/apt/lists/*` removes the package indexes after installation.

All these operations happen in the same `RUN` instruction.

This is important because deleting files in a later layer does not remove their contents from earlier image layers.

**Important:** Do not combine every command into one enormous `RUN` instruction just to reduce the layer count. Keep related operations together while preserving readability and maintainability.

---

## 4. Take Advantage of Docker Build Cache

Docker uses a build cache to avoid repeating work when the inputs to a build step have not changed.

When an instruction and its relevant inputs remain unchanged, Docker can reuse the previously generated result instead of executing the instruction again.

This can significantly reduce build times.

### Example of a poorly ordered Dockerfile

Consider a Node.js application:

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY . .

RUN npm install

CMD ["node", "server.js"]
```

The problem is that `COPY . .` copies the entire project before installing dependencies.

If you modify a single source file, the `COPY` instruction may be invalidated. As a result, Docker may need to execute `npm install` again.

### Better practice: Copy dependency files first

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Now the build is organized into two main stages:

1. Copy dependency manifests and install dependencies.
2. Copy the application source code.

If only a source file changes, Docker can generally reuse the dependency installation step because the dependency manifests have not changed.

This makes subsequent builds faster.

**Key principle:** Place instructions that change frequently after instructions that are less likely to change.

The exact cache behavior depends on the instruction and its inputs. For example, changing a file copied by `COPY` invalidates that step and subsequent dependent steps.

---

## 5. Use COPY Instead of ADD When Possible

Both `COPY` and `ADD` can transfer files into an image.

However, `ADD` has additional behavior, including automatic extraction of supported local tar archives and retrieval of remote URLs.

For ordinary file copying, prefer `COPY`:

```dockerfile
COPY package.json package-lock.json ./
COPY src/ ./src/
```

This makes the Dockerfile easier to understand because the instruction has a straightforward purpose.

Use `ADD` only when you specifically need its additional features.

---

## 6. Use WORKDIR Instead of Repeated Absolute Paths

The `WORKDIR` instruction defines the working directory for subsequent Dockerfile instructions.

Avoid repeatedly writing long absolute paths.

### Less readable

```dockerfile
FROM python:3.12-slim

COPY requirements.txt /usr/src/app/requirements.txt

RUN pip install --no-cache-dir -r /usr/src/app/requirements.txt

COPY . /usr/src/app/

CMD ["python", "/usr/src/app/main.py"]
```

### Better

```dockerfile
FROM python:3.12-slim

WORKDIR /usr/src/app

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "main.py"]
```

This version is shorter, easier to read, and easier to maintain.

The relative paths are resolved against the current working directory.

---

## 7. Run Containers as a Non-Root User

By default, processes inside a container generally run as `root` unless another user is configured.

Running an application as root increases the potential impact of a security vulnerability or application compromise.

Whenever possible, create and use a dedicated non-root user.

For example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN groupadd --system appgroup && \
    useradd --system --gid appgroup appuser

COPY --chown=appuser:appgroup . .

USER appuser

CMD ["python", "main.py"]
```

Let's understand the important instructions:

- `groupadd` creates a system group.
- `useradd` creates a system user associated with that group.
- `COPY --chown` assigns ownership of the copied files.
- `USER appuser` makes subsequent instructions and the default runtime process use this user.

**Important:** The application must have permission to access the files and directories it needs. Some applications also need writable directories for temporary files, uploads, logs, or caches.

Do not assume that changing the user alone is sufficient. Test the container under the intended user.

---

## 8. Do Not Store Secrets in Dockerfiles

Never hardcode sensitive information directly into a Dockerfile.

### Bad practice

```dockerfile
FROM node:22-slim

ENV DATABASE_PASSWORD=my-secret-password
ENV API_KEY=123456789abcdef

WORKDIR /app
```

This is dangerous because environment variables defined in an image can be inspected through image metadata.

Secrets can also accidentally end up in image layers, build logs, source control, or other build artifacts.

### Better practice: Supply runtime configuration separately

For example:

```bash
docker run -e DATABASE_PASSWORD=my-password my-app
```

For multiple variables, you can use an environment file:

```bash
docker run --env-file .env my-app
```

Make sure sensitive files such as `.env` are excluded from the build context when they are not required.

### What about build-time secrets?

Sometimes a build process needs credentials to download private dependencies or access a private repository.

With BuildKit, you can use secret mounts instead of embedding credentials in image layers.

For example:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:3.21

RUN --mount=type=secret,id=mytoken \
    TOKEN="$(cat /run/secrets/mytoken)" && \
    echo "Using a secret during this build"
```

Build the image with:

```bash
docker build \
    --secret id=mytoken,src=./mytoken.txt \
    -t my-app .
```

The secret is mounted temporarily for that build instruction rather than being copied into the resulting image filesystem.

Never print the secret in build logs or write it into a persistent image layer.

---

## 9. Use Multi-Stage Builds

Multi-stage builds allow you to use multiple `FROM` instructions in one Dockerfile.

They are particularly useful when an application needs compilers, development dependencies, or build tools that are not required at runtime.

The idea is simple:

- The first stage builds the application.
- The final stage contains only what is needed to run it.

### Example: Building a Go application

```dockerfile
# Build stage
FROM golang:1.25 AS builder

WORKDIR /app

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -o /app/server .

# Runtime stage
FROM alpine:3.21

WORKDIR /app

COPY --from=builder /app/server ./server

USER 10001

CMD ["./server"]
```

### Understanding the example

**Build stage:**

```dockerfile
FROM golang:1.25 AS builder
```

This creates a build stage named `builder`.

It contains the Go toolchain and the dependencies needed to compile the application.

```dockerfile
RUN go mod download
```

Downloads the Go module dependencies.

```dockerfile
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .
```

Compiles the application into a binary called `server`.

**Runtime stage:**

```dockerfile
FROM alpine:3.21
```

Starts a new stage using Alpine as the base image.

```dockerfile
COPY --from=builder /app/server ./server
```

Copies only the compiled binary from the previous stage.

The final image does not need to contain the Go compiler or the entire build environment.

### Benefits of multi-stage builds

- Smaller final images.
- Fewer unnecessary tools in production.
- Reduced attack surface.
- Clear separation between building and running an application.

**Important:** This example assumes the application can run without additional runtime dependencies. If it uses CGO or external shared libraries, the final image must include the required libraries. Also, Alpine's musl environment and the binary's libc requirements must be compatible.

---

## 10. Use BuildKit Features When Appropriate

BuildKit is Docker's modern build backend. It provides advanced build features such as improved caching, parallel execution, secret mounts, and cache mounts.

One useful feature is the cache mount.

For example, when installing Python dependencies:

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt ./

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

COPY . .

CMD ["python", "main.py"]
```

The cache mount allows pip to reuse downloaded packages across builds.

The cache is maintained by the builder rather than being committed as part of the image layer.

This can make repeated builds faster, especially when dependencies have not changed.

**Note:** BuildKit cache mounts improve build performance, but they are not guaranteed to persist forever. A build should still work correctly when the cache is empty.

---

## 11. Use Clear and Predictable Commands

A good Dockerfile should be easy to understand.

Prefer explicit commands and avoid unnecessary complexity.

For example, prefer:

```dockerfile
CMD ["python", "main.py"]
```

over:

```dockerfile
CMD python main.py
```

The first example uses the **exec form**, while the second uses the **shell form**.

The exec form is generally preferred for application startup because it does not introduce an additional shell process by default.

This helps the application receive signals such as `SIGTERM` directly as the container's main process.

This is particularly important for graceful shutdown and process management.

Use shell form when shell features are genuinely required, such as variable expansion, pipes, or command chaining.

---

## 12. Use HEALTHCHECK When Appropriate

A container being in the `running` state does not necessarily mean that the application inside it is healthy.

Docker provides the `HEALTHCHECK` instruction to define a command that periodically checks whether the container's application is functioning correctly.

For example:

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s \
            --timeout=5s \
            --start-period=10s \
            --retries=3 \
    CMD wget -q --spider http://127.0.0.1/ || exit 1
```

Explanation:

- `--interval=30s`: Run the health check every 30 seconds.
- `--timeout=5s`: Consider the check failed if it takes longer than 5 seconds.
- `--start-period=10s`: Allow the application some time to start before counting failures.
- `--retries=3`: Mark the container as unhealthy after three consecutive failures.
- `CMD`: Defines the command used to test the application.

Docker records the health status as:

- `starting`
- `healthy`
- `unhealthy`

You can inspect the health status with:

```bash
docker ps
```

Or inspect the detailed health-check results:

```bash
docker inspect --format='{{json .State.Health}}' <container>
```

**Important:** A health check should verify actual application availability, not merely whether a process exists.

Also, Docker health status does not automatically restart an unhealthy container. Restart policies respond to container process termination, not simply to an `unhealthy` status.

---

## 13. Keep the Dockerfile Organized and Documented

A Dockerfile should follow a logical structure.

A common organization is:

1. Base image.
2. Environment variables.
3. Working directory.
4. System dependencies.
5. Application dependencies.
6. Application source code.
7. User configuration.
8. Runtime command.

For example:

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --system appuser && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 8000

CMD ["python", "main.py"]
```

This example demonstrates several of the practices covered in this chapter.

Comments can also help explain non-obvious decisions:

```dockerfile
# Install system dependencies required by the application
RUN apt-get update && ...
```

Avoid adding comments that simply repeat what the instruction already says.

---

## 14. Build and Test Your Dockerfile

Writing a Dockerfile is only part of the process. You should also verify that the resulting image behaves as expected.

### Build the image

```bash
docker build -t my-app .
```

### Inspect the image

```bash
docker image inspect my-app
```

### Check image size

```bash
docker image ls
```

### Inspect image history

```bash
docker history my-app
```

### Run a container

```bash
docker run --rm my-app
```

### Inspect container logs

```bash
docker logs <container>
```

### Inspect container configuration

```bash
docker inspect <container>
```

You should also test important runtime scenarios:

- Does the application start correctly?
- Does it listen on the expected port?
- Does it work with a non-root user?
- Does it receive the required environment variables?
- Does it shut down gracefully?
- Does it have access to the files and directories it needs?

---

## 15. Dockerfile Best Practices — Quick Checklist

Use this checklist when reviewing a Dockerfile:

### Image selection

- [ ] Choose an appropriate base image.
- [ ] Prefer minimal images when compatible with the application.
- [ ] Pin image versions or digests when reproducibility matters.

### Build efficiency

- [ ] Use a `.dockerignore` file.
- [ ] Avoid unnecessary packages and files.
- [ ] Combine related `RUN` operations.
- [ ] Remove temporary files and package indexes in the same layer where they were created.
- [ ] Organize instructions to take advantage of the build cache.
- [ ] Use BuildKit cache mounts when useful.

### Security

- [ ] Avoid running the application as root.
- [ ] Never hardcode secrets in the Dockerfile.
- [ ] Avoid copying unnecessary sensitive files into the image.
- [ ] Keep base images and dependencies updated.
- [ ] Use multi-stage builds to exclude unnecessary build tools from production images.

### Maintainability

- [ ] Use `WORKDIR` instead of repeatedly writing absolute paths.
- [ ] Prefer `COPY` for ordinary file copying.
- [ ] Prefer exec form for `CMD` when appropriate.
- [ ] Use meaningful environment variable names.
- [ ] Add useful labels.
- [ ] Keep instructions organized and readable.

### Testing

- [ ] Build the image successfully.
- [ ] Verify the image configuration.
- [ ] Test the container at runtime.
- [ ] Check logs and health status.
- [ ] Verify permissions and shutdown behavior.

---

## Conclusion

Writing good Dockerfiles requires more than knowing Docker instructions. It requires understanding how images are built, how layers and build caches work, how containers run processes, and how to apply security and optimization principles.

The most important principles to remember are:

1. Start with an appropriate base image.
2. Keep the build context small.
3. Optimize instructions and take advantage of build caching.
4. Separate build-time dependencies from runtime dependencies.
5. Run applications with the least privileges necessary.
6. Keep secrets out of images.
7. Test the resulting image, not just the Dockerfile.

A well-written Dockerfile makes applications easier to build, distribute, deploy, and maintain.

You can now challenge yourself with the following [exercises](./Practice.md).

---

<p align="right">
  <a href="../09-docker-images-and-docker-registry/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
