# Dockerfiles — Part 2: EXPOSE, COPY & ADD Instructions

In Part 1, we built images that only installed packages. Real applications also need **their own files** inside the image (source code, web pages, configuration) and usually **listen on network ports**.

In this part, we will learn three instructions:

- `EXPOSE`, to document the ports an application listens on.
- `COPY`, to copy files from the build context into the image.
- `ADD`, a variant of `COPY` with a few extra features.

> **Prerequisite:** this part relies heavily on the **build context**, explained in detail in Part 1, Section 4. Make sure you understand it before continuing.

---

## 1. EXPOSE

```dockerfile
EXPOSE <port>[/<protocol>]
```

The `EXPOSE` instruction documents the network ports on which a container is expected to listen at runtime. If no protocol is specified, `tcp` is used.

For example:

```dockerfile
# HTTP
EXPOSE 80

# HTTP and HTTPS
EXPOSE 80 443

# DNS over UDP
EXPOSE 53/udp
```

> **Warning: no end-of-line comments in a Dockerfile.** A `#` starts a comment **only at the beginning of a line**. If you write `EXPOSE 80 # HTTP`, Docker treats `#` and `HTTP` as additional ports, and the build fails with an error such as `invalid containerPort: #`. Always put comments on their own line.

### 1.1 What EXPOSE does not do

**`EXPOSE` is informational only.** It is a common source of confusion, in both directions:

- It does **not publish** the port: the container is not reachable from the host or from the outside world just because a port is exposed.
- It does **not restrict** anything either: containers connected to the same Docker network can reach **any** port of each other, whether it is declared with `EXPOSE` or not.

`EXPOSE` is neither a door opener nor a firewall. It is documentation, stored in the image metadata.

### 1.2 Publishing a port with `-p`

To publish a container port, you must use the `-p` or `--publish` option with `docker run`:

```bash
docker run -d -p 8080:80 nginx
```

In this example:

- `8080` is the port on the host machine.
- `80` is the port inside the container.
- Requests sent to `http://localhost:8080` are forwarded to port `80` inside the container.

> **Security note:** by default, `-p 8080:80` publishes the port on **all network interfaces** of the host (`0.0.0.0`, and `::` for IPv6). The container is then reachable from your local network, or from the internet on a server. On Linux, Docker also adds its own firewall rules (iptables), which can **bypass UFW**: a port published by Docker may stay reachable even if UFW blocks it.
>
> To make a port reachable only from the host itself, bind it to the loopback address:
>
> ```bash
> docker run -d -p 127.0.0.1:8080:80 nginx
> ```

### 1.3 Publishing all exposed ports with `-P`

You can also use `-P` (uppercase) to publish **all ports declared with `EXPOSE`** to randomly assigned host ports:

```bash
docker run -d --name web-random -P nginx
```

To see the published ports:

```bash
docker ps
docker port web-random
```

Example output of `docker port`:

```text
80/tcp -> 0.0.0.0:32768
80/tcp -> [::]:32768
```

Here, Docker chose host port `32768` for container port `80`. This is where `EXPOSE` becomes useful: `-P` relies on it to know which ports to publish.

### 1.4 Why use EXPOSE?

- It documents which ports an application is expected to use.
- It provides useful metadata for Docker users and tools (you can see it with `docker inspect`, under `Config.ExposedPorts`).
- Docker uses it with the `-P` option to determine which container ports to publish.

**Note:** Docker Compose does not automatically publish ports just because they are declared with `EXPOSE`. You must explicitly configure port publishing in your Compose file using the `ports` property.

---

## 2. COPY

```dockerfile
COPY [OPTIONS] <src>... <dest>
```

The `COPY` instruction copies files or directories from the **build context** into the filesystem of the image being built.

For example:

```dockerfile
COPY index.html /usr/share/nginx/html/
```

This copies `index.html` from the build context into `/usr/share/nginx/html/` inside the image.

### 2.1 Quick reminder: COPY reads from the build context

