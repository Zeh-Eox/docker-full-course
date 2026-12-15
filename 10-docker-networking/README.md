# Docker Networking

By default, a container can reach the internet, and other containers can sometimes reach it, but how? Which containers can talk to each other, and which cannot? How does a container find another one? And what really happens when we write `-p 8080:80`?

In this chapter, we will answer these questions by studying how Docker connects containers together and to the outside world.

> **Prerequisites:** a basic understanding of networking helps a lot (IP addresses, ports, what a router does). If you are not comfortable with these notions, read the short refresher in Section 1 first.
>
> **Linux only:** the labs in this chapter assume Docker Engine runs directly on Linux. With Docker Desktop on Windows or macOS, Docker runs inside a virtual machine: you cannot reach a container's IP address from your host, and `--network host` does not behave as it does on Linux. The labs that are affected are flagged.

---

## 1. Networking Refresher

You do not need a network course to follow this chapter, but you need a few notions. Here is what we will use.

**IP address and subnet (CIDR notation).** An IP address identifies a machine on a network, for example `172.17.0.2`. A **subnet** is a range of addresses written as `address/prefix`. In `172.17.0.0/16`, the first 16 bits identify the network, and the remaining 16 bits identify the machines inside it. This subnet contains `2^16 - 2 = 65,534` usable addresses, from `172.17.0.1` to `172.17.255.254`. Two machines in the same subnet can talk directly to each other.

**Gateway.** The address of the "exit door" of a subnet. To reach a machine that is outside the subnet, a machine sends its traffic to the gateway, which forwards it.

**Private addresses.** Ranges reserved for internal networks, not routable on the internet: `10.0.0.0/8`, `172.16.0.0/12` (which includes `172.17.x.x` to `172.31.x.x`), and `192.168.0.0/16`. Docker uses these ranges for its networks.

**MAC address.** An address that identifies a network interface on a local network, such as `02:42:ac:11:00:02`. Machines in the same subnet find each other's MAC addresses with a protocol called ARP.

**Switch and router.**

- A **switch** connects machines of the **same** network and forwards traffic using MAC addresses.
- A **router** connects **different** networks and forwards traffic using IP addresses.

**NAT (Network Address Translation).** A mechanism that rewrites the addresses in packets as they pass through a device. It lets machines with private addresses reach the internet using the public address of the device in front of them (this is what your home router does).

**Port.** A number (0 to 65535) that identifies a service on a machine, for example `80` for HTTP. An IP address says _which machine_; a port says _which application_ on that machine.

**DNS.** The system that translates names (`example.com`, `db`) into IP addresses.

### The OSI model in one minute

The OSI model describes networking in layers. Only three of them matter here:

| Layer | Name      | What it handles                         | Examples              |
| ----- | --------- | --------------------------------------- | --------------------- |
| 2     | Data link | Local delivery using MAC addresses      | **Switches, bridges** |
| 3     | Network   | Addressing and routing between networks | IP, **routers**, NAT  |
| 4     | Transport | Communication between applications      | TCP, UDP, ports       |

For more depth, the OSI model articles of the Cloudflare Learning Center are a good starting point.

---

## 2. Network Bridges

Generally speaking (not only in Docker), a **network bridge** is a data link layer (OSI layer 2) device, physical or virtual, that connects several network segments and forwards traffic between them.

The simplest way to picture it: **a bridge is a switch**. Machines plugged into it can talk to each other directly, and the bridge learns which MAC address is reachable on which port.

A **virtual bridge** is the same thing, implemented in software by the Linux kernel. Instead of physical cables, it connects **virtual network interfaces**. This is exactly what Docker uses.

This is not a networking course, so let's move on to Docker.

---

## 3. Docker Networking Overview

Docker creates and manages **networks** to which containers are attached. A container attached to a network can communicate with the other containers on that network.

To list the networks on your Docker host:

```bash
docker network ls
```

