# Dockerfiles — Part 1

## 1. VS Code Setup & Docker Extension

Using an IDE to write and manage Dockerfiles makes development more convenient. In this course, we will use [Visual Studio Code](https://code.visualstudio.com/download).

You are free to use any other IDE or text editor you prefer.

After installing VS Code, install the official [Docker DX extension](https://marketplace.visualstudio.com/items?itemName=docker.docker).

This extension provides useful features such as Dockerfile syntax highlighting, IntelliSense, and integration with Docker commands and resources.

> **Note :** COPY and ADD will be used in this chapter for some examples but will be explained in detail in the next one

---

## 2. Dockerfile

A **Dockerfile** is a text file containing a set of instructions that Docker uses to build a container image.

These instructions describe how to create the image, including:

- The base image to use.
- The software and dependencies to install.
- The commands to execute during the build.
- The default command to run when a container starts.

Here is an example of a simple Dockerfile:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

CMD ["echo", "Hello from a simple Dockerfile"]
```

Docker can automatically build images by reading the instructions contained in a Dockerfile.

The command used for this operation is:

```bash
docker build
```

A Dockerfile is therefore a way to automate image creation instead of manually configuring an environment every time.

---

## 3. Dockerfile Structure

### 3.1. FROM

```dockerfile
FROM <image>[:tag]
```

The `FROM` instruction specifies the **base image** on which the new image will be built.

It is generally the first instruction in a Dockerfile, and the subsequent build instructions operate on the filesystem and configuration provided by that base image.

For example:

```dockerfile
FROM ubuntu:24.04
```

This tells Docker to use the Ubuntu 24.04 image as the starting point for building our custom image.

If no tag is specified, Docker uses the `latest` tag by default:

```dockerfile
FROM ubuntu
```

You can also use lightweight images such as Alpine when they are appropriate for your application.

```dockerfile
FROM alpine:latest
```

> **Note about `latest`:** `latest` is just a tag name chosen by the image maintainer. It does not guarantee that you get the most recent version, and it can point to a different image tomorrow than it does today. For reproducible builds, prefer an explicit version such as `ubuntu:24.04` or `alpine:3.20`. In this chapter we sometimes use `latest` to keep the examples short.

### 3.2. Docker Image Layers

Docker images are built using a series of layers.

A layer represents a set of filesystem changes introduced during the image build process. These layers are stacked on top of one another to form the final image.

![Docker Image Layers](assets/layers.png "Docker Image Layers")

Each instruction does not necessarily create a filesystem layer. For example:

- `RUN` generally creates a new filesystem layer.
- `COPY` and `ADD` create filesystem layers.
- `FROM` establishes the base image.
- `CMD`, `ENV`, and `LABEL` modify image configuration rather than creating ordinary filesystem layers.

**Why does Docker use layers?**

One important reason is **build caching**.

When you rebuild an image, Docker can reuse previously built layers if the relevant instructions and their dependencies have not changed.

For example, imagine this Dockerfile:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y vim

CMD ["echo", "Hello from Docker"]
```

If you modify only the `CMD` instruction, Docker can generally reuse the layers produced by the two `RUN` instructions.

However, if you modify an earlier instruction, Docker may need to rebuild that instruction and the subsequent dependent instructions.

This makes image builds faster and avoids repeating unnecessary operations.

### 3.3. RUN

```dockerfile
RUN <command>
```

The `RUN` instruction executes commands **during the image build process**.

It is commonly used to install packages, configure the environment, create directories, and perform other setup operations.

For example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y vim
```

Here, Docker executes two separate `RUN` instructions:

1. Updates the package lists.
2. Installs Vim.

Each `RUN` instruction generally creates a new filesystem layer.

You can also combine multiple commands into a single `RUN` instruction using `&&`:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y \
    vim \
    git
```

This executes the commands in sequence and creates one filesystem layer for the combined operation.

**Why is this often recommended?**

1. **Correct caching.** It is particularly important to combine `apt-get update` and `apt-get install` in the same instruction. Otherwise, Docker might reuse a cached package-list layer while installing packages using outdated information.

2. **Smaller images.** Combining commands lets you clean up temporary files in the same layer that created them:

```dockerfile
RUN apt-get update && apt-get install -y \
    vim \
    git \
    && rm -rf /var/lib/apt/lists/*
```

**Why must the cleanup be in the same `RUN`?** Layers are stacked and never modified afterwards. If you download files in one layer and delete them in a later layer, the files are hidden from the final filesystem, but they still exist in the earlier layer and still count toward the image size. Cleanup only saves space when it happens in the same layer as the files it removes.

```dockerfile
# Does NOT reduce image size: the package lists remain in the first layer
RUN apt-get update
RUN rm -rf /var/lib/apt/lists/*
```

However, combining commands is not always mandatory. Separate instructions can sometimes improve readability or make caching more effective. The important thing is to understand the trade-offs.

### 3.4. Inspecting Image Layers: `docker history`

```bash
docker history <image>
```

The `docker history` command displays the history of an image, including the commands that contributed to its creation and the reported size of each layer.

For example:

```bash
docker history ubuntu:24.04
```

This is useful for understanding how an image was built and identifying instructions that contribute significantly to its size.

> **Note:** Docker normally displays the most recent history entries first. The output may contain `<missing>` image IDs because not every historical layer has a separately displayed image ID. Also, the displayed history is not necessarily a one-to-one representation of every Dockerfile instruction or filesystem layer.

### 3.5. CMD

```dockerfile
CMD ["executable", "param1", "param2"]
```

The `CMD` instruction specifies the default command that Docker executes when a container is started.

For example:

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello from the container"]
```

When you start a container from this image:

```bash
docker run my-image
```

Docker executes:

```bash
echo "Hello from the container"
```

The output will be:

```text
Hello from the container
```

**Important points about CMD:**

- `CMD` is executed when the container starts, not when the image is built.
- A Dockerfile should generally contain only one effective `CMD` instruction.
- If multiple `CMD` instructions are present, only the last one takes effect.
- The default command can be overridden when starting a container.

For example:

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello from the container"]
```

You can override the default command with:

```bash
docker run my-image echo "Custom command"
```

The container will execute the command provided at runtime instead of the default `CMD`.

**Exec form vs shell form**

There are two common ways to write `CMD` (and `RUN`).

Exec form:

```dockerfile
CMD ["echo", "Hello from Docker"]
```

Shell form:

```dockerfile
CMD echo "Hello from Docker"
```

With the shell form, Docker wraps your command in a shell: it actually runs `/bin/sh -c "echo Hello from Docker"`. With the exec form, Docker runs the executable directly, without a shell in between.

The exec form is generally recommended for `CMD` because the process you specify becomes the main process of the container. This distinction becomes especially important when dealing with signals (for example, stopping a container cleanly with `docker stop`) and process management inside containers.

You will see the shell form in action in Section 6: `docker history` shows our `RUN` instructions as `RUN /bin/sh -c ...`.

### 3.6. CMD vs RUN

| CMD                                           | RUN                                              |
| --------------------------------------------- | ------------------------------------------------ |
| Executes when the container starts.           | Executes during the image build.                 |
| Defines the default command for a container.  | Performs setup operations during image creation. |
| Does not create a filesystem layer by itself. | Generally creates a filesystem layer.            |
| Can be overridden when starting a container.  | Its effects are incorporated into the image.     |

**Remember:** `RUN` prepares the image; `CMD` defines what happens by default when a container starts.

### 3.7. LABEL

```dockerfile
LABEL <key>="<value>"
```

The `LABEL` instruction adds metadata to an image, such as the maintainer, a description, or a version. Like `CMD`, it modifies the image configuration and does not add files to the filesystem.

For example:

```dockerfile
LABEL maintainer="John Doe"
```

> **Note:** `MAINTAINER` was traditionally used to specify the image maintainer, but it is deprecated. Use the `LABEL` instruction instead.

You can display the labels of an image with:

```bash
docker inspect --format '{{json .Config.Labels}}' <image>
```

---

## 4. Docker Build

The `docker build` command builds an image from a Dockerfile and a build context.

General syntax:

```bash
docker build [OPTIONS] PATH | URL | -
```

Let's understand the important elements.

- **OPTIONS:** Flags used to customize the build (for example `-t` to name the image, `-f` to choose the Dockerfile).
- **PATH / URL / -:** Defines the **build context**. This is the last argument of the command.
- **Dockerfile:** By default, Docker looks for a file named `Dockerfile` at the root of the build context. You can specify another Dockerfile using the `-f` option.

### 4.1. What Is the Build Context?

When you run `docker build`, the builder does not have access to your whole disk. You give it **one directory**, called the **build context**, and the builder can only see the files inside that directory.

A good way to picture it: Docker packs the content of that directory into a box and sends the box to the builder. During the build, `COPY` and `ADD` can only take files **out of that box**.

```bash
docker build -t myapp .
```

In this command, the final `.` is **not** the Dockerfile. It is the build context: "the current directory and everything inside it".

```text
Your machine                              Builder
-------------                             -----------------
my-project/          ── sent ──►          [ build context ]
├── Dockerfile                            Dockerfile
├── app.py                                app.py
└── requirements.txt                      requirements.txt
```

Two consequences follow:

1. Paths in `COPY` and `ADD` are **relative to the root of the build context**, not to your current shell location and not to the Dockerfile location.
2. You **cannot reach outside** the build context. An instruction like this fails, because `secret.txt` is not in the box:

```dockerfile
COPY ../secret.txt /app/
```

### 4.2. Two Separate Questions

Every `docker build` command answers two independent questions:

| Question                                 | Answered by                       | Default                                              |
| ---------------------------------------- | --------------------------------- | ---------------------------------------------------- |
| Which **files** can the build use?       | The build context (last argument) | None, you must always provide it                     |
| Which **instructions** should it follow? | The Dockerfile                    | A file named `Dockerfile` at the root of the context |

Most of the time, both answers point to the same directory, which is why beginners often think they are the same thing. They are not, and Docker lets you set them separately.

Let's look at three cases, from the most common to the least common.

### 4.3. Case 1: Dockerfile at the Root of the Context (Default)

```text
my-project/
├── Dockerfile
└── app.py
```

```bash
cd my-project
docker build -t myapp .
```

- Context: `my-project/` (the `.`).
- Dockerfile: not specified, so Docker uses `my-project/Dockerfile`.
- `COPY app.py /app/` reads `my-project/app.py`.

### 4.4. Case 2: A Dockerfile with a Different Name

Docker does not care about the name of the Dockerfile. As long as the file contains valid Dockerfile instructions, it can be called `Dockerfile.dev`, `build.docker`, or even `test.txt`. You just need to tell Docker where it is with `-f`:

```text
my-project/
├── Dockerfile
├── Dockerfile.dev
└── app.py
```

```bash
cd my-project
docker build -f Dockerfile.dev -t myapp:dev .
```

- Context: still `my-project/`.
- Dockerfile: `Dockerfile.dev` instead of `Dockerfile`.

> **Important:** the path given to `-f` is relative to the directory **where you run the command**, not relative to the build context.

### 4.5. Case 3: Dockerfile and Context in Different Directories

Now consider this layout:

```text
/home/ubuntu/
├── apps/
│   └── imagefiles/
│       └── test.txt          ← the Dockerfile (the instructions)
└── build/
    └── contextfiles/
        └── app1/             ← the build context (the files)
            ├── app.py
            └── config.yml
```

The content of `test.txt` is:

```dockerfile
FROM python:3.12-slim

COPY app.py /app/
COPY config.yml /app/

CMD ["python", "/app/app.py"]
```

We build the image with:

```bash
docker build \
    -f /home/ubuntu/apps/imagefiles/test.txt \
    -t image3 \
    /home/ubuntu/build/contextfiles/app1
```

Here is what happens, step by step:

1. Docker reads the **instructions** from `/home/ubuntu/apps/imagefiles/test.txt` (the `-f` option).
2. Docker sends the **content** of `/home/ubuntu/build/contextfiles/app1` to the builder (the last argument).
3. When the builder reaches `COPY app.py /app/`, it looks for `app.py` **at the root of the context**, so it reads:

```text
/home/ubuntu/build/contextfiles/app1/app.py
```

4. The resulting image is tagged `image3`.

The Dockerfile lives in one directory, the files live in another, and the build works fine.

**What if `app.py` were next to the Dockerfile instead?**

Suppose `app.py` were in `/home/ubuntu/apps/imagefiles/`, next to `test.txt`, and not in `app1/`. The build would **fail**, with an error similar to:

```text
ERROR: failed to solve: failed to compute cache key: ... "/app.py": not found
```

Docker never looks for files in the directory containing the Dockerfile. It only looks in the build context. When you see a `not found` error on a `COPY` instruction, the first thing to check is: **is this file really inside the build context?**

**The same command with relative paths**

If you run the command from `/home/ubuntu`, you can write:

```bash
cd /home/ubuntu
docker build -f apps/imagefiles/test.txt -t image3 build/contextfiles/app1
```

Both paths are resolved from `/home/ubuntu`, the directory where the command is executed.

### 4.6. When Is This Useful in Practice?

Separating the Dockerfile from the context is common in real projects that keep their Dockerfiles in a dedicated folder:

```text
my-project/
├── docker/
│   ├── Dockerfile.dev
│   └── Dockerfile.prod
├── src/
└── package.json
```

To build the production image, run the command from `my-project/`:

```bash
cd my-project
docker build -f docker/Dockerfile.prod -t myapp:prod .
```

- The Dockerfile is in `docker/`.
- The context is `my-project/` (the `.`), so instructions like `COPY package.json ./` and `COPY src/ ./src/` work.

A very common mistake is to write:

```bash
docker build -t myapp:prod docker/
```

Here the context becomes `docker/`. Docker would look for a file named `Dockerfile` in `docker/` (which does not exist), and even with `-f`, the builder could not see `src/` or `package.json`, because they are outside the box.

### 4.7. Why Does the Size of the Build Context Matter?

Everything in the build context is sent to the builder. Sending a large build context can make image builds slower and less efficient.

For example, if your project directory contains:

```text
my-project/
├── Dockerfile
├── package.json
├── src/
├── node_modules/
├── .git/
└── README.md
```

You probably do not need to send `node_modules` or `.git` to the Docker builder.

You can use a `.dockerignore` file to exclude unnecessary files:

```text
node_modules
.git
.env
*.log
```

> **Where to put `.dockerignore`:** at the **root of the build context**, not necessarily next to the Dockerfile. In Case 3 above, it would go in `/home/ubuntu/build/contextfiles/app1/`, not in `/home/ubuntu/apps/imagefiles/`. (Docker also supports a Dockerfile-specific ignore file placed next to the Dockerfile, named after it, such as `Dockerfile.prod.dockerignore`. It takes precedence over the one at the context root.)

This helps reduce the amount of data sent to the builder and prevents unnecessary files from being included in the build context.

Be careful with sensitive files such as `.env`: excluding them from the build context is important, but secrets should also be handled using appropriate build secrets or runtime configuration rather than copied into the image.

**Key takeaways:**

- The **last argument** of `docker build` is the build context: the only files the build can use.
- `-f` chooses the Dockerfile: the instructions. It can be anywhere and have any name.
- `COPY` and `ADD` paths are always relative to the root of the build context.
- `.dockerignore` goes at the root of the build context.

---

## 5. Dockerfile Practice

We will now build our first custom Docker image.

You can create a Dockerfile using [Nano](https://www.nano-editor.org/), [Vim](https://www.vim.org/), VS Code, or any other editor you prefer.

For this first example, we will use Alpine as our base image.

### 5.1. Create the First Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello, World!"]
```

Build the image:

```bash
docker build -t image1 .
```

This command builds an image named `image1` using the Dockerfile in the current directory, with the current directory as the build context.

After the build is complete, verify that the image exists:

```bash
docker images
```

Example output:

```text
IMAGE           ID             DISK USAGE   CONTENT SIZE   EXTRA
image1:latest   13de074f6821       12.9MB         3.86MB
```

The exact values and columns may vary depending on your Docker version and image store.

### 5.2. Inspect the Alpine Image Layers

Before inspecting our custom image, let's look at the history of its base image.

Download Alpine:

```bash
docker pull alpine
```

Display its history:

```bash
docker history alpine
```

Example output:

```text
IMAGE          CREATED       CREATED BY                                      SIZE      COMMENT
f59abe656b69   3 weeks ago   CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago   ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…   9.09MB    buildkit.dockerfile.v0
```

Let's briefly understand this output.

- **IMAGE:** The image or layer identifier. Some entries display `<missing>` because Docker does not expose a separate image ID for every historical layer.
- **CREATED:** When the history entry was created.
- **CREATED BY:** The instruction or operation that produced the entry.
- **SIZE:** The reported size associated with that entry.
- **COMMENT:** Additional information about how the entry was created.

In this example:

1. The `ADD` entry introduces the Alpine root filesystem.
2. The `CMD` entry defines `/bin/sh` as the default command.

The `CMD` instruction changes image configuration, so its reported filesystem size is `0B`.

### 5.3. Compare Alpine with Our Custom Image

Now inspect the history of our custom image:

```bash
docker history image1
```

Example output:

```text
IMAGE          CREATED              CREATED BY                                      SIZE      COMMENT
13de074f6821   About a minute ago   CMD ["echo" "Hello, World!"]                    0B        buildkit.dockerfile.v0
<missing>      3 weeks ago          CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      3 weeks ago          ADD alpine-minirootfs-3.24.4-x86_64.tar.gz /…   9.09MB    buildkit.dockerfile.v0
```

Let's compare the two outputs.

The Alpine image already contains:

- Its root filesystem.
- Its default command, `/bin/sh`.

Our custom image adds one more configuration instruction:

```dockerfile
CMD ["echo", "Hello, World!"]
```

This explains why the history of `image1` contains an additional entry. Notice the dates: the two bottom entries come from the Alpine image (created weeks ago), while the top entry was created by our own build a moment ago.

Notice also that the new `CMD` entry has a size of `0B`. It modifies the image configuration but does not add files to the filesystem.

**Important:** Our custom image reuses the existing Alpine image layers. Docker does not need to duplicate the entire Alpine filesystem just because we created a new image based on it.

### 5.4. Run a Container from Our Image

Now let's create and start a container from `image1`:

```bash
docker run image1
```

Expected output:

```text
Hello, World!
```

Why?

Because we defined the following instruction in our Dockerfile:

```dockerfile
CMD ["echo", "Hello, World!"]
```

Docker executes that command when the container starts.

Since `echo` finishes immediately, the container exits after printing the message.

You can inspect the stopped container with:

```bash
docker ps -a
```

You can remove it using its name or ID:

```bash
docker rm <container-name-or-id>
```

Alternatively, for a short-lived container that you do not need to inspect later, you could have used:

```bash
docker run --rm image1
```

The `--rm` option automatically removes the container after it exits. The image remains available.

---

## 6. A Second Dockerfile: Installing Packages

Let's create another Dockerfile to understand how `RUN` instructions contribute to image history.

Create or replace your Dockerfile with:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y vim
RUN apt-get install -y git

CMD ["echo", "This is an Ubuntu Container with VIM and Git installed"]
```

> **Warning:** this Dockerfile is **intentionally not optimal**. We split the commands into several `RUN` instructions so that each one appears as a separate layer in the history. As explained in Section 3.3, you should normally combine `apt-get update` and `apt-get install` in a single `RUN`. We will fix this Dockerfile in Section 6.4.

Build the image:

```bash
docker build -t image2 .
```

Once the build is complete, inspect its history:

```bash
docker history image2
```

Example output:

```text
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
774420902ce7   3 minutes ago   CMD ["echo" "This is an Ubuntu Container wit…   0B        buildkit.dockerfile.v0
<missing>      3 minutes ago   RUN /bin/sh -c apt-get install -y git # buil…   99.1MB    buildkit.dockerfile.v0
<missing>      3 minutes ago   RUN /bin/sh -c apt-get install -y vim # buil…   80.8MB    buildkit.dockerfile.v0
<missing>      3 minutes ago   RUN /bin/sh -c apt-get update # buildkit        56MB      buildkit.dockerfile.v0
<missing>      2 weeks ago     /bin/sh -c #(nop)  CMD ["/bin/bash"]            0B
<missing>      2 weeks ago     /bin/sh -c #(nop) ADD file:54dafd97985c3ec22…   87.7MB
<missing>      2 weeks ago     /bin/sh -c #(nop)  LABEL org.opencontainers.…   0B
<missing>      2 weeks ago     /bin/sh -c #(nop)  ARG LAUNCHPAD_BUILD_ARCH     0B
<missing>      2 weeks ago     /bin/sh -c #(nop)  ARG RELEASE                  0B
```

### 6.1. Understanding the Layers

The output contains entries from both the base Ubuntu image and our custom image.

Let's examine them.

**Base image entries:**

- `ARG` entries define build-time variables used by the Ubuntu image.
- `LABEL` adds metadata to the image.
- `ADD` introduces the Ubuntu root filesystem.
- `CMD` defines the default command of the original Ubuntu image, which is Bash.

**Our custom image entries:**

- The first `RUN` updates the package lists.
- The second `RUN` installs Vim.
- The third `RUN` installs Git.
- The final `CMD` defines our custom default command.

The `RUN` instructions create filesystem changes, which explains why they contribute additional image layers and reported sizes.

The `CMD` instruction contributes no filesystem data, so its reported size is `0B`.

**Notice the `/bin/sh -c` prefix:** we wrote `RUN apt-get update` in shell form, so Docker actually executed `/bin/sh -c apt-get update`. This is the shell form described in Section 3.5, made visible.

**Notice something important:** The history of `image2` includes the layers inherited from Ubuntu as well as the layers introduced by our own Dockerfile.

This is how Docker builds images on top of existing images.

### 6.2. Verify the Installed Packages

Now let's check whether Vim and Git are actually available inside a container created from `image2`.

Run:

```bash
docker run --rm -it image2 /bin/bash
```

This command:

- Creates a container from `image2`.
- Starts an interactive Bash shell.
- Automatically removes the container when it exits.

Notice that `/bin/bash` at the end of the command **overrides** the `CMD` defined in the Dockerfile, exactly as described in Section 3.5. Without it, the container would just print its message and exit.

Inside the container, check Git:

```bash
which git
```

Expected output:

```text
/usr/bin/git
```

Now check Vim:

```bash
which vim
```

Expected output:

```text
/usr/bin/vim
```

Both commands should return their executable paths, confirming that the packages were installed successfully during the image build.

You can also verify their versions:

```bash
git --version
vim --version
```

Finally, exit the container:

```bash
exit
```

Because we used `--rm`, Docker automatically removes the container after the shell exits.

### 6.3. What Have We Learned?

With these two examples, we have demonstrated several important Dockerfile concepts:

1. `FROM` establishes the base image.
2. `RUN` executes commands during the build process and generally creates filesystem layers.
3. `CMD` defines the default command executed when a container starts, and it can be overridden at runtime.
4. Docker images are composed of layers, including layers inherited from their base images.
5. `docker history` helps us investigate how an image was built.
6. `docker build` creates reusable images from Dockerfiles.

One important distinction to remember:

**Installing software during the image build is different from installing software manually inside a running container.**

When you install Git and Vim using `RUN`, those packages become part of the image. Every new container created from that image will have them available.

If you install a package manually inside a running container instead, that change belongs to that container's own writable layer. It does not modify the original image, and it disappears when the container is removed.

### 6.4. Exercise: Optimize the Dockerfile

Let's now apply the best practices from Section 3.3 to `image2`.

Replace your Dockerfile with:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y \
    vim \
    git \
    && rm -rf /var/lib/apt/lists/*

CMD ["echo", "This is an Ubuntu Container with VIM and Git installed"]
```

Build it under a new name:

```bash
docker build -t image2-optimized .
```

Then compare the two images:

```bash
docker images
docker history image2-optimized
```

**Questions:**

1. How many layers does our own Dockerfile add now, compared to `image2`?
2. Which image is smaller? Why?
3. What would happen to the image size if we moved `rm -rf /var/lib/apt/lists/*` into a separate `RUN` instruction at the end?

<details>
<summary>Answers</summary>

1. Only one filesystem layer (the single `RUN`), instead of three.
2. `image2-optimized` is smaller. In `image2`, the package lists downloaded by `apt-get update` (around 56MB in our example) stay forever in their own layer. In the optimized version, they are downloaded and deleted within the same layer, so they never end up in the image.
3. The size would not decrease. The package lists would still be stored in the layer created by the first `RUN`; the later `RUN` would only hide them from the final filesystem.

</details>

---

## 7. Conclusion

This concludes the first part of our Dockerfiles chapter.

We have learned how to create Dockerfiles, build custom images, understand image layers, and distinguish between build-time instructions and runtime commands.

We have also seen how the build context works, how it differs from the location of the Dockerfile, and how to explore the composition of our images with `docker history`.

In the next part, we will learn how to **copy files into images and expose application data**, using additional Dockerfile instructions.

---

<p align="right">
  <a href="../06-docker-files-second-part/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
