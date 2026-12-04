# Practice — Build, Inspect, and Run a Production-Ready Container

## Goal

In this capstone, you will build a small Go HTTP service, package it with a multi-stage Dockerfile, and operate the resulting image and container. The exercise brings together the course topics: images and containers, the Docker client/daemon/registry model, common Docker commands, build contexts, Dockerfile instructions, layers and cache, configuration, ports, labels, health checks, non-root execution, and multi-stage builds.

Work in a new directory named `capstone-service/`. Do not change the course files. You will create the application files and Docker-related files inside this new directory.

> The application is intentionally small. Spend your effort on the build, image, and container lifecycle rather than adding a framework.

## Scenario

Your team needs a tiny internal service called **Course Status**. It must:

- Listen on port `8080` inside the container.
- Return a plain-text greeting at `/` that includes the service name and the configured environment.
- Return HTTP `200` and the text `ok` at `/health`.
- Read its service name and environment from `APP_NAME` and `APP_ENV`, with useful defaults when either variable is absent.
- Run as a non-root user in the final image.
- Be built in a builder stage, with only the compiled program copied into the runtime stage.
- Expose port `8080` as image metadata and include a meaningful health check.

Choose a Go version tag and a small, compatible runtime base image. Pin both with explicit version tags; explain why an unqualified `latest` tag would be a weaker choice. The final image must not contain the Go compiler or source tree.

## Part 1 — Prepare the project and build context

1. Create `capstone-service/` with this initial structure:

   ```text
   capstone-service/
   ├── Dockerfile
   ├── .dockerignore
   ├── go.mod
   ├── go.sum                 # created by Go tooling if needed
   ├── main.go
   ├── README.md              # your brief run notes
   └── notes/
       └── build-context.txt  # any harmless note for your context experiment
   ```

2. Write the Go service described in the scenario. Use the standard library. Make the port configurable only if you can do so without losing the required default of `8080`.

3. Create a `.dockerignore`. Exclude at least `.git`, local build outputs, editor/OS files, and `.env` files. Do not exclude files the Dockerfile needs to build the service.

4. Before building, write down the intended build context and identify which files should be sent to the builder. Remember: the final argument to `docker build` is the context; `COPY` sources are resolved from its root, not from the Dockerfile's directory.

5. Build once with a deliberately broad context, then improve the `.dockerignore` and rebuild. Record the context sizes or builder messages you observe. Do not put real credentials or personal data in the experiment.

## Part 2 — Write the multi-stage Dockerfile

Create a Dockerfile that satisfies all of the following requirements:

### Builder stage

- Start from a version-pinned Go image and name the stage `builder`.
- Set a clear working directory with `WORKDIR`.
- Copy `go.mod` and `go.sum` first, then download modules. If the project has no dependencies and therefore no `go.sum`, adapt the copy step sensibly and explain your choice in your notes.
- Use a BuildKit cache mount for the Go module cache, if supported by your Docker builder.
- Copy the application source only after the dependency step, so a source-only edit can reuse the dependency layer.
- Compile a Linux executable named `course-status`.

### Runtime stage

- Start a fresh, version-pinned, small runtime image that is compatible with the executable.
- Set `/app` as the working directory.
- Copy only the compiled executable from `builder`.
- Configure a dedicated non-root user. Make sure that user can execute the binary.
- Set sensible default `APP_NAME` and `APP_ENV` values with `ENV`; do not put secrets in the Dockerfile or image.
- Add OCI title, description, and version labels. Use values that describe this image.
- Declare `EXPOSE 8080`.
- Add a health check that requests the application's `/health` endpoint and fails when the request fails. Ensure the chosen runtime image actually provides the command used by the health check.
- Use the exec form of `CMD` to start the service.

Organize the instructions in a readable order. Combine related package-install operations into one `RUN` when applicable, and clean temporary package indexes in that same instruction. Avoid adding packages to the runtime image unless they are necessary to run the app or its health check.

## Part 3 — Build and review the image

1. Build the image from the project directory and tag it `course-status:1.0`.
2. Build it a second time without changing any files. Note which steps are cached.
3. Change only the greeting or another line in `main.go`, then rebuild. Identify which steps rerun and which remain cached. Explain why the dependency-download step should remain cached.
4. Inspect the image and record:
   - Its size.
   - Its labels.
   - Its exposed ports.
   - Its configured environment variables, working directory, and command.
5. Use `docker history` to inspect the image layers. Explain what the builder stage contributes to the final image and why its compiler is absent from the final image.
6. Compare the final image size with the builder image or another reasonable development image. Explain the trade-off between image size, compatibility, and convenience. Do not claim that the smallest possible image is automatically the best image.