As explained in Part 1, `COPY` can only read files from the **build context**: the directory passed as the last argument of `docker build`. Source paths are relative to the root of the context, never to the Dockerfile location or to arbitrary places on your host.

Consider this project structure:

```text
my-project/
├── Dockerfile
├── index.html
├── assets/
│   ├── logo.png
│   └── style.css
└── config/
    └── nginx.conf
```

With `docker build -t my-nginx-image .` executed from `my-project/`, the whole directory is the build context (except files excluded by `.dockerignore`).

The Dockerfile can then copy files from that context:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/
COPY assets/ /usr/share/nginx/html/assets/
COPY config/nginx.conf /etc/nginx/nginx.conf
```

Here is the result inside the image:

```text
Build context (host)           Destination (image)
--------------------           ----------------------------------------
index.html                 ->  /usr/share/nginx/html/index.html
assets/logo.png            ->  /usr/share/nginx/html/assets/logo.png
assets/style.css           ->  /usr/share/nginx/html/assets/style.css
config/nginx.conf          ->  /etc/nginx/nginx.conf
Dockerfile                     (not copied: no COPY instruction for it)
```

And the relevant part of the image filesystem:

```text
/
├── etc/
│   └── nginx/
│       └── nginx.conf
└── usr/
    └── share/
        └── nginx/
            └── html/
                ├── index.html
                └── assets/
                    ├── logo.png
                    └── style.css
```

> **Note:** `config/nginx.conf` replaces the **main** NGINX configuration file of the image, so it must be a complete, valid NGINX configuration. Otherwise, the container will fail to start.

The same rule applies when the Dockerfile is in another directory:

```bash
docker build -f docker/Dockerfile -t my-app .
```

The context is still `.`, so `COPY` paths are still resolved from the project root, even though the Dockerfile is in `docker/`.

### 2.2 Basic rules

- The source (`src`) must be inside the build context. `COPY ../file.txt /app/` fails.
- The destination (`dest`) is a path inside the image filesystem.
- If the destination directories do not exist, Docker creates them.
- You can copy multiple sources at once; the destination must then be a directory, ending with `/`:

```dockerfile
COPY index.html style.css /app/
```

- You can use wildcards:

```dockerfile
COPY *.html /usr/share/nginx/html/
```

- A relative destination is resolved from the current working directory of the image (`/` by default). We will learn how to change it with the `WORKDIR` instruction in a later part. Until then, prefer absolute destination paths.

### 2.3 Pitfall 1: the trailing slash on the destination

The final `/` of the destination changes the result:

```dockerfile
COPY index.html /app/
```

`/app/` ends with a slash, so Docker treats it as a **directory**. The result is `/app/index.html`.

```dockerfile
COPY index.html /app
```

`/app` has no trailing slash. If `/app` does not already exist as a directory, Docker creates a **file** named `/app` containing the content of `index.html`.

**Rule of thumb:** when you want to copy into a directory, always end the destination with `/`.

### 2.4 Pitfall 2: copying a directory copies its contents

When the source is a directory, Docker copies **the contents** of the directory, not the directory itself.

```dockerfile
COPY assets /usr/share/nginx/html/
```

Result:

```text
/usr/share/nginx/html/logo.png
/usr/share/nginx/html/style.css
```

There is **no** `assets/` directory in the image. To keep it, name it in the destination:

```dockerfile
COPY assets/ /usr/share/nginx/html/assets/
```

Result:

```text
/usr/share/nginx/html/assets/logo.png
/usr/share/nginx/html/assets/style.css
```

This is why the example in Section 2.1 uses `/usr/share/nginx/html/assets/` as destination.

### 2.5 Ownership and permissions: `--chown` and `--chmod`

By default, files copied with `COPY` belong to `root` (UID 0, GID 0) in the image. This can be a problem if the application runs as another user and needs to write to these files.

You can set the owner and permissions during the copy:

```dockerfile
COPY --chown=nginx:nginx index.html /usr/share/nginx/html/
COPY --chmod=755 start.sh /usr/local/bin/
```

The user and group must exist in the image (the `nginx` user exists in the NGINX images). You can also use numeric IDs, such as `--chown=1000:1000`.

Setting ownership in the `COPY` instruction is better than a separate `RUN chown ...`: a separate `RUN` would create a new layer containing a second copy of the files.

### 2.6 COPY and the build cache

This is one of the most useful notions of this chapter in practice.

For each `COPY` instruction, Docker computes a checksum of the copied files. If the files have not changed since the last build, Docker reuses the cached layer. If **any** copied file has changed, Docker rebuilds this layer **and all the following instructions**.

Consider this Dockerfile for a Node.js application:

```dockerfile
FROM node:22-alpine