Example output on a fresh installation:

```text
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
b2c3d4e5f6a7   host      host      local
c3d4e5f6a7b8   none      null      local
```

Three networks exist by default. The `DRIVER` column tells you how each network works.

### 3.1 Network drivers

A **network driver** is the implementation that defines how a network behaves.

| Driver    | Description                                                                                                 |
| --------- | ----------------------------------------------------------------------------------------------------------- |
| `bridge`  | The default driver. Containers are connected to a virtual bridge inside the Docker host.                    |
| `host`    | Removes network isolation: the container uses the host's network directly.                                  |
| `none`    | Completely isolates the container: no network access other than its own loopback interface.                 |
| `overlay` | Connects containers running on **different** Docker hosts (used with Docker Swarm). Out of scope.           |
| `ipvlan`  | Gives full control over IPv4 and IPv6 addressing of containers on the physical network.                     |
| `macvlan` | Gives each container its own MAC address, so it appears as a separate physical device on the local network. |

In this chapter, we focus on `bridge` (the most important by far), then briefly look at `host` and `none`. `overlay`, `ipvlan`, and `macvlan` are for advanced cases.

> **Note:** you may see "user-defined network" listed as a network mode. It is not a driver: a user-defined network is a network **you create yourself**, usually with the `bridge` driver. We will see why this matters in Section 4.5.

---

## 4. The Bridge Driver

### 4.1 `docker0` and the `bridge` network

When Docker starts, it creates a default bridge network. Be careful with the vocabulary:

- **`bridge`** is the **name of the Docker network** (what `docker network ls` shows).
- **`docker0`** is the **virtual bridge interface** that implements it on the Linux host (what `ip a` shows).

You will not find `docker0` in `docker network ls`, and you will not find a network named `bridge` in `ip a`. They are the two faces of the same object.

### 4.2 How a container is connected

Unless you specify otherwise, every new container is attached to the default `bridge` network. Here is how it works:

```text
                          Docker host
 ┌───────────────────────────────────────────────────────────┐
 │   ┌───────────────┐              ┌───────────────┐        │
 │   │ container c1  │              │ container c2  │        │
 │   │ eth0          │              │ eth0          │        │
 │   │ 172.17.0.2    │              │ 172.17.0.3    │        │
 │   └──────┬────────┘              └──────┬────────┘        │
 │          │ veth pair                    │ veth pair       │
 │      vethaaaa                       vethbbbb              │
 │          └──────────────┬───────────────┘                 │
 │                   ┌─────┴──────┐                          │
 │                   │  docker0   │  172.17.0.1 (gateway)    │
 │                   └─────┬──────┘                          │
 │                         │  NAT (firewall rules)           │
 │                    ┌────┴────┐                            │
 │                    │  eth0   │  192.168.1.50 (the host)   │
 └────────────────────┴────┬────┴────────────────────────────┘
                           │
                  Physical network / Internet
```

Step by step:

- Each container lives in its own **network namespace**: it has its own network interfaces, IP address, and routing table.
- For each container, Docker creates a **veth pair**: two virtual interfaces connected like the two ends of a cable. One end is placed **inside** the container and named `eth0`. The other end stays on the **host**, with a name like `vethaaaa`, and is plugged into the `docker0` bridge.
- `docker0` acts as a virtual switch: it connects all the containers of the network together.
- `docker0` also has an IP address, `172.17.0.1`, which is the **default gateway** of the containers: it is how they reach the outside.

So, for every running container attached to the bridge network, a new virtual interface (`veth`) appears on the host.

### 4.3 The default subnet

- The default bridge network uses the subnet `172.17.0.0/16`.
- `172.17.0.1` is the gateway, held by `docker0`.
- Containers receive addresses from `172.17.0.2` onwards.

Networks you create afterwards get the next subnets: usually `172.18.0.0/16`, `172.19.0.0/16`, and so on. These values can differ on your machine and can be changed in Docker's configuration, which matters if they overlap with a VPN or a company network.

