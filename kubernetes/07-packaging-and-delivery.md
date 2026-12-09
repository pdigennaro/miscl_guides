# Packaging and delivery

Writing a Deployment once is easy. Delivering the same application to *dev*, *staging* and *production*, again and again, with small differences between them, without copying YAML around, and with a record of who changed what: that is the hard part. This guide is about that part. It covers **Kustomize** (patching plain YAML), **Helm** (templated, versioned packages called charts), how to choose and combine them, **CI/CD pipelines**, **GitOps** with **Argo CD** and **Flux**, **progressive delivery** (canary and blue/green with Argo Rollouts), and promoting images between environments.

The objects being delivered (Deployments, Services, ConfigMaps, Secrets) are explained in [guide 02](02-workloads.md), [guide 03](03-networking.md) and [guide 04](04-configuration-and-storage.md). Watching what you delivered (logs, metrics, alerts) is [guide 08](08-observability-and-troubleshooting.md). RBAC for the delivery tools is [guide 06](06-security.md).

> **Every example was run.** Every file with a `# file:` header was written to disk and applied to a real kind cluster, and every `console` block shows the real command and its real output. In outputs, `<any>` marks text that changes from run to run (ages, random name suffixes, IP addresses, hashes, timestamps), and a line `...` stands for lines left out. Examples that need something this machine does not have (GitHub Actions runners, a cloud registry) are shown without a file header and labeled **not run**.

Versions used (December 2026): Kubernetes 1.37.0 (kind 0.33 node image), `kubectl` 1.37.3 (with its built-in Kustomize 5.8.1), standalone `kustomize` 5.8.3, **Helm 4.3.2**, Argo CD 3.6.4, Flux 2.10.1, Argo Rollouts 1.10.2, the `registry:3` image (CNCF Distribution 3), Docker 29. Helm 4.3.3, a security release, came out on 6 December 2026 while this guide was being tested; nothing shown here changes between 4.3.2 and 4.3.3, but install the newest patch release.

## Table of Contents

