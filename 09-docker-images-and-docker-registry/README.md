# Docker Images & Docker Registry

So far, every image we built lived on our own machine. In this chapter, we will learn how to **share** images through a **registry**: how to name them, tag them, and push them.

> **Prerequisite:** a registry was introduced in the [Docker Architecture chapter](../02-docker-architecture/README.md#27-docker-registries) (Section 2.7). Here, we put it into practice.

---

## 1. Docker Images (Quick Recap)

In previous chapters, we already covered what you need to know about images. Let's recall the essentials before continuing.

### 1.1 Build time

Build time is the phase when Docker reads the Dockerfile instruction by instruction and turns it into an image:

```bash
docker build -t <image_name> -f <dockerfile> <build_context>
```

An image is made of **read-only layers**. Containers created from it add their own writable layer on top.

### 1.2 Layers: best practice tips

- Put the instructions that change rarely first (installing dependencies), and the ones that change often last (copying source code).
- Group related commands in a single `RUN` when it helps keep the image small (for example install and clean up in the same instruction).
- Avoid unnecessary instructions: they add layers and increase the image size.

| Goal            | What helps                                          | Why                                            |
| --------------- | --------------------------------------------------- | ---------------------------------------------- |
| Fast rebuilds   | Order instructions from least to most often changed | Docker can reuse the cached layers             |
| Smaller images  | Clean up in the same layer that creates the files   | Deleted files stay in earlier layers otherwise |
| Maintainability | Readable instructions                               | Easier debugging and edits                     |
| Layer reuse     | Common base images shared between your images       | Shared layers are stored and downloaded once   |

### 1.3 Runtime

Runtime is the execution phase. Docker creates a container from the image and runs its default command (the `CMD` defined in the Dockerfile).

---

## 2. Docker Registry

A **registry** is a service that stores and distributes images. Think of it as "GitHub for images": you push your images to it, and anyone with the right access can pull them.

**Docker Hub** is the default and most widely used registry. Others exist: GitHub Container Registry (GHCR), Amazon ECR, Google Artifact Registry, or a registry you host yourself.

### 2.1 Why push images to a registry?

An image on your laptop is useful only on your laptop. A registry lets you:

- **Share** an image with teammates or the public.
- **Deploy** on a server: the server simply runs `docker pull` (or `docker run`) with the image name, without needing your source code or your build tools.
- **Feed CI/CD pipelines:** a pipeline builds the image once, pushes it, and later stages or servers pull it.
- **Version** your application: each release is an image with its own tag.

### 2.2 Public and private repositories

An image name on a registry points to a **repository**, which holds the different versions (tags) of one image.

- A **public** repository can be pulled by anyone.
- A **private** repository requires authentication to pull. Docker Hub allows a limited number of private repositories on the free plan; check the current limits on the Docker Hub website.

Never push an image containing secrets or proprietary code to a public repository. As we saw in previous chapters, anything in the image, including `ENV` values, can be read by whoever pulls it.

---

## 3. Image Naming

Registries use a **naming convention** that helps with organization, versioning, and discovery:

```text
[REGISTRY_HOST[:PORT]/][NAMESPACE/]REPOSITORY[:TAG]
```

| Part            | Meaning                                                                                                                                                               |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `REGISTRY_HOST` | The registry's address. Optional for Docker Hub, because it defaults to `docker.io`. `:PORT` is used for registries on a non-standard port, such as `localhost:5000`. |
| `NAMESPACE`     | Your Docker Hub username, or an organization. Required for your own images.                                                                                           |
| `REPOSITORY`    | The name of the image or project.                                                                                                                                     |
| `TAG`           | The version or variant. Optional: defaults to `latest`.                                                                                                               |

Examples:

```text
nginx                                  → docker.io/library/nginx:latest
nginx:1.27-alpine                      → docker.io/library/nginx:1.27-alpine
myusername/myapp:1.0.0                 → docker.io/myusername/myapp:1.0.0
ghcr.io/myusername/myapp:1.0.0         → on GitHub Container Registry
localhost:5000/myapp:1.0.0             → on a local registry listening on port 5000
registry.mycorp.com/devops/myapp:1.0.0 → on a private company registry
```

**Official images** such as `nginx` or `ubuntu` live in a special namespace called `library`. Docker Hub lets you omit it, which is why `docker pull nginx` works without a username.

You can search Docker Hub from the terminal with `docker search nginx`, which also indicates which results are official images.

> **Naming rules:** repository names must be lowercase. A tag can contain letters, digits, underscores, periods, and dashes.

---

## 4. Tagging Images: `docker tag`

```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

`docker tag` adds an **additional name** (an alias) to an existing image. It does **not** copy the image and it does **not** rename it: the image keeps its original name and gets a second one, pointing to the same content.

```bash
docker tag python:3.13 my-python-app:latest
```

After this command, `python:3.13` and `my-python-app:latest` are two names for the same image:

```bash
docker images
```

Example output (simplified):

```text
IMAGE                  ID             DISK USAGE   CONTENT SIZE
python:3.13            4d6f1e2b9a10       1.1GB          300MB
my-python-app:latest   4d6f1e2b9a10       1.1GB          300MB
```

Notice the **same image ID**. No data was duplicated.

To really "rename" an image, create the new name and then remove the old one:

```bash
docker tag my-python-app:latest my-app:1.0.0
docker rmi my-python-app:latest
```

`docker rmi` only removes the **name** (`Untagged: ...`) as long as another name still points to the image. The image content itself is deleted only when its last name is removed.

### 4.1 Tagging for a registry

An image can only be pushed to a registry if its name contains the **destination**. This is the real purpose of `docker tag` in this chapter.

**Docker Hub:**

```bash
docker tag myapp myusername/myapp:1.0.0
```

The local image `myapp` also gets the name `myusername/myapp:1.0.0`: account `myusername`, repository `myapp`, tag `1.0.0`. No registry host is needed, because Docker Hub is the default.

**Another registry:**

```bash
docker tag myapp registry.mycorp.com/devops/myapp:1.0.0
```

The registry host is the first part of the name: this image is destined for `registry.mycorp.com`, under the namespace `devops`, repository `myapp`, tag `1.0.0`.

---

## 5. Authenticating: `docker login`

You must be logged in to push images (and to pull private ones).

```bash
docker login                  # Logs in to Docker Hub (the default registry)
docker login ghcr.io          # Logs in to another registry
docker login localhost:5000   # Logs in to a registry on a given host and port
```

When you run it, Docker asks for a username and a password.

### 5.1 Use an access token, not your password

On Docker Hub, create a **Personal Access Token** (in your account settings, under security) with the permissions you need (for example, read and write), and use it **instead of your account password**. A token can be limited to certain permissions, and you can revoke it at any time without changing your password.

### 5.2 Avoid typing secrets in the command line

Passing a password with `-p` on the command line leaves it in your shell history and in the process list. Prefer `--password-stdin`:

```bash
echo "$DOCKERHUB_TOKEN" | docker login -u myusername --password-stdin
```

Here, the token comes from an environment variable (or a file, or a CI secret), never written in the command itself.

### 5.3 Where are the credentials stored?

After a successful login, Docker stores credentials in `~/.docker/config.json`. Without a **credential helper** (a tool that uses your system's secure storage, such as the macOS Keychain), they are saved there **base64-encoded, which is not encryption**: anyone who can read the file can recover them.

Good habits:

- Protect your home directory and never commit `config.json`.
- Use a credential helper when your system provides one.
- In CI, use dedicated tokens stored as pipeline secrets, never your personal credentials.
- Log out on shared machines:

```bash
docker logout
```

---

## 6. Pushing Images: `docker push`

```bash
docker push [REGISTRY_HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]
```

`docker push` uploads a **tagged** image to a registry. It takes **one argument**: the full name of the image to push.

The sequence is always: **build, tag, login, push**.

```bash
docker build -t myapp .
docker tag myapp myusername/myapp:1.0.0
docker login
docker push myusername/myapp:1.0.0
```

> **Common mistake:** `docker push myapp myusername/myapp:1.0.0` is invalid, because `push` does not accept two arguments. It does not take a "source" and a "destination" like `cp`: the image name **is** the destination. This is why you tag first.

For a registry other than Docker Hub:

```bash
docker push registry.mycorp.com/devops/myapp:1.0.0
```

### 6.1 What does the output tell us?

Example output (simplified):

```text
The push refers to repository [docker.io/myusername/myapp]
5f70bf18a086: Pushed
8c1a7d3e1b20: Layer already exists
a3ed95caeb02: Mounted from library/alpine
1.0.0: digest: sha256:3b1f...c9e2 size: 736
```

- Docker pushes **layers**, not a single big file. Layers that the registry already has are not uploaded again (`Layer already exists`, or `Mounted from ...` for layers shared with another repository, such as the base image). This is why a second push of a slightly modified image is much faster than the first.
- The final line gives the **digest** of the image. As seen in the Basic Commands chapter, a digest identifies exactly one image, whereas a tag can later be moved to another one. You can pull by digest with `docker pull myusername/myapp@sha256:<digest>`.

### 6.2 Pushing several tags

The same image can carry several tags, which is how versions are usually published:

```bash
docker tag myapp myusername/myapp:1.0.0
docker tag myapp myusername/myapp:1.0
docker tag myapp myusername/myapp:latest

docker push --all-tags myusername/myapp
```

`--all-tags` (or `-a`) pushes every local tag of the repository. Since the three tags point to the same image, the layers are uploaded only once.

### 6.3 Tag good practices

- Use **specific version tags** (`1.0.0`) for anything you deploy. `latest` is just a tag: it does not guarantee "the newest", and it changes meaning over time, which makes deployments hard to reproduce.
- Remember that tags are **mutable**: someone can push a different image under the same tag. For maximum reproducibility, pin by digest.

---

## 7. Pulling Your Image Back

Once pushed, the image can be pulled from any machine that can reach the registry (and is authenticated, for a private repository):

```bash
docker pull myusername/myapp:1.0.0
docker run --rm myusername/myapp:1.0.0
```

As we saw in the Basic Commands chapter, `docker run` pulls the image automatically if it is not available locally.

> **Docker Hub pull limits:** Docker Hub applies rate limits to image pulls by anonymous and free users. If you hit them (for example on a shared network or in CI), authenticating with `docker login` raises your limit.

---

## 8. Other Registries

The workflow is the same everywhere: **tag with the registry host in the name, log in, push.**

**GitHub Container Registry (GHCR):**

```bash
echo "$GITHUB_TOKEN" | docker login ghcr.io -u myusername --password-stdin
docker tag myapp ghcr.io/myusername/myapp:1.0.0
docker push ghcr.io/myusername/myapp:1.0.0
```

The token is a GitHub personal access token with the permission to write packages. Names must be lowercase. Packages are private by default, and the `org.opencontainers.image.source` label (Part 3) links the image to its repository.

**Amazon ECR:** the login uses a temporary password generated by the AWS CLI:

```bash
aws ecr get-login-password --region <region> \
  | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

Then you tag and push with the long ECR repository name.

### 8.1 A note about CPU architectures

An image is built for a CPU architecture. An image built on an Apple Silicon Mac (ARM) will not run as-is on a typical x86 server, and vice versa. To publish an image that works on both, build for several platforms with `buildx`:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t myusername/myapp:1.0.0 --push .
```

This is why Docker Hub pages list the "supported architectures" of an image. We will not go further here.

---

## 9. Lab

### 9.1 Create a small image

Create a directory with this `Dockerfile`:

```dockerfile
FROM alpine:3.20

LABEL org.opencontainers.image.title="registry-demo"

CMD ["echo", "Hello from an image pulled from a registry!"]
```

Build it and check it runs:

```bash
docker build -t myapp .
docker run --rm myapp
```

### 9.2 One image, two names

```bash
docker tag myapp myapp:1.0.0
docker images myapp
```

**Question:** how many lines do you see, and what do they have in common?

<details>
<summary>Answer</summary>

Two lines (`myapp:latest` and `myapp:1.0.0`), with the **same image ID**. `docker tag` only added a name.

</details>

### 9.3 Run a local registry

You do not need an account to practice the whole cycle: Docker provides an official `registry` image.

```bash
docker run -d -p 5000:5000 --name registry -v registry-data:/var/lib/registry registry:2
```

- `-p 5000:5000` publishes the registry on port 5000 of your machine.
- `-v registry-data:/var/lib/registry` stores the pushed images in a volume (we will study volumes later), so they survive if the registry container is removed.

> **macOS note:** port 5000 may already be used by the system (AirPlay Receiver). In that case, publish another port, for example `-p 5001:5000`, and use `localhost:5001` everywhere below.

Docker accepts registries on `localhost` without extra configuration.

### 9.4 Tag and push

```bash
docker tag myapp localhost:5000/myapp:1.0.0
docker push localhost:5000/myapp:1.0.0
```

Observe the output: layers are `Pushed`, and the digest is displayed at the end.

Ask the registry what it contains, through its HTTP API:

```bash
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/myapp/tags/list
```

The first command lists the repositories, and the second the tags of `myapp`.

### 9.5 Delete locally, then pull back

Remove every local name of the image:

```bash
docker rmi localhost:5000/myapp:1.0.0 myapp:1.0.0 myapp:latest
docker images myapp
```

The image is gone from your machine, but it still exists in the registry. Pull it back and run it:

```bash
docker pull localhost:5000/myapp:1.0.0
docker run --rm localhost:5000/myapp:1.0.0
```

You should see `Hello from an image pulled from a registry!`: the image came from the registry, not from your local build.

### 9.6 Layers already exist

Push the same image under a new tag:

```bash
docker tag localhost:5000/myapp:1.0.0 localhost:5000/myapp:1.1.0
docker push localhost:5000/myapp:1.1.0
```

**Question:** what does the output say about the layers, and why?

<details>
<summary>Answer</summary>

The layers are reported as `Layer already exists`, because the registry already has them from the first push. Only the new tag (a small manifest) is created.

</details>

### 9.7 (Optional) Push to Docker Hub

If you have a Docker Hub account and an access token:

```bash
echo "$DOCKERHUB_TOKEN" | docker login -u <your-username> --password-stdin
docker tag myapp <your-username>/registry-demo:1.0.0
docker push <your-username>/registry-demo:1.0.0
```

Then check your repository on the Docker Hub website, remove the local image, and run it directly from its Docker Hub name:

```bash
docker rmi <your-username>/registry-demo:1.0.0
docker run --rm <your-username>/registry-demo:1.0.0
```

Do not forget to log out if you are on a shared machine:

```bash
docker logout
```

### 9.8 Clean up

```bash
docker rm -f registry
docker volume rm registry-data
docker rmi myapp localhost:5000/myapp:1.0.0 localhost:5000/myapp:1.1.0 2>/dev/null
```

---

## 10. Conclusion

In this chapter, we learned how to share images through a registry.

**Key takeaways:**

- A **registry** stores and distributes images. Docker Hub is the default; GHCR, ECR, and self-hosted registries work the same way.
- An image name follows `[REGISTRY_HOST[:PORT]/][NAMESPACE/]REPOSITORY[:TAG]`. The tag defaults to `latest`.
- `docker tag` adds another **name** to an image: it neither copies nor renames it. The name must contain the destination registry and namespace before you push.
- `docker login` authenticates you. Use an **access token** with `--password-stdin`, and remember that stored credentials are only base64-encoded.
- `docker push` takes **one argument**, the full image name. The workflow is: build, tag, login, push.
- Only the **layers** the registry does not already have are uploaded. The **digest** identifies exactly one image; tags are mutable.
- Prefer specific version tags to `latest` for anything you deploy.

---

<p align="right">
  <a href="../10-docker-networking/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