> **Container IP addresses are not stable.** A container receives its address when it starts, and it may receive another one next time. Never hardcode a container's IP in a configuration: use names (Section 4.5).

### 4.4 Key properties of bridge networks

- Containers connected to the **same** bridge can communicate.
- A bridge network **isolates** its containers from containers on **other** bridge networks.
- Bridge networks work **within one Docker host only**.
- A container can be connected to **several** bridge networks at the same time; it then has one interface per network (`eth0`, `eth1`, ...).
- Each container in bridge mode has an `eth0` with an IP address.
- You can create as many custom bridge networks as you need, in addition to the default one.

### 4.5 Default bridge vs user-defined bridge

This is the most important distinction of the chapter. Both are "bridge" networks, but they do not behave the same way.

| Feature                                  | Default `bridge`                          | User-defined bridge                       |
| ---------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| Containers reach each other **by name**  | **No**, by IP address only                | **Yes**, thanks to Docker's built-in DNS  |
| Isolation                                | All containers without a network share it | Only containers you attach to it          |
| Attach or detach a **running** container | Limited                                   | Yes (`docker network connect/disconnect`) |
| Custom subnet and gateway                | Hard to change                            | Yes (`--subnet`, `--gateway`)             |

**Docker's built-in DNS:** on a user-defined network, Docker runs a small DNS server (reachable at `127.0.0.11` from inside the containers). Each container name (and each network alias) becomes a resolvable hostname. So a container named `db` can be reached with `db` from any other container of the same network, whatever its IP address is.

**In practice: do not use the default bridge for real applications.** Create a user-defined network for each application. (Docker Compose, which we will study later, does this automatically for each project.)

> The old `--link` option, which you may find in outdated tutorials, was a workaround for the lack of names on the default bridge. It is deprecated: use user-defined networks instead.

### 4.6 NAT: how containers talk to the outside

Containers have **private** addresses (`172.17.x.x`) that the outside world cannot route. Docker uses NAT, implemented with firewall rules on the host, in two directions.

**Outbound (container → internet): masquerading.** When a container contacts an external address, the host rewrites the **source** address of the packets from the container's address to its own. The remote server sees the host, and the replies are translated back to the right container. This is what allows a container to run `apt-get update` or `docker pull`.

```text
Container 172.17.0.2 ──► docker0 ──► host rewrites source ──► internet sees 192.168.1.50
```

**Inbound (outside → container): port publishing.** Nothing from the outside can reach a container by default. When you publish a port with `-p 8080:80`, Docker adds a rule that rewrites the **destination** of packets arriving on host port `8080` to the container's address and port `80` (DNAT):

```text
Client ──► 192.168.1.50:8080 ──► host rewrites destination ──► 172.17.0.2:80
```

This is the mechanism behind what we saw in Part 2 about `EXPOSE` and `-p`. It also explains the security note from that chapter: by default, `-p 8080:80` listens on **all** host interfaces, and Docker's own firewall rules can bypass tools like UFW. Use `-p 127.0.0.1:8080:80` when the port should only be reachable from the host.

You can see these rules on the host (we will do it in the lab):

```bash
sudo iptables -t nat -L -n
```

> Depending on the Docker version and configuration, these rules may be managed through nftables instead of iptables. The principle is identical.

---

## 5. The Host and None Drivers

### 5.1 Host

```bash
docker run --network host nginx:alpine
```

With the `host` driver, the container **shares the network namespace of the host**. There is no separate interface and no separate IP address: the container sees the host's interfaces, and a server listening on port `80` in the container listens on port `80` of the host.

Consequences:

- No network isolation between the container and the host.
- `-p` is useless (and ignored): there is nothing to publish.
- Port conflicts are possible: two containers cannot both listen on the same host port.
- It can be slightly faster (no NAT), but it is rarely the right choice: use it only when you really need it.
- On Docker Desktop, it does not behave like on Linux.