COPY . /app/
RUN cd /app && npm ci

CMD ["node", "/app/server.js"]
```

Every time you modify **any** source file, `COPY . /app/` is invalidated, so `npm ci` runs again and reinstalls all the dependencies, even if they have not changed. This can take minutes.

A better order:

```dockerfile
FROM node:22-alpine

COPY package.json package-lock.json /app/
RUN cd /app && npm ci

COPY . /app/

CMD ["node", "/app/server.js"]
```

Now:

- If you only change the source code, Docker reuses the cached `npm ci` layer and only re-runs the last `COPY`.
- Dependencies are reinstalled only when `package.json` or `package-lock.json` change.

**Rule of thumb:** copy the files that change rarely (dependency manifests) **before** the files that change often (source code).

> In this example, `COPY . /app/` would also copy a local `node_modules/` directory if it exists. This is one more reason to use a `.dockerignore` file.

### 2.7 Excluding files with `.dockerignore`

Use a `.dockerignore` file, at the root of the build context, to exclude unnecessary or sensitive files, such as `.git`, `node_modules`, temporary files, and local environment files containing secrets.

Example `.dockerignore`:

```text
.git
node_modules
.env
*.log
```

This reduces the build context size, avoids invalidating the cache because of irrelevant files, and prevents unwanted files from ending up in the image with a broad `COPY . /app/`.

> **Coming later:** `COPY` also accepts a `--from` option to copy files from **another image or build stage**, instead of the build context. This is the basis of **multi-stage builds**, which we will study in a later part.

---

## 3. ADD

```dockerfile
ADD [OPTIONS] <src>... <dest>
```

The `ADD` instruction is similar to `COPY`: it copies files or directories from the build context into the image filesystem, with the same rules (build context, trailing slash, `--chown`, `--chmod`).

However, `ADD` provides additional features that `COPY` does not.

### 3.1 Copying local files and directories

Like `COPY`, `ADD` can copy files and directories from the build context:

```dockerfile
ADD index.html /app/
```

### 3.2 Automatically extracting local archives

One important difference is that `ADD` automatically extracts **local tar archives** into the destination directory.

For example, suppose your project contains:

```text
my-project/
├── Dockerfile
└── app.tar.gz
```

You can write:

```dockerfile
FROM ubuntu:24.04

ADD app.tar.gz /app/
```

Docker extracts the content of the archive into `/app/` instead of copying the compressed file.

Details worth knowing:

- Supported formats are **tar archives**, uncompressed or compressed with **gzip**, **bzip2**, or **xz** (for example `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`).
- Docker detects the format from the **file content**, not from its extension.
- **`.zip` files are not extracted.** They are copied as-is. This is a frequent misconception.
- If you want to copy an archive **without** extracting it, use `COPY`.

### 3.3 Downloading files from remote URLs

`ADD` can also retrieve files from remote URLs:

```dockerfile
FROM ubuntu:24.04

