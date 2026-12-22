# The Complete Docker Guide

*Checked against Docker Engine 29 and Docker Compose v5 (November 2026). Version tags in examples (`nginx:1.27`, `postgres:17`, `node:24`) are illustrative; use the current ones for your project.*

## Table of contents

1. [What Docker is](#1-what-docker-is)
2. [Install Docker and run your first container](#2-install-docker-and-run-your-first-container)
3. [Working with containers](#3-working-with-containers)
4. [Images](#4-images)
5. [Writing Dockerfiles](#5-writing-dockerfiles)
6. [Building well](#6-building-well)
7. [Storage: volumes, bind mounts, tmpfs](#7-storage-volumes-bind-mounts-tmpfs)
8. [Networking](#8-networking)
9. [Docker Compose](#9-docker-compose)
10. [Registries and distribution](#10-registries-and-distribution)
11. [Security](#11-security)
12. [Running reliably](#12-running-reliably)
13. [Debugging and troubleshooting](#13-debugging-and-troubleshooting)
14. [Production and CI/CD](#14-production-and-cicd)
15. [Cleanup and maintenance](#15-cleanup-and-maintenance)
16. [Cheat sheet](#16-cheat-sheet)
17. [Sources and further reading](#17-sources-and-further-reading)

---

## 1. What Docker is

Docker packages an application and everything it needs into an **image**, then runs that image as an isolated process called a **container**. The same image runs the same way on a laptop, a CI runner and a production server, which removes most "works on my machine" problems.

This guide goes from first container to production. Every section has commands you can paste. Examples assume Linux or macOS shells; on Windows use WSL 2, or PowerShell with minor quoting changes.

### Containers vs virtual machines

A container shares the host's kernel and isolates only the process. A virtual machine boots a full guest operating system on virtual hardware.

| | Container | Virtual machine |
| --- | --- | --- |
| Isolates | A process tree | A whole operating system |
| Kernel | Shared with the host | Its own |
| Startup | Milliseconds to seconds | Tens of seconds to minutes |
| Size | Megabytes | Gigabytes |
| Isolation strength | Good, but the kernel is shared | Stronger, hardware boundary |
| Best for | Packaging and shipping apps | Running different OSes, hard multi-tenancy |

On macOS and Windows, Docker Desktop runs a small Linux VM for you and the containers run inside it.

### Core vocabulary

| Term | Meaning |
| --- | --- |
| Image | Read-only template: filesystem layers plus metadata (default command, env, ports) |
| Container | A running (or stopped) instance of an image with a thin writable layer on top |
| Dockerfile | Text recipe that builds an image |
| Registry | Server that stores images (Docker Hub, GHCR, ECR, your own) |
| Repository | A named collection of image versions in a registry, such as `nginx` |
| Tag | A human label for a version, such as `nginx:1.27` |
| Digest | Immutable content hash of an image, such as `nginx@sha256:...` |
| Volume | Docker-managed storage that outlives containers |
| Network | Virtual network that lets containers talk to each other by name |
| Compose | Tool that defines a multi-container app in one YAML file |

### What happens under the hood

Docker did not invent isolation; it made Linux kernel features easy to use:

- **Namespaces** give each container its own view of processes (PID), network, mounts, hostname and users.
- **Control groups (cgroups)** limit and account for CPU, memory and I/O.
- **Union filesystems** (overlayfs) stack read-only image layers and add one writable layer per container.
- **Capabilities and seccomp** drop root powers and block dangerous system calls.

The pieces follow open standards from the Open Container Initiative (OCI), so images built with Docker run on Podman, containerd and Kubernetes, and the reverse.

### The parts of Docker

- **Docker CLI** (`docker`): the command you type. It sends API requests to the daemon.
- **Docker daemon** (`dockerd`): builds images, manages containers, networks and volumes.
- **containerd and runc**: lower-level runtimes the daemon delegates to; runc actually starts the process.
- **BuildKit**: the build engine behind `docker build`.
- **Docker Desktop**: a packaged app for macOS, Windows and Linux with the engine, CLI, Compose and a GUI.

```text
  You                        Docker host                              Registry
+-----------+   REST    +-----------------------------------+  pull  +-------------+
|  docker   |   API     |  dockerd (daemon)                 | <----- | Docker Hub  |
|  CLI      | --------> |    |                              |        | GHCR, ECR   |
+-----------+  (unix    |    +-- BuildKit   builds images   |  push  | your own    |
               socket   |    +-- containerd -> runc         | -----> +-------------+
               or TCP)  |            starts containers      |
                        |                                   |
                        |  images  containers  volumes      |
                        |  networks                         |
                        +-----------------------------------+
```

---

## 2. Install Docker and run your first container

Install Docker Desktop on macOS or Windows, and Docker Engine from Docker's own package repository on Linux servers.

### Install

| Platform | What to install | Notes |
| --- | --- | --- |
| macOS | Docker Desktop | Includes engine, CLI, Buildx, Compose. Runs a Linux VM. |
| Windows | Docker Desktop with WSL 2 | Keep project files inside the WSL filesystem for speed. |
| Linux desktop | Docker Desktop or Docker Engine | Engine alone is lighter. |
| Linux server | Docker Engine | Install from Docker's apt or dnf repository. |

Ubuntu, from the [official install page](https://docs.docker.com/engine/install/ubuntu/):

```bash
# Add Docker's official GPG key
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to apt sources
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Distribution packages named `docker.io` or `docker-compose` are often older. Prefer Docker's repository. Other distributions (Debian, Fedora, RHEL, and so on) have their own page under the same install docs.

### Post-install on Linux

```bash
# Start now and on every boot
sudo systemctl enable --now docker

# Optional: run docker without sudo (log out and back in afterwards)
sudo usermod -aG docker $USER
```

> **Warning:** membership of the `docker` group is equivalent to root on that host. Anyone in it can mount the host filesystem into a container. Grant it deliberately, or use rootless mode (section 11).

### Verify

```bash
docker version          # client and server versions
docker info             # storage driver, cgroup version, number of containers
docker compose version  # Compose plugin
docker run --rm hello-world
```

### Your first real container

```bash
# Run nginx in the background, map host port 8080 to container port 80
docker run -d --name web -p 8080:80 nginx:1.27

curl http://localhost:8080      # the nginx welcome page
docker ps                       # list running containers
docker logs web                 # see the access log
docker stop web                 # stop it
docker rm web                   # delete it
```

What `docker run` did:

1. The CLI asked the daemon to run `nginx:1.27`.
2. The daemon did not find the image locally and pulled its layers from Docker Hub.
3. It created a container: a writable layer, a network interface, a port mapping.
4. It started the image's default command (`nginx -g 'daemon off;'`) as PID 1 inside the container.

### An interactive container

```bash
docker run -it --rm ubuntu:24.04 bash
# inside the container:
cat /etc/os-release
apt update && apt install -y curl
exit
```

`-i` keeps stdin open, `-t` allocates a terminal, `--rm` deletes the container on exit. Anything you installed is gone with it. That is the point: containers are disposable; images and volumes hold what must persist.

---

## 3. Working with containers

A container is one main process plus its isolation; when that process exits, the container stops. Almost everything you do day to day is some form of run, look inside, read logs, stop and remove.

### `docker run` and its most useful flags

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

| Flag | What it does | Example |
| --- | --- | --- |
| `-d` | Run in the background (detached) | `docker run -d nginx` |
| `-it` | Interactive terminal | `docker run -it alpine sh` |
| `--name` | Give the container a name | `--name api` |
| `--rm` | Delete the container when it exits | `docker run --rm alpine date` |
| `-p host:container` | Publish a port | `-p 8080:80` |
| `-e KEY=value` | Set an environment variable | `-e NODE_ENV=production` |
| `--env-file` | Load variables from a file | `--env-file .env` |
| `-v` / `--mount` | Attach a volume or bind mount | `-v pgdata:/var/lib/postgresql/data` |
| `--network` | Join a network | `--network backend` |
| `-w` | Set the working directory | `-w /app` |
| `-u` | Run as a user | `-u 1000:1000` |
| `--restart` | Restart policy | `--restart unless-stopped` |
| `--memory`, `--cpus` | Resource limits | `--memory 512m --cpus 1.5` |
| `--entrypoint` | Override the image entrypoint | `--entrypoint sh` |
| `--platform` | Choose the architecture | `--platform linux/amd64` |

### Worked examples

```bash
# A database with a password, a named volume and a published port
docker run -d --name db \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=app \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:17

# A throwaway Redis, bound to localhost only
docker run -d --rm --name cache -p 127.0.0.1:6379:6379 redis:7

# Use a container as a tool: run a Node script without installing Node
docker run --rm -v "$PWD":/app -w /app node:24 node script.js

# Same idea for Python
docker run --rm -v "$PWD":/work -w /work python:3.13 python -c "print(2**10)"

# Override the default command
docker run --rm alpine:3.21 echo "hello from alpine"
```

### Listing and inspecting

```bash
docker ps                          # running containers
docker ps -a                       # include stopped ones
docker ps -q                       # IDs only (handy for scripting)
docker ps --filter status=exited   # filter
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'

docker inspect db                  # full JSON description
docker inspect -f '{{.State.Status}}' db
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' db
docker port db                     # port mappings
docker top db                      # processes inside
docker stats                       # live CPU, memory, network, I/O
docker diff db                     # files changed since the image
```

### Getting inside a running container

```bash
docker exec -it db bash                     # open a shell
docker exec -it db psql -U postgres app     # run one command
docker exec -u root -it web sh              # as root
docker exec -e DEBUG=1 web env              # with an extra variable
```

`docker exec` starts a new process in an existing container. `docker attach` connects your terminal to the main process instead; detach with Ctrl-P then Ctrl-Q, because Ctrl-C may stop the container.

### Logs

```bash
docker logs web                 # everything so far
docker logs -f web              # follow
docker logs --tail 100 web      # last 100 lines
docker logs --since 15m web     # last 15 minutes
docker logs -t web              # with timestamps
```

Docker captures whatever the main process writes to stdout and stderr. Applications in containers should log there, not to files.

### Lifecycle

```bash
docker create --name job alpine sleep 60   # create without starting
docker start job                           # start
docker pause job && docker unpause job     # freeze and resume
docker stop job                            # SIGTERM, then SIGKILL after 10 s
docker stop -t 30 job                      # allow 30 s to shut down
docker kill job                            # SIGKILL now
docker kill -s HUP web                     # send another signal
docker restart web
docker rename job batch
docker rm batch                            # remove a stopped container
docker rm -f web                           # stop and remove
docker wait job                            # block until exit, print exit code
```

A container moves through these states: created, running, paused, exited, and (after `docker rm`) gone. A stopped container keeps its writable layer and logs until you remove it.

### Copying files and saving state

```bash
docker cp ./nginx.conf web:/etc/nginx/nginx.conf   # host to container
docker cp web:/var/log/nginx/access.log ./         # container to host

docker commit web my-nginx:debug    # snapshot a container as an image
docker export web > web.tar         # flat filesystem tarball
```

Use `docker commit` for debugging only. Real images come from a Dockerfile, so that the build is repeatable.

### Environment variables

```bash
docker run --rm -e GREETING=hi alpine sh -c 'echo $GREETING'

# An env file: one KEY=value per line
cat > app.env <<EOF
DATABASE_URL=postgres://app:secret@db:5432/app
LOG_LEVEL=debug
EOF
docker run --rm --env-file app.env alpine env
```

Environment variables are visible in `docker inspect`. Do not use them for high-value secrets in production; see section 11.

---

## 4. Images

An image is an ordered stack of read-only layers plus a small config file. Layers are content-addressed and shared, so ten images built on the same base store that base once.

### How an image name is built

```text
[registry/][namespace/]repository[:tag][@digest]

nginx                              -> docker.io/library/nginx:latest
grafana/grafana:12.0               -> docker.io/grafana/grafana:12.0
ghcr.io/acme/api:1.4.2             -> GitHub Container Registry
registry.example.com:5000/team/app:dev
nginx@sha256:0a1b...               -> exact content, never changes
```

`latest` is only the default tag name. It does not mean "newest" and it moves. Pin a specific version in anything you deploy.

### Everyday image commands

```bash
docker pull nginx:1.27                 # download
docker pull --platform linux/arm64 nginx:1.27
docker images                          # list local images (same as: docker image ls)
docker image ls --filter dangling=true # untagged leftovers
docker image inspect nginx:1.27        # config, layers, env, entrypoint
docker history nginx:1.27              # one line per layer, with sizes
docker tag nginx:1.27 registry.example.com/web:1.27   # add another name
docker push registry.example.com/web:1.27
docker rmi nginx:1.27                  # remove (same as: docker image rm)
docker image prune                     # delete dangling images
docker image prune -a                  # delete every image no container uses
```

### Moving images without a registry

```bash
docker save -o web.tar nginx:1.27      # image with layers and tags
docker load -i web.tar

# Copy straight to another host over SSH
docker save myapp:1.0 | gzip | ssh user@server 'gunzip | docker load'
```

`save`/`load` work on images. `export`/`import` work on a container's flattened filesystem and lose history and metadata.

### Pinning by digest

```bash
docker pull nginx:1.27
docker inspect --format '{{index .RepoDigests 0}}' nginx:1.27
# nginx@sha256:...

docker run -d nginx@sha256:<digest>
```

A tag can be repointed by its publisher; a digest cannot. Use digests where reproducibility or supply-chain safety matters.

### Choosing a base image

| Base | Typical size | Good for | Watch out for |
| --- | --- | --- | --- |
| `ubuntu`, `debian` | 30-80 MB | Familiar tooling, broad package support | Larger attack surface |
| `*-slim` (for example `python:3.13-slim`) | 30-150 MB | Sensible default for most apps | Some build tools missing |
| `alpine` | about 5 MB | Small images, simple static tools | Uses musl libc; some native packages misbehave or build slowly |
| Distroless (`gcr.io/distroless/...`) | 2-30 MB | Production runtime with no shell or package manager | Harder to debug |
| `scratch` | 0 MB | Fully static binaries (Go, Rust) | Nothing inside: no CA certs, no users, no shell |

---

## 5. Writing Dockerfiles

A Dockerfile is a list of instructions, run top to bottom, where each instruction that changes the filesystem adds a layer. A good one is short, ordered for caching, and ends as a non-root user.

### A minimal example

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

```bash
docker build -t myapp:1.0 .
docker run --rm -p 8000:8000 myapp:1.0
```

The first line selects the Dockerfile syntax version, which lets BuildKit use current features without upgrading Docker.

### Instruction reference

| Instruction | Purpose | Example |
| --- | --- | --- |
| `FROM` | Base image; starts a build stage | `FROM node:24-slim AS build` |
| `RUN` | Run a command at build time, save the result as a layer | `RUN apt-get update && apt-get install -y curl` |
| `COPY` | Copy files from the build context or another stage | `COPY --chown=app:app . /app` |
| `ADD` | Like COPY, plus remote URLs and auto-extracting tar files | `ADD rootfs.tar.gz /` |
| `WORKDIR` | Set (and create) the working directory | `WORKDIR /app` |
| `ENV` | Set an environment variable for build and runtime | `ENV NODE_ENV=production` |
| `ARG` | Build-time variable, not present at runtime | `ARG APP_VERSION=dev` |
| `EXPOSE` | Document the port the app listens on | `EXPOSE 8080` |
| `USER` | Switch the user for later instructions and at runtime | `USER 10001` |
| `CMD` | Default command or default arguments | `CMD ["node", "server.js"]` |
| `ENTRYPOINT` | The executable that always runs | `ENTRYPOINT ["/usr/local/bin/app"]` |
| `VOLUME` | Declare a path that should be a volume | `VOLUME /var/lib/data` |
| `LABEL` | Attach metadata | `LABEL org.opencontainers.image.source="https://github.com/acme/api"` |
| `HEALTHCHECK` | Command Docker runs to test health | `HEALTHCHECK CMD curl -f http://localhost:8080/health` |
| `SHELL` | Change the shell used by shell-form instructions | `SHELL ["/bin/bash", "-o", "pipefail", "-c"]` |
| `STOPSIGNAL` | Signal sent by `docker stop` | `STOPSIGNAL SIGQUIT` |
| `ONBUILD` | Instruction that runs when another image builds FROM this one | `ONBUILD COPY . /app` |

### `RUN`: combine, clean up, fail loudly

```dockerfile
# Each RUN is a layer. Install and clean up in the same layer,
# otherwise the deleted files still take space in the earlier layer.
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*

# Heredoc form for longer scripts
RUN <<EOF
set -eux
groupadd --gid 10001 app
useradd --uid 10001 --gid app --create-home app
EOF
```

### `COPY` vs `ADD`

Use `COPY`. Reach for `ADD` only when you want its extras (extracting a local tar archive, or fetching a URL or Git repository).

```dockerfile
COPY package.json package-lock.json ./      # specific files first, for caching
COPY --chown=node:node . .                  # set ownership while copying
COPY --chmod=755 entrypoint.sh /usr/local/bin/
COPY --from=build /app/dist ./dist          # from another stage
COPY --from=nginx:1.27 /etc/nginx/nginx.conf /tmp/nginx.conf   # from another image
```

### `CMD` vs `ENTRYPOINT`

`ENTRYPOINT` is the program; `CMD` is its default arguments. Arguments after the image name in `docker run` replace `CMD` and are appended to `ENTRYPOINT`.

```dockerfile
ENTRYPOINT ["ping"]
CMD ["-c", "3", "localhost"]
```

```bash
docker run pinger                  # runs: ping -c 3 localhost
docker run pinger -c 1 1.1.1.1     # runs: ping -c 1 1.1.1.1
docker run --entrypoint sh -it pinger   # replace the entrypoint
```

| Dockerfile has | `docker run image` runs | `docker run image foo` runs |
| --- | --- | --- |
| `CMD ["a"]` only | `a` | `foo` |
| `ENTRYPOINT ["e"]` only | `e` | `e foo` |
| `ENTRYPOINT ["e"]` and `CMD ["a"]` | `e a` | `e foo` |

### Exec form vs shell form

```dockerfile
CMD ["node", "server.js"]     # exec form: node is PID 1 and receives signals
CMD node server.js            # shell form: runs under /bin/sh -c; signals may not reach node
```

Prefer exec form for `CMD` and `ENTRYPOINT`. With shell form, `docker stop` often waits the full timeout and then kills the process, because the shell does not forward SIGTERM.

An entrypoint script should end with `exec "$@"` so the real process replaces the shell:

```bash
#!/bin/sh
set -e
# one-off setup, for example run migrations
./migrate.sh
exec "$@"
```

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

### `ARG` vs `ENV`

```dockerfile
ARG NODE_VERSION=24            # usable in FROM
FROM node:${NODE_VERSION}-slim

ARG APP_VERSION=dev            # build-time only
ENV APP_VERSION=${APP_VERSION} # persist it into the runtime environment
LABEL org.opencontainers.image.version=${APP_VERSION}
```

```bash
docker build --build-arg APP_VERSION=1.4.2 --build-arg NODE_VERSION=22 -t api:1.4.2 .
```

| | `ARG` | `ENV` |
| --- | --- | --- |
| Available during build | Yes | Yes |
| Available in the running container | No | Yes |
| Set from the command line | `--build-arg` | `-e` at run time |
| Safe for secrets | No (shows in `docker history`) | No |

### `HEALTHCHECK`

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -fsS http://localhost:8000/health || exit 1
```

### Complete examples by language

Node.js API:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

FROM node:24-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Python web app:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
COPY . .
RUN useradd --create-home --uid 10001 app
USER app
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

Go service (static binary, distroless runtime):

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Java (Maven build, JRE runtime):

```dockerfile
# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -q dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Static site (build with Node, serve with nginx):

```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

---

## 6. Building well

Fast, small, repeatable builds come from four habits: keep the build context small, order instructions for the cache, use multi-stage builds, and let BuildKit handle caches and secrets.

### The build command

```bash
docker build -t myapp:1.0 .                         # build from ./Dockerfile
docker build -t myapp:1.0 -f docker/Dockerfile.prod .
docker build -t myapp:1.0 -t myapp:latest .         # several tags
docker build --build-arg APP_VERSION=1.0 -t myapp:1.0 .
docker build --target build -t myapp:build .        # stop at a named stage
docker build --no-cache -t myapp:1.0 .              # ignore the cache
docker build --pull -t myapp:1.0 .                  # re-check the base image
docker build --progress=plain -t myapp:1.0 .        # full, unfolded output
docker build --check .                              # lint the Dockerfile only
docker build -t myapp https://github.com/acme/api.git#main   # build from Git
```

The final `.` is the **build context**: the directory whose files `COPY` can see. Docker sends it to the builder, so a huge context makes every build slow.

### `.dockerignore`

```gitignore
# .dockerignore
.git
node_modules
dist
__pycache__
*.pyc
.venv
.env
.env.*
*.log
Dockerfile*
compose*.yaml
coverage
.DS_Store
```

It keeps the context small, stops secrets such as `.env` from being copied into images, and prevents needless cache misses.

### Order instructions for the cache

Docker reuses a layer if the instruction and its inputs are unchanged. Once one layer changes, every layer after it is rebuilt. So put what changes rarely first.

```dockerfile
# Slow: any source change reinstalls every dependency
FROM node:24-slim
WORKDIR /app
COPY . .
RUN npm ci
CMD ["node", "server.js"]
```

```dockerfile
# Fast: dependencies are reinstalled only when the lock file changes
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

### Multi-stage builds

Compile in one stage, copy only the result into a small final stage. Compilers, dev dependencies and source code never reach production.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim AS build
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# An extra stage for tests; built only when asked for
FROM build AS test
COPY . .
RUN pip install pytest && pytest -q

# Keep the runtime stage last: a build without --target builds the last stage
FROM python:3.13-slim AS runtime
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY . .
USER 10001
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
```

```bash
docker build --target runtime -t app:1.0 .
docker build --target test .         # run tests as part of a build
```

### BuildKit mounts: caches, secrets, SSH

BuildKit is the default builder. Its `RUN --mount` options exist only for the duration of that instruction and never end up in a layer.

```dockerfile
# syntax=docker/dockerfile:1

# Cache mount: package downloads survive between builds
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends build-essential

# Bind mount: use files without copying them into a layer
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install -r /tmp/requirements.txt

# Secret mount: available to this command, absent from the image
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci

# SSH mount: clone a private repository with your agent's key
RUN --mount=type=ssh git clone git@github.com:acme/private-lib.git
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t app .
docker build --secret id=API_TOKEN,env=API_TOKEN -t app .   # from an env variable
docker build --ssh default -t app .
```

Never pass secrets through `ARG` or `ENV`, and never `COPY` them in and delete them later. They stay readable in the image history.

### Multi-platform images with Buildx

```bash
# One-time: create a builder that can target several platforms
docker buildx create --name multi --use
docker buildx inspect --bootstrap

# Build for Intel and ARM, push one multi-arch tag
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/acme/api:1.4.2 \
  --push .

docker buildx imagetools inspect ghcr.io/acme/api:1.4.2   # see the platforms
```

Emulated builds are slow. For compiled languages, build natively on the build machine and cross-compile:

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.25 AS build
ARG TARGETOS TARGETARCH
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/server .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/server /server
ENTRYPOINT ["/server"]
```

### Sharing the build cache (CI)

```bash
docker buildx build \
  --cache-from type=registry,ref=ghcr.io/acme/api:buildcache \
  --cache-to   type=registry,ref=ghcr.io/acme/api:buildcache,mode=max \
  -t ghcr.io/acme/api:1.4.2 --push .
```

### Bake: several builds from one file

```hcl
# docker-bake.hcl
group "default" {
  targets = ["api", "worker"]
}

target "api" {
  context    = "./api"
  tags       = ["ghcr.io/acme/api:latest"]
  platforms  = ["linux/amd64", "linux/arm64"]
}

target "worker" {
  context    = "./worker"
  tags       = ["ghcr.io/acme/worker:latest"]
}
```

```bash
docker buildx bake            # build every target in the default group
docker buildx bake api --push
```

### Scaffolding and attestations

```bash
docker init        # Docker Desktop: generates Dockerfile, compose.yaml, .dockerignore

# Attach a software bill of materials and build provenance to the pushed image
docker buildx build --sbom=true --provenance=mode=max -t ghcr.io/acme/api:1.4.2 --push .
```

### Keeping images small

- Start from a slim, distroless or scratch base.
- Use multi-stage builds; copy only the artefacts.
- Install and clean up in the same `RUN`.
- Add `--no-install-recommends` (apt) or `--no-cache` (apk); skip pip's cache with `--no-cache-dir` when not using a cache mount.
- Keep `.dockerignore` current.
- Check where the bytes are: `docker history myapp:1.0`, or the open-source tool `dive`.

---

## 7. Storage: volumes, bind mounts, tmpfs

A container's own filesystem is deleted with the container, so anything that must survive goes in a mount. Use a **volume** for application data, a **bind mount** to share host files (mostly in development), and **tmpfs** for scratch data that must never touch disk.

| | Volume | Bind mount | tmpfs |
| --- | --- | --- | --- |
| Lives in | Docker's storage area (`/var/lib/docker/volumes`) | Any host path you choose | Host memory |
| Managed by | Docker (`docker volume ...`) | You | Docker |
| Survives container removal | Yes | Yes (it is a host directory) | No |
| Portable across hosts | Yes, no host paths involved | No, depends on host layout | Yes |
| Typical use | Databases, uploads, caches | Source code in dev, config files | Secrets, temp files |

### Volumes

```bash
docker volume create pgdata
docker volume ls
docker volume inspect pgdata
docker volume rm pgdata
docker volume prune            # remove unused anonymous volumes
docker volume prune -a         # remove all unused volumes, named ones too

# Use it
docker run -d --name db \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  postgres:17

# Prove the data survives
docker rm -f db
docker run -d --name db -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data postgres:17
```

> **PostgreSQL 18 and later:** the official image moved its data directory. Mount the volume at `/var/lib/postgresql`, not `/var/lib/postgresql/data`. The examples in this guide use version 17, where the old path is correct.

A named volume is created on first use. If the volume is empty and the image has files at the mount path, Docker copies them into the volume once.

### Bind mounts

```bash
# Live-edit a static site
docker run -d --name site -p 8080:80 \
  -v "$PWD/public":/usr/share/nginx/html:ro \
  nginx:1.27

# Mount a single config file (:ro = the container cannot modify it, see below)
docker run -d -p 8080:80 \
  -v "$PWD/nginx.conf":/etc/nginx/nginx.conf:ro \
  nginx:1.27

# Development: mount the source, keep the container's node_modules
docker run --rm -it -p 3000:3000 \
  -v "$PWD":/app \
  -v /app/node_modules \
  -w /app node:24 npm run dev
```

The second `-v /app/node_modules` is an anonymous volume. It shadows the host's `node_modules` so that modules built for the host OS do not leak into the Linux container.

### `-v` and `--mount` say the same thing

```bash
# Short syntax
-v pgdata:/var/lib/postgresql/data
-v "$PWD/conf":/etc/app:ro

# Long syntax: more typing, more explicit, errors on a missing bind source
--mount type=volume,source=pgdata,target=/var/lib/postgresql/data
--mount type=bind,source="$PWD/conf",target=/etc/app,readonly
--mount type=tmpfs,target=/tmp,tmpfs-size=64m
```

With `-v`, a missing host path is silently created as an empty directory owned by root. With `--mount type=bind`, it is an error. That makes `--mount` the safer choice in scripts.

### Read-only mounts: `:ro`

Mounts are read-write by default: a process in the container can change or delete the files in your volume or host directory. Adding `ro` as the third field of `-v` makes that one mount read-only **from inside the container**.

```text
-v  "$PWD/public" : /usr/share/nginx/html : ro
    source          target in container     options (comma-separated)
```

```bash
mkdir -p demo && echo hello > demo/file.txt

docker run --rm -v "$PWD/demo":/data:ro alpine cat /data/file.txt
# hello

docker run --rm -v "$PWD/demo":/data:ro alpine touch /data/new.txt
# touch: /data/new.txt: Read-only file system

# The host can still write, and the container sees the change
docker run -d --name reader -v "$PWD/demo":/data:ro alpine sleep 300
echo changed > demo/file.txt
docker exec reader cat /data/file.txt      # changed
docker inspect -f '{{range .Mounts}}{{.Destination}} rw={{.RW}}{{println}}{{end}}' reader
# /data rw=false
docker rm -f reader
```

Every way to write it:

| Where | Syntax |
| --- | --- |
| `-v`, bind mount | `-v "$PWD/conf":/etc/app:ro` |
| `-v`, named volume | `-v pgdata:/data:ro` |
| `-v`, with another option | `-v "$PWD/conf":/etc/app:ro,Z` |
| `--mount` | `--mount type=bind,source="$PWD/conf",target=/etc/app,readonly` (`ro` also works) |
| Compose, short syntax | `- ./conf:/etc/app:ro` |
| Compose, long syntax | `read_only: true` on the volume entry |

```yaml
services:
  web:
    image: nginx:1.27
    volumes:
      - ./public:/usr/share/nginx/html:ro
      - type: bind                      # long syntax, same effect
        source: ./nginx.conf
        target: /etc/nginx/nginx.conf
        read_only: true
```

The opposite, `:rw`, is the default and rarely written out.

**When to use it.** Use `:ro` for everything the container only needs to read: config files, certificates, static sites, init scripts, a volume you are backing up. A bug or a compromised process then cannot alter those files. Leave it off for database directories, uploads, caches, and source code when a tool writes build output into it.

**What it does not do:**

- **It does not freeze the files.** The host, and any other container that mounts the same source read-write, can still change them.
- **It does not hide the files.** The container can still read everything in the mount, secrets included.
- **It does not cover the rest of the container.** `:ro` applies to one mount. The separate `--read-only` flag (Compose: a service-level `read_only: true`) makes the container's root filesystem read-only, but volumes and bind mounts stay writable unless they also have `:ro`. Use both for hardening (section 11).
- **It does not make the Docker socket safe.** With `-v /var/run/docker.sock:/var/run/docker.sock:ro` a container can still send any command to the Docker API. `:ro` protects the socket file, not what is sent through it.

**Common surprises:**

- **`Read-only file system` is not a permission problem.** `chown`, `chmod` and running as root do not help. Remove `:ro`, or point the app's writes at another path.
- **Some entrypoints modify their config at startup**, for example with `chown` or `sed -i`, and fail or warn on a `:ro` mount. Check `docker logs`.
- **To allow writes in one subdirectory**, put a second mount on top. The subdirectory must already exist in the source, because Docker cannot create the mount point inside a read-only mount:

  ```bash
  mkdir -p app/tmp
  docker run --rm -v "$PWD/app":/app:ro --tmpfs /app/tmp alpine touch /app/tmp/ok
  ```

- **An edited single-file mount can look stale**, with or without `:ro`. Many editors save by replacing the file, while the container keeps the original one. Restart the container, or mount the parent directory instead.
- **Other filesystems mounted below the source** become read-only too only on Linux kernel 5.12 or later; on older kernels they stay writable. With `--mount`, add `readonly,bind-propagation=rprivate,bind-recursive=readonly` to get an error instead of a silent fallback.

### tmpfs

```bash
docker run --rm --tmpfs /tmp:rw,size=64m,noexec alpine df -h /tmp
```

### Backup and restore a volume

```bash
# Backup: mount the volume read-only next to a host directory, tar it
docker run --rm \
  -v pgdata:/data:ro \
  -v "$PWD":/backup \
  alpine tar czf /backup/pgdata-$(date +%F).tar.gz -C /data .

# Restore into a (new) volume
docker run --rm \
  -v pgdata:/data \
  -v "$PWD":/backup \
  alpine sh -c "cd /data && tar xzf /backup/pgdata-2026-11-17.tar.gz"
```

For databases, stop the container first or, better, use the database's own dump tool:

```bash
docker exec db pg_dump -U postgres app > backup.sql
docker exec -i db psql -U postgres app < backup.sql

docker exec mysql sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > all.sql
```

### Sharing data between containers

```bash
docker volume create shared
docker run -d --name writer -v shared:/data alpine \
  sh -c 'while true; do date >> /data/log.txt; sleep 5; done'
docker run --rm -v shared:/data:ro alpine tail -n 3 /data/log.txt
```

### Network storage (NFS) through the local driver

```bash
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=10.0.0.10,rw,nfsvers=4 \
  --opt device=:/exports/data \
  nfsdata
```

### Permission problems

A bind-mounted file keeps its host owner (numeric UID and GID). If the container runs as UID 10001 and the host directory belongs to UID 1000, writes fail.

```bash
# Option 1: run the container as your own user
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/work -w /work alpine touch made-by-me

# Option 2: give the directory to the container's UID
sudo chown -R 10001:10001 ./data

# SELinux hosts (Fedora, RHEL): relabel the bind mount
docker run -v "$PWD/data":/data:Z myapp
```

---

## 8. Networking

Containers on the same user-defined network reach each other by container name; nothing is reachable from outside the host until you publish a port. Those two rules cover most of Docker networking.

### Network drivers

| Driver | What it does | Use it for |
| --- | --- | --- |
| `bridge` (default network) | Private network on the host; containers reach each other by IP only | Quick one-off containers |
| `bridge` (user-defined) | Same, plus built-in DNS by container name and better isolation | Almost everything on a single host |
| `host` | Container shares the host's network stack; no port mapping | Maximum network performance, tools that need host networking |
| `none` | No network at all | Batch jobs that must be offline |
| `overlay` | Network spanning several Docker hosts | Swarm services |
| `macvlan` / `ipvlan` | Container gets its own address on the physical LAN | Legacy apps that must appear as real hosts |

### Containers talking to each other

```bash
docker network create backend

docker run -d --name db --network backend \
  -e POSTGRES_PASSWORD=secret postgres:17

# "db" resolves through Docker's built-in DNS
docker run --rm --network backend postgres:17 \
  psql "postgres://postgres:secret@db:5432/postgres" -c "select version();"

docker run --rm --network backend alpine ping -c 2 db
```

The database port is not published, so it is reachable from the `backend` network only. That is the right default for databases.

### Publishing ports

```bash
docker run -d -p 8080:80 nginx:1.27              # all host interfaces, port 8080
docker run -d -p 127.0.0.1:8080:80 nginx:1.27    # localhost only
docker run -d -p 8080:80/tcp -p 8080:80/udp app  # TCP and UDP
docker run -d -p 80 nginx:1.27                   # random host port
docker run -d -P nginx:1.27                      # publish every EXPOSEd port to random ports
docker port <container>                          # see what was assigned
```

`EXPOSE` in a Dockerfile is documentation. Only `-p` or `-P` opens a port on the host.

> **Warning:** Docker writes its own firewall rules, and published ports bypass host firewalls such as `ufw`. `-p 5432:5432` on a public server exposes the database to the internet even if `ufw` says the port is closed. Bind to `127.0.0.1`, or do not publish the port at all.

### Managing networks

```bash
docker network ls
docker network inspect backend
docker network create --subnet 172.28.0.0/16 --gateway 172.28.0.1 custom
docker network create --internal isolated       # no route to the outside world
docker network create --ipv6 dualstack
docker network connect backend web              # attach a running container
docker network disconnect backend web
docker network rm backend
docker network prune
```

### Several networks, aliases, static addresses

```bash
docker network create frontend
docker network create backend

docker run -d --name api --network backend --network-alias api.internal myapi
docker network connect frontend api      # api is now on both networks

docker run -d --name fixed --network custom --ip 172.28.0.50 nginx:1.27
```

A common layout: a reverse proxy on `frontend` and `backend`, the app on `backend` only, the database on `backend` only. The proxy is the only container with a published port.

### Reaching the host from a container

```bash
# Docker Desktop: works out of the box
docker run --rm alpine ping -c 1 host.docker.internal

# Linux engine: add the mapping yourself
docker run --rm --add-host=host.docker.internal:host-gateway alpine ping -c 1 host.docker.internal
```

### Other useful flags

```bash
docker run --network host nginx:1.27            # share the host network (Linux; opt-in on Docker Desktop 4.34+)
docker run --network none alpine ip addr        # loopback only
docker run --network container:web nicolaka/netshoot   # share another container's network
docker run --dns 1.1.1.1 --dns-search example.com alpine nslookup api
docker run --hostname worker-1 alpine hostname
docker run --add-host db.local:10.0.0.5 alpine getent hosts db.local
```

### Why the default bridge is different

Containers started without `--network` join the default `bridge` network. There they can reach each other by IP address but not by name. Create your own network (or use Compose, which does it for you) and name resolution works.

---

## 9. Docker Compose

Compose describes a whole application (services, networks, volumes) in one YAML file and manages it with one command. It is the standard way to run multi-container apps in development and on a single server.

### What you need to know first

- The command is `docker compose` (a space, not a hyphen). It ships as a CLI plugin with Docker Desktop and as the `docker-compose-plugin` package on Linux. The old Python `docker-compose` (v1) is retired.
- The current major version is v5. The project jumped from v2 to v5 to avoid confusion with the old "version 2" and "version 3" file formats ([Compose releases](https://github.com/docker/compose/releases)).
- Name the file `compose.yaml`. `docker-compose.yml` still works.
- The top-level `version:` key is obsolete. Leave it out.

### A first Compose file

```yaml
# compose.yaml
services:
  web:
    image: nginx:1.27
    ports:
      - "8080:80"
    volumes:
      - ./public:/usr/share/nginx/html:ro
```

```bash
docker compose up -d      # create and start everything in the background
docker compose ps         # status
docker compose logs -f    # follow the logs
docker compose down       # stop and remove containers and networks
```

### A realistic application: web + database + cache

```yaml
# compose.yaml
name: shop

services:
  web:
    build:
      context: .
      target: runtime
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
      REDIS_URL: redis://cache:6379/0
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    restart: unless-stopped
    networks: [frontend, backend]

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped
    networks: [backend]

  cache:
    image: redis:7
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    restart: unless-stopped
    networks: [backend]

volumes:
  pgdata:
  redisdata:

networks:
  frontend:
  backend:
```

```bash
# .env (next to compose.yaml, never committed)
DB_PASSWORD=change-me
```

What Compose does with this file:

1. Creates the networks `shop_frontend` and `shop_backend` and the volumes `shop_pgdata` and `shop_redisdata`.
2. Builds the `web` image from the local Dockerfile.
3. Starts `db` and `cache`, waits until `db` reports healthy, then starts `web`.
4. Makes every service reachable from the others by its service name (`db`, `cache`, `web`).

### Command reference

| Command | What it does |
| --- | --- |
| `docker compose up -d` | Create and start all services in the background |
| `docker compose up -d --build` | Rebuild images first |
| `docker compose up -d web` | Start one service and its dependencies |
| `docker compose up -d --force-recreate` | Recreate containers even if nothing changed |
| `docker compose up -d --scale worker=3` | Run three copies of a service |
| `docker compose up --wait` | Return only when services are running and healthy |
| `docker compose down` | Stop and remove containers and networks |
| `docker compose down -v` | Also delete named volumes (data loss) |
| `docker compose down --rmi local` | Also delete locally built images |
| `docker compose stop` / `start` / `restart` | Stop, start, restart without removing |
| `docker compose ps` | List the project's containers |
| `docker compose ls` | List Compose projects on this host |
| `docker compose logs -f --tail 100 web` | Follow one service's logs |
| `docker compose exec web sh` | Shell in a running service container |
| `docker compose run --rm web pytest` | One-off container for a command |
| `docker compose build` | Build or rebuild images |
| `docker compose build --no-cache web` | Rebuild one service from scratch |
| `docker compose pull` | Pull newer images |
| `docker compose push` | Push built images |
| `docker compose config` | Print the final, merged, interpolated file |
| `docker compose top` | Processes in each container |
| `docker compose images` | Images used by the project |
| `docker compose cp web:/app/log.txt .` | Copy files in or out |
| `docker compose watch` | Sync or rebuild on file changes |

`exec` runs inside an existing container. `run` starts a new one; it does not publish the service's ports unless you add `--service-ports`.

### Service options you will use most

```yaml
services:
  api:
    image: ghcr.io/acme/api:1.4.2        # use a prebuilt image ...
    build:                                # ... or build one (or both: build and tag)
      context: ./api
      dockerfile: Dockerfile
      target: runtime
      args:
        APP_VERSION: "1.4.2"
    container_name: api                   # fixed name (prevents scaling)
    command: ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]
    entrypoint: ["/usr/local/bin/docker-entrypoint.sh"]
    working_dir: /app
    user: "10001:10001"
    ports:
      - "8000:8000"                       # host:container
      - "127.0.0.1:9229:9229"             # bind to localhost only
    expose:
      - "8000"                            # documentation; visible to other services anyway
    environment:
      LOG_LEVEL: info
      DEBUG: "false"
    env_file:
      - .env.api
    volumes:
      - uploads:/app/uploads              # named volume
      - ./config:/app/config:ro           # bind mount, read-only for the container
      - type: tmpfs
        target: /tmp
    networks:
      - backend
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped               # no | always | on-failure | unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 10s
    stop_grace_period: 30s
    init: true                            # run a tiny init as PID 1
    read_only: true                       # root filesystem only; mounts use :ro
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    labels:
      com.example.team: payments
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

### Environment variables: three different mechanisms

| Mechanism | Where it applies | Example |
| --- | --- | --- |
| `.env` file next to `compose.yaml` | Substitutes `${VAR}` **in the Compose file itself** | `image: myapp:${TAG:-latest}` |
| `environment:` | Sets variables **inside the container** | `LOG_LEVEL: debug` |
| `env_file:` | Loads a file of variables **into the container** | `env_file: [.env.api]` |

```yaml
services:
  web:
    image: "ghcr.io/acme/web:${TAG:-latest}"     # default if TAG is unset
    environment:
      API_KEY: ${API_KEY:?API_KEY must be set}    # fail with a message if missing
      LOG_LEVEL: ${LOG_LEVEL:-info}
```

```bash
TAG=1.4.2 docker compose up -d                 # shell variables win over .env
docker compose --env-file .env.staging up -d   # use another env file
docker compose config                          # check what the values resolved to
```

### Startup order and health

`depends_on` alone only orders container start; it does not wait for the service to be ready. Add a healthcheck and a condition.

```yaml
services:
  migrate:
    build: .
    command: ["python", "manage.py", "migrate"]
    depends_on:
      db:
        condition: service_healthy

  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully   # wait for the one-off job
```

Healthcheck recipes for common services:

```yaml
# PostgreSQL
test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
# MySQL
test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
# MariaDB (script included in the official image)
test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
# Redis
test: ["CMD", "redis-cli", "ping"]
# HTTP service with curl in the image
test: ["CMD", "curl", "-fsS", "http://localhost:8080/health"]
```

`$$` escapes the dollar sign so the variable is expanded inside the container, not by Compose.

### Networking in Compose

Compose creates one default network per project and attaches every service to it. Service names are DNS names.

```yaml
services:
  proxy:
    image: nginx:1.27
    ports: ["80:80"]
    networks: [public, internal]
  app:
    build: .
    networks: [internal]          # not reachable from outside
  db:
    image: postgres:17
    networks: [internal]

networks:
  public:
  internal:
    internal: true                # no outbound internet access either
```

Joining a network that another project created:

```yaml
networks:
  shared:
    external: true
    name: company-shared
```

### Volumes in Compose

```yaml
services:
  db:
    image: postgres:17
    volumes:
      - pgdata:/var/lib/postgresql/data            # named volume
      - ./initdb:/docker-entrypoint-initdb.d:ro    # bind mount (relative to the file)

volumes:
  pgdata:                    # created and managed by this project
  archive:
    external: true           # must already exist; Compose will not delete it
```

`docker compose down` keeps named volumes. `docker compose down -v` deletes them.

### Profiles: optional services

```yaml
services:
  web:
    build: .
  db:
    image: postgres:17
  adminer:
    image: adminer
    ports: ["8081:8080"]
    profiles: [debug]
  mailhog:
    image: mailhog/mailhog
    profiles: [debug, mail]
```

```bash
docker compose up -d                        # web and db only
docker compose --profile debug up -d        # plus adminer and mailhog
COMPOSE_PROFILES=mail docker compose up -d  # same idea through an env variable
```

### Multiple files: overrides per environment

Compose automatically merges `compose.override.yaml` on top of `compose.yaml`. Keep shared settings in the base file and differences in overrides.

```yaml
# compose.yaml (base)
services:
  web:
    image: ghcr.io/acme/web:${TAG:-latest}
    environment:
      LOG_LEVEL: info
```

```yaml
# compose.override.yaml (development, picked up automatically)
services:
  web:
    build: .
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    environment:
      LOG_LEVEL: debug
```

```yaml
# compose.prod.yaml
services:
  web:
    restart: always
    ports:
      - "127.0.0.1:8000:8000"
    deploy:
      resources:
        limits:
          memory: 512M
```

```bash
docker compose up -d                                          # base + override
docker compose -f compose.yaml -f compose.prod.yaml up -d     # base + prod
docker compose -f compose.yaml -f compose.prod.yaml config    # inspect the merge
```

### `include`, `extends` and YAML anchors

```yaml
# Pull in another Compose file as part of this project
include:
  - ./monitoring/compose.yaml

# Reuse a block within one file
x-common: &common
  restart: unless-stopped
  logging:
    driver: json-file
    options: { max-size: "10m", max-file: "3" }

services:
  api:
    <<: *common
    build: ./api
  worker:
    <<: *common
    build: ./worker
    command: ["python", "worker.py"]
  scheduler:
    extends:
      service: worker            # inherit from another service
    command: ["python", "scheduler.py"]
```

### Compose Watch: live development

```yaml
services:
  web:
    build: .
    ports: ["3000:3000"]
    develop:
      watch:
        - action: sync             # copy changed files into the container
          path: ./src
          target: /app/src
          ignore:
            - node_modules/
        - action: rebuild          # rebuild the image when dependencies change
          path: package.json
        - action: sync+restart     # copy, then restart the container
          path: ./config
          target: /app/config
```

```bash
docker compose watch          # or: docker compose up --watch
```

### Secrets and configs

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

  proxy:
    image: nginx:1.27
    configs:
      - source: nginx_conf
        target: /etc/nginx/nginx.conf

secrets:
  db_password:
    file: ./secrets/db_password.txt     # or: environment: DB_PASSWORD

configs:
  nginx_conf:
    file: ./nginx.conf
```

Secrets are mounted as files under `/run/secrets/`. They do not appear in `docker inspect` output the way environment variables do. Many official images accept a `*_FILE` variable for this purpose.

### Example: WordPress with MariaDB

```yaml
services:
  wordpress:
    image: wordpress:6
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: ${WP_DB_PASSWORD}
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mariadb:11
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: ${WP_DB_PASSWORD}
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  wp_data:
  db_data:
```

### Example: reverse proxy, API, worker, database

```yaml
name: platform

services:
  proxy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    networks: [edge, app]
    restart: unless-stopped

  api:
    build: ./api
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
      QUEUE_URL: redis://queue:6379/0
    depends_on:
      db: { condition: service_healthy }
      queue: { condition: service_started }
    networks: [app, data]
    restart: unless-stopped

  worker:
    build: ./api
    command: ["python", "worker.py"]
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
      QUEUE_URL: redis://queue:6379/0
    depends_on:
      db: { condition: service_healthy }
    networks: [data]
    deploy:
      replicas: 2
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10
    networks: [data]
    restart: unless-stopped

  queue:
    image: redis:7
    networks: [data]
    restart: unless-stopped

volumes:
  pgdata:
  caddy_data:

networks:
  edge:
  app:
  data:
    internal: true
```

```text
# Caddyfile: automatic HTTPS for the domain, proxy to the api service
app.example.com {
    reverse_proxy api:8000
}
```

Only the proxy publishes ports. The database and queue sit on an internal network that has no route to the internet.

### Project names and running several copies

```bash
docker compose -p staging up -d        # project name "staging"
docker compose -p review-42 up -d      # an isolated second copy of the same stack
docker compose -p review-42 down -v
```

By default the project name is the directory name. It prefixes container, network and volume names, which is why two checkouts of the same repository in different folders do not collide.

### Updating a running stack

```bash
docker compose pull            # fetch newer images
docker compose up -d           # recreate only the services whose image or config changed
docker image prune -f          # clean up the old images
```

---

## 10. Registries and distribution

A registry stores images and serves them to `docker pull`; you either use a hosted one or run your own. This section covers both, with the self-hosted route in detail.

### Working with any registry

```bash
docker login                               # Docker Hub
docker login ghcr.io                       # another registry
echo "$TOKEN" | docker login ghcr.io -u USERNAME --password-stdin   # non-interactive (CI)

docker tag myapp:1.0 ghcr.io/acme/myapp:1.0
docker push ghcr.io/acme/myapp:1.0
docker push --all-tags ghcr.io/acme/myapp
docker pull ghcr.io/acme/myapp:1.0
docker logout ghcr.io
```

The registry is part of the image name. An image without a registry prefix means Docker Hub.

Credentials are stored in `~/.docker/config.json`. On a desktop, Docker uses the OS keychain. On a Linux server they are stored base64-encoded (not encrypted) unless you configure a credential helper such as `pass` or `secretservice`.

### Hosted registries

| Registry | Address | Log in with |
| --- | --- | --- |
| Docker Hub | `docker.io` (default) | `docker login` with an access token |
| GitHub Container Registry | `ghcr.io` | A personal access token, or `GITHUB_TOKEN` in Actions |
| GitLab Container Registry | `registry.gitlab.com` | A deploy token or CI job token |
| Amazon ECR | `<account>.dkr.ecr.<region>.amazonaws.com` | `aws ecr get-login-password` |
| Google Artifact Registry | `<region>-docker.pkg.dev` | `gcloud auth configure-docker` |
| Azure Container Registry | `<name>.azurecr.io` | `az acr login` |

```bash
# Amazon ECR
aws ecr get-login-password --region eu-south-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-south-1.amazonaws.com
```

### Tagging strategy

```bash
VERSION=1.4.2
SHA=$(git rev-parse --short HEAD)

docker build -t ghcr.io/acme/api:$VERSION \
             -t ghcr.io/acme/api:1.4 \
             -t ghcr.io/acme/api:sha-$SHA .
docker push --all-tags ghcr.io/acme/api
```

- Deploy an immutable tag (full version or commit SHA), never `latest`.
- Moving tags such as `1.4` or `stable` are a convenience for humans.
- For the strictest reproducibility, deploy by digest: `ghcr.io/acme/api@sha256:...`.

### Hosting a private registry: the options

| Option | What you get | Choose it when |
| --- | --- | --- |
| Distribution (`registry:3` image) | The reference registry server. Small, stateless, basic auth, no UI | You want something simple for a team or a CI system |
| Harbor | Projects, role-based access, UI, vulnerability scanning, replication, retention rules | Several teams share the registry, or you need governance |
| GitLab, Gitea or Forgejo built-in registry | Registry tied to your Git server's users and permissions | You already self-host one of them |
| Nexus or Artifactory | Registry alongside npm, Maven, PyPI repositories | You want one artefact store for everything |

The rest of this section builds a production-grade registry with the official `registry:3` image.

### Step 1: a registry on localhost (two minutes)

```bash
docker run -d --name registry --restart always \
  -p 127.0.0.1:5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:3

docker pull alpine:3.21
docker tag alpine:3.21 localhost:5000/alpine:3.21
docker push localhost:5000/alpine:3.21

curl http://localhost:5000/v2/_catalog          # {"repositories":["alpine"]}
docker rmi localhost:5000/alpine:3.21
docker pull localhost:5000/alpine:3.21
```

Docker allows plain HTTP for `localhost` only. Any other hostname requires HTTPS, and basic authentication requires HTTPS as well.

### Step 2: add users

The registry accepts only bcrypt entries in its password file, so always use the `-B` flag.

```bash
mkdir -p registry/auth registry/certs && cd registry

# Create the first user (the httpd image ships the htpasswd tool)
docker run --rm --entrypoint htpasswd httpd:2 -Bbn alice 'S3cure-pass' > auth/htpasswd

# Add more users
docker run --rm --entrypoint htpasswd httpd:2 -Bbn ci 'another-pass' >> auth/htpasswd
```

### Step 3a: TLS with your own certificate

Use this when you already have a certificate (from your company CA, or from Let's Encrypt via certbot). Copy `fullchain.pem` and `privkey.pem` into `registry/certs/`.

```yaml
# registry/compose.yaml
services:
  registry:
    image: registry:3
    restart: unless-stopped
    ports:
      - "443:5000"
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/fullchain.pem
      REGISTRY_HTTP_TLS_KEY: /certs/privkey.pem
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - registry-data:/var/lib/registry
      - ./certs:/certs:ro
      - ./auth:/auth:ro

volumes:
  registry-data:
```

### Step 3b: TLS through a reverse proxy (automatic certificates)

Usually simpler: the registry stays on an internal network and Caddy obtains and renews a Let's Encrypt certificate. You need a DNS record for the domain and ports 80 and 443 open.

```yaml
# registry/compose.yaml
services:
  registry:
    image: registry:3
    restart: unless-stopped
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - registry-data:/var/lib/registry
      - ./auth:/auth:ro

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy-data:/data

volumes:
  registry-data:
  caddy-data:
```

```text
# registry/Caddyfile
registry.example.com {
    reverse_proxy registry:5000
}
```

If you prefer nginx, these are the settings that matter:

```nginx
server {
    listen 443 ssl;
    server_name registry.example.com;
    ssl_certificate     /etc/letsencrypt/live/registry.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/registry.example.com/privkey.pem;

    client_max_body_size 0;           # image layers can be large
    chunked_transfer_encoding on;

    location /v2/ {
        proxy_pass http://registry:5000;
        proxy_set_header Host              $http_host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 900;
    }
}
```

### Step 4: use it

```bash
docker compose up -d

docker login registry.example.com          # alice / S3cure-pass
docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker push registry.example.com/team/myapp:1.0

# On any other machine
docker login registry.example.com
docker pull registry.example.com/team/myapp:1.0
```

In a Compose file on your servers, reference the image by its full name and log in once on that host:

```yaml
services:
  web:
    image: registry.example.com/team/myapp:1.0
```

### Internal hostnames: self-signed certificates and private CAs

For a registry that only lives on an internal network, create a certificate with the right subject alternative names and tell each Docker host to trust it.

```bash
# On the registry host
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout certs/privkey.pem -out certs/fullchain.pem \
  -subj "/CN=registry.internal" \
  -addext "subjectAltName=DNS:registry.internal,IP:10.0.0.5"

# On every Docker host that pulls from it (Linux)
sudo mkdir -p /etc/docker/certs.d/registry.internal:5000
sudo cp fullchain.pem /etc/docker/certs.d/registry.internal:5000/ca.crt
```

The directory name must match the registry address exactly, including the port. On Docker Desktop, add the certificate to the operating system's trust store and restart Docker Desktop.

### Lab only: allow plain HTTP

```json
{
  "insecure-registries": ["registry.internal:5000"]
}
```

Put this in `/etc/docker/daemon.json` (or Docker Desktop's Docker Engine settings) and restart the daemon. Traffic and credentials then travel unencrypted, so never do this outside an isolated test network.

### Configuration file and object storage

Environment variables map onto the registry's YAML configuration: `REGISTRY_STORAGE_DELETE_ENABLED` is `storage.delete.enabled`. For larger setups, mount a config file. In `registry:3` it lives at `/etc/distribution/config.yml` (version 2 images used `/etc/docker/registry/config.yml`).

```yaml
# registry/config.yml
version: 0.1
log:
  level: info
storage:
  s3:
    region: eu-south-1
    bucket: acme-registry
  delete:
    enabled: true
  cache:
    blobdescriptor: inmemory
http:
  addr: :5000
auth:
  htpasswd:
    realm: Registry Realm
    path: /auth/htpasswd
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
```

```yaml
services:
  registry:
    image: registry:3
    volumes:
      - ./config.yml:/etc/distribution/config.yml:ro
      - ./auth:/auth:ro
    environment:
      REGISTRY_STORAGE_S3_ACCESSKEY: ${S3_ACCESS_KEY}
      REGISTRY_STORAGE_S3_SECRETKEY: ${S3_SECRET_KEY}
```

With object storage (S3, Google Cloud Storage, Azure Blob) the registry container is stateless, so you can run several behind a load balancer. With the default filesystem storage, the `registry-data` volume is the registry: back it up.

### Browse the registry through its API

```bash
curl -u alice https://registry.example.com/v2/_catalog
# {"repositories":["team/myapp"]}

curl -u alice https://registry.example.com/v2/team/myapp/tags/list
# {"name":"team/myapp","tags":["1.0"]}
```

The plain registry has no web interface. If you want one, add a UI container in front of it (for example the open-source `joxit/docker-registry-ui`), or move to Harbor.

### Delete images and reclaim disk space

Deleting is two steps: remove the manifest through the API, then run the garbage collector to remove unreferenced layers. Deletion must be enabled (`REGISTRY_STORAGE_DELETE_ENABLED: "true"`).

```bash
REG=https://registry.example.com
REPO=team/myapp
TAG=1.0

# 1. Find the manifest digest for the tag
DIGEST=$(curl -sI -u alice:'S3cure-pass' \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  -H "Accept: application/vnd.oci.image.manifest.v1+json" \
  -H "Accept: application/vnd.docker.distribution.manifest.list.v2+json" \
  -H "Accept: application/vnd.docker.distribution.manifest.v2+json" \
  "$REG/v2/$REPO/manifests/$TAG" \
  | awk 'tolower($1)=="docker-content-digest:" {print $2}' | tr -d '\r')

# 2. Delete the manifest
curl -u alice:'S3cure-pass' -X DELETE "$REG/v2/$REPO/manifests/$DIGEST"

# 3. Garbage-collect: dry run first, then for real
docker compose exec registry registry garbage-collect --dry-run /etc/distribution/config.yml
docker compose exec registry registry garbage-collect --delete-untagged /etc/distribution/config.yml
```

Garbage collection is a stop-the-world operation. Run it in a quiet window with pushes paused; a push that lands mid-collection can lose layers.

### A pull-through cache for Docker Hub

A mirror keeps local copies of images pulled from Docker Hub. It speeds up CI and softens Docker Hub's pull limits.

```yaml
# mirror/compose.yaml
services:
  mirror:
    image: registry:3
    restart: unless-stopped
    ports:
      - "127.0.0.1:5001:5000"        # put TLS in front of it, as above
    environment:
      REGISTRY_PROXY_REMOTEURL: https://registry-1.docker.io
      # Optional: authenticate upstream for higher limits
      # REGISTRY_PROXY_USERNAME: your-hub-user
      # REGISTRY_PROXY_PASSWORD: your-hub-token
    volumes:
      - mirror-data:/var/lib/registry

volumes:
  mirror-data:
```

```json
{
  "registry-mirrors": ["https://mirror.example.com"]
}
```

Add that to `/etc/docker/daemon.json` on each client and restart Docker. A registry running as a mirror is read-only: run a second instance for your own pushes.

### Use the private registry from Kubernetes and CI

```bash
# Kubernetes: store the credentials, then reference them from the pod spec
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=ci \
  --docker-password='another-pass'
```

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: web
      image: registry.example.com/team/myapp:1.0
```

```bash
# CI job
echo "$REGISTRY_PASSWORD" | docker login registry.example.com -u ci --password-stdin
docker build -t registry.example.com/team/myapp:$CI_COMMIT_SHA .
docker push registry.example.com/team/myapp:$CI_COMMIT_SHA
```

### Private registry checklist

- HTTPS with a certificate the clients trust.
- Authentication on; one account per person or system, so that access can be revoked individually.
- Storage on a volume or bucket that is backed up; back up `auth/` and the config too.
- Deletion enabled and garbage collection scheduled, or the disk only grows.
- Disk-usage monitoring and an alert.
- Only the proxy's port is published; the registry port itself stays internal.
- Know the limit: `htpasswd` users can all read and write everything. For per-project permissions, use Harbor or a token-based auth service.

---

## 11. Security

A default container is reasonably isolated but still runs as root with more privileges than most apps need. Hardening is mostly removing things: root, capabilities, write access, secrets in images.

### Run as a non-root user

```dockerfile
FROM python:3.13-slim
RUN groupadd --gid 10001 app \
 && useradd --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY --chown=app:app . .
USER app
CMD ["python", "app.py"]
```

```bash
docker run --rm myapp id                 # uid=10001(app) gid=10001(app)
docker run --rm -u 1000:1000 alpine id   # or force a user at run time
```

Many official images ship a ready-made user: `node` in Node images, `nginx` in `nginxinc/nginx-unprivileged`, `nonroot` in distroless.

### A hardened `docker run`

```bash
docker run -d --name api \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --pids-limit 200 \
  --memory 512m --cpus 1 \
  -p 127.0.0.1:8000:8000 \
  myapp:1.4.2
```

| Flag | Effect |
| --- | --- |
| `--user` | Process does not run as root |
| `--read-only` | Root filesystem is read-only; an attacker cannot drop files there. Mounts need their own [`:ro`](#read-only-mounts-ro) |
| `--tmpfs /tmp` | The app still gets a writable scratch area, in memory |
| `--cap-drop ALL` | Removes every Linux capability; add back only what is needed with `--cap-add` |
| `--security-opt no-new-privileges` | Blocks privilege escalation through setuid binaries |
| `--pids-limit` | Stops fork bombs |
| `--memory`, `--cpus` | One container cannot starve the host |

The same in Compose:

```yaml
services:
  api:
    image: myapp:1.4.2
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    pids_limit: 200
    deploy:
      resources:
        limits: { cpus: "1", memory: 512M }
```

### Things to avoid

| Avoid | Why | Instead |
| --- | --- | --- |
| `--privileged` | Gives the container almost full control of the host | Add the one capability or device you need |
| Mounting `/var/run/docker.sock` | Whoever controls the socket controls the host, even with `:ro` | A socket proxy with a restricted API, or rootless Docker |
| `-v /:/host` | Exposes the entire host filesystem | Mount only the directory you need, with [`:ro`](#read-only-mounts-ro) if it is only read |
| `--network host` for convenience | Removes network isolation | Publish only the ports you need |
| Secrets in `ENV`, `ARG` or `COPY` | Readable by anyone who can pull the image | Build secrets and runtime secrets (below) |
| `latest` and unpinned bases | You do not know what you are running | Pinned versions or digests |
| Publishing database ports on `0.0.0.0` | Docker bypasses host firewalls | Internal network, or bind to `127.0.0.1` |

### Secrets

Build time: use secret mounts (section 6). Run time, in order of preference:

```bash
# 1. Files mounted from a secret store (Compose secrets, Swarm secrets, Kubernetes secrets)
#    The app reads /run/secrets/<name>.

# Swarm
printf 's3cret-value' | docker secret create db_password -
docker service create --name db --secret db_password \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password postgres:17

# 2. Environment variables injected at deploy time from a vault or CI secret store.
#    Acceptable for many setups, but visible in docker inspect and to child processes.
docker run -d --env-file /etc/myapp/prod.env myapp:1.4.2
```

Check that nothing leaked into an image:

```bash
docker history --no-trunc myapp:1.4.2 | grep -iE 'password|token|secret'
docker run --rm myapp:1.4.2 env
```

### Scan images for known vulnerabilities

```bash
# Docker Scout (bundled with Docker Desktop, available as a CLI plugin)
docker scout quickview myapp:1.4.2
docker scout cves myapp:1.4.2
docker scout recommendations myapp:1.4.2    # suggests base image updates

# Open-source scanners
trivy image myapp:1.4.2
grype myapp:1.4.2
```

Scan in CI and fail the build on critical findings. Rebuild regularly, because a base image that was clean last month has new CVEs today.

### Trust what you pull

- Prefer Docker Official Images and verified publishers; read the Dockerfile of anything else.
- Pin bases by version, or by digest for critical services.
- Generate provenance and an SBOM at build time (`--provenance`, `--sbom`; section 6).
- Sign images and verify signatures at deploy time (for example with Sigstore's `cosign`).

### Rootless mode and user namespaces

Rootless mode runs the daemon and containers as an ordinary user. A container escape then lands in an unprivileged account, not in root.

```bash
# After installing docker-ce-rootless-extras and uidmap
dockerd-rootless-setuptool.sh install
systemctl --user enable --now docker
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
docker run --rm hello-world
```

Limits: binding ports below 1024 needs extra setup, and some storage and network features differ.

A lighter alternative keeps the daemon as root but maps container root to an unprivileged host UID:

```json
{
  "userns-remap": "default"
}
```

### Protect the daemon

- Never expose the Docker API on plain TCP (`-H tcp://0.0.0.0:2375`). It is unauthenticated root access.
- For remote management, use SSH: `docker -H ssh://user@host ps` or a Docker context (section 14).
- Keep the engine updated; runc and BuildKit security fixes arrive regularly.

### Security checklist

- [ ] Image runs as a non-root user
- [ ] Minimal base image, pinned version
- [ ] No secrets in the image or its history
- [ ] `.dockerignore` excludes `.env`, keys, `.git`
- [ ] Capabilities dropped, `no-new-privileges` set
- [ ] Read-only root filesystem where the app allows it
- [ ] Memory, CPU and PID limits set
- [ ] Only necessary ports published, bound to the right interface
- [ ] Images scanned in CI and rebuilt on a schedule
- [ ] Docker socket not mounted into application containers

---

## 12. Running reliably

Production containers need four things beyond "it starts": limits, a restart policy, a health check and bounded logs.

### Resource limits

```bash
docker run -d --name api \
  --memory 512m \
  --memory-reservation 256m \
  --memory-swap 512m \
  --cpus 1.5 \
  --cpuset-cpus 0,1 \
  --pids-limit 200 \
  myapp:1.4.2
```

| Flag | Meaning |
| --- | --- |
| `--memory 512m` | Hard memory limit |
| `--memory-reservation 256m` | Soft limit, enforced when the host is short of memory |
| `--memory-swap 512m` | Memory plus swap; equal to `--memory` means no swap |
| `--cpus 1.5` | At most one and a half cores |
| `--cpuset-cpus 0,1` | Pin to cores 0 and 1 |
| `--pids-limit 200` | At most 200 processes |

```bash
docker stats --no-stream                       # current usage against limits
docker update --memory 1g --memory-swap 1g api # change limits on a running container
```

A container that exceeds its memory limit is killed by the kernel. You see exit code 137 and `OOMKilled: true`:

```bash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' api
```

### Restart policies

| Policy | Behaviour |
| --- | --- |
| `no` (default) | Never restart |
| `on-failure[:N]` | Restart on a non-zero exit code, at most N times |
| `always` | Always restart, including after a daemon or host restart |
| `unless-stopped` | Like `always`, except a container you stopped manually stays stopped |

```bash
docker run -d --restart unless-stopped nginx:1.27
docker run -d --restart on-failure:5 myjob
docker update --restart unless-stopped web     # change it later
```

### Health checks

Without a health check Docker only knows whether the process is running, not whether it works.

```bash
docker run -d --name web \
  --health-cmd 'curl -fsS http://localhost/ || exit 1' \
  --health-interval 30s \
  --health-timeout 3s \
  --health-retries 3 \
  --health-start-period 10s \
  nginx:1.27

docker ps                                             # STATUS shows (healthy) or (unhealthy)
docker inspect -f '{{.State.Health.Status}}' web
docker inspect -f '{{json .State.Health}}' web        # last probe results
```

Plain Docker reports an unhealthy container but does not restart it. Compose uses health for `depends_on`; Swarm and Kubernetes replace unhealthy instances.

If the image has no `curl`, use what it does have:

```dockerfile
HEALTHCHECK CMD wget -qO- http://localhost:8080/health || exit 1
HEALTHCHECK CMD ["node", "healthcheck.js"]
HEALTHCHECK CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
```

### Signals, PID 1 and graceful shutdown

`docker stop` sends SIGTERM to PID 1, waits 10 seconds, then sends SIGKILL. For a clean shutdown:

- Use the exec form of `CMD`/`ENTRYPOINT` so your app is PID 1 and receives the signal.
- Handle SIGTERM in the app: stop accepting requests, finish in-flight work, exit.
- Add `--init` (Compose: `init: true`) when the app spawns child processes, so a tiny init reaps zombies and forwards signals.
- Raise the timeout when shutdown legitimately takes longer: `docker stop -t 60`, or `stop_grace_period: 60s` in Compose.

```bash
docker run -d --init --stop-timeout 60 myapp:1.4.2
```

### Logging

Docker stores stdout and stderr through a logging driver.

| Driver | Where logs go | `docker logs` works |
| --- | --- | --- |
| `json-file` (default) | JSON files on the host | Yes |
| `local` | Compact files with rotation built in | Yes |
| `journald` | systemd journal | Yes |
| `syslog`, `fluentd`, `gelf`, `awslogs`, `gcplogs`, `splunk` | An external system | Depends on the driver and settings |
| `none` | Nowhere | No |

The default `json-file` driver does not rotate, so a chatty container can fill the disk. Set limits per container or, better, for the whole daemon:

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 nginx:1.27
```

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

That goes in `/etc/docker/daemon.json`; restart Docker afterwards. It applies to containers created from then on.

### Daemon configuration worth knowing

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "default-address-pools": [{ "base": "10.200.0.0/16", "size": 24 }],
  "data-root": "/mnt/docker-data",
  "metrics-addr": "127.0.0.1:9323"
}
```

| Key | Purpose |
| --- | --- |
| `live-restore` | Containers keep running while the daemon restarts or gets a patch upgrade (not for Swarm services) |
| `default-address-pools` | Choose the subnets Docker networks use, to avoid clashes with your LAN or VPN |
| `data-root` | Move Docker's data to another disk (see the note below for images) |
| `metrics-addr` | Expose daemon metrics for Prometheus |

```bash
sudo systemctl restart docker
docker info | grep -iE 'logging driver|live restore|docker root dir'
```

> **Note:** on fresh installs of Engine 29 and later, images and container layers live in `/var/lib/containerd`, which `data-root` does not move. To relocate them, set `root = "/mnt/containerd-data"` in `/etc/containerd/config.toml`. Installs upgraded from an older version keep everything under `data-root` until you switch them to the containerd image store.

### Monitoring

```bash
docker stats                                    # live resource usage
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}'
docker events --since 1h                        # starts, stops, OOM kills, health changes
docker events --filter event=die --filter event=oom
docker system df                                # disk usage
```

For dashboards and alerts, the common open-source stack is cAdvisor (per-container metrics) with Prometheus and Grafana, plus a log shipper (Fluent Bit, Vector, Grafana Alloy) to a central store.

---

## 13. Debugging and troubleshooting

Start with three commands: `docker ps -a` (did it exit, and with what code), `docker logs` (what did it say), `docker inspect` (how was it configured). Most problems are solved there.

### First response

```bash
docker ps -a --filter name=api                          # status and exit code
docker logs --tail 100 api                              # last output
docker inspect -f '{{.State.ExitCode}} {{.State.Error}} OOM={{.State.OOMKilled}}' api
docker inspect -f '{{json .Config.Cmd}} {{json .Config.Entrypoint}}' api
docker inspect -f '{{json .Mounts}}' api
docker inspect -f '{{json .NetworkSettings.Ports}}' api
docker events --since 10m                               # what the daemon saw
```

### Exit codes

| Code | Meaning | Usual cause |
| --- | --- | --- |
| 0 | Clean exit | The process finished; a one-off command or a daemonising app |
| 1 | Application error | Read the logs |
| 125 | Docker could not run the container | Bad flag, missing image, port conflict |
| 126 | Command found but not executable | Missing execute permission |
| 127 | Command not found | Typo, wrong `PATH`, binary not in the image |
| 137 | Killed with SIGKILL (128 + 9) | Out of memory, or `docker kill` / stop timeout |
| 139 | Segmentation fault (128 + 11) | Native crash, often wrong architecture or libc |
| 143 | Terminated with SIGTERM (128 + 15) | Normal `docker stop` |

### Symptoms, causes, fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Container exits immediately | Main process finished or went to the background | Run the app in the foreground; check `docker logs` |
| `port is already allocated` | Another container or process uses the host port | `docker ps`, `sudo lsof -i :8080`; change the host port |
| `permission denied ... /var/run/docker.sock` | Your user is not in the `docker` group | `sudo usermod -aG docker $USER`, then log in again |
| Browser cannot reach a published port | App listens on `127.0.0.1` inside the container | Make it listen on `0.0.0.0` |
| Service name does not resolve | Containers are on the default bridge or on different networks | Put them on the same user-defined network |
| `exec format error` | Image built for another CPU architecture | Build with `--platform`, or pull the right variant |
| `no space left on device` | Images, build cache or logs filled the disk | `docker system df`, then prune (section 15) |
| Code changes do not show up | Old image still in use, or a cached layer | `docker compose up -d --build`; `--no-cache` if needed |
| `permission denied` on a bind mount | UID mismatch or SELinux | Match the UID, `chown`, or add `:Z` |
| `Read-only file system` | Mount has `:ro`, or the container runs with `--read-only` | Remove `:ro` if the app must write there, or add a volume or tmpfs for that path (section 7) |
| Bind mount is an empty directory | Host path was wrong, so Docker created it | Check the path; use `--mount` to get an error |
| `pull access denied` or `unauthorized` | Not logged in, wrong image name, or private repository | `docker login <registry>`; check the full name |
| `x509: certificate signed by unknown authority` | Registry uses a private CA | Install the CA under `/etc/docker/certs.d/` (section 10) |
| `toomanyrequests` when pulling | Docker Hub pull limit reached | Log in, or use a pull-through cache |
| Container cannot reach the internet | DNS or firewall problem on the host | `docker run --rm alpine nslookup google.com`; check `--dns` and VPN |
| `docker stop` takes 10 seconds | PID 1 ignores SIGTERM | Exec-form `CMD`, `--init`, handle the signal |
| `Cannot connect to the Docker daemon` | Daemon not running, or wrong context | `sudo systemctl start docker`; `docker context ls` |

### Get a shell when the container will not stay up

```bash
# Replace the entrypoint and look around
docker run --rm -it --entrypoint sh myapp:1.4.2

# Start the container with a harmless command, then exec in
docker run -d --name dbg --entrypoint sleep myapp:1.4.2 infinity
docker exec -it dbg sh

# Copy files out of a stopped container
docker cp api:/app/logs ./logs
```

### Debug images that have no shell

```bash
# Attach a toolbox to a running container's network and process namespaces
docker run --rm -it \
  --network container:api \
  --pid container:api \
  nicolaka/netshoot

# inside: curl localhost:8000/health, ss -tlnp, dig db, tcpdump -i eth0, ps aux

# Docker Desktop: get a shell with tools in any container or image, even distroless
docker debug api
```

### Debug the network

```bash
docker network inspect backend                          # who is attached, which IPs
docker exec api getent hosts db                         # does the name resolve?
docker run --rm --network backend nicolaka/netshoot nc -zv db 5432
docker run --rm --network backend curlimages/curl -sv http://api:8000/health
docker port api                                         # what is published
```

### Debug a build

```bash
docker build --progress=plain --no-cache -t myapp .     # see every command's output
docker build --target build -t myapp:build .            # stop at the failing stage ...
docker run --rm -it myapp:build sh                      # ... and poke around in it
docker build --check .                                  # lint the Dockerfile
docker buildx du                                        # build cache usage
```

### Daemon-level problems

```bash
sudo systemctl status docker
sudo journalctl -u docker --since "1 hour ago"
docker info
docker version
docker context ls           # are you talking to the daemon you think you are?
```

---

## 14. Production and CI/CD

The production pattern is always the same: build one image in CI, tag it immutably, push it to a registry, and have servers pull and run that exact image. Never build on the production server and never patch a running container.

### Principles

- One concern per container; scale by running more containers.
- Configuration comes from the environment, not from the image. The same image runs in staging and production.
- Containers are stateless and disposable. State lives in volumes, databases or object storage.
- Logs go to stdout and stderr.
- Every service has a health check, limits and a restart policy.
- Deploy pinned versions; roll back by deploying the previous tag.

### Build and push from GitHub Actions

```yaml
# .github/workflows/docker.yml
name: docker

on:
  push:
    branches: [main]
    tags: ["v*"]

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha

      - uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Action major versions move on; use the latest release of each action when you copy this.

To push to your own registry instead, change the login step:

```yaml
      - uses: docker/login-action@v3
        with:
          registry: registry.example.com
          username: ${{ secrets.REGISTRY_USER }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
```

### The same in GitLab CI

```yaml
# .gitlab-ci.yml
build:
  image: docker:latest
  services:
    - docker:dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
```

### Deploy to a single server with Compose

```bash
# On the server: a directory with compose.yaml, compose.prod.yaml and .env
export TAG=1.4.2
docker compose -f compose.yaml -f compose.prod.yaml pull
docker compose -f compose.yaml -f compose.prod.yaml up -d --wait
docker image prune -f

# Roll back
export TAG=1.4.1
docker compose -f compose.yaml -f compose.prod.yaml up -d --wait
```

Drive a remote server from your machine or CI over SSH, without copying files around:

```bash
docker context create prod --docker "host=ssh://deploy@server.example.com"
docker context ls

docker --context prod ps
docker --context prod compose -f compose.yaml -f compose.prod.yaml up -d

docker context use prod       # make it the default
docker context use default    # switch back
```

With a remote context, bind-mount paths in the Compose file refer to the server's filesystem, not yours.

### Choosing an orchestrator

| | Compose | Swarm | Kubernetes |
| --- | --- | --- | --- |
| Hosts | One | Several | Several to thousands |
| Learning curve | Low | Low to medium | High |
| Self-healing and rescheduling | Restart policy only | Yes | Yes |
| Rolling updates | Recreate per service | Built in | Built in, highly configurable |
| Autoscaling | No | No | Yes |
| Good for | Dev, small production, internal tools | Small clusters with little overhead | Large or fast-growing systems, managed cloud offerings |

### Docker Swarm in ten commands

Swarm is built into Docker Engine and uses the Compose file format.

```bash
docker swarm init --advertise-addr 10.0.0.1          # first manager
docker swarm join --token <token> 10.0.0.1:2377      # run on each worker
docker node ls

docker service create --name web --replicas 3 -p 80:80 nginx:1.27
docker service ls
docker service ps web
docker service scale web=5
docker service update --image nginx:1.28 \
  --update-parallelism 1 --update-delay 10s web      # rolling update
docker service rollback web
docker service logs -f web
```

Deploy a whole Compose file as a stack:

```yaml
# stack.yaml
services:
  web:
    image: ghcr.io/acme/web:1.4.2
    ports: ["80:8000"]
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      restart_policy:
        condition: on-failure
      resources:
        limits: { cpus: "0.5", memory: 256M }
    secrets: [db_password]

secrets:
  db_password:
    external: true
```

```bash
docker stack deploy -c stack.yaml shop
docker stack services shop
docker stack rm shop
```

### Handing the same image to Kubernetes

Kubernetes runs the image you built with Docker unchanged. The concepts map across: a container becomes a pod, a Compose service becomes a Deployment plus a Service, a volume becomes a PersistentVolumeClaim.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: ghcr.io/acme/web:1.4.2
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet: { path: /health, port: 8000 }
          resources:
            limits: { cpu: 500m, memory: 256Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8000
```

```bash
kubectl apply -f web.yaml
kubectl get pods
kubectl set image deployment/web web=ghcr.io/acme/web:1.4.3   # rolling update
kubectl rollout undo deployment/web
```

Docker Desktop includes an optional single-node Kubernetes cluster for trying this locally.

### Production checklist

- [ ] Image built in CI, tagged with version and commit, pushed to a registry
- [ ] Multi-stage build, non-root user, scanned
- [ ] Config and secrets injected at deploy time
- [ ] Health check, restart policy, CPU and memory limits
- [ ] Log rotation or central logging
- [ ] Data in named volumes or managed services, with tested backups
- [ ] Only the reverse proxy is exposed; TLS terminated there
- [ ] A documented rollback: redeploy the previous tag
- [ ] Monitoring and disk-space alerts on the host

---

## 15. Cleanup and maintenance

Docker never deletes anything on its own, so stopped containers, old images, unused volumes and build cache accumulate until the disk is full. Check usage with `docker system df` and prune on a schedule.

### See what uses space

```bash
docker system df          # summary: images, containers, volumes, build cache
docker system df -v       # per-item detail
docker ps -a --size       # writable-layer size per container
docker buildx du          # build cache
```

### Prune by type

```bash
docker container prune                      # all stopped containers
docker image prune                          # dangling (untagged) images
docker image prune -a                       # all images not used by a container
docker image prune -a --filter "until=168h" # ... older than 7 days
docker volume prune                         # unused anonymous volumes
docker volume prune -a                      # all unused volumes (check first)
docker network prune                        # unused networks
docker builder prune                        # dangling build cache
docker builder prune -a --filter "until=72h"
```

### Prune everything

```bash
docker system prune              # stopped containers, unused networks, dangling images, build cache
docker system prune -a           # also every image without a container
docker system prune -a --volumes # also unused anonymous volumes: can delete data
```

`system prune --volumes` leaves named volumes alone; only `docker volume prune -a` removes unused ones. Add `-f` to skip the confirmation prompt in scripts.

### Targeted removal

```bash
docker rm $(docker ps -aq --filter status=exited)      # all exited containers
docker rmi $(docker images -q --filter dangling=true)  # all dangling images
docker rm -f $(docker ps -aq)                          # every container (dev machines only)
docker images --format '{{.Repository}}:{{.Tag}}\t{{.Size}}' | sort -k2 -h
```

### A weekly cleanup job

Save this as `/etc/cron.weekly/docker-prune` and make it executable with `sudo chmod +x`. The `#!/bin/sh` must be the first line.

```bash
#!/bin/sh
docker system prune -af --filter "until=168h"
docker builder prune -af --filter "until=168h"
```

Volumes are left out on purpose. Prune them by hand after checking `docker volume ls`.

### Upgrading

```bash
sudo apt update && sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
docker version
```

With `"live-restore": true` in `daemon.json`, containers keep running through a patch upgrade (29.1.1 to 29.1.2). It is not supported across larger version jumps, so plan for a container restart there. Read the release notes before a major-version jump: Engine 29, for example, raised the minimum supported API version and removed several long-deprecated features ([Engine release notes](https://docs.docker.com/release-notes/docker-ce)).

### Where Docker keeps things (Linux)

| Path | Contents |
| --- | --- |
| `/var/lib/docker/` | Volumes and other daemon data (the `data-root`); also images and containers on installs upgraded from before Engine 29 |
| `/var/lib/containerd/` | Images and container layers on fresh Engine 29+ installs |
| `/var/lib/docker/volumes/` | Named volumes |
| `/etc/docker/daemon.json` | Daemon configuration |
| `/etc/docker/certs.d/` | Per-registry CA certificates |
| `~/.docker/config.json` | Client settings and registry credentials |
| `/var/run/docker.sock` | The API socket |

---

## 16. Cheat sheet

### Containers

```bash
docker run -d --name web -p 8080:80 nginx:1.27   # run in background
docker run -it --rm ubuntu:24.04 bash            # interactive, throwaway
docker ps                                        # running
docker ps -a                                     # all
docker logs -f web                               # follow logs
docker exec -it web sh                           # shell inside
docker stop web && docker rm web                 # stop and remove
docker rm -f web                                 # force remove
docker inspect web                               # full details
docker stats                                     # live resource usage
docker cp web:/etc/nginx/nginx.conf .            # copy a file out
```

### Images

```bash
docker build -t myapp:1.0 .                      # build
docker images                                    # list
docker pull nginx:1.27                           # download
docker tag myapp:1.0 registry.example.com/myapp:1.0
docker push registry.example.com/myapp:1.0
docker rmi myapp:1.0                             # remove
docker history myapp:1.0                         # layers
docker buildx build --platform linux/amd64,linux/arm64 -t user/app:1.0 --push .
```

### Volumes and networks

```bash
docker volume create data
docker volume ls
docker run -v data:/var/lib/data myapp           # named volume
docker run -v "$PWD":/app myapp                  # bind mount
docker run -v "$PWD/conf":/etc/app:ro myapp      # read-only for the container
docker network create backend
docker run -d --network backend --name db -e POSTGRES_PASSWORD=secret postgres:17
docker network inspect backend
```

### Compose

```bash
docker compose up -d                 # start
docker compose up -d --build         # rebuild and start
docker compose ps                    # status
docker compose logs -f web           # logs
docker compose exec web sh           # shell
docker compose run --rm web pytest   # one-off command
docker compose pull && docker compose up -d   # update
docker compose down                  # stop and remove
docker compose down -v               # ... and delete volumes
docker compose config                # show the resolved file
```

### Registry

```bash
docker login registry.example.com
docker logout registry.example.com
curl -u user https://registry.example.com/v2/_catalog
curl -u user https://registry.example.com/v2/<repo>/tags/list
```

### Cleanup

```bash
docker system df                     # disk usage
docker system prune                  # safe cleanup
docker system prune -a --volumes     # also unused images and anonymous volumes
```

### Dockerfile skeleton

```dockerfile
# syntax=docker/dockerfile:1
FROM <base>:<version> AS build
WORKDIR /app
COPY <dependency manifests> ./
RUN <install dependencies>
COPY . .
RUN <build>

FROM <small runtime base>:<version>
WORKDIR /app
COPY --from=build /app/<artefact> ./
USER 10001
EXPOSE <port>
HEALTHCHECK CMD <probe>
CMD ["<executable>", "<arg>"]
```

### Compose skeleton

```yaml
services:
  app:
    build: .
    ports: ["8000:8000"]
    env_file: [.env]
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
    restart: unless-stopped

volumes:
  pgdata:
```

---

## 17. Sources and further reading

Pages checked while writing this guide (November 2026):

- [Docker Engine release notes](https://docs.docker.com/release-notes/docker-ce) — current engine version (29.x) and the changes introduced in 29.0
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) — repository setup and package names
- [Docker Compose releases](https://github.com/docker/compose/releases) — current Compose version (v5.x)

Pages checked for the December 2026 revision:

- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) and [volumes](https://docs.docker.com/engine/storage/volumes/) — `ro`/`readonly` and recursive read-only mounts
- [Daemon configuration](https://docs.docker.com/engine/daemon/) and [live restore](https://docs.docker.com/engine/daemon/live-restore/) — data locations and upgrade limits
- [`docker system prune`](https://docs.docker.com/reference/cli/docker/system/prune/) — what `--volumes` removes
- [PostgreSQL official image](https://hub.docker.com/_/postgres) — the data path change in version 18

Where to go next:

- [Docker documentation](https://docs.docker.com/) — the reference for every command, Dockerfile instruction and Compose key
- The Distribution project (`distribution/distribution` on GitHub) — source and configuration reference for the `registry` image
- `docker <command> --help` — always matches the version you have installed