### 5.2 None

```bash
docker run --network none alpine
```

With the `none` driver, the container has **no network** except its own loopback interface (`lo`). It cannot reach the internet or other containers, and nothing can reach it. It is useful for jobs that must be strictly isolated, such as processing sensitive files offline.

---

## 6. Docker Networking Commands

### 6.1 `ip a`

```bash
ip a
```

This is not a Docker command, but it is essential. It displays the network interfaces of a Linux system and their IP addresses. On the host, you will see `docker0` and one `veth` per running bridge container. Inside a container, you will see `eth0` (and `lo`).

### 6.2 `docker network` commands

```bash
docker network ls                                  # List networks
docker network create my-net                       # Create a network (bridge driver by default)
docker network create --subnet 10.0.0.0/16 my-net  # Create a network with a custom subnet
docker network inspect my-net                      # Show the details of a network (subnet, gateway, connected containers)
docker network rm my-net                           # Remove a network (no container may be connected)
docker network prune                               # Remove all unused networks

docker run --network my-net IMAGE                  # Start a container directly on a network
docker network connect my-net my-container         # Connect a running container to a network
docker network disconnect my-net my-container      # Disconnect a container from a network
```

`docker network disconnect` does not work with the `none` and `host` networks.

Useful options:

```bash
docker network create --driver bridge my-net                 # Choose the driver explicitly
docker network create --subnet 10.1.0.0/24 --gateway 10.1.0.1 my-net
docker run --network my-net --ip 10.1.0.10 IMAGE             # Fixed IP (needs a custom subnet)
docker run --network my-net --network-alias database IMAGE   # An extra DNS name on that network
```

To see the ports published by a container and its IP addresses:

```bash
docker port my-container
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-container
```

As always, take the reflex of reading the manual:

```bash
docker network --help
docker network [COMMAND] --help
```

---

## 7. Lab

> **Linux only:** these labs assume Docker Engine on Linux. The commands `ip a` and `iptables` run on the host, and some need `sudo`.

We use the `alpine` image, which includes the tools we need (`ip`, `ping`, `wget`).

### 7.1 Explore the default network

Look at the network from the host:

```bash
docker network ls
docker network inspect bridge
```

In the `inspect` output, find the `Subnet` and the `Gateway`, and the option `com.docker.network.bridge.name`, whose value is `docker0`. The `Containers` section is empty because no container is attached yet.

Look at the interfaces of the host:

```bash
ip a
```

Find `docker0` with its address `172.17.0.1`.

Now start two containers on the default bridge:

```bash
docker run -dit --name c1 alpine
docker run -dit --name c2 alpine
```

Check the host again:

```bash
ip a
ip link show master docker0
```

Two new `veth...` interfaces appeared, both attached to `docker0`. Look at the inside of a container:

```bash
docker exec c1 ip a
```

You should see `lo` and `eth0` with an address like `172.17.0.2`. Notice the name `eth0@if12`: the number after `@if` is the index of the other end of the veth pair on the host. Compare it with the numbers at the beginning of the `veth` lines in the host's `ip a`: they match each other.

### 7.2 Default bridge: communication by IP only

Get the IP address of `c2`:

```bash
C2_IP=$(docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c2)
echo $C2_IP
```

Ping it from `c1`, first by IP, then by name:

```bash
docker exec c1 ping -c 2 $C2_IP
docker exec c1 ping -c 2 c2
```

**Question:** which command works, and why?

<details>
<summary>Answer</summary>

The ping by IP works: both containers are on the same bridge. The ping by name fails with `bad address 'c2'`, because the default bridge network has no name resolution.

</details>

Check that the containers can reach the internet (this is outbound NAT at work):

```bash
docker exec c1 ping -c 2 8.8.8.8
```

### 7.3 User-defined bridge: communication by name