ADD https://example.com/file.txt /app/file.txt
```

Docker downloads the remote file and places it at the specified destination.

Important details:

- Unlike local tar archives, remote archive files are **not automatically extracted**.
- Files downloaded this way get restrictive permissions (`600`) by default. Use `--chmod` if needed.
- Recent versions of the Dockerfile syntax let you verify the downloaded file with a checksum. If the content does not match, the build fails:

```dockerfile
ADD --checksum=sha256:<expected-sha256-hash> https://example.com/tool.tar.gz /tmp/
```

Always verify files downloaded from the internet: without a checksum, you trust whatever the server returns at build time.

---

## 4. COPY vs ADD

Both instructions can copy files into an image, but they are not interchangeable in every situation.

| Feature                                     | COPY | ADD |
| ------------------------------------------- | ---- | --- |
| Copy local files                            | Yes  | Yes |
| Copy local directories                      | Yes  | Yes |
| `--chown` and `--chmod`                     | Yes  | Yes |
| Automatically extract local tar archives    | No   | Yes |
| Retrieve files from remote URLs             | No   | Yes |
| Copy from another image or stage (`--from`) | Yes  | No  |

### 4.1 Which one should you use?

In most situations, **prefer `COPY`**.

It is simpler and makes your Dockerfile easier to understand because its behavior is predictable: a file in, the same file out. With `ADD`, a reader must wonder whether an archive will be extracted or a URL downloaded.

Use `ADD` when you specifically need one of its additional features:

- Automatic extraction of a local tar archive.
- Downloading a remote file, ideally with `--checksum`.

### 4.2 Downloading with `RUN` instead

For remote files, a `RUN` instruction with `curl` or `wget` offers more control: you can extract the archive, verify it, and clean up in a single step.

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl \
    && curl -fsSL -o /tmp/tool.tar.gz https://example.com/tool.tar.gz \
    && echo "<expected-sha256-hash>  /tmp/tool.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/tool.tar.gz -C /opt \
    && rm /tmp/tool.tar.gz \
    && rm -rf /var/lib/apt/lists/*
```

Two things to remember from Part 1:

- Minimal base images often do **not** include `curl` or `wget`, so you may need to install them first.
- The download, extraction, and cleanup must happen in the **same** `RUN` instruction. If you delete the archive in a later `RUN`, it still exists in the previous layer and still counts toward the image size.

With `ADD https://... /tmp/`, by contrast, the downloaded archive is stored in its own layer, and deleting it later does not reduce the image size.

---

## 5. Lab

### 5.1 Build a custom NGINX image

Create the following structure:

```text
lab-part2/
├── Dockerfile
├── index.html
└── assets/
    └── style.css
```

`index.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="/assets/style.css" />
  </head>
  <body>
    <h1>Hello from my custom NGINX image!</h1>
  </body>
</html>
```

`assets/style.css`:

```css
body {
  font-family: sans-serif;
  background: #f0f4f8;
}
h1 {
  color: #1a73e8;
}
```

`Dockerfile`:

```dockerfile
FROM nginx:alpine

EXPOSE 80

COPY index.html /usr/share/nginx/html/
COPY assets/ /usr/share/nginx/html/assets/
```

Build and run the image, publishing the port on the loopback address only:

```bash
cd lab-part2
docker build -t my-site .
docker run -d --name my-site -p 127.0.0.1:8080:80 my-site
```

Check the result:

```bash
curl http://localhost:8080
curl http://localhost:8080/assets/style.css
```

You should see your HTML page and your CSS file. You can also open `http://localhost:8080` in a browser.

Check the files inside the container:

```bash
docker exec my-site ls -l /usr/share/nginx/html /usr/share/nginx/html/assets
```

Notice that the copied files belong to `root`.

### 5.2 Publish with `-P`

```bash
docker run -d --name my-site-random -P my-site
docker port my-site-random
```

Open the host port shown by `docker port` with `curl`. Then remove the `EXPOSE 80` line from the Dockerfile, rebuild under another tag, and try `-P` again:

```bash
docker build -t my-site:no-expose .
docker run -d --name my-site-noexpose -P my-site:no-expose
docker port my-site-noexpose
```

**Question:** why is a port still published, even without `EXPOSE` in our Dockerfile?

<details>
<summary>Answer</summary>