1. [The delivery problem](#1-the-delivery-problem)
2. [The lab: a kind cluster, a local registry and the orders images](#2-the-lab-a-kind-cluster-a-local-registry-and-the-orders-images)
3. [Kustomize basics: `kustomization.yaml` and `build`](#3-kustomize-basics-kustomizationyaml-and-build)
4. [Bases and overlays](#4-bases-and-overlays)
5. [Patches: strategic merge and JSON 6902](#5-patches-strategic-merge-and-json-6902)
6. [Generators: ConfigMaps and Secrets with hashes](#6-generators-configmaps-and-secrets-with-hashes)
7. [Images, replicas, replacements and components](#7-images-replicas-replacements-and-components)
8. [Kustomize in practice: validation, diffs, pruning and editing](#8-kustomize-in-practice-validation-diffs-pruning-and-editing)
9. [Helm 4: concepts and what changed since Helm 3](#9-helm-4-concepts-and-what-changed-since-helm-3)
10. [Using charts: repositories, OCI, install, upgrade, rollback, uninstall](#10-using-charts-repositories-oci-install-upgrade-rollback-uninstall)
11. [Values: precedence, `--set` pitfalls, `template`, `lint` and `diff`](#11-values-precedence---set-pitfalls-template-lint-and-diff)
12. [Writing a chart for the orders system](#12-writing-a-chart-for-the-orders-system)
13. [Values schema, dependencies, hooks and tests](#13-values-schema-dependencies-hooks-and-tests)
14. [Library charts](#14-library-charts)
15. [Packaging and publishing charts to an OCI registry](#15-packaging-and-publishing-charts-to-an-oci-registry)
16. [Kustomize versus Helm, and combining them](#16-kustomize-versus-helm-and-combining-them)
17. [CI/CD pipelines](#17-cicd-pipelines)
18. [GitOps principles](#18-gitops-principles)
19. [Argo CD: install, first Application, sync, drift and self-heal](#19-argo-cd-install-first-application-sync-drift-and-self-heal)
20. [Argo CD: Helm charts, sync waves, projects and ApplicationSets](#20-argo-cd-helm-charts-sync-waves-projects-and-applicationsets)
21. [Flux](#21-flux)
22. [Progressive delivery with Argo Rollouts](#22-progressive-delivery-with-argo-rollouts)
23. [Image automation and promotion between environments](#23-image-automation-and-promotion-between-environments)
24. [Secrets in GitOps](#24-secrets-in-gitops)
25. [Legacy you will still see](#25-legacy-you-will-still-see)
26. [Common pitfalls](#26-common-pitfalls)
27. [Cheat sheet](#27-cheat-sheet)
28. [Cleaning up](#28-cleaning-up)
29. [Official references](#29-official-references)

---

## 1. The delivery problem

A real application does not run in one place. The orders system of this series (an `orders-api` web service, a PostgreSQL database and a `shipping` worker) runs at least in:

| Environment | Replicas | Log level | Database | Image |
|---|---|---|---|---|
| dev | 1 | debug | small, throwaway | whatever was built last |
| staging | 2 | info | like production, smaller | the release candidate |
| prod | 3+ | info | big, backed up, with a disruption budget | the approved release |

Most of the YAML is the same everywhere; a few fields differ. The naive answers all fail in a predictable way:

- **Copy the YAML per environment.** Three copies drift apart. A fix made in `prod/` is forgotten in `staging/`, so staging no longer tests what production runs.
- **Edit live objects with `kubectl edit` or `kubectl scale`.** The cluster is now different from every file. Nobody knows the real state, and the next `kubectl apply` silently undoes the change. This is **configuration drift**: the difference between what you *declared* and what *runs*.
- **Use `sed` on YAML in a shell script.** This works until a value contains a slash, a quote or a newline. Nobody can review what the script will produce.

The tools in this guide each solve a piece of the problem:

| Problem | Tool | Section |
|---|---|---|
| One set of manifests, small differences per environment | Kustomize (overlays and patches) | [3](#3-kustomize-basics-kustomizationyaml-and-build) to [8](#8-kustomize-in-practice-validation-diffs-pruning-and-editing) |
| Ship a reusable, configurable, versioned package | Helm charts | [9](#9-helm-4-concepts-and-what-changed-since-helm-3) to [15](#15-packaging-and-publishing-charts-to-an-oci-registry) |
| Build, test, scan and publish on every commit | A CI pipeline | [17](#17-cicd-pipelines) |
| Make the cluster follow Git, detect and undo drift | GitOps: Argo CD, Flux | [18](#18-gitops-principles) to [21](#21-flux) |
| Roll out a new version to a few users first | Argo Rollouts, Flagger | [22](#22-progressive-delivery-with-argo-rollouts) |
| Move a tested image from dev to staging to prod | Image automation and promotion | [23](#23-image-automation-and-promotion-between-environments) |

A word on **declarative** delivery. Every tool here takes *desired state* (files) and makes the cluster match it, as the controllers inside Kubernetes do ([guide 01](01-concepts-and-first-cluster.md)). The difference between tools is *where the files come from* (plain YAML, patched YAML, templates) and *who applies them* (you, a pipeline, or a controller in the cluster).

---

## 2. The lab: a kind cluster, a local registry and the orders images

All examples run on one kind cluster named `g07`, with one control-plane node and one worker. Next to it runs a **local container registry** (the `registry:3` image), which plays the part of Docker Hub, GHCR or ECR: the pipeline pushes images and Helm charts to it, and the cluster pulls from it.

```yaml
# file: kind-g07.yaml
# One control plane and one worker. Port 54780 on the host reaches NodePort 30080
# (the orders-api), port 54790 reaches NodePort 30090 (the in-cluster Git server).
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 54780
        listenAddress: 127.0.0.1
      - containerPort: 30090
        hostPort: 54790
        listenAddress: 127.0.0.1
  - role: worker
```

```console
$ kind create cluster --name g07 --config kind-g07.yaml --wait 180s
Creating cluster "g07" ...
 • Ensuring node image (kindest/node:v1.37.0) 🖼️  ...
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 • Preparing nodes 📦 📦   ...
 ✓ Preparing nodes 📦 📦
 • Writing configuration 📜  ...
 ✓ Writing configuration 📜
 • Starting control-plane 🕹️  ...
 ✓ Starting control-plane 🕹️
 • Installing CNI 🔌  ...
 ✓ Installing CNI 🔌
 • Installing StorageClass 💾  ...
 ✓ Installing StorageClass 💾
 • Joining worker nodes 🚜  ...
 ✓ Joining worker nodes 🚜
 • Waiting ≤ 3m0s for control-plane = Ready ⏳  ...
 ✓ Waiting ≤ 3m0s for control-plane = Ready ⏳
 • Ready after <any>
Set kubectl context to "kind-g07"
You can now use your cluster with:

kubectl cluster-info --context kind-g07

<any>
$ kubectl config use-context kind-g07
Switched to context "kind-g07".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion
NAME                VERSION
g07-control-plane   v1.37.0
g07-worker          v1.37.0
```

### 2.1 A local registry the cluster can pull from

`localhost` inside a kind node is the node container itself, not your machine. So the registry needs a name that works from *both* sides. The pattern from the kind documentation: run the registry on host port 54701, connect it to the `kind` Docker network, and tell **containerd** on each node (the container runtime, [guide 01](01-concepts-and-first-cluster.md)) that `localhost:54701` really means `http://g07-registry:5000`. Node images from kind 0.27 on already read per-registry configuration from `/etc/containerd/certs.d`, so only a `hosts.toml` file is needed.

```bash
# file: registry.sh
# Start a local registry for cluster g07 (idempotent).
set -e
name=g07-registry
if [ "$(docker inspect -f '{{.State.Running}}' $name 2>/dev/null)" != "true" ]; then
  docker pull -q registry:3 >/dev/null
  docker run -d --restart=always --name $name -p 127.0.0.1:54701:5000 registry:3 >/dev/null
fi
docker network connect kind $name 2>/dev/null || true
for node in $(kind get nodes --name g07); do
  docker exec "$node" mkdir -p /etc/containerd/certs.d/localhost:54701
  printf '[host."http://%s:5000"]\n' $name |
    docker exec -i "$node" cp /dev/stdin /etc/containerd/certs.d/localhost:54701/hosts.toml
done
echo "registry localhost:54701 ready for $(kind get nodes --name g07 | wc -l) nodes"
```

```console
$ bash registry.sh
registry localhost:54701 ready for 2 nodes
$ curl -s http://localhost:54701/v2/_catalog
{"repositories":[]}
```

The empty catalog is the registry's HTTP API answering: it has no repositories yet.

### 2.2 The orders-api image

The orders-api is a small Python web service that uses only the standard library, so the image stays small and builds in seconds. It reads its settings from environment variables (`VERSION`, `APP_ENV`, `GREETING`, `DATABASE_URL`, `ERROR_RATE`), answers `GET /` with what it is running, has `/healthz` and `/readyz` probes, stores orders in memory (`POST /orders`), logs one JSON line per request, and exposes Prometheus metrics on `/metrics` (used in [guide 08](08-observability-and-troubleshooting.md)).

```python
# file: app/main.py
"""orders-api: a tiny HTTP service for the Kubernetes guides (standard library only)."""
import json, os, random, signal, sys, threading, time
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

VERSION = os.environ.get("VERSION", "1.0.0")
APP_ENV = os.environ.get("APP_ENV", "dev")
PORT = int(os.environ.get("PORT", "8080"))
GREETING = os.environ.get("GREETING", "hello")
DB_URL = os.environ.get("DATABASE_URL", "")
ERROR_RATE = float(os.environ.get("ERROR_RATE", "0"))   # share of /orders calls that fail

orders, lock = [], threading.Lock()
requests_total = {}          # (method, path, code) -> count
started = time.time()

def log(**fields):
    print(json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()), **fields}), flush=True)

class Handler(BaseHTTPRequestHandler):
    def reply(self, code, body, ctype="application/json"):
        data = body if isinstance(body, bytes) else (json.dumps(body) + "\n").encode()
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)
        path = self.path.split("?")[0]
        with lock:
            key = (self.command, path, code)
            requests_total[key] = requests_total.get(key, 0) + 1
        if path not in ("/healthz", "/readyz", "/metrics"):
            log(level="info", method=self.command, path=path, status=code)

    def do_GET(self):
        path = self.path.split("?")[0]
        if path == "/":
            self.reply(200, {"service": "orders-api", "version": VERSION, "env": APP_ENV,
                             "greeting": GREETING, "pod": os.environ.get("HOSTNAME", "?")})
        elif path == "/healthz":
            self.reply(200, {"status": "ok"})
        elif path == "/readyz":
            ok = not os.path.exists("/tmp/not-ready")
            self.reply(200 if ok else 503, {"ready": ok})
        elif path == "/orders":
            with lock:
                snapshot = list(orders)     # copy under the lock, reply outside it
            self.reply(200, snapshot)
        elif path == "/metrics":
            lines = ["# HELP orders_http_requests_total HTTP requests by method, path and status.",
                     "# TYPE orders_http_requests_total counter"]
            with lock:
                for (m, p, c), n in sorted(requests_total.items()):
                    lines.append(f'orders_http_requests_total{{method="{m}",path="{p}",code="{c}"}} {n}')
                lines += ["# HELP orders_created_total Orders created.", "# TYPE orders_created_total counter",
                          f"orders_created_total {len(orders)}"]
            lines += ["# HELP orders_build_info Build information.", "# TYPE orders_build_info gauge",
                      f'orders_build_info{{version="{VERSION}"}} 1',
                      "# HELP process_start_time_seconds Start time.", "# TYPE process_start_time_seconds gauge",
                      f"process_start_time_seconds {started}"]
            self.reply(200, ("\n".join(lines) + "\n").encode(), "text/plain; version=0.0.4")
        else:
            self.reply(404, {"error": "not found"})

    def do_POST(self):
        if self.path != "/orders":
            return self.reply(404, {"error": "not found"})
        body = self.rfile.read(int(self.headers.get("Content-Length", 0)) or 0)
        if random.random() < ERROR_RATE:
            return self.reply(500, {"error": "simulated failure"})
        try:
            item = json.loads(body or b"{}").get("item", "unknown")
        except ValueError:
            return self.reply(400, {"error": "invalid JSON"})
        with lock:
            order = {"id": len(orders) + 1, "item": item, "status": "NEW"}
            orders.append(order)
        self.reply(201, order)

    def log_message(self, *args):   # silence the default access log; we log JSON ourselves
        pass

def main():
    if os.environ.get("FAIL_ON_START"):
        log(level="error", msg="FAIL_ON_START is set, exiting", reason=os.environ["FAIL_ON_START"])
        sys.exit(1)
    server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)
    signal.signal(signal.SIGTERM, lambda *_: threading.Thread(target=server.shutdown).start())
    log(level="info", msg="orders-api started", version=VERSION, env=APP_ENV, port=PORT)
    server.serve_forever()
    log(level="info", msg="orders-api stopped")

if __name__ == "__main__":
    main()
```

```dockerfile
# file: app/Dockerfile
FROM python:3.15-alpine
# The version is baked into the image at build time (docker build --build-arg VERSION=...).
ARG VERSION=1.0.0
ENV VERSION=$VERSION PYTHONUNBUFFERED=1
WORKDIR /app
COPY main.py .
USER 10001
EXPOSE 8080
CMD ["python", "/app/main.py"]
```

Build it, tag it for the registry and push it. The tag `guide` is the local name; `1.0.0` is the release version that the deployment files will use.

```console
$ docker build -q --build-arg VERSION=1.0.0 -t orders-api:guide app >/dev/null && echo built
built
$ docker tag orders-api:guide localhost:54701/orders-api:1.0.0
$ docker push -q localhost:54701/orders-api:1.0.0
localhost:54701/orders-api:1.0.0
$ curl -s http://localhost:54701/v2/orders-api/tags/list
{"name":"orders-api","tags":["1.0.0"]}
```

A pod in the cluster can now pull `localhost:54701/orders-api:1.0.0`. A quick check, with a throwaway pod:

```console
$ kubectl run pull-test --image=localhost:54701/orders-api:1.0.0 --restart=Never
pod/pull-test created
$ kubectl wait pod/pull-test --for=condition=Ready --timeout=120s
pod/pull-test condition met
$ kubectl get pod pull-test -o jsonpath='{.status.containerStatuses[0].imageID}{"\n"}'
localhost:54701/orders-api@sha256:<any>
$ kubectl delete pod pull-test --wait=false
pod "pull-test" deleted from default namespace
```

> **`kind load docker-image` versus a registry.** `kind load docker-image orders-api:guide --name g07` copies an image straight into every node, with no registry. It is fine for quick tests, but nothing else (Helm, Argo CD, Flux image automation, a pipeline) can *see* such an image, and pods must use `imagePullPolicy: IfNotPresent` or `Never`. A registry is how real clusters get images, so this guide uses one.

### 2.3 A Git server inside the cluster

GitOps tools (sections [18](#18-gitops-principles) to [23](#23-image-automation-and-promotion-between-environments)) pull from Git. Instead of a GitHub account, the lab runs a tiny Git server *in the cluster*: a Python wrapper around `git http-backend`, the CGI program that ships with Git and implements Git's "smart HTTP" protocol (the one `git clone https://...` uses). It allows anonymous push, so it is for a lab only.

```python
# file: gitserver/gitserver.py
"""A minimal smart-HTTP Git server: forwards every request to `git http-backend` (CGI)."""
import os, subprocess
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

ROOT = "/srv/git"

class GitHandler(BaseHTTPRequestHandler):
    def handle_one(self):
        path, _, query = self.path.partition("?")
        env = dict(os.environ, GIT_PROJECT_ROOT=ROOT, GIT_HTTP_EXPORT_ALL="1",
                   REQUEST_METHOD=self.command, PATH_INFO=path.removeprefix("/git"),
                   QUERY_STRING=query, CONTENT_TYPE=self.headers.get("Content-Type", ""),
                   REMOTE_ADDR=self.client_address[0], REMOTE_USER="guide")
        for k, v in self.headers.items():
            env["HTTP_" + k.upper().replace("-", "_")] = v
        if self.headers.get("Transfer-Encoding", "").lower() == "chunked":
            body = b""
            while (size := int(self.rfile.readline().strip(), 16)):
                body += self.rfile.read(size); self.rfile.readline()
            self.rfile.readline()
        else:
            body = self.rfile.read(int(self.headers.get("Content-Length") or 0))
        env["CONTENT_LENGTH"] = str(len(body))
        out = subprocess.run(["git", "http-backend"], input=body, env=env, capture_output=True).stdout
        head, _, payload = out.partition(b"\r\n\r\n")
        status, headers = 200, []
        for line in head.decode().split("\r\n"):
            name, _, value = line.partition(": ")
            if name.lower() == "status":
                status = int(value.split()[0])
            elif name:
                headers.append((name, value))
        self.send_response(status)
        for name, value in headers:
            self.send_header(name, value)
        self.send_header("Content-Length", str(len(payload)))
        self.end_headers()
        self.wfile.write(payload)

    do_GET = do_POST = handle_one

if __name__ == "__main__":
    for repo in os.environ.get("REPOS", "config").split():
        d = f"{ROOT}/{repo}.git"
        if not os.path.isdir(d):
            subprocess.run(["git", "init", "-q", "--bare", "-b", "main", d], check=True)
            subprocess.run(["git", "-C", d, "config", "http.receivepack", "true"], check=True)
        print(f"serving {d} at /git/{repo}.git", flush=True)
    ThreadingHTTPServer(("0.0.0.0", 8080), GitHandler).serve_forever()
```

```dockerfile
# file: gitserver/Dockerfile
FROM python:3.15-alpine
# git-daemon is the Alpine package that contains git-http-backend
RUN apk add --no-cache git git-daemon && mkdir /srv/git && chown 10001 /srv/git
COPY gitserver.py /gitserver.py
USER 10001
ENV PYTHONUNBUFFERED=1
EXPOSE 8080
CMD ["python", "/gitserver.py"]
```

```yaml
# file: gitserver/gitserver.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: git
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: git-server
  namespace: git
spec:
  replicas: 1
  selector:
    matchLabels: {app: git-server}
  template:
    metadata:
      labels: {app: git-server}
    spec:
      containers:
        - name: git
          image: localhost:54701/orders-git:1.0.0
          env:
            - name: REPOS
              value: "orders-config"
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: {path: /git/orders-config.git/info/refs, port: 8080}
          volumeMounts:
            - {name: repos, mountPath: /srv/git}
      volumes:
        - name: repos
          emptyDir: {}        # a lab: the repositories vanish with the pod
---
apiVersion: v1
kind: Service
metadata:
  name: git-server
  namespace: git
spec:
  type: NodePort
  selector: {app: git-server}
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30090        # host port 54790, see kind-g07.yaml
```

```console
$ docker build -q -t localhost:54701/orders-git:1.0.0 gitserver >/dev/null && docker push -q localhost:54701/orders-git:1.0.0
localhost:54701/orders-git:1.0.0
$ kubectl apply -f gitserver/gitserver.yaml
namespace/git created
deployment.apps/git-server created
service/git-server created
$ kubectl -n git rollout status deployment/git-server --timeout=120s
...
deployment "git-server" successfully rolled out
$ curl -sf 'http://127.0.0.1:54790/git/orders-config.git/info/refs?service=git-upload-pack' -o /dev/null && echo reachable
reachable
$ git ls-remote http://127.0.0.1:54790/git/orders-config.git; echo "exit $?"
exit 0
```

(The `curl` line waits until the NodePort answers: right after the rollout, kube-proxy may need a moment to program it.) The repository exists and is empty. Inside the cluster its URL is `http://git-server.git.svc.cluster.local/git/orders-config.git`; from your machine it is `http://127.0.0.1:54790/git/orders-config.git`.

---

## 3. Kustomize basics: `kustomization.yaml` and `build`

**Kustomize** customizes plain Kubernetes YAML *without templates*. You keep valid manifests, and a file named `kustomization.yaml` lists them together with **transformations**: set a namespace, add labels, change an image tag, patch a field, generate a ConfigMap. Kustomize reads that file and prints the transformed YAML. Nothing in the original files changes, and nothing is sent to the cluster until you apply the output.

Kustomize exists in two forms:

- the standalone `kustomize` binary (here 5.8.3): `kustomize build DIR`;
- built into `kubectl`: `kubectl kustomize DIR` (same as `build`) and `kubectl apply -k DIR`, `kubectl diff -k DIR`, `kubectl delete -k DIR`.

The built-in copy lags behind. Check which one you have:

```console
$ kustomize version
5.8.3
$ kubectl version --client
Client Version: v1.37.3
Kustomize Version: v5.8.1
```

`kubectl` 1.37.3 embeds Kustomize 5.8.1, two patch releases behind the standalone binary. For most work that does not matter; when a feature or a fix is new, use the standalone binary and pipe its output to `kubectl apply -f -`.

### 3.1 The orders base

Here are the plain manifests of the orders system. They are complete and valid on their own: `kubectl apply -f` would accept every file. Note what is *not* in them: no namespace, no environment-specific values.

```yaml
# file: orders/base/api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: orders-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: orders-api
    spec:
      containers:
        - name: api
          image: localhost:54701/orders-api:1.0.0
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: orders-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: orders-db
                  key: password
          readinessProbe:
            httpGet: {path: /readyz, port: http}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /healthz, port: http}
          resources:
            requests: {cpu: 50m, memory: 32Mi}
            limits: {memory: 64Mi}
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
spec:
  selector:
    app.kubernetes.io/name: orders-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

```yaml
# file: orders/base/shipping.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: shipping
  template:
    metadata:
      labels:
        app.kubernetes.io/name: shipping
    spec:
      containers:
        - name: worker
          image: busybox:1.37
          command: ["sh", "-c", "while true; do echo \"shipping: polling $ORDERS_URL\"; sleep 30; done"]
          env:
            - name: ORDERS_URL
              value: http://orders-api/orders
          resources:
            requests: {cpu: 10m, memory: 8Mi}
            limits: {memory: 16Mi}
```

```yaml
# file: orders/base/postgres.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: postgres
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:18-alpine
          env:
            - name: POSTGRES_DB
              value: orders
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: {name: orders-db, key: password}
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          ports:
            - {name: pg, containerPort: 5432}
          readinessProbe:
            exec: {command: ["pg_isready", "-U", "postgres"]}
            periodSeconds: 5
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql/data}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: {storage: 1Gi}
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
  ports:
    - {name: pg, port: 5432}
```

And the `kustomization.yaml` that ties them together:

```yaml
# file: orders/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# The files that make up this kustomization, in order.
resources:
  - api.yaml
  - shipping.yaml
  - postgres.yaml

# Added to metadata.labels of every object. includeSelectors: false (the default)
# leaves spec.selector and pod template labels alone; see the text.
labels:
  - pairs:
      app.kubernetes.io/part-of: orders
      app.kubernetes.io/managed-by: kustomize

# Generate a ConfigMap and a Secret from literals (section 6).
configMapGenerator:
  - name: orders-config
    literals:
      - APP_ENV=base
      - GREETING=hello
      - LOG_LEVEL=info
      - DATABASE_URL=postgres://postgres@postgres:5432/orders

secretGenerator:
  - name: orders-db
    literals:
      - password=change-me
```

Render it:

```console
$ kustomize build orders/base | head -40
apiVersion: v1
data:
  APP_ENV: base
  DATABASE_URL: postgres://postgres@postgres:5432/orders
  GREETING: hello
  LOG_LEVEL: info
kind: ConfigMap
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/part-of: orders
  name: orders-config-bghdb4g76g
---
apiVersion: v1
data:
  password: Y2hhbmdlLW1l
kind: Secret
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/part-of: orders
  name: orders-db-cbdk8c6c2d
type: Opaque
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/part-of: orders
  name: orders-api
spec:
  ports:
  - name: http
    port: 80
    targetPort: http
  selector:
    app.kubernetes.io/name: orders-api
---
apiVersion: v1
$ kustomize build orders/base | grep -E '^kind:|^  name:'
kind: ConfigMap
  name: orders-config-bghdb4g76g
kind: Secret
  name: orders-db-cbdk8c6c2d
kind: Service
  name: orders-api
kind: Service
  name: postgres
kind: Deployment
  name: orders-api
kind: Deployment
  name: shipping
kind: StatefulSet
  name: postgres
```

Three things to notice:

1. **Kustomize sorts the output** by kind: Namespaces and ConfigMaps/Secrets before the Deployments that use them, Services before workloads. (The order is "legacy" ordering; `sortOptions: {order: fifo}` in the kustomization keeps the input order instead.)
2. The generated ConfigMap is named `orders-config-<hash>`, and the reference `configMapRef: {name: orders-config}` in the Deployment was **rewritten** to that name. Section [6](#6-generators-configmaps-and-secrets-with-hashes) explains why.
3. The `labels` were added to `metadata.labels` only. The older `commonLabels` field added labels to selectors too, and selectors of a Deployment are **immutable**: adding a label later to `commonLabels` made `kubectl apply` fail on every existing Deployment. `labels` with `includeSelectors: false` is the safe default; set `includeSelectors: true` only for labels that will never change.

### 3.2 `kubectl apply -k` versus `kustomize build | kubectl apply -f -`

Both do the same thing when the built-in Kustomize is recent enough. `apply -k` is shorter; the pipe lets you use the standalone binary, add flags like `--enable-helm`, or save the output to review it.

```console
$ kubectl create namespace orders-base
namespace/orders-base created
$ kubectl apply -k orders/base -n orders-base
configmap/orders-config-bghdb4g76g created
secret/orders-db-cbdk8c6c2d created
service/orders-api created
service/postgres created
deployment.apps/orders-api created
deployment.apps/shipping created
statefulset.apps/postgres created
$ kubectl -n orders-base rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n orders-base rollout status statefulset/postgres --timeout=300s
...
partitioned roll out complete: 1 new pods have been updated...
```

`-n orders-base` works here because no object in the base sets a namespace. An overlay will set it instead (section 4).

`kubectl kustomize` is the same as `kustomize build` but with the embedded version:

```console
$ diff <(kubectl kustomize orders/base) <(kustomize build orders/base) && echo identical
identical
```

### 3.3 Fields of `kustomization.yaml` at a glance

| Field | What it does |
|---|---|
| `resources` | Files, directories (other kustomizations) or remote URLs to include |
| `namespace` | Sets `metadata.namespace` on every namespaced object (and fixes references, e.g. RoleBinding subjects) |
| `namePrefix`, `nameSuffix` | Renames every object and updates references to it |
| `labels`, `commonAnnotations` | Adds labels / annotations (`commonLabels` is the deprecated form) |
| `images` | Changes image name, tag or digest by image name |
| `replicas` | Changes `spec.replicas` by object name |
| `patches` | Strategic merge patches or JSON 6902 patches, from files or inline, with optional targets |
| `configMapGenerator`, `secretGenerator`, `generatorOptions` | Builds ConfigMaps and Secrets from files, literals and env files |
| `replacements` | Copies a field value from one object into fields of others |
| `components` | Includes reusable, optional bundles of changes (`kind: Component`) |
| `crds`, `configurations`, `openapi` | Teach Kustomize about fields in custom resources |
| `helmCharts` | Inflates a Helm chart (needs `--enable-helm`; section [16](#16-kustomize-versus-helm-and-combining-them)) |
| `sortOptions` | Output order: `legacy` (by kind, the default) or `fifo` |
| `buildMetadata` | Adds origin annotations that show which file each object came from |

`buildMetadata: [originAnnotations]` is the debugging tool when an object comes out different from what you expected. A short example:

```yaml
# file: orders/debug-origin/kustomization.yaml
resources:
  - ../base
buildMetadata: [originAnnotations, transformerAnnotations]
```

```console
$ kustomize build orders/debug-origin | sed -n '/^kind: Deployment/,/^spec:/p' | head -19
kind: Deployment
metadata:
  annotations:
    alpha.config.kubernetes.io/transformations: |
      - configuredIn: ../base/kustomization.yaml
        configuredBy:
          apiVersion: builtin
          kind: LabelTransformer
      - configuredIn: ../base/kustomization.yaml
        configuredBy:
          apiVersion: builtin
          kind: LabelTransformer
    config.kubernetes.io/origin: |
      path: ../base/api.yaml
  labels:
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/part-of: orders
  name: orders-api
spec:
```

---

## 4. Bases and overlays

An **overlay** is a kustomization whose `resources` include another kustomization (the **base**), plus the changes for one environment. The base knows nothing about its overlays. The layout most teams use:

```text
orders/
├── base/                  # shared by every environment
│   ├── kustomization.yaml
│   ├── api.yaml  shipping.yaml  postgres.yaml
├── components/            # optional features (section 7)
└── overlays/
    ├── dev/kustomization.yaml
    ├── staging/kustomization.yaml
    └── prod/kustomization.yaml   (+ patch files)
```

### 4.1 The dev overlay

```yaml
# file: orders/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-dev

resources:
  - ../../base
  - namespace.yaml

# Change values of the generated ConfigMap from the base.
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=dev
      - LOG_LEVEL=debug

labels:
  - pairs:
      env: dev
```

```yaml
# file: orders/overlays/dev/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders-dev
```

```console
$ kustomize build orders/overlays/dev | grep -E '^kind:|^  name:|^  namespace:'
kind: Namespace
  name: orders-dev
kind: ConfigMap
  name: orders-config-cttm7969h8
  namespace: orders-dev
kind: Secret
  name: orders-db-cbdk8c6c2d
  namespace: orders-dev
kind: Service
  name: orders-api
  namespace: orders-dev
kind: Service
  name: postgres
  namespace: orders-dev
kind: Deployment
  name: orders-api
  namespace: orders-dev
kind: Deployment
  name: shipping
  namespace: orders-dev
kind: StatefulSet
  name: postgres
  namespace: orders-dev
$ kustomize build orders/overlays/dev | awk 'BEGIN{RS="---\n"} NR==2'
apiVersion: v1
data:
  APP_ENV: dev
  DATABASE_URL: postgres://postgres@postgres:5432/orders
  GREETING: hello
  LOG_LEVEL: debug
kind: ConfigMap
metadata:
  labels:
    app.kubernetes.io/managed-by: kustomize
    app.kubernetes.io/part-of: orders
    env: dev
  name: orders-config-cttm7969h8
  namespace: orders-dev
```

The `namespace` field set `metadata.namespace` on every object, and also renamed the Namespace object itself to `orders-dev` (a Namespace in the resources is treated specially). `behavior: merge` kept the base keys and replaced two of them; the hash changed because the content changed.

### 4.2 Staging and prod

Staging uses a newer image and two replicas. Prod uses three replicas, bigger resources, a PodDisruptionBudget, a different database password (from a file that is *not* committed; see section [24](#24-secrets-in-gitops)) and a patched probe.

```yaml
# file: orders/overlays/staging/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders-staging
resources:
  - ../../base
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=staging
replicas:
  - name: orders-api
    count: 2
images:
  - name: localhost:54701/orders-api
    newTag: 1.1.0
labels:
  - pairs:
      env: staging
```

```yaml
# file: orders/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders-prod
resources:
  - ../../base
  - pdb.yaml
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=prod
      - GREETING=welcome
secretGenerator:
  - name: orders-db
    behavior: replace
    envs:
      - db.env          # password=...; kept out of Git, created by the pipeline
replicas:
  - name: orders-api
    count: 3
images:
  - name: localhost:54701/orders-api
    newTag: 1.0.0
patches:
  - path: api-resources.yaml           # strategic merge patch (section 5)
  - path: api-probe.json6902.yaml      # JSON 6902 patch (section 5)
    target:
      kind: Deployment
      name: orders-api
labels:
  - pairs:
      env: prod
```

```yaml
# file: orders/overlays/prod/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders-api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: orders-api
```

```yaml
# file: orders/overlays/prod/api-resources.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  template:
    spec:
      containers:
        - name: api              # list items are matched by "name", not by position
          resources:
            requests: {cpu: 200m, memory: 64Mi}
            limits: {memory: 128Mi}
```

```yaml
# file: orders/overlays/prod/api-probe.json6902.yaml
- op: replace
  path: /spec/template/spec/containers/0/livenessProbe/periodSeconds
  value: 20
- op: add
  path: /spec/template/spec/containers/0/livenessProbe/failureThreshold
  value: 5
- op: add
  path: /spec/template/spec/terminationGracePeriodSeconds
  value: 45
```

```bash
# file: orders/overlays/prod/db.env
password=pr0d-s3cret-from-the-vault
```

Render the three environments and compare a few fields side by side:

```console
$ for env in dev staging prod; do echo "== $env"; kustomize build orders/overlays/$env | grep -E '^  replicas:|image: localhost|^  namespace: orders' | sort | uniq -c; done
== dev
      1         image: localhost:54701/orders-api:1.0.0
      7   namespace: orders-dev
      3   replicas: 1
== staging
      1         image: localhost:54701/orders-api:1.1.0
      7   namespace: orders-staging
      2   replicas: 1
      1   replicas: 2
== prod
      1         image: localhost:54701/orders-api:1.0.0
      8   namespace: orders-prod
      2   replicas: 1
      1   replicas: 3
```

A plain `diff` between two overlays' output is the quickest review of "what is different in prod":

```console
$ diff -U0 <(kustomize build orders/overlays/staging) <(kustomize build orders/overlays/prod) | grep -E '^[-+] ' | grep -vE 'namespace: orders-|env: (staging|prod)$'
-  APP_ENV: staging
+  APP_ENV: prod
-  GREETING: hello
+  GREETING: welcome
-  name: orders-config-2gg58ggf78
+  name: orders-config-k444k77k8d
-  password: Y2hhbmdlLW1l
+  password: cHIwZC1zM2NyZXQtZnJvbS10aGUtdmF1bHQ=
-  name: orders-db-cbdk8c6c2d
+  name: orders-db-6g7thdhkbd
-  replicas: 2
+  replicas: 3
-              name: orders-db-cbdk8c6c2d
+              name: orders-db-6g7thdhkbd
-            name: orders-config-2gg58ggf78
-        image: localhost:54701/orders-api:1.1.0
+            name: orders-config-k444k77k8d
+        image: localhost:54701/orders-api:1.0.0
+          failureThreshold: 5
+          periodSeconds: 20
-            memory: 64Mi
+            memory: 128Mi
-            cpu: 50m
-            memory: 32Mi
+            cpu: 200m
+            memory: 64Mi
+      terminationGracePeriodSeconds: 45
-              name: orders-db-cbdk8c6c2d
+              name: orders-db-6g7thdhkbd
+  labels:
+  name: orders-api
+  minAvailable: 2
+  selector:
+    matchLabels:
+      app.kubernetes.io/name: orders-api
```

### 4.3 Deploy dev and check

```console
$ kubectl apply -k orders/overlays/dev
namespace/orders-dev created
configmap/orders-config-cttm7969h8 created
secret/orders-db-cbdk8c6c2d created
service/orders-api created
service/postgres created
deployment.apps/orders-api created
deployment.apps/shipping created
statefulset.apps/postgres created
$ kubectl -n orders-dev rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n orders-dev exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello", "pod": "<any>"}
```

Why `127.0.0.1` and not `localhost`? Inside the Alpine-based container, `localhost` resolves to the IPv6 address `::1` first, and the app listens on IPv4 `0.0.0.0` only, so `wget localhost:8080` gets "Connection refused". Small surprises like this are why probes use explicit ports and why you test images the way the cluster runs them.

> **Overlays of overlays.** An overlay can itself be a base: `overlays/prod-eu` can include `../prod` and only change the region. Keep the chain short (two levels is plenty), or nobody can tell where a value comes from without `buildMetadata`.

### 4.4 Remote bases

`resources` can point to a Git URL. Kustomize clones the repository (it needs `git` on the machine) and builds the directory:

```yaml
resources:
  - https://github.com/example/platform//deploy/base?ref=v1.4.0   # "//" separates repo and path
```

Always pin `?ref=` to a tag or commit: without it you get whatever the default branch holds today. Remote bases are slow (a clone per build) and need network access, so most teams vendor them or use a Helm chart instead. The snippet is not run: it points to an example repository.

---

## 5. Patches: strategic merge and JSON 6902

A **patch** changes part of an object. Kustomize understands two patch formats, and both go in the same `patches` field.

| | Strategic merge patch (SMP) | JSON 6902 patch |
|---|---|---|
| Looks like | A partial copy of the object | A list of operations (`add`, `remove`, `replace`, `move`, `copy`, `test`) |
| Lists | Merged by a **merge key** (`name` for containers, `containerPort` for ports...) | Addressed by **index** (`/containers/0`) |
| Good for | Adding or changing fields, readable | Exact surgery: remove one field, change an item in a list without a merge key, custom resources |
| Defined by | Kubernetes (`patchMergeKey` in the API schema) | RFC 6902 |

### 5.1 Strategic merge patch rules, demonstrated

Patches are easiest to understand by trying them. This small lab has one base Deployment with two containers.

```yaml
# file: patchlab/base/deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: {app: web}
spec:
  replicas: 1
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.29-alpine
          args: ["-g", "daemon off;"]
          ports:
            - containerPort: 80
          env:
            - {name: MODE, value: base}
            - {name: COLOR, value: blue}
        - name: log-shipper
          image: busybox:1.37
          command: ["sh", "-c", "tail -f /dev/null"]
```

```yaml
# file: patchlab/base/kustomization.yaml
resources: [deploy.yaml]
```

**Merge by key.** The patch names the container `web`; its `env` list is merged by the `name` key, so `MODE` is replaced, `COLOR` is kept and `DEBUG` is added. The other container is untouched.

```yaml
# file: patchlab/merge/kustomization.yaml
resources: [../base]
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        template:
          spec:
            containers:
              - name: web
                env:
                  - {name: MODE, value: patched}
                  - {name: DEBUG, value: "1"}
```

```console
$ kustomize build patchlab/merge | sed -n '/containers:/,$p'
      containers:
      - args:
        - -g
        - daemon off;
        env:
        - name: MODE
          value: patched
        - name: DEBUG
          value: "1"
        - name: COLOR
          value: blue
        image: nginx:1.29-alpine
        name: web
        ports:
        - containerPort: 80
      - command:
        - sh
        - -c
        - tail -f /dev/null
        image: busybox:1.37
        name: log-shipper
```

Notice the order: the items named in the patch come first, in the patch's order, followed by the base items the patch did not mention. The order of environment variables only matters when one refers to another with `$(VAR)`, but it surprises people reading diffs.

**Lists without a merge key are replaced, not merged.** `args` is a plain list of strings. A patch that sets `args` replaces the whole list:

```yaml
# file: patchlab/replace-list/kustomization.yaml
resources: [../base]
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata: {name: web}
      spec:
        template:
          spec:
            containers:
              - name: web
                args: ["-g", "daemon off; worker_processes 2;"]
```

```console
$ kustomize build patchlab/replace-list | grep -A2 'args:'
      - args:
        - -g
        - daemon off; worker_processes 2;
```

**Deleting.** Set a field to `null` to remove it. To remove a whole list item, use the directive `$patch: delete` on that item:

```yaml
# file: patchlab/delete/kustomization.yaml
resources: [../base]
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata: {name: web}
      spec:
        template:
          spec:
            containers:
              - name: log-shipper
                $patch: delete
              - name: web
                args: null
```

```console
$ kustomize build patchlab/delete | sed -n '/containers:/,$p'
      containers:
      - env:
        - name: MODE
          value: base
        - name: COLOR
          value: blue
        image: nginx:1.29-alpine
        name: web
        ports:
        - containerPort: 80
```

`$patch: replace` on a map or list replaces it completely instead of merging, and `$patch: delete` at the top level of a patch deletes the whole object from the output.

### 5.2 JSON 6902 patches

A JSON patch is a list of operations on **JSON Pointer** paths (`/spec/template/spec/containers/0/image`). In a path, `~1` stands for `/` and `~0` for `~`, which matters for annotation keys such as `prometheus.io/scrape`.

```yaml
# file: patchlab/json/kustomization.yaml
resources: [../base]
patches:
  - target:
      kind: Deployment
      name: web
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/env/0/value
        value: from-json-patch
      - op: remove
        path: /spec/template/spec/containers/1
      - op: add
        path: /spec/template/metadata/annotations
        value:
          prometheus.io/scrape: "true"
      - op: add
        path: /spec/template/metadata/annotations/prometheus.io~1port
        value: "80"
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value: {name: LAST, value: appended}
      - op: test
        path: /spec/replicas
        value: 1
```

```console
$ kustomize build patchlab/json | sed -n '/template:/,$p'
  template:
    metadata:
      annotations:
        prometheus.io/port: "80"
        prometheus.io/scrape: "true"
      labels:
        app: web
    spec:
      containers:
      - args:
        - -g
        - daemon off;
        env:
        - name: MODE
          value: from-json-patch
        - name: COLOR
          value: blue
        - name: LAST
          value: appended
        image: nginx:1.29-alpine
        name: web
        ports:
        - containerPort: 80
```

`env/-` means "append at the end". The `test` operation makes the build **fail** when the value is not what you expect, a guard against patching the wrong thing:

```yaml
# file: patchlab/json-test/kustomization.yaml
resources: [../base]
patches:
  - target: {kind: Deployment, name: web}
    patch: |-
      - op: test
        path: /spec/replicas
        value: 5
      - op: replace
        path: /spec/replicas
        value: 10
```

```console
$ kustomize build patchlab/json-test
Error: testing value /spec/replicas failed: test failed
```

The weakness of JSON patches is the index: if someone adds a container before `web` in the base, `/containers/0` now points to the wrong one. Prefer SMP for lists with merge keys.

### 5.3 Targets: one patch, many objects

A patch with a `target` applies to every object that matches. Targets can select by `group`, `version`, `kind`, `name` (a regular expression), `namespace`, `labelSelector` and `annotationSelector`. When a strategic merge patch has a target, the name in the patch body is ignored, so one patch can change many objects:

```yaml
# file: orders/components-demo/kustomization.yaml
resources: [../base]
patches:
  # Every Deployment gets the same security context.
  - target:
      kind: Deployment
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: any-name-is-ignored
      spec:
        template:
          spec:
            securityContext:
              runAsNonRoot: true
              seccompProfile: {type: RuntimeDefault}
  # Only objects whose name matches the regular expression.
  - target:
      kind: Deployment
      name: "orders-.*"
    patch: |-
      - op: add
        path: /metadata/annotations
        value: {team: orders}
```

```console
$ kustomize build orders/components-demo | grep -E '^  name:|runAsNonRoot|team:'
  name: orders-config-bghdb4g76g
  name: orders-db-cbdk8c6c2d
  name: orders-api
  name: postgres
    team: orders
  name: orders-api
        runAsNonRoot: true
  name: shipping
        runAsNonRoot: true
  name: postgres
```

The StatefulSet is not a Deployment, so it got nothing; `shipping` did not match `orders-.*`, so it got the security context but not the annotation.

### 5.4 Patching custom resources

SMP needs to know the merge keys of each list, and Kustomize only knows them for built-in kinds. For a custom resource (an Argo CD `Application`, a Prometheus `ServiceMonitor`), a strategic merge patch **replaces** lists instead of merging them. Use a JSON 6902 patch for lists in custom resources, or give Kustomize the schema with the `openapi` or `crds` fields.

---

## 6. Generators: ConfigMaps and Secrets with hashes

`configMapGenerator` and `secretGenerator` build ConfigMaps and Secrets from **literals**, **files** and **env files**. Each generated object gets a name suffix that is a **hash of its content**, and every reference to it (in `envFrom`, `env.valueFrom`, `volumes`) is rewritten to the new name.

Why a hash? A pod reads environment variables from a ConfigMap only when it **starts**. If you change a ConfigMap in place, running pods keep the old values, and nothing restarts them. With a hash suffix, changing the content changes the name, which changes the pod template, which makes the Deployment **roll out** new pods. The old ConfigMap stays until it is pruned, so a rollback to the old ReplicaSet still finds its config.

### 6.1 Sources: literals, files, env files

```text
# file: genlab/app.properties
cache.size=256
feature.newCheckout=true
```

```bash
# file: genlab/settings.env
# comments and blank lines are ignored
LOG_LEVEL=warn
REGION=eu-west-1
```

```yaml
# file: genlab/rules.yaml
maxItems: 20
currency: EUR
```

```yaml
# file: genlab/kustomization.yaml
configMapGenerator:
  - name: from-literals
    literals:
      - MODE=fast
      - RETRIES=3
  - name: from-files
    files:
      - app.properties               # key = file name
      - rules=rules.yaml             # key = "rules"
  - name: from-env-file
    envs:
      - settings.env                 # one key per line
secretGenerator:
  - name: api-token
    literals:
      - token=s3cr3t
  - name: tls-demo
    type: kubernetes.io/tls
    files:
      - tls.crt=cert.pem
      - tls.key=key.pem
generatorOptions:
  labels:
    generated-by: kustomize
```

```bash
# file: genlab/make-cert.sh
# A throwaway self-signed certificate for the tls-demo Secret.
openssl req -x509 -newkey rsa:2048 -nodes -days 1 -subj "/CN=demo" \
  -keyout genlab/key.pem -out genlab/cert.pem 2>/dev/null && echo "cert.pem and key.pem written"
```

```console
$ bash genlab/make-cert.sh
cert.pem and key.pem written
$ kustomize build genlab | awk '/^  tls\.(crt|key):/{print "  " $1 " <base64, cut>"; cut=1; next} cut && /^    /{next} {cut=0; print}'
apiVersion: v1
data:
  LOG_LEVEL: warn
  REGION: eu-west-1
kind: ConfigMap
metadata:
  labels:
    generated-by: kustomize
  name: from-env-file-7t5f2b848m
---
apiVersion: v1
data:
  app.properties: |
    # file: genlab/app.properties
    cache.size=256
    feature.newCheckout=true
  rules: |
    # file: genlab/rules.yaml
    maxItems: 20
    currency: EUR
kind: ConfigMap
metadata:
  labels:
    generated-by: kustomize
  name: from-files-fb85g248f8
---
apiVersion: v1
data:
  MODE: fast
  RETRIES: "3"
kind: ConfigMap
metadata:
  labels:
    generated-by: kustomize
  name: from-literals-cf792mb4mc
---
apiVersion: v1
data:
  token: czNjcjN0
kind: Secret
metadata:
  labels:
    generated-by: kustomize
  name: api-token-ckd59g56hk
type: Opaque
---
apiVersion: v1
data:
  tls.crt: <base64, cut>
  tls.key: <base64, cut>
kind: Secret
metadata:
  labels:
    generated-by: kustomize
  name: tls-demo-<any>
type: kubernetes.io/tls
```

What to notice:

- Secrets are **base64-encoded** in the output, not encrypted. `secretGenerator` puts plaintext inputs next to your YAML; never commit real secrets that way (section [24](#24-secrets-in-gitops)).
- `envs` files become one key per line; `files` become one key per file, with the file content as the value.
- `generatorOptions` applies to every generator in this kustomization: labels, annotations, `disableNameSuffixHash`, `immutable`.

### 6.2 A config change rolls the Deployment

The dev overlay is deployed. Change one literal and apply again:

```console
$ kubectl -n orders-dev get configmap -l app.kubernetes.io/part-of=orders -o name
configmap/orders-config-cttm7969h8
$ kubectl -n orders-dev get rs -l app.kubernetes.io/name=orders-api -o name | wc -l
1
```

```yaml
# file: orders/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-dev

resources:
  - ../../base
  - namespace.yaml

configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=dev
      - LOG_LEVEL=debug
      - GREETING=hi from dev      # new

labels:
  - pairs:
      env: dev
```

```console
$ kubectl apply -k orders/overlays/dev | grep -v unchanged
configmap/orders-config-2cfdgc7b79 created
deployment.apps/orders-api configured
statefulset.apps/postgres configured
$ kubectl -n orders-dev rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n orders-dev get configmap -l app.kubernetes.io/part-of=orders -o name
configmap/orders-config-2cfdgc7b79
configmap/orders-config-cttm7969h8
$ kubectl -n orders-dev get rs -l app.kubernetes.io/name=orders-api -o name | wc -l
2
$ kubectl -n orders-dev exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hi from dev", "pod": "<any>"}
```

A new ConfigMap, a new ReplicaSet, new pods with the new greeting. The old ConfigMap is still there: `kubectl apply` does not delete objects that are no longer in the files. Pruning is in section [8](#8-kustomize-in-practice-validation-diffs-pruning-and-editing); GitOps tools prune for you.

### 6.3 `behavior`, `disableNameSuffixHash` and when to turn the hash off

- `behavior: create` (default) creates a new object; `merge` adds/overrides keys of a generator with the same name from a base; `replace` throws the base's keys away.
- `options: {disableNameSuffixHash: true}` keeps the plain name. Turn the hash off only when something **outside** Kustomize must find the object by a fixed name (for example, a ConfigMap read by an operator, or one referenced from a Helm chart). You then lose the automatic rollout; use a checksum annotation (Helm, section [12](#12-writing-a-chart-for-the-orders-system)) or `kubectl rollout restart` instead.

```yaml
# file: genlab-nohash/kustomization.yaml
configMapGenerator:
  - name: fixed-name
    literals: [A=1]
    options:
      disableNameSuffixHash: true
      immutable: true
  - name: hashed
    literals: [A=1]
```

```console
$ kustomize build genlab-nohash | grep -E '^  name:|^immutable'
immutable: true
  name: fixed-name
  name: hashed-89g4tffbfk
```

`immutable: true` tells the API server that the data can never change (it refuses updates, and kubelets stop watching it, which saves load on big clusters). With hashed names that is free: a change makes a new object anyway.

> **Kustomize knows where ConfigMaps are referenced** in built-in kinds (Pods, Deployments, CronJobs, ...). In a custom resource it does not, so the reference keeps the old, unhashed name and points to nothing. Teach it with a `configurations:` file (a `nameReference` entry), or turn the hash off for that object.

---

## 7. Images, replicas, replacements and components

### 7.1 `images`

The `images` transformer finds containers (and init containers) whose image **name** matches, and changes the name, the tag or the digest. It is how a pipeline sets "the version to deploy" without editing YAML by hand.

```yaml
# file: imagelab/kustomization.yaml
resources: [../patchlab/base]
images:
  - name: nginx                          # matches nginx:1.29-alpine
    newTag: 1.30-alpine
  - name: busybox
    newName: registry.k8s.io/e2e-test-images/busybox
    newTag: "1.36.1-1"
```

```console
$ kustomize build imagelab | grep 'image:'
        image: nginx:1.30-alpine
        image: registry.k8s.io/e2e-test-images/busybox:1.36.1-1
```

A **digest** pins the exact bytes of an image. Tags can be moved to another image; digests cannot. Production overlays often use digests:

```console
$ cd orders/overlays/staging
$ kustomize edit set image localhost:54701/orders-api@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
$ kustomize build . | grep 'image: localhost'
        image: localhost:54701/orders-api@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
$ kustomize edit set image localhost:54701/orders-api:1.1.0
$ grep -A2 'images:' kustomization.yaml
images:
- name: localhost:54701/orders-api
  newTag: 1.1.0
```

`kustomize edit set image` rewrites `kustomization.yaml` for you. CI pipelines call exactly this command and commit the result (section [23](#23-image-automation-and-promotion-between-environments)). (The digest above is a made-up example; nothing is pulled at build time.)

### 7.2 `replicas`

`replicas` sets `spec.replicas` by object name, for Deployments, ReplicaSets, StatefulSets and ReplicationControllers. It is shorter than a patch, and it is what staging and prod use above. If an **HPA** manages the Deployment ([guide 05](05-scheduling-resources-autoscaling.md)), do *not* set replicas in Git at all: every apply would fight the autoscaler. Remove the field from the manifest instead.

### 7.3 `replacements`: copy a value from one object into others

`replacements` takes a value from a **source** field and writes it into **target** fields. Typical use: the shipping worker needs the URL of the orders Service, and the Service name changes when an overlay adds a `namePrefix`.

```yaml
# file: replacelab/kustomization.yaml
resources:
  - ../orders/base
namePrefix: blue-
replacements:
  - source:
      kind: Service
      name: orders-api           # the name *before* the prefix
      fieldPath: metadata.name   # "blue-orders-api" after the prefix
    targets:
      - select:
          kind: Deployment
          name: shipping
        fieldPaths:
          - spec.template.spec.containers.[name=worker].env.[name=ORDERS_URL].value
        options:
          delimiter: "/"         # the value is split on "/" ...
          index: 2               # ... and only part 2 is replaced
```

```console
$ kustomize build replacelab | grep -A1 'name: ORDERS_URL'
        - name: ORDERS_URL
          value: http://blue-orders-api/orders
$ kustomize build replacelab | grep -E '^  name: '
  name: blue-orders-config-bghdb4g76g
  name: blue-orders-db-cbdk8c6c2d
  name: blue-orders-api
  name: blue-postgres
  name: blue-orders-api
  name: blue-shipping
  name: blue-postgres
```

The URL `http://orders-api/orders` split on `/` gives `["http:", "", "orders-api", "orders"]`; index 2 was replaced with the prefixed Service name. Field paths use `[name=worker]` to select a list item by a field value, which is far safer than a numeric index. `replacements` replaced the older `vars` feature, which is deprecated.

`namePrefix` itself already fixed the references Kustomize knows about: the `configMapRef` and the `secretKeyRef` point to `blue-orders-config-...` and `blue-orders-db-...`. It cannot know that a string inside an environment variable is a Service name; that is what `replacements` is for.

### 7.4 Components: optional features you can mix in

A **component** (`kind: Component`, API `kustomize.config.k8s.io/v1alpha1`) is a reusable bundle of resources, patches and generators that an overlay can *opt into*. Unlike a base, a component is applied **on top of** the overlay that includes it, so it can patch objects that the overlay brought in. Use components for features that some environments have and others do not: monitoring, a debug sidecar, an external database instead of the in-cluster one.

Two components for the orders system:

```yaml
# file: orders/components/metrics/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
  - target:
      kind: Deployment
      name: orders-api
    patch: |-
      - op: add
        path: /spec/template/metadata/annotations
        value:
          prometheus.io/scrape: "true"
          prometheus.io/port: "8080"
          prometheus.io/path: /metrics
```

```yaml
# file: orders/components/external-db/kustomization.yaml
# Use a managed database: drop the in-cluster PostgreSQL and point the app elsewhere.
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
  - patch: |-
      $patch: delete
      apiVersion: apps/v1
      kind: StatefulSet
      metadata:
        name: postgres
  - patch: |-
      $patch: delete
      apiVersion: v1
      kind: Service
      metadata:
        name: postgres
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - DATABASE_URL=postgres://orders@db.prod.example.internal:5432/orders
```

A variant of prod that uses both:

```yaml
# file: orders/overlays/prod-managed-db/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../prod
components:
  - ../../components/metrics
  - ../../components/external-db
```

```console
$ kustomize build orders/overlays/prod-managed-db | grep -E '^kind:'
kind: ConfigMap
kind: Secret
kind: Service
kind: Deployment
kind: Deployment
kind: PodDisruptionBudget
$ kustomize build orders/overlays/prod-managed-db | grep -E 'DATABASE_URL|prometheus.io'
  DATABASE_URL: postgres://orders@db.prod.example.internal:5432/orders
        prometheus.io/path: /metrics
        prometheus.io/port: "8080"
        prometheus.io/scrape: "true"
```

The StatefulSet and its Service are gone, the database URL points to the managed database, and the pods get scrape annotations. Prod itself is unchanged. Components are applied in the order listed, after the overlay's own resources and patches.

---

## 8. Kustomize in practice: validation, diffs, pruning and editing

### 8.1 Validate the output before it reaches the cluster

`kustomize build` checks that the YAML is well formed, not that it is a valid Kubernetes object. **kubeconform** validates every object against the Kubernetes JSON schemas, offline, in milliseconds, which makes it a good first CI step:

```yaml
# file: badlab/kustomization.yaml
resources: [bad.yaml]
```

```yaml
# file: badlab/bad.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bad
spec:
  replicas: "two"
  selector:
    matchLabels: {app: bad}
  template:
    metadata:
      labels: {app: bad}
    spec:
      containers:
        - name: c
          image: busybox:1.37
          imagePullPolicy: Sometimes
```

```console
$ kustomize build orders/overlays/prod | kubeconform -strict -summary -kubernetes-version 1.37.0
Summary: 8 resources found parsing stdin - Valid: 8, Invalid: 0, Errors: 0, Skipped: 0
$ kustomize build badlab | kubeconform -strict -summary -kubernetes-version 1.37.0
stdin - Deployment bad is invalid: problem validating schema. Check JSON formatting: jsonschema validation failed with 'https://raw.githubusercontent.com/yannh/kubernetes-json-schema/master/v1.37.0-standalone-strict/deployment-apps-v1.json#' - at '/spec/replicas': got string, want null or integer
Summary: 1 resource found parsing stdin - Valid: 0, Invalid: 1, Errors: 0, Skipped: 0
```

kubeconform downloads the schemas for the given Kubernetes version the first time (from the `yannh/kubernetes-json-schema` project on GitHub, so the first run needs network; `-schema-location` points it to a local mirror). Custom resources need their own schemas (`-schema-location` with the CRD catalog, or `-ignore-missing-schemas`).

The API server is the final judge: `kubectl apply --dry-run=server` runs admission and validation without storing anything.

```console
$ kustomize build badlab | kubectl apply --dry-run=server -f - 2>&1 | head -3
Error from server (BadRequest): error when creating "STDIN": Deployment in version "v1" cannot be handled as a Deployment: json: cannot unmarshal string into Go struct field DeploymentSpec.spec.replicas of type int32
```

### 8.2 `kubectl diff -k`: what would change?

`kubectl diff` asks the API server to compute the result of a server-side apply and shows a unified diff against the live objects. The exit code is 0 for no changes, 1 for changes, and greater than 1 for errors.

```yaml
# file: orders/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-dev

resources:
  - ../../base
  - namespace.yaml

configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=dev
      - LOG_LEVEL=debug
      - GREETING=hi from dev

replicas:
  - name: shipping
    count: 2                     # new

labels:
  - pairs:
      env: dev
```

```console
$ kubectl diff -k orders/overlays/dev | grep -E '^[-+] |^diff' | grep -v -E 'generation|^diff'; echo "exit ${PIPESTATUS[0]}"
-  replicas: 1
+  replicas: 2
exit 1
```

Run `kubectl diff` in every pull request: reviewers see the effect on the live cluster, not only the change to the YAML.

### 8.3 Pruning: deleting what was removed from the files

`kubectl apply` creates and updates; it never deletes objects that you removed from your files. The old ConfigMaps of section 6 are an example. Three ways to prune:

1. **`kubectl apply --prune`** with a label selector and an allow-list of kinds. It has been in alpha for years and is easy to get wrong (it deletes anything with the label that is not in the current set).
2. **ApplySets** (`kubectl apply --prune --applyset=NAME`, still alpha behind `KUBECTL_APPLYSET=true`): kubectl records the members of the set in a parent object and prunes only those.
3. **A GitOps controller** (Argo CD, Flux) or Helm, which track what they created. This is what most teams use.

An ApplySet demo. The first apply with `--applyset` creates the parent object (a Secret named `orders-dev-set`) and labels every object it applies as a member:

```console
$ kubectl -n orders-dev get configmap -l app.kubernetes.io/part-of=orders -o name
configmap/orders-config-2cfdgc7b79
configmap/orders-config-cttm7969h8
$ KUBECTL_APPLYSET=true kubectl apply -k orders/overlays/dev --prune --applyset=orders-dev-set -n orders-dev
namespace/orders-dev configured
configmap/orders-config-2cfdgc7b79 configured
secret/orders-db-cbdk8c6c2d configured
service/orders-api configured
service/postgres configured
deployment.apps/orders-api configured
deployment.apps/shipping configured
statefulset.apps/postgres configured
$ kubectl -n orders-dev get secret orders-dev-set -o jsonpath='{.metadata.annotations.applyset\.kubernetes\.io/contains-group-kinds}{"\n"}'
ConfigMap,Deployment.apps,Namespace,Secret,Service,StatefulSet.apps
```

Now change the config once more, so that the current ConfigMap becomes obsolete:

```yaml
# file: orders/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: orders-dev

resources:
  - ../../base
  - namespace.yaml

configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=dev
      - LOG_LEVEL=debug
      - GREETING=hi again          # changed

replicas:
  - name: shipping
    count: 2

labels:
  - pairs:
      env: dev
```

```console
$ KUBECTL_APPLYSET=true kubectl apply -k orders/overlays/dev --prune --applyset=orders-dev-set -n orders-dev
namespace/orders-dev unchanged
configmap/orders-config-829762hm2g created
secret/orders-db-cbdk8c6c2d unchanged
service/orders-api unchanged
service/postgres unchanged
deployment.apps/orders-api configured
deployment.apps/shipping unchanged
statefulset.apps/postgres configured
configmap/orders-config-2cfdgc7b79 pruned
$ kubectl -n orders-dev get configmap -l app.kubernetes.io/part-of=orders -o name
configmap/orders-config-829762hm2g
configmap/orders-config-cttm7969h8
```

The ConfigMap that *was a member* of the set was pruned. The oldest one, created in section 6 before the set existed, is still there: ApplySets prune only what they own. Objects created before you adopt a pruning tool must be cleaned up once by hand:

```console
$ kubectl -n orders-dev delete configmap orders-config-cttm7969h8
configmap "orders-config-cttm7969h8" deleted from orders-dev namespace
```

### 8.4 `kustomize edit` and `kustomize create`

`kustomize edit` changes `kustomization.yaml` without hand-editing YAML. It is useful in scripts and pipelines:

```console
$ mkdir -p editlab
$ cd editlab
$ kustomize create --resources ../orders/base --namespace orders-qa
$ kustomize edit add label team:orders --without-selector
$ kustomize edit set replicas orders-api=4
$ kustomize edit add configmap extra --from-literal=FEATURE_X=on
$ kustomize edit set image localhost:54701/orders-api:1.2.0
$ cat kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../orders/base
namespace: orders-qa
labels:
- pairs:
    team: orders
replicas:
- count: 4
  name: orders-api
configMapGenerator:
- literals:
  - FEATURE_X=on
  name: extra
images:
- name: localhost:54701/orders-api
  newTag: 1.2.0
```

Without `--without-selector`, `kustomize edit add label` still writes the deprecated `commonLabels` field (which also changes selectors, section 3.1). The tool lags behind its own recommendations; read what it wrote.

`kustomize edit fix` converts deprecated fields (`commonLabels`, `patchesStrategicMerge`, `patchesJson6902`, `bases`, `vars`) to their current forms; run it on old repositories (section [25](#25-legacy-you-will-still-see)).

### 8.5 Clean up the Kustomize demos

```console
$ kubectl delete namespace orders-base orders-dev --wait=false
namespace "orders-base" deleted
namespace "orders-dev" deleted
```

---

## 9. Helm 4: concepts and what changed since Helm 3

**Helm** is the package manager of Kubernetes. Where Kustomize patches YAML, Helm **renders templates**: a **chart** is a directory of Go templates plus default **values**; Helm fills the templates with values and sends the result to the cluster.

The vocabulary:

| Term | Meaning |
|---|---|
| **Chart** | A package: `Chart.yaml` (name, version, dependencies), `values.yaml` (defaults), `templates/` (Go templates), optional `values.schema.json`, `charts/` (subcharts), `crds/` |
| **Values** | The configuration for one installation: chart defaults, overridden by `-f file.yaml` and `--set` |
| **Release** | One installation of a chart in a cluster, with a name (`orders-prod`). You can install the same chart many times under different release names |
| **Revision** | Every install, upgrade or rollback of a release creates a new numbered revision. Helm keeps their history for `helm rollback` |
| **Repository** | Where charts are published: a classic HTTP repository (an `index.yaml` plus `.tgz` files), or an **OCI registry** (the same kind of registry that stores container images) |
| **Chart version** vs **appVersion** | `version` is the version of the *package* (SemVer, required); `appVersion` is the version of the *application* inside (informational) |

Helm has no server component: the `helm` client renders the templates and talks to the Kubernetes API with your kubeconfig credentials. It stores each revision of a release as a **Secret** of type `helm.sh/release.v1` in the release namespace.

### 9.1 What changed in Helm 4

Helm 4.0.0 was released on 12 November 2025, the first major version since Helm 3 (2019). Charts written for Helm 3 (chart `apiVersion: v2`) work unchanged. What changes is mostly how Helm *applies* them and how it is extended:

| Area | Helm 3 | Helm 4 |
|---|---|---|
| How objects are applied | Client-side three-way merge | **Server-side apply** (SSA) for new installs (`--server-side`, default true); the API server merges, and field ownership is tracked in `managedFields` with the manager name `helm`. Upgrades and rollbacks keep the method the release was installed with (`--server-side=auto`), so releases installed by Helm 3 stay client-side until you pass `--server-side=true` |
| Conflicts | Silently overwritten | With SSA, a field owned by another manager (for example someone's `kubectl edit`) is a **conflict**; `--force-conflicts` takes it over |
| Waiting | `--wait` checked Deployments, Pods, PVCs and Services with fixed rules | `--wait` (= `--wait=watcher`) uses **kstatus**, the same readiness rules that Flux and `kubectl wait` use, for every kind, including custom resources. `--wait=legacy` is the old behaviour. When `--wait` is omitted the strategy is `hookOnly`: Helm waits for hooks only |
| Flag names | `--atomic`, `--force` | `--rollback-on-failure` (implies `--wait=watcher`), `--force-replace`. The old names still work but are deprecated |
| Plugins | Executables described by `plugin.yaml` | A new plugin system: `apiVersion: v1` plugins of type `cli/v1`, `getter/v1` or `postrenderer/v1`, run as a `subprocess` or as **WebAssembly** (`runtime: extism/v1`, sandboxed). Plugins are verified on install (`--verify`, default true) against a `.prov` signature. Old plugins still work and are deprecated |
| Post-renderers | `--post-renderer ./any-executable` | `--post-renderer NAME` must name a `postrenderer/v1` **plugin**; arguments go in `--post-renderer-args` |
| Values | One YAML document per file | Multi-document values files |
| OCI | Supported | Install by digest (`oci://reg/chart@sha256:...`, checked on download), better registry authentication; `helm registry login` takes a host name only |
| Logging | Ad-hoc | Structured logs (Go `slog`) on stderr; `--debug` as before |
| Go SDK | `helm.sh/helm/v3` | `helm.sh/helm/v4`, with versioned packages (`pkg/chart/v2`, `pkg/release/v1`) |
| Chart API | `apiVersion: v2` | Still `v2`. A `v3` chart format exists only as an experiment (`HELM_EXPERIMENTAL_CHART_V3`) |

Removed or changed flags you will hit in old scripts: `helm version --client` (the flag is gone), `helm repo add --no-update` (gone), `helm status --show-desc` / `--show-resources` (gone), and `helm lint` no longer defaults to the current directory. Helm 3 gets bug fixes until 9 September 2026 and security fixes until 10 February 2027; then it is end of life.

Later 4.x releases added, among other things: explicit `--wait=hookOnly` and `upgrade --install` passing `--server-side` through (4.1), a `mustToToml` template function and server-side dry runs that respect `generateName` (4.2), duration template functions, `helm rollback --description`, and an ownership check before `uninstall` deletes objects (4.3).

```console
$ helm version
version.BuildInfo{Version:"v4.3.2", GitCommit:"8346aaa55e7161f7c547212d0a87f01367976727", GitTreeState:"clean", GoVersion:"go1.26.11", KubeClientVersion:"v1.37"}
```

All Helm state on your machine lives in three directories (configuration with repositories and registry logins, cache, and plugins); `helm env` shows them. The examples in this guide set `HELM_CONFIG_HOME`, `HELM_CACHE_HOME` and `HELM_DATA_HOME` to private directories so they do not touch the real ones; the commands are the same either way.

---

## 10. Using charts: repositories, OCI, install, upgrade, rollback, uninstall

The examples use **podinfo**, a small demo web application whose chart is published both in a classic repository and in an OCI registry (GitHub Container Registry).

### 10.1 Finding a chart

A **classic repository** is a web server with an `index.yaml`. You add it under a local name, and `helm repo update` downloads its index:

```console
$ helm repo add podinfo https://stefanprodan.github.io/podinfo
"podinfo" has been added to your repositories
$ helm repo list
NAME   	URL
podinfo	https://stefanprodan.github.io/podinfo
$ helm search repo podinfo --versions | head -4
NAME           	CHART VERSION	APP VERSION	DESCRIPTION
podinfo/podinfo	7.0.0        	7.0.0      	Podinfo Helm chart for Kubernetes
podinfo/podinfo	6.17.0       	6.17.0     	Podinfo Helm chart for Kubernetes
podinfo/podinfo	6.16.0       	6.16.0     	Podinfo Helm chart for Kubernetes
```

An **OCI registry** needs no `repo add`: the chart reference is a URL with the `oci://` scheme. `helm show` downloads the chart and prints parts of it:

```console
$ helm show chart oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0
Pulled: ghcr.io/stefanprodan/charts/podinfo:7.0.0
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
apiVersion: v1
appVersion: 7.0.0
description: Podinfo Helm chart for Kubernetes
home: https://github.com/stefanprodan/podinfo
kubeVersion: '>=1.23.0-0'
maintainers:
- email: stefanprodan@users.noreply.github.com
  name: stefanprodan
name: podinfo
sources:
- https://github.com/stefanprodan/podinfo
version: 7.0.0
$ helm show values oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 2>/dev/null | grep -E '^replicaCount|^image:|^  (repository|tag):|^ui:|^  (color|message):'
replicaCount: 1 # @schema type:[integer, string];minimum:0
image:
  repository: ghcr.io/stefanprodan/podinfo
  tag: 7.0.0 # @schema type:[string, number]
ui:
  color: "#1f4e8c" # @schema type:[string, number, boolean]
  message: "" # @schema type:[string, number, boolean]
  repository: docker.io/redis
  tag: 8.12.1 # @schema type:[string, number]
```

The `Pulled:` and `Digest:` lines go to stderr. The digest identifies those exact chart bytes; section [15](#15-packaging-and-publishing-charts-to-an-oci-registry) installs by digest.

`helm search hub KEYWORD` searches Artifact Hub (artifacthub.io), the public catalog of charts from many publishers; it needs network and returns many results, so it is not shown. Always check who publishes a chart before you install it: a chart can create any object, including RBAC.

> **Repositories versus OCI.** OCI is the direction the ecosystem is moving: one registry for images and charts, the same authentication, content-addressed digests, no `index.yaml` to rebuild. Many publishers (including Bitnami in 2025) moved their charts to OCI. Classic repositories still work and are still common.

### 10.2 Install

```console
$ helm install demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 --namespace helm-demo --create-namespace --set replicaCount=2 --wait --timeout 3m
Pulled: ghcr.io/stefanprodan/charts/podinfo:7.0.0
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
NAME: demo
LAST DEPLOYED: <any>
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
NOTES:
1. Get the application URL by running these commands:
  echo "Visit http://127.0.0.1:8080 to use your application"
  kubectl -n helm-demo port-forward deploy/demo-podinfo 8080:9898
$ helm list -n helm-demo
NAME	NAMESPACE	REVISION	UPDATED                                	STATUS  	CHART        	APP VERSION
demo	helm-demo	1       	<any>	deployed	podinfo-7.0.0	7.0.0
$ kubectl -n helm-demo get deploy,svc
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/demo-podinfo   2/2     2            2           <any>

NAME                   TYPE        CLUSTER-IP<any>
service/demo-podinfo   ClusterIP   <any>
```

`--wait` makes Helm wait until the objects are ready (kstatus rules); without it, Helm returns as soon as the API server has accepted the objects, and `deployed` only means "applied". Always pin `--version`: without it you get the newest chart, which may be a new major version.

Where did Helm put the release? In a Secret, one per revision:

```console
$ kubectl -n helm-demo get secrets -l owner=helm -o custom-columns=NAME:.metadata.name,TYPE:.type,STATUS:.metadata.labels.status
NAME                         TYPE                 STATUS
sh.helm.release.v1.demo.v1   helm.sh/release.v1   deployed
```

The data inside is a gzipped, base64-encoded JSON document with the chart, the values and the rendered manifest. Because it is a Secret, anyone who can read Secrets in the namespace can read your values, including passwords passed with `--set`.

Helm 4 applied the objects with **server-side apply**. The field manager is visible on every object:

```console
$ kubectl -n helm-demo get deploy demo-podinfo -o jsonpath='{range .metadata.managedFields[*]}{.manager}{"\t"}{.operation}{"\n"}{end}'
helm	Apply
kube-controller-manager	Update
```

`helm` with operation `Apply` is Helm's own server-side apply; the `kube-controller-manager` entry is the Deployment controller writing `status`.

### 10.3 Inspect a release

```console
$ helm status demo -n helm-demo
NAME: demo
LAST DEPLOYED: <any>
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
RESOURCES:
...
NOTES:
1. Get the application URL by running these commands:
  echo "Visit http://127.0.0.1:8080 to use your application"
  kubectl -n helm-demo port-forward deploy/demo-podinfo 8080:9898
$ helm get values demo -n helm-demo
USER-SUPPLIED VALUES:
replicaCount: 2
$ helm get values demo -n helm-demo --all | grep -E '^replicaCount'
replicaCount: 2
$ helm get manifest demo -n helm-demo | grep -E '^kind:'
kind: Service
kind: Deployment
```

The `RESOURCES` part lists the release's Service, Deployment and Pods with the same columns as `kubectl get`. Helm prints those groups in no fixed order, so on your machine they may come in a different sequence.


`get values` shows only the values *you* supplied; `--all` merges them with the chart defaults. `helm get notes`, `helm get hooks` and `helm get all` show the other parts.

### 10.4 Upgrade and the `--reuse-values` trap

```console
$ helm upgrade demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 -n helm-demo --set ui.message="hello from revision 2" --wait
Pulled: ghcr.io/stefanprodan/charts/podinfo:7.0.0
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
Release "demo" has been upgraded. Happy Helming!
NAME: demo
LAST DEPLOYED: <any>
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
NOTES:
1. Get the application URL by running these commands:
  echo "Visit http://127.0.0.1:8080 to use your application"
  kubectl -n helm-demo port-forward deploy/demo-podinfo 8080:9898
$ helm get values demo -n helm-demo
USER-SUPPLIED VALUES:
ui:
  message: hello from revision 2
$ kubectl -n helm-demo get deploy demo-podinfo -o jsonpath='{.spec.replicas}{"\n"}'
1
```

The replica count went back to **1**. `helm upgrade` starts again from the chart defaults plus *the values given in this command*. The `replicaCount=2` from the install is forgotten. Three ways to deal with it:

- Keep all your values in a file (`-f values-prod.yaml`) in Git and pass it every time. This is the recommended way: the command is reproducible.
- `--reuse-values`: start from the previous release's values and add the new ones. It also reuses the old *chart defaults*, so new defaults in a newer chart version are ignored, which breaks upgrades in subtle ways.
- `--reset-then-reuse-values`: start from the new chart's defaults, then apply the previous release's user values, then the new ones. This is what most people expect `--reuse-values` to do.

```console
$ helm upgrade demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 -n helm-demo --reset-then-reuse-values --set replicaCount=2 --wait
Pulled: ghcr.io/stefanprodan/charts/podinfo:7.0.0
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
Release "demo" has been upgraded. Happy Helming!
NAME: demo
LAST DEPLOYED: <any>
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 3
DESCRIPTION: Upgrade complete
NOTES:
1. Get the application URL by running these commands:
  echo "Visit http://127.0.0.1:8080 to use your application"
  kubectl -n helm-demo port-forward deploy/demo-podinfo 8080:9898
$ helm get values demo -n helm-demo
USER-SUPPLIED VALUES:
replicaCount: 2
ui:
  message: hello from revision 2
```

### 10.5 History and rollback

```console
$ helm history demo -n helm-demo
REVISION	UPDATED                 	STATUS    	CHART        	APP VERSION	DESCRIPTION
1       	<any>	superseded	podinfo-7.0.0	7.0.0      	Install complete
2       	<any>	superseded	podinfo-7.0.0	7.0.0      	Upgrade complete
3       	<any>	deployed  	podinfo-7.0.0	7.0.0      	Upgrade complete
$ helm rollback demo 1 -n helm-demo --wait
Rollback was a success! Happy Helming!
$ helm history demo -n helm-demo -o json | python3 -c 'import json,sys; [print(r["revision"], r["status"], r["description"]) for r in json.load(sys.stdin)]'
1 superseded Install complete
2 superseded Upgrade complete
3 superseded Upgrade complete
4 deployed Rollback to 1
```

A rollback does not delete history: it creates a **new revision** (4) with the content of revision 1. By default Helm keeps 10 revisions per release (`--history-max`).

### 10.6 Failed upgrades and `--rollback-on-failure`

An upgrade to an image that does not exist. With `--rollback-on-failure` (formerly `--atomic`) Helm waits (`watcher` strategy), and when the timeout expires it rolls back on its own:

```console
$ helm upgrade demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 -n helm-demo --reset-then-reuse-values --set image.tag=0.0.0-does-not-exist --rollback-on-failure --timeout 45s
Pulled: ghcr.io/stefanprodan/charts/podinfo:7.0.0
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
level=WARN msg="upgrade failed" name=demo error="resource Deployment/helm-demo/demo-podinfo not ready. status: InProgress, message: <any>
Error: UPGRADE FAILED: release demo failed, and has been rolled back due to rollback-on-failure being set: resource Deployment/helm-demo/demo-podinfo not ready. status: InProgress, message: <any>
...
$ helm history demo -n helm-demo --max 3 -o json | python3 -c 'import json,sys; [print(r["revision"], r["status"], r["description"]) for r in json.load(sys.stdin)]'
4 superseded Rollback to 1
5 failed Upgrade "demo" failed: resource Deployment/helm-demo/demo-podinfo not ready. status: InProgress, message: <any>
...
6 deployed Rollback to 4
$ kubectl -n helm-demo get deploy demo-podinfo -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
ghcr.io/stefanprodan/podinfo:7.0.0
```

Without the flag, the release would stay `failed` with the broken image, and the next `helm upgrade` would start from there. In CI, always use `--rollback-on-failure` or at least `--wait` with a `--timeout`, so the pipeline fails when the rollout fails.

### 10.7 Server-side apply conflicts

Someone scales the Deployment by hand with `kubectl scale`, which is a different field manager:

```console
$ kubectl -n helm-demo scale deploy demo-podinfo --replicas=3
deployment.apps/demo-podinfo scaled
$ helm upgrade demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 -n helm-demo --reset-then-reuse-values --wait 2>&1 | tail -3
Digest: sha256:775196d6177d75492492af6146b3c34c6d34de730f26365391047ee29294a6bd
level=WARN msg="upgrade failed" name=demo error="conflict occurred while applying object helm-demo/demo-podinfo apps/v1, Kind=Deployment: Apply failed with 1 conflict: conflict with \"kubectl\" with subresource \"scale\" using apps/v1: .spec.replicas"
Error: UPGRADE FAILED: conflict occurred while applying object helm-demo/demo-podinfo apps/v1, Kind=Deployment: Apply failed with 1 conflict: conflict with "kubectl" with subresource "scale" using apps/v1: .spec.replicas
$ kubectl -n helm-demo get deploy demo-podinfo -o jsonpath='{.spec.replicas}{"\n"}'
3
```

The upgrade **failed**. With server-side apply, the API server remembers that `.spec.replicas` was last set by the manager `kubectl` (through the `scale` subresource), and Helm's apply would silently overwrite someone else's field. Helm 3 overwrote it without a word; Helm 4 stops and tells you. You decide: either the manual change was wrong, and Helm takes the field back with `--force-conflicts`, or it was right, and you put it in the values file.

```console
$ helm upgrade demo oci://ghcr.io/stefanprodan/charts/podinfo --version 7.0.0 -n helm-demo --reset-then-reuse-values --wait --force-conflicts 2>&1 | grep -E '^(STATUS|REVISION)'
STATUS: deployed
REVISION: 8
$ kubectl -n helm-demo get deploy demo-podinfo -o jsonpath='{.spec.replicas}{"\n"}'
2
```

The conflict is a feature: it is drift detection built into the apply. An HPA that owns `spec.replicas` causes the same conflict, which is why charts leave `replicas` out of the Deployment when autoscaling is enabled.

### 10.8 Uninstall

```console
$ helm uninstall demo -n helm-demo --wait
release "demo" uninstalled
$ kubectl -n helm-demo get all,secrets -l app.kubernetes.io/instance=demo
No resources found in helm-demo namespace.
```

`helm uninstall` deletes the objects of the release and its history. `--keep-history` keeps the release record (status `uninstalled`) so you can `helm rollback` to it later. Objects annotated `helm.sh/resource-policy: keep` (often PVCs) survive an uninstall; CRDs installed from a chart's `crds/` directory are never deleted by Helm.

---

## 11. Values: precedence, `--set` pitfalls, `template`, `lint` and `diff`

### 11.1 A chart that shows its own values

To see exactly what Helm does with values, here is a tiny chart whose only template prints every top-level value together with its **Go type** (`kindOf`):

```yaml
# file: valuelab/Chart.yaml
apiVersion: v2
name: valuelab
version: 0.1.0
```

```yaml
# file: valuelab/values.yaml
tag: "1.0"
replicas: 1
message: default
port: 8080
bigId: 1234567890123
features:
  search: true
  beta: false
```

```yaml
# file: valuelab/templates/cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-values
data:
{{- range $k, $v := .Values }}
  {{ $k }}: {{ printf "%v (%s)" $v (kindOf $v) | quote }}
{{- end }}
```

`helm template` renders a chart locally, without a cluster, and prints the manifests:

```console
$ helm template t valuelab
---
# Source: valuelab/templates/cm.yaml
# file: valuelab/templates/cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: t-values
data:
  bigId: "1.234567890123e+12 (float64)"
  features: "map[beta:false search:true] (map)"
  message: "default (string)"
  port: "8080 (float64)"
  replicas: "1 (float64)"
  tag: "1.0 (string)"
```

Already two surprises in the defaults:

- **Every number in a YAML values file is a `float64`.** `replicas: 1` is `1 (float64)`, which prints fine; but `bigId: 1234567890123` prints as `1.234567890123e+12`. Large numbers (IDs, account numbers, byte sizes) in values files must be **quoted** strings, or piped through `int64` in the template.
- Maps (`features`) are printed by Go's `%v` as `map[...]`; to put structured values in YAML, use `toYaml` (section 12).

### 11.2 Precedence

Values are merged from several sources. From lowest to highest priority:

1. the chart's `values.yaml`;
2. for a subchart, the parent chart's values under the subchart's name (section 13);
3. `-f` / `--values` files, **in the order given** (the last file wins);
4. `--set`, `--set-string`, `--set-json`, `--set-literal`, `--set-file`, in the order given.

Maps are merged key by key; lists and scalars are **replaced** as a whole.

```yaml
# file: valuelab-env/base.yaml
message: from base.yaml
features:
  beta: true
```

```yaml
# file: valuelab-env/prod.yaml
message: from prod.yaml
replicas: 3
```

```console
$ helm template t valuelab -f valuelab-env/base.yaml -f valuelab-env/prod.yaml --set replicas=5 | grep -E 'message|replicas|features'
  features: "map[beta:true search:true] (map)"
  message: "from prod.yaml (string)"
  replicas: "5 (int64)"
$ helm template t valuelab -f valuelab-env/prod.yaml -f valuelab-env/base.yaml | grep -E 'message'
  message: "from base.yaml (string)"
```

`features` kept `search: true` from the chart and got `beta: true` from `base.yaml`: maps merge. Swapping the order of the `-f` files changes which message wins.

### 11.3 `--set` pitfalls

`--set` has its own small parser, different from YAML. It is handy for one value in a demo and a source of bugs in pipelines.

```console
$ helm template t valuelab --set tag=1.10 --set replicas=02 --set port=8080 --set bigId=1234567890123 | grep -E 'tag|replicas|port|bigId'
  bigId: "1234567890123 (int64)"
  port: "8080 (int64)"
  replicas: "02 (string)"
  tag: "1.10 (string)"
```

- `--set` turns digits into **`int64`** (`port`, `bigId`), not `float64` like a values file. A template that compares `eq .Values.port 8080` can behave differently depending on *where* the value came from. Compare numbers with `eq (int .Values.port) 8080`.
- `1.10` stayed a string (good: a YAML file would have made it the float `1.1`, a classic broken image tag), and `02` stayed a string because of the leading zero.
- `--set-string` forces a string: always use it for image tags and anything that only looks like a number.

```console
$ helm template t valuelab --set message=hello,world
Error: failed parsing --set data: key "world" has no value
$ helm template t valuelab --set 'message=hello\,world' | grep message
  message: "hello,world (string)"
$ helm template t valuelab --set-literal 'message=a,b=c{d}' | grep message
  message: "a,b=c{d} (string)"
```

A comma separates assignments, so values with commas need `\,`, and `--set-literal` takes the rest of the argument verbatim. Other forms:

```console
$ helm template t valuelab --set features=null | grep -c features
0
$ helm template t valuelab --set-json 'features={"search":false,"beta":true}' --set 'extra[0].name=a' --set 'extra[1].name=b' | grep -E 'features|extra'
  extra: "[map[name:a] map[name:b]] (slice)"
  features: "map[beta:true search:false] (map)"
$ printf 'line one\nline two\n' > msg.txt
$ helm template t valuelab --set-file message=msg.txt | grep message
  message: "line one\nline two\n (string)"
```

- `key=null` **deletes** a default (useful to remove a default map entry).
- `--set-json` sets structured values; `list[0].field` builds lists element by element (and replaces the whole list from lower layers).
- `--set-file` reads a value from a file (certificates, scripts).

The rule that avoids most of this: **put values in files in Git** and use `--set` only for the one value the pipeline computes, typically `--set-string image.tag=$GIT_SHA`.

### 11.4 `helm template` options

`helm template` renders without talking to the cluster. That makes it fast and safe, but templates that ask the cluster (`lookup`, `.Capabilities.APIVersions.Has`) see an empty or default answer. Useful flags:

| Flag | Effect |
|---|---|
| `--show-only templates/x.yaml` | Render only one template |
| `-n NS` | Sets `.Release.Namespace` |
| `--kube-version 1.37.0`, `--api-versions monitoring.coreos.com/v1` | Pretend the cluster has this version / these APIs |
| `--is-upgrade` | Sets `.Release.IsUpgrade` |
| `--validate` / `--dry-run=server` | Validate against the real cluster (needs access) |
| `--output-dir DIR` | Write one file per template |
| `--include-crds` | Also print the files in `crds/` |

### 11.5 `helm lint`

`helm lint` renders the chart with its default values (plus any `-f`/`--set` you pass) and checks the structure, the YAML, and the values schema. `--strict` turns warnings into errors.

```yaml
# file: valuelab-bad/Chart.yaml
apiVersion: v2
name: valuelab-bad
version: 1.0
```

```yaml
# file: valuelab-bad/templates/cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-cm
data:
  greeting: {{ .Values.greeting | upper }}
  port: {{ .Values.port }}
```

```console
$ helm lint valuelab
==> Linting valuelab
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
$ helm lint valuelab-bad --strict
==> Linting valuelab-bad
[ERROR] Chart.yaml: version should be of type string but it's of type float64
[INFO] Chart.yaml: icon is recommended
[WARNING] Chart.yaml: version '1' is not a valid SemVerV2
[INFO] values.yaml: file does not exist
[ERROR] templates/: valuelab-bad/templates/cm.yaml:7:34
  executing "valuelab-bad/templates/cm.yaml" at <upper>:
    invalid value; expected string

Error: 1 chart(s) linted, 1 chart(s) failed
```

### 11.6 `helm diff`: what will an upgrade change?

Helm has no built-in `diff` command. The **helm-diff** plugin (by databus23) fills the gap and is standard in CI. It is distributed as a signed tarball; Helm 4 verifies plugin signatures on install by default, so you need the publisher's public key (fingerprint `C5645EF4 7482257A 1F806D2B EA17A2A2 06AFF8CD`, published in the plugin's README).

By default Helm looks for the key in `~/.gnupg/pubring.gpg`, a *classic* keyring file. GnuPG 2 no longer creates that file (it uses `pubring.kbx`), so on most machines the default fails with `open …/pubring.gpg: no such file or directory`, even after `gpg --import`. The clean fix is a standalone keyring file for this one key: `gpg --dearmor` turns the downloaded ASCII key into exactly that format, without touching your own keyring:

```console
$ curl -sL https://github.com/databus23.gpg | gpg --dearmor > helm-diff.gpg
$ helm plugin install https://github.com/databus23/helm-diff/releases/download/v3.15.16/helm-diff-linux-amd64.tgz --keyring helm-diff.gpg 2>&1 | grep -v 'Binary already present'
Verifying plugin signature...
Signed by: Fabian Ruff (helm-diff release key) <fabian@progra.de>
Using Key With Fingerprint: C5645EF47482257A1F806D2BEA17A2A206AFF8CD
Plugin Hash Verified: sha256:41396f43a9cbd78831d72cd28f30e828a2d8f158d0c9c1acacfe1bafbaeb703f
Installed plugin: diff
$ helm plugin list
NAME	VERSION	TYPE  	APIVERSION	PROVENANCE	SOURCE
diff	3.15.16	cli/v1	legacy    	unknown   	unknown
```

Install the value lab as a release, then preview an upgrade:

```console
$ helm install vl valuelab -n helm-demo --create-namespace
NAME: vl
LAST DEPLOYED: <any>
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
$ helm diff upgrade vl valuelab -n helm-demo --set message=changed --set replicas=2
helm-demo, vl-values, ConfigMap (v1) has changed:
  # Source: valuelab/templates/cm.yaml
  # file: valuelab/templates/cm.yaml
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: vl-values
  data:
    bigId: "1.234567890123e+12 (float64)"
    features: "map[beta:false search:true] (map)"
-   message: "default (string)"
+   message: "changed (string)"
    port: "8080 (float64)"
-   replicas: "1 (float64)"
+   replicas: "2 (int64)"
    tag: "1.0 (string)"
```

`helm plugin list` shows `APIVERSION legacy`: helm-diff is still a Helm 3 style plugin, which Helm 4 runs unchanged (legacy plugins are deprecated and will stop working in Helm 5).

`helm diff upgrade` renders the new revision and diffs it against the manifest stored in the current revision. Flags worth knowing: `--detailed-exitcode` (exit 2 when there are changes, for CI), `--context 3`, `--suppress-secrets`, and `helm diff revision vl 1 2`, `helm diff rollback vl 1`. Like Kustomize's `kubectl diff`, put its output in pull requests.

```console
$ helm uninstall vl -n helm-demo
release "vl" uninstalled
```

---

## 12. Writing a chart for the orders system

### 12.1 `helm create` and the layout of a chart

`helm create NAME` writes a starter chart. It is a good reference for conventions, even if you delete most of it:

```console
$ helm create starter >/dev/null && find starter -type f | sort
starter/.helmignore
starter/Chart.yaml
starter/templates/NOTES.txt
starter/templates/_helpers.tpl
starter/templates/deployment.yaml
starter/templates/hpa.yaml
starter/templates/httproute.yaml
starter/templates/ingress.yaml
starter/templates/service.yaml
starter/templates/serviceaccount.yaml
starter/templates/tests/test-connection.yaml
starter/values.yaml
```

| Path | Purpose |
|---|---|
| `Chart.yaml` | Metadata: `apiVersion: v2`, `name`, `version` (SemVer), `appVersion`, `type` (`application` or `library`), `kubeVersion`, `dependencies` |
| `values.yaml` | Default values, documented with comments: this file **is** the chart's user interface |
| `values.schema.json` | Optional JSON Schema that validates the merged values (section 13) |
| `templates/` | Go templates. Every file whose name does not start with `_` is rendered into manifests |
| `templates/_helpers.tpl` | Named templates (`define`) shared by the others; files starting with `_` produce no output |
| `templates/NOTES.txt` | Text printed after install/upgrade (also a template) |
| `templates/tests/` | Pods annotated as tests, run by `helm test` |
| `charts/` | Subcharts (dependencies), unpacked or as `.tgz` |
| `crds/` | CustomResourceDefinitions, installed before everything else and **never upgraded or deleted** by Helm |
| `.helmignore` | Files to leave out of the package |

### 12.2 The orders chart

The chart deploys the orders-api (Deployment, Service, optional HPA), its configuration (ConfigMap, Secret) and the shipping worker. PostgreSQL comes as a dependency in section 13.

```yaml
# file: charts/orders/Chart.yaml
apiVersion: v2
name: orders
description: The orders system (orders-api and the shipping worker)
type: application
version: 0.1.0          # version of the chart; bump on every change
appVersion: "1.0.0"     # version of orders-api; the default image tag
kubeVersion: ">=1.30.0-0"
maintainers:
  - name: orders-team
```

```yaml
# file: charts/orders/values.yaml
# -- Override the chart name used in object names.
nameOverride: ""
# -- Override the full object name prefix (default: RELEASE-CHART).
fullnameOverride: ""

api:
  replicaCount: 1
  image:
    repository: localhost:54701/orders-api
    # -- Defaults to the chart's appVersion.
    tag: ""
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 80
    # -- Only used when type is NodePort.
    nodePort: null
  resources:
    requests: {cpu: 50m, memory: 32Mi}
    limits: {memory: 64Mi}
  # -- Extra environment variables, as a map NAME: value.
  extraEnv: {}
  podAnnotations: {}
  autoscaling:
    enabled: false
    minReplicas: 2
    maxReplicas: 5
    targetCPUUtilizationPercentage: 70

config:
  appEnv: dev
  greeting: hello
  logLevel: info

database:
  # -- Name of an existing Secret with a "password" key. If empty, the chart creates one.
  existingSecret: ""
  # -- Password for the Secret the chart creates. Empty: keep the current one, or generate.
  password: ""
  name: orders

shipping:
  enabled: true
  replicaCount: 1
  image: busybox:1.37
  pollSeconds: 30
```

The helpers. Names in Kubernetes are limited to 63 characters for many fields, hence the `trunc 63`:

```yaml
# file: charts/orders/templates/_helpers.tpl
{{/* Chart name, overridable. */}}
{{- define "orders.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Full name: RELEASE-CHART, or just RELEASE when the release name already contains the chart name.
*/}}
{{- define "orders.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/* Labels on every object. */}}
{{- define "orders.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" }}
app.kubernetes.io/part-of: orders
app.kubernetes.io/managed-by: {{ .Release.Service }}
app.kubernetes.io/version: {{ .Values.api.image.tag | default .Chart.AppVersion | quote }}
{{- end }}

{{/* Selector labels: must never change after the first install. Call with (dict "ctx" $ "component" "api"). */}}
{{- define "orders.selectorLabels" -}}
app.kubernetes.io/name: {{ include "orders.name" .ctx }}
app.kubernetes.io/instance: {{ .ctx.Release.Name }}
app.kubernetes.io/component: {{ .component }}
{{- end }}

{{/* The api image reference. */}}
{{- define "orders.apiImage" -}}
{{ .Values.api.image.repository }}:{{ .Values.api.image.tag | default .Chart.AppVersion }}
{{- end }}

{{/* Name of the database Secret. */}}
{{- define "orders.dbSecretName" -}}
{{- .Values.database.existingSecret | default (printf "%s-db" .Release.Name) }}
{{- end }}
```

The configuration. `DATABASE_URL` points to the Service of the PostgreSQL subchart added in section 13:

```yaml
# file: charts/orders/templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "orders.fullname" . }}-config
  labels:
    {{- include "orders.labels" . | nindent 4 }}
data:
  APP_ENV: {{ .Values.config.appEnv | quote }}
  GREETING: {{ .Values.config.greeting | quote }}
  LOG_LEVEL: {{ .Values.config.logLevel | upper | quote }}
  VERSION: {{ .Values.api.image.tag | default .Chart.AppVersion | quote }}
  DATABASE_URL: {{ printf "postgres://postgres@%s-postgres:5432/%s" .Release.Name .Values.database.name | quote }}
```

The Secret shows the **`lookup`** pattern. A generated password must not change on every `helm upgrade` (it would lock the application out of its database), so the template first asks the cluster whether the Secret already exists and keeps its value:

```yaml
# file: charts/orders/templates/secret.yaml
{{- if not .Values.database.existingSecret }}
{{- $name := include "orders.dbSecretName" . }}
{{- $existing := lookup "v1" "Secret" .Release.Namespace $name }}
{{- $password := .Values.database.password }}
{{- if and (not $password) $existing }}
{{- $password = index $existing.data "password" | b64dec }}
{{- end }}
apiVersion: v1
kind: Secret
metadata:
  name: {{ $name }}
  labels:
    {{- include "orders.labels" . | nindent 4 }}
  annotations:
    helm.sh/resource-policy: keep      # survive "helm uninstall": the data would be lost otherwise
type: Opaque
data:
  password: {{ $password | default (randAlphaNum 24) | b64enc | quote }}
{{- end }}
```

The api Deployment. Note the **checksum annotation**: Helm does not rename ConfigMaps like Kustomize does, so a config change would not restart the pods. Putting a hash of the rendered ConfigMap in the pod template makes every config change a template change, which triggers a rollout:

```yaml
# file: charts/orders/templates/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "orders.fullname" . }}-api
  labels:
    {{- include "orders.labels" . | nindent 4 }}
    {{- include "orders.selectorLabels" (dict "ctx" $ "component" "api") | nindent 4 }}
spec:
  {{- if not .Values.api.autoscaling.enabled }}
  replicas: {{ .Values.api.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "orders.selectorLabels" (dict "ctx" $ "component" "api") | nindent 6 }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        {{- with .Values.api.podAnnotations }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
      labels:
        {{- include "orders.selectorLabels" (dict "ctx" $ "component" "api") | nindent 8 }}
    spec:
      containers:
        - name: api
          image: {{ include "orders.apiImage" . }}
          imagePullPolicy: {{ .Values.api.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: {{ include "orders.fullname" . }}-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ include "orders.dbSecretName" . }}
                  key: password
            {{- range $name, $value := .Values.api.extraEnv }}
            - name: {{ $name }}
              value: {{ $value | quote }}
            {{- end }}
          readinessProbe:
            httpGet: {path: /readyz, port: http}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /healthz, port: http}
          resources:
            {{- toYaml .Values.api.resources | nindent 12 }}
```

```yaml
# file: charts/orders/templates/api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "orders.fullname" . }}-api
  labels:
    {{- include "orders.labels" . | nindent 4 }}
spec:
  type: {{ .Values.api.service.type }}
  selector:
    {{- include "orders.selectorLabels" (dict "ctx" $ "component" "api") | nindent 4 }}
  ports:
    - name: http
      port: {{ .Values.api.service.port }}
      targetPort: http
      {{- if and (eq .Values.api.service.type "NodePort") .Values.api.service.nodePort }}
      nodePort: {{ .Values.api.service.nodePort }}
      {{- end }}
```

```yaml
# file: charts/orders/templates/api-hpa.yaml
{{- if .Values.api.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "orders.fullname" . }}-api
  labels:
    {{- include "orders.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "orders.fullname" . }}-api
  minReplicas: {{ .Values.api.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.api.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.api.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

```yaml
# file: charts/orders/templates/shipping-deployment.yaml
{{- if .Values.shipping.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "orders.fullname" . }}-shipping
  labels:
    {{- include "orders.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.shipping.replicaCount }}
  selector:
    matchLabels:
      {{- include "orders.selectorLabels" (dict "ctx" $ "component" "shipping") | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "orders.selectorLabels" (dict "ctx" $ "component" "shipping") | nindent 8 }}
    spec:
      containers:
        - name: worker
          image: {{ .Values.shipping.image }}
          command:
            - sh
            - -c
            - while true; do echo "shipping: polling $ORDERS_URL"; sleep {{ .Values.shipping.pollSeconds }}; done
          env:
            - name: ORDERS_URL
              value: http://{{ include "orders.fullname" . }}-api/orders
          resources:
            requests: {cpu: 10m, memory: 8Mi}
            limits: {memory: 16Mi}
{{- end }}
```

```text
# file: charts/orders/templates/NOTES.txt
{{ .Chart.Name }} {{ .Chart.Version }} (orders-api {{ include "orders.apiImage" . }}) is installed as "{{ .Release.Name }}".
{{- if .Release.IsUpgrade }}
This was an upgrade to revision {{ .Release.Revision }}.
{{- end }}

Try it:
  kubectl -n {{ .Release.Namespace }} port-forward svc/{{ include "orders.fullname" . }}-api 8080:{{ .Values.api.service.port }}
  curl -s localhost:8080/
```

### 12.3 Template language essentials

Everything between `{{` and `}}` is Go `text/template` plus the **Sprig** function library and a few Helm additions. The parts used above, and what to know about each:

| Construct | Example | Notes |
|---|---|---|
| Values and built-ins | `.Values.x`, `.Release.Name`, `.Release.Namespace`, `.Release.IsUpgrade`, `.Chart.AppVersion`, `.Capabilities.KubeVersion`, `.Template.BasePath` | `.` is the current context; `$` is always the root |
| Pipelines | `.Values.x \| default "a" \| quote` | The value flows left to right as the **last** argument |
| Whitespace control | `{{-` and `-}}` | Trim whitespace (including newlines) before / after. Most "invalid YAML" bugs come from here |
| Indentation | `toYaml .Values.resources \| nindent 12` | `nindent` = newline + indent; `indent` does not add the newline |
| Conditionals | `if`, `else if`, `else`, `and`, `or`, `not`, `eq`, `ne`, `lt` | Empty values (`""`, `0`, `false`, `nil`, empty map/list) are false |
| Scope | `with .Values.podAnnotations` | Inside `with` and `range`, `.` changes; use `$` to reach the root |
| Loops | `range $k, $v := .Values.map`, `range .Values.list` | Maps iterate in sorted key order |
| Named templates | `define "x"` + `include "x" .` | `include` returns a string you can pipe (`\| nindent 4`); the older `template` action cannot be piped |
| Variables | `$name := ...`, `$name = ...` | `:=` declares, `=` reassigns (needed inside `if`) |
| Passing several arguments | `include "x" (dict "ctx" $ "component" "api")` | A template takes one argument; pack several into a `dict` |
| Failing on purpose | `required "msg" .Values.x`, `fail "msg"` | Stops rendering with a clear message |
| Rendering a string as a template | `tpl .Values.someTemplateString .` | Lets users put `{{ .Release.Name }}` inside values |
| Asking the cluster | `lookup "v1" "Secret" ns name` | Returns an empty map in `helm template` and `--dry-run=client` |
| Hashing, encoding | `sha256sum`, `b64enc`, `b64dec`, `randAlphaNum 24`, `toJson`, `fromYaml` | Sprig has ~200 functions |

### 12.4 Render, install, use

```console
$ helm lint charts/orders --strict
==> Linting charts/orders
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
$ helm template o1 charts/orders --show-only templates/api-deployment.yaml | sed -n '1,30p'
---
# Source: orders/templates/api-deployment.yaml
# file: charts/orders/templates/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: o1-orders-api
  labels:
    helm.sh/chart: orders-0.1.0
    app.kubernetes.io/part-of: orders
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/name: orders
    app.kubernetes.io/instance: o1
    app.kubernetes.io/component: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
      app.kubernetes.io/instance: o1
      app.kubernetes.io/component: api
  template:
    metadata:
      annotations:
        checksum/config: 3d3b7792ac8522339e3f8bebe94457847060c6705471cd3af39318de1fea4c6c
      labels:
        app.kubernetes.io/name: orders
        app.kubernetes.io/instance: o1
        app.kubernetes.io/component: api
```

The full name is `o1-orders-api`: release name plus chart name plus component. If the release name already contains `orders`, the helper drops the repetition:

```console
$ helm template orders-prod charts/orders | grep -E '^  name:'
  name: orders-prod-db
  name: orders-prod-config
  name: orders-prod-api
  name: orders-prod-api
  name: orders-prod-shipping
```

Install it, with values for the dev environment in a file:

```yaml
# file: values/orders-dev.yaml
config:
  appEnv: dev
  greeting: hello from helm
  logLevel: debug
api:
  service:
    type: NodePort
    nodePort: 30080          # host port 54780, see kind-g07.yaml
  extraEnv:
    FEATURE_NEW_CHECKOUT: "true"
database:
  password: dev-password
```

```console
$ helm upgrade --install orders charts/orders -n orders-helm --create-namespace -f values/orders-dev.yaml --wait --timeout 3m
Release "orders" does not exist. Installing it now.
Error: server-side apply failed for object orders-helm/orders-shipping apps/v1, Kind=Deployment: failed to create typed patch object (orders-helm/orders-shipping; apps/v1, Kind=Deployment): .spec.template.spec.containers[name="worker"].command[2]: expected string, got &value.valueUnstructured{Value:map[string]interface {}{"while true; do echo \"shipping":"polling $ORDERS_URL\"; sleep 30; done"}}
```

It **failed**, although `helm lint --strict` and `helm template` were happy. Look at the error: the API server expected a string in `command[2]` and got a *map*. The rendered line is

```yaml
            - while true; do echo "shipping: polling $ORDERS_URL"; sleep 30; done
```

and in YAML, `key: value` inside a plain (unquoted) scalar makes it a mapping: `{"while true; do echo \"shipping": "polling ..."}`. Helm only renders text; it does not understand that the result is YAML until the API server parses it. Two lessons: quote or block-scalar anything that contains `: `, and always validate rendered output against the real schema (`kubeconform`, `--dry-run=server`) in CI, not just `helm lint`.

The fixed template uses a YAML literal block (`|`):

```yaml
# file: charts/orders/templates/shipping-deployment.yaml
{{- if .Values.shipping.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "orders.fullname" . }}-shipping
  labels:
    {{- include "orders.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.shipping.replicaCount }}
  selector:
    matchLabels:
      {{- include "orders.selectorLabels" (dict "ctx" $ "component" "shipping") | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "orders.selectorLabels" (dict "ctx" $ "component" "shipping") | nindent 8 }}
    spec:
      containers:
        - name: worker
          image: {{ .Values.shipping.image }}
          command:
            - sh
            - -c
            - |
              while true; do echo "shipping: polling $ORDERS_URL"; sleep {{ .Values.shipping.pollSeconds }}; done
          env:
            - name: ORDERS_URL
              value: http://{{ include "orders.fullname" . }}-api/orders
          resources:
            requests: {cpu: 10m, memory: 8Mi}
            limits: {memory: 16Mi}
{{- end }}
```

```console
$ helm upgrade --install orders charts/orders -n orders-helm --create-namespace -f values/orders-dev.yaml --wait --timeout 3m
Release "orders" has been upgraded. Happy Helming!
NAME: orders
LAST DEPLOYED: <any>
NAMESPACE: orders-helm
STATUS: deployed
REVISION: 2
DESCRIPTION: Upgrade complete
TEST SUITE: None
NOTES:
# file: charts/orders/templates/NOTES.txt
orders 0.1.0 (orders-api localhost:54701/orders-api:1.0.0) is installed as "orders".
This was an upgrade to revision 2.

Try it:
  kubectl -n orders-helm port-forward svc/orders-api 8080:80
  curl -s localhost:8080/
$ helm history orders -n orders-helm -o json | python3 -c 'import json,sys; [print(r["revision"], r["status"]) for r in json.load(sys.stdin)]'
1 superseded
2 deployed
$ curl -s http://127.0.0.1:54780/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello from helm", "pod": "<any>"}
$ kubectl -n orders-helm get deploy,svc,cm,secret -l app.kubernetes.io/part-of=orders -o name
deployment.apps/orders-api
deployment.apps/orders-shipping
service/orders-api
configmap/orders-config
secret/orders-db
```

`helm upgrade --install` installs when the release does not exist and upgrades when it does, so the same command works on the first and every later run: it is what pipelines use.

Change only the greeting, and watch the checksum annotation roll the pods:

```console
$ kubectl -n orders-helm get deploy orders-api -o jsonpath='{.spec.template.metadata.annotations.checksum/config}{"\n"}'
63439c9f30c26327cba80b332501188c9ef2dd1891d60dc61498cfca2c0f5a62
$ helm upgrade --install orders charts/orders -n orders-helm -f values/orders-dev.yaml --set config.greeting="greeting v2" --wait | grep -A1 'This was'
This was an upgrade to revision 3.
$ kubectl -n orders-helm get deploy orders-api -o jsonpath='{.spec.template.metadata.annotations.checksum/config}{"\n"}'
e270bad92c08a959c60069da42081bc8279549406458c9dc78314338354d251f
$ curl -s http://127.0.0.1:54780/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "greeting v2", "pod": "<any>"}
```

The generated or given password survives upgrades thanks to `lookup`. Observe that `helm template` cannot see the cluster: with no password given, it generates a new random one on every run:

```console
$ helm template orders charts/orders | grep 'password:' ; helm template orders charts/orders | grep 'password:'
  password: "<any>"
  password: "<any>"
```

That is also why GitOps tools that render with `helm template` (Argo CD does) produce a different Secret on every sync for charts that rely on `lookup` or `randAlphaNum`: provide such values explicitly or use an existing Secret.

---

## 13. Values schema, dependencies, hooks and tests

### 13.1 `values.schema.json`: reject bad values before anything is applied

A JSON Schema next to `values.yaml` is checked by `helm install`, `upgrade`, `template` and `lint` against the **merged** values. It turns "the pod crashes at 3 a.m. because `logLevel: verbose` is not a level" into an error at the command line. Helm supports JSON Schema draft 2020-12 (selected by `$schema`) as well as the older draft-07.

```json
// file: schema/orders-values.schema.json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["api", "config"],
  "properties": {
    "api": {
      "type": "object",
      "properties": {
        "replicaCount": {"type": "integer", "minimum": 0, "maximum": 20},
        "image": {
          "type": "object",
          "required": ["repository"],
          "properties": {
            "repository": {"type": "string", "minLength": 1},
            "tag": {"type": "string", "description": "image tag; a string, never a number"},
            "pullPolicy": {"enum": ["Always", "IfNotPresent", "Never"]}
          }
        },
        "service": {
          "type": "object",
          "properties": {
            "type": {"enum": ["ClusterIP", "NodePort", "LoadBalancer"]},
            "port": {"type": "integer"},
            "nodePort": {"type": ["integer", "null"], "minimum": 30000, "maximum": 32767}
          }
        }
      }
    },
    "config": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "appEnv": {"enum": ["dev", "staging", "prod"]},
        "greeting": {"type": "string"},
        "logLevel": {"enum": ["debug", "info", "warn", "error"]}
      }
    }
  }
}
```

JSON has no comments, so the first line (the file name, used by this guide's test setup) is stripped when the schema is copied into the chart:

```console
$ grep -v '^// file:' schema/orders-values.schema.json > charts/orders/values.schema.json && jq -r '."$schema"' charts/orders/values.schema.json
https://json-schema.org/draft/2020-12/schema
$ helm lint charts/orders --strict | tail -1
1 chart(s) linted, 0 chart(s) failed
$ helm template o charts/orders --set config.logLevel=verbose --set api.image.tag=1.1 --set-string api.replicaCount=3 2>&1 | sort

- at '/api/replicaCount': got string, want integer
- at '/config/logLevel': value must be one of 'debug', 'info', 'warn', 'error'
Error: values don't meet the specifications of the schema(s) in the following chart(s):
orders:
$ helm template o charts/orders --set config.colour=blue 2>&1 | tail -2
- at '/config': additional properties 'colour' not allowed
```

All errors at once, each with the path of the value (sorted here, because Helm reports them in no fixed order). Note that `api.image.tag=1.1` passed: `--set` keeps `1.1` a string, and the schema asks for a string. `additionalProperties: false` on `config` catches typos (`colour` instead of a real key), which Helm otherwise ignores silently. `--skip-schema-validation` turns the check off in an emergency.

### 13.2 Dependencies: the PostgreSQL subchart

A chart can depend on other charts. They are listed in `Chart.yaml`, downloaded into `charts/` by `helm dependency update`, and rendered as part of the parent release. Here the database is a small chart of its own:

```yaml
# file: charts/postgres/Chart.yaml
apiVersion: v2
name: postgres
description: A single-instance PostgreSQL for development and tests
type: application
version: 0.1.0
appVersion: "18"
```

```yaml
# file: charts/postgres/values.yaml
image: postgres:18-alpine
database: orders
storage: 1Gi
auth:
  # -- Secret with the superuser password. Default: RELEASE-db (what the orders chart creates).
  secretName: ""
  secretKey: password
```

```yaml
# file: charts/postgres/templates/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ .Release.Name }}-postgres
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: {{ .Release.Name }}
    helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
spec:
  serviceName: {{ .Release.Name }}-postgres
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: postgres
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgres
        app.kubernetes.io/instance: {{ .Release.Name }}
    spec:
      containers:
        - name: postgres
          image: {{ .Values.image }}
          env:
            - name: POSTGRES_DB
              value: {{ .Values.database | quote }}
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.auth.secretName | default (printf "%s-db" .Release.Name) }}
                  key: {{ .Values.auth.secretKey }}
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          ports:
            - {name: pg, containerPort: 5432}
          readinessProbe:
            exec: {command: ["pg_isready", "-U", "postgres"]}
            periodSeconds: 5
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql/data}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: {{ .Values.storage }}
```

```yaml
# file: charts/postgres/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-postgres
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: {{ .Release.Name }}
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: {{ .Release.Name }}
  ports:
    - {name: pg, port: 5432}
```

The orders chart declares the dependency. `condition` lets users switch it off (to use a managed database), and `version` is a SemVer range:

```yaml
# file: charts/orders/Chart.yaml
apiVersion: v2
name: orders
description: The orders system (orders-api, the shipping worker and PostgreSQL)
type: application
version: 0.2.0
appVersion: "1.0.0"
kubeVersion: ">=1.30.0-0"
maintainers:
  - name: orders-team
dependencies:
  - name: postgres
    version: "0.1.x"
    repository: "file://../postgres"
    condition: postgres.enabled
```

A parent chart passes values to a subchart under the **subchart's name**. Add this to the end of the orders `values.yaml`:

```yaml
# file: charts/orders/values.yaml
nameOverride: ""
fullnameOverride: ""

api:
  replicaCount: 1
  image:
    repository: localhost:54701/orders-api
    tag: ""
    pullPolicy: IfNotPresent
  service:
    type: ClusterIP
    port: 80
    nodePort: null
  resources:
    requests: {cpu: 50m, memory: 32Mi}
    limits: {memory: 64Mi}
  extraEnv: {}
  podAnnotations: {}
  autoscaling:
    enabled: false
    minReplicas: 2
    maxReplicas: 5
    targetCPUUtilizationPercentage: 70

config:
  appEnv: dev
  greeting: hello
  logLevel: info

database:
  existingSecret: ""
  password: ""
  name: orders

shipping:
  enabled: true
  replicaCount: 1
  image: busybox:1.37
  pollSeconds: 30

# -- Values for the postgres subchart (everything under this key is passed to it).
postgres:
  enabled: true
  storage: 1Gi
```

```console
$ helm dependency update charts/orders
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "podinfo" chart repository
Update Complete. ⎈Happy Helming!⎈
Saving 1 charts
Deleting outdated charts
$ ls charts/orders/charts && cat charts/orders/Chart.lock
postgres-0.1.0.tgz
dependencies:
- name: postgres
  repository: file://../postgres
  version: 0.1.0
digest: sha256:1f7a92c6afc6c910571713534f66fb64c61716db25e5d758bed6114cd1632a2b
generated: "<any>"
$ helm dependency list charts/orders
NAME    	VERSION	REPOSITORY        	STATUS
postgres	0.1.x  	file://../postgres	ok
$ helm template orders charts/orders | grep -E '^# Source:'
# Source: orders/templates/secret.yaml
# Source: orders/templates/configmap.yaml
# Source: orders/charts/postgres/templates/service.yaml
# Source: orders/templates/api-service.yaml
# Source: orders/templates/api-deployment.yaml
# Source: orders/templates/shipping-deployment.yaml
# Source: orders/charts/postgres/templates/statefulset.yaml
# Source: orders/templates/api-hpa.yaml
$ helm template orders charts/orders --set postgres.enabled=false | grep -c postgres/templates
0
```

`Chart.lock` pins the exact versions that were resolved, like a `package-lock.json`. Commit it; `helm dependency build` restores exactly those versions, while `update` re-resolves the ranges. Whether to commit the `charts/*.tgz` files is a team choice; most teams do not and run `helm dependency build` in CI.

Other dependency features:

- `alias:` installs the same chart twice under different names (two Redis instances).
- `tags:` switch groups of dependencies on and off together.
- `import-values:` copies values from a child to the parent.
- `global:` values (`.Values.global.x`) are visible to the parent **and every subchart**; use them for things like an image registry or a cluster domain.
- A subchart cannot see the parent's values (except `global`), and its templates use their own `.Chart`; `.Release` is shared.

### 13.3 Hooks: a database migration Job

**Hooks** are objects that Helm creates at fixed points of a release's life instead of with the other objects: `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-rollback`, `post-rollback`, `pre-delete`, `post-delete`, and `test`. Helm waits for a hook Job or Pod to **complete** before it continues, and a failed hook fails the release.

The orders chart runs its schema migration after install and before every upgrade:

```yaml
# file: charts/orders/templates/db-migrate-job.yaml
{{- if .Values.postgres.enabled }}
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "orders.fullname" . }}-db-migrate
  labels:
    {{- include "orders.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": post-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 3
  activeDeadlineSeconds: 300
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrate
          image: postgres:18-alpine
          env:
            - name: PGHOST
              value: {{ .Release.Name }}-postgres
            - name: PGUSER
              value: postgres
            - name: PGDATABASE
              value: {{ .Values.database.name }}
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ include "orders.dbSecretName" . }}
                  key: password
          command:
            - sh
            - -c
            - |
              until pg_isready -q; do echo "waiting for $PGHOST"; sleep 2; done
              psql -v ON_ERROR_STOP=1 -c 'CREATE TABLE IF NOT EXISTS orders (id serial PRIMARY KEY, item text NOT NULL, status text NOT NULL DEFAULT '"'"'NEW'"'"')'
              psql -tAc "SELECT 'migration done, tables: ' || count(*) FROM information_schema.tables WHERE table_schema = 'public'"
{{- end }}
```

The annotations:

- `helm.sh/hook`: when to run. One object can have several hook points.
- `helm.sh/hook-weight`: order among hooks of the same point (lower first, as strings).
- `helm.sh/hook-delete-policy`: `before-hook-creation` deletes the previous Job before creating a new one (otherwise the second upgrade fails because the Job exists); `hook-succeeded` / `hook-failed` delete it afterwards.

Hook objects are **not part of the release manifest**: `helm uninstall` does not delete them, and `helm get manifest` does not show them (`helm get hooks` does). Why `post-install` and not `pre-install`? On the first install the database does not exist yet; a `pre-install` Job would wait for a Service that has not been created.

### 13.4 Tests

A **test** is a Pod (or Job) with the `helm.sh/hook: test` annotation. `helm test RELEASE` runs it; a zero exit code is a pass. Tests check a *deployed* release: smoke tests, not unit tests.

```yaml
# file: charts/orders/templates/tests/api-smoke-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "orders.fullname" . }}-smoke-test
  labels:
    {{- include "orders.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  restartPolicy: Never
  containers:
    - name: smoke
      image: busybox:1.37
      command:
        - sh
        - -c
        - |
          set -e
          url=http://{{ include "orders.fullname" . }}-api:{{ .Values.api.service.port }}
          wget -qO- $url/ | grep -q '"service": "orders-api"'
          wget -qO- --post-data '{"item":"smoke-test"}' $url/orders | grep -q '"status": "NEW"'
          echo "smoke test passed against $url"
```

### 13.5 Run it all

The first attempt to *upgrade* the existing `orders` release to chart 0.2.0 hung for the whole `--timeout` and failed with:

```text
Error: UPGRADE FAILED: pre-upgrade hooks failed: resource Job/orders-helm/orders-db-migrate not ready. status: InProgress, message: Job in progress
context deadline exceeded
```

The reason is ordering. `pre-upgrade` hooks run **before** the new objects are applied, and in this upgrade the new objects include the database itself. The migration Job waited for a PostgreSQL that could only be created after the Job finished. When you add a dependency that a hook needs, either ship it in one release and the hook in the next, or (as here, in a dev environment) reinstall:

```console
$ helm uninstall orders -n orders-helm --wait
These resources were kept due to the resource policy:
[Secret] orders-db

release "orders" uninstalled
$ kubectl -n orders-helm delete job orders-db-migrate --ignore-not-found
$ helm install orders charts/orders -n orders-helm -f values/orders-dev.yaml --wait --timeout 4m | grep -E '^(STATUS|REVISION)'
STATUS: deployed
REVISION: 1
$ kubectl -n orders-helm get deploy,statefulset -o custom-columns=KIND:.kind,NAME:.metadata.name,READY:.status.readyReplicas
KIND          NAME              READY
Deployment    orders-api        1
Deployment    orders-shipping   1
StatefulSet   orders-postgres   1
```

The uninstall kept the Secret (`helm.sh/resource-policy: keep`), and the new install took it over, so the password did not change. The failed migration Job from the hung upgrade was *not* removed by the uninstall, because hooks are not part of the release; it is deleted by hand above (the `before-hook-creation` policy would also have removed it).

On install, the `post-install` hook ran after all objects existed; Helm waited for it (with the default `hookOnly` strategy Helm waits for hooks even without `--wait`), and the `hook-succeeded` policy deleted the Job, so it no longer exists. Upgrades now run the migration first:

```console
$ helm upgrade orders charts/orders -n orders-helm -f values/orders-dev.yaml --wait --timeout 4m | grep -E '^(STATUS|REVISION)'
STATUS: deployed
REVISION: 2
$ helm get hooks orders -n orders-helm | grep -E '^# Source|hook"'
# Source: orders/templates/tests/api-smoke-test.yaml
    "helm.sh/hook": test
# Source: orders/templates/db-migrate-job.yaml
    "helm.sh/hook": post-install,pre-upgrade
$ kubectl -n orders-helm exec orders-postgres-0 -- psql -U postgres -d orders -tAc '\dt'
public|orders|table|postgres
$ helm test orders -n orders-helm --logs | sed -n '/TEST SUITE/,$p'
TEST SUITE:     orders-smoke-test
Last Started:   <any>
Last Completed: <any>
Phase:          Succeeded

POD LOGS: orders-smoke-test (smoke)
smoke test passed against http://orders-api:80
```

A hook Job's log disappears with the Job when `hook-succeeded` deletes it. To keep hook logs, drop `hook-succeeded` from the delete policy and rely on `before-hook-creation`, or ship logs to a central store ([guide 08](08-observability-and-troubleshooting.md)).
---

## 14. Library charts

When several services share the same shape (a Deployment, a Service, the same labels and probes), copying the templates into every chart brings back the drift problem from section 1. A **library chart** (`type: library`) contains only named templates (`define`). It renders nothing by itself and cannot be installed; application charts list it as a dependency and `include` its templates.

```yaml
# file: charts/svc-lib/Chart.yaml
apiVersion: v2
name: svc-lib
description: Shared templates for the orders team's HTTP services
type: library
version: 1.0.0
```

```yaml
# file: charts/svc-lib/templates/_service.tpl
{{/* Standard labels. Argument: the root context. */}}
{{- define "svc-lib.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version }}
{{- end }}

{{- define "svc-lib.selector" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/* A Deployment for an HTTP service, driven by .Values.service. */}}
{{- define "svc-lib.deployment" -}}
{{- $v := .Values.service -}}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc-lib.labels" . | nindent 4 }}
spec:
  replicas: {{ $v.replicas | default 1 }}
  selector:
    matchLabels:
      {{- include "svc-lib.selector" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "svc-lib.selector" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: {{ required "service.image is required" $v.image }}
          ports:
            - name: http
              containerPort: {{ $v.port | default 8080 }}
          {{- with $v.env }}
          env:
            {{- range $name, $value := . }}
            - name: {{ $name }}
              value: {{ $value | quote }}
            {{- end }}
          {{- end }}
          readinessProbe:
            httpGet: {path: {{ $v.readinessPath | default "/readyz" }}, port: http}
          resources:
            {{- toYaml ($v.resources | default (dict "requests" (dict "cpu" "10m" "memory" "16Mi"))) | nindent 12 }}
{{- end }}

{{/* A ClusterIP Service in front of it. */}}
{{- define "svc-lib.service" -}}
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc-lib.labels" . | nindent 4 }}
spec:
  selector:
    {{- include "svc-lib.selector" . | nindent 4 }}
  ports:
    - name: http
      port: 80
      targetPort: http
{{- end }}
```

A new service of the orders team, `notifier`, is now just values and two one-line templates:

```yaml
# file: charts/notifier/Chart.yaml
apiVersion: v2
name: notifier
type: application
version: 0.1.0
appVersion: "1.0.0"
dependencies:
  - name: svc-lib
    version: "1.x"
    repository: "file://../svc-lib"
```

```yaml
# file: charts/notifier/values.yaml
service:
  image: localhost:54701/orders-api:1.0.0   # reuses the orders image as a stand-in
  replicas: 2
  env:
    APP_ENV: dev
    GREETING: notifier says hi
```

```yaml
# file: charts/notifier/templates/deployment.yaml
{{ include "svc-lib.deployment" . }}
```

```yaml
# file: charts/notifier/templates/service.yaml
{{ include "svc-lib.service" . }}
```

```console
$ helm dependency update charts/notifier | tail -2
Saving 1 charts
Deleting outdated charts
$ helm template notifier charts/notifier --show-only templates/deployment.yaml | grep -vE '^# '
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notifier
  labels:
    app.kubernetes.io/name: notifier
    app.kubernetes.io/instance: notifier
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
    helm.sh/chart: notifier-0.1.0
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: notifier
      app.kubernetes.io/instance: notifier
  template:
    metadata:
      labels:
        app.kubernetes.io/name: notifier
        app.kubernetes.io/instance: notifier
    spec:
      containers:
        - name: notifier
          image: localhost:54701/orders-api:1.0.0
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: APP_ENV
              value: "dev"
            - name: GREETING
              value: "notifier says hi"
          readinessProbe:
            httpGet: {path: /readyz, port: http}
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
$ helm template notifier charts/notifier --set service.image=null 2>&1 | grep required
Error: execution error at (notifier/templates/deployment.yaml:2:3): service.image is required
$ helm install lib charts/svc-lib -n helm-demo 2>&1
Error: INSTALLATION FAILED: library charts are not installable
```

The library's templates run with the *application* chart's context, so `.Chart.Name` is `notifier`, not `svc-lib`. A library is versioned like any chart; bumping it and running `helm dependency update` in each service is how a fix reaches all of them. Popular public libraries follow this pattern (for example the `common` library charts that chart publishers share between their charts).

---

## 15. Packaging and publishing charts to an OCI registry

### 15.1 `helm package`

A chart is distributed as a gzipped tarball named `NAME-VERSION.tgz`. `helm package` builds it (honouring `.helmignore`), and can override the versions, which is how pipelines stamp a build number:

```console
$ mkdir -p dist
$ helm package charts/postgres -d dist
Successfully packaged chart and saved it to: dist/postgres-0.1.0.tgz
$ helm package charts/orders -d dist --version 0.2.0 --app-version 1.0.0
Successfully packaged chart and saved it to: dist/orders-0.2.0.tgz
$ tar tzf dist/orders-0.2.0.tgz | sort
orders/Chart.lock
orders/Chart.yaml
orders/charts/postgres/Chart.yaml
orders/charts/postgres/templates/service.yaml
orders/charts/postgres/templates/statefulset.yaml
orders/charts/postgres/values.yaml
orders/templates/NOTES.txt
orders/templates/_helpers.tpl
orders/templates/api-deployment.yaml
orders/templates/api-hpa.yaml
orders/templates/api-service.yaml
orders/templates/configmap.yaml
orders/templates/db-migrate-job.yaml
orders/templates/secret.yaml
orders/templates/shipping-deployment.yaml
orders/templates/tests/api-smoke-test.yaml
orders/values.schema.json
orders/values.yaml
```

The package contains the dependency, unpacked under `orders/charts/postgres/`: a packaged chart is self-contained and needs no access to the dependency's repository at install time. Helm 4 builds **reproducible** archives (file times are fixed; `SOURCE_DATE_EPOCH` is honoured), so packaging the same sources twice gives the same bytes and the same digest:

```console
$ helm package charts/postgres -d /tmp/again >/dev/null && sha256sum dist/postgres-0.1.0.tgz /tmp/again/postgres-0.1.0.tgz | awk '{print $1}' | uniq | wc -l; rm -rf /tmp/again
1
```

### 15.2 Push to an OCI registry

OCI registries store charts as **artifacts** next to images. The reference is `oci://HOST/PATH`; Helm appends the chart name and uses the chart version as the tag. Our lab registry speaks plain HTTP, hence `--plain-http`; a real registry uses HTTPS and needs `helm registry login HOST` first.

```console
$ helm push dist/postgres-0.1.0.tgz oci://localhost:54701/charts --plain-http
Pushed: localhost:54701/charts/postgres:0.1.0
Digest: sha256:<any>
$ helm push dist/orders-0.2.0.tgz oci://localhost:54701/charts --plain-http
Pushed: localhost:54701/charts/orders:0.2.0
Digest: sha256:<any>
$ curl -s http://localhost:54701/v2/charts/orders/tags/list
{"name":"charts/orders","tags":["0.2.0"]}
$ curl -s -H 'Accept: application/vnd.oci.image.manifest.v1+json' http://localhost:54701/v2/charts/orders/manifests/0.2.0 | jq -r '.config.mediaType, .layers[].mediaType'
application/vnd.cncf.helm.config.v1+json
application/vnd.cncf.helm.chart.content.v1.tar+gzip
```

The media types show that this is a Helm chart, not a container image: registries, scanners and tools like Argo CD and Flux recognize it by them.

### 15.3 Install from the registry, by version and by digest

```console
$ helm show chart oci://localhost:54701/charts/orders --version 0.2.0 --plain-http 2>/dev/null | grep -E '^(name|version|appVersion):'
appVersion: 1.0.0
name: orders
version: 0.2.0
$ helm upgrade --install orders oci://localhost:54701/charts/orders --version 0.2.0 --plain-http -n orders-helm -f values/orders-dev.yaml --wait --timeout 5m 2>&1 | grep -E '^(Pulled|Digest|STATUS|REVISION)'
Pulled: localhost:54701/charts/orders:0.2.0
Digest: sha256:<any>
STATUS: deployed
REVISION: 3
$ helm list -n orders-helm -o json | jq -r '.[] | .name + " " + .chart + " rev " + (.revision|tostring)'
orders orders-0.2.0 rev 3
```

A version tag in a registry can be **overwritten** by pushing again. A digest cannot. For production, pin the digest: Helm 4 downloads by digest and refuses the chart if the bytes do not match.

```console
$ DIGEST=$(helm show chart oci://localhost:54701/charts/orders --version 0.2.0 --plain-http 2>&1 >/dev/null | awk '/^Digest:/{print $2}'); echo "${DIGEST:0:15}..."; helm template t oci://localhost:54701/charts/orders@$DIGEST --plain-http 2>/dev/null | grep -c '^kind:'
sha256:<any>
9
$ helm template t oci://localhost:54701/charts/orders@sha256:0000000000000000000000000000000000000000000000000000000000000000 --plain-http 2>&1 | tail -1
Error: failed to perform "FetchReference" on source: localhost:54701/charts/orders@sha256:0000000000000000000000000000000000000000000000000000000000000000: not found
```

### 15.4 Dependencies from a registry

Now that `postgres` is in the registry, the orders chart can depend on it from there instead of a sibling directory. Only the `repository` line changes:

```yaml
# file: charts/orders/Chart.yaml
apiVersion: v2
name: orders
description: The orders system (orders-api, the shipping worker and PostgreSQL)
type: application
version: 0.2.1
appVersion: "1.0.0"
kubeVersion: ">=1.30.0-0"
maintainers:
  - name: orders-team
dependencies:
  - name: postgres
    version: "0.1.x"
    repository: "oci://localhost:54701/charts"
    condition: postgres.enabled
```

```console
$ helm dependency update charts/orders --plain-http 2>&1 | grep -vE 'Hang tight|podinfo|Happy Helming'
Saving 1 charts
Downloading postgres from repo oci://localhost:54701/charts
Pulled: localhost:54701/charts/postgres:0.1.0
Digest: sha256:<any>
Deleting outdated charts
$ grep -A3 'dependencies:' charts/orders/Chart.lock
dependencies:
- name: postgres
  repository: oci://localhost:54701/charts
  version: 0.1.0
```

### 15.5 Signing and provenance

`helm package --sign` writes a **provenance file** (`.prov`) next to the package: a PGP-signed document with the chart's metadata and the SHA-256 of the archive. `helm verify` and `helm install --verify` check it. Helm reads classic GnuPG keyrings; GnuPG 2 keeps keys in a different format, so export the secret key to a file first. The key below is a throwaway key made for the demo, created in a private GnuPG home (`GNUPGHOME=$PWD/demo-gnupg`) so it does not end up in your own keyring:

```console
$ mkdir -p -m 700 demo-gnupg
$ GNUPGHOME=$PWD/demo-gnupg gpg --batch --passphrase '' --quick-gen-key 'Orders Charts <charts@orders.example>' ed25519 sign 1d 2>/dev/null; GNUPGHOME=$PWD/demo-gnupg gpg --list-keys --with-colons 'Orders Charts' 2>/dev/null | grep -c '^pub'
1
$ GNUPGHOME=$PWD/demo-gnupg gpg --batch --export-secret-keys 'Orders Charts' > dist/secring.gpg && GNUPGHOME=$PWD/demo-gnupg gpg --export 'Orders Charts' > dist/pubring.gpg
$ helm package charts/postgres -d dist --sign --key 'Orders Charts' --keyring dist/secring.gpg
Successfully packaged chart and saved it to: dist/postgres-0.1.0.tgz
$ head -12 dist/postgres-0.1.0.tgz.prov
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

apiVersion: v2
appVersion: "18"
description: A single-instance PostgreSQL for development and tests
name: postgres
type: application
version: 0.1.0

...
files:
$ helm verify dist/postgres-0.1.0.tgz --keyring dist/pubring.gpg
Signed by: Orders Charts <charts@orders.example>
Using Key With Fingerprint: <any>
Chart Hash Verified: sha256:<any>
```

`helm push` uploads the `.prov` file with the chart when it sits next to it, as a second layer of the artifact:

```console
$ helm push dist/postgres-0.1.0.tgz oci://localhost:54701/charts --plain-http 2>&1 | head -1
Pushed: localhost:54701/charts/postgres:0.1.0
$ curl -s -H 'Accept: application/vnd.oci.image.manifest.v1+json' http://localhost:54701/v2/charts/postgres/manifests/0.1.0 | jq -r '.layers[].mediaType' | sort
application/vnd.cncf.helm.chart.content.v1.tar+gzip
application/vnd.cncf.helm.chart.provenance.v1.prov
```

Pushing the same version again silently replaced the tag `0.1.0`: registries allow it unless you turn on tag immutability, which most hosted registries offer. Many organisations now sign OCI artifacts with **Sigstore cosign** instead (`cosign sign localhost:54701/charts/orders@sha256:...`), which works for charts and images alike and needs no long-lived PGP keys; that requires the cosign tool, which is not used here.

### 15.6 Classic repositories, briefly

A classic repository is any static web server with the packages and an `index.yaml`. `helm repo index` builds the index:

```console
$ mkdir -p repo && cp dist/orders-0.2.0.tgz dist/postgres-0.1.0.tgz repo/ && helm repo index repo --url https://charts.orders.example
$ grep -E '^  [a-z]+:$|^    version:|^    - https' repo/index.yaml
  orders:
    - https://charts.orders.example/orders-0.2.0.tgz
    version: 0.2.0
  postgres:
    - https://charts.orders.example/postgres-0.1.0.tgz
    version: 0.1.0
```

Upload the directory to any web host (S3, GitHub Pages, Nginx) and users `helm repo add` it. Every upload must regenerate the whole `index.yaml` (`--merge` helps), which is one reason OCI registries replaced classic repositories for new projects.

---

## 16. Kustomize versus Helm, and combining them

| | Kustomize | Helm |
|---|---|---|
| Model | Patch plain YAML | Render templates from values |
| What you write | Valid manifests + `kustomization.yaml` | Templates (Go template language) + `values.yaml` |
| Learning curve | Small; everything is YAML | Template language, scoping, whitespace, helpers |
| Distribution to others | Git URL of a directory | Versioned, signed packages in registries |
| Parameters | Anything can be patched, nothing is declared | Only what the chart author exposed in values (plus post-rendering) |
| Lifecycle | None: it prints YAML; `kubectl`/GitOps apply it | Releases, revisions, rollback, hooks, tests |
| Pruning | Needs ApplySets or GitOps | Built in (objects removed from the chart are deleted on upgrade) |
| Config change → rollout | Automatic (hash suffix) | Manual pattern (checksum annotation) |
| Best for | Your own apps across environments; last-mile changes to third-party YAML | Software you install from others; software you ship to others; apps with install logic (hooks) |

Most teams use both: **Helm for third-party software** (ingress controllers, cert-manager, Prometheus, databases operators) and **Kustomize for their own applications**, or a Helm chart for their application with **Kustomize overlays for the last mile** in each environment. Three ways to combine them, all run below.

### 16.1 Render with Helm, then patch with Kustomize

The simplest, most transparent way: `helm template` writes plain YAML into a file that a kustomization uses as a resource. The rendered file is committed, so reviewers see the exact YAML and a chart upgrade shows up as a diff.

```console
$ mkdir -p combine/rendered
$ helm template notifier charts/notifier -n notify > combine/rendered/notifier.yaml
$ wc -l < combine/rendered/notifier.yaml
64
```

```yaml
# file: combine/rendered/kustomization.yaml
namespace: notify
resources:
  - notifier.yaml
patches:
  - target: {kind: Deployment, name: notifier}
    patch: |-
      - op: add
        path: /spec/template/spec/tolerations
        value:
          - {key: dedicated, operator: Equal, value: orders, effect: NoSchedule}
```

```console
$ kustomize build combine/rendered | grep -A3 'tolerations:'
      tolerations:
      - effect: NoSchedule
        key: dedicated
        operator: Equal
```

### 16.2 `helmCharts` inside a kustomization

Kustomize can call Helm itself. `helmCharts` names a chart, a repository, a version and values; `kustomize build --enable-helm` runs `helm template` and then applies the kustomization's transformations to the result. The flag is required because running an external program from a build is a security decision.

```yaml
# file: combine/helmcharts/kustomization.yaml
namespace: web
helmCharts:
  - name: podinfo
    repo: https://stefanprodan.github.io/podinfo
    version: 7.0.0
    releaseName: web
    namespace: web
    valuesInline:
      replicaCount: 2
    # Helm test hooks would otherwise come out as plain Pods (see below).
    skipTests: true
patches:
  - target: {kind: Deployment}
    patch: |-
      - op: add
        path: /metadata/annotations/patched-by
        value: kustomize
```

```console
$ kustomize build combine/helmcharts
Error: trouble configuring builtin HelmChartInflationGenerator with config: `
name: podinfo
namespace: web
releaseName: web
repo: https://stefanprodan.github.io/podinfo
skipTests: true
valuesInline:
  replicaCount: 2
version: 7.0.0
`: must specify --enable-helm
$ kustomize build --enable-helm combine/helmcharts | grep -E '^kind:|patched-by|^  replicas'
kind: Service
kind: Deployment
    patched-by: kustomize
  replicas: 2
$ ls combine/helmcharts/charts
podinfo-7.0.0
```

Things to know:

- Kustomize **renders** the chart; Helm never installs it. There is no release, no history, no `helm rollback`, and **hooks become ordinary objects** (a `pre-install` Job is applied together with everything else; test Pods are applied as normal Pods unless `skipTests: true`). Charts that rely on hooks or `lookup` may not work this way.
- The chart is downloaded into `charts/` next to the kustomization; add it to `.gitignore` or commit it deliberately.
- `kubectl apply -k` does **not** support `--enable-helm`; use `kustomize build --enable-helm | kubectl apply -f -`. Argo CD supports it with a setting (`kustomize.buildOptions: --enable-helm`).

### 16.3 A Helm 4 post-renderer plugin that runs Kustomize

A **post-renderer** receives every rendered manifest on stdin and returns modified manifests on stdout, after templating and before Helm applies them. The release keeps all of Helm's features (history, rollback, hooks), and you get Kustomize's patching. In Helm 4, a post-renderer is a plugin of type `postrenderer/v1`:

```yaml
# file: plugins/kustomize-label/plugin.yaml
apiVersion: v1
type: postrenderer/v1
name: kustomize-label
version: 0.1.0
runtime: subprocess
runtimeConfig:
  platformCommand:
    - command: sh
      args: ["${HELM_PLUGIN_DIR}/render.sh"]
```

```bash
# file: plugins/kustomize-label/render.sh
# Post-renderer: rendered manifests arrive on stdin; print the result on stdout.
# Argument 1 (from --post-renderer-args): the team label to add.
set -e
dir=$(mktemp -d)
trap 'rm -rf "$dir"' EXIT
cat > "$dir/all.yaml"
cat > "$dir/kustomization.yaml" <<EOF
resources: [all.yaml]
labels:
  - pairs: {team: ${1:-unknown}}
commonAnnotations:
  post-rendered-by: kustomize
EOF
kustomize build "$dir"
```

```console
$ helm plugin install ./plugins/kustomize-label
Installing plugin from local directory (development mode)
Installed plugin: kustomize-label
$ helm plugin list
NAME           	VERSION	TYPE           	APIVERSION	PROVENANCE	SOURCE
diff           	3.15.16	cli/v1         	legacy    	unknown   	unknown
kustomize-label	0.1.0  	postrenderer/v1	v1        	local dev 	unknown
$ helm template notifier charts/notifier --post-renderer kustomize-label --post-renderer-args orders --show-only templates/service.yaml | grep -E 'team|post-rendered'
    post-rendered-by: kustomize
    team: orders
$ helm install notifier charts/notifier -n notify --create-namespace --post-renderer kustomize-label --post-renderer-args orders --wait | grep STATUS
STATUS: deployed
$ kubectl -n notify get deploy notifier -o jsonpath='{.metadata.labels.team} {.metadata.annotations.post-rendered-by}{"\n"}'
orders kustomize
$ helm uninstall notifier -n notify --wait
release "notifier" uninstalled
```

Plugins installed from a local directory are not signature-checked ("development mode"); plugins from archives are verified against their `.prov` file. In Helm 3 you passed the path of any executable (`--post-renderer ./script.sh`); in Helm 4 that is an error, and the script must be wrapped in a plugin as above.

---

## 17. CI/CD pipelines

**Continuous integration (CI)** builds and tests every change; **continuous delivery (CD)** makes every successful build deployable, and deploys it to some environments automatically. For Kubernetes, a typical pipeline is:

```text
 commit ──► test ──► build image ──► scan ──► push ──► render + validate manifests ──► deploy dev ──► (approve) ──► deploy prod
           unit     docker build    trivy     registry   kustomize/helm + kubeconform     kubectl/helm, or a commit
           tests    tag = git SHA   SBOM       by digest                                   to a GitOps repo
```

Rules that save trouble:

- **Build once, deploy many.** The image that passed tests in dev is the one that goes to prod: promote the **same digest**, never rebuild per environment.
- **Immutable tags.** Tag images with the Git commit SHA or a version, never only `latest`. Deploy by digest where you can.
- **Validate rendered output**, not just the templates: `kubeconform`, `kubectl apply --dry-run=server`, policy checks ([guide 06](06-security.md)).
- **Wait for the rollout** (`kubectl rollout status`, `helm --wait`) so a broken deploy fails the pipeline.
- **Push or pull?** In a *push* pipeline, CI holds cluster credentials and runs `kubectl`/`helm`. In a *pull* (GitOps) setup, CI only commits the new version to Git, and a controller in the cluster applies it (sections 18 to 21). Pull is safer: no cluster credentials in CI, and Git is the audit log.

### 17.1 A pipeline you can run locally

This script performs every stage of a push pipeline against the lab: it builds orders-api 1.1.0, smoke-tests the container, pushes it, scans it with **Trivy** (run as a container), updates and validates the staging overlay, and deploys it.

```bash
# file: ci/pipeline.sh
# Usage: bash ci/pipeline.sh VERSION   (run from the repository root)
set -euo pipefail
VERSION=${1:?usage: pipeline.sh VERSION}
IMAGE=localhost:54701/orders-api
step() { printf '== %s\n' "$*"; }

step "1. test"
python3 -m py_compile app/main.py && echo "syntax ok"

step "2. build $IMAGE:$VERSION"
docker build -q --build-arg VERSION="$VERSION" -t "$IMAGE:$VERSION" app >/dev/null
echo "built"

step "3. smoke test the container"
cid=$(docker run -d --rm -p 127.0.0.1::8080 "$IMAGE:$VERSION")
trap 'docker stop "$cid" >/dev/null' EXIT
port=$(docker port "$cid" 8080 | head -1 | cut -d: -f2)
for i in $(seq 30); do curl -sf "localhost:$port/healthz" >/dev/null && break; sleep 0.5; done
curl -s "localhost:$port/" | grep -o '"version": "[^"]*"'

step "4. push"
docker push -q "$IMAGE:$VERSION"
DIGEST=$(docker inspect --format '{{index .RepoDigests 0}}' "$IMAGE:$VERSION" | cut -d@ -f2)
echo "digest ${DIGEST:0:19}..."

step "5. scan (fail on fixable CRITICAL vulnerabilities)"
docker run --rm --network host -v g07-trivy-cache:/root/.cache aquasec/trivy:0.77.0 image \
  --quiet --insecure --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 \
  --format json "$IMAGE:$VERSION" > /dev/null && echo "no fixable CRITICAL vulnerabilities"

step "6. render and validate the staging overlay"
(cd orders/overlays/staging && kustomize edit set image "$IMAGE:$VERSION@$DIGEST")
kustomize build orders/overlays/staging | kubeconform -strict -summary -kubernetes-version 1.37.0

step "7. deploy to staging"
kubectl create namespace orders-staging --dry-run=client -o yaml | kubectl apply -f - | grep -v unchanged || true
kubectl apply -k orders/overlays/staging | grep -v unchanged
kubectl -n orders-staging rollout status deployment/orders-api --timeout=180s
```

```console
$ bash ci/pipeline.sh 1.1.0
== 1. test
syntax ok
== 2. build localhost:54701/orders-api:1.1.0
built
== 3. smoke test the container
"version": "1.1.0"
== 4. push
localhost:54701/orders-api:1.1.0
digest sha256:<any>
== 5. scan (fail on fixable CRITICAL vulnerabilities)
no fixable CRITICAL vulnerabilities
== 6. render and validate the staging overlay
Summary: 7 resources found parsing stdin - Valid: 7, Invalid: 0, Errors: 0, Skipped: 0
== 7. deploy to staging
namespace/orders-staging created
configmap/orders-config-2gg58ggf78 created
secret/orders-db-cbdk8c6c2d created
service/orders-api created
service/postgres created
deployment.apps/orders-api created
deployment.apps/shipping created
statefulset.apps/postgres created
...
deployment "orders-api" successfully rolled out
$ kubectl -n orders-staging exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.1.0", "env": "staging", "greeting": "hello", "pod": "<any>"}
$ grep -A3 'images:' orders/overlays/staging/kustomization.yaml
images:
- digest: sha256:<any>
  name: localhost:54701/orders-api
  newTag: 1.1.0
```

What to notice:

- The overlay now pins **tag and digest** (`1.1.0@sha256:...`). The tag is for humans; the runtime uses the digest. The edited `kustomization.yaml` is what a real pipeline would commit back to Git (or propose in a pull request), so that Git always says what runs.
- The scan step only fails on *fixable* critical issues (`--ignore-unfixed`); failing on every finding blocks all releases on issues nobody can fix yet. Keep the full report (`--format table`, or SARIF for GitHub code scanning) as a pipeline artifact. Trivy's database changes daily, so the same image can pass today and fail tomorrow: that is the point of scanning on every build and also regularly in the registry.
- Trivy needs no installation here: it runs from its container image, with its vulnerability database cached in a Docker volume (`g07-trivy-cache`).

### 17.2 The same pipeline in GitHub Actions

**Not run**: this needs GitHub's hosted runners and a registry account. It is the shape most teams use: test and build on every pull request, push and update the GitOps repository on `main`.

```yaml
# .github/workflows/orders-api.yaml  (not run)
name: orders-api
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  packages: write          # push to ghcr.io with the built-in token

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v5
      - run: python3 -m py_compile app/main.py
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: push
        uses: docker/build-push-action@v6
        with:
          context: app
          build-args: VERSION=${{ github.sha }}
          push: ${{ github.event_name == 'push' }}
          tags: ghcr.io/example/orders-api:${{ github.sha }}
      - uses: aquasecurity/trivy-action@0.33.1
        with:
          image-ref: ghcr.io/example/orders-api:${{ github.sha }}
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"
      - name: Validate manifests
        run: |
          kustomize build orders/overlays/staging | kubeconform -strict -summary
          helm lint charts/orders --strict

  promote-to-staging:
    if: github.event_name == 'push'
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          repository: example/orders-config     # the GitOps repository
          token: ${{ secrets.CONFIG_REPO_TOKEN }}
      - run: |
          cd overlays/staging
          kustomize edit set image ghcr.io/example/orders-api:${{ github.sha }}@${{ needs.build.outputs.digest }}
          git config user.name ci-bot && git config user.email ci-bot@example.com
          git commit -am "staging: orders-api ${{ github.sha }}" && git push
```

The second job is the GitOps hand-off: CI never touches the cluster; it commits the new image reference, and Argo CD or Flux deploys it. The action versions shown were not checked against their current releases; pin them (better: pin to a commit SHA) and let a bot such as Dependabot or Renovate update them.

Other CI systems (GitLab CI, Jenkins, Tekton, Azure Pipelines) follow the same stages; Tekton and Argo Workflows run the pipeline itself as pods inside Kubernetes.

---

## 18. GitOps principles

**GitOps** is a way of running delivery in which:

1. **The desired state is declarative**: manifests, kustomizations, Helm values.
2. **It is versioned and immutable**: it lives in Git, every change is a commit, the history is the audit log, and a revert is a rollback.
3. **It is pulled automatically**: an agent *inside* the cluster fetches the desired state; nobody runs `kubectl apply` from a laptop or a CI job.
4. **It is continuously reconciled**: the agent compares desired and live state all the time and corrects differences (drift).

These four principles are written down by the CNCF OpenGitOps project. The two widely used agents are **Argo CD** and **Flux**, both CNCF graduated projects.

What changes for the team:

| Before | With GitOps |
|---|---|
| CI has cluster-admin credentials | CI only writes to Git; the cluster pulls |
| "What runs in prod?" means `kubectl get` | It means "look at the `prod` folder at `main`" |
| Manual hotfixes with `kubectl edit` persist and are forgotten | They are detected as drift and reverted (or at least reported) |
| Rollback means re-running an old pipeline | `git revert` |
| Disaster recovery means re-running every pipeline | Point a new cluster at the repository |

A common repository layout keeps **application source** and **deployment configuration** in different repositories. The config repository has one folder per environment (here: `envs/dev`, `envs/staging`), and promotion between environments is a commit that changes an image reference in the next environment's folder (section [23](#23-image-automation-and-promotion-between-environments)). Avoid one *branch* per environment: merges between environment branches drift and conflict; folders on one branch are easier to compare and review.

---

## 19. Argo CD: install, first Application, sync, drift and self-heal

**Argo CD** runs in the cluster as a few components:

| Component | Job |
|---|---|
| `argocd-repo-server` | Clones Git repositories and renders manifests (plain YAML, Kustomize, Helm, plugins) |
| `argocd-application-controller` | Compares rendered manifests with live objects, reports sync and health status, applies changes |
| `argocd-server` | API and web UI, used by the `argocd` CLI |
| `argocd-applicationset-controller` | Generates Applications from templates (section 20) |
| `argocd-redis`, `argocd-dex-server`, `argocd-notifications-controller` | Cache, single sign-on, notifications |

The central object is the **Application** custom resource: "render *this path* of *this repository* at *this revision*, and make *this namespace* of *this cluster* look like it."

### 19.1 Install

The project publishes a plain manifest per release. It contains large CRDs, so apply it server-side:

```console
$ kubectl create namespace argocd
namespace/argocd created
$ kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/install.yaml | grep -c serverside-applied
60
$ kubectl -n argocd rollout status deployment/argocd-repo-server --timeout=300s
...
deployment "argocd-repo-server" successfully rolled out
$ kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=300s
...
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n argocd rollout status deployment/argocd-server --timeout=300s
...
deployment "argocd-server" successfully rolled out
```

For production, the Argo CD Helm chart (`argo/argo-cd`) and the HA manifests (`ha/install.yaml`) are the usual choice; this lab uses the plain non-HA manifest.

### 19.2 Put the desired state in Git

The configuration repository gets a base and two environments. To keep the lab light, it holds only the orders-api and the shipping worker (no database):

```console
$ mkdir -p gitops/orders-config/base
$ cp orders/base/api.yaml orders/base/shipping.yaml gitops/orders-config/base/
```

```yaml
# file: gitops/orders-config/base/kustomization.yaml
resources:
  - api.yaml
  - shipping.yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: orders
configMapGenerator:
  - name: orders-config
    literals:
      - APP_ENV=base
      - GREETING=hello from git
secretGenerator:
  - name: orders-db
    literals:
      - password=not-a-real-secret     # see section 24 for real secrets
```

```yaml
# file: gitops/orders-config/envs/dev/kustomization.yaml
namespace: gitops-dev
resources:
  - ../../base
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=dev
images:
  - name: localhost:54701/orders-api
    newTag: 1.0.0
```

```yaml
# file: gitops/orders-config/envs/staging/kustomization.yaml
namespace: gitops-staging
resources:
  - ../../base
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=staging
replicas:
  - name: orders-api
    count: 2
images:
  - name: localhost:54701/orders-api
    newTag: 1.0.0
```

Commit and push to the in-cluster Git server (section 2.3). The repository-local `git config` keeps your global settings untouched:

```console
$ cd gitops/orders-config
$ git init -q -b main && git config user.name "Guide" && git config user.email guide@example.com
$ git add . && git commit -qm "orders: dev and staging" && git log --oneline | wc -l
1
$ git remote add origin http://127.0.0.1:54790/git/orders-config.git
$ git push -q origin main 2>&1; git ls-remote origin main | cut -c1-7
<any>
```

### 19.3 The Application

```yaml
# file: gitops/apps/orders-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://git-server.git.svc.cluster.local/git/orders-config.git
    targetRevision: main
    path: envs/dev
  destination:
    server: https://kubernetes.default.svc      # the cluster Argo CD runs in
    namespace: gitops-dev
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

No `automated` sync policy yet: Argo CD will only **report** what differs.

```console
$ kubectl apply -f gitops/apps/orders-dev.yaml
application.argoproj.io/orders-dev created
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.sync.status}'=OutOfSync --timeout=180s
application.argoproj.io/orders-dev condition met
$ kubectl -n argocd get application orders-dev -o jsonpath='{range .status.resources[*]}{.kind}/{.name}: {.status}{"\n"}{end}'
ConfigMap/orders-config-4g6cb56578: OutOfSync
Secret/orders-db-bb2mc4486b: OutOfSync
Service/orders-api: OutOfSync
Deployment/orders-api: OutOfSync
Deployment/shipping: OutOfSync
$ kubectl get namespace gitops-dev 2>&1
Error from server (NotFound): namespaces "gitops-dev" not found
```

Argo CD cloned the repository, ran Kustomize, and found five objects that do not exist yet. Nothing was changed in the cluster: not even the namespace exists.

### 19.4 Sync

A **sync** applies the rendered manifests. The `argocd` CLI or the web UI are the usual ways; underneath, a sync is a write to the Application's `operation` field, which you can also do with `kubectl`:

```console
$ kubectl -n argocd patch application orders-dev --type merge -p '{"operation":{"initiatedBy":{"username":"guide"},"sync":{"revision":"main","syncOptions":["CreateNamespace=true"]}}}'
application.argoproj.io/orders-dev patched
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.operationState.phase}'=Succeeded --timeout=180s
application.argoproj.io/orders-dev condition met
$ kubectl -n gitops-dev rollout status deployment/orders-api --timeout=180s
...
deployment "orders-api" successfully rolled out
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.health.status}'=Healthy --timeout=180s
application.argoproj.io/orders-dev condition met
$ kubectl -n argocd get application orders-dev -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision | cut -c1-60
NAME         SYNC     HEALTH    REVISION
orders-dev   Synced   Healthy   <any>
$ kubectl -n gitops-dev exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello from git", "pod": "<any>"}
```

**Sync status** (`Synced` / `OutOfSync`) compares Git with the cluster. **Health** (`Healthy`, `Progressing`, `Degraded`, `Missing`, `Suspended`) says whether the objects work: Argo CD knows how to judge Deployments, StatefulSets, Ingresses, PVCs and many custom resources, and you can add health checks in Lua.

A sync started this way does not inherit the Application's `syncOptions`: without `CreateNamespace=true` inside the operation, the first attempt failed with `namespaces "gitops-dev" not found`. The CLI and the UI copy the options for you.

The `argocd` CLI can talk to the Kubernetes API directly with your kubeconfig (`--core` mode), without logging in to the Argo CD server. It needs the current context's namespace to be `argocd`, so this example uses a temporary kubeconfig copy:

```console
$ cp "$KUBECONFIG" /tmp/argocd-kubeconfig && KUBECONFIG=/tmp/argocd-kubeconfig kubectl config set-context --current --namespace=argocd >/dev/null
$ KUBECONFIG=/tmp/argocd-kubeconfig argocd app list --core 2>/dev/null
NAME               CLUSTER                         NAMESPACE   PROJECT  STATUS  HEALTH   SYNCPOLICY  CONDITIONS  REPO                                                           PATH      TARGET
argocd/orders-dev  https://kubernetes.default.svc  gitops-dev  default  Synced  Healthy  Manual      <none>      http://git-server.git.svc.cluster.local/git/orders-config.git  envs/dev  main
$ rm /tmp/argocd-kubeconfig
```

(With a normal setup you run `argocd login`, against the `argocd-server` Service, with the initial password from the `argocd-initial-admin-secret` Secret, and then use `argocd app get`, `argocd app sync`, `argocd app diff`, `argocd app history`, `argocd app rollback`.)

### 19.5 Drift detection

Someone "fixes" production by hand:

```console
$ kubectl -n gitops-dev scale deployment orders-api --replicas=4
deployment.apps/orders-api scaled
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.sync.status}'=OutOfSync --timeout=120s
application.argoproj.io/orders-dev condition met
$ kubectl -n argocd get application orders-dev -o jsonpath='{range .status.resources[?(@.status=="OutOfSync")]}{.kind}/{.name}{"\n"}{end}'
Deployment/orders-api
```

Argo CD **watches** the live objects, so drift shows up within seconds. Changes in **Git** are noticed by polling, every 3 minutes by default (`timeout.reconciliation` in the `argocd-cm` ConfigMap), unless the Git server sends a webhook to `argocd-server`. To ask for a refresh immediately, annotate the Application:

```console
$ kubectl -n argocd annotate application orders-dev argocd.argoproj.io/refresh=normal --overwrite
application.argoproj.io/orders-dev annotated
```

### 19.6 Automated sync, prune and self-heal

```yaml
# file: gitops/apps/orders-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://git-server.git.svc.cluster.local/git/orders-config.git
    targetRevision: main
    path: envs/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: gitops-dev
  syncPolicy:
    automated:
      prune: true        # delete objects that were removed from Git
      selfHeal: true     # undo changes made in the cluster
    syncOptions:
      - CreateNamespace=true
```

```console
$ kubectl apply -f gitops/apps/orders-dev.yaml
application.argoproj.io/orders-dev configured
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.sync.status}'=Synced --timeout=120s
application.argoproj.io/orders-dev condition met
$ kubectl -n gitops-dev get deployment orders-api -o jsonpath='{.spec.replicas}{"\n"}'
1
```

Self-heal put the replica count back to 1, the value in Git. Try again; the change is undone within seconds:

```console
$ kubectl -n gitops-dev scale deployment orders-api --replicas=3 && kubectl -n gitops-dev wait deployment/orders-api --for=jsonpath='{.spec.replicas}'=1 --timeout=60s
deployment.apps/orders-api scaled
deployment.apps/orders-api condition met
```

Now change Git. A new greeting means a new ConfigMap (new hash), and the old one is pruned:

```console
$ cd gitops/orders-config
$ sed -i 's/APP_ENV=dev/APP_ENV=dev\n      - GREETING=hello from a commit/' envs/dev/kustomization.yaml
$ git commit -qam "dev: new greeting" && git push -q origin main 2>&1
$ kubectl -n argocd annotate application orders-dev argocd.argoproj.io/refresh=normal --overwrite >/dev/null
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.operationState.syncResult.revision}'=$(git rev-parse HEAD) --timeout=180s
application.argoproj.io/orders-dev condition met
$ kubectl -n gitops-dev rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n gitops-dev get configmaps -l app.kubernetes.io/part-of=orders -o name | wc -l
1
$ kubectl -n gitops-dev exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello from a commit", "pod": "<any>"}
```

And the history, kept by Argo CD in the Application status: the first sync was started by hand (`guide`), the second by the automated policy:

```console
$ kubectl -n argocd get application orders-dev -o jsonpath='{range .status.history[*]}{.id}{"\t"}{.source.path}{"\t"}{.initiatedBy.username}{.initiatedBy.automated}{"\n"}{end}'
0	envs/dev	guide
1	envs/dev	true
```

Rolling back in GitOps means `git revert` and push. `argocd app rollback` exists, but it requires turning off automated sync first (otherwise the controller syncs Git again immediately), and it leaves Git and the cluster disagreeing.

### 19.7 Things that cause permanent `OutOfSync`

Some fields are changed by controllers after apply: replicas managed by an HPA, `caBundle` injected into webhooks, defaults added by mutating webhooks. Argo CD would fight them forever. Tell it to ignore those fields in the Application:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true   # also do not overwrite them during sync
```

(A fragment, shown for reference.) Other useful sync options: `ServerSideApply=true` (recommended for big CRDs and for sharing fields with other controllers), `PruneLast=true`, `ApplyOutOfSyncOnly=true`, `Replace=true` (rarely). Per object, the annotation `argocd.argoproj.io/sync-options: Prune=false` protects it from pruning, and `argocd.argoproj.io/compare-options: IgnoreExtraneous` hides objects created by other tools.

---

## 20. Argo CD: Helm charts, sync waves, projects and ApplicationSets

### 20.1 A Helm chart from an OCI registry

An Application can deploy a chart instead of a Git path. Argo CD renders it with `helm template` (so there is **no Helm release**: `helm list` shows nothing, and Helm hooks are translated into Argo CD hooks) and then manages the objects like any others.

Inside the cluster, the lab registry is reachable as `g07-registry:5000`: kind nodes use Docker's DNS, and CoreDNS forwards to it, so pods can resolve the registry container's name. Argo CD needs a **repository Secret** to know it is an OCI Helm registry that speaks plain HTTP:

```yaml
# file: gitops/apps/lab-charts-repo.yaml
apiVersion: v1
kind: Secret
metadata:
  name: lab-charts
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: helm
  name: lab-charts
  url: g07-registry:5000/charts
  enableOCI: "true"
  insecureOCIForceHttp: "true"       # lab only: the registry has no TLS
```

```yaml
# file: gitops/apps/orders-helm.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-helm
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # delete the objects when the Application is deleted
spec:
  project: default
  source:
    repoURL: g07-registry:5000/charts
    chart: orders
    targetRevision: 0.2.0
    helm:
      releaseName: orders
      valuesObject:
        config:
          appEnv: staging
          greeting: deployed by Argo CD from a Helm chart
        database:
          password: argo-demo-password     # explicit: see the note on lookup below
        postgres:
          enabled: false
  destination:
    server: https://kubernetes.default.svc
    namespace: gitops-helm
  syncPolicy:
    automated: {prune: true, selfHeal: true}
    syncOptions: [CreateNamespace=true]
```

```console
$ kubectl apply -f gitops/apps/lab-charts-repo.yaml -f gitops/apps/orders-helm.yaml
secret/lab-charts created
Warning: metadata.finalizers: "resources-finalizer.argocd.argoproj.io": prefer a domain-qualified finalizer name including a path (/) to avoid accidental conflicts with other finalizer writers
application.argoproj.io/orders-helm created
$ kubectl -n argocd wait application/orders-helm --for=jsonpath='{.status.operationState.phase}'=Succeeded --timeout=240s
application.argoproj.io/orders-helm condition met
$ kubectl -n gitops-helm rollout status deployment/orders-api --timeout=180s
...
deployment "orders-api" successfully rolled out
$ kubectl -n argocd get application orders-helm -o jsonpath='{.status.sync.status} {.status.sync.revision}{"\n"}'
Synced 0.2.0
$ kubectl -n gitops-helm exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "staging", "greeting": "deployed by Argo CD from a Helm chart", "pod": "<any>"}
$ helm list -n gitops-helm
NAME	NAMESPACE	REVISION	UPDATED	STATUS	CHART	APP VERSION
```

The warning comes from the API server: recent Kubernetes versions (1.37 here) warn about finalizer names without a `/`; Argo CD's historic name still works. The chart's `lookup`-based password would not work here: Argo CD renders without cluster access for `lookup`, so a chart that generates a password on each render would change the Secret on every sync. That is why the values pass `database.password` explicitly. Prefer `existingSecret` with a Secret managed by a secrets tool (section [24](#24-secrets-in-gitops)).

The `resources-finalizer.argocd.argoproj.io` finalizer makes deleting the Application also delete its objects (a cascading delete). Without it, deleting an Application only removes Argo CD's record and **leaves everything running**:

```console
$ kubectl -n argocd delete application orders-helm --wait=true
application.argoproj.io "orders-helm" deleted from argocd namespace
$ kubectl -n gitops-helm get deploy 2>&1
No resources found in gitops-helm namespace.
```

### 20.2 Sync phases, waves and hooks

During a sync Argo CD applies objects in **phases** (`PreSync`, `Sync`, `PostSync`, `SyncFail`) and, within each phase, in **waves**: annotate objects with `argocd.argoproj.io/sync-wave: "<integer>"` and Argo CD applies the lowest wave first and waits until it is healthy before the next. Hooks are objects (usually Jobs) annotated with `argocd.argoproj.io/hook: PreSync` (or `PostSync`, `SyncFail`, `Skip`) and `argocd.argoproj.io/hook-delete-policy: HookSucceeded`.

```yaml
# Fragment: a migration that must finish before the new version is applied,
# and a ConfigMap that must exist before everything else.
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation,HookSucceeded
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: feature-flags
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
```

Helm hooks in charts are mapped automatically: `pre-install`/`pre-upgrade` become `PreSync`, `post-install`/`post-upgrade` become `PostSync`. The orders chart's migration Job is annotated `post-install,pre-upgrade`, which Argo CD would run as *both* — including before the database exists on the first sync, the same trap as in section 13.5. That is why the Application above disabled the bundled database. Charts written for GitOps keep hooks simple or annotate their Jobs with Argo CD hooks explicitly.

### 20.3 Projects

An **AppProject** limits what Applications in it may do: which repositories they may use, which clusters and namespaces they may deploy to, and which kinds they may create. The `default` project allows everything; real setups give each team a project:

```yaml
# file: gitops/apps/project-orders.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: orders
  namespace: argocd
spec:
  description: The orders team
  sourceRepos:
    - http://git-server.git.svc.cluster.local/git/orders-config.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: "gitops-*"
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace            # may create its namespaces, nothing else cluster-wide
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota        # quotas are set by the platform team
```

```console
$ kubectl apply -f gitops/apps/project-orders.yaml
appproject.argoproj.io/orders created
```

### 20.4 ApplicationSets: one template, many Applications

An **ApplicationSet** generates Applications from a template and a **generator**: a list, the directories or files of a Git repository, the clusters registered in Argo CD, pull requests of a repository, or a matrix of two generators. Here the Git directory generator makes one Application per folder under `envs/`, so adding an environment is adding a folder.

First hand over `orders-dev`: delete the hand-made Application (it has no finalizer, so its objects stay), then let the ApplicationSet recreate it.

```yaml
# file: gitops/apps/orders-appset.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: orders
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - git:
        repoURL: http://git-server.git.svc.cluster.local/git/orders-config.git
        revision: main
        directories:
          - path: envs/*
  template:
    metadata:
      name: 'orders-{{ .path.basename }}'
      labels:
        team: orders
    spec:
      project: orders
      source:
        repoURL: http://git-server.git.svc.cluster.local/git/orders-config.git
        targetRevision: main
        path: '{{ .path.path }}'
      destination:
        server: https://kubernetes.default.svc
        namespace: 'gitops-{{ .path.basename }}'
      syncPolicy:
        automated: {prune: true, selfHeal: true}
        syncOptions: [CreateNamespace=true]
```

```console
$ kubectl -n argocd delete application orders-dev
application.argoproj.io "orders-dev" deleted from argocd namespace
$ kubectl -n gitops-dev get deploy -o name
deployment.apps/orders-api
deployment.apps/shipping
$ kubectl apply -f gitops/apps/orders-appset.yaml
applicationset.argoproj.io/orders created
$ until kubectl -n argocd get application orders-dev orders-staging >/dev/null 2>&1; do sleep 1; done; echo "both Applications exist"
both Applications exist
$ kubectl -n argocd wait application/orders-dev application/orders-staging --for=jsonpath='{.status.health.status}'=Healthy --timeout=240s
application.argoproj.io/orders-dev condition met
application.argoproj.io/orders-staging condition met
$ kubectl -n argocd get applications -l team=orders -o custom-columns=NAME:.metadata.name,PROJECT:.spec.project,PATH:.spec.source.path,DEST:.spec.destination.namespace
NAME             PROJECT   PATH           DEST
orders-dev       orders    envs/dev       gitops-dev
orders-staging   orders    envs/staging   gitops-staging
$ kubectl -n gitops-staging rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n gitops-staging get deploy orders-api -o jsonpath='{.spec.replicas}{"\n"}'
2
```

(The loop waits for the ApplicationSet controller to create both Applications. `kubectl wait --for=create` with two names that do not exist yet returned `NotFound` immediately with kubectl 1.37.3, so it is not used here.)

Applications created by an ApplicationSet are owned by it: editing them by hand is undone, and deleting the ApplicationSet deletes them (configurable with `preserveResourcesOnDeletion`). Other common patterns:

- **App of apps**: one Application whose path contains Application manifests; it bootstraps everything else. Simple, still common.
- **Cluster generator**: one Application per cluster registered in Argo CD (multi-cluster fleets).
- **Pull request generator**: a preview environment per open pull request, deleted when the PR closes.

---

## 21. Flux

**Flux** is the other CNCF GitOps project. Where Argo CD is one application with a UI and its own model (Applications, Projects), Flux is a set of small controllers, each with its own custom resources, that compose like Kubernetes itself:

| Controller | Custom resources | Job |
|---|---|---|
| source-controller | `GitRepository`, `OCIRepository`, `HelmRepository`, `HelmChart`, `Bucket` | Fetches sources and makes them available as tarball artifacts inside the cluster |
| kustomize-controller | `Kustomization` (Flux's, not Kustomize's file) | Builds a path of a source with Kustomize and applies it with server-side apply; prunes; health checks |
| helm-controller | `HelmRelease` | Runs real Helm installs/upgrades (there *is* a Helm release, unlike Argo CD) |
| notification-controller | `Provider`, `Alert`, `Receiver` | Sends events to Slack, Teams, GitHub commit statuses; receives webhooks |
| image-reflector-controller, image-automation-controller (optional) | `ImageRepository`, `ImagePolicy`, `ImageUpdateAutomation` | Scans registries for new tags and commits them to Git (section 23) |

### 21.1 Install

The `flux` CLI (here 2.10.1, a single binary from the project's GitHub releases) installs and inspects Flux. `flux bootstrap github|gitlab|git ...` is the production way: it commits Flux's own manifests to your repository so that Flux manages itself. In the lab, `flux install` applies the manifests directly; the image automation controllers are added for section 23:

```console
$ flux check --pre
► checking prerequisites
✔ Kubernetes 1.37.0 >=1.35.0-0
✔ prerequisites checks passed
$ flux install --version=v2.10.1 --components-extra=image-reflector-controller,image-automation-controller 2>&1 | tail -4
✔ kustomize-controller: deployment ready
✔ notification-controller: deployment ready
✔ source-controller: deployment ready
✔ install finished
$ kubectl api-resources --api-group=source.toolkit.fluxcd.io -o name; kubectl api-resources --api-group=kustomize.toolkit.fluxcd.io -o name; kubectl api-resources --api-group=helm.toolkit.fluxcd.io -o name
buckets.source.toolkit.fluxcd.io
externalartifacts.source.toolkit.fluxcd.io
gitrepositories.source.toolkit.fluxcd.io
helmcharts.source.toolkit.fluxcd.io
helmrepositories.source.toolkit.fluxcd.io
ocirepositories.source.toolkit.fluxcd.io
kustomizations.kustomize.toolkit.fluxcd.io
helmreleases.helm.toolkit.fluxcd.io
```

Without the CLI, `kubectl apply -f https://github.com/fluxcd/flux2/releases/download/v2.10.1/install.yaml` installs the default controllers too.

### 21.2 A `GitRepository` and a `Kustomization`

Flux gets its own environment in the config repository, `flux/qa`, outside the `envs/` folder that the Argo CD ApplicationSet watches (two GitOps tools must never manage the same objects):

```yaml
# file: gitops/orders-config/flux/qa/kustomization.yaml
namespace: gitops-qa
resources:
  - namespace.yaml
  - ../../base
configMapGenerator:
  - name: orders-config
    behavior: merge
    literals:
      - APP_ENV=qa
      - GREETING=hello from Flux
images:
  - name: localhost:54701/orders-api
    newTag: 1.0.0 # {"$imagepolicy": "flux-system:orders-api:tag"}
```

```yaml
# file: gitops/orders-config/flux/qa/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: gitops-qa
```

The comment after `newTag` is a **marker** for Flux image automation (section 23); it is inert until then.

```console
$ cd gitops/orders-config
$ git add flux && git commit -qm "flux: qa environment" && git push -q origin main 2>&1; git log --oneline | wc -l
3
```

Now the Flux objects. They live in `flux-system` and point to the same in-cluster Git server:

```yaml
# file: gitops/flux/orders-source.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: orders-config
  namespace: flux-system
spec:
  url: http://git-server.git.svc.cluster.local/git/orders-config.git
  ref:
    branch: main
  interval: 1m          # how often to poll Git
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: orders-qa
  namespace: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: orders-config
  path: ./flux/qa
  interval: 5m          # how often to re-apply (and so correct drift)
  prune: true           # delete objects removed from Git
  wait: true            # ready only when all applied objects are healthy
  timeout: 3m
```

```console
$ kubectl apply -f gitops/flux/orders-source.yaml
gitrepository.source.toolkit.fluxcd.io/orders-config created
kustomization.kustomize.toolkit.fluxcd.io/orders-qa created
$ kubectl -n flux-system wait kustomization/orders-qa --for=condition=Ready --timeout=240s
kustomization.kustomize.toolkit.fluxcd.io/orders-qa condition met
$ flux get sources git -n flux-system | cut -c1-80
NAME         	REVISION          	SUSPENDED	READY	MESSAGE
orders-config	main@sha1:<any>	False    	True 	stored artifact for revision 'm
$ flux get kustomizations -n flux-system
NAME     	REVISION          	SUSPENDED	READY	MESSAGE
orders-qa	main@sha1:<any>	False    	True 	Applied revision: main@sha1:<any>
$ kubectl -n gitops-qa exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "qa", "greeting": "hello from Flux", "pod": "<any>"}
```

`flux tree kustomization` shows what a Kustomization manages; `flux events` the recent history:

```console
$ flux tree kustomization orders-qa -n flux-system
Kustomization/flux-system/orders-qa
├── Namespace/gitops-qa
├── ConfigMap/gitops-qa/orders-config-cd4c475bdk
├── Secret/gitops-qa/orders-db-bb2mc4486b
├── Service/gitops-qa/orders-api
├── Deployment/gitops-qa/orders-api
└── Deployment/gitops-qa/shipping
```

### 21.3 Drift, reconcile, suspend

Flux re-applies everything every `interval`. Its server-side apply overwrites fields it manages, so manual changes are reverted at the next reconciliation; `flux reconcile` triggers one now:

```console
$ kubectl -n gitops-qa scale deployment orders-api --replicas=3
deployment.apps/orders-api scaled
$ flux reconcile kustomization orders-qa -n flux-system --with-source 2>&1 | tail -1
✔ applied revision main@sha1:<any>
$ kubectl -n gitops-qa get deploy orders-api -o jsonpath='{.spec.replicas}{"\n"}'
1
```

`flux suspend kustomization orders-qa` pauses reconciliation (for an incident, when you need a manual change to stick for a while); `flux resume` restarts it. To make Flux leave one field or object alone, annotate the object with `kustomize.toolkit.fluxcd.io/reconcile: disabled`, or `kustomize.toolkit.fluxcd.io/ssa: IfNotPresent` (create but never update).

### 21.4 A `HelmRelease` from an OCI registry

Flux installs charts with real Helm releases. The chart comes from an `OCIRepository` (our lab registry, over plain HTTP):

```yaml
# file: gitops/flux/orders-helmrelease.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: orders-chart
  namespace: flux-system
spec:
  url: oci://g07-registry:5000/charts/orders
  ref:
    semver: "0.2.x"     # follow patch releases of 0.2
  insecure: true        # plain HTTP: lab only
  interval: 5m
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: orders
  namespace: flux-system
spec:
  chartRef:
    kind: OCIRepository
    name: orders-chart
  releaseName: orders
  targetNamespace: gitops-flux-helm
  install:
    createNamespace: true
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
      remediateLastFailure: true    # roll back if the last retry fails
  interval: 10m
  values:
    config:
      appEnv: qa
      greeting: installed by the Flux helm-controller
    database:
      password: flux-demo-password
    postgres:
      enabled: false
```

```console
$ kubectl apply -f gitops/flux/orders-helmrelease.yaml
ocirepository.source.toolkit.fluxcd.io/orders-chart created
helmrelease.helm.toolkit.fluxcd.io/orders created
$ kubectl -n flux-system wait helmrelease/orders --for=condition=Released=false --timeout=300s
helmrelease.helm.toolkit.fluxcd.io/orders condition met
$ kubectl -n flux-system get helmrelease orders -o jsonpath='{.status.conditions[?(@.type=="Released")].message}{"\n"}'
Helm install failed for release gitops-flux-helm/orders with chart orders@0.2.0+<any>: values don't meet the specifications of the schema(s) in the following chart(s):
orders:
- at '/config/appEnv': value must be one of 'dev', 'staging', 'prod'
```

The install **failed**, and that is the values schema from section 13 doing its job: `qa` is not one of the environments the chart allows. In a GitOps setup the error appears in the HelmRelease status (and in alerts from the notification-controller) instead of a terminal. Fix the values in Git (here: in the file) and apply again:

```yaml
# file: gitops/flux/orders-helmrelease.yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: orders-chart
  namespace: flux-system
spec:
  url: oci://g07-registry:5000/charts/orders
  ref:
    semver: "0.2.x"
  insecure: true
  interval: 5m
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: orders
  namespace: flux-system
spec:
  chartRef:
    kind: OCIRepository
    name: orders-chart
  releaseName: orders
  targetNamespace: gitops-flux-helm
  install:
    createNamespace: true
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
      remediateLastFailure: true
  interval: 10m
  values:
    config:
      appEnv: staging                       # an allowed value
      greeting: installed by the Flux helm-controller
    database:
      password: flux-demo-password
    postgres:
      enabled: false
```

```console
$ kubectl apply -f gitops/flux/orders-helmrelease.yaml
ocirepository.source.toolkit.fluxcd.io/orders-chart unchanged
helmrelease.helm.toolkit.fluxcd.io/orders configured
$ flux reconcile helmrelease orders -n flux-system 2>&1 | tail -1
✔ applied revision 0.2.0+<any>
$ kubectl -n flux-system wait helmrelease/orders --for=condition=Ready --timeout=300s
helmrelease.helm.toolkit.fluxcd.io/orders condition met
$ kubectl -n gitops-flux-helm rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ helm list -n gitops-flux-helm --all -o json | jq -r '.[] | .name + " " + .chart + " " + .status'
Error: unknown flag: --all
$ kubectl -n gitops-flux-helm exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.0.0", "env": "staging", "greeting": "installed by the Flux helm-controller", "pod": "<any>"}
```

This time there is a Helm release, but `helm list -n gitops-flux-helm` finds nothing: Helm stores a release's Secret in the **storage namespace**, and Flux uses the HelmRelease's own namespace (`flux-system`) for that unless `spec.storageNamespace` says otherwise; the objects themselves went to `targetNamespace`. The chart version carries a suffix: Flux appends the first characters of the OCI digest (`0.2.0+...`), so that the release records exactly which artifact was installed.  the helm-controller uses the Helm SDK, so `post-install` hooks, tests (`spec.test.enable`) and `helm history` all work as with the CLI.

### 21.5 Argo CD or Flux?

| | Argo CD | Flux |
|---|---|---|
| Shape | One application with a UI, API server, SSO, RBAC of its own | A toolkit of controllers; no UI of its own (third-party UIs exist) |
| Unit of deployment | `Application` (source + destination) | `GitRepository`/`OCIRepository` + `Kustomization` / `HelmRelease` |
| Helm | Renders with `helm template`; no Helm release; hooks mapped to sync hooks | Real Helm releases through the SDK |
| Multi-tenancy | AppProjects, Argo CD RBAC, SSO | Kubernetes RBAC: each Kustomization can run as a ServiceAccount (`spec.serviceAccountName`) |
| Multi-cluster | One Argo CD can manage many clusters (hub and spoke) | Usually one Flux per cluster, bootstrapped from Git |
| Drift | Detected live via watches, shown in the UI; self-heal optional | Corrected on every interval; drift detection for Helm releases is opt-in |
| Image automation | Argo CD Image Updater (separate project) | Built-in controllers |
| Progressive delivery | Argo Rollouts | Flagger |
| Typical fans | Teams that want a UI and a central view of many clusters | Platform teams that want everything as Kubernetes objects and Git |

Both are mature and both reconcile Git to the cluster; pick one per cluster. Running both is possible (as in this lab) only if they never manage the same objects.

---

## 22. Progressive delivery with Argo Rollouts

A Deployment's rolling update replaces pods gradually, but it only checks **readiness**: if the new version is ready but returns wrong answers or errors to 30% of users, the rollout completes anyway. **Progressive delivery** exposes a new version to a small share of traffic first, checks real signals (error rate, latency, a smoke test), and continues, pauses or rolls back based on them.

| Strategy | How it works | Cost |
|---|---|---|
| **Canary** | Shift traffic in steps (5% → 25% → 50% → 100%) to the new version, with checks between steps | Needs traffic splitting for exact percentages; otherwise approximated by pod counts |
| **Blue/green** | Run the full new version ("green") next to the old ("blue"), test it through a preview Service, then switch all traffic at once; switch back instantly if needed | Twice the resources during the release |
| **Feature flags** | Deploy the code dark, turn it on per user in the application | Needs a flag system in the code; orthogonal to the above |

**Argo Rollouts** implements canary and blue/green with a `Rollout` resource, a drop-in replacement for Deployment, plus `AnalysisTemplate`s that query Prometheus, Datadog, a web endpoint or a Job. With a traffic router (an Ingress controller, the Gateway API, a service mesh) the weights are exact; without one, as here, Rollouts approximates them with the number of canary pods. **Flagger** (a Flux project) does the same with a different design: it keeps your Deployment and creates the canary objects around it.

### 22.1 Install

```console
$ kubectl create namespace argo-rollouts
namespace/argo-rollouts created
$ kubectl apply -n argo-rollouts --server-side -f https://github.com/argoproj/argo-rollouts/releases/download/v1.10.2/install.yaml | grep -c serverside-applied
15
$ kubectl -n argo-rollouts rollout status deployment/argo-rollouts --timeout=180s
...
deployment "argo-rollouts" successfully rolled out
$ kubectl argo rollouts version | head -1
kubectl-argo-rollouts: v1.10.2+be8a622
```

The `kubectl argo rollouts` command is a kubectl **plugin**: a binary named `kubectl-argo-rollouts` anywhere in the `PATH` (downloaded from the same release page).

### 22.2 A canary Rollout for orders-api

```yaml
# file: rollouts/orders-rollout.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rollouts-demo
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api                 # what clients use: stable + canary pods
  namespace: rollouts-demo
spec:
  selector: {app: orders-api}
  ports: [{port: 80, targetPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api-canary          # only canary pods (Rollouts manages the selector)
  namespace: rollouts-demo
spec:
  selector: {app: orders-api}
  ports: [{port: 80, targetPort: 8080}]
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: orders-smoke
  namespace: rollouts-demo
spec:
  metrics:
    - name: canary-answers
      interval: 5s
      count: 3
      failureLimit: 0
      successCondition: result == "orders-api"
      provider:
        web:
          url: http://orders-api-canary.rollouts-demo.svc/
          jsonPath: "{$.service}"
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: orders-api
  namespace: rollouts-demo
spec:
  replicas: 4
  revisionHistoryLimit: 3
  selector:
    matchLabels: {app: orders-api}
  template:                         # exactly a Deployment's pod template
    metadata:
      labels: {app: orders-api}
    spec:
      containers:
        - name: api
          image: localhost:54701/orders-api:1.0.0
          env:
            - {name: APP_ENV, value: prod}
          ports: [{containerPort: 8080}]
          readinessProbe:
            httpGet: {path: /readyz, port: 8080}
            periodSeconds: 2
  strategy:
    canary:
      canaryService: orders-api-canary
      steps:
        - setWeight: 25             # 1 of 4 pods
        - pause: {}                 # wait for a human: kubectl argo rollouts promote
        - setWeight: 50
        - analysis:                 # automated check; failure aborts the rollout
            templates:
              - templateName: orders-smoke
        - setWeight: 75
        - pause: {duration: 5s}
  progressDeadlineSeconds: 60
  progressDeadlineAbort: true       # abort automatically if a step makes no progress
```

```console
$ kubectl apply -f rollouts/orders-rollout.yaml
namespace/rollouts-demo created
service/orders-api created
service/orders-api-canary created
analysistemplate.argoproj.io/orders-smoke created
rollout.argoproj.io/orders-api created
$ kubectl argo rollouts status orders-api -n rollouts-demo --timeout 120s
...
Healthy
$ kubectl -n rollouts-demo run client --image=busybox:1.37 --restart=Never -- sleep 3600 >/dev/null && kubectl -n rollouts-demo wait pod/client --for=condition=Ready --timeout=60s
pod/client condition met
```

The first version goes straight to 100%: there is no stable version to protect yet. A small script sends 40 requests through the main Service and lists the versions that answered:

```bash
# file: rollouts/sample.sh
# Send 40 requests through the orders-api Service and count the versions that answer.
kubectl -n rollouts-demo exec client -- sh -c \
  'for i in $(seq 40); do wget -qO- http://orders-api/; done' |
  grep -o '"version": "[^"]*"' | sort | uniq -c | awk '{print $3, $4}' | tr -d '"'
```

```console
$ bash rollouts/sample.sh
1.0.0
```

### 22.3 Release 1.1.0 as a canary

`kubectl argo rollouts set image` changes the pod template, as `kubectl set image` does for a Deployment:

```console
$ kubectl argo rollouts set image orders-api -n rollouts-demo api=localhost:54701/orders-api:1.1.0
rollout "orders-api" image updated
$ kubectl -n rollouts-demo wait rollout/orders-api --for=jsonpath='{.status.phase}'=Paused --timeout=120s
rollout.argoproj.io/orders-api condition met
$ kubectl -n rollouts-demo get rollout orders-api -o jsonpath='step {.status.currentStepIndex}, phase {.status.phase}: {.status.message}{"\n"}'
step 1, phase Paused: CanaryPauseStep
$ kubectl -n rollouts-demo get pods -l app=orders-api -o jsonpath='{range .items[*]}{.spec.containers[0].image}{"\n"}{end}' | sort | uniq -c
      3 localhost:54701/orders-api:1.0.0
      1 localhost:54701/orders-api:1.1.0
$ kubectl -n rollouts-demo wait pod -l app=orders-api --for=condition=Ready --timeout=120s > /dev/null && echo all ready
all ready
$ bash rollouts/sample.sh
1.0.0
1.1.0
```

The `wait` matters: the rollout reports `Paused` as soon as the canary pod exists, not when it is Ready. Until it passes its readiness probe it gets no traffic, and a sample taken too early shows only 1.0.0.

One pod of four runs 1.1.0, so about a quarter of the requests reach it; both versions answered. (Without a traffic router the share is only approximate and varies from run to run.) The canary Service selects only the new pod, which is what the analysis checks. Everything looks good; promote:

```console
$ kubectl argo rollouts promote orders-api -n rollouts-demo
rollout 'orders-api' promoted
$ kubectl argo rollouts status orders-api -n rollouts-demo --timeout 180s
...
Healthy
$ kubectl -n rollouts-demo get analysisrun -o custom-columns=STATUS:.status.phase,METRICS:.status.metricResults[*].name --no-headers
Successful   canary-answers
$ bash rollouts/sample.sh
1.1.0
```

The rollout went to 50%, ran the analysis (three successful web checks against the canary Service), went to 75%, waited five seconds, and finished. All traffic is on 1.1.0, which is now the **stable** version.

### 22.4 A bad release is aborted automatically

Version "1.2.0" here is the same image with a broken setting that makes the process exit at start, the most common kind of bad release:

```console
$ kubectl -n rollouts-demo patch rollout orders-api --type json -p '[{"op":"add","path":"/spec/template/spec/containers/0/env/-","value":{"name":"FAIL_ON_START","value":"bad configuration"}}]'
rollout.argoproj.io/orders-api patched
$ kubectl -n rollouts-demo wait rollout/orders-api --for=jsonpath='{.status.phase}'=Degraded --timeout=180s
rollout.argoproj.io/orders-api condition met
$ kubectl -n rollouts-demo get rollout orders-api -o jsonpath='{.status.abort} {.status.message}{"\n"}'
true RolloutAborted: Rollout aborted update to revision 3: ReplicaSet "orders-api-<any>" has timed out progressing.
$ bash rollouts/sample.sh
1.1.0
```

The canary pod never became ready; after `progressDeadlineSeconds` the Rollout **aborted**: it scaled the canary down and kept all traffic on 1.1.0. Users never saw an error, because an unready pod receives no traffic. (`kubectl argo rollouts abort` does the same by hand, at any step.) To recover, fix the template; here, by removing the bad variable:

```console
$ kubectl -n rollouts-demo patch rollout orders-api --type json -p '[{"op":"remove","path":"/spec/template/spec/containers/0/env/1"}]'
rollout.argoproj.io/orders-api patched
$ kubectl argo rollouts status orders-api -n rollouts-demo --timeout 60s
...
Healthy
```

The template is now identical to the stable one, so Rollouts recognizes it and goes straight back to `Healthy` without running the steps again.

### 22.5 Blue/green, briefly

```yaml
# Fragment: a blue/green strategy instead of canary.
strategy:
  blueGreen:
    activeService: orders-api            # production traffic
    previewService: orders-api-preview   # the new version, for tests
    autoPromotionEnabled: false          # wait for "kubectl argo rollouts promote"
    prePromotionAnalysis:
      templates: [{templateName: orders-smoke}]
    scaleDownDelaySeconds: 30            # keep blue for a fast switch back
```

With a traffic router, the canary steps can also do header-based routing (only internal users see the canary), mirror traffic, and use exact weights such as 5%. Analysis against Prometheus (error rate of the canary below 1% for five minutes) is the usual production check; it needs the metrics setup from [guide 08](08-observability-and-troubleshooting.md).

**In GitOps**, the Rollout manifest lives in Git like a Deployment; a commit with a new image starts a canary, and Argo CD shows the Rollout's health (Paused, Degraded) natively. Promotion can stay a manual `promote` or be fully automated by analysis.

---

## 23. Image automation and promotion between environments

Two questions remain once GitOps runs: **who writes the new image reference into Git** after CI pushes an image, and **how does a version move from dev to staging to prod**?

### 23.1 Flux image automation: the registry writes to Git

Flux's optional image controllers close the loop without CI touching the config repository:

1. `ImageRepository`: scan a registry repository for tags, every `interval`.
2. `ImagePolicy`: pick the "latest" tag by a rule (SemVer range, alphabetical, numerical, with optional regex filtering).
3. `ImageUpdateAutomation`: check out the Git repository, rewrite every field marked with `# {"$imagepolicy": "NAMESPACE:POLICY"}` (or `:tag` / `:name` for just one part), commit and push.

The `flux/qa` overlay already has the marker on its `newTag` line (section 21.2). The controllers run in pods, so they reach the registry by its Docker network name:

```yaml
# file: gitops/flux/image-automation.yaml
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImageRepository
metadata:
  name: orders-api
  namespace: flux-system
spec:
  image: g07-registry:5000/orders-api
  interval: 1m
  insecure: true                # plain HTTP: lab only
---
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImagePolicy
metadata:
  name: orders-api
  namespace: flux-system
spec:
  imageRepositoryRef:
    name: orders-api
  policy:
    semver:
      range: ">=1.0.0 <2.0.0"   # newest 1.x release; pre-releases are excluded
---
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImageUpdateAutomation
metadata:
  name: orders-qa
  namespace: flux-system
spec:
  interval: 1m
  sourceRef:
    kind: GitRepository
    name: orders-config
  git:
    checkout:
      ref:
        branch: main
    commit:
      author:
        name: flux-image-bot
        email: flux@example.com
      messageTemplate: |
        qa: automated image update

        {{ range .Changed.Changes }}{{ print .OldValue }} -> {{ println .NewValue }}{{ end }}
    push:
      branch: main
  update:
    path: ./flux/qa
    strategy: Setters
```

```console
$ kubectl apply -f gitops/flux/image-automation.yaml
imagerepository.image.toolkit.fluxcd.io/orders-api created
imagepolicy.image.toolkit.fluxcd.io/orders-api created
imageupdateautomation.image.toolkit.fluxcd.io/orders-qa created
$ kubectl -n flux-system wait imagepolicy/orders-api --for=condition=Ready --timeout=180s
imagepolicy.image.toolkit.fluxcd.io/orders-api condition met
$ kubectl -n flux-system get imagerepository orders-api -o jsonpath='{.status.lastScanResult.tagCount} tags scanned{"\n"}'
2 tags scanned
$ kubectl -n flux-system get imagepolicy orders-api -o jsonpath='{.status.latestRef.tag}{"\n"}'
1.1.0
```

The registry holds `1.0.0` and `1.1.0`; the policy picked `1.1.0`, and within a minute the automation commits it to Git. Wait for its first push, then fetch the repository and look:

```console
$ kubectl -n flux-system wait imageupdateautomation/orders-qa --for=jsonpath='{.status.lastPushCommit}' --timeout=180s
imageupdateautomation.image.toolkit.fluxcd.io/orders-qa condition met
$ cd gitops/orders-config
$ git pull -q origin main 2>&1; git log -1 --format='%an: %s'
flux-image-bot: qa: automated image update
$ grep newTag flux/qa/kustomization.yaml
    newTag: 1.1.0 # {"$imagepolicy": "flux-system:orders-api:tag"}
```

CI now releases 1.2.0. Nobody edits Git by hand:

```console
$ docker build -q --build-arg VERSION=1.2.0 -t localhost:54701/orders-api:1.2.0 app >/dev/null && docker push -q localhost:54701/orders-api:1.2.0
localhost:54701/orders-api:1.2.0
$ flux reconcile image repository orders-api -n flux-system 2>&1 | tail -1
✔ scan fetched 3 tags
$ kubectl -n flux-system wait imagepolicy/orders-api --for=jsonpath='{.status.latestRef.tag}'=1.2.0 --timeout=120s
imagepolicy.image.toolkit.fluxcd.io/orders-api condition met
$ flux reconcile image update orders-qa -n flux-system 2>&1 | tail -1
✔ <any>
$ flux reconcile kustomization orders-qa -n flux-system --with-source 2>&1 | tail -1
✔ applied revision main@sha1:<any>
$ kubectl -n gitops-qa rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n gitops-qa exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/
{"service": "orders-api", "version": "1.2.0", "env": "qa", "greeting": "hello from Flux", "pod": "<any>"}
```

(The `flux reconcile` commands only skip the waiting; on their own, the controllers would have done the same within their intervals.) The Git history now records every automatic deployment:

```console
$ cd gitops/orders-config
$ git pull -q origin main 2>&1; git log --format='%an: %s' -3
flux-image-bot: qa: automated image update
flux-image-bot: qa: automated image update
Guide: flux: qa environment
```

The Argo CD ecosystem has the same feature as a separate project, **Argo CD Image Updater**, which can either write back to Git or override the image in the Application directly.

### 23.2 Promotion between environments

Automation like the above is right for dev and QA. For staging and prod most teams want **promotion**: the exact artifact that passed the previous environment moves to the next one, by a reviewed change. In a folder-per-environment repository, promotion is a commit that copies the image reference from one folder to the next.

A promotion script for the config repository. It reads what dev runs (from the rendered output, so it works whatever the overlay looks like) and writes it into the target environment:

```bash
# file: gitops/promote.sh
# Usage: bash promote.sh FROM TO   (run inside the config repository)
set -euo pipefail
from=$1 to=$2
image=$(kustomize build "envs/$from" | grep -m1 'image: localhost:54701/orders-api' | awk '{print $2}')
echo "promoting $image from $from to $to"
(cd "envs/$to" && kustomize edit set image "$image")
git add "envs/$to" && git commit -qm "promote orders-api to $to: ${image##*:}"
git push -q origin main 2>&1
```

First CI puts 1.1.0 into dev (the job from section 17.2 would do this):

```console
$ cd gitops/orders-config
$ cd envs/dev
$ kustomize edit set image localhost:54701/orders-api:1.1.0
$ cd ../..
$ git commit -qam "dev: orders-api 1.1.0" && git push -q origin main 2>&1
$ kubectl -n argocd annotate application orders-dev argocd.argoproj.io/refresh=normal --overwrite >/dev/null
$ kubectl -n argocd wait application/orders-dev --for=jsonpath='{.status.operationState.syncResult.revision}'=$(git rev-parse HEAD) --timeout=180s
application.argoproj.io/orders-dev condition met
$ kubectl -n gitops-dev rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ for env in dev staging; do printf "$env: "; kubectl -n gitops-$env exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/ | grep -o '"version": "[^"]*"'; done
dev: "version": "1.1.0"
staging: "version": "1.0.0"
```

Dev is tested (here: trusted); promote to staging:

```console
$ cd gitops/orders-config
$ bash ../promote.sh dev staging
promoting localhost:54701/orders-api:1.1.0 from dev to staging
$ kubectl -n argocd annotate application orders-staging argocd.argoproj.io/refresh=normal --overwrite >/dev/null
$ kubectl -n argocd wait application/orders-staging --for=jsonpath='{.status.operationState.syncResult.revision}'=$(git rev-parse HEAD) --timeout=180s
application.argoproj.io/orders-staging condition met
$ kubectl -n gitops-staging rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ for env in dev staging; do printf "$env: "; kubectl -n gitops-$env exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/ | grep -o '"version": "[^"]*"'; done
dev: "version": "1.1.0"
staging: "version": "1.1.0"
$ git log --format='%s' -2
promote orders-api to staging: 1.1.0
dev: orders-api 1.1.0
```

In a real team the script opens a **pull request** instead of pushing to `main`, and the merge is the approval. Good promotion practice:

- Promote **digests**, not tags (section 17): a tag can be re-pushed between dev and prod.
- Promote only what passed: gate the promotion on the previous environment's health (Argo CD's `Healthy`, a successful canary, smoke tests).
- Keep environments **structurally identical**; overlays differ only in sizing and endpoints, so that what you tested is what you ship.
- **Kargo** (from Akuity, the company behind Argo CD) is a dedicated promotion tool: it models stages (dev, staging, prod), tracks which "freight" (image + chart + config versions) has been verified where, and performs the Git updates for you.

---

## 24. Secrets in GitOps

Git must not contain plaintext secrets: the repository is copied to every laptop and CI runner, and its history keeps every secret forever. Yet GitOps wants *everything* in Git. The answers, all covered in [guide 04](04-configuration-and-storage.md):

| Approach | What is in Git | Who decrypts |
|---|---|---|
| **Sealed Secrets** (Bitnami) | A `SealedSecret`, encrypted with the controller's public key | The in-cluster controller, which creates the Secret |
| **SOPS** (with age, PGP or a cloud KMS) | The Secret with *values* encrypted; keys stay readable for diffs | Flux's kustomize-controller natively (`spec.decryption`); Argo CD via a plugin (e.g. KSOPS) |
| **External Secrets Operator** | An `ExternalSecret`: a *reference* to a secret in Vault, AWS/GCP/Azure secret managers, ... | The operator fetches the value and creates the Secret |
| **Secrets Store CSI driver** | A `SecretProviderClass`; the secret is mounted as a file, optionally synced to a Secret | The CSI driver at pod start |

What this guide did with secrets, and what to do instead:

- `secretGenerator` with literals (sections 3 and 19) puts plaintext next to the manifests: fine for a lab, never for real credentials. In production, generate from a file that is **not committed** (the `db.env` in the prod overlay of section 4) only in a push pipeline, or replace it with one of the tools above.
- Helm values with passwords end up in the release Secret and in Argo CD's rendered manifests; use `existingSecret`-style values that point to a Secret created by External Secrets or Sealed Secrets.
- Image pull credentials, Git credentials for Argo CD (repository Secrets) and Flux (`secretRef` on `GitRepository`) are secrets too; bootstrap them once, out of band, or from a secret manager.

Secrets encryption at rest in etcd and RBAC for Secrets are in [guide 06](06-security.md).

---

## 25. Legacy you will still see

| Legacy | Status | Use instead |
|---|---|---|
| Helm 2 with **Tiller** (a server-side component with cluster-admin rights), `helm init`, `requirements.yaml`, chart `apiVersion: v1` | Removed in Helm 3 (2019) | Helm 4; `dependencies` in `Chart.yaml` (`apiVersion: v2`) |
| `helm install --atomic`, `helm upgrade --force` | Deprecated in Helm 4 | `--rollback-on-failure`, `--force-replace` |
| `--post-renderer ./script.sh` | Removed in Helm 4 | A `postrenderer/v1` plugin (section 16.3) |
| `helm version --client`, `helm repo add --no-update`, `helm status --show-resources` | Removed in Helm 4 | Plain `helm version`; `helm repo add`; `kubectl get` |
| Helm 3 style plugins (`plugin.yaml` without `apiVersion`) | Deprecated, removed in Helm 5 | `apiVersion: v1` plugins with `type` and `runtime` |
| `helm repo add stable https://charts.helm.sh/stable` | The `stable` and `incubator` repositories were archived in 2020 | Publisher repositories and OCI registries; Artifact Hub to find them |
| `HELM_EXPERIMENTAL_OCI=1` | OCI support is GA since Helm 3.8 | Nothing to set |
| Kustomize `commonLabels` | Deprecated (it also changed selectors) | `labels` with `includeSelectors` |
| `patchesStrategicMerge`, `patchesJson6902` | Deprecated | `patches` (with `path` or `patch`, and optional `target`) |
| `bases:` | Deprecated | `resources:` |
| `vars:` | Deprecated | `replacements:` |
| `imageTags:` | Removed | `images:` |
| `kubectl apply --prune -l ...` without ApplySets | Alpha, error-prone | ApplySets, or GitOps / Helm pruning |
| Argo CD 2.x defaults (e.g. tracking by the `app.kubernetes.io/instance` label, `argocd-cm` settings that moved) | Argo CD 3.0 (2025) switched the default resource tracking to an annotation and changed several defaults | Read the 2.x → 3.x upgrade notes before upgrading old installations |
| Flux v1 (`fluxctl`, Flux "classic"), Helm Operator | Archived in 2022 | Flux v2 (the toolkit) and `HelmRelease` v2 |
| Flux `v1beta*` APIs (`HelmRelease v2beta1`, `GitRepository v1beta2`, `ImagePolicy v1beta2`) | Removed in recent Flux 2 releases | `source.toolkit.fluxcd.io/v1`, `helm.toolkit.fluxcd.io/v2`, `image.toolkit.fluxcd.io/v1`; `flux migrate` rewrites stored objects |
| Spinnaker, Jenkins X, Weave GitOps (the company closed in 2024; the project continues in the community) | Still found in older setups | Argo CD or Flux, with a CI of your choice |

`kustomize edit fix` converts most deprecated Kustomize fields automatically:

```yaml
# file: legacy/kustomization.yaml
bases:
  - ../orders/base
commonLabels:
  team: orders
patchesStrategicMerge:
  - replicas.yaml
```

```yaml
# file: legacy/replicas.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 2
```

```console
$ cd legacy
$ kustomize edit fix 2>&1 | grep -v '^$'
# Warning: 'bases' is deprecated. Please use 'resources' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
# Warning: 'commonLabels' is deprecated. Please use 'labels' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
# Warning: 'patchesStrategicMerge' is deprecated. Please use 'patches' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
Fixed fields:
  patchesJson6902 -> patches
  patchesStrategicMerge -> patches
  commonLabels -> labels
To convert vars -> replacements, run the command `kustomize edit fix --vars`
WARNING: Converting vars to replacements will potentially overwrite many resource files
and the resulting files may not produce the same output when `kustomize build` is run.
We recommend doing this in a clean git repository where the change is easy to undo.
$ cat kustomization.yaml
# file: legacy/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../orders/base
labels:
- includeSelectors: true
  pairs:
    team: orders
patches:
- path: replicas.yaml
```

Notice that `fix` kept the semantics of `commonLabels` (selectors included, via `includeSelectors: true`). Changing that would change the selectors of running Deployments, so the tool will not do it for you; drop it deliberately in a planned migration.

---

## 26. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Copying YAML per environment | Environments drift; a fix reaches only one of them | One base plus overlays (Kustomize) or one chart plus values files (Helm) |
| Adding a label to `commonLabels` (or to a chart's selector labels) after the first deploy | `kubectl apply` fails: `field is immutable` on `spec.selector` | Keep selectors stable; use `labels` without `includeSelectors`; changing a selector means a new Deployment |
| ConfigMap changed but pods still use the old values | No rollout happens | Kustomize hash suffixes; in Helm a `checksum/config` annotation; or `kubectl rollout restart` |
| `disableNameSuffixHash` everywhere | Same as above, plus rollbacks pick up the *new* config | Keep hashes on unless something external needs a fixed name |
| JSON 6902 patch by list index | After a base change the patch edits the wrong container | Use strategic merge patches for lists with merge keys; add a `test` op as a guard |
| Strategic merge patch on a custom resource list | The whole list is replaced instead of merged | JSON 6902 patch, or teach Kustomize the schema (`openapi`, `crds`) |
| `kubectl apply -k` assumed to be the same as `kustomize build` | A newer feature or fix is missing | Check `kubectl version --client`; use the standalone binary in CI |
| `helm upgrade` without the install-time values | Replicas, settings silently reset to chart defaults | Keep values in files and pass them every time; or `--reset-then-reuse-values`; avoid `--reuse-values` |
| Numbers in values files | Big IDs print as `1.234e+12`; tags like `1.10` become `1.1` | Quote them; `--set-string` for tags; a `values.schema.json` with `"type": "string"` |
| Commas in `--set` values | `key "x" has no value` | Escape as `\,` or use `--set-literal` / a values file |
| `helm lint` passes but the install fails | API server rejects the YAML (e.g. `key: value` inside a plain scalar became a map) | Validate rendered output: `helm template \| kubeconform`, `--dry-run=server` |
| Helm 4 upgrade fails with "conflict with kubectl" | Someone changed a field by hand (SSA conflict) | Put the value in the chart values, or take it back with `--force-conflicts` |
| `pre-upgrade` hook needs a resource the same upgrade creates | Hook times out, upgrade fails | Split the change into two releases, or use `post-*` hooks |
| Hooks and `lookup` in charts deployed by Argo CD or Kustomize `helmCharts` | Hooks run at the wrong time; random values change on every sync | Explicit values or `existingSecret`; GitOps-aware charts; Flux `HelmRelease` for hook-heavy charts |
| `--wait` forgotten in CI | Pipeline green, rollout broken | `--wait` / `--rollback-on-failure` with `--timeout`; `kubectl rollout status` |
| Mutable tags (`latest`, re-pushed `1.0.0`) | "Same version" behaves differently between environments; rollback does not roll back | Immutable tags, deploy by digest, registry tag immutability |
| Two GitOps tools (or GitOps plus a pipeline) manage the same object | Objects flap between two states | One owner per object; separate folders/namespaces |
| `selfHeal` fights an HPA or a mutating webhook | Application permanently `OutOfSync`, replicas jump | `ignoreDifferences` + `RespectIgnoreDifferences=true`; leave `replicas` out of Git when autoscaling |
| Deleting an Argo CD Application expecting its objects to go away | Everything keeps running | Add the `resources-finalizer.argocd.argoproj.io` finalizer (or delete with cascade from the CLI/UI) |
| Sync triggered by writing `operation` without `syncOptions` | `namespaces "..." not found` although `CreateNamespace=true` is set | Include the sync options in the operation, or use the CLI/UI |
| Waiting on `.status.sync.revision` after a commit | Check passes before the new version is applied | Wait on `.status.operationState.syncResult.revision` and the rollout |
| `helm list` shows nothing for a Flux HelmRelease | The release is stored in the HelmRelease's namespace | `helm list -n flux-system` or set `spec.storageNamespace` |
| Plaintext secrets in Git (`secretGenerator` literals, values files) | Secrets in every clone, forever | Sealed Secrets, SOPS, External Secrets ([guide 04](04-configuration-and-storage.md)) |
| Canary without a traffic router expected to send exactly 5% | Share follows pod counts (1 of 4 = 25%) | Use a traffic router (Gateway API, Ingress, mesh) with Argo Rollouts or Flagger |

---

## 27. Cheat sheet

```bash
# ---------- Kustomize ----------
kustomize build DIR                    # render (also: kubectl kustomize DIR)
kubectl apply -k DIR                   # render + apply with kubectl's embedded Kustomize
kubectl diff -k DIR                    # what would change (exit 1 = changes)
kustomize build DIR | kubeconform -strict -summary -kubernetes-version 1.37.0
kustomize build --enable-helm DIR      # needed for helmCharts
kustomize create --resources ../base --namespace NS
kustomize edit set image NAME=NEWNAME:TAG@sha256:DIGEST
kustomize edit set replicas DEPLOY=3
kustomize edit add label k:v --without-selector
kustomize edit add configmap NAME --from-literal=K=V
kustomize edit fix                     # migrate deprecated fields
KUBECTL_APPLYSET=true kubectl apply -k DIR --prune --applyset=NAME -n NS

# kustomization.yaml fields: resources, namespace, namePrefix/nameSuffix, labels, commonAnnotations,
# images, replicas, patches (path|patch, target), configMapGenerator/secretGenerator (+behavior),
# generatorOptions, replacements, components, helmCharts, sortOptions, buildMetadata

# ---------- Helm: using charts ----------
helm repo add NAME URL && helm repo update && helm search repo KEYWORD --versions
helm show chart|values|readme oci://REG/PATH/CHART --version X
helm upgrade --install REL CHART --version X -n NS --create-namespace -f values.yaml \
     --set-string image.tag=SHA --wait --timeout 5m --rollback-on-failure
helm list -n NS ; helm status REL -n NS ; helm history REL -n NS
helm get values|manifest|hooks|notes|all REL -n NS [--all]
helm rollback REL REVISION -n NS --wait
helm uninstall REL -n NS [--keep-history] [--wait]
helm upgrade ... --reset-then-reuse-values  # not --reuse-values
helm upgrade ... --force-conflicts         # take fields back from other SSA managers
helm template REL CHART [-f v.yaml] [--show-only templates/x.yaml] [--kube-version 1.37.0]
helm lint CHART --strict ; helm test REL -n NS --logs
helm diff upgrade REL CHART -f values.yaml   # plugin: databus23/helm-diff

# ---------- Helm: writing and publishing charts ----------
helm create NAME
helm dependency update|build|list CHART
helm package CHART -d dist [--version V --app-version A] [--sign --key NAME --keyring secring.gpg]
helm verify dist/CHART-V.tgz --keyring pubring.gpg
helm registry login HOST
helm push dist/CHART-V.tgz oci://HOST/PATH [--plain-http]
helm install REL oci://HOST/PATH/CHART@sha256:DIGEST
helm plugin install URL|DIR ; helm plugin list
helm install ... --post-renderer PLUGIN --post-renderer-args ARG

# Template essentials: include "x" . | nindent 4 ; toYaml ; default ; required "msg" .Values.x ;
# quote ; with/range (use $ for root) ; lookup ; tpl ; sha256sum ; {{- -}} whitespace control

# ---------- Argo CD ----------
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/vX.Y.Z/manifests/install.yaml
kubectl -n argocd get applications                    # SYNC STATUS / HEALTH STATUS
kubectl -n argocd annotate application APP argocd.argoproj.io/refresh=normal --overwrite
argocd app list|get|diff|sync|history|rollback APP    # (--core to use kubeconfig directly)
# Application: spec.source{repoURL,targetRevision,path | chart,helm.valuesObject}, spec.destination,
#              syncPolicy.automated{prune,selfHeal}, syncOptions[CreateNamespace=true,ServerSideApply=true]
# Annotations: argocd.argoproj.io/sync-wave, argocd.argoproj.io/hook: PreSync|PostSync|SyncFail

# ---------- Flux ----------
flux check --pre ; flux install [--components-extra=image-reflector-controller,image-automation-controller]
flux bootstrap git|github|gitlab ...                  # production install, Flux manages itself from Git
flux get sources git|oci|helm ; flux get kustomizations ; flux get helmreleases ; flux get images all
flux reconcile kustomization NAME --with-source ; flux reconcile helmrelease NAME
flux suspend|resume kustomization NAME ; flux tree kustomization NAME ; flux events
# Image automation marker: newTag: 1.0.0 # {"$imagepolicy": "flux-system:POLICY:tag"}

# ---------- Argo Rollouts ----------
kubectl argo rollouts get rollout NAME [--watch]
kubectl argo rollouts set image NAME CONTAINER=IMAGE
kubectl argo rollouts promote NAME [--full] ; kubectl argo rollouts abort NAME ; kubectl argo rollouts retry rollout NAME
kubectl argo rollouts status NAME --timeout 5m ; kubectl argo rollouts undo NAME
```

---

## 28. Cleaning up

```console
$ kind delete cluster --name g07
Deleting cluster "g07" ...
Deleted nodes: <any>
$ docker rm -f g07-registry >/dev/null && docker volume rm g07-trivy-cache >/dev/null && echo removed
removed
```

---

## 29. Official references

- Kustomize: https://kubectl.docs.kubernetes.io/references/kustomize/ (reference) and https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/ ; releases: https://github.com/kubernetes-sigs/kustomize/releases
- Strategic merge patch: https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/ ; JSON Patch RFC 6902: https://www.rfc-editor.org/rfc/rfc6902
- ApplySets and pruning: https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/#alternative-kubectl-apply-f-directory-prune
- kubeconform: https://github.com/yannh/kubeconform
- Helm documentation: https://helm.sh/docs/ ; Helm 4 overview: https://helm.sh/docs/overview/ ; changelog: https://helm.sh/docs/changelog ; release announcement: https://helm.sh/blog/helm-4-released/ ; Helm 3 end of life: https://helm.sh/blog/helm-v3-end-of-life/
- Helm releases (4.3.3 security release): https://github.com/helm/helm/releases
- Charts and templates: https://helm.sh/docs/topics/charts/ , https://helm.sh/docs/chart_template_guide/ , best practices: https://helm.sh/docs/chart_best_practices/
- Hooks: https://helm.sh/docs/topics/charts_hooks/ ; tests: https://helm.sh/docs/topics/chart_tests/ ; library charts: https://helm.sh/docs/topics/library_charts/
- OCI registries: https://helm.sh/docs/topics/registries/ ; provenance: https://helm.sh/docs/topics/provenance/
- Helm 4 plugins: https://helm.sh/docs/plugins/ and migration: https://helm.sh/docs/plugins/migrate ; HIP-0026: https://github.com/helm/community/blob/main/hips/hip-0026.md
- helm-diff: https://github.com/databus23/helm-diff
- Sprig functions: https://masterminds.github.io/sprig/
- OpenGitOps principles: https://opengitops.dev/
- Argo CD: https://argo-cd.readthedocs.io/ ; declarative setup: https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/ ; sync options: https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/ ; sync waves: https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/ ; ApplicationSets: https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/ ; 2.x to 3.x upgrade: https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/
- Flux: https://fluxcd.io/flux/ ; components: https://fluxcd.io/flux/components/ ; image automation: https://fluxcd.io/flux/guides/image-update/ ; HelmRelease: https://fluxcd.io/flux/components/helm/helmreleases/
- Argo Rollouts: https://argoproj.github.io/argo-rollouts/ ; analysis: https://argoproj.github.io/argo-rollouts/features/analysis/
- Flagger: https://docs.flagger.app/
- Kargo: https://docs.kargo.io/
- Trivy: https://trivy.dev/
- kind local registry: https://kind.sigs.k8s.io/docs/user/local-registry/
- CNCF Distribution (registry): https://distribution.github.io/distribution/
- git-http-backend: https://git-scm.com/docs/git-http-backend
