# Observability and troubleshooting

Something is wrong: a pod restarts every minute, a deployment never becomes ready, a Service answers "connection refused", a node disappears. This guide is about **finding out what is wrong**, quickly and methodically. It covers the signals Kubernetes gives you (events, logs, status and conditions), the tools to look inside running workloads (`kubectl exec`, `port-forward`, `cp`, and `kubectl debug` with ephemeral containers), resource metrics (metrics-server and `kubectl top`), a monitoring stack (Prometheus, Alertmanager and Grafana via the kube-prometheus-stack chart), centralized logs (Fluent Bit and Loki), traces (OpenTelemetry), and finally a **troubleshooting playbook**: every common failure reproduced on a real cluster, with its symptoms, the commands that diagnose it, the real output and the fix.

The objects that fail here are explained in their own guides: Pods, probes and Deployments in [guide 02](02-workloads.md); Services, DNS and NetworkPolicies in [guide 03](03-networking.md); ConfigMaps, Secrets and volumes in [guide 04](04-configuration-and-storage.md); requests, limits, taints and scheduling in [guide 05](05-scheduling-resources-autoscaling.md); RBAC in [guide 06](06-security.md). Installing the monitoring stack with Helm is explained in [guide 07](07-packaging-and-delivery.md).

> **Every example was run.** Every file with a `# file:` header was written to disk and applied to a real kind cluster, and every `console` block shows the real command and its real output. In outputs, `<any>` marks text that changes from run to run (ages, random name suffixes, IP addresses, timestamps, counters), and a line `...` stands for lines left out. A few things cannot run in this lab (a cloud provider's logging service, interactive terminals such as `k9s`); they are labeled **not run**.

Versions used (December 2026): Kubernetes 1.37.0 (kind 0.33 node image), `kubectl` 1.37.3, Helm 4.3.2, metrics-server 0.9.1, kube-prometheus-stack chart 94.6.0 (Prometheus Operator 0.95), Loki 3.7, Fluent Bit 5.2 (chart 0.59.0), OpenTelemetry Collector 0.166.0, stern 1.35.0, k9s 0.51.

## Table of Contents

1. [Signals, and where to look first](#1-signals-and-where-to-look-first)
2. [The lab cluster and the orders-api image](#2-the-lab-cluster-and-the-orders-api-image)
3. [Status, conditions and `kubectl describe`](#3-status-conditions-and-kubectl-describe)
4. [Events](#4-events)
5. [Logs](#5-logs)
6. [Centralized logging: Fluent Bit and Loki](#6-centralized-logging-fluent-bit-and-loki)
7. [`kubectl exec`, `port-forward` and `cp`](#7-kubectl-exec-port-forward-and-cp)
8. [`kubectl debug`: ephemeral containers, copies and nodes](#8-kubectl-debug-ephemeral-containers-copies-and-nodes)
9. [metrics-server and `kubectl top`](#9-metrics-server-and-kubectl-top)
10. [Prometheus, Alertmanager and Grafana](#10-prometheus-alertmanager-and-grafana)
11. [OpenTelemetry: traces and the Collector](#11-opentelemetry-traces-and-the-collector)
12. [Health checks and the control plane as signals](#12-health-checks-and-the-control-plane-as-signals)
13. [A troubleshooting method](#13-a-troubleshooting-method)
14. [The troubleshooting playbook](#14-the-troubleshooting-playbook)
15. [Tools: stern, k9s, kubectx and kubens](#15-tools-stern-k9s-kubectx-and-kubens)
16. [Legacy you will still see](#16-legacy-you-will-still-see)
17. [Common pitfalls](#17-common-pitfalls)
18. [Cheat sheet](#18-cheat-sheet)
19. [Cleaning up](#19-cleaning-up)
20. [Official references](#20-official-references)

---

## 1. Signals, and where to look first

When something fails in Kubernetes, the information is spread over a few places. Knowing which one to read first saves most of the time:

| Signal | What it tells you | Command | Lifetime |
|---|---|---|---|
| **Status and conditions** | The current state of an object as its controller sees it: pod phase, container state (`Waiting` with a *reason*, `Running`, `Terminated` with an *exit code*), `Ready`, Deployment `Available`/`Progressing` | `kubectl get`, `kubectl get -o yaml`, `kubectl describe` | As long as the object |
| **Events** | What happened *to* an object: scheduled, pulled, started, killed, probe failed, failed to mount | `kubectl events`, bottom of `kubectl describe` | About **1 hour** by default |
| **Container logs** | What the application printed on stdout/stderr | `kubectl logs` | Until the pod is deleted (plus `--previous` for the last crash) |
| **Metrics** | Numbers over time: CPU, memory, requests per second, errors, latency | `kubectl top`, Prometheus | Minutes (metrics-server) to weeks (Prometheus) |
| **Traces** | The path of one request across services, with timings | OpenTelemetry + a tracing backend | Configurable |
| **Node and control plane** | kubelet, container runtime, API server, scheduler logs | `kubectl debug node/...`, `journalctl`, control-plane pod logs | Node-local |

A good first minute on any problem:

```text
kubectl get pods -o wide                  # which pods, which node, what STATUS, how many RESTARTS
kubectl describe pod POD                  # container state + reason, last state + exit code, events
kubectl events --for pod/POD              # events only, in time order
kubectl logs POD [--previous]             # what the app said (before it died)
```

The rest of the guide goes through each signal in depth, then through each common failure.

---

## 2. The lab cluster and the orders-api image

This guide uses a kind cluster named `g08` with one control plane and two workers (the second worker is stopped on purpose in section [14.14](#1414-node-notready)):

```yaml
# file: kind-g08.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```console
$ kind create cluster --name g08 --config kind-g08.yaml --wait 180s 2>&1 | grep -E 'Creating|Ready after|Set kubectl'
Creating cluster "g08" ...
 • Ready after <any>
Set kubectl context to "kind-g08"
$ kubectl config use-context kind-g08
Switched to context "kind-g08".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,VERSION:.status.nodeInfo.kubeletVersion
NAME                STATUS   VERSION
g08-control-plane   Ready    v1.37.0
g08-worker          Ready    v1.37.0
g08-worker2         Ready    v1.37.0
```

The **orders-api** of this series is a small Python web service (standard library only). It logs one JSON line per request, exposes Prometheus metrics on `/metrics`, has `/healthz` and `/readyz` probes, and can be made to misbehave with environment variables (`FAIL_ON_START`, `ERROR_RATE`), which is exactly what a troubleshooting guide needs.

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
ARG VERSION=1.0.0
ENV VERSION=$VERSION PYTHONUNBUFFERED=1
WORKDIR /app
COPY main.py .
USER 10001
EXPOSE 8080
CMD ["python", "/app/main.py"]
```

A second image runs the same program on a **distroless** base: no shell, no package manager, no `ls`, only Python and the app. Distroless images are smaller and have far fewer vulnerabilities, but you cannot `kubectl exec` a shell into them; section [8](#8-kubectl-debug-ephemeral-containers-copies-and-nodes) shows how to debug them anyway.

```dockerfile
# file: app/Dockerfile.distroless
FROM gcr.io/distroless/python3-debian13:nonroot
ARG VERSION=1.0.0
ENV VERSION=$VERSION PYTHONUNBUFFERED=1
WORKDIR /app
COPY main.py .
EXPOSE 8080
CMD ["/app/main.py"]
```

Build both and copy them into the kind nodes. (`kind load docker-image` avoids a registry; pods must then use `imagePullPolicy: IfNotPresent`, which is the default for a tag that is not `latest`. [Guide 07](07-packaging-and-delivery.md) uses a real registry instead.)

```console
$ docker build -q -t orders-api:guide app >/dev/null && docker build -q -f app/Dockerfile.distroless -t orders-api-distroless:guide app >/dev/null && echo built
built
$ kind load docker-image orders-api:guide orders-api-distroless:guide --name g08 2>&1 | grep -c 'Image:'
6
```

The baseline deployment, used by most sections:

```yaml
# file: base/orders.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: shop
  labels: {app: orders-api}
spec:
  replicas: 2
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      containers:
        - name: api
          image: orders-api:guide
          env:
            - {name: APP_ENV, value: dev}
          ports:
            - {name: http, containerPort: 8080}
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
  namespace: shop
  labels: {app: orders-api}
spec:
  selector: {app: orders-api}
  ports:
    - {name: http, port: 80, targetPort: http}
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: shop
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "infinity"]
```

```console
$ kubectl apply -f base/orders.yaml
namespace/shop created
deployment.apps/orders-api created
service/orders-api created
pod/client created
$ kubectl -n shop rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n shop wait pod/client --for=condition=Ready --timeout=120s
pod/client condition met
$ kubectl -n shop exec client -- wget -qO- http://orders-api/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello", "pod": "<any>"}
```

---

## 3. Status, conditions and `kubectl describe`

Every object has a `status` written by its controller. For pods it is the most informative signal there is, and most of it is summarized in the `STATUS` column of `kubectl get pods`, which is **not** the pod phase: it shows the most interesting container state reason (`CrashLoopBackOff`, `ImagePullBackOff`, `OOMKilled`, `Init:0/1`, `Terminating`...).

```console
$ kubectl -n shop get pods -o wide
NAME                          READY   STATUS    RESTARTS   AGE   IP           NODE          NOMINATED NODE   READINESS GATES
client                        1/1     Running   0          <any>
orders-api-<any>   1/1     Running   0          <any>
orders-api-<any>   1/1     Running   0          <any>
```

The pieces of pod status, and how to read them directly:

| Field | Values | Meaning |
|---|---|---|
| `status.phase` | `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown` | Coarse lifecycle. `Pending` = not scheduled yet *or* containers not started yet |
| `status.conditions` | `PodScheduled`, `PodReadyToStartContainers`, `Initialized`, `ContainersReady`, `Ready` | Each `True`/`False` with a `reason` and `message` |
| `status.containerStatuses[].state` | `waiting` (with `reason`), `running` (with `startedAt`), `terminated` (with `exitCode`, `reason`, `signal`) | What the container is doing now |
| `status.containerStatuses[].lastState` | Same shapes | How the previous instance ended: the key to crash loops |
| `restartCount`, `ready`, `started` | | Restarts so far; readiness; startup probe passed |

```console
$ POD=$(kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].metadata.name}'); kubectl -n shop get pod $POD -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
PodReadyToStartContainers=True
Initialized=True
Ready=True
ContainersReady=True
PodScheduled=True
```

`kubectl describe` puts status, configuration and events on one screen. It is the single most useful troubleshooting command; read it from the bottom (events) up:

```console
$ POD=$(kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].metadata.name}'); kubectl -n shop describe pod $POD | sed -n '/^Containers:/,/^Volumes:/p'
Containers:
  api:
    Container ID:   containerd://<any>
    Image:          orders-api:guide
    Image ID:       docker.io/library/import-<any>@sha256:<any>
    Port:           8080/TCP (http)
    Host Port:      0/TCP (http)
    State:          Running
      Started:      <any>
    Ready:          True
    Restart Count:  0
    Limits:
      memory:  64Mi
    Requests:
      cpu:      50m
      memory:   32Mi
    Liveness:   http-get http://:http/healthz delay=0s timeout=1s period=10s successThreshold=1 failureThreshold=3
    Readiness:  http-get http://:http/readyz delay=0s timeout=1s period=5s successThreshold=1 failureThreshold=3
    Environment:
      APP_ENV:  dev
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-<any> (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       True
  ContainersReady             True
  PodScheduled                True
Volumes:
```

Workload objects have conditions too. A Deployment that cannot make progress says so:

```console
$ kubectl -n shop get deploy orders-api -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
Available=True (MinimumReplicasAvailable)
Progressing=True (NewReplicaSetAvailable)
```

`Available` means at least `replicas - maxUnavailable` pods are ready; `Progressing=False` with reason `ProgressDeadlineExceeded` (after `progressDeadlineSeconds`, 600 s by default) means the rollout is stuck. `kubectl rollout status` exits non-zero in that case, which is what CI pipelines should check.

A very useful trick for any object kind: `kubectl wait` on a condition or a JSONPath, instead of polling by eye:

```console
$ kubectl -n shop wait deploy/orders-api --for=condition=Available --timeout=60s
deployment.apps/orders-api condition met
$ kubectl -n shop wait pod -l app=orders-api --for=jsonpath='{.status.phase}'=Running --timeout=60s | wc -l
2
```

---

## 4. Events

An **Event** is a small object that a component (scheduler, kubelet, a controller) records when something happens to another object: `Scheduled`, `Pulling`, `Pulled`, `Created`, `Started`, `Killing`, `Unhealthy`, `BackOff`, `FailedScheduling`, `FailedMount`... Events have a `type` (`Normal` or `Warning`), a `reason` (a CamelCase word), a `message`, the object they are about (`regarding`, shown as `OBJECT`), a `count` for repeats, and timestamps.

### 4.1 `kubectl events`

`kubectl events` (stable since 1.26) lists events sorted by time, which the older `kubectl get events` does not do by default:

```console
$ kubectl -n shop events --for deployment/orders-api
LAST SEEN   TYPE     REASON              OBJECT                  MESSAGE
<any>Normal   ScalingReplicaSet   Deployment/orders-api   Scaled up replica set orders-api-<any> from 0 to 2
$ POD=$(kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].metadata.name}'); kubectl -n shop events --for pod/$POD --types=Normal -o jsonpath='{range .items[*]}{.reason}{"\t"}{.source.component}{"\t"}{.message}{"\n"}{end}' | cut -c1-100
Scheduled   default-scheduler   Successfully assigned shop/orders-api-<any>
Pulled      kubelet             Container image "orders-api:guide" already present on machine and ca
Created     kubelet             Container created
Started     kubelet             Container started
```

Useful flags:

| Flag | Effect |
|---|---|
| `--for KIND/NAME` | Only events about that object (`pod/x`, `deployment/y`, `node/z`) |
| `--types=Warning` | Only warnings: the fastest way to see what is wrong in a namespace |
| `-A` | All namespaces |
| `-w` / `--watch` | Stream new events (great in a second terminal while you deploy) |
| `-o json`, `-o yaml`, `-o jsonpath=...` | Machine-readable output (`kubectl events` does not support `-o custom-columns`; it is a v1 `EventList`, so use `.reason`, `.message`, `.source.component`) |

`kubectl get events --sort-by=.lastTimestamp` and `--field-selector involvedObject.name=X,type=Warning` still work and appear in older material.

### 4.2 Events are short-lived

The API server deletes events after **one hour** by default (the `--event-ttl` flag of kube-apiserver). Yesterday's crash has no events left; that is why clusters ship events to a log store (the Kubernetes Event Exporter, or the `k8s_events` receiver of the OpenTelemetry Collector) and why Prometheus metrics like restart counts matter. Events are also **deduplicated**: a probe failing every 5 seconds is one event with a growing count (`x12 over 1m`), not 12 events.

Right after a pod starts you will often also see a `Warning Unhealthy ... Readiness probe failed: ... connection refused`: the first probe ran before the process was listening. One such event at startup is normal; a growing count is not. Events are for humans; do not build automation on their message text. Conditions and status fields are the stable API.

### 4.3 Warning events of the whole cluster

```console
$ kubectl events -A --types=Warning | head -1
NAMESPACE<any>LAST SEEN<any>TYPE<any>REASON<any>OBJECT<any>MESSAGE
$ kubectl events -A --types=Warning -o jsonpath='{range .items[*]}{.reason}{"\n"}{end}' | sort | uniq -c | sort -rn | head -3
...
```

On a fresh kind cluster the list already holds a few warnings from startup (`FailedScheduling` of CoreDNS before the network was ready, probes failing while components started); that is normal noise. On a healthy cluster this list is short. During an incident, it is the first command to run, before you even know which pod is broken.

---

## 5. Logs

Kubernetes does not store application logs in the API. A container writes to **stdout and stderr**; the container runtime (containerd in kind) writes those streams to files on the node; `kubectl logs` asks the API server, which asks the kubelet on that node, which reads the file. Consequences: logs are per **container instance**, they vanish with the pod, and only the current and the previous instance of each container are reachable.

### 5.1 `kubectl logs` in depth

Generate some traffic first, so there is something to read:

```console
$ kubectl -n shop exec client -- sh -c 'for i in 1 2 3; do wget -qO- --post-data "{\"item\":\"book-$i\"}" http://orders-api/orders >/dev/null; done; wget -qO- http://orders-api/missing 2>&1 | head -1'
wget: server returned error: HTTP/1.0 404 Not Found
$ kubectl -n shop logs deploy/orders-api --tail=3
Found 2 pods, using pod/orders-api-<any>
{"ts": "<any>", "level": "info", <any>}
{"ts": "<any>", "level": "info", <any>}
{"ts": "<any>", "level": "info", <any>}
```

`deploy/orders-api` picks **one** pod of the Deployment. To see all of them, select by label:

```console
$ kubectl -n shop logs -l app=orders-api --prefix --tail=-1 | grep -c '"path": "/orders"'
3
$ kubectl -n shop logs -l app=orders-api --prefix --tail=2 | sed 's/orders-api-[a-z0-9]*-[a-z0-9]*/orders-api-<pod>/'
[pod/orders-api-<pod>/api] {"ts": "<any>", "level": "info", <any>}
[pod/orders-api-<pod>/api] {"ts": "<any>", "level": "info", <any>}
[pod/orders-api-<pod>/api] {"ts": "<any>", "level": "info", <any>}
[pod/orders-api-<pod>/api] {"ts": "<any>", "level": "info", <any>}
```

`--prefix` adds `[pod/NAME/CONTAINER]` to each line. (Which pod served which request depends on the Service's load balancing, so the exact lines differ from run to run.) With `-l`, `--tail` defaults to 10 lines per pod (`--tail=-1` = everything), and at most 5 pods are followed at once (`--max-log-requests`).

The flags you will use:

| Flag | Effect |
|---|---|
| `-f` | Follow (stream) |
| `--previous` / `-p` | Logs of the **previous** instance of the container: after a crash, this is where the error is |
| `-c NAME` / `--all-containers` | Pick a container / all containers, including init containers |
| `-l SELECTOR` | All pods matching labels |
| `--since=10m`, `--since-time=RFC3339` | Only recent lines |
| `--tail=N` | Last N lines |
| `--timestamps` | Prefix each line with the runtime's RFC3339 timestamp |
| `--prefix` | Prefix each line with the source pod and container |
| `--max-log-requests=N` | Raise the limit of concurrent streams with `-l` |

```console
$ kubectl -n shop logs deploy/orders-api --timestamps --since=1h | head -1 | cut -c1-31
Found 2 pods, using pod/orders-api-<any>
<any>
```

### 5.2 Multi-container pods and `--previous`

A pod with an init container and a sidecar that crashes on purpose after printing a message:

```yaml
# file: logs/multi.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi
  namespace: shop
spec:
  initContainers:
    - name: setup
      image: busybox:1.37
      command: ["sh", "-c", "echo 'setup: preparing config'; sleep 1; echo 'setup: done'"]
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "echo 'app: started'; sleep 3600"]
    - name: flaky
      image: busybox:1.37
      command: ["sh", "-c", "echo \"flaky: starting at $(date +%s)\"; sleep 2; echo 'flaky: fatal: cannot reach queue' >&2; exit 3"]
```

```console
$ kubectl apply -f logs/multi.yaml
pod/multi created
$ kubectl -n shop wait pod/multi --for=jsonpath='{.status.containerStatuses[?(@.name=="flaky")].restartCount}'=2 --timeout=120s
pod/multi condition met
$ kubectl -n shop logs multi
Defaulted container "app" out of: app, flaky, setup (init)
app: started
$ kubectl -n shop logs multi -c setup
setup: preparing config
setup: done
$ kubectl -n shop logs multi --all-containers --prefix | sed 's/at [0-9]*/at <time>/' | sort
[pod/multi/app] app: started
[pod/multi/flaky] flaky: starting at <time>
[pod/multi/setup] setup: done
[pod/multi/setup] setup: preparing config
$ kubectl -n shop logs multi -c flaky --previous
flaky: starting at <any>
flaky: fatal: cannot reach queue
$ kubectl -n shop get pod multi -o jsonpath='{.status.containerStatuses[?(@.name=="flaky")].lastState.terminated.exitCode}{"\n"}'
3
```

Without `-c`, `kubectl logs` uses the pod's **default container** (the first one, or the one named in the `kubectl.kubernetes.io/default-container` annotation) and says so. The `--previous` output is the instance that died; its exit code 3 is in `lastState`.

```console
$ kubectl -n shop delete pod multi --now
pod "multi" deleted from shop namespace
```

### 5.3 Where the logs live on the node

The kubelet asks the runtime to write each container's output to `/var/log/pods/<namespace>_<pod>_<uid>/<container>/<restart>.log`, and symlinks are kept in `/var/log/containers/`. kind nodes are containers, so `docker exec` reaches those files directly (on a real node: SSH or `kubectl debug node/...`, section 8.4):

```console
$ NODE=$(kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].spec.nodeName}'); docker exec $NODE sh -c 'ls /var/log/pods | grep shop_orders-api | head -1 | sed "s/_[0-9a-f-]*$/_<uid>/"'
shop_orders-api-<any>_<uid>
$ NODE=$(kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].spec.nodeName}'); docker exec $NODE sh -c 'tail -1 /var/log/pods/shop_orders-api-*/api/0.log' | cut -c1-80
<any> stdout F {"ts": "<any>", "level":
```

Each line is in the **CRI log format**: `<timestamp> <stream> <tag> <message>`, where the tag is `F` for a full line or `P` for a partial line (a long line split by the runtime). This is the format log collectors parse.

**Rotation** is done by the kubelet, not by the application: when a log file exceeds `containerLogMaxSize` (default `10Mi`) it is rotated, and at most `containerLogMaxFiles` (default `5`) are kept per container. Anything older is gone from the node. The values are in the kubelet configuration:

```console
$ docker exec g08-worker sh -c 'grep -iE "containerLog" /var/lib/kubelet/config.yaml || echo "not set: defaults apply (10Mi, 5 files)"'
not set: defaults apply (10Mi, 5 files)
```

So `kubectl logs` shows at most ~50 MiB of history per container and nothing from deleted pods. Anything you need later must be shipped off the node: that is centralized logging.

### 5.4 Write logs that help

- Log to **stdout/stderr**, never to files inside the container (they are invisible to `kubectl logs` and fill the container's writable layer).
- Log **structured** lines (JSON), one event per line, with a level and the request context; collectors can then index fields instead of parsing text.
- Do not log secrets or full request bodies; logs end up in many places.
- Multi-line stack traces are split into many lines by the runtime; either log them as one JSON field or configure the collector's multiline parser.

---

## 6. Centralized logging: Fluent Bit and Loki

Node files rotate, pods are deleted, nodes are replaced. A **centralized logging** pipeline copies every container's output off the nodes as it is written, adds Kubernetes metadata (namespace, pod, labels), and stores it in a searchable backend:

```text
 node: /var/log/containers/*.log ──► agent (DaemonSet) ──► backend ──► query UI
                                      Fluent Bit            Loki         Grafana, logcli, API
                                      Vector                Elasticsearch / OpenSearch
                                      Grafana Alloy          a cloud service (CloudWatch, Cloud Logging, Azure Monitor)
                                      OpenTelemetry Collector
```

- The **agent** runs as a DaemonSet, one pod per node, mounts `/var/log` from the host, tails the files, parses the CRI format, asks the API server for pod metadata and forwards the records. **Fluent Bit** (C, small, CNCF graduated), **Vector** (Rust), **Grafana Alloy** (the successor of Promtail, which reached end of life in 2026) and the **OpenTelemetry Collector** (its `filelog` receiver) are the common choices.
- **Loki** indexes only a few **labels** (namespace, app, pod...) and stores the log text compressed in chunks, which makes it cheap; you filter the text at query time with **LogQL**. Elasticsearch/OpenSearch index every word: powerful full-text search, more resources.

The lab runs the smallest useful version: Loki as a single process with local storage, and Fluent Bit from its Helm chart. Both fit in a few hundred megabytes of memory.

### 6.1 Loki, single binary

```yaml
# file: logging/loki.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: logging
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: loki-config
  namespace: logging
data:
  loki.yaml: |
    auth_enabled: false            # single tenant; production puts a proxy with auth in front
    server:
      http_listen_port: 3100
    common:
      path_prefix: /loki
      replication_factor: 1
      ring:
        kvstore:
          store: inmemory
      storage:
        filesystem:
          chunks_directory: /loki/chunks
          rules_directory: /loki/rules
    schema_config:
      configs:
        - from: "2024-01-01"
          store: tsdb
          object_store: filesystem
          schema: v13
          index:
            prefix: index_
            period: 24h
    limits_config:
      reject_old_samples: false
    analytics:
      reporting_enabled: false
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: loki
  namespace: logging
spec:
  replicas: 1
  selector:
    matchLabels: {app: loki}
  template:
    metadata:
      labels: {app: loki}
    spec:
      securityContext:
        fsGroup: 10001
      containers:
        - name: loki
          image: grafana/loki:3.7.1
          args: ["-config.file=/etc/loki/loki.yaml"]
          ports:
            - {name: http, containerPort: 3100}
          readinessProbe:
            httpGet: {path: /ready, port: http}
            periodSeconds: 5
          volumeMounts:
            - {name: config, mountPath: /etc/loki}
            - {name: data, mountPath: /loki}
      volumes:
        - name: config
          configMap: {name: loki-config}
        - name: data
          emptyDir: {}             # lab only: logs are lost with the pod
---
apiVersion: v1
kind: Service
metadata:
  name: loki
  namespace: logging
spec:
  selector: {app: loki}
  ports:
    - {name: http, port: 3100, targetPort: http}
```

```console
$ kubectl apply -f logging/loki.yaml
namespace/logging created
configmap/loki-config created
deployment.apps/loki created
service/loki created
$ kubectl -n logging rollout status deployment/loki --timeout=180s
...
deployment "loki" successfully rolled out
```

### 6.2 Fluent Bit as a DaemonSet

The chart's defaults already tail `/var/log/containers/*.log` with the CRI parser and enrich records with the `kubernetes` filter; only the output needs to change. `Merge_Log On` parses the JSON that orders-api writes, so its fields (`level`, `path`, `status`) become record fields:

```yaml
# file: logging/fluent-bit-values.yaml
config:
  inputs: |
    [INPUT]
        Name tail
        Path /var/log/containers/*.log
        Exclude_Path /var/log/containers/*_logging_*.log
        multiline.parser cri
        Tag kube.*
        Mem_Buf_Limit 5MB
        Skip_Long_Lines On
  filters: |
    [FILTER]
        Name kubernetes
        Match kube.*
        Merge_Log On
        Keep_Log Off
        K8S-Logging.Parser On
        K8S-Logging.Exclude On
        Labels On
        Annotations Off
  outputs: |
    [OUTPUT]
        Name loki
        Match kube.*
        Host loki.logging.svc.cluster.local
        Port 3100
        labels job=fluent-bit, namespace=$kubernetes['namespace_name'], pod=$kubernetes['pod_name'], container=$kubernetes['container_name'], app=$kubernetes['labels']['app']
        remove_keys kubernetes, stream, _p
        line_format json
```

```console
$ helm repo add fluent https://fluent.github.io/helm-charts
"fluent" has been added to your repositories
$ helm upgrade --install fluent-bit fluent/fluent-bit --version 0.59.0 -n logging -f logging/fluent-bit-values.yaml --wait --timeout 5m | grep -E '^(STATUS|REVISION)'
STATUS: deployed
REVISION: 1
$ kubectl -n logging get daemonset fluent-bit -o custom-columns=DESIRED:.status.desiredNumberScheduled,READY:.status.numberReady
DESIRED   READY
2         2
```

One agent per **worker** node: the control-plane node has a `NoSchedule` taint that the chart does not tolerate by default, so its logs (API server, etcd) are not collected; add a toleration in the values if you want them. The `Exclude_Path` keeps Fluent Bit from shipping its own and Loki's logs, a feedback loop that can amplify itself.

### 6.3 Query with LogQL

Make some requests, then ask Loki through a port-forward. The HTTP API is what Grafana and the `logcli` tool use. The third command (with `jq -e`) is retried by the test setup until at least five matching lines have arrived; shipping takes a second or two:

```console
$ kubectl -n shop exec client -- sh -c 'for i in 1 2 3 4 5; do wget -qO- --post-data "{\"item\":\"pen-$i\"}" http://orders-api/orders >/dev/null; done'
$ kubectl -n logging port-forward svc/loki 54083:3100 >/dev/null &
$ curl -sf http://127.0.0.1:54083/ready
ready
$ curl -sf -G http://127.0.0.1:54083/loki/api/v1/labels | jq -c .data
["app","container","job","namespace","pod","service_name"]
$ curl -sf -G http://127.0.0.1:54083/loki/api/v1/query_range --data-urlencode 'query={namespace="shop", app="orders-api"} | json | path="/orders" and method="POST"' --data-urlencode 'limit=200' | jq -e '[.data.result[].values[]] | length >= 5'
true
$ curl -sf -G http://127.0.0.1:54083/loki/api/v1/query_range --data-urlencode 'query={namespace="shop", app="orders-api"} | json | path="/orders" and method="POST"' --data-urlencode 'limit=1' | jq -r '.data.result[0].values[0][1]' | jq -c '{level, method, path, status}'
{"level":"info","method":"POST","path":"/orders","status":201}
$ curl -sf -G http://127.0.0.1:54083/loki/api/v1/query --data-urlencode 'query=sum by (status) (count_over_time({app="orders-api"} | json [10m]))' | jq -r '.data.result[] | .metric.status + " " + .value[1]' | sort | sed 's/ [0-9]*$/ <n>/'
201 <n>
```

The `service_name` label was not sent by Fluent Bit: Loki 3 derives it automatically from labels such as `app` (or `service.name` in OpenTelemetry data). LogQL in one paragraph: a **stream selector** in braces picks streams by label (`{namespace="shop", app="orders-api"}`); **pipeline stages** filter and parse lines (`|= "error"` for a substring, `|~ "regex"`, `| json`, `| logfmt`, then label filters like `| status >= 500`); **metric queries** wrap it in a range function (`count_over_time(...[5m])`, `rate`, `quantile_over_time`) and aggregate (`sum by (status)`). Labels must have low cardinality (namespaces, apps, not user IDs or request IDs), or Loki creates too many streams; high-cardinality values stay in the log line or in structured metadata.

The ingestion is near real time: a line printed by a container is queryable within seconds, and stays queryable after the pod is gone, which is the whole point.

---

## 7. `kubectl exec`, `port-forward` and `cp`

These three commands reach *into* a running pod. They go through the API server to the kubelet, so they need RBAC permissions (`pods/exec`, `pods/portforward`; `cp` uses exec) and work from anywhere you can reach the API server, without network access to the pod itself.

### 7.1 `kubectl exec`

```console
$ kubectl -n shop exec deploy/orders-api -- wget -qO- 127.0.0.1:8080/healthz
{"status": "ok"}
$ kubectl -n shop exec deploy/orders-api -c api -- sh -c 'id; ps -o pid,user,args | head -2; env | grep -E "^(APP_ENV|VERSION|HOSTNAME)=" | sed "s/HOSTNAME=.*/HOSTNAME=<pod>/" | sort'
uid=10001 gid=0(root) groups=0(root)
PID   USER     COMMAND
    1 10001    python /app/main.py
APP_ENV=dev
HOSTNAME=<pod>
VERSION=1.0.0
```

- Everything after `--` is the command, run **directly** (no shell): to use pipes or variables, run `sh -c '...'`.
- `-it` gives an interactive terminal (`kubectl exec -it deploy/orders-api -- sh`); it is not used in this guide because the test harness has no terminal.
- `-c CONTAINER` picks the container; without it you get the default container.
- `exec` needs the tool inside the image. In a distroless image there is no `sh`, no `wget`, no `ls` (section 8).
- Changes you make inside a container are lost on restart and drift from what Git says: use `exec` to **look**, not to fix.

Why `127.0.0.1` and not `localhost`? In this Alpine-based image `localhost` resolves to IPv6 `::1` first, and the app listens on IPv4 only:

```console
$ kubectl -n shop exec deploy/orders-api -- wget -qO- localhost:8080/healthz
wget: can't connect to remote host: Connection refused
command terminated with exit code 1
```

Exit code 1 from the remote command becomes kubectl's exit code (`command terminated with exit code 1`), which is useful in scripts.

### 7.2 `kubectl port-forward`

`port-forward` opens a local port that tunnels to a pod's port through the API server. It is the safest way to reach an admin UI (Prometheus, Grafana, a database) without exposing it. It works on pods, Deployments and Services (with a Service, kubectl picks **one** backing pod and sticks to it: no load balancing):

```console
$ kubectl -n shop port-forward svc/orders-api 54080:80 >/dev/null &
$ curl -s http://127.0.0.1:54080/
{"service": "orders-api", "version": "1.0.0", "env": "dev", "greeting": "hello", "pod": "<any>"}
$ curl -s http://127.0.0.1:54080/metrics | grep -E '^orders_(created_total|build_info)'
orders_created_total <any>
orders_build_info{version="1.0.0"} 1
```

The forward lives as long as the `kubectl` process (here it stops at the end of the block); if the pod is deleted, the forward breaks and must be restarted. `--address 0.0.0.0` would expose it to your network; the default `127.0.0.1` is the safe choice.

### 7.3 `kubectl cp`

`kubectl cp` copies files between your machine and a container. It runs `tar` inside the container, so **the image must contain `tar`** (distroless images do not):

```console
$ echo "debug note $(date +%Y)" > note.txt
$ kubectl -n shop cp note.txt client:/tmp/note.txt
$ kubectl -n shop exec client -- cat /tmp/note.txt | sed 's/[0-9]\{4\}/<year>/'
debug note <year>
$ kubectl -n shop cp client:/etc/hostname hostname.txt >/dev/null 2>&1 && cat hostname.txt
client
$ kubectl -n shop cp note.txt "$(kubectl -n shop get pod -l app=orders-api -o name | head -1 | cut -d/ -f2)":/app/note.txt 2>&1 | head -1
tar: can't open 'note.txt': Permission denied
```

The last copy fails: `/app` belongs to root and the container runs as user 10001, so the `tar` inside the container cannot create the file (`tar: can't open 'note.txt': Permission denied`). Read-only root filesystems (a good security practice, [guide 06](06-security.md)) block `cp` into the container too; copy to a writable volume such as `/tmp` or an `emptyDir`.

---

## 8. `kubectl debug`: ephemeral containers, copies and nodes

`kubectl debug` solves the problems `exec` cannot: the image has no shell or tools, the container keeps crashing, or the problem is on the node. It has three modes.

### 8.1 Distroless: no shell to exec into

```yaml
# file: debug/distroless.yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-distroless
  namespace: shop
  labels: {app: api-distroless}
spec:
  containers:
    - name: api
      image: orders-api-distroless:guide
      ports: [{containerPort: 8080}]
      readinessProbe:
        httpGet: {path: /readyz, port: 8080}
```

```console
$ kubectl apply -f debug/distroless.yaml
pod/api-distroless created
$ kubectl -n shop wait pod/api-distroless --for=condition=Ready --timeout=120s
pod/api-distroless condition met
$ kubectl -n shop exec api-distroless -- sh -c 'echo hi'
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "<any>": OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH
$ kubectl -n shop exec api-distroless -- ls /app
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "<any>": OCI runtime exec failed: exec failed: unable to start container process: exec: "ls": executable file not found in $PATH
```

There is nothing to run. The image contains Python and the app, and nothing else.

### 8.2 Ephemeral containers

An **ephemeral container** is a temporary container added to a *running* pod, with an image of your choice (busybox, `nicolaka/netshoot`, an image with your debugging tools). It shares the pod's network namespace (same IP, same `localhost`), and with `--target` it also shares the **process namespace** of one container, so you can see its processes and, through `/proc/<pid>/root`, its filesystem.

The usual form is interactive (`kubectl debug -it POD --image=busybox:1.37 --target=api -- sh`). Here the debugging commands are passed directly and the result is read with `kubectl logs`:

```console
$ kubectl -n shop debug api-distroless -c dbg --image=busybox:1.37 --target=api -- sh -c 'ps -o pid,user,comm | awk "NR==1 || \$1==1"; echo "--- /app in the target container:"; ls /proc/1/root/app; echo "--- listening sockets:"; netstat -tln; echo "--- health:"; wget -qO- 127.0.0.1:8080/healthz'
Targeting container "api". If you don't see processes from this container it may be because the container runtime doesn't support this feature.
$ kubectl -n shop wait pod/api-distroless --for=jsonpath='{.status.ephemeralContainerStatuses[0].state.terminated.reason}'=Completed --timeout=60s
pod/api-distroless condition met
$ kubectl -n shop logs api-distroless -c dbg
PID   USER     COMMAND
    1 65532    python3.13
--- /app in the target container:
main.py
--- listening sockets:
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN
--- health:
{"status": "ok"}
```

What to notice:

- PID 1 is the app's Python process (user 65532 is the distroless `nonroot` user); the debugger sees it thanks to `--target`. Without `--target`, it would only see its own processes.
- `/proc/1/root/app` is the app container's filesystem, readable from the debugger (if the debugger runs as root or the same user; the `--profile` flag controls the security context).
- Networking is shared: `127.0.0.1:8080` reaches the app.

Ephemeral containers **cannot be removed** from the pod. They stay in the pod spec (and in `ephemeralContainerStatuses`) until the pod is deleted, and they cannot have ports, probes or resources:

```console
$ kubectl -n shop get pod api-distroless -o jsonpath='{range .spec.ephemeralContainers[*]}{.name} {.image} target={.targetContainerName}{"\n"}{end}'
dbg busybox:1.37 target=api
```

`--profile` (`legacy`, `general`, `baseline`, `restricted`, `netadmin`, `sysadmin`) chooses a security context for the debug container: `netadmin` adds `NET_ADMIN`/`NET_RAW` for `tcpdump`, `sysadmin` runs it privileged. A Pod Security admission level of `restricted` on the namespace may refuse debug containers that need more ([guide 06](06-security.md)).

### 8.3 Debugging a copy of the pod

When a container **crashes at start**, there is nothing running to attach to. `kubectl debug --copy-to` creates a **new pod**, a copy of the original with changes: a different command, a different image, an added debug container, or a shared process namespace. The original pod is untouched.

A pod that crashes immediately:

```yaml
# file: debug/crasher.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crasher
  namespace: shop
spec:
  containers:
    - name: api
      image: orders-api:guide
      env:
        - {name: FAIL_ON_START, value: "missing DATABASE_URL"}
```

```console
$ kubectl apply -f debug/crasher.yaml
pod/crasher created
$ kubectl -n shop wait pod/crasher --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 --timeout=120s
pod/crasher condition met
$ kubectl -n shop debug crasher --copy-to=crasher-debug --container=api -- sh -c 'echo "env in the copy:"; env | grep -E "FAIL_ON|VERSION" | sort; echo "files:"; ls /app; sleep 3600'
$ kubectl -n shop wait pod/crasher-debug --for=condition=Ready --timeout=60s
pod/crasher-debug condition met
$ kubectl -n shop logs crasher-debug -c api
env in the copy:
FAIL_ON_START=missing DATABASE_URL
PYTHON_VERSION=3.15.2
VERSION=1.0.0
files:
main.py
```

The copy runs `sh` instead of the app, so it stays up and you can inspect its environment and files (interactively: `kubectl debug crasher -it --copy-to=crasher-debug --container=api -- sh`). Other useful variants:

- `--set-image=api=orders-api:debug` (or `*=busybox:1.37`): the copy uses other images, for example a debug build.
- `--image=busybox:1.37 --share-processes`: the copy gets an extra debug container that sees all processes.
- `--same-node`: schedule the copy on the same node, to reproduce node-specific problems.

The copy keeps the original's labels unless you change them, so **a Service would send traffic to it**; `kubectl debug` removes the owner references, but not labels by default. Delete copies when done:

```console
$ kubectl -n shop delete pod crasher crasher-debug --now
pod "crasher" deleted from shop namespace
pod "crasher-debug" deleted from shop namespace
```

### 8.4 Debugging a node

`kubectl debug node/NAME` starts a pod **on that node** in the host's network, PID and IPC namespaces, with the node's root filesystem mounted at `/host`. It replaces SSH for most node investigations (kubelet logs, disk usage, container runtime state):

```console
$ kubectl debug node/g08-worker --image=busybox:1.37 --profile=sysadmin -- sh -c 'echo "kube-proxy containers: $(chroot /host crictl ps --name kube-proxy -q | wc -l)"; echo "kubelet processes: $(chroot /host pgrep -c kubelet)"; echo "node OS: $(. /host/etc/os-release; echo $ID)"; echo "pod log dirs: $(ls /host/var/log/pods | wc -l | sed s/[0-9]*/N/)"' | sed 's/node-debugger-g08-worker-[a-z0-9]*/node-debugger-g08-worker-<id>/'
Creating debugging pod node-debugger-g08-worker-<id> with container debugger on node g08-worker.
$ DBG=$(kubectl get pods -o name | grep node-debugger-g08-worker); kubectl wait $DBG --for=jsonpath='{.status.phase}'=Succeeded --timeout=60s >/dev/null; kubectl logs $DBG
kube-proxy containers: 1
kubelet processes: 1
node OS: debian
pod log dirs: N
$ kubectl delete $(kubectl get pods -o name | grep node-debugger) --now | sed 's/node-debugger-g08-worker-[a-z0-9]*/node-debugger-g08-worker-<id>/'
pod "node-debugger-g08-worker-<id>" deleted from default namespace
```

The debugger's own filesystem is busybox; the node's is under `/host`. `chroot /host` runs the node's own binaries (here `crictl`, the CLI of the container runtime: `crictl ps`, `crictl logs`, `crictl inspect`); on a real node `chroot /host journalctl -u kubelet` reads the kubelet's logs. The debugger pod is a normal pod in your current namespace; delete it when done. On kind, `docker exec -it g08-worker bash` reaches the same place.

---

## 9. metrics-server and `kubectl top`

**metrics-server** collects CPU and memory usage from every kubelet (which reads it from the container runtime via cAdvisor-style stats) every 15 seconds and serves it through the **Metrics API** (`metrics.k8s.io`). It keeps only the latest value: it is not a monitoring system, it is the data source for `kubectl top`, the HorizontalPodAutoscaler and the VerticalPodAutoscaler ([guide 05](05-scheduling-resources-autoscaling.md)).

kind does not include it. Install the release manifest; kind's kubelets use self-signed certificates, so metrics-server must be told not to verify them (`--kubelet-insecure-tls`, a lab-only setting):

```console
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml
serviceaccount/metrics-server created
clusterrole.rbac.authorization.k8s.io/system:aggregated-metrics-reader created
clusterrole.rbac.authorization.k8s.io/system:metrics-server created
rolebinding.rbac.authorization.k8s.io/metrics-server-auth-reader created
clusterrolebinding.rbac.authorization.k8s.io/metrics-server:system:auth-delegator created
clusterrolebinding.rbac.authorization.k8s.io/system:metrics-server created
service/metrics-server created
deployment.apps/metrics-server created
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io created
$ kubectl -n kube-system patch deployment metrics-server --type json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
deployment.apps/metrics-server patched
$ kubectl -n kube-system rollout status deployment/metrics-server --timeout=180s
...
deployment "metrics-server" successfully rolled out
$ kubectl wait apiservice/v1beta1.metrics.k8s.io --for=condition=Available --timeout=180s
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io condition met
```

The first numbers appear after one or two scrape intervals. The `curl`-style retry below is a loop until `kubectl top` succeeds:

```console
$ until kubectl top nodes >/dev/null 2>&1; do sleep 2; done; kubectl top nodes --no-headers | awk '{print $1, ($2 ~ /m$/) ? "cpu-ok" : "?", ($4 ~ /Mi$/) ? "mem-ok" : "?"}'
g08-control-plane cpu-ok mem-ok
g08-worker cpu-ok mem-ok
g08-worker2 cpu-ok mem-ok
$ until kubectl -n shop top pods -l app=orders-api >/dev/null 2>&1; do sleep 2; done; kubectl -n shop top pods -l app=orders-api | head -1
NAME                          CPU(cores)   MEMORY(bytes)
$ kubectl -n shop top pod -l app=orders-api --containers --no-headers | awk '{print $2, ($3 ~ /m$/) ? "cpu-ok" : "?", ($4 ~ /Mi$/) ? "mem-ok" : "?"}' | sort -u
api cpu-ok mem-ok
```

(The numbers themselves change every time, so this guide prints only their shape.) Useful forms:

```text
kubectl top nodes                                   # CPU (millicores) and memory per node, with % of allocatable
kubectl top pods -A --sort-by=memory | head         # biggest memory users in the cluster
kubectl top pods -n shop --containers               # per container
kubectl top pods -n shop --sum                      # with a total line
kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/shop/pods | jq .   # the raw Metrics API
```

What the numbers mean: **memory** is the container's *working set* (what the OOM killer looks at, including some page cache), compare it with the **limit**; **CPU** is an average over the last scrape window, compare it with the **request** (what the scheduler reserved) and watch for throttling against the limit (Prometheus metric `container_cpu_cfs_throttled_periods_total`). `kubectl top` cannot show history, percentiles or anything but CPU and memory: for that you need Prometheus.

---

## 10. Prometheus, Alertmanager and Grafana

**Prometheus** scrapes metrics over HTTP from targets (every 15 or 30 seconds), stores them as time series, evaluates **rules** (recording rules that precompute queries, alerting rules that fire alerts), and answers **PromQL** queries. **Alertmanager** groups, deduplicates, silences and routes alerts to people (e-mail, Slack, PagerDuty). **Grafana** draws dashboards from Prometheus (and Loki, and traces).

On Kubernetes the usual way to run them is the **Prometheus Operator**, which adds custom resources: `Prometheus` and `Alertmanager` (the servers), `ServiceMonitor` and `PodMonitor` (what to scrape, selected by labels), and `PrometheusRule` (rules). The **kube-prometheus-stack** Helm chart installs the operator, a Prometheus, an Alertmanager, Grafana with dashboards, **node-exporter** (node metrics, a DaemonSet), **kube-state-metrics** (metrics about Kubernetes objects: desired vs available replicas, pod phases, restarts), and a large set of alert rules.

### 10.1 Install kube-prometheus-stack

```yaml
# file: monitoring/kps-values.yaml
grafana:
  adminPassword: guide-admin           # lab only; use an existing Secret in real clusters
prometheus:
  prometheusSpec:
    # By default this Prometheus only picks up ServiceMonitors/rules labeled with the
    # Helm release. "false" here means: select all of them, in every namespace.
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    scrapeInterval: 15s
    evaluationInterval: 15s
    retention: 1d
    resources:
      requests: {cpu: 100m, memory: 400Mi}
# On kind (and kubeadm clusters) these components listen on 127.0.0.1 only, so they
# cannot be scraped without reconfiguring them; turn their monitors off.
kubeEtcd: {enabled: false}
kubeScheduler: {enabled: false}
kubeControllerManager: {enabled: false}
kubeProxy: {enabled: false}
```

```console
$ helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
"prometheus-community" has been added to your repositories
$ helm upgrade --install kps prometheus-community/kube-prometheus-stack --version 94.6.0 -n monitoring --create-namespace -f monitoring/kps-values.yaml --wait --timeout 10m | grep -E '^(STATUS|REVISION)'
STATUS: deployed
REVISION: 1
$ kubectl -n monitoring get pods --no-headers -o custom-columns=NAME:.metadata.name | sed -E 's/-[a-z0-9]{8,10}-[a-z0-9]{5}$//; s/-[a-z0-9]{5}$//' | sort | uniq -c
      1 alertmanager-kps-kube-prometheus-stack-alertmanager-0
      1 kps-grafana
      1 kps-kube-prometheus-stack-operator
      1 kps-kube-state-metrics
      3 kps-prometheus-node
      1 prometheus-kps-kube-prometheus-stack-prometheus-0
$ kubectl api-resources --api-group=monitoring.coreos.com -o name
alertmanagerconfigs.monitoring.coreos.com
alertmanagers.monitoring.coreos.com
podmonitors.monitoring.coreos.com
probes.monitoring.coreos.com
prometheusagents.monitoring.coreos.com
prometheuses.monitoring.coreos.com
prometheusrules.monitoring.coreos.com
scrapeconfigs.monitoring.coreos.com
servicemonitors.monitoring.coreos.com
thanosrulers.monitoring.coreos.com
```

### 10.2 Scrape the orders-api with a ServiceMonitor

orders-api already exposes `/metrics` in the Prometheus text format (section 7.2 showed it). A **ServiceMonitor** tells Prometheus: "find Services with these labels, and scrape this named port at this path":

```yaml
# file: monitoring/orders-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: orders-api
  namespace: shop
spec:
  selector:
    matchLabels: {app: orders-api}     # labels of the Service, not of the pods
  endpoints:
    - port: http                        # the Service port *name*
      path: /metrics
      interval: 15s
```

```console
$ kubectl apply -f monitoring/orders-servicemonitor.yaml
servicemonitor.monitoring.coreos.com/orders-api created
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ curl -sf 'http://127.0.0.1:54081/api/v1/targets?state=active' | jq -e '[.data.activeTargets[] | select(.labels.job=="orders-api" and .health=="up")] | length == 2'
true
$ curl -sf 'http://127.0.0.1:54081/api/v1/targets?state=active' | jq -r '.data.activeTargets[] | select(.labels.job=="orders-api") | .labels | "job=\(.job) namespace=\(.namespace) service=\(.service) endpoint=\(.endpoint)"' | sort -u
job=orders-api namespace=shop service=orders-api endpoint=http
```

Both pods are targets: the operator turned the ServiceMonitor into scrape configuration that follows the Service's endpoints, so new pods are picked up automatically. The labels `job`, `namespace`, `pod`, `service` are added to every series. If a target does not appear, check in this order: the ServiceMonitor's `selector` matches the **Service's** labels, the `port` is the Service port's **name**, the Prometheus `serviceMonitorSelector`/`serviceMonitorNamespaceSelector` select the ServiceMonitor (the `NilUsesHelmValues` settings above), and Prometheus has RBAC to read the namespace.

### 10.3 PromQL through the HTTP API

Generate some traffic, with a few 404s, then query. The `/api/v1/query` endpoint is what Grafana uses:

```console
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ kubectl -n shop exec client -- sh -c 'for i in $(seq 30); do wget -qO- --post-data "{\"item\":\"x\"}" http://orders-api/orders >/dev/null; wget -qO- http://orders-api/nope >/dev/null 2>&1; done; echo sent'
sent
$ curl -sf http://127.0.0.1:54081/api/v1/query --data-urlencode 'query=up{job="orders-api"}' | jq -r '.data.result[] | .metric.pod + " up=" + .value[1]' | sed 's/orders-api-[a-z0-9]*-[a-z0-9]*/orders-api-<pod>/'
orders-api-<pod> up=1
orders-api-<pod> up=1
$ curl -sf http://127.0.0.1:54081/api/v1/query --data-urlencode 'query=sum by (code) (orders_http_requests_total{path=~"/orders|/nope"})' | jq -e '.data.result | map(select(.metric.code=="404")) | length == 1'
true
$ curl -sf http://127.0.0.1:54081/api/v1/query --data-urlencode 'query=sum by (method, path, code) (orders_http_requests_total{path=~"/orders|/nope"})' | jq -r '.data.result[] | "\(.metric.method) \(.metric.path) \(.metric.code)"' | sort
GET /nope 404
POST /orders 201
$ curl -sf http://127.0.0.1:54081/api/v1/query --data-urlencode 'query=kube_deployment_status_replicas_available{namespace="shop"}' | jq -r '.data.result[] | .metric.deployment + " " + .value[1]'
orders-api 2
```

The last query comes from **kube-state-metrics**, not from the app: it turns Kubernetes object state into metrics, which is how you alert on "a Deployment has fewer available replicas than desired" or "a pod restarted 5 times in 10 minutes".

PromQL essentials, with the queries you will write most:

| Query | Meaning |
|---|---|
| `orders_http_requests_total` | A **counter**: only goes up (resets to 0 when the process restarts) |
| `rate(orders_http_requests_total[5m])` | Per-second increase, averaged over 5 minutes; handles counter resets. Always `rate` a counter before summing |
| `sum by (code) (rate(orders_http_requests_total[5m]))` | Requests per second per status code, all pods together |
| `sum(rate(...{code=~"5.."}[5m])) / sum(rate(...[5m]))` | Error ratio |
| `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` | 95th percentile latency, from a histogram |
| `increase(kube_pod_container_status_restarts_total[1h]) > 3` | Containers that restarted more than 3 times in an hour |
| `container_memory_working_set_bytes / on(namespace,pod,container) kube_pod_container_resource_limits{resource="memory"}` | Memory usage as a share of the limit (cAdvisor metrics via the kubelet) |
| `kube_deployment_spec_replicas != kube_deployment_status_replicas_available` | Deployments not at full strength |

Watch **cardinality**: every distinct label combination is a separate time series. Never put user IDs, order IDs or full URLs with IDs in metric labels; that is what logs and traces are for.

### 10.4 An alert that fires

A `PrometheusRule` with a recording rule and an alerting rule on the error ratio of orders-api:

```yaml
# file: monitoring/orders-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: orders-api
  namespace: shop
spec:
  groups:
    - name: orders-api
      rules:
        - record: orders:http_requests:rate1m
          expr: sum by (code) (rate(orders_http_requests_total{path="/orders"}[1m]))
        - alert: OrdersHighErrorRate
          expr: |
            sum(rate(orders_http_requests_total{path="/orders", code=~"5.."}[1m]))
              /
            sum(rate(orders_http_requests_total{path="/orders"}[1m])) > 0.2
          for: 30s
          labels:
            severity: warning
            team: orders
          annotations:
            summary: "orders-api: {{ $value | humanizePercentage }} of order requests fail"
            runbook_url: https://runbooks.example.com/orders-api/high-error-rate
```

```console
$ kubectl apply -f monitoring/orders-rules.yaml
prometheusrule.monitoring.coreos.com/orders-api created
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ curl -sf http://127.0.0.1:54081/api/v1/rules | jq -e '[.data.groups[] | select(.name=="orders-api") | .rules[].name] == ["orders:http_requests:rate1m", "OrdersHighErrorRate"]'
true
```

Now break the service: half of the order requests fail (`ERROR_RATE=0.5`), and a load generator sends a steady stream of orders:

```console
$ kubectl -n shop set env deployment/orders-api ERROR_RATE=0.5
deployment.apps/orders-api env updated
$ kubectl -n shop rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n shop run load --image=busybox:1.37 -- sh -c 'while true; do wget -qO- --post-data "{\"item\":\"load\"}" http://orders-api/orders >/dev/null 2>&1; sleep 0.2; done'
pod/load created
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ timeout 600 sh -c 'until curl -sf http://127.0.0.1:54081/api/v1/alerts | jq -e ".data.alerts[] | select(.labels.alertname==\"OrdersHighErrorRate\" and .state==\"firing\")" >/dev/null; do sleep 2; done' && echo "the alert is firing"
the alert is firing
$ curl -sf http://127.0.0.1:54081/api/v1/alerts | jq -e '.data.alerts[] | select(.labels.alertname=="OrdersHighErrorRate" and .state=="firing") | .state'
"firing"
$ curl -sf http://127.0.0.1:54081/api/v1/alerts | jq -r '.data.alerts[] | select(.labels.alertname=="OrdersHighErrorRate") | .annotations.summary' | sed -E 's/[0-9.]+%/<n>%/'
orders-api: <n>% of order requests fail
```

(The loop polls the alerts API until the alert fires, which takes one to three minutes: two scrapes for `rate()`, then the `for:` period.) An alert is **pending** while its expression is true but the `for:` duration has not passed (this filters out short spikes), then **firing**. Prometheus sends firing alerts to Alertmanager, which applies its routing tree:

```console
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-alertmanager 54082:9093 >/dev/null &
$ curl -sf http://127.0.0.1:54082/api/v2/alerts | jq -e '.[] | select(.labels.alertname=="OrdersHighErrorRate") | {alertname: .labels.alertname, severity: .labels.severity, team: .labels.team, state: .status.state}'
{
  "alertname": "OrdersHighErrorRate",
  "severity": "warning",
  "team": "orders",
  "state": "active"
}
```

Fix the service and the alert resolves on its own (after the rate window passes):

```console
$ kubectl -n shop set env deployment/orders-api ERROR_RATE-
deployment.apps/orders-api env updated
$ kubectl -n shop rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ curl -sf http://127.0.0.1:54081/api/v1/alerts | jq -e '[.data.alerts[] | select(.labels.alertname=="OrdersHighErrorRate")] | length == 0'
true
$ kubectl -n shop delete pod load --now
pod "load" deleted from shop namespace
```

The routing itself (who gets paged for `severity: critical`, which team channel gets `team: orders`) is configured in Alertmanager's configuration (`alertmanager.config` in the chart values, or `AlertmanagerConfig` resources per namespace). Good alerts are about **symptoms users feel** (error rate, latency, saturation), have a runbook link, and are rare enough that people act on each one.

### 10.5 Grafana

Grafana comes with dashboards for the cluster (nodes, namespaces, workloads, pods) provisioned from ConfigMaps. A **sidecar** in the Grafana pod loads every ConfigMap labeled `grafana_dashboard: "1"`, so dashboards are code, versioned with the app:

```yaml
# file: monitoring/orders-dashboard.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-dashboard
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
data:
  orders.json: |
    {
      "uid": "orders-api",
      "title": "Orders API",
      "schemaVersion": 39,
      "time": {"from": "now-30m", "to": "now"},
      "panels": [
        {
          "type": "timeseries",
          "title": "Order requests per second by status",
          "gridPos": {"x": 0, "y": 0, "w": 12, "h": 8},
          "targets": [{"expr": "sum by (code) (rate(orders_http_requests_total{path=\"/orders\"}[1m]))", "legendFormat": "{{code}}"}]
        },
        {
          "type": "stat",
          "title": "Orders created",
          "gridPos": {"x": 12, "y": 0, "w": 6, "h": 8},
          "targets": [{"expr": "sum(orders_created_total)"}]
        }
      ]
    }
```

```console
$ kubectl apply -f monitoring/orders-dashboard.yaml
configmap/orders-dashboard created
$ kubectl -n monitoring port-forward svc/kps-grafana 54084:80 >/dev/null &
$ curl -sf http://127.0.0.1:54084/api/health -o /dev/null && echo grafana is up
grafana is up
$ curl -sf http://127.0.0.1:54084/api/health | jq -r .database
ok
$ curl -sf -u admin:guide-admin 'http://127.0.0.1:54084/api/search?query=Orders' | jq -e '.[] | select(.uid=="orders-api") | .title'
"Orders API"
$ curl -sf -u admin:guide-admin 'http://127.0.0.1:54084/api/search?type=dash-db' | jq 'length > 20'
true
$ curl -sf -u admin:guide-admin http://127.0.0.1:54084/api/datasources | jq -r '.[].type' | sort -u
alertmanager
prometheus
```

Open `http://127.0.0.1:54084` in a browser (user `admin`) while the port-forward runs to see them; the browser part is not shown here. Add Loki as a second data source (`grafana.additionalDataSources` in the values) to put logs next to metrics on the same dashboard.

### 10.6 From metrics to SLOs

A dashboard full of graphs does not tell you whether users are happy. Two ideas give monitoring a purpose:

- The **four golden signals** (from Google's SRE book) for every user-facing service: **latency** (how long requests take, by success and failure), **traffic** (requests per second), **errors** (rate of failed requests), **saturation** (how full the most constrained resource is: CPU throttling, memory near the limit, queue length). RED (Rate, Errors, Duration) for services and USE (Utilization, Saturation, Errors) for resources are the same idea in other words.
- A **service level objective (SLO)** states the goal: "99.5% of order requests succeed, measured over 30 days". The **error budget** is the rest (0.5%, about 3.6 hours of total failure a month). Alerts then fire on the **burn rate**, how fast the budget is being used (for example, a 1-hour error ratio 14 times higher than the budget allows pages someone; a slow 6-hour burn opens a ticket). This alerts on what users feel and ignores harmless noise.

The `OrdersHighErrorRate` rule above is a simple version of the errors signal. Tools such as Sloth or Pyrra generate the multi-window burn-rate recording and alerting rules from a short SLO definition.

---

## 11. OpenTelemetry: traces and the Collector

Logs say what happened in one process; metrics say how much; **traces** say where the time went for one request as it crossed services: orders-api → shipping → database. A **trace** is a tree of **spans**; each span has a name, start and end time, attributes (`http.route`, `db.statement`), a status, and the IDs that link it to its parent. The IDs travel between services in the W3C `traceparent` HTTP header.

**OpenTelemetry** (OTel, a CNCF project) is the standard for producing and moving all three signals:

- **SDKs and auto-instrumentation** for each language create spans, metrics and logs in the application.
- **OTLP** is the wire protocol (gRPC on port 4317, HTTP on 4318).
- The **Collector** receives telemetry, processes it (batching, sampling, adding Kubernetes metadata with the `k8sattributes` processor, dropping sensitive attributes) and exports it to backends: Jaeger or Grafana Tempo for traces, Prometheus for metrics, Loki or Elasticsearch for logs, or a vendor.
- Typical deployment: an **agent** Collector per node (DaemonSet) that applications send to over the node network, and a **gateway** Collector (Deployment) that does heavier processing and talks to backends.

### 11.1 Run a Collector and send it a span

The lab runs the core Collector distribution with an OTLP receiver and the `debug` exporter, which prints what it receives to its own log:

```yaml
# file: otel/collector.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-collector
  namespace: monitoring
data:
  config.yaml: |
    receivers:
      otlp:
        protocols:
          grpc: {endpoint: 0.0.0.0:4317}
          http: {endpoint: 0.0.0.0:4318}
    processors:
      batch:
        timeout: 1s
    exporters:
      debug:
        verbosity: detailed
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [batch]
          exporters: [debug]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels: {app: otel-collector}
  template:
    metadata:
      labels: {app: otel-collector}
    spec:
      containers:
        - name: collector
          image: otel/opentelemetry-collector:0.166.0
          args: ["--config=/conf/config.yaml"]
          ports:
            - {name: otlp-grpc, containerPort: 4317}
            - {name: otlp-http, containerPort: 4318}
          volumeMounts:
            - {name: conf, mountPath: /conf}
      volumes:
        - name: conf
          configMap: {name: otel-collector}
---
apiVersion: v1
kind: Service
metadata:
  name: otel-collector
  namespace: monitoring
spec:
  selector: {app: otel-collector}
  ports:
    - {name: otlp-grpc, port: 4317}
    - {name: otlp-http, port: 4318}
```

```console
$ kubectl apply -f otel/collector.yaml
configmap/otel-collector created
deployment.apps/otel-collector created
service/otel-collector created
$ kubectl -n monitoring rollout status deployment/otel-collector --timeout=120s
...
deployment "otel-collector" successfully rolled out
```

An application would use an SDK; to see the protocol itself, send one span as OTLP/JSON from the client pod:

```json
// file: otel/span.json
{"resourceSpans": [{
  "resource": {"attributes": [{"key": "service.name", "value": {"stringValue": "orders-api"}}]},
  "scopeSpans": [{
    "scope": {"name": "manual-test"},
    "spans": [{
      "traceId": "5b8efff798038103d269b633813fc60c",
      "spanId": "eee19b7ec3c1b174",
      "name": "POST /orders",
      "kind": 2,
      "startTimeUnixNano": "1796000000000000000",
      "endTimeUnixNano": "1796000000150000000",
      "attributes": [
        {"key": "http.request.method", "value": {"stringValue": "POST"}},
        {"key": "http.route", "value": {"stringValue": "/orders"}},
        {"key": "http.response.status_code", "value": {"intValue": "201"}}
      ],
      "status": {"code": 1}
    }]
  }]
}]}
```

The first line of the file is this guide's file marker, not JSON, so it is stripped on the way:

```console
$ grep -v '^// file:' otel/span.json | kubectl -n shop exec -i client -- sh -c 'cat > /tmp/span.json && wget -qO- --header "Content-Type: application/json" --post-file /tmp/span.json http://otel-collector.monitoring:4318/v1/traces'
{"partialSuccess":{}}
$ until kubectl -n monitoring logs deploy/otel-collector | grep -q ResourceSpans; do sleep 1; done; kubectl -n monitoring logs deploy/otel-collector | sed -n '/ResourceSpans/,/status_code/p' | sed 's/^.*info\t//' | grep -vE 'SchemaURL|Dropped|Parent ID|Status message'
ResourceSpans #0
Resource attributes:
     -> service.name: Str(orders-api)
ScopeSpans #0
InstrumentationScope manual-test
Span #0
    Trace ID       : 5b8efff798038103d269b633813fc60c
    ID             : eee19b7ec3c1b174
    Name           : POST /orders
    Kind           : Server
    Start time     : 2026-11-30 00:53:20 +0000 UTC
    End time       : 2026-11-30 00:53:20.15 +0000 UTC
    Status code    : Ok
Attributes:
     -> http.request.method: Str(POST)
     -> http.route: Str(/orders)
     -> http.response.status_code: Int(201)
```

The Collector parsed the span and its attributes. Replace the `debug` exporter with `otlp` pointing to Jaeger or Tempo to store and view traces; the applications do not change.

### 11.2 Auto-instrumentation with the OpenTelemetry Operator

The **OpenTelemetry Operator** manages Collectors as `OpenTelemetryCollector` resources and can **inject instrumentation** into pods without code changes: an `Instrumentation` resource says where to send data and which language agents to use, and a pod annotation opts in. The operator's webhook then adds an init container with the agent (Java, Python, Node.js, .NET, Go via eBPF) and the `OTEL_*` environment variables. **Not run** here: the operator needs cert-manager for its webhook certificates, and the orders-api image uses no OTel SDK, so it would only show the injection.

```yaml
# Not run: requires the OpenTelemetry Operator (and cert-manager).
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: default
  namespace: shop
spec:
  exporter:
    endpoint: http://otel-collector.monitoring:4318
  propagators: [tracecontext, baggage]
  sampler:
    type: parentbased_traceidratio
    argument: "0.25"            # keep 25% of new traces
---
# In the Deployment's pod template:
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-python: "true"
```

Traces are most valuable when **logs carry the trace ID** too (the SDKs add it to log records): from a slow trace you jump to the logs of exactly that request, and from an error log line to its trace. Grafana links Loki, Tempo and Prometheus this way ("exemplars" connect a metric spike to example traces).

---

## 12. Health checks and the control plane as signals

### 12.1 Probes are observability

Liveness, readiness and startup probes ([guide 02](02-workloads.md)) are the cluster's own health checks, and their results are signals you can read:

| Probe fails | Effect | Where you see it |
|---|---|---|
| **readiness** | Pod removed from Service endpoints; no restart | `READY 0/1`, `Ready=False` condition, `Unhealthy` events, missing EndpointSlice entries |
| **liveness** | Container killed and restarted | `RESTARTS` grows, `Killing` + `Unhealthy` events, `lastState.terminated` |
| **startup** | Liveness/readiness not run yet; after `failureThreshold`, container killed | `Started=false`, `Unhealthy` events |

Make readiness reflect "can serve traffic now" (dependencies reachable, warm caches loaded) and liveness only "the process is stuck"; a liveness probe that checks the database restarts every pod when the database is down, which makes the outage worse. The playbook in section 14 shows each failure.

Workloads can also report their own conditions: **pod readiness gates** (`spec.readinessGates`) let an external controller (a load balancer controller, for example) add a condition the pod must satisfy before it counts as ready.

### 12.2 Control plane and node health

```console
$ kubectl get --raw='/readyz?verbose' | tail -3
[+]poststarthook/apiservice-openapiv3-controller ok
[+]shutdown ok
readyz check passed
$ kubectl get --raw='/livez' ; echo
ok
$ kubectl get nodes -o 'custom-columns=NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,MEMORY:.status.conditions[?(@.type=="MemoryPressure")].status,DISK:.status.conditions[?(@.type=="DiskPressure")].status,PID:.status.conditions[?(@.type=="PIDPressure")].status'
NAME                READY   MEMORY   DISK    PID
g08-control-plane   True    False    False   False
g08-worker          True    False    False   False
g08-worker2         True    False    False   False
$ kubectl -n kube-system get pods -l tier=control-plane -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[0].ready
NAME                                        READY
etcd-g08-control-plane                      true
kube-apiserver-g08-control-plane            true
kube-controller-manager-g08-control-plane   true
kube-scheduler-g08-control-plane            true
```

- `/livez` and `/readyz` (with `?verbose` listing every check) are the API server's health endpoints; load balancers in front of the API server use them. `kubectl get componentstatuses` is deprecated and no longer reliable.
- Node conditions come from the kubelet: `Ready`, and the pressure conditions that trigger **eviction** of pods when memory, disk or PIDs run low (pods then show `Evicted`, with the reason in `status.message`).
- On kubeadm and kind clusters the control plane runs as **static pods** in `kube-system`; their logs are pod logs (`kubectl -n kube-system logs kube-apiserver-g08-control-plane`). On managed clusters (EKS, AKS, GKE) the control plane is hidden; its logs are a cloud logging feature that must be enabled (not run here).

### 12.3 The API server's own metrics and audit log

The API server exposes Prometheus metrics (`apiserver_request_total`, `apiserver_request_duration_seconds`), scraped by kube-prometheus-stack's `apiserver` ServiceMonitor; slow or failing API requests (from a misbehaving controller, for example) show up there:

```console
$ kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 54081:9090 >/dev/null &
$ curl -sf http://127.0.0.1:54081/-/ready
Prometheus Server is Ready.
$ curl -sf http://127.0.0.1:54081/api/v1/query --data-urlencode 'query=sum by (verb) (rate(apiserver_request_total{code=~"2.."}[5m]))' | jq -r '.data.result[].metric.verb' | sort | grep -xE 'GET|LIST|WATCH'
GET
LIST
WATCH
```

(The port-forward is started again in each block that needs it; it ends with the block.) Who changed what, and when, is answered by the **audit log**, which is configured on the API server ([guide 06](06-security.md)).

---

## 13. A troubleshooting method

Most incidents fall into a handful of patterns, and the fastest way through them is always the same: start from the symptom the user sees, walk down the chain of objects (Ingress/Service → EndpointSlice → Pod → container → node), and at each step ask Kubernetes what it knows before you guess.

```text
                          ┌──────────────────────────────┐
                          │ kubectl get pods -o wide     │
                          │ What is the STATUS column?   │
                          └──────────────┬───────────────┘
        ┌───────────────────┬────────────┼──────────────────┬───────────────────────┐
        ▼                   ▼            ▼                  ▼                       ▼
     Pending        ContainerCreating   ErrImagePull /    CrashLoopBackOff /     Running, but not
        │           CreateContainer-    ImagePullBackOff  Error / OOMKilled      working
        │           ConfigError             │                  │                    │
        ▼                   │               ▼                  ▼                    ▼
 describe pod: Events       ▼         describe: Events   logs --previous      READY 0/1?
 FailedScheduling?   describe: Events  "not found"?       describe: Last State  ├─ yes: readiness probe
 ├─ Insufficient     ├─ FailedMount:   → tag/name typo   ├─ Exit 1: app error   │   (events "Unhealthy",
 │  cpu/memory       │  missing CM/    "unauthorized"?    │  → read the log      │    probe path/port)
 │  → lower requests │  Secret/PVC     → imagePullSecret ├─ Exit 137 + OOMKilled└─ no: test the path
 │    or add nodes   ├─ configmap/     "timeout"?          │  → raise limit or       Service → endpoints:
 ├─ untolerated      │  secret not     → registry/network  │    fix memory use       kubectl get endpointslices
 │  taint / node     │  found → create                    ├─ Exit 137, no OOM      ├─ none: selector
 │  affinity         │  it or fix ref                      │  → liveness probe?      │  mismatch / not ready
 │  → toleration,    └─ CNI errors                         ├─ Exit 127/128         ├─ wrong port: targetPort
 │    selector          → network plugin                   │  → command/entrypoint  └─ OK: DNS? (nslookup)
 └─ unbound PVC                                            └─ Exit 143: SIGTERM       NetworkPolicy?
    → StorageClass,                                           (shutdown)               the app itself (logs)
      provisioner
                                    Everything on one node failing?  →  kubectl get nodes, describe node,
                                    Terminating forever?             →  finalizers, node unreachable
```

And a short checklist to keep in mind:

1. **What changed?** Most incidents follow a deploy, a config change, or an expired certificate. `kubectl rollout history`, Git history, Argo CD/Flux history.
2. **Scope.** One pod, one Deployment, one node, one namespace, everything? `kubectl get pods -A -o wide | grep -v Running` and `kubectl events -A --types=Warning`.
3. **Read before you act.** `describe`, `events`, `logs --previous` first; restarting a pod destroys the evidence (logs of the previous instance, the state of the node).
4. **Reproduce small.** A throwaway pod in the same namespace (`kubectl run tmp --rm -it --image=busybox:1.37 -- sh`) tests DNS, Services and NetworkPolicies from the same place as the app.
5. **Fix in Git.** Hotfixes with `kubectl edit` are reverted by GitOps or drift away from the source of truth ([guide 07](07-packaging-and-delivery.md)).

---

## 14. The troubleshooting playbook

Each scenario below breaks something on purpose in a namespace called `trouble`, shows the **symptoms** exactly as you would meet them, the **diagnosis** commands with their real output, and the **fix**. Set up the namespace and a client pod for the network tests:

```yaml
# file: trouble/setup.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: trouble
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: trouble
  labels: {role: client}
spec:
  containers:
    - name: client
      image: busybox:1.37
      command: ["sleep", "infinity"]
```

```console
$ kubectl apply -f trouble/setup.yaml
namespace/trouble created
pod/client created
$ kubectl -n trouble wait pod/client --for=condition=Ready --timeout=60s
pod/client condition met
```

### 14.1 `CrashLoopBackOff`

**Symptoms.** The pod is `Running` for a moment, then `Error`, then `CrashLoopBackOff`, with a growing `RESTARTS` count. The kubelet restarts the container with an exponential **back-off** (10 s, 20 s, 40 s... up to 5 minutes), which is what the status name means: "I am waiting before the next restart".

```yaml
# file: trouble/crashloop.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crashy
  namespace: trouble
spec:
  replicas: 1
  selector:
    matchLabels: {app: crashy}
  template:
    metadata:
      labels: {app: crashy}
    spec:
      containers:
        - name: api
          image: orders-api:guide
          env:
            - name: FAIL_ON_START
              value: "DATABASE_URL is not set"
```

```console
$ kubectl apply -f trouble/crashloop.yaml
deployment.apps/crashy created
$ until kubectl -n trouble get pod -l app=crashy -o name | grep -q pod; do sleep 1; done; kubectl -n trouble wait pod -l app=crashy --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CrashLoopBackOff --timeout=120s >/dev/null; kubectl -n trouble get pods -l app=crashy
NAME                     READY   STATUS             RESTARTS      AGE
crashy-<any>   0/1     CrashLoopBackOff   <any>
```

**Diagnose.** `describe` shows the current state (`Waiting: CrashLoopBackOff`) and, more importantly, the **last state** with the exit code; `logs --previous` shows what the dead instance printed:

```console
$ kubectl -n trouble describe pod -l app=crashy | grep -A12 '^    State:' | grep -E 'State|Reason|Exit Code|Restart Count'
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  1
$ kubectl -n trouble logs deploy/crashy --previous
{"ts": "<any>", "level": "error", "msg": "FAIL_ON_START is set, exiting", "reason": "DATABASE_URL is not set"}
$ kubectl -n trouble events --for deployment/crashy -o jsonpath='{range .items[*]}{.reason}{"\n"}{end}' ; kubectl -n trouble events --types=Warning -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}' | grep BackOff | head -1 | sed 's/crashy-[a-z0-9]*-[a-z0-9]*/crashy-<pod>/'
ScalingReplicaSet
BackOff: Back-off restarting failed container api in pod crashy-<pod>_trouble(<any>)
```

How to read the **exit code**:

| Exit code | Usual meaning |
|---|---|
| 1, 2, other small numbers | The application exited with an error: read the logs |
| 126 / 127 | Command not executable / not found (typo in `command`, missing binary, wrong architecture) |
| 128 + reason `StartError` | The runtime could not start the process at all (no such executable) |
| 137 (128+9, SIGKILL) | Killed: `OOMKilled` if the reason says so (section 14.4), otherwise a failed liveness probe or a forced kill |
| 139 (128+11, SIGSEGV) | Segmentation fault |
| 143 (128+15, SIGTERM) | Terminated on request (shutdown, eviction, liveness failure after the grace period) |

A typo in the command gives a different picture: the container cannot even start.

```yaml
# file: trouble/badcommand.yaml
apiVersion: v1
kind: Pod
metadata:
  name: badcommand
  namespace: trouble
spec:
  containers:
    - name: api
      image: orders-api:guide
      command: ["pyhton", "/app/main.py"]
```

```console
$ kubectl apply -f trouble/badcommand.yaml
pod/badcommand created
$ kubectl -n trouble wait pod/badcommand --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'=StartError --timeout=60s
pod/badcommand condition met
$ kubectl -n trouble get pod badcommand -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode} {.status.containerStatuses[0].lastState.terminated.message}{"\n"}' | grep -oE '^[0-9]+|exec: .*PATH'
128
exec: "pyhton": executable file not found in $PATH
```

**Fix.** Fix the cause the log names (here: remove the variable that makes the app fail), and the next restart succeeds:

```console
$ kubectl -n trouble set env deployment/crashy FAIL_ON_START-
deployment.apps/crashy env updated
$ kubectl -n trouble rollout status deployment/crashy --timeout=120s
...
deployment "crashy" successfully rolled out
$ kubectl -n trouble delete deployment crashy && kubectl -n trouble delete pod badcommand --now
deployment.apps "crashy" deleted from trouble namespace
pod "badcommand" deleted from trouble namespace
```

Common causes: missing or wrong configuration, a dependency that is not reachable at startup (make the app retry instead of exiting), a failing migration, wrong file permissions with a non-root user, a liveness probe that kills a slow-starting app (use a `startupProbe`).

### 14.2 `ErrImagePull` and `ImagePullBackOff`

**Symptoms.** The pod stays in `ErrImagePull`, then `ImagePullBackOff` (retries with back-off), and never starts.

```yaml
# file: trouble/imagepull.yaml
apiVersion: v1
kind: Pod
metadata:
  name: badimage
  namespace: trouble
spec:
  containers:
    - name: api
      image: busybox:1.37-does-not-exist
```

```console
$ kubectl apply -f trouble/imagepull.yaml
pod/badimage created
$ kubectl -n trouble wait pod/badimage --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ImagePullBackOff --timeout=120s
pod/badimage condition met
$ kubectl -n trouble get pod badimage
NAME       READY   STATUS             RESTARTS   AGE
badimage   0/1     ImagePullBackOff   0          <any>
```

**Diagnose.** The events carry the registry's answer, and the exact wording tells you which of the three usual causes it is:

```console
$ kubectl -n trouble events --for pod/badimage --types=Warning -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}' | cut -c1-160 | sort -u
Failed: Error: ErrImagePull
Failed: Error: ImagePullBackOff
Failed: Failed to pull image "busybox:1.37-does-not-exist": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/library/busybox:1.37-do
```

| Message contains | Cause | Fix |
|---|---|---|
| `not found`, `manifest unknown` | Wrong name or tag (or the tag was never pushed for this CPU architecture) | Fix the reference; check the registry |
| `unauthorized`, `authentication required`, `denied` | Private registry without credentials | Create a `docker-registry` Secret and reference it in `imagePullSecrets` (or on the ServiceAccount) |
| `i/o timeout`, `no such host`, `connection refused` | The node cannot reach the registry (DNS, proxy, firewall) | Fix node networking; use a mirror |
| `toomanyrequests` | Docker Hub rate limit | Authenticate, or use a mirror / pull-through cache |

A pod with `imagePullPolicy: Never` and a missing image reports `ErrImageNeverPull` instead. **Fix**: correct the image. The image of a running pod's container can be changed in place:

```console
$ kubectl -n trouble set image pod/badimage api=busybox:1.37
pod/badimage image updated
$ kubectl -n trouble wait pod/badimage --for=jsonpath='{.status.containerStatuses[0].image}'=busybox:1.37 --timeout=60s >/dev/null; kubectl -n trouble get pod badimage -o jsonpath='{.status.containerStatuses[0].image}{"\n"}'
busybox:1.37
$ kubectl -n trouble delete pod badimage --now
pod "badimage" deleted from trouble namespace
```

### 14.3 `CreateContainerConfigError`: a missing ConfigMap or Secret

**Symptoms.** The image was pulled but the container is never created; `STATUS` is `CreateContainerConfigError`.

```yaml
# file: trouble/missingconfig.yaml
apiVersion: v1
kind: Pod
metadata:
  name: needsconfig
  namespace: trouble
spec:
  containers:
    - name: api
      image: orders-api:guide
      envFrom:
        - configMapRef:
            name: orders-settings
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: orders-db
              key: password
```

```console
$ kubectl apply -f trouble/missingconfig.yaml
pod/needsconfig created
$ kubectl -n trouble wait pod/needsconfig --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CreateContainerConfigError --timeout=60s >/dev/null; kubectl -n trouble get pod needsconfig
NAME          READY   STATUS                       RESTARTS   AGE
needsconfig   0/1     CreateContainerConfigError   0          <any>
$ kubectl -n trouble get pod needsconfig -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
configmap "orders-settings" not found
```

**Fix.** Create what is missing; the kubelet retries on its own. Here the ConfigMap comes first, and the message moves on to the next missing piece, the Secret, and then to the *key* inside it:

```console
$ kubectl -n trouble create configmap orders-settings --from-literal=APP_ENV=trouble
configmap/orders-settings created
$ kubectl -n trouble create secret generic orders-db --from-literal=pass=oops
secret/orders-db created
$ until kubectl -n trouble get pod needsconfig -o jsonpath='{.status.containerStatuses[0].state.waiting.message}' | grep -q 'key'; do sleep 2; done; kubectl -n trouble get pod needsconfig -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
couldn't find key password in Secret trouble/orders-db
$ kubectl -n trouble create secret generic orders-db --from-literal=password=s3cret --dry-run=client -o yaml | kubectl apply -f - 2>&1 | grep -v Warning
secret/orders-db configured
$ kubectl -n trouble wait pod/needsconfig --for=condition=Ready --timeout=60s
pod/needsconfig condition met
$ kubectl -n trouble delete pod needsconfig --now
pod "needsconfig" deleted from trouble namespace
```

The same missing ConfigMap mounted as a **volume** gives a different symptom: the pod stays in `ContainerCreating` with `FailedMount` events (`configmap "x" not found`). Mark a reference `optional: true` if the app can start without it.

### 14.4 `OOMKilled`

**Symptoms.** The container restarts; `kubectl get pods` briefly shows `OOMKilled`, then `CrashLoopBackOff`. The kernel killed the process because the container's memory use reached its **limit** (a cgroup limit; [guide 05](05-scheduling-resources-autoscaling.md)).

```yaml
# file: trouble/oom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hungry
  namespace: trouble
spec:
  containers:
    - name: worker
      image: orders-api:guide
      command:
        - python
        - -c
        - |
          import time
          print("loading the whole catalog into memory...", flush=True)
          data = b"x" * (200 * 1024 * 1024)      # 200 MiB, touched page by page
          print("loaded", len(data), flush=True)
          time.sleep(3600)
      resources:
        requests: {memory: 32Mi}
        limits: {memory: 64Mi}
```

```console
$ kubectl apply -f trouble/oom.yaml
pod/hungry created
$ kubectl -n trouble wait pod/hungry --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'=OOMKilled --timeout=120s
pod/hungry condition met
$ kubectl -n trouble get pod hungry -o jsonpath='{range .status.containerStatuses[0].lastState.terminated}reason={.reason} exitCode={.exitCode}{"\n"}{end}'
reason=OOMKilled exitCode=137
$ kubectl -n trouble logs hungry --previous
loading the whole catalog into memory...
```

**Diagnose.** Exit code 137 with reason `OOMKilled` is unambiguous. The log shows the last thing the process said before the kernel killed it (no error message: `SIGKILL` cannot be caught). Prometheus shows the history (`container_memory_working_set_bytes` against `kube_pod_container_resource_limits`), and `kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}` is a good alert.

**Fix.** Either the limit is too small for the real need (measure, then raise it), or the program uses too much memory (a leak, an unbounded cache, loading everything at once). Language runtimes need to know the limit: JVMs size their heap from the cgroup limit, but some runtimes do not. Here the fix is a limit that fits:

```console
$ kubectl -n trouble delete pod hungry --now
pod "hungry" deleted from trouble namespace
$ sed 's/limits: {memory: 64Mi}/limits: {memory: 300Mi}/' trouble/oom.yaml | kubectl apply -f -
pod/hungry created
$ kubectl -n trouble wait pod/hungry --for=condition=Ready --timeout=60s >/dev/null; until kubectl -n trouble logs hungry | grep -q loaded; do sleep 1; done; kubectl -n trouble logs hungry
loading the whole catalog into memory...
loaded 209715200
$ kubectl -n trouble delete pod hungry --now
pod "hungry" deleted from trouble namespace
```

If the **node** runs out of memory (the sum of usage above what the node has, possible because limits can exceed requests), the kubelet **evicts** pods (status `Evicted`, reason in `status.message`) and the kernel's node-level OOM killer may kill processes; pods in the `BestEffort` and `Burstable` QoS classes go first.

### 14.5 `Pending`: not enough resources

**Symptoms.** The pod stays `Pending` with no node assigned (`NODE <none>`).

```yaml
# file: trouble/toobig.yaml
apiVersion: v1
kind: Pod
metadata:
  name: toobig
  namespace: trouble
spec:
  containers:
    - name: api
      image: orders-api:guide
      resources:
        requests: {cpu: "64", memory: 256Mi}
```

```console
$ kubectl apply -f trouble/toobig.yaml
pod/toobig created
$ kubectl -n trouble wait pod/toobig --for=jsonpath='{.status.conditions[?(@.type=="PodScheduled")].reason}'=Unschedulable --timeout=60s
pod/toobig condition met
$ kubectl -n trouble get pod toobig -o wide | cut -c1-80
NAME     READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   R
toobig   0/1     Pending   0          <any>
$ kubectl -n trouble events --for pod/toobig -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}'
FailedScheduling: 0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu. preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
```

**Diagnose.** The scheduler's `FailedScheduling` message counts the nodes and gives a reason for each group: here, the control-plane node has a taint the pod does not tolerate, and the two workers have too little CPU (this pod asks for 64 cores). `preemption` explains that evicting lower-priority pods would not help either. Compare with what the nodes can offer:

```console
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,ALLOCATABLE_CPU:.status.allocatable.cpu
NAME                ALLOCATABLE_CPU
g08-control-plane   12
g08-worker          12
g08-worker2         12
$ kubectl describe node g08-worker | sed -n '/Allocated resources/,/Events/p' | head -6 | sed -E 's/[0-9]+(m|Mi|Gi)? \([0-9]+%\)/<n>/g' | tr -s ' '
Allocated resources:
 (Total limits may be over 100 percent, i.e., overcommitted.)
 Resource Requests Limits
 -------- -------- ------
 cpu <n> <n>
 memory <n> <n>
```

`Allocatable` is what pods may use; scheduling counts **requests**, not actual usage, so a node can be "full" while its CPU is idle. **Fix**: request what the app needs (from `kubectl top` or Prometheus history), add nodes, or let the cluster autoscaler add them ([guide 05](05-scheduling-resources-autoscaling.md)).

```console
$ kubectl -n trouble delete pod toobig --now
pod "toobig" deleted from trouble namespace
```

### 14.6 `Pending`: taints, node selectors and affinity

```console
$ kubectl taint nodes g08-worker2 dedicated=batch:NoSchedule
node/g08-worker2 tainted
```

```yaml
# file: trouble/pinned.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
  namespace: trouble
spec:
  nodeSelector:
    kubernetes.io/hostname: g08-worker2
  containers:
    - name: api
      image: orders-api:guide
```

```console
$ kubectl apply -f trouble/pinned.yaml
pod/pinned created
$ kubectl -n trouble wait pod/pinned --for=jsonpath='{.status.conditions[?(@.type=="PodScheduled")].reason}'=Unschedulable --timeout=60s >/dev/null; kubectl -n trouble events --for pod/pinned -o jsonpath='{range .items[*]}{.message}{"\n"}{end}'
0/3 nodes are available: 1 node(s) didn't match Pod's node affinity/selector, 2 node(s) had untolerated taint(s). preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key
NAME                TAINTS
g08-control-plane   node-role.kubernetes.io/control-plane
g08-worker          <none>
g08-worker2         dedicated
```

**Diagnose.** The message gives one reason per node, from the first filter that rejected it: `g08-worker` does not match the selector, and the two other nodes have taints the pod does not tolerate: `g08-worker2` the new `dedicated` taint, the control plane its usual `control-plane` taint. The node list with taints confirms which is which. ("didn't match Pod's node affinity/selector" covers both `nodeSelector` and `nodeAffinity`.)

**Fix.** Either the pod should run there (add a toleration), or it should not be pinned (remove the selector), or the taint is wrong (remove it). A toleration is a pod spec change, so the pod is recreated:

```yaml
# file: trouble/pinned.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
  namespace: trouble
spec:
  nodeSelector:
    kubernetes.io/hostname: g08-worker2
  tolerations:
    - key: dedicated
      operator: Equal
      value: batch
      effect: NoSchedule
  containers:
    - name: api
      image: orders-api:guide
```

```console
$ kubectl -n trouble delete pod pinned --now >/dev/null; kubectl apply -f trouble/pinned.yaml
pod/pinned created
$ kubectl -n trouble wait pod/pinned --for=condition=Ready --timeout=60s
pod/pinned condition met
$ kubectl -n trouble get pod pinned -o jsonpath='{.spec.nodeName}{"\n"}'
g08-worker2
$ kubectl -n trouble delete pod pinned --now && kubectl taint nodes g08-worker2 dedicated=batch:NoSchedule-
pod "pinned" deleted from trouble namespace
node/g08-worker2 untainted
```

### 14.7 `Pending`: an unbound PersistentVolumeClaim

```yaml
# file: trouble/pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
  namespace: trouble
spec:
  storageClassName: fast-ssd           # does not exist in this cluster
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
---
apiVersion: v1
kind: Pod
metadata:
  name: withdata
  namespace: trouble
spec:
  containers:
    - name: api
      image: orders-api:guide
      volumeMounts:
        - {name: data, mountPath: /data}
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```

```console
$ kubectl apply -f trouble/pvc.yaml
persistentvolumeclaim/data created
pod/withdata created
$ kubectl -n trouble wait pod/withdata --for=jsonpath='{.status.conditions[?(@.type=="PodScheduled")].reason}'=Unschedulable --timeout=60s >/dev/null; kubectl -n trouble get pod,pvc
NAME           READY   STATUS    RESTARTS   AGE
pod/client     1/1     Running   0          <any>
pod/withdata   0/1     Pending   0          <any>

NAME                         STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data   Pending                                      fast-ssd       <unset>                 <any>
$ kubectl -n trouble events --for pod/withdata -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}'
FailedScheduling: 0/3 nodes are available: pod has unbound immediate PersistentVolumeClaims. not found
$ kubectl -n trouble events --for persistentvolumeclaim/data -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}' | sort -u
ProvisioningFailed: storageclass.storage.k8s.io "fast-ssd" not found
$ kubectl get storageclass
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  <any>
```

**Diagnose.** The pod waits for its claim; the claim's events say why it is not bound: the StorageClass does not exist. Other messages you may see on a claim: `waiting for first consumer to be created before binding` (normal for `WaitForFirstConsumer` classes like kind's `standard` until a pod uses the claim), `no persistent volumes available for this claim` (static provisioning, no matching PV), or provisioner errors from the CSI driver (quota, zone).

**Fix.** A claim's `storageClassName` cannot be changed; delete and recreate it with an existing class (or create the class):

```console
$ kubectl -n trouble delete pod withdata --now && kubectl -n trouble delete pvc data
pod "withdata" deleted from trouble namespace
persistentvolumeclaim "data" deleted from trouble namespace
$ sed 's/storageClassName: fast-ssd .*/storageClassName: standard/' trouble/pvc.yaml | kubectl apply -f -
persistentvolumeclaim/data created
pod/withdata created
$ kubectl -n trouble wait pod/withdata --for=condition=Ready --timeout=120s
pod/withdata condition met
$ kubectl -n trouble get pvc data -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,CLASS:.spec.storageClassName
NAME   STATUS   CLASS
data   Bound    standard
$ kubectl -n trouble delete pod withdata --now && kubectl -n trouble delete pvc data
pod "withdata" deleted from trouble namespace
persistentvolumeclaim "data" deleted from trouble namespace
```

### 14.8 Readiness probe failing: a Service with no endpoints

**Symptoms.** The pods are `Running` but `READY 0/1`; callers of the Service get `Connection refused` (or a 503 from an Ingress).

```yaml
# file: trouble/notready.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: trouble
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: api
          image: orders-api:guide
          ports:
            - {name: http, containerPort: 8080}
          readinessProbe:
            httpGet: {path: /ready, port: http}     # the app serves /readyz
            periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: trouble
spec:
  selector: {app: web}
  ports:
    - {name: http, port: 80, targetPort: http}
```

```console
$ kubectl apply -f trouble/notready.yaml
deployment.apps/web created
service/web created
$ until kubectl -n trouble get pod -l app=web -o name | grep -q pod; do sleep 1; done; kubectl -n trouble wait pod -l app=web --for=jsonpath='{.status.phase}'=Running --timeout=60s >/dev/null; kubectl -n trouble get pods -l app=web -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,READY:.status.containerStatuses[0].ready | sed 's/web-[a-z0-9]*-[a-z0-9]*/web-<pod>/'
NAME                   PHASE     READY
web-<pod>   Running   false
web-<pod>   Running   false
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web/ 2>&1
wget: can't connect to remote host (<any>): Connection refused
command terminated with exit code 1
```

**Diagnose.** Follow the chain Service → EndpointSlice → Pod. The EndpointSlice lists the pods, but as **not ready**, so kube-proxy sends traffic to none of them:

```console
$ kubectl -n trouble get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name} ready={.conditions.ready}{"\n"}{end}' | sed 's/web-[a-z0-9]*-[a-z0-9]*/web-<pod>/'
web-<pod> ready=false
web-<pod> ready=false
$ kubectl -n trouble events --types=Warning -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}' | grep Unhealthy | sort -u | head -1
Unhealthy: Readiness probe failed: Get "http://<any>:8080/ready": dial tcp <any>:8080: connect: connection refused
$ kubectl -n trouble exec deploy/web -- wget -qO- 127.0.0.1:8080/ready 2>&1; kubectl -n trouble exec deploy/web -- wget -qO- 127.0.0.1:8080/readyz
wget: server returned error: HTTP/1.0 404 Not Found
command terminated with exit code 1
{"ready": true}
```

The event names the failing probe and the HTTP status; trying the path by hand from inside the pod confirms that `/ready` does not exist and `/readyz` works. (`kubectl get endpoints` still works but is deprecated since 1.33 in favor of EndpointSlices, and prints a warning.)

**Fix.**

```console
$ kubectl -n trouble patch deployment web --type json -p '[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/readyz"}]'
deployment.apps/web patched
$ kubectl -n trouble rollout status deployment/web --timeout=120s
...
deployment "web" successfully rolled out
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web/healthz
{"status": "ok"}
```

The same symptom (Running, 0/1, no traffic) also comes from a readiness check of a dependency that is down, a slow start without a `startupProbe`, or a probe `timeoutSeconds` (default 1 s) shorter than the endpoint's response time under load.

### 14.9 Service selector does not match the pods

**Symptoms.** The pods are `Running` and `1/1`, but the Service refuses connections.

```yaml
# file: trouble/selector.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-typo
  namespace: trouble
spec:
  selector: {app: webb}                 # the pods are labeled app=web
  ports:
    - {name: http, port: 80, targetPort: http}
```

```console
$ kubectl apply -f trouble/selector.yaml
service/web-typo created
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web-typo/healthz 2>&1
wget: can't connect to remote host (<any>): Connection refused
command terminated with exit code 1
$ kubectl -n trouble get endpointslices -l kubernetes.io/service-name=web-typo -o jsonpath='{.items[*].endpoints}{"\n"}'
null
$ kubectl -n trouble get svc web-typo -o wide | cut -c1-90
NAME<any>SELECTOR
web-typo<any>app=webb
$ kubectl -n trouble get pods -l app=webb
No resources found in trouble namespace.
$ kubectl -n trouble get pods --show-labels | sed 's/web-[a-z0-9]*-[a-z0-9]*/web-<pod>/; s/pod-template-hash=[a-z0-9]*/pod-template-hash=<hash>/' | awk '{print $1, $NF}' | sort -u
NAME LABELS
client role=client
web-<pod> app=web,pod-template-hash=<hash>
```

**Diagnose.** The EndpointSlice exists but is empty (`endpoints` is null): the Service selects no pods. Running the Service's selector as a pod query (`-l app=webb`) shows nothing, while the pods' real labels show the typo. An empty endpoint list with *ready* pods always means a selector or namespace mismatch (a Service only selects pods in its own namespace).

**Fix.**

```console
$ kubectl -n trouble patch service web-typo -p '{"spec":{"selector":{"app":"web"}}}'
service/web-typo patched
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web-typo/healthz
{"status": "ok"}
$ kubectl -n trouble delete service web-typo
service "web-typo" deleted from trouble namespace
```

### 14.10 Wrong `port` or `targetPort`

**Symptoms.** Endpoints exist and are ready, but connections time out or are refused.

```yaml
# file: trouble/targetport.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-port
  namespace: trouble
spec:
  selector: {app: web}
  ports:
    - name: http
      port: 80
      targetPort: 80            # the container listens on 8080
```

```console
$ kubectl apply -f trouble/targetport.yaml
service/web-port created
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web-port/healthz 2>&1
wget: <any>
command terminated with exit code 1
$ kubectl -n trouble get endpointslices -l kubernetes.io/service-name=web-port -o jsonpath='{.items[0].ports[0].port} ready={.items[0].endpoints[*].conditions.ready}{"\n"}'
80 ready=true true
$ kubectl -n trouble get pod -l app=web -o jsonpath='{.items[0].spec.containers[0].ports[0].containerPort}{"\n"}'
8080
$ kubectl -n trouble debug -q "$(kubectl -n trouble get pod -l app=web -o name | head -1 | cut -d/ -f2)" --image=busybox:1.37 -c netcheck -- netstat -tln >/dev/null; sleep 3; kubectl -n trouble logs "$(kubectl -n trouble get pod -l app=web -o name | head -1 | cut -d/ -f2)" -c netcheck | grep LISTEN
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN
```

**Diagnose.** The EndpointSlice port is 80 (copied from `targetPort`), but the container declares 8080, and an ephemeral container shows the process listening on 8080 only. Note the symptom: across runs of this very example, the client sometimes got `Connection refused` and sometimes `download timed out` (the output above shows `<any>` for that reason). So do not conclude "network policy" from a timeout alone; check the ports first. A process that listens only on `127.0.0.1` inside the pod looks the same.

**Fix.** Point `targetPort` to the container port. Using the port **name** (`targetPort: http`) avoids this class of bug: the number is defined once, in the pod spec.

```console
$ kubectl -n trouble patch service web-port --type json -p '[{"op":"replace","path":"/spec/ports/0/targetPort","value":"http"}]'
service/web-port patched
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web-port/healthz
{"status": "ok"}
$ kubectl -n trouble delete service web-port
service "web-port" deleted from trouble namespace
```

### 14.11 DNS failures

**Symptoms.** `bad address`, `Name or service not known`, `NXDOMAIN`, or `could not resolve host`, for a Service that exists.

The most common case is not broken DNS but a **wrong name**: a short name only works inside the Service's own namespace.

```console
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://orders-api/healthz 2>&1
wget: bad address 'orders-api'
command terminated with exit code 1
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://orders-api.shop/healthz
{"status": "ok"}
$ kubectl -n trouble exec client -- nslookup orders-api.shop.svc.cluster.local | grep -A1 '^Name:' | sed 's/10\.96\.[0-9.]*/<ip>/'
Name:	orders-api.shop.svc.cluster.local
Address: <ip>
$ kubectl -n trouble exec client -- cat /etc/resolv.conf
search trouble.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

(`wget` uses the C library's resolver, which applies the search list like applications do; busybox `nslookup` handles search domains differently, so give it full names.) The pod's `/etc/resolv.conf` explains it: names are tried with the **search** suffixes `trouble.svc.cluster.local`, `svc.cluster.local`, `cluster.local`, so `orders-api` becomes `orders-api.trouble.svc.cluster.local` (does not exist), while `orders-api.shop` becomes `orders-api.shop.svc.cluster.local` (exists). `ndots:5` means any name with fewer than 5 dots is tried with the search list first, which multiplies DNS queries for external names; a trailing dot (`api.example.com.`) or `dnsConfig.options` avoids it ([guide 03](03-networking.md)).

When **DNS itself** is broken, every lookup fails or times out. Simulate an outage of CoreDNS:

```console
$ kubectl -n kube-system scale deployment coredns --replicas=0
deployment.apps/coredns scaled
$ kubectl -n kube-system wait pod -l k8s-app=kube-dns --for=delete --timeout=60s >/dev/null; kubectl -n trouble exec client -- wget -qO- -T 3 http://orders-api.shop/healthz 2>&1
wget: bad address 'orders-api.shop'
command terminated with exit code 1
```

**Diagnose** in layers: is the DNS Service there and does it have endpoints? Are the CoreDNS pods running, and what do they log? Does the pod reach the DNS Service IP at all (NetworkPolicy, CNI)?

```console
$ kubectl -n kube-system get svc kube-dns -o jsonpath='{.spec.clusterIP}{"\n"}'
10.96.0.10
$ kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns -o jsonpath='{.items[*].endpoints}{"\n"}'
null
$ kubectl -n kube-system get deploy coredns
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
coredns   0/0     0            0           <any>
```

The DNS Service has no endpoints because CoreDNS has no pods. **Fix**, then check the CoreDNS logs for errors (upstream timeouts, loops, `SERVFAIL`):

```console
$ kubectl -n kube-system scale deployment coredns --replicas=2
deployment.apps/coredns scaled
$ kubectl -n kube-system rollout status deployment/coredns --timeout=120s
...
deployment "coredns" successfully rolled out
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://orders-api.shop/healthz
{"status": "ok"}
$ kubectl -n kube-system logs -l k8s-app=kube-dns --tail=2 | grep -c CoreDNS
2
```

The CoreDNS configuration is the `coredns` ConfigMap in `kube-system` (add the `log` plugin to log every query while debugging). Other DNS problems: a NetworkPolicy that blocks egress to port 53 (allow UDP and TCP 53 to `kube-dns`), an upstream resolver on the nodes that does not answer (external names fail, cluster names work), and DNS rate limits in clouds under heavy load (use NodeLocal DNSCache).

### 14.12 A NetworkPolicy blocks traffic

**Symptoms.** Requests **time out** (no answer at all, not "refused"), often right after someone applied a policy. kind's default CNI (kindnet) enforces NetworkPolicies, like Calico and Cilium do; a CNI without policy support silently ignores them ([guide 03](03-networking.md)).

```yaml
# file: trouble/netpol-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: trouble
spec:
  podSelector: {}                # every pod in the namespace
  policyTypes: [Ingress]         # no ingress rules = deny all ingress
```

```console
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web/healthz
{"status": "ok"}
$ kubectl apply -f trouble/netpol-deny.yaml
networkpolicy.networking.k8s.io/default-deny-ingress created
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web/healthz 2>&1
wget: download timed out
command terminated with exit code 1
```

**Diagnose.** A timeout with ready endpoints and a correct port points to the network. List the policies that select the **destination** pods (and, for egress policies, the source pods):

```console
$ kubectl -n trouble get networkpolicy
NAME                   POD-SELECTOR   AGE
default-deny-ingress   <none>         <any>
$ kubectl -n trouble describe networkpolicy default-deny-ingress | sed -n '/Spec:/,$p'
Spec:
  PodSelector:     <none> (Allowing the specific traffic to all pods in this namespace)
  Allowing ingress traffic:
    <none> (Selected pods are isolated for ingress connectivity)
  Not affecting egress traffic
  Policy Types: Ingress
```

Policies are **additive allow-lists**: once any policy selects a pod for ingress, only traffic allowed by some policy gets in. **Fix**: allow what should be allowed, for example the client role to the web pods on the HTTP port:

```yaml
# file: trouble/netpol-allow.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-from-clients
  namespace: trouble
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {role: client}
      ports:
        - {port: 8080, protocol: TCP}   # the pod port, not the Service port
```

```console
$ kubectl apply -f trouble/netpol-allow.yaml
networkpolicy.networking.k8s.io/web-from-clients created
$ kubectl -n trouble exec client -- wget -qO- -T 3 http://web/healthz
{"status": "ok"}
$ kubectl -n trouble delete networkpolicy default-deny-ingress web-from-clients
networkpolicy.networking.k8s.io "default-deny-ingress" deleted from trouble namespace
networkpolicy.networking.k8s.io "web-from-clients" deleted from trouble namespace
```

Note the port: policies see the traffic **after** the Service translated port 80 to the pod's 8080, so the rule must name 8080 (or the port name `http`). Policy debugging is easier with tools that show verdicts: Cilium's Hubble (`hubble observe --verdict DROPPED`) or Calico's flow logs.

### 14.13 Stuck in `Terminating`: finalizers

**Symptoms.** `kubectl delete` hangs, and the object (a pod, a PVC, a namespace, a custom resource) shows `Terminating` forever.

A **finalizer** is a key in `metadata.finalizers`; the API server marks the object for deletion (`deletionTimestamp`) but keeps it until every finalizer has been removed by the controller that owns it ([guide 09](09-extending-kubernetes.md)). If that controller is gone or failing, nothing removes the key.

```yaml
# file: trouble/finalizer.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: stuck
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: guarded
  namespace: stuck
  finalizers:
    - example.com/cleanup-backup       # no controller will ever remove this
data:
  note: "deleted only after a backup controller removes its finalizer"
```

```console
$ kubectl apply -f trouble/finalizer.yaml 2>&1 | grep -v Warning
namespace/stuck created
configmap/guarded created
$ kubectl delete namespace stuck --wait=false
namespace "stuck" deleted
$ kubectl wait namespace/stuck --for=jsonpath='{.status.conditions[?(@.type=="NamespaceFinalizersRemaining")].status}'=True --timeout=60s >/dev/null; kubectl get namespace stuck
NAME    STATUS        AGE
stuck   Terminating   <any>
```

**Diagnose.** The namespace's conditions say exactly what blocks it; then look at the blocking object:

```console
$ kubectl get namespace stuck -o jsonpath='{range .status.conditions[?(@.status=="True")]}{.type}: {.message}{"\n"}{end}'
NamespaceContentRemaining: Some resources are remaining: configmaps. has 1 resource instances
NamespaceFinalizersRemaining: Some content in the namespace has finalizers remaining: example.com/cleanup-backup in 1 resource instances
$ kubectl -n stuck get configmap guarded -o jsonpath='deletionTimestamp={.metadata.deletionTimestamp} finalizers={.metadata.finalizers}{"\n"}' | sed 's/deletionTimestamp=[^ ]*/deletionTimestamp=<time>/'
deletionTimestamp=<time> finalizers=["example.com/cleanup-backup"]
```

**Fix.** First try to fix the owner (start the controller that should do the cleanup), because the finalizer exists to protect something: a backup, a cloud load balancer, a volume. Only if the owner is gone for good, remove the finalizer by hand and accept that its cleanup will not happen:

```console
$ kubectl -n stuck patch configmap guarded --type json -p '[{"op":"remove","path":"/metadata/finalizers"}]'
configmap/guarded patched
$ kubectl wait namespace/stuck --for=delete --timeout=60s
namespace/stuck condition met
```

The same applies to a pod stuck `Terminating` because its node is gone: the kubelet that should confirm the container's death cannot answer. `kubectl delete pod X --force --grace-period=0` removes the API object without that confirmation; for StatefulSet pods this can lead to two copies running if the node comes back, so be sure the node is really dead.

### 14.14 Node `NotReady`

**Symptoms.** A node shows `NotReady`; its pods look `Running` but do not answer, and after a few minutes they are marked `Terminating` and recreated elsewhere. Stop one kind worker to see it (a kind node is a Docker container):

```console
$ kubectl get pods -A -o wide --field-selector spec.nodeName=g08-worker2 --no-headers | wc -l | awk '{print ($1 > 0) ? "pods on g08-worker2: some" : "none"}'
pods on g08-worker2: some
$ docker stop g08-worker2
g08-worker2
$ kubectl wait node/g08-worker2 --for=condition=Ready=Unknown --timeout=180s
node/g08-worker2 condition met
$ kubectl get nodes
NAME                STATUS     ROLES           AGE   VERSION
g08-control-plane   Ready      control-plane   <any>   v1.37.0
g08-worker          Ready      <none>          <any>   v1.37.0
g08-worker2         NotReady   <none>          <any>   v1.37.0
```

**Diagnose.** The node's `Ready` condition is `Unknown`, not `False`: the kubelet stopped reporting, so the control plane does not know what happens on the node. The node lifecycle controller adds **taints** so that nothing new is scheduled there and existing pods start their eviction countdown:

```console
$ kubectl get node g08-worker2 -o jsonpath='{range .status.conditions[?(@.type=="Ready")]}{.status} {.reason}: {.message}{"\n"}{end}'
Unknown NodeStatusUnknown: Kubelet stopped posting node status.
$ kubectl get node g08-worker2 -o jsonpath='{range .spec.taints[*]}{.key}:{.effect}{"\n"}{end}'
node.kubernetes.io/unreachable:NoSchedule
node.kubernetes.io/unreachable:NoExecute
$ kubectl -n shop get pod -l app=orders-api -o jsonpath='{.items[0].spec.tolerations[?(@.key=="node.kubernetes.io/unreachable")]}{"\n"}'
{"effect":"NoExecute","key":"node.kubernetes.io/unreachable","operator":"Exists","tolerationSeconds":300}
```

Every pod gets a default toleration of 300 seconds for `unreachable` and `not-ready` (added by an admission plugin): after five minutes on an unreachable node, its pods are evicted and controllers recreate them elsewhere. Tune `tolerationSeconds` per workload for faster failover. On a real node, the causes are the kubelet stopped or crashing (`systemctl status kubelet`, `journalctl -u kubelet`), the container runtime down, the node out of disk or memory (pressure conditions), the CNI not ready (`NetworkPluginNotReady`), certificate expiry, or the machine simply gone. `kubectl describe node` and `kubectl debug node/...` (if the kubelet still runs) are the starting points.

**Fix.** Bring the node back (here: start the container), or delete the Node object if the machine is gone for good (`kubectl delete node`, after draining what you can):

```console
$ docker start g08-worker2
g08-worker2
$ kubectl wait node/g08-worker2 --for=condition=Ready --timeout=180s
node/g08-worker2 condition met
$ until [ -z "$(kubectl get node g08-worker2 -o jsonpath='{.spec.taints}')" ]; do sleep 1; done; echo "g08-worker2 has no taints"
g08-worker2 has no taints
```

When the kubelet reports again, the node lifecycle controller removes the taints a few seconds later (the loop waits for that), and the node accepts pods again.

---

## 15. Tools: stern, k9s, kubectx and kubens

(The request loop retries until six requests succeed: right after the node restart of section 14.14, connections to pods on that node can fail for a minute or two while its network plugin and kube-proxy pods restart.)

**stern** tails logs from many pods at once, selected by a regular expression on the pod name (or by labels), with a color per pod, and follows new pods as they appear, which `kubectl logs -l` does not. It is a single binary from its GitHub releases (here 1.35.0):

```console
$ kubectl -n shop rollout status deployment/orders-api --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl -n shop exec client -- sh -c 'n=0; while [ $n -lt 6 ]; do wget -qO- -T 3 http://orders-api/ >/dev/null 2>&1 && n=$((n+1)); done; echo "$n requests answered"'
6 requests answered
$ timeout 60 stern -n shop 'orders-api' --since 2m --no-follow --include '"path": "/"' --template '{{.ContainerName}} {{.Message}}{{"\n"}}' 2>/dev/null | sed 's/"ts": "[^"]*"/"ts": "<time>"/' | sort -u
api {"ts": "<time>", "level": "info", "method": "GET", "path": "/", "status": 200}
$ stern --version | head -1
version: 1.35.0
```

Useful flags: `-l app=orders-api` (labels instead of a name pattern), `-A` (all namespaces), `--container api`, `--exclude 'healthz'`, `--since 15m`, `-o json` or `--template` for custom output, `--tail 20`. Without `--no-follow`, stern keeps streaming until you press Ctrl-C.

**k9s** is a terminal UI for Kubernetes: it lists resources live, and single keys show logs (`l`), describe (`d`), shell (`s`), port-forward (`shift-f`), delete, scale, and the related objects. Type `:pods`, `:deploy`, `:events`, `:pulses` to switch views, `/` to filter. It speeds up exactly the loop this guide describes (get → describe → logs → events). It is interactive, so it is **not run** here; this machine has k9s 0.51 installed:

```console
$ k9s version -s | head -1
Version              0.51.0
```

**kubectx** and **kubens** switch the current context and namespace with one short command (`kubectx kind-g08`, `kubens shop`, `kubectx -` for the previous one). They only change your kubeconfig, which the plain commands below do too; they are not installed here (**not run**):

```text
kubectl config get-contexts                         # list contexts (kubectx)
kubectl config use-context kind-g08                 # switch context (kubectx kind-g08)
kubectl config set-context --current --namespace=shop   # default namespace (kubens shop)
kubectl config view --minify -o jsonpath='{..namespace}'   # current namespace
```

Other tools worth knowing: **kubectl plugins via krew** (`kubectl krew install ...`: `neat` to strip noise from YAML, `tree` to show owner hierarchies, `who-can` for RBAC), **Headlamp** and **Lens** (graphical cluster UIs), **kubectl-trace** and **Inspektor Gadget** (eBPF tracing of nodes and pods), **Netshoot** (`nicolaka/netshoot`, an image packed with network debugging tools for ephemeral containers), and **Robusta** or **HolmesGPT** style tools that attach context to alerts.

---

## 16. Legacy you will still see

| Legacy | Status | Use instead |
|---|---|---|
| **Heapster** (the old metrics source for `kubectl top` and HPA) | Retired in 2018 | metrics-server (section 9) |
| `kubectl get componentstatuses` (`cs`) | Deprecated since 1.19; reports wrong data on many clusters | `kubectl get --raw='/readyz?verbose'`, control-plane pod status, Prometheus |
| `kubectl get events` without sorting | Still works; unsorted, harder to read | `kubectl events` (section 4) |
| `kubectl get endpoints` / `Endpoints` objects | Deprecated in 1.33 (a warning is printed) | `kubectl get endpointslices -l kubernetes.io/service-name=S` |
| `kubectl alpha debug`, the `kubectl-debug` plugin, `--copy-to` without ephemeral containers | Ephemeral containers are GA since 1.25 | `kubectl debug` (section 8) |
| Dockershim, `docker ps`/`docker logs` on nodes | Removed in 1.24 | `crictl ps`, `crictl logs`, `kubectl logs` |
| Log files under `/var/lib/docker/containers` with the JSON log driver | Gone with dockershim | CRI log files in `/var/log/pods` (section 5.3) |
| **Promtail** (Loki's agent) | End of life in 2026 | Grafana Alloy, Fluent Bit, Vector, the OpenTelemetry Collector |
| **EFK/ELK** stacks with Fluentd | Still common, heavier | Fluent Bit as the agent; Elasticsearch/OpenSearch or Loki as the store |
| **OpenTracing**, **OpenCensus** | Merged into OpenTelemetry (2019), archived | OpenTelemetry SDKs and the Collector |
| Jaeger agent and Jaeger client libraries | Retired; Jaeger 2 is built on the OpenTelemetry Collector | OTLP from OpenTelemetry SDKs straight to Jaeger or Tempo |
| Prometheus `prometheus.io/scrape` pod annotations | A convention from example configs, not built in; the Prometheus Operator ignores them | `ServiceMonitor` / `PodMonitor` (section 10.2), or a `ScrapeConfig` |
| `prometheus-operator` chart, `prometheus-operator/kube-prometheus` jsonnet | Renamed / alternative | `kube-prometheus-stack` Helm chart |
| Grafana Agent (static/flow mode) | End of life in 2025 | Grafana Alloy |

---

## 17. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Looking at `kubectl logs` of a crash-looping pod | Logs of the new, still starting instance; the error is not there | `kubectl logs --previous`; `describe` for the last state and exit code |
| Restarting or deleting the pod first | The evidence (previous logs, events, node state) is gone | Read `describe`, events and `logs --previous` before acting |
| Waiting a day to investigate | Events have expired (1 hour), logs rotated (10 MiB × 5) | Ship events and logs to a central store; alert early |
| `kubectl logs deploy/x` | Shows **one** pod only | `-l app=x --prefix`, or `stern` |
| `kubectl logs -l ...` with many pods | Only 10 lines per pod, at most 5 streams | `--tail=-1`, `--max-log-requests` |
| `STATUS` column read as pod phase | `CrashLoopBackOff` looks like a phase | It is the waiting reason of a container; check `status.containerStatuses` |
| Exit code 137 assumed to be OOM | Liveness probes and forced kills also give 137 | Check `lastState.terminated.reason` (`OOMKilled` or `Error`) and probe events |
| `kubectl exec` into a distroless image | `executable file not found` | `kubectl debug --target` with a tools image; `--copy-to` for crashing pods |
| `kubectl cp` into a non-root or read-only container | `tar: ... Permission denied`, or `tar` not found | Copy to a writable volume (`/tmp`, `emptyDir`); use an ephemeral container |
| Ephemeral containers expected to disappear | They stay in the pod spec until the pod is deleted | Delete or replace the pod after debugging |
| `kubectl debug --copy-to` left running | The copy keeps the labels and receives Service traffic | Delete the copy; change labels with `--set-image` / edits if needed |
| `localhost` inside containers | `Connection refused` because `localhost` is `::1` and the app listens on IPv4 | Use `127.0.0.1`, or make the app listen on both |
| ServiceMonitor not picked up | Target missing in Prometheus | Selector matches **Service** labels, port **name**, Prometheus `serviceMonitorSelector`/namespace selector |
| High-cardinality metric labels (user ID, URL with IDs) | Prometheus memory explodes, queries slow | Bounded label values only; IDs go to logs and traces |
| `rate()` forgotten on counters | Graphs only go up, resets look like drops | `rate()`/`increase()` before `sum` |
| Alerts on causes (CPU high) instead of symptoms | Noise, ignored pages | Alert on error rate, latency, saturation that users feel; add runbooks |
| Liveness probe checks dependencies | A database outage restarts every pod | Liveness = process health only; readiness = can serve |
| Short names across namespaces | DNS `NXDOMAIN` / `bad address` | Use `service.namespace` (or the full `service.namespace.svc.cluster.local`) |
| Service `targetPort` as a number | Breaks when the container port changes | Name container ports and use `targetPort: http` |
| NetworkPolicy port set to the Service port | Allowed traffic still blocked | Policies see pod ports (after Service translation) |
| Removing finalizers by reflex | Cloud resources, volumes or backups leak | Fix or restart the owning controller first; remove by hand only if it is gone |
| `--force --grace-period=0` on StatefulSet pods of an unreachable node | Two pods with the same identity when the node returns | Be sure the node is dead (or fenced) first |
| Port-forwards and `kubectl top` used as monitoring | No history, no alerts | metrics-server for autoscaling, Prometheus for monitoring |

---

## 18. Cheat sheet

```bash
# ---------- First minute ----------
kubectl get pods -o wide [-A]                     # STATUS, RESTARTS, NODE
kubectl describe pod POD                          # State / Last State / Exit Code / Events
kubectl events [-A] [--for pod/POD] [--types=Warning] [-w]
kubectl logs POD [-c C] [--previous] [-f] [--since=10m] [--tail=50] [--timestamps]
kubectl logs -l app=X --prefix --all-containers --max-log-requests=10
kubectl get pod POD -o jsonpath='{.status.containerStatuses[*].lastState}'
kubectl wait pod/POD --for=condition=Ready --timeout=60s

# ---------- Inside ----------
kubectl exec POD [-c C] -- sh -c 'cmd'            # -it for a shell
kubectl port-forward svc/S 8080:80                # local 8080 -> service port 80 (one pod)
kubectl cp POD:/path ./local ; kubectl cp ./local POD:/tmp/x     # needs tar in the image
kubectl debug POD -it --image=busybox:1.37 --target=C -- sh       # ephemeral container
kubectl debug POD -it --copy-to=POD-dbg --container=C -- sh       # debug a copy (crash loops)
kubectl debug POD --copy-to=POD-dbg --set-image='*=busybox:1.37'
kubectl debug node/NODE -it --image=busybox:1.37 --profile=sysadmin -- chroot /host sh

# ---------- Network ----------
kubectl get svc S -o wide                          # selector
kubectl get endpointslices -l kubernetes.io/service-name=S -o wide
kubectl run tmp --rm -it --image=busybox:1.37 -- sh  # wget -qO- -T 3 http://S.NS/ ; nslookup S.NS
kubectl get networkpolicy -A ; kubectl -n kube-system logs -l k8s-app=kube-dns

# ---------- Scheduling and nodes ----------
kubectl get nodes -o wide ; kubectl describe node N   # conditions, taints, allocated resources
kubectl get pvc,pv,storageclass
kubectl taint nodes N key=value:NoSchedule[-]
kubectl get --raw='/readyz?verbose'

# ---------- Resources ----------
kubectl top nodes ; kubectl top pods -A --sort-by=memory ; kubectl top pod P --containers

# ---------- Prometheus / Loki APIs (through port-forward) ----------
curl -sG localhost:9090/api/v1/query --data-urlencode 'query=sum by (code) (rate(x_total[5m]))'
curl -s  localhost:9090/api/v1/targets ; curl -s localhost:9090/api/v1/alerts
curl -s  localhost:9093/api/v2/alerts               # Alertmanager
curl -sG localhost:3100/loki/api/v1/query_range --data-urlencode 'query={namespace="shop"} |= "error"'

# ---------- Stuck objects ----------
kubectl get ns NS -o jsonpath='{.status.conditions}'
kubectl patch KIND NAME --type json -p '[{"op":"remove","path":"/metadata/finalizers"}]'   # last resort
kubectl delete pod P --force --grace-period=0      # last resort, node really gone

# ---------- Exit codes ----------
# 1 app error | 126/127 not executable/not found | 128 StartError | 137 SIGKILL (OOMKilled?) | 139 segfault | 143 SIGTERM
```

---

## 19. Cleaning up

```console
$ kind delete cluster --name g08
Deleting cluster "g08" ...
Deleted nodes: <any>
```

---

## 20. Official references

- Debugging applications: https://kubernetes.io/docs/tasks/debug/debug-application/ ; pods: https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/ ; Services: https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/ ; running pods: https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/
- Debugging clusters: https://kubernetes.io/docs/tasks/debug/debug-cluster/ ; node debugging with kubectl: https://kubernetes.io/docs/tasks/debug/debug-cluster/kubectl-node-debug/
- Ephemeral containers: https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/
- Pod lifecycle, container states, restart back-off: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- Logging architecture and log rotation: https://kubernetes.io/docs/concepts/cluster-administration/logging/
- Events (`kubectl events`): https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/
- `kubectl debug`: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/
- Resource metrics pipeline and metrics-server: https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/ , https://github.com/kubernetes-sigs/metrics-server
- DNS debugging: https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- API server health endpoints: https://kubernetes.io/docs/reference/using-api/health-checks/
- Taints and node conditions, eviction: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/ , https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/
- Finalizers: https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/
- Prometheus: https://prometheus.io/docs/ ; PromQL: https://prometheus.io/docs/prometheus/latest/querying/basics/ ; alerting rules: https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ ; HTTP API: https://prometheus.io/docs/prometheus/latest/querying/api/
- Prometheus Operator: https://prometheus-operator.dev/ ; kube-prometheus-stack chart: https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
- Alertmanager: https://prometheus.io/docs/alerting/latest/alertmanager/
- Grafana: https://grafana.com/docs/grafana/latest/ ; dashboards provisioning sidecar: https://github.com/grafana/helm-charts/tree/main/charts/grafana
- Loki: https://grafana.com/docs/loki/latest/ ; LogQL: https://grafana.com/docs/loki/latest/query/
- Fluent Bit: https://docs.fluentbit.io/ ; Kubernetes filter: https://docs.fluentbit.io/manual/pipeline/filters/kubernetes ; Loki output: https://docs.fluentbit.io/manual/pipeline/outputs/loki
- OpenTelemetry: https://opentelemetry.io/docs/ ; Collector: https://opentelemetry.io/docs/collector/ ; OTLP: https://opentelemetry.io/docs/specs/otlp/ ; Operator and auto-instrumentation: https://opentelemetry.io/docs/platforms/kubernetes/operator/
- stern: https://github.com/stern/stern ; k9s: https://k9scli.io/ ; kubectx/kubens: https://github.com/ahmetb/kubectx ; krew: https://krew.sigs.k8s.io/
- Google SRE book, monitoring distributed systems (the four golden signals): https://sre.google/sre-book/monitoring-distributed-systems/