The base image `nginx:alpine` already declares `EXPOSE 80`. Image metadata such as exposed ports is inherited from the base image. You can verify it with `docker inspect --format '{{json .Config.ExposedPorts}}' nginx:alpine`.

</details>

### 5.3 Observe the build cache

Rebuild the image without any change:

```bash
docker build -t my-site .
```

All steps are marked `CACHED` in the build output.

Now modify `assets/style.css` (change a color, for example) and rebuild:

```bash
docker build -t my-site .
```

**Question:** which steps are marked `CACHED`, and which ones are executed again?

<details>
<summary>Answer</summary>

`FROM`, `EXPOSE`, and `COPY index.html` are reused from the cache. `COPY assets/` is executed again because one of its files changed. Any instruction placed after it would also be executed again.

</details>

Look at the layers of the image:

```bash
docker history my-site
```

Each `COPY` instruction appears as its own layer, with a size matching the copied files.

### 5.4 The trailing slash and directory pitfalls

Create a file `Dockerfile.pitfalls`:

```dockerfile
FROM alpine:3.20

COPY index.html /with-slash/
COPY index.html /without-slash
COPY assets /assets-contents/
COPY assets/ /kept/assets/
```

Build it with `-f` (as seen in Part 1) and inspect the result:

```bash
docker build -f Dockerfile.pitfalls -t pitfalls .
docker run --rm pitfalls sh -c 'ls -ld /with-slash /without-slash; ls -R /assets-contents /kept'
```

**Questions:**

1. Is `/without-slash` a file or a directory?
2. Does `/assets-contents/` contain an `assets/` directory?

<details>
<summary>Answers</summary>

1. `/without-slash` is a **file** (its `ls -ld` line starts with `-`), containing the HTML of `index.html`. `/with-slash` is a directory (`d`) containing `index.html`.
2. No. `/assets-contents/` directly contains `style.css`: copying a directory copies its contents. `/kept/assets/style.css` exists because we named `assets/` in the destination.

</details>

### 5.5 ADD vs COPY with an archive

Create a small archive:

```bash
mkdir -p app
echo "Hello from the archive" > app/hello.txt
tar -czf app.tar.gz -C app .
```

Create two Dockerfiles.

`Dockerfile.add`:

```dockerfile
FROM alpine:3.20

ADD app.tar.gz /app/
```

`Dockerfile.copy`:

```dockerfile
FROM alpine:3.20

COPY app.tar.gz /app/
```

Build and compare:

```bash
docker build -f Dockerfile.add -t add-demo .
docker build -f Dockerfile.copy -t copy-demo .

docker run --rm add-demo ls /app
docker run --rm copy-demo ls /app
```

Expected result:

- `add-demo` contains `hello.txt`: the archive was extracted.
- `copy-demo` contains `app.tar.gz`: the archive was copied as-is.

**Bonus:** create a `.zip` archive of the same directory (if `zip` is installed), use it with `ADD`, and check that it is **not** extracted.

### 5.6 Clean up

```bash
docker rm -f my-site my-site-random my-site-noexpose
docker rmi my-site my-site:no-expose pitfalls add-demo copy-demo
```

---

## 6. Conclusion

In this part, we learned how to bring an application's files into an image and how to document its network ports.

**Key takeaways:**

- `EXPOSE` documents ports. It neither publishes nor restricts them. Use `-p` to publish, preferably bound to `127.0.0.1` when the port does not need to be reachable from the network.
- Comments in a Dockerfile must be on their own line.
- `COPY` copies files from the build context. Watch out for the trailing slash on the destination, and remember that copying a directory copies its contents.
- The order of `COPY` instructions matters for the build cache: copy dependency manifests before the source code.
- `ADD` adds automatic extraction of local tar archives and remote downloads. Prefer `COPY` unless you need these features, and verify remote downloads with a checksum.

In the next part, we will learn more Dockerfile instructions to configure the image environment and working directory, such as `WORKDIR` and `ENV`.

---

<p align="right">
  <a href="../07-docker-files-third-part/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