Useful command families from the course include `docker build`, `docker images`, `docker image inspect`, `docker history`, and `docker inspect --format ...`.

## Part 4 — Run and operate the service

1. Start a detached container named `course-status-test`, publishing host port `8080` to container port `8080`.
2. Override `APP_ENV` at runtime to `practice`. Keep `APP_NAME` at its image default for this first run.
3. From the host, request `/` and `/health` using a tool available on your machine. Record the response codes and bodies.
4. Use `docker ps` to inspect the running container. After the health check has had time to run, find its health status. Use `docker inspect` to inspect the health-check details and the effective environment/port configuration.
5. Read the container logs. Then use `docker exec` to inspect the running process or the files in `/app`. Explain how this differs from reading logs.
6. Start a second temporary container with different values for both `APP_NAME` and `APP_ENV`. Confirm that runtime environment values override the image defaults, and let this container remove itself when it exits.
7. Try passing a command after the image name to override the default `CMD`. Observe what happens to the service and explain the difference between build-time `RUN` and runtime `CMD`.
8. Confirm that the application process runs as a non-root user. Record how you checked it and why this reduces risk.
9. Stop the named container gracefully, confirm it appears in `docker ps -a`, then remove it. Explain the difference between stopping and removing a container.

> `EXPOSE` documents a container port; it does not publish the port on the host. Host access in this exercise comes from the `-p` option to `docker run`.

## Part 5 — Troubleshooting drills

For each issue, predict the likely cause before changing anything. Then reproduce or reason through it, fix it, and record the evidence.

1. **Container exits immediately:** run an image whose command prints a message and exits. Find it with `docker ps -a`, inspect its status, and explain why a stopped container is absent from plain `docker ps`.
2. **Host cannot reach the service:** start the service without publishing a port, then try the host request. Explain the roles of `EXPOSE` and `-p`, and correct the run command.
3. **Dependency install runs again after a source edit:** temporarily put `COPY . .` before the dependency download. Rebuild after a source edit, observe the cache behavior, then restore the better ordering.
4. **A file cannot be copied:** try to copy a file from outside the build context. Explain why the builder cannot access it and move/copy the required input into the context instead.
5. **A secret appears in image configuration:** do not use a real secret. Demonstrate with a clearly fake value why hardcoding a secret with `ENV` is unsafe, inspect the image metadata, then remove the value from the Dockerfile. Describe how runtime configuration can be provided separately.
6. **Health status is unhealthy:** temporarily break the health-check path or command. Inspect the health-check output, fix it, rebuild, and confirm the service becomes healthy.

Do not leave the intentionally broken Dockerfile or image as your final version.

## Part 6 — Cleanup and explain your decisions

1. Stop and remove all containers created for this capstone. Remove temporary images that are no longer needed. Use `docker ps -a` and `docker images` to confirm what remains before deleting anything.
2. Keep the final `course-status:1.0` image available for your review, unless you prefer to remove it after recording its details.
3. Complete the following review in `capstone-service/README.md`:
   - Draw or describe the path from Dockerfile to image to container, naming the client, daemon/host, and registry where relevant.
   - List the exact commands you used to build, run, inspect, view logs, execute a command, stop, and remove the container.
   - Explain your base-image choices, version tags, `.dockerignore` rules, layer/cache ordering, multi-stage boundary, non-root user, labels, `ENV` defaults, runtime overrides, `EXPOSE`, published port, health check, and exec-form `CMD`.
   - State what changes when you run `docker run --rm ...` and what does not change when a container is removed (the image remains until separately removed).
   - Note one trade-off or limitation in your design and one improvement you would make before using the service in production.

## Definition of done

- [ ] The service responds correctly at `/` and `/health`.
- [ ] The final image builds from the intended, reasonably small context.
- [ ] A second build demonstrates cache reuse, and a source-only edit does not unnecessarily reinstall dependencies.
- [ ] The final image contains the executable but not the Go toolchain or source tree.
- [ ] The runtime process uses a non-root identity.
- [ ] Image labels, environment defaults, working directory, command, and exposed port are inspectable.
- [ ] Runtime environment overrides work without storing secrets in the image.
- [ ] The container can be reached through a published host port and reports a healthy status.
- [ ] You can explain the difference between images and containers, `RUN` and `CMD`, `EXPOSE` and `-p`, `docker stop` and `docker rm`, and `docker logs` and `docker exec`.
- [ ] The README contains the commands, observations, and explanations requested above.
- [ ] Temporary containers and experimental artifacts have been cleaned up.