Create a network and attach two containers to it:

```bash
docker network create my-net
docker run -dit --name a1 --network my-net alpine
docker run -dit --name a2 --network my-net alpine
```

Ping by name:

```bash
docker exec a1 ping -c 2 a2
```

This time it works. Look at how the container resolves names:

```bash
docker exec a1 cat /etc/resolv.conf
```

You should see `nameserver 127.0.0.11`: Docker's built-in DNS server.

Inspect the network and compare its subnet with the default one:

```bash
docker network inspect my-net
```

The subnet is probably `172.18.0.0/16`, with the gateway `172.18.0.1`, and both containers are listed.

### 7.4 Isolation between networks

Create two networks, with one container each:

```bash
docker network create net1
docker network create net2
docker run -dit --name box1 --network net1 alpine
docker run -dit --name box2 --network net2 alpine
```

Get the IP of `box2` and try to reach it from `box1`:

```bash
BOX2_IP=$(docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' box2)
docker exec box1 ping -c 2 -W 2 $BOX2_IP
docker exec box1 ping -c 2 -W 2 box2
```

**Question:** do the pings work?

<details>
<summary>Answer</summary>

No. The first one shows `100% packet loss` (Docker's firewall rules drop the traffic between different bridge networks) and the second one fails to resolve the name. The two networks are isolated.

</details>

### 7.5 A container on several networks

Connect `box1` to the second network, **while it is running**:

```bash
docker network connect net2 box1
docker exec box1 ip a
```

`box1` now has two interfaces (`eth0` and `eth1`), one per network. Try again:

```bash
docker exec box1 ping -c 2 box2
```

It works: `box1` is now a member of both networks. A container connected to several networks is how you build **controlled bridges** between isolated groups of containers. Disconnect it:

```bash
docker network disconnect net2 box1
docker exec box1 ping -c 2 -W 2 box2
```

The ping fails again.

### 7.6 Published ports and NAT

Start a web server and publish its port:

```bash
docker run -d --name web -p 8080:80 nginx:alpine
curl http://localhost:8080
docker port web
```

Now look at the firewall rules Docker created on the host:

```bash
sudo iptables -t nat -L DOCKER -n
sudo iptables -t nat -L POSTROUTING -n
```

- In the `DOCKER` chain, find a rule `DNAT` with `dpt:8080` and `to:172.x.x.x:80`: it forwards host port `8080` to the container's address and port `80`.
- In `POSTROUTING`, find a `MASQUERADE` rule for the `172.17.0.0/16` subnet: it is the outbound NAT.

If you cannot find the rules, your Docker installation may use nftables: try `sudo nft list ruleset`.

(Linux only) You can also reach the container directly through its IP, without the published port:

```bash
WEB_IP=$(docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web)
curl http://$WEB_IP
```

### 7.7 Host and none

First, the `none` driver:

```bash
docker run --rm --network none alpine ip a
docker run --rm --network none alpine ping -c 1 -W 2 8.8.8.8
```

Only the `lo` interface exists, and the ping fails because there is no route.

Then, the `host` driver (stop `web` first if it uses a port you need, and make sure port 80 is free on your host):

```bash
docker run -d --name hostweb --network host nginx:alpine
curl http://localhost:80
docker port hostweb
docker exec hostweb ip a
```

Notice: the server answers on host port `80` without any `-p`, `docker port` shows nothing, and `ip a` inside the container shows the **host's** interfaces, including `docker0`.

### 7.8 Clean up

```bash
docker rm -f c1 c2 a1 a2 box1 box2 web hostweb
docker network rm my-net net1 net2
```

---

## 8. Exercise: Three Isolated Tiers

Build a small architecture where each container can only reach what it is supposed to reach.

```text
 client ───► [ frontend network ] ───► api ───► [ backend network ] ───► db
```

**Requirements:**

1. Create two networks: `frontend` with the subnet `172.30.1.0/24`, and `backend` with the subnet `172.30.2.0/24`. (If these subnets conflict with your environment, choose others.)
2. `db` runs `redis:alpine` and is attached to `backend` **only**. Give it the fixed IP `172.30.2.10`.
3. `api` runs `nginx:alpine`, is attached to **both** networks, and publishes its port `80` on host port `8080`, reachable **only from the host itself**.
4. `client` runs `alpine` and is attached to `frontend` **only**.

**Checks to perform and explain:**

- `client` reaches `api` **by name** (`wget -qO- http://api`).
- `client` cannot reach `db` by name.
- `client` cannot reach `db` by IP (`172.30.2.10`) either.
- `api` reaches `db` by name.
- From the host, `curl http://127.0.0.1:8080` works, and `docker port api` shows that the port is bound to `127.0.0.1`.
- Then connect `client` to `backend` **while it is running**. What changes? Is this a good idea in this architecture? Disconnect it again.

**Bonus:** make `api` reachable under a second name, `backend-api`, from the `backend` network only.

<details>
<summary>Solution</summary>

Networks:

```bash
docker network create --subnet 172.30.1.0/24 frontend
docker network create --subnet 172.30.2.0/24 backend
```

Containers:

```bash
docker run -d --name db --network backend --ip 172.30.2.10 redis:alpine
docker run -d --name api --network frontend -p 127.0.0.1:8080:80 nginx:alpine
docker network connect backend api
docker run -dit --name client --network frontend alpine
```

`api` is first created on `frontend`, then connected to `backend` while running, because `docker run` attaches a container to one network at creation.

Checks:

```bash
docker exec client wget -qO- http://api            # works: same network, DNS
docker exec client ping -c 1 -W 2 db               # fails: bad address 'db'
docker exec client ping -c 2 -W 2 172.30.2.10      # fails: 100% packet loss
docker exec api ping -c 2 db                       # works: same network, DNS
curl http://127.0.0.1:8080                         # works from the host
docker port api                                    # 80/tcp -> 127.0.0.1:8080
```

Connecting `client` to `backend`:

```bash
docker network connect backend client
docker exec client ping -c 2 db                    # now works
docker network disconnect backend client
```

Once `client` joins `backend`, it can reach `db` directly, which defeats the purpose of the architecture: the isolation only holds as long as each container is connected to the networks it strictly needs.

Bonus:

```bash
docker network disconnect backend api
docker network connect --alias backend-api backend api
docker exec db ping -c 1 backend-api               # works
docker exec client ping -c 1 -W 2 backend-api      # fails
```

Verify the whole setup with:

```bash
docker network inspect frontend backend
```

Clean up:

```bash
docker rm -f client api db
docker network rm frontend backend
```

</details>

---

## 9. Conclusion

In this chapter, we learned how Docker connects containers.

**Key takeaways:**

- A Docker network is implemented by a **driver**. The most common one is `bridge`, a virtual switch inside the Docker host. `host` removes isolation, `none` removes the network.
- `bridge` is the network name, `docker0` is its interface on the host. Each container has its own network namespace and is connected to the bridge through a **veth pair**.
- Containers have **private** IP addresses that can change. Outbound traffic is NAT-ed (masquerading), and inbound traffic needs a **published port** (`-p`), which creates a DNAT rule.
- The default bridge has **no name resolution**. A **user-defined bridge** provides a built-in DNS, better isolation, and the ability to connect and disconnect running containers: always use one for real applications.
- A container can belong to **several** networks. Networks isolate containers from each other, and the networks a container is connected to define what it can reach.
- Publish ports only when needed, and bind them to `127.0.0.1` when they must not be reachable from the network.

---

<p align="right">
  <a href="../11-persisting-data-in-containers/README.md">
    <img src="https://img.shields.io/badge/Next%20%E2%86%92-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Next" />
  </a>
</p>
