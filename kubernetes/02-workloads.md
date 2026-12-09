# Workloads

A *workload* is an application running on Kubernetes. Whatever the application, it runs in **Pods**, and Pods are almost always created by a **controller** that keeps the right number of the right Pods alive: a Deployment for stateless services, a StatefulSet for things with identity and storage, a DaemonSet for one Pod per node, a Job for work that finishes, a CronJob for work on a schedule. This guide covers Pods in depth (every important field, multi-container Pods, init containers, native sidecars, probes, lifecycle hooks, restart policies, termination and SIGTERM), then each controller in depth, graceful shutdown end to end, in-place Pod resize, and finally the first deployment of the orders system: an `orders-api` web service and a `shipping` worker, built as images on your machine and loaded into kind.

The basics (the architecture, the declarative model, `kubectl`, labels and selectors) are in [Concepts and your first cluster](01-concepts-and-first-cluster.md). Services and DNS, which connect workloads, are in [Networking](03-networking.md); ConfigMaps, Secrets and volumes in [Configuration and storage](04-configuration-and-storage.md); CPU and memory requests and limits, autoscaling and PodDisruptionBudgets in [Scheduling, resources and autoscaling](05-scheduling-resources-autoscaling.md); security contexts in [Security](06-security.md); `kubectl debug` and troubleshooting in [Observability and troubleshooting](08-observability-and-troubleshooting.md).

> **Every example was run.** Each manifest or file starts with a `# file:` comment. The `console` blocks show the real commands and their real output, produced on Linux with Docker 29.9, kind 0.33 (node image `kindest/node:v1.37.0`) and `kubectl` 1.37.3, against a three-node kind cluster called `g02`. Kubernetes output is full of things that change on every run: ages, random name suffixes, IP addresses, timestamps. In the outputs, `<any>` marks such a spot, and a line `...` stands for lines that were left out. Every block starts with `kubectl config use-context kind-g02`: harmless if you have only one cluster, and it makes sure you talk to the right one if you have several. Waiting is always done with `kubectl wait` or `kubectl rollout status`, never with a fixed `sleep`.

Versions (December 2026): Kubernetes 1.37.0, `kubectl` 1.37.3, kind 0.33.0. Images: `busybox:1.37.0`, `nginx:1.29-alpine`, `nginx:1.30-alpine`, `python:3.14-alpine` (base of the orders images), `hashicorp/http-echo:1.0.0`. Feature status in 1.37, checked on the running cluster ([guide 01](01-concepts-and-first-cluster.md) shows how): native sidecar containers stable since 1.33; in-place Pod resize stable since 1.35; Job pod failure policy stable since 1.31, backoff limit per index and success policy stable since 1.33, pod replacement policy stable since 1.34; container restart rules beta (on by default) since 1.35.

## Table of Contents

1. [Workloads at a glance](#1-workloads-at-a-glance)
2. [The cluster for this guide](#2-the-cluster-for-this-guide)
3. [Pods: the smallest unit](#3-pods-the-smallest-unit)
4. [Commands, arguments and environment](#4-commands-arguments-and-environment)
5. [Pod lifecycle: phases, conditions, container states](#5-pod-lifecycle-phases-conditions-container-states)
6. [Restart policies and container restart rules](#6-restart-policies-and-container-restart-rules)
7. [Multi-container Pods](#7-multi-container-pods)
8. [Init containers](#8-init-containers)
9. [Native sidecar containers](#9-native-sidecar-containers)
10. [Probes: liveness, readiness, startup](#10-probes-liveness-readiness-startup)
11. [Lifecycle hooks: postStart and preStop](#11-lifecycle-hooks-poststart-and-prestop)
12. [Termination, SIGTERM and the grace period](#12-termination-sigterm-and-the-grace-period)
13. [Ephemeral containers](#13-ephemeral-containers)
14. [ReplicaSets](#14-replicasets)
15. [Deployments](#15-deployments)
16. [Rolling updates: maxSurge and maxUnavailable](#16-rolling-updates-maxsurge-and-maxunavailable)
17. [Managing rollouts: status, history, undo, pause, resume](#17-managing-rollouts-status-history-undo-pause-resume)
18. [Recreate, minReadySeconds and progressDeadlineSeconds](#18-recreate-minreadyseconds-and-progressdeadlineseconds)
19. [StatefulSets](#19-statefulsets)
20. [DaemonSets](#20-daemonsets)
21. [Jobs](#21-jobs)
22. [CronJobs](#22-cronjobs)
23. [Graceful shutdown end to end](#23-graceful-shutdown-end-to-end)
24. [In-place Pod resize](#24-in-place-pod-resize)
25. [The orders system: first deployment](#25-the-orders-system-first-deployment)
26. [Legacy you will still see](#26-legacy-you-will-still-see)
27. [Common pitfalls](#27-common-pitfalls)
28. [Cheat sheet](#28-cheat-sheet)
29. [Official references](#29-official-references)

---

## 1. Workloads at a glance

| Kind | API | Use it for | Pods are… | Key guarantee |
|---|---|---|---|---|
| **Pod** | `v1` | Almost never directly; it is the building block | — | Containers that share a network and volumes, scheduled together |
| **ReplicaSet** | `apps/v1` | Not directly; Deployments manage them | Interchangeable | N copies of one Pod template |
| **Deployment** | `apps/v1` | Stateless services: web apps, APIs, workers | Interchangeable, random names | N copies, rolling updates, rollbacks |
| **StatefulSet** | `apps/v1` | Databases, brokers, anything clustered with identity | Numbered `name-0`, `name-1`… with their own disks | Stable names, stable storage, ordered operations |
| **DaemonSet** | `apps/v1` | Node agents: log shippers, monitoring, CNI, storage drivers | One per (selected) node | Exactly one Pod on each eligible node |
| **Job** | `batch/v1` | Work that finishes: migrations, batch processing, tests | Run to completion | N successful completions, with retries |
| **CronJob** | `batch/v1` | Work on a schedule: reports, cleanups, backups | Created by Jobs | A Job at each scheduled time |

How to choose:

```text
Does it finish?
 ├─ yes ─ on a schedule? ── yes → CronJob
 │                      └── no  → Job
 └─ no ── one per node? ── yes → DaemonSet
                       └── no ── needs a stable name or its own disk per replica? ── yes → StatefulSet
                                                                                └── no  → Deployment
```

Every controller follows the pattern of [guide 01](01-concepts-and-first-cluster.md): it has a **selector**, a **Pod template**, and a reconciliation loop that creates and deletes Pods to match. So everything in sections 3–13 about Pods applies to the Pods of every controller.

## 2. The cluster for this guide

One control-plane node and two workers, so that spreading, DaemonSets and StatefulSets have more than one node to use:

```yaml
# file: kind-g02.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g02
nodes:
- role: control-plane
- role: worker
- role: worker
```

```console
$ kind create cluster --config kind-g02.yaml --wait 120s > /dev/null 2>&1; echo "exit $?"
exit 0
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl wait --for=condition=Ready nodes --all --timeout=120s
node/g02-control-plane condition met
node/g02-worker condition met
node/g02-worker2 condition met
```

Pre-load the public images used in this guide into the nodes, so that no example waits for a download (and Docker Hub's rate limit is not hit). As [guide 01](01-concepts-and-first-cluster.md) explains, with Docker's containerd image store you export your own platform with `docker save --platform` and load the archive:

```console
$ docker pull -q busybox:1.37.0 && docker pull -q nginx:1.29-alpine && docker pull -q nginx:1.30-alpine && docker pull -q python:3.14-alpine && docker pull -q hashicorp/http-echo:1.0.0
docker.io/library/busybox:1.37.0
docker.io/library/nginx:1.29-alpine
docker.io/library/nginx:1.30-alpine
docker.io/library/python:3.14-alpine
docker.io/hashicorp/http-echo:1.0.0
$ docker save --platform linux/amd64 -o images.tar busybox:1.37.0 nginx:1.29-alpine nginx:1.30-alpine python:3.14-alpine hashicorp/http-echo:1.0.0 && kind load image-archive images.tar --name g02 && rm images.tar
```

## 3. Pods: the smallest unit

A **Pod** is a group of one or more containers that are always scheduled together on the same node and share:

- one **network namespace**: one IP address, one set of ports; containers talk to each other over `localhost`;
- **volumes** declared in the Pod, mounted into any of its containers;
- optionally the **process namespace** (`shareProcessNamespace: true`);
- a **lifecycle**: the Pod is created, scheduled, runs and is deleted as a unit.

Most Pods have exactly one application container. Additional containers are for helpers that must live and die with the application ([section 7](#7-multi-container-pods)). A Pod is **not** "a VM with several services": run two independent services in two Pods (two Deployments) so they can scale, update and fail separately.

The smallest useful Pod:

```yaml
# file: pods/minimal.yaml
apiVersion: v1
kind: Pod
metadata:
  name: minimal
  labels:
    app: minimal
spec:
  containers:
  - name: web                    # unique within the Pod; used by logs/exec -c
    image: nginx:1.30-alpine     # always pin a tag (or a digest)
    ports:
    - containerPort: 80          # informational, but used by named ports and tools
      name: http
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f pods/minimal.yaml
pod/minimal created
$ kubectl wait --for=condition=Ready pod/minimal --timeout=60s
pod/minimal condition met
$ kubectl get pod minimal -o wide
NAME<any>READY   STATUS    RESTARTS   AGE<any>IP<any>NODE<any>NOMINATED NODE   READINESS GATES
minimal   1/1     Running   0          <any>   <any>   <any>   <none>           <none>
```

### What the API server filled in

You wrote seven lines of spec; the stored Pod has many more, because the API server adds **defaults** and admission plugins add more (a ServiceAccount token volume, tolerations, the scheduler name). Knowing the defaults explains a lot of behaviour:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl get pod minimal -o jsonpath='restartPolicy={.spec.restartPolicy}{"\n"}dnsPolicy={.spec.dnsPolicy}{"\n"}schedulerName={.spec.schedulerName}{"\n"}terminationGracePeriodSeconds={.spec.terminationGracePeriodSeconds}{"\n"}serviceAccountName={.spec.serviceAccountName}{"\n"}enableServiceLinks={.spec.enableServiceLinks}{"\n"}priority={.spec.priority}{"\n"}'
restartPolicy=Always
dnsPolicy=ClusterFirst
schedulerName=default-scheduler
terminationGracePeriodSeconds=30
serviceAccountName=default
enableServiceLinks=true
priority=0
$ kubectl get pod minimal -o jsonpath='imagePullPolicy={.spec.containers[0].imagePullPolicy}{"\n"}terminationMessagePath={.spec.containers[0].terminationMessagePath}{"\n"}terminationMessagePolicy={.spec.containers[0].terminationMessagePolicy}{"\n"}'
imagePullPolicy=IfNotPresent
terminationMessagePath=/dev/termination-log
terminationMessagePolicy=File
$ kubectl get pod minimal -o jsonpath='{range .spec.tolerations[*]}{.key} {.effect} {.tolerationSeconds}{"\n"}{end}'
node.kubernetes.io/not-ready NoExecute 300
node.kubernetes.io/unreachable NoExecute 300
$ kubectl get pod minimal -o jsonpath='{.spec.volumes[0].name}{" -> "}{.spec.containers[0].volumeMounts[0].mountPath}{"\n"}'
kube-api-access-<any> -> /var/run/secrets/kubernetes.io/serviceaccount
```

- `restartPolicy: Always`: containers are restarted whenever they exit ([section 6](#6-restart-policies-and-container-restart-rules)).
- `dnsPolicy: ClusterFirst`: the Pod resolves names through cluster DNS ([guide 03](03-networking.md)).
- `terminationGracePeriodSeconds: 30`: how long shutdown may take ([section 12](#12-termination-sigterm-and-the-grace-period)).
- `imagePullPolicy: IfNotPresent` because the tag is not `latest`. With `:latest` or no tag, the default is `Always`.
- The two **tolerations** with 300 seconds are why Pods on a dead node are only replaced after five minutes ([guide 05](05-scheduling-resources-autoscaling.md)).
- The projected **ServiceAccount token** volume lets the Pod call the API server ([guide 06](06-security.md)).
- `enableServiceLinks: true` injects environment variables for every Service in the namespace (`MY_SERVICE_HOST`, `MY_SERVICE_PORT`), a Docker-links legacy that can slow down startup in namespaces with many Services. Set it to `false` unless you need it.

### A tour of the Pod spec

The fields you will use, grouped. `kubectl explain pod.spec.<field>` gives the full documentation of each one.

| Field | Purpose | Where |
|---|---|---|
| `containers[]` | The application containers (at least one) | here |
| `initContainers[]` | Run to completion before the app containers; or native sidecars with `restartPolicy: Always` | [8](#8-init-containers), [9](#9-native-sidecar-containers) |
| `ephemeralContainers[]` | Debug containers added to a running Pod | [13](#13-ephemeral-containers), [guide 08](08-observability-and-troubleshooting.md) |
| `restartPolicy` | `Always`, `OnFailure`, `Never` | [6](#6-restart-policies-and-container-restart-rules) |
| `terminationGracePeriodSeconds` | Seconds between SIGTERM and SIGKILL | [12](#12-termination-sigterm-and-the-grace-period) |
| `activeDeadlineSeconds` | Maximum lifetime of the Pod; then it is killed and marked `Failed` | [12](#12-termination-sigterm-and-the-grace-period) |
| `volumes[]` | Volumes the containers can mount | [guide 04](04-configuration-and-storage.md) |
| `nodeSelector`, `affinity`, `tolerations`, `topologySpreadConstraints`, `priorityClassName`, `nodeName` | Where the Pod may run | [guide 05](05-scheduling-resources-autoscaling.md) |
| `resources` (Pod level) | CPU/memory for the whole Pod (beta) | [guide 05](05-scheduling-resources-autoscaling.md) |
| `securityContext`, `serviceAccountName`, `automountServiceAccountToken` | Identity and privileges | [guide 06](06-security.md) |
| `hostname`, `subdomain`, `dnsPolicy`, `dnsConfig`, `hostAliases`, `hostNetwork` | Names and network | [guide 03](03-networking.md) |
| `shareProcessNamespace` | Containers see each other's processes | [7](#7-multi-container-pods) |
| `imagePullSecrets` | Credentials for private registries | [guide 04](04-configuration-and-storage.md) |
| `readinessGates` | Extra conditions that must be true for `Ready` | [5](#5-pod-lifecycle-phases-conditions-container-states) |

And on each **container**:

| Field | Purpose | Where |
|---|---|---|
| `name`, `image`, `imagePullPolicy` | What to run | here |
| `command`, `args`, `workingDir` | How to start it | [4](#4-commands-arguments-and-environment) |
| `env`, `envFrom` | Environment variables | [4](#4-commands-arguments-and-environment), [guide 04](04-configuration-and-storage.md) |
| `ports[]` | Documented ports, can be named | here, [guide 03](03-networking.md) |
| `resources`, `resizePolicy` | Requests, limits, in-place resize behaviour | [24](#24-in-place-pod-resize), [guide 05](05-scheduling-resources-autoscaling.md) |
| `livenessProbe`, `readinessProbe`, `startupProbe` | Health checks | [10](#10-probes-liveness-readiness-startup) |
| `lifecycle.postStart`, `lifecycle.preStop` | Hooks | [11](#11-lifecycle-hooks-poststart-and-prestop) |
| `restartPolicy`, `restartPolicyRules` | Per-container restart behaviour (sidecars, restart rules) | [6](#6-restart-policies-and-container-restart-rules), [9](#9-native-sidecar-containers) |
| `volumeMounts[]` | Where volumes appear | [7](#7-multi-container-pods), [guide 04](04-configuration-and-storage.md) |
| `securityContext` | User, capabilities, read-only root filesystem | [guide 06](06-security.md) |
| `terminationMessagePath`, `terminationMessagePolicy` | Where the container writes its "last words" | [5](#5-pod-lifecycle-phases-conditions-container-states) |
| `stdin`, `tty` | For interactive containers | |

### Pods are (mostly) immutable

Once created, most of a Pod's spec cannot change. You can change the image of a container, `activeDeadlineSeconds`, tolerations (add only), labels and annotations, and resources through the `resize` subresource ([section 24](#24-in-place-pod-resize)). Everything else requires a new Pod, which is one more reason to let controllers create Pods for you:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch pod minimal -p '{"spec":{"containers":[{"name":"web","ports":[{"containerPort":8080}]}]}}' 2>&1 | head -1 | cut -c1-120
The Pod "minimal" is invalid: spec: Forbidden: pod updates may not change fields other than `spec.containers[*].image`,`
$ kubectl set image pod/minimal web=nginx:1.29-alpine
pod/minimal image updated
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].image}'=docker.io/library/nginx:1.29-alpine pod/minimal --timeout=60s
pod/minimal condition met
$ kubectl get pod minimal -o jsonpath='restarts={.status.containerStatuses[0].restartCount}{"\n"}'
restarts=1
$ kubectl delete pod minimal
pod "minimal" deleted from default namespace
```

Changing the image restarted the container in place (same Pod, `restartCount` 1). A controller would instead create a new Pod, which is safer: it can be scheduled elsewhere and checked by probes before the old one goes away.

## 4. Commands, arguments and environment

### command and args versus ENTRYPOINT and CMD

A container image defines a default **ENTRYPOINT** (the program) and **CMD** (its default arguments). In Kubernetes, `command` replaces the ENTRYPOINT and `args` replaces the CMD:

| `command` | `args` | What runs |
|---|---|---|
| not set | not set | ENTRYPOINT + CMD of the image |
| not set | set | ENTRYPOINT + your `args` |
| set | not set | your `command` only (CMD is ignored!) |
| set | set | your `command` + your `args` |

The nginx image is a good example: its ENTRYPOINT is a script that prepares configuration and then runs its arguments, and its CMD is `nginx -g "daemon off;"`:

```console
$ docker image inspect nginx:1.30-alpine --format 'ENTRYPOINT={{json .Config.Entrypoint}} CMD={{json .Config.Cmd}}'
ENTRYPOINT=["/docker-entrypoint.sh"] CMD=["nginx","-g","daemon off;"]
```

```yaml
# file: pods/command-args.yaml
apiVersion: v1
kind: Pod
metadata:
  name: args-only
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: nginx:1.30-alpine
    args: ["nginx", "-v"]               # ENTRYPOINT script still runs, then "nginx -v"
---
apiVersion: v1
kind: Pod
metadata:
  name: command-only
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: nginx:1.30-alpine
    command: ["nginx", "-v"]            # the entrypoint script is skipped
---
apiVersion: v1
kind: Pod
metadata:
  name: shell-form
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c"]               # a shell, for pipes, variables and &&
    args:
    - |
      echo "running as PID $$$$ in $(pwd)"
      echo "args are passed as a list, so no quoting problems" | tr a-z A-Z
    workingDir: /tmp
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f pods/command-args.yaml
pod/args-only created
pod/command-only created
pod/shell-form created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/args-only pod/command-only pod/shell-form --timeout=60s
pod/args-only condition met
pod/command-only condition met
pod/shell-form condition met
$ kubectl logs args-only
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
nginx version: nginx/1.30.8
$ kubectl logs command-only
nginx version: nginx/1.30.<any>
$ kubectl logs shell-form
running as PID 1 in /tmp
ARGS ARE PASSED AS A LIST, SO NO QUOTING PROBLEMS
$ kubectl delete -f pods/command-args.yaml
pod "args-only" deleted from default namespace
pod "command-only" deleted from default namespace
pod "shell-form" deleted from default namespace
```

`args-only` went through the image's entrypoint script (which printed its own messages), `command-only` bypassed it.

Look at the shell script: it says `$$$$` where a shell script would say `$$` (the shell's PID). Kubernetes expands `$(VAR)` references in `command` and `args` itself, *before* the shell runs, and `$$` is its escape for a literal `$`. So `$$$$` reaches the shell as `$$`. A plain `$$` would reach it as a lone `$`, and the line would print `running as PID $`. `$(pwd)` survived unchanged only because there is no environment variable called `pwd`; Kubernetes leaves unknown references alone. Remember: setting only `command` drops the image's CMD, a common surprise. The `sh -c` form runs your script as **PID 1**, which matters for signals ([section 12](#12-termination-sigterm-and-the-grace-period)).

### Environment variables

```yaml
# file: pods/env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-demo
  labels:
    app: env-demo
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "env | grep -E '^(GREETING|PORT|DEBUG|POD_|NODE_|MEM_|URL|LITERAL)' | sort"]
    resources:
      limits:
        memory: 64Mi
    env:
    - name: GREETING
      value: hello                       # a plain string
    - name: PORT
      value: "8080"                      # quoted: env values must be strings
    - name: DEBUG
      value: "true"
    - name: POD_NAME                     # the downward API: facts about the Pod
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_NAMESPACE
      valueFrom:
        fieldRef:
          fieldPath: metadata.namespace
    - name: POD_IP
      valueFrom:
        fieldRef:
          fieldPath: status.podIP
    - name: NODE_NAME
      valueFrom:
        fieldRef:
          fieldPath: spec.nodeName
    - name: POD_APP_LABEL
      valueFrom:
        fieldRef:
          fieldPath: metadata.labels['app']
    - name: MEM_LIMIT_MI                 # a resource value, in a chosen unit
      valueFrom:
        resourceFieldRef:
          containerName: main
          resource: limits.memory
          divisor: 1Mi
    - name: URL
      value: "http://$(POD_IP):$(PORT)/" # $(VAR) refers to variables defined ABOVE
    - name: LITERAL
      value: "$$(PORT) stays literal"    # $$ escapes
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f pods/env.yaml
pod/env-demo created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/env-demo --timeout=60s
pod/env-demo condition met
$ kubectl logs env-demo
DEBUG=true
GREETING=hello
LITERAL=$(PORT) stays literal
MEM_LIMIT_MI=64
NODE_NAME=g02-worker<any>
POD_APP_LABEL=env-demo
POD_IP=<any>
POD_NAME=env-demo
POD_NAMESPACE=default
PORT=8080
URL=http://<any>:8080/
$ kubectl delete pod env-demo
pod "env-demo" deleted from default namespace
```

Points to remember:

- **`$(VAR)` expansion** is done by Kubernetes, in `env` values, `command` and `args`, and only for variables defined *earlier* in the list (or by `envFrom`). Undefined references are left as they are. `$$` produces a literal `$`. This is not shell expansion: `${VAR}` and `$VAR` are *not* expanded by Kubernetes (but a shell in `sh -c` will expand them at run time).
- The **downward API** (`fieldRef`, `resourceFieldRef`) exposes the Pod's name, namespace, UID, IP, node name, ServiceAccount, labels, annotations and resource requests/limits. It is also available as files in a volume ([guide 04](04-configuration-and-storage.md)), which unlike environment variables can reflect label changes.
- **`envFrom`** imports every key of a ConfigMap or Secret as variables, and **`valueFrom.configMapKeyRef` / `secretKeyRef`** picks single keys ([guide 04](04-configuration-and-storage.md)). Since 1.34 environment variables can also be read from a file produced by an init container (`fileKeyRef`, beta in 1.35, feature gate `EnvFiles`).
- Environment variables are fixed when the container starts. Changing a ConfigMap does not change the variables of running containers; a rollout does.

## 5. Pod lifecycle: phases, conditions, container states

A Pod's `status` describes it at three levels.

**Phase** (`status.phase`), a one-word summary:

| Phase | Meaning |
|---|---|
| `Pending` | Accepted, but not all containers are running yet: waiting to be scheduled, pulling images, running init containers |
| `Running` | Bound to a node, all containers created, at least one running (or restarting) |
| `Succeeded` | All containers exited with code 0 and will not be restarted |
| `Failed` | All containers have exited and at least one failed (non-zero exit, or killed by the system) |
| `Unknown` | The node stopped reporting |

**Conditions** (`status.conditions`), each `True`, `False` or `Unknown`, set in roughly this order:

| Condition | True when |
|---|---|
| `PodScheduled` | A node was chosen |
| `PodReadyToStartContainers` | Sandbox and network are ready, volumes mounted (stable since 1.37) |
| `Initialized` | All init containers completed (or native sidecars started) |
| `ContainersReady` | All containers pass their readiness probes |
| `Ready` | `ContainersReady` plus any `readinessGates`: the Pod can receive Service traffic |
| `DisruptionTarget` | The Pod is about to be terminated by preemption, eviction or garbage collection |
| `PodResizePending`, `PodResizeInProgress` | An in-place resize is waiting or being applied ([section 24](#24-in-place-pod-resize)) |

**Container states** (`status.containerStatuses[].state`), exactly one of:

- `waiting` with a `reason`: `ContainerCreating`, `PodInitializing`, `ErrImagePull`, `ImagePullBackOff`, `CrashLoopBackOff`, `CreateContainerConfigError`…
- `running` with `startedAt`;
- `terminated` with `exitCode`, `reason` (`Completed`, `Error`, `OOMKilled`, `ContainerCannotRun`…), `startedAt`, `finishedAt`, and an optional `message`.

`lastState` holds the previous instance's terminated state after a restart, and `restartCount` counts restarts. The `STATUS` column of `kubectl get pods` is **not** the phase: it is computed by `kubectl` from all of the above, which is why it can show `CrashLoopBackOff`, `Init:1/2`, `Completed`, `Error` or `Terminating`, none of which is a phase.

A Pod that succeeds, one that fails with a message, and one that cannot pull its image:

```yaml
# file: lifecycle/states.yaml
apiVersion: v1
kind: Pod
metadata:
  name: succeeds
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo working; sleep 1"]
---
apiVersion: v1
kind: Pod
metadata:
  name: fails
spec:
  restartPolicy: Never
  containers:
  - name: main
    image: busybox:1.37.0
    # The termination message: last words for whoever looks at the Pod status.
    command: ["sh", "-c", "echo 'database unreachable' > /dev/termination-log; exit 3"]
---
apiVersion: v1
kind: Pod
metadata:
  name: bad-image
spec:
  containers:
  - name: main
    image: busybox:0.0.0-does-not-exist
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f lifecycle/states.yaml
pod/succeeds created
pod/fails created
pod/bad-image created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/succeeds --timeout=60s
pod/succeeds condition met
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/fails --timeout=60s
pod/fails condition met
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ImagePullBackOff pod/bad-image --timeout=90s
pod/bad-image condition met
$ kubectl get pods succeeds fails bad-image
NAME<any>READY   STATUS             RESTARTS   AGE
succeeds    0/1     Completed          0          <any>
fails       0/1     Error              0          <any>
bad-image   0/1     ImagePullBackOff   0          <any>
$ kubectl get pod fails -o jsonpath='phase={.status.phase} exitCode={.status.containerStatuses[0].state.terminated.exitCode} reason={.status.containerStatuses[0].state.terminated.reason} message={.status.containerStatuses[0].state.terminated.message}'
phase=Failed exitCode=3 reason=Error message=database unreachable
$ kubectl get pod succeeds -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
PodReadyToStartContainers=False PodSandboxNotReady
Initialized=True PodCompleted
Ready=False PodCompleted
ContainersReady=False PodCompleted
PodScheduled=True
$ kubectl get pod bad-image -o jsonpath='{.status.containerStatuses[0].state.waiting.message}' | cut -c1-80
Back-off pulling image "busybox:0.0.0-does-not-exist": ErrImagePull: <any>
$ kubectl delete -f lifecycle/states.yaml
pod "succeeds" deleted from default namespace
pod "fails" deleted from default namespace
pod "bad-image" deleted from default namespace
```

The **termination message** (whatever the container wrote to `/dev/termination-log`, up to 4 KiB) appears in the status, so `kubectl describe` shows *why* a container died without digging through logs. With `terminationMessagePolicy: FallbackToLogsOnError`, Kubernetes uses the last lines of the log when the file is empty and the container failed; that is a good default for most apps.

The image pull goes `ErrImagePull` → `ImagePullBackOff`, and the kubelet retries with growing delays. [Guide 08](08-observability-and-troubleshooting.md) has a playbook for every such state.

## 6. Restart policies and container restart rules

`spec.restartPolicy` applies to all the (non-init) containers of a Pod and decides what the **kubelet** does when a container exits. It is about restarting *containers in the same Pod on the same node*; replacing a Pod that is gone is the job of controllers.

| `restartPolicy` | Exit 0 | Non-zero exit | Allowed in |
|---|---|---|---|
| `Always` (default) | restart | restart | Pods, Deployments, StatefulSets, DaemonSets |
| `OnFailure` | done | restart | Pods, Jobs |
| `Never` | done | done (Pod `Failed`) | Pods, Jobs |

Restarts are delayed with an **exponential back-off**: 10 s, 20 s, 40 s… capped at 5 minutes, and reset after a container has run for 10 minutes. While waiting, the container shows `CrashLoopBackOff`. (Since 1.35 a node can lower the cap with the kubelet setting `crashLoopBackOff.maxContainerRestartPeriod`, beta.)

```yaml
# file: restart/policies.yaml
apiVersion: v1
kind: Pod
metadata:
  name: always-crashes
spec:
  restartPolicy: Always
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo starting; exit 1"]
---
apiVersion: v1
kind: Pod
metadata:
  name: onfailure-ok
spec:
  restartPolicy: OnFailure
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo done; exit 0"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f restart/policies.yaml
pod/always-crashes created
pod/onfailure-ok created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=2 pod/always-crashes --timeout=120s
pod/always-crashes condition met
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/onfailure-ok --timeout=60s
pod/onfailure-ok condition met
$ kubectl get pod always-crashes -o jsonpath='phase={.status.phase} restarts={.status.containerStatuses[0].restartCount} lastExit={.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}'
phase=Running restarts=2 lastExit=1
$ kubectl get events --field-selector involvedObject.name=always-crashes,reason=BackOff -o jsonpath='{.items[0].message}{"\n"}'
Back-off restarting failed container main in pod always-crashes_default(<any>)
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CrashLoopBackOff pod/always-crashes --timeout=60s
pod/always-crashes condition met
$ kubectl logs always-crashes --previous
starting
$ kubectl delete -f restart/policies.yaml
pod "always-crashes" deleted from default namespace
pod "onfailure-ok" deleted from default namespace
```

Note the phase: a crash-looping Pod is still `Running` (it *will* be restarted). `kubectl logs --previous` shows the output of the previous, crashed instance, usually the most useful log when debugging a crash loop.

### Container restart rules (beta)

Sometimes one exit code means "please retry" and all others mean "stop". Since 1.34 (beta and enabled by default since 1.35), a container can have its own `restartPolicy` and a list of `restartPolicyRules` that override the Pod's policy based on the **exit code**. The only action is `Restart`; rules are checked in order and the first match wins:

```yaml
# file: restart/rules.yaml
apiVersion: v1
kind: Pod
metadata:
  name: retry-on-42
spec:
  restartPolicy: Never              # the Pod's default: do not restart...
  volumes:
  - name: state
    emptyDir: {}                    # survives container restarts, not Pod deletion
  containers:
  - name: main
    image: busybox:1.37.0
    restartPolicy: Never            # required when restartPolicyRules is set
    restartPolicyRules:
    - action: Restart               # ...except when the exit code is 42
      exitCodes:
        operator: In
        values: [42]
    volumeMounts:
    - name: state
      mountPath: /state
    command:
    - sh
    - -c
    - |
      if [ ! -f /state/tried ]; then
        touch /state/tried
        echo "transient error, exiting 42"; exit 42
      fi
      echo "second attempt worked"
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f restart/rules.yaml
pod/retry-on-42 created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/retry-on-42 --timeout=90s
pod/retry-on-42 condition met
$ kubectl get pod retry-on-42 -o jsonpath='restarts={.status.containerStatuses[0].restartCount} lastExit={.status.containerStatuses[0].lastState.terminated.exitCode} exit={.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
restarts=1 lastExit=42 exit=0
$ kubectl logs retry-on-42
second attempt worked
$ kubectl delete pod retry-on-42
pod "retry-on-42" deleted from default namespace
```

The `emptyDir` volume belongs to the Pod, so the marker file survived the container restart. Restart rules are useful for batch Pods where a restart in place is cheaper than a new Pod (the scheduler, image and volumes are already there); Jobs have their own, richer failure handling ([section 21](#21-jobs)). A related beta feature since 1.36, the `RestartAllContainers` action, restarts *every* container of the Pod in place (same UID, IP and volumes) when one container exits with a matching code, for workloads where one failed process means the whole group must start over.

## 7. Multi-container Pods

Put a second container in a Pod only when it must share the first one's lifecycle, network or files. The classic patterns:

- **Sidecar**: extends the main container: ships its logs, refreshes its content, renews its certificates, proxies its traffic (service-mesh proxies such as Envoy or Linkerd's proxy are sidecars).
- **Ambassador**: a local proxy that represents a remote service; the app connects to `localhost` and the ambassador handles discovery, TLS or sharding.
- **Adapter**: converts the main container's output into a standard form, for example a metrics exporter that reads an app's status page and serves Prometheus metrics.

All of them rely on what containers in a Pod share. Here a "content" container regenerates the web page that nginx serves, through a shared `emptyDir` volume, and also reaches nginx through `localhost`:

```yaml
# file: multi/web-with-sidecar.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
  annotations:
    kubectl.kubernetes.io/default-container: nginx   # default for logs/exec
spec:
  shareProcessNamespace: true          # containers see each other's processes
  volumes:
  - name: html
    emptyDir: {}                       # lives as long as the Pod
  containers:
  - name: nginx
    image: nginx:1.30-alpine
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
  - name: content
    image: busybox:1.37.0
    volumeMounts:
    - name: html
      mountPath: /html
    command:
    - sh
    - -c
    - |
      n=0
      while true; do
        n=$((n+1))
        echo "generation $n" > /html/index.html
        sleep 2
      done
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f multi/web-with-sidecar.yaml
pod/web-with-sidecar created
$ kubectl wait --for=condition=Ready pod/web-with-sidecar --timeout=60s
pod/web-with-sidecar condition met
$ kubectl get pod web-with-sidecar
NAME               READY   STATUS    RESTARTS   AGE
web-with-sidecar   2/2     Running   0          <any>
$ kubectl exec web-with-sidecar -- wget -qO- http://localhost/
generation <any>
$ kubectl exec web-with-sidecar -c content -- wget -qO- http://localhost:80/
generation <any>
$ kubectl exec web-with-sidecar -c content -- sh -c 'ps -o pid,comm | grep -E "PID|pause|nginx|sleep" | sort -u -k2,2'
PID   COMMAND
<any> nginx
    1 pause
<any> sleep
```

- `READY 2/2`: both containers run.
- The `content` container reached nginx on `localhost:80`: one network namespace for the whole Pod. (Two containers in a Pod therefore cannot listen on the same port.)
- `exec` without `-c` went to `nginx`, thanks to the `default-container` annotation; otherwise `kubectl` picks the first container and prints a notice.
- With `shareProcessNamespace`, the `content` container sees nginx's processes and the sandbox's `pause` process as PID 1. This lets a sidecar send signals to the app (for example, `nginx -s reload` after new certificates arrive) at the cost of weaker isolation.

Plain extra containers like `content` have no ordering: they start roughly together, and the Pod is `Ready` only when all of them are. Before Kubernetes 1.28, that was the only kind of sidecar, with well-known problems (a Job never finishes while its sidecar runs; the app starts before its proxy is ready). [Section 9](#9-native-sidecar-containers) shows the modern fix.

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl delete pod web-with-sidecar
pod "web-with-sidecar" deleted from default namespace
```

## 8. Init containers

**Init containers** run **before** the app containers, **one at a time, in order**, and each must exit successfully before the next starts. Use them for preparation that must be finished first: waiting for a dependency, running a schema migration, downloading or rendering configuration, setting file permissions on a volume. They can use different images from the app (so the app image need not contain `git`, `psql` or `curl`), and they can have more privileges than the app.

```yaml
# file: init/wait-for-db.yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-init
spec:
  volumes:
  - name: config
    emptyDir: {}
  initContainers:
  - name: render-config                     # 1st: prepare a file for the app
    image: busybox:1.37.0
    command: ["sh", "-c", "echo 'db_host=db.default.svc.cluster.local' > /config/app.conf"]
    volumeMounts:
    - name: config
      mountPath: /config
  - name: wait-for-db                       # 2nd: block until the database Service exists
    image: busybox:1.37.0
    command: ["sh", "-c", "until nslookup db.default.svc.cluster.local > /dev/null 2>&1; do echo waiting for db; sleep 1; done; echo db found"]
  containers:
  - name: app
    image: busybox:1.37.0
    command: ["sh", "-c", "echo starting with $(cat /config/app.conf); sleep 3600"]
    volumeMounts:
    - name: config
      mountPath: /config
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f init/wait-for-db.yaml
pod/app-with-init created
$ kubectl wait --for=jsonpath='{.status.initContainerStatuses[1].state.running}' pod/app-with-init --timeout=60s
pod/app-with-init condition met
$ kubectl get pod app-with-init
NAME            READY   STATUS     RESTARTS   AGE
app-with-init   0/1     Init:1/2   0          <any>
$ kubectl logs app-with-init -c wait-for-db | head -1
waiting for db
$ kubectl create service clusterip db --tcp=5432:5432
service/db created
$ kubectl wait --for=condition=Ready pod/app-with-init --timeout=60s
pod/app-with-init condition met
$ kubectl logs app-with-init -c wait-for-db | tail -1
db found
$ kubectl logs app-with-init
Defaulted container "app" out of: app, render-config (init), wait-for-db (init)
starting with db_host=db.default.svc.cluster.local
$ kubectl get pod app-with-init -o jsonpath='{range .status.initContainerStatuses[*]}{.name}: {.state.terminated.reason}{"\n"}{end}'
render-config: Completed
wait-for-db: Completed
$ kubectl delete pod app-with-init --grace-period=1; kubectl delete service db
pod "app-with-init" deleted from default namespace
service "db" deleted from default namespace
```

`Init:1/2` means one of two init containers has finished. The app container started only when the `db` Service appeared (its DNS name became resolvable) and found the file the first init container wrote. `kubectl logs -c` reads an init container's log, even after it finished.

Rules worth knowing:

- If an init container fails, the kubelet restarts it according to the Pod's `restartPolicy`: with `Always` or `OnFailure` it retries with back-off (`Init:CrashLoopBackOff`); with `Never` the whole Pod fails (`Init:Error`).
- Init containers must be **idempotent**: they can run more than once (after a failure, or when the Pod's sandbox is recreated after a node reboot).
- Init containers do not support `lifecycle`, `livenessProbe`, `readinessProbe` or `startupProbe` (native sidecars, next section, are the exception).
- For scheduling, the Pod's effective request is the larger of (the biggest init container request) and (the sum of the app container requests), because init containers run one at a time ([guide 05](05-scheduling-resources-autoscaling.md)).
- "Wait for a dependency" init containers are convenient, but your app should still handle its dependencies going away **later**: retry connections instead of crashing.

An init container that fails in a Pod with `restartPolicy: Never`:

```yaml
# file: init/fails.yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-fails
spec:
  restartPolicy: Never
  initContainers:
  - name: migrate
    image: busybox:1.37.0
    command: ["sh", "-c", "echo 'migration 0042 failed: column exists' >&2; exit 1"]
  containers:
  - name: app
    image: busybox:1.37.0
    command: ["echo", "never runs"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f init/fails.yaml
pod/init-fails created
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/init-fails --timeout=60s
pod/init-fails condition met
$ kubectl get pod init-fails
NAME         READY   STATUS       RESTARTS   AGE
init-fails   0/1     Init:Error   0          <any>
$ kubectl logs init-fails -c migrate
migration 0042 failed: column exists
$ kubectl delete pod init-fails
pod "init-fails" deleted from default namespace
```

## 9. Native sidecar containers

A **native sidecar** is an init container with `restartPolicy: Always`. That small change gives it the lifecycle sidecars always needed (stable since Kubernetes 1.33):

- It **starts in init order**, before the containers after it, and the next container starts as soon as the sidecar has *started* (or, if it has a `startupProbe`, once the probe succeeded). It does not need to finish.
- It **keeps running** for the whole life of the Pod, is restarted if it exits, and may have probes and lifecycle hooks.
- It **does not keep the Pod alive**: when all regular containers have finished (in a Job, for example), the sidecars are stopped and the Pod completes.
- On shutdown, sidecars are **stopped after** the regular containers, in the **reverse** order of their declaration, so a logging or proxy sidecar is still there while the app shuts down.

### A Job with a sidecar: classic versus native

The classic problem: a Job whose Pod has a plain sidecar container never completes, because the sidecar never exits.

```yaml
# file: sidecar/job-classic.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-classic-sidecar
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo 'doing the work'; sleep 2; echo done"]
      - name: log-shipper                       # a plain container: runs forever
        image: busybox:1.37.0
        command: ["sh", "-c", "while true; do sleep 1; done"]
```

```yaml
# file: sidecar/job-native.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-native-sidecar
spec:
  template:
    spec:
      restartPolicy: Never
      initContainers:
      - name: log-shipper
        image: busybox:1.37.0
        restartPolicy: Always                   # <- this makes it a native sidecar
        command: ["sh", "-c", "while true; do sleep 1; done"]
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo 'doing the work'; sleep 2; echo done"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f sidecar/job-classic.yaml -f sidecar/job-native.yaml
job.batch/job-classic-sidecar created
job.batch/job-native-sidecar created
$ kubectl wait --for=condition=Complete job/job-native-sidecar --timeout=90s
job.batch/job-native-sidecar condition met
$ kubectl wait --for=jsonpath='{.status.containerStatuses[?(@.name=="main")].state.terminated.reason}'=Completed pod -l job-name=job-classic-sidecar --timeout=60s
pod/job-classic-sidecar-<any> condition met
$ kubectl get jobs
NAME                  STATUS     COMPLETIONS   DURATION   AGE
job-classic-sidecar   Running    0/1           <any>   <any>
job-native-sidecar    Complete   1/1           <any>   <any>
$ kubectl get pods -l 'job-name in (job-classic-sidecar,job-native-sidecar)' -o custom-columns=JOB:.metadata.labels.job-name,PHASE:.status.phase --sort-by=.metadata.labels.job-name
JOB                   PHASE
job-classic-sidecar   Running
job-native-sidecar    Succeeded
$ kubectl delete job job-classic-sidecar job-native-sidecar
job.batch "job-classic-sidecar" deleted from default namespace
job.batch "job-native-sidecar" deleted from default namespace
```

The work finished in both Pods, but the classic Job stays `Running` forever (people used to work around this by having the main container signal the sidecar through a shared file). The native sidecar was stopped automatically once `main` completed.

### Start order and shutdown order

Here a sidecar serves a file over HTTP, with a startup probe. The main container fetches it **once, without retrying**: this only works because the main container is started after the sidecar's startup probe has succeeded. On deletion, both print the moment they receive SIGTERM:

```yaml
# file: sidecar/order.yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-order
spec:
  terminationGracePeriodSeconds: 10
  initContainers:
  - name: proxy
    image: busybox:1.37.0
    restartPolicy: Always
    command:
    - sh
    - -c
    - |
      trap 'echo "proxy: SIGTERM at $(date +%s)"; exit 0' TERM
      sleep 2                                          # a slow start
      mkdir -p /www && echo "config from the proxy" > /www/config
      httpd -p 8081 -h /www
      echo "proxy: listening"
      while true; do sleep 1; done
    startupProbe:                                      # main waits for this to succeed
      tcpSocket:
        port: 8081
      periodSeconds: 1
      failureThreshold: 30
  containers:
  - name: main
    image: busybox:1.37.0
    command:
    - sh
    - -c
    - |
      trap 'echo "main: SIGTERM at $(date +%s), cleaning up for 2s"; sleep 2; echo "main: exiting at $(date +%s)"; exit 0' TERM
      echo "main: got '$(wget -qO- http://localhost:8081/config)'"
      while true; do sleep 1; done
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f sidecar/order.yaml
pod/sidecar-order created
$ kubectl wait --for=condition=Ready pod/sidecar-order --timeout=60s
pod/sidecar-order condition met
$ kubectl logs sidecar-order -c main
main: got 'config from the proxy'
$ kubectl get pod sidecar-order -o jsonpath='{range .status.initContainerStatuses[*]}{.name}: restartPolicy=Always started={.started} ready={.ready}{"\n"}{end}'
proxy: restartPolicy=Always started=true ready=true
$ kubectl logs -f sidecar-order --all-containers --prefix > shutdown.log &
$ kubectl delete pod sidecar-order
pod "sidecar-order" deleted from default namespace
$ grep -E 'SIGTERM|exiting' shutdown.log | sed 's/ at [0-9]*/ at T/; s/\[pod\/sidecar-order\///; s/\] / /'
main main: SIGTERM at T, cleaning up for 2s
main main: exiting at T
proxy proxy: SIGTERM at T
```

The proxy received SIGTERM only after `main` had finished its 2-second cleanup. (In the status query above, `restartPolicy=Always` is literal text in the template, not a status field: a native sidecar appears in `initContainerStatuses` like any init container, but with `started` and `ready` like an app container.)

Use native sidecars for anything that should be there before the app starts and until after it stops: service-mesh proxies, log and metrics shippers, credential refreshers, database proxies such as the Cloud SQL Auth Proxy.

## 10. Probes: liveness, readiness, startup

The kubelet can check each container with three kinds of **probes**. They answer different questions and have different consequences:

| Probe | Question | On failure | Typical check |
|---|---|---|---|
| **startup** | Has the app finished starting? | Keep waiting until `failureThreshold` is reached, then kill and restart the container. Liveness and readiness are not run until it succeeds. | Same endpoint as liveness, with a generous threshold |
| **liveness** | Is the process stuck beyond repair? | Kill and restart the container | A cheap endpoint that tests only the process itself |
| **readiness** | Should this Pod receive traffic now? | Mark the Pod not `Ready`: removed from Service endpoints, nothing restarted. Checked during the whole life of the container. | An endpoint that says "I can serve" (warm caches, not shutting down) |

Each probe uses one **mechanism**:

- `httpGet`: an HTTP GET to the container's IP; any status from 200 to 399 is success. Options: `path`, `port` (number or name), `scheme`, `httpHeaders`.
- `tcpSocket`: success if a TCP connection can be opened.
- `grpc`: the standard gRPC health checking protocol.
- `exec`: runs a command inside the container; exit code 0 is success. Costs a process per check; avoid at high frequency.

And these **timing fields** (defaults in brackets):

| Field | Meaning |
|---|---|
| `initialDelaySeconds` [0] | Wait before the first check. With a startup probe you rarely need it. |
| `periodSeconds` [10] | Interval between checks |
| `timeoutSeconds` [1] | A check that takes longer fails |
| `failureThreshold` [3] | Consecutive failures before acting |
| `successThreshold` [1] | Consecutive successes to count as healthy again (must be 1 for liveness and startup) |
| `terminationGracePeriodSeconds` | For liveness and startup: a shorter grace period when the probe kills the container |

### Liveness: restart a stuck container

The container is healthy while `/tmp/healthy` exists, and "gets stuck" after 5 seconds:

```yaml
# file: probes/liveness.yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-demo
spec:
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "touch /tmp/healthy; sleep 5; rm /tmp/healthy; sleep 3600"]
    livenessProbe:
      exec:
        command: ["cat", "/tmp/healthy"]
      periodSeconds: 2
      failureThreshold: 2
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f probes/liveness.yaml
pod/liveness-demo created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 pod/liveness-demo --timeout=90s
pod/liveness-demo condition met
$ kubectl events --for pod/liveness-demo -o jsonpath='{range .items[?(@.type=="Warning")]}{.reason}: {.message}{"\n"}{end}' | sort -u | grep .
Unhealthy: Liveness probe failed: cat: can't open '/tmp/healthy': No such file or directory
$ kubectl events --for pod/liveness-demo -o jsonpath='{range .items[?(@.reason=="Killing")]}{.message}{"\n"}{end}' | head -1
Container main failed liveness probe, will be restarted
$ kubectl delete pod liveness-demo --grace-period=1
pod "liveness-demo" deleted from default namespace
```

Two failed checks two seconds apart, then the kubelet killed the container and started it again (the file exists again for 5 seconds, so this would repeat forever, with back-off).

Liveness probes are powerful and dangerous. A liveness probe that checks a **dependency** (the database, another service) restarts every replica when that dependency has a hiccup, turning a small outage into a big one. Check only things a restart can fix: a deadlocked event loop, an exhausted thread pool. Many apps need no liveness probe at all, because a crashed process exits and is restarted anyway.

### Readiness: take a Pod out of rotation

```yaml
# file: probes/readiness.yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-demo
  labels:
    app: readiness-demo
spec:
  containers:
  - name: web
    image: nginx:1.30-alpine
    readinessProbe:
      httpGet:
        path: /ready.html           # 404 until the file exists
        port: 80
      periodSeconds: 1
---
apiVersion: v1
kind: Service
metadata:
  name: readiness-demo
spec:
  selector:
    app: readiness-demo
  ports:
  - port: 80
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f probes/readiness.yaml
pod/readiness-demo created
service/readiness-demo created
$ kubectl wait --for=jsonpath='{.status.phase}'=Running pod/readiness-demo --timeout=60s
pod/readiness-demo condition met
$ kubectl get pod readiness-demo
NAME             READY   STATUS    RESTARTS   AGE
readiness-demo   0/1     Running   0          <any>
$ kubectl get endpointslices -l kubernetes.io/service-name=readiness-demo -o jsonpath='{.items[0].endpoints[0].conditions.ready}{"\n"}'
false
$ kubectl exec readiness-demo -- sh -c 'echo ok > /usr/share/nginx/html/ready.html'
$ kubectl wait --for=condition=Ready pod/readiness-demo --timeout=30s
pod/readiness-demo condition met
$ kubectl get endpointslices -l kubernetes.io/service-name=readiness-demo -o jsonpath='{.items[0].endpoints[0].conditions.ready}{"\n"}'
true
$ kubectl exec readiness-demo -- rm /usr/share/nginx/html/ready.html
$ kubectl wait --for=condition=Ready=false pod/readiness-demo --timeout=30s
pod/readiness-demo condition met
$ kubectl get pod readiness-demo -o jsonpath='ready={.status.containerStatuses[0].ready} restarts={.status.containerStatuses[0].restartCount}{"\n"}'
ready=false restarts=0
$ kubectl delete -f probes/readiness.yaml
pod "readiness-demo" deleted from default namespace
service "readiness-demo" deleted from default namespace
```

The Pod was `Running` but `0/1` ready, and its endpoint in the Service was marked not ready, so it received no traffic. Making the check pass added it; making it fail again removed it, without any restart. Readiness is how rolling updates know when a new Pod may take traffic ([section 16](#16-rolling-updates-maxsurge-and-maxunavailable)) and how graceful shutdown drains traffic ([section 23](#23-graceful-shutdown-end-to-end)).

### Startup: give slow starters time

An app that needs 8 seconds to start. With a liveness probe alone you would need a long `initialDelaySeconds`, which also delays the detection of real hangs later. A **startup probe** holds the other probes back until the app has started, and only *its* threshold limits start time:

```yaml
# file: probes/startup.yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-too-short
spec:
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo starting; sleep 8; touch /tmp/started; echo started; sleep 3600"]
    startupProbe:
      exec:
        command: ["test", "-f", "/tmp/started"]
      periodSeconds: 1
      failureThreshold: 4                 # allows only ~4 s: too short
---
apiVersion: v1
kind: Pod
metadata:
  name: startup-long-enough
spec:
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo starting; sleep 8; touch /tmp/started; echo started; sleep 3600"]
    startupProbe:
      exec:
        command: ["test", "-f", "/tmp/started"]
      periodSeconds: 1
      failureThreshold: 30                # allows up to ~30 s
    livenessProbe:                        # only runs after startup succeeded
      exec:
        command: ["test", "-f", "/tmp/started"]
      periodSeconds: 5
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f probes/startup.yaml
pod/startup-too-short created
pod/startup-long-enough created
$ kubectl wait --for=condition=Ready pod/startup-long-enough --timeout=60s
pod/startup-long-enough condition met
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 pod/startup-too-short --timeout=60s
pod/startup-too-short condition met
$ kubectl get pods startup-too-short startup-long-enough -o custom-columns=NAME:.metadata.name,STARTED:.status.containerStatuses[0].started,READY:.status.containerStatuses[0].ready,RESTARTS:.status.containerStatuses[0].restartCount
NAME                  STARTED   READY   RESTARTS
startup-too-short     false     false   1
startup-long-enough   true      true    0
$ kubectl events --for pod/startup-too-short -o jsonpath='{range .items[?(@.reason=="Killing")]}{.message}{"\n"}{end}' | head -1
Container main failed startup probe, will be restarted
$ kubectl delete -f probes/startup.yaml --grace-period=1
pod "startup-too-short" deleted from default namespace
pod "startup-long-enough" deleted from default namespace
```

`startup-too-short` will never start: it is killed after 4 seconds every time. Size the startup probe for your **worst** start (cold caches, slow disks, a migration), as `failureThreshold × periodSeconds`.

### HTTP, TCP and gRPC probes

```yaml
# file: probes/kinds.yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-kinds
spec:
  containers:
  - name: echo
    image: hashicorp/http-echo:1.0.0
    args: ["-listen=:5678", "-text=ok"]
    ports:
    - name: http
      containerPort: 5678
    startupProbe:
      tcpSocket:
        port: http                       # a named port
      periodSeconds: 1
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /
        port: http
        httpHeaders:
        - name: X-Probe
          value: readiness
      periodSeconds: 5
      timeoutSeconds: 2
    livenessProbe:
      httpGet:
        path: /health                    # http-echo has a /health endpoint
        port: http
      periodSeconds: 10
      failureThreshold: 3
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f probes/kinds.yaml
pod/probe-kinds created
$ kubectl wait --for=condition=Ready pod/probe-kinds --timeout=60s
pod/probe-kinds condition met
$ kubectl describe pod probe-kinds | grep -E '^ +(Liveness|Readiness|Startup):'
    Liveness:       http-get http://:http/health delay=0s timeout=1s period=10s successThreshold=1 failureThreshold=3
    Readiness:      http-get http://:http/ delay=0s timeout=2s period=5s successThreshold=1 failureThreshold=3
    Startup:        tcp-socket :http delay=0s timeout=1s period=1s successThreshold=1 failureThreshold=30
$ kubectl delete pod probe-kinds
pod "probe-kinds" deleted from default namespace
```

A gRPC probe looks like `grpc: {port: 9090, service: "orders"}` and needs the app to implement the gRPC health service. Probes are made by the kubelet from the node, to the Pod's IP: they do not go through Services, and the kubelet ignores proxy settings and TLS certificates for `https` probes (it does not verify them).

Good habits:

- Always set a **readiness** probe on anything behind a Service.
- Add a **startup** probe for anything that can take more than a few seconds to start.
- Use a **liveness** probe only when a hang is possible and a restart fixes it; make it cheap, and never check dependencies in it.
- Keep `timeoutSeconds` realistic: a probe that times out under load turns load into restarts.

## 11. Lifecycle hooks: postStart and preStop

Containers can have two hooks:

- **postStart** runs right after the container is created, **concurrently** with its entrypoint (there is no guarantee which runs first). The container is not `Running` until the hook finishes; if the hook fails, the container is killed and restarted according to the restart policy.
- **preStop** runs when the container is about to be terminated (Pod deletion, liveness failure, preemption, a rollout), **before** the stop signal is sent. The grace period clock is already running while it executes.

Each hook is an `exec` command, an `httpGet`, or a `sleep` (built into the kubelet and stable: its feature gate is gone from 1.37, so it works in images without a `sleep` binary). This Pod logs everything that happens, so we can follow the order:

```yaml
# file: hooks/hooks.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hooks-demo
spec:
  terminationGracePeriodSeconds: 15
  containers:
  - name: main
    image: busybox:1.37.0
    command:
    - sh
    - -c
    - |
      trap 'echo "main: SIGTERM received, exiting"; exit 0' TERM
      echo "main: entrypoint running"
      while true; do sleep 1; done
    lifecycle:
      postStart:
        exec:   # writes to PID 1's stdout, so it shows up in the container log
          command: ["sh", "-c", "echo 'hook: postStart' > /proc/1/fd/1"]
      preStop:
        exec:
          command: ["sh", "-c", "echo 'hook: preStop, draining for 2s' > /proc/1/fd/1; sleep 2; echo 'hook: preStop done' > /proc/1/fd/1"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f hooks/hooks.yaml
pod/hooks-demo created
$ kubectl wait --for=condition=Ready pod/hooks-demo --timeout=60s
pod/hooks-demo condition met
$ kubectl logs -f hooks-demo > hooks.log &
$ kubectl delete pod hooks-demo
pod "hooks-demo" deleted from default namespace
$ grep -v 'entrypoint\|postStart' hooks.log
hook: preStop, draining for 2s
hook: preStop done
main: SIGTERM received, exiting
$ grep -c -E 'entrypoint|postStart' hooks.log
2
```

The order on deletion is always: **preStop hook, then SIGTERM, then (if still running after the grace period) SIGKILL**. The postStart line and the entrypoint's first line can appear in either order, since they run concurrently. Note that hook output is not captured anywhere by default; writing to `/proc/1/fd/1` is a trick to put it into the container log. If a hook fails, you see a `FailedPostStartHook` or `FailedPreStopHook` event.

A failing postStart hook kills the container:

```yaml
# file: hooks/poststart-fails.yaml
apiVersion: v1
kind: Pod
metadata:
  name: poststart-fails
spec:
  terminationGracePeriodSeconds: 3    # see below
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sleep", "3600"]
    lifecycle:
      postStart:
        exec:
          command: ["sh", "-c", "echo 'cannot register with the service registry' >&2; exit 1"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f hooks/poststart-fails.yaml
pod/poststart-fails created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=1 pod/poststart-fails --timeout=60s
pod/poststart-fails condition met
$ kubectl events --for pod/poststart-fails -o jsonpath='{range .items[?(@.reason=="FailedPostStartHook")]}{.message}{"\n"}{end}' | head -1
PostStartHook failed
$ kubectl delete pod poststart-fails --grace-period=1
pod "poststart-fails" deleted from default namespace
```

The first version of this example, without `terminationGracePeriodSeconds: 3`, taught something unplanned: the container sat in `ContainerCreating` for 30 seconds before its first restart. A failed postStart hook makes the kubelet kill the container **gracefully**, with SIGTERM and the Pod's grace period; `sleep` as PID 1 ignores SIGTERM ([section 12](#12-termination-sigterm-and-the-grace-period)), so the kill took the full default 30 seconds. The event message is also terse (`PostStartHook failed`); the hook's own output is not kept anywhere.

The most common real use of `preStop` is a short **sleep** before shutdown, so that load balancers stop sending traffic before the app stops accepting it ([section 23](#23-graceful-shutdown-end-to-end)):

```yaml
lifecycle:
  preStop:
    sleep:
      seconds: 5
```

## 12. Termination, SIGTERM and the grace period

When a Pod is deleted (by you, by a rollout, by a scale-down, by eviction), this happens:

1. The API server sets `deletionTimestamp` and `deletionGracePeriodSeconds` on the Pod. `kubectl get pods` shows `Terminating`.
2. **In parallel**:
   - the EndpointSlice controller marks the Pod's endpoints as terminating, and every kube-proxy, ingress controller and load balancer eventually stops sending new connections to it;
   - the kubelet on the node starts the shutdown of each container: run its **preStop** hook (if any), then send the **stop signal** (`SIGTERM`, or the image's `STOPSIGNAL`) to PID 1 of the container.
3. The kubelet waits until the containers exit or the **grace period** (`terminationGracePeriodSeconds`, default 30 s, counted from the start, preStop included) runs out.
4. Anything still running gets **SIGKILL**. Native sidecars are stopped after the regular containers ([section 9](#9-native-sidecar-containers)).
5. The kubelet tells the API server the Pod is gone, and the object is removed.

The race in step 2 is the root of most "errors during deployment" stories: the app may receive SIGTERM and stop *before* everyone has stopped sending it traffic. [Section 23](#23-graceful-shutdown-end-to-end) shows the fix.

### Handling SIGTERM, and the PID 1 problem

Inside a container, your process is usually **PID 1**. The Linux kernel treats PID 1 specially: a signal whose action is the default is **ignored** for PID 1 (unless the process installed a handler). Normal programs die on SIGTERM because that is the default action; as PID 1 they do not, unless they handle it explicitly. The symptom: every shutdown takes the full grace period and ends with SIGKILL (exit code 137).

These two Pods are killed by their own `activeDeadlineSeconds` (3 s), which terminates them gracefully like a deletion but leaves the Pod object behind so we can read the result. One ignores SIGTERM (a shell as PID 1 without a handler), the other traps it:

```yaml
# file: shutdown/sigterm.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ignores-sigterm
spec:
  restartPolicy: Never
  activeDeadlineSeconds: 3              # kill the Pod after 3 s
  terminationGracePeriodSeconds: 5
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "echo started; sleep 3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: handles-sigterm
spec:
  restartPolicy: Never
  activeDeadlineSeconds: 3
  terminationGracePeriodSeconds: 5
  containers:
  - name: main
    image: busybox:1.37.0
    # "sleep &" + "wait" lets the shell run its trap at once; a foreground
    # sleep would delay the trap until sleep finished.
    command: ["sh", "-c", "trap 'echo SIGTERM: closing connections, flushing buffers; exit 0' TERM; echo started; sleep 3600 & wait"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f shutdown/sigterm.yaml
pod/ignores-sigterm created
pod/handles-sigterm created
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/ignores-sigterm pod/handles-sigterm --timeout=60s
pod/ignores-sigterm condition met
pod/handles-sigterm condition met
$ kubectl get pods ignores-sigterm handles-sigterm -o custom-columns=NAME:.metadata.name,REASON:.status.reason,EXIT:.status.containerStatuses[0].state.terminated.exitCode,TERMINATED:.status.containerStatuses[0].state.terminated.reason
NAME              REASON             EXIT   TERMINATED
ignores-sigterm   DeadlineExceeded   137    Error
handles-sigterm   DeadlineExceeded   0      Completed
$ for p in ignores-sigterm handles-sigterm; do kubectl get pod $p -o go-template='{{.metadata.name}}: ran {{with index .status.containerStatuses 0}}{{.state.terminated.startedAt}} -> {{.state.terminated.finishedAt}}{{end}}{{"\n"}}'; done | python3 -c 'import sys,datetime as d; [print(l.split(":")[0]+":", "about", round((d.datetime.fromisoformat(l.split()[4])-d.datetime.fromisoformat(l.split()[2])).total_seconds()), "s") for l in sys.stdin]'
ignores-sigterm: about <any> s
handles-sigterm: about <any> s
$ kubectl logs handles-sigterm
started
SIGTERM: closing connections, flushing buffers
$ kubectl delete -f shutdown/sigterm.yaml
pod "ignores-sigterm" deleted from default namespace
pod "handles-sigterm" deleted from default namespace
```

`ignores-sigterm` ran about 8 seconds (3 s deadline + the full 5 s grace period) and was SIGKILLed: exit code **137** = 128 + 9 (SIGKILL). `handles-sigterm` stopped as soon as it got SIGTERM, cleanly, with code 0. (A process killed by an unhandled SIGTERM, when it is not PID 1, exits with **143** = 128 + 15.)

Fixes for the PID 1 problem, from best to worst:

- Make your program **handle SIGTERM**: stop accepting work, finish in-flight work, flush, exit. Every language has a way (signal handlers in Python, `IHostApplicationLifetime` in .NET, `tokio::signal` in Rust, shutdown hooks in Java).
- If you start it from a shell script, end the script with **`exec your-program`**, so the program replaces the shell as PID 1 and receives the signal directly.
- Use a tiny init as PID 1 (`tini`, `dumb-init`, or Docker's `--init`), which forwards signals and reaps zombie processes.
- If your app expects a different signal (nginx wants `SIGQUIT` for a graceful stop), set `STOPSIGNAL` in the Dockerfile. Kubernetes 1.33 added `lifecycle.stopSignal` per container (alpha; feature gate `ContainerStopSignals`, off by default in 1.37).

### Choosing the grace period, and forcing deletion

- Set `terminationGracePeriodSeconds` to the **longest** shutdown your app needs, plus the preStop time: long-running requests, a consumer finishing its batch, a database flushing. 30 s is a fine default for web services; workers may need minutes.
- `kubectl delete pod NAME --grace-period=N` overrides it for one deletion; `--grace-period=1` is the minimum for a normal delete.
- `kubectl delete pod NAME --force --grace-period=0` removes the Pod **from the API immediately** without waiting for the kubelet to confirm. The containers may still be running on the node. For a Deployment that is mostly harmless; for a StatefulSet it can mean two Pods with the same identity writing the same data. Use it only when the node is truly gone.

## 13. Ephemeral containers

An **ephemeral container** is a temporary container added to a **running** Pod, usually with debugging tools the app image lacks (many production images have no shell). It shares the Pod's network and, with `--target`, the process namespace of one container. It cannot have ports, probes or resources, and it is never restarted. You add one with `kubectl debug`:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl run distroless-like --image=hashicorp/http-echo:1.0.0 -- -listen=:5678 -text=hi
pod/distroless-like created
$ kubectl wait --for=condition=Ready pod/distroless-like --timeout=60s
pod/distroless-like condition met
$ kubectl exec distroless-like -- sh -c 'echo hi'
error: Internal error occurred: <any>
$ kubectl debug distroless-like --image=busybox:1.37.0 --target=distroless-like --container=debugger --quiet -- sh -c 'ps -o pid,comm; wget -qO- localhost:5678'
$ kubectl wait --for=jsonpath='{.status.ephemeralContainerStatuses[0].state.terminated.reason}'=Completed pod/distroless-like --timeout=60s
pod/distroless-like condition met
$ kubectl logs distroless-like -c debugger
PID   COMMAND
    1 http-echo
<any> sh
<any> ps
hi
$ kubectl delete pod distroless-like
pod "distroless-like" deleted from default namespace
```

The `http-echo` image has no shell, so `exec` fails, but the debug container could see its process (PID 1 of the target) and call it over `localhost`. Interactive debugging (`kubectl debug -it`), copying a Pod with changes (`--copy-to`), and debugging nodes (`kubectl debug node/NAME`) are covered in [guide 08](08-observability-and-troubleshooting.md).

## 14. ReplicaSets

A **ReplicaSet** keeps a given number of identical Pods running. It has three parts: `replicas`, a `selector`, and a Pod `template` whose labels must match the selector. Its controller counts the Pods that match the selector (and that it owns or can adopt), and creates or deletes Pods to reach `replicas`. You almost never create ReplicaSets yourself (a Deployment creates them for you, one per version), but knowing how they behave explains Deployments.

```yaml
# file: rs/replicaset.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: echo-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: echo-rs
  template:
    metadata:
      labels:
        app: echo-rs              # must match the selector, or the API rejects it
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:1.0.0
        args: ["-listen=:5678", "-text=v1"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f rs/replicaset.yaml
replicaset.apps/echo-rs created
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 rs/echo-rs --timeout=60s
replicaset.apps/echo-rs condition met
$ kubectl get rs echo-rs
NAME      DESIRED   CURRENT   READY   AGE
echo-rs   3         3         3       <any>
$ kubectl scale rs echo-rs --replicas=5
replicaset.apps/echo-rs scaled
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=5 rs/echo-rs --timeout=60s
replicaset.apps/echo-rs condition met
```

When scaling down, the ReplicaSet chooses which Pods to delete: first Pods that are not scheduled or not ready, then Pods on nodes with more replicas, then the youngest. You can influence the choice with the `controller.kubernetes.io/pod-deletion-cost` annotation on Pods (lower cost is deleted first).

### A ReplicaSet does not update its Pods

Change the template of a ReplicaSet and **nothing happens to existing Pods**. The template is only used for *new* Pods:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ sed 's/-text=v1/-text=v2/; s/replicas: 3/replicas: 5/' rs/replicaset.yaml > rs/replicaset-v2.yaml
$ kubectl apply -f rs/replicaset-v2.yaml
replicaset.apps/echo-rs configured
$ kubectl get pods -l app=echo-rs -o jsonpath='{range .items[*]}{.spec.containers[0].args[1]}{"\n"}{end}' | sort | uniq -c
      5 -text=v1
$ VICTIM=$(kubectl get pods -l app=echo-rs -o jsonpath='{.items[0].metadata.name}'); kubectl delete pod $VICTIM
pod "echo-rs-<any>" deleted from default namespace
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=5 rs/echo-rs --timeout=60s
replicaset.apps/echo-rs condition met
$ kubectl get pods -l app=echo-rs -o jsonpath='{range .items[*]}{.spec.containers[0].args[1]}{"\n"}{end}' | sort | uniq -c
      4 -text=v1
      1 -text=v2
```

Applying the new manifest changed `replicas` to 5 (scaling is applied at once) but left all five Pods on v1. Only the replacement Pod got v2: a ReplicaSet is a *replica counter*, not an update mechanism. Updating means creating a **new** ReplicaSet with the new template and shifting replicas from the old to the new one, carefully. That is exactly what a Deployment does.

Two more rules: the **selector is immutable** after creation, and a ReplicaSet **adopts** any Pod without a controller whose labels match its selector (see [guide 01](01-concepts-and-first-cluster.md)).

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl delete rs echo-rs
replicaset.apps "echo-rs" deleted from default namespace
```

## 15. Deployments

A **Deployment** manages ReplicaSets to give you declarative updates. You describe the desired Pod template and number of replicas; on every change to the template, the Deployment creates a new ReplicaSet and moves Pods from the old ones to the new one according to a **strategy**, keeps old ReplicaSets (scaled to zero) as **revision history** for rollbacks, and reports progress in its status.

```yaml
# file: deploy/web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app.kubernetes.io/name: web
spec:
  replicas: 4
  revisionHistoryLimit: 5             # old ReplicaSets kept for rollback (default 10)
  selector:
    matchLabels:
      app.kubernetes.io/name: web     # immutable after creation
  strategy:
    type: RollingUpdate               # the default
    rollingUpdate:
      maxSurge: 1                     # at most 1 Pod above 'replicas' during an update
      maxUnavailable: 0               # never go below 'replicas' ready Pods
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.29-alpine
        ports:
        - name: http
          containerPort: 80
        readinessProbe:
          httpGet:
            path: /
            port: http
          periodSeconds: 2
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f deploy/web.yaml
deployment.apps/web created
$ kubectl rollout status deployment/web --timeout=120s
...
deployment "web" successfully rolled out
$ kubectl get deployment web
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    4/4     4            4           <any>
$ kubectl get rs -l app.kubernetes.io/name=web
NAME             DESIRED   CURRENT   READY   AGE
web-<any>   4         4         4       <any>
```

The columns of `kubectl get deployment`:

- **READY**: ready Pods / desired replicas.
- **UP-TO-DATE**: Pods that run the current template.
- **AVAILABLE**: Pods that have been ready for at least `minReadySeconds` ([section 18](#18-recreate-minreadyseconds-and-progressdeadlineseconds)).

### What triggers a rollout

Only a change to **`spec.template`** creates a new revision: a new image, a new environment variable, a changed probe, a new annotation in the template. Changing `replicas` (scaling) or anything outside the template does not. The ReplicaSet for a template is named after a hash of it (the `pod-template-hash` label), so going back to an older template reuses its old ReplicaSet.

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl get deployment web -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}{"\n"}'
1
$ kubectl scale deployment web --replicas=5
deployment.apps/web scaled
$ kubectl get deployment web -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}{"\n"}'
1
$ kubectl scale deployment web --replicas=4
deployment.apps/web scaled
```

Scaling did not create a revision.

## 16. Rolling updates: maxSurge and maxUnavailable

With the `RollingUpdate` strategy, two numbers bound the update, each an absolute number or a percentage of `replicas`:

- **`maxSurge`** (default 25%, rounded **up**): how many Pods may exist **above** `replicas` during the update. Higher = faster, needs spare capacity.
- **`maxUnavailable`** (default 25%, rounded **down**): how many Pods may be **missing** (not ready) below `replicas`. Higher = faster, less capacity during the update.

Both cannot be 0. Common settings:

| maxSurge | maxUnavailable | Behaviour |
|---|---|---|
| 25% | 25% | Default: balanced |
| 1 | 0 | One extra Pod at a time; full capacity at all times. Safe default for small services |
| 0 | 1 | No extra Pods (when resources are tight, or a license limits instances); one Pod less during the update |
| 100% | 0 | A complete new set first, then the old set goes: fastest with full capacity, needs double resources (blue/green-like) |

Update the image and watch the ReplicaSets trade Pods one at a time (`maxSurge: 1`, `maxUnavailable: 0`):

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ while true; do kubectl get deployment web -o jsonpath='{.status.replicas} {.status.availableReplicas}{"\n"}'; sleep 0.2; done > observed.txt &
$ kubectl set image deployment/web nginx=nginx:1.30-alpine
deployment.apps/web image updated
$ kubectl rollout status deployment/web --timeout=120s
...
deployment "web" successfully rolled out
$ echo "most Pods at once: $(cut -d' ' -f1 observed.txt | sort -n | tail -1), fewest available: $(cut -d' ' -f2 observed.txt | sort -n | head -1)"
most Pods at once: 5, fewest available: 4
$ kubectl events --for deployment/web -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | sed -E 's/web-[a-z0-9]+/web-RS/; s/^\(combined from similar events\): //' | grep -m1 -A3 'from 0 to 1'
Scaled up replica set web-RS from 0 to 1
Scaled down replica set web-RS from 4 to 3
Scaled up replica set web-RS from 1 to 2
Scaled down replica set web-RS from 3 to 2
$ kubectl get rs -l app.kubernetes.io/name=web -o custom-columns=IMAGE:.spec.template.spec.containers[0].image,DESIRED:.spec.replicas,REVISION:.metadata.annotations.deployment\\.kubernetes\\.io/revision --sort-by=.metadata.annotations.deployment\\.kubernetes\\.io/revision
IMAGE               DESIRED   REVISION
nginx:1.29-alpine   0         1
nginx:1.30-alpine   4         2
```

A background loop sampled the Deployment's status five times a second during the rollout: there were never more than 5 Pods (`replicas` + `maxSurge`) and never fewer than 4 available (`replicas` − `maxUnavailable`). The events show the pattern: one new Pod up, one old Pod down, repeated. (When the same kind of event repeats many times within minutes, the event recorder merges them and prefixes the message with `(combined from similar events)`, which the `sed` removes.) The old ReplicaSet is kept with 0 replicas as revision 1.

Things that make rolling updates safe:

- A **readiness probe**. Without one, a Pod counts as ready as soon as its container starts, and the rollout happily replaces working Pods with broken ones.
- A **PodDisruptionBudget** protects against *voluntary* evictions (node drains) but does not slow down a rollout; rollouts are governed by `maxUnavailable` ([guide 05](05-scheduling-resources-autoscaling.md)).
- **Graceful shutdown** in the app, so the old Pods finish their requests ([section 23](#23-graceful-shutdown-end-to-end)).
- **Backward-compatible changes**: during a rollout, old and new versions serve traffic at the same time, so database schemas and APIs must work with both (expand/contract migrations).

### Rolling over a rollout, and proportional scaling

If you change the template again in the middle of a rollout, the Deployment does not wait: it creates a third ReplicaSet and starts scaling down both older ones ("rollover"). If you scale a Deployment during a rollout, the extra replicas are spread across the ReplicaSets in proportion to their sizes ("proportional scaling"), so neither version suddenly takes all the traffic.

## 17. Managing rollouts: status, history, undo, pause, resume

`kubectl rollout` has six subcommands: `status`, `history`, `undo`, `pause`, `resume`, `restart`.

### History and change causes

Each revision can record a **change cause**: the `kubernetes.io/change-cause` annotation on the Deployment at the time the revision is created (the old `--record` flag did this automatically and is deprecated). Set it together with the change:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl annotate deployment web kubernetes.io/change-cause='nginx 1.30 upgrade' --overwrite
deployment.apps/web annotated
$ kubectl patch deployment web -p '{"metadata":{"annotations":{"kubernetes.io/change-cause":"add X-Version env"}},"spec":{"template":{"spec":{"containers":[{"name":"nginx","env":[{"name":"X_VERSION","value":"3"}]}]}}}}'
deployment.apps/web patched
$ kubectl rollout status deployment/web --timeout=120s > /dev/null; kubectl rollout history deployment/web
deployment.apps/web
REVISION  CHANGE-CAUSE
1         <none>
2         nginx 1.30 upgrade
3         add X-Version env
$ kubectl rollout history deployment/web --revision=2 | grep -E 'Image|change-cause'
  Annotations:	kubernetes.io/change-cause: nginx 1.30 upgrade
    Image:	nginx:1.30-alpine
```

Annotating revision 2 after the fact worked here because the annotation is copied to the *current* ReplicaSet; in general, put the change cause in the same apply as the change (in the manifest, or with `kubectl annotate` right before `apply`).

### Undo

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl rollout undo deployment/web
Warning: resource deployments/web was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/web rolled back
$ kubectl rollout status deployment/web --timeout=120s > /dev/null; kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].env}{"<- no env\n"}'
<- no env
$ kubectl rollout history deployment/web
deployment.apps/web
REVISION  CHANGE-CAUSE
1         <none>
3         add X-Version env
4         nginx 1.30 upgrade
$ kubectl rollout undo deployment/web --to-revision=1
Warning: resource deployments/web was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/web rolled back
$ kubectl rollout status deployment/web --timeout=120s > /dev/null; kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
nginx:1.29-alpine
```

`undo` copies an old revision's template back into the Deployment. That creates a **new** revision number (revision 2 became revision 4; then 1 became 5), and the old ReplicaSet is reused because its template hash matches. Remember the warning from [guide 01](01-concepts-and-first-cluster.md): undo changes the live object, not your manifest, so fix the manifest too.

### Pause and resume

A paused Deployment accepts template changes but does not roll them out. Use it to batch several changes into one rollout, or to stop a rollout that looks wrong without undoing it:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl rollout pause deployment/web
deployment.apps/web paused
$ kubectl set image deployment/web nginx=nginx:1.30-alpine
deployment.apps/web image updated
$ kubectl set env deployment/web TIER=frontend
deployment.apps/web env updated
$ kubectl get rs -l app.kubernetes.io/name=web -o jsonpath='{range .items[?(@.spec.replicas>0)]}{.spec.template.spec.containers[0].image}{"\n"}{end}'
nginx:1.29-alpine
$ kubectl get deployment web -o jsonpath='{range .status.conditions[?(@.type=="Progressing")]}{.reason}{"\n"}{end}'
DeploymentPaused
$ kubectl rollout resume deployment/web
deployment.apps/web resumed
$ kubectl rollout status deployment/web --timeout=120s
...
deployment "web" successfully rolled out
$ kubectl get rs -l app.kubernetes.io/name=web -o jsonpath='{range .items[?(@.spec.replicas>0)]}{.spec.template.spec.containers[0].image} {.spec.template.spec.containers[0].env[0].name}{"\n"}{end}'
nginx:1.30-alpine TIER
```

Two changes, one rollout, one new revision. While paused, `kubectl rollout status` would wait forever and `undo` is refused.

### restart

`kubectl rollout restart deployment/web` replaces every Pod with an identical one, following the strategy. It works by setting the `kubectl.kubernetes.io/restartedAt` annotation in the template ([guide 01](01-concepts-and-first-cluster.md)). Use it to pick up a changed ConfigMap or Secret consumed as environment variables, or to rebalance Pods across nodes.

## 18. Recreate, minReadySeconds and progressDeadlineSeconds

### The Recreate strategy

`strategy.type: Recreate` deletes **all** old Pods first, waits until they are gone, then creates the new ones. There is downtime, but old and new versions never run at the same time. Use it when two versions cannot coexist: a single-writer database file, an app that takes an exclusive lock, an incompatible schema migration done at start, or a volume that can only be mounted by one Pod (`ReadWriteOnce` on different nodes).

```yaml
# file: deploy/recreate.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: singleton
spec:
  replicas: 2
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: singleton
  template:
    metadata:
      labels:
        app: singleton
    spec:
      terminationGracePeriodSeconds: 2
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "trap 'exit 0' TERM; sleep 3600 & wait"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f deploy/recreate.yaml
deployment.apps/singleton created
$ kubectl rollout status deployment/singleton --timeout=60s > /dev/null; kubectl set env deployment/singleton VERSION=2
deployment.apps/singleton env updated
$ kubectl rollout status deployment/singleton --timeout=90s > /dev/null; kubectl events --for deployment/singleton -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | sed -E 's/singleton-[a-z0-9]+/singleton-RS/'
Scaled up replica set singleton-RS from 0 to 2
Scaled down replica set singleton-RS from 2 to 0
Scaled up replica set singleton-RS from 0 to 2
$ kubectl delete deployment singleton
deployment.apps "singleton" deleted from default namespace
```

Down to zero, then up: compare with the alternating pattern of the rolling update.

### minReadySeconds

`minReadySeconds` (default 0) is how long a new Pod must stay **ready, without any container crashing**, before it counts as **available**. A rolling update only proceeds when Pods become available, so this slows the rollout down on purpose and catches apps that pass their readiness probe and then crash a few seconds later:

```yaml
# file: deploy/minready.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: careful
spec:
  replicas: 2
  minReadySeconds: 5
  selector:
    matchLabels:
      app: careful
  template:
    metadata:
      labels:
        app: careful
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:1.0.0
        args: ["-listen=:5678", "-text=careful"]
        readinessProbe:
          tcpSocket:
            port: 5678
          periodSeconds: 1
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f deploy/minready.yaml
deployment.apps/careful created
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=2 deployment/careful --timeout=60s
deployment.apps/careful condition met
$ kubectl get deployment careful -o jsonpath='ready={.status.readyReplicas} available={.status.availableReplicas}{"\n"}'
ready=2 available=
$ kubectl wait --for=condition=Available deployment/careful --timeout=60s
deployment.apps/careful condition met
$ kubectl get deployment careful -o jsonpath='ready={.status.readyReplicas} available={.status.availableReplicas}{"\n"}'
ready=2 available=2
$ kubectl delete deployment careful
deployment.apps "careful" deleted from default namespace
```

For a few seconds the Pods were ready but not yet available.

### progressDeadlineSeconds: detecting a stuck rollout

A rollout can get stuck: the new image does not exist, the new Pods crash, there is not enough capacity, a quota blocks them. `progressDeadlineSeconds` (default 600) is how long the Deployment may go **without progress** before it sets its `Progressing` condition to `False` with reason `ProgressDeadlineExceeded`. Kubernetes does **not** roll back by itself; the condition is a signal for you, your CI pipeline (`kubectl rollout status` exits with an error) or a progressive delivery tool ([guide 07](07-packaging-and-delivery.md)).

Push a broken image to `web`, with a short deadline:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch deployment web -p '{"spec":{"progressDeadlineSeconds":15}}'
deployment.apps/web patched
$ kubectl set image deployment/web nginx=nginx:9.99-does-not-exist
deployment.apps/web image updated
$ kubectl rollout status deployment/web --timeout=120s; echo "exit $?"
...
error: deployment "web" exceeded its progress deadline
exit 1
$ kubectl get deployment web -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
Available=True MinimumReplicasAvailable
Progressing=False ProgressDeadlineExceeded
$ kubectl get deployment web
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    4/4     1            4           <any>
$ kubectl get pods -l app.kubernetes.io/name=web --field-selector=status.phase=Pending -o jsonpath='{.items[0].spec.containers[0].image}: {.items[0].status.containerStatuses[0].state.waiting.message}{"\n"}' | cut -c1-60
nginx:9.99-does-not-exist: <any>
$ kubectl rollout undo deployment/web
Warning: resource deployments/web was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/web rolled back
$ kubectl rollout status deployment/web --timeout=120s
...
deployment "web" successfully rolled out
```

Thanks to `maxUnavailable: 0`, the service never lost capacity: 4 old Pods kept serving while the one new Pod failed to pull its image. With the default 25%, one old Pod would have been removed first. The undo removed the broken Pod.

Other Deployment status fields worth knowing: `observedGeneration` (see [guide 01](01-concepts-and-first-cluster.md)), `updatedReplicas`, `unavailableReplicas`, and `terminatingReplicas` (beta, on by default in 1.37), which counts old Pods that are still shutting down.

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl delete deployment web
deployment.apps "web" deleted from default namespace
```

## 19. StatefulSets

Deployment Pods are interchangeable: random names, shared (or no) storage, created and deleted in any order. Some software needs the opposite: a database primary and its replicas, a Kafka broker, a ZooKeeper or etcd member. Each instance has an **identity** that other members know it by, and **its own data** that must follow it. A **StatefulSet** provides:

- **Stable, ordinal names**: `kv-0`, `kv-1`, `kv-2`. A replaced Pod gets the same name.
- **Stable network identity**: with a *headless* Service, each Pod gets a DNS name, `kv-0.kv.default.svc.cluster.local`, that follows it across restarts and nodes.
- **Stable storage**: `volumeClaimTemplates` create one PersistentVolumeClaim per Pod (`data-kv-0`…), and a replaced Pod gets its own claim back.
- **Ordered operations** (by default): Pods are created one at a time in order 0, 1, 2 (each must be Running and Ready before the next), and deleted in reverse order.

A StatefulSet does **not** make the software inside clustered, replicated or backed up. It gives each instance a name and a disk; the database's own replication (or an operator, [guide 09](09-extending-kubernetes.md)) does the rest. Storage itself is in [guide 04](04-configuration-and-storage.md); kind's default StorageClass creates directories on the node.

```yaml
# file: sts/kv.yaml
apiVersion: v1
kind: Service
metadata:
  name: kv                         # the "governing" Service of the StatefulSet
spec:
  clusterIP: None                  # headless: DNS returns the Pod IPs, one name per Pod
  selector:
    app: kv
  ports:
  - name: http
    port: 8080
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kv
spec:
  serviceName: kv                  # must name the headless Service
  replicas: 3
  selector:
    matchLabels:
      app: kv
  template:
    metadata:
      labels:
        app: kv
    spec:
      terminationGracePeriodSeconds: 3
      containers:
      - name: server
        image: busybox:1.37.0
        command:
        - sh
        - -c
        - |
          # Write the file only on the very first start of this identity.
          [ -f /data/index.html ] || echo "data of $(hostname), created at first boot" > /data/index.html
          exec httpd -f -p 8080 -h /data
        ports:
        - name: http
          containerPort: 8080
        readinessProbe:
          tcpSocket:
            port: http
          periodSeconds: 1
        volumeMounts:
        - name: data
          mountPath: /data
  volumeClaimTemplates:            # one PVC per Pod: data-kv-0, data-kv-1, ...
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 64Mi
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f sts/kv.yaml
service/kv created
statefulset.apps/kv created
$ kubectl rollout status statefulset/kv --timeout=180s
...
partitioned roll out complete: 3 new pods have been updated...
$ kubectl get pods -l app=kv --sort-by=.metadata.creationTimestamp -o custom-columns=NAME:.metadata.name,INDEX:.metadata.labels.apps\\.kubernetes\\.io/pod-index,READY:.status.containerStatuses[0].ready
NAME   INDEX   READY
kv-0   0       true
kv-1   1       true
kv-2   2       true
$ kubectl get pvc -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,CAPACITY:.status.capacity.storage --sort-by=.metadata.name
NAME        STATUS   CAPACITY
data-kv-0   Bound    64Mi
data-kv-1   Bound    64Mi
data-kv-2   Bound    64Mi
$ kubectl events --for statefulset/kv -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | grep 'Create Pod'
Create Pod kv-0 in StatefulSet kv successful
Create Pod kv-1 in StatefulSet kv successful
Create Pod kv-2 in StatefulSet kv successful
```

The Pods were created in order, each one only after the previous was ready. Each Pod carries its ordinal in the `apps.kubernetes.io/pod-index` label (and `statefulset.kubernetes.io/pod-name` with its name), useful for selecting one specific member with a Service.

### Stable network identity

The headless Service gives every Pod its own DNS name, `<pod>.<service>.<namespace>.svc.cluster.local`, and the Service name itself resolves to all ready Pods:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ { kubectl run dns-client --image=busybox:1.37.0 --restart=Never -- sh -c 'sleep 1; for i in 0 1 2; do wget -qO- http://kv-$i.kv:8080/; done; nslookup kv.default.svc.cluster.local | grep -c "^Address: "' > /dev/null && kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/dns-client --timeout=90s > /dev/null && kubectl logs dns-client; kubectl delete pod dns-client > /dev/null; }
data of kv-0, created at first boot
data of kv-1, created at first boot
data of kv-2, created at first boot
3
```

Clients (or other members of a database cluster) can address `kv-0.kv` directly, for example "the primary is always member 0".

### Stable storage: a Pod keeps its data

Delete `kv-1`. The StatefulSet recreates a Pod with the **same name**, which mounts the **same claim**, so the file written at first boot is still there:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl exec kv-1 -- sh -c 'echo "written later by kv-1" >> /data/index.html'
$ kubectl get pod kv-1 -o jsonpath='{.metadata.uid}' > kv1-uid-before.txt; kubectl delete pod kv-1
pod "kv-1" deleted from default namespace
$ until kubectl get pod kv-1 >/dev/null 2>&1; do sleep 1; done; kubectl wait --for=condition=Ready pod/kv-1 --timeout=90s
pod/kv-1 condition met
$ kubectl exec kv-1 -- cat /data/index.html
data of kv-1, created at first boot
written later by kv-1
$ [ "$(kubectl get pod kv-1 -o jsonpath='{.metadata.uid}')" != "$(cat kv1-uid-before.txt)" ] && echo "same name, new Pod (new UID), same data"
same name, new Pod (new UID), same data
```

The `until` loop matters: `kubectl delete` returns as soon as the old Pod is gone, and for a moment no Pod named `kv-1` exists. `kubectl wait` on a missing object fails at once with `NotFound` instead of waiting, so first wait until the StatefulSet has created the replacement.


### Scaling: reverse order, claims are kept

Scaling down deletes the highest ordinals first, one at a time. The claims stay, so scaling up again brings the old data back:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl scale statefulset kv --replicas=1
statefulset.apps/kv scaled
$ kubectl wait --for=delete pod/kv-2 pod/kv-1 --timeout=90s
pod/kv-2 condition met
pod/kv-1 condition met
$ kubectl events --for statefulset/kv -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | grep 'Delete Pod'
Delete Pod kv-2 in StatefulSet kv successful
Delete Pod kv-1 in StatefulSet kv successful
$ kubectl get pvc --no-headers -o custom-columns=NAME:.metadata.name --sort-by=.metadata.name
data-kv-0
data-kv-1
data-kv-2
$ kubectl scale statefulset kv --replicas=3
statefulset.apps/kv scaled
$ kubectl rollout status statefulset/kv --timeout=180s > /dev/null; kubectl exec kv-1 -- cat /data/index.html
data of kv-1, created at first boot
written later by kv-1
```

Keeping claims is the safe default: data is never deleted by accident. The **`persistentVolumeClaimRetentionPolicy`** (stable since 1.32) changes that, separately for deleting the StatefulSet and for scaling down:

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain   # or Delete: remove the PVCs when the StatefulSet is deleted
    whenScaled: Delete    # or Retain: remove the PVC of each Pod removed by a scale-down
```

### Updates: rolling, partitioned, OnDelete

A StatefulSet's `updateStrategy` is `RollingUpdate` (default) or `OnDelete`:

- **RollingUpdate** replaces Pods one at a time **from the highest ordinal down**, waiting for each to be ready. `rollingUpdate.maxUnavailable` (beta, on by default in 1.37) allows more than one at a time.
- **`rollingUpdate.partition: N`** updates only Pods with an ordinal **≥ N**; lower ones keep the old revision, even if deleted and recreated. This is the tool for **canaries** and **staged rollouts** of stateful software: update `kv-2`, check it, lower the partition, continue.
- **OnDelete** never replaces Pods by itself; a Pod gets the new template when you delete it. For software whose operator wants to control every restart.

A partitioned update of `kv`:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch statefulset kv -p '{"spec":{"updateStrategy":{"type":"RollingUpdate","rollingUpdate":{"partition":2}}}}'
statefulset.apps/kv patched
$ kubectl set env statefulset/kv RELEASE=2
statefulset.apps/kv env updated
$ kubectl rollout status statefulset/kv --timeout=120s
...
partitioned roll out complete: 1 new pods have been updated...
$ kubectl get pods -l app=kv -o custom-columns=NAME:.metadata.name,RELEASE:.spec.containers[0].env[0].value --sort-by=.metadata.name
NAME   RELEASE
kv-0   <none>
kv-1   <none>
kv-2   2
$ kubectl get statefulset kv -o jsonpath='current={.status.currentRevision} update={.status.updateRevision} updated={.status.updatedReplicas}{"\n"}' | sed -E 's/kv-[a-z0-9]+/kv-REV/g'
current=kv-REV update=kv-REV updated=1
$ kubectl patch statefulset kv -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
statefulset.apps/kv patched
$ kubectl rollout status statefulset/kv --timeout=180s
...
partitioned roll out complete: 3 new pods have been updated...
$ kubectl get pods -l app=kv -o custom-columns=NAME:.metadata.name,RELEASE:.spec.containers[0].env[0].value --sort-by=.metadata.name
NAME   RELEASE
kv-0   2
kv-1   2
kv-2   2
```

Revisions of StatefulSets (and DaemonSets) are stored as **ControllerRevision** objects, not ReplicaSets; `kubectl rollout history` and `undo` work on them too.

### Other StatefulSet settings

```yaml
spec:
  podManagementPolicy: Parallel   # default OrderedReady; Parallel creates/deletes all Pods at once
  ordinals:
    start: 1                      # number Pods from 1 instead of 0 (stable since 1.31)
  minReadySeconds: 10             # like Deployments
  revisionHistoryLimit: 5
```

`Parallel` is for software that does not need ordered startup (most modern clustered systems discover each other), and makes scaling much faster. It only affects scaling; updates still follow `updateStrategy`.

A StatefulSet whose Pod is **stuck** (failing readiness, image error) blocks the ordered rollout: the controller waits forever for it. After fixing the template, you may have to delete the stuck Pod by hand so it is recreated with the fixed template. And never `--force` delete a StatefulSet Pod on a node that might still be running it: the replacement with the same identity could run alongside the old one.

Clean up; note that the claims have to be deleted separately:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl delete -f sts/kv.yaml
service "kv" deleted from default namespace
statefulset.apps "kv" deleted from default namespace
$ kubectl get pvc --no-headers | wc -l
3
$ kubectl delete pvc -l app=kv
persistentvolumeclaim "data-kv-0" deleted from default namespace
persistentvolumeclaim "data-kv-1" deleted from default namespace
persistentvolumeclaim "data-kv-2" deleted from default namespace
```

(PVCs created from `volumeClaimTemplates` get the template's labels plus the Pod's selector labels, which is why `-l app=kv` finds them.)

## 20. DaemonSets

A **DaemonSet** runs one Pod on every node (or every node that matches a selector), and adds a Pod automatically when a node joins. It is for node-level agents: log collectors (Fluent Bit, Vector), monitoring (node-exporter, the Datadog agent), network plugins (kindnet, Calico, Cilium), CSI node drivers, kube-proxy itself.

```yaml
# file: ds/node-agent.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1            # nodes updated at a time (default 1)
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      terminationGracePeriodSeconds: 2
      containers:
      - name: agent
        image: busybox:1.37.0
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        command: ["sh", "-c", "echo collecting on $NODE_NAME; trap 'exit 0' TERM; sleep 3600 & wait"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f ds/node-agent.yaml
daemonset.apps/node-agent created
$ kubectl rollout status daemonset/node-agent --timeout=90s
...
daemon set "node-agent" successfully rolled out
$ kubectl get daemonset node-agent
NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
node-agent   2         2         2       2            2           <none>          <any>
$ kubectl get pods -l app=node-agent -o custom-columns=NODE:.spec.nodeName --sort-by=.spec.nodeName
NODE
g02-worker
g02-worker2
```

Three nodes, two Pods: the control-plane node has a **taint**, `node-role.kubernetes.io/control-plane:NoSchedule`, that keeps ordinary Pods away, and our Pods do not tolerate it ([guide 05](05-scheduling-resources-autoscaling.md)). Agents that must run everywhere (like kube-proxy and kindnet) add a toleration:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl get node g02-control-plane -o jsonpath='{.spec.taints}{"\n"}'
[{"effect":"NoSchedule","key":"node-role.kubernetes.io/control-plane"}]
$ kubectl get pods -l app=node-agent -o jsonpath='{.items[0].metadata.labels.controller-revision-hash}' > old-hash.txt
$ kubectl patch daemonset node-agent --type=json -p '[{"op":"add","path":"/spec/template/spec/tolerations","value":[{"key":"node-role.kubernetes.io/control-plane","operator":"Exists","effect":"NoSchedule"}]}]'
daemonset.apps/node-agent patched
$ kubectl rollout status daemonset/node-agent --timeout=120s
...
daemon set "node-agent" successfully rolled out
$ kubectl wait --for=delete pod -l app=node-agent,controller-revision-hash=$(cat old-hash.txt) --timeout=60s > /dev/null 2>&1; kubectl get pods -l app=node-agent -o custom-columns=NODE:.spec.nodeName --sort-by=.spec.nodeName
NODE
g02-control-plane
g02-worker
g02-worker2
$ kubectl logs -l app=node-agent --prefix | sed -E 's/node-agent-[a-z0-9]+/node-agent-X/' | sort
[pod/node-agent-X/agent] collecting on g02-control-plane
[pod/node-agent-X/agent] collecting on g02-worker
[pod/node-agent-X/agent] collecting on g02-worker2
```

Changing the tolerations changed the template, so the DaemonSet also replaced the two existing Pods, one node at a time (`maxUnavailable: 1`). `rollout status` returns when the new Pods are ready, while the old ones may still be terminating: the `kubectl wait --for=delete` on the old revision's label (`controller-revision-hash`, the DaemonSet equivalent of `pod-template-hash`) waits for them to be gone before listing. DaemonSet Pods also get some tolerations **automatically**, so that an agent keeps running on a node that is in trouble (where it is often needed most):

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl get pods -l app=node-agent -o jsonpath='{range .items[0].spec.tolerations[*]}{.key} {.effect}{"\n"}{end}'
node-role.kubernetes.io/control-plane NoSchedule
node.kubernetes.io/not-ready NoExecute
node.kubernetes.io/unreachable NoExecute
node.kubernetes.io/disk-pressure NoSchedule
node.kubernetes.io/memory-pressure NoSchedule
node.kubernetes.io/pid-pressure NoSchedule
node.kubernetes.io/unschedulable NoSchedule
```

### Running on some nodes only

A `nodeSelector` (or node affinity) in the template restricts the DaemonSet to matching nodes. Labelling a node adds a Pod there; removing the label removes it:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch daemonset node-agent -p '{"spec":{"template":{"spec":{"nodeSelector":{"agent":"yes"}}}}}'
daemonset.apps/node-agent patched
$ kubectl wait --for=jsonpath='{.status.desiredNumberScheduled}'=0 daemonset/node-agent --timeout=60s
daemonset.apps/node-agent condition met
$ kubectl wait --for=delete pod -l app=node-agent --timeout=60s > /dev/null 2>&1; kubectl get pods -l app=node-agent
No resources found in default namespace.
$ kubectl label node g02-worker2 agent=yes
node/g02-worker2 labeled
$ kubectl rollout status daemonset/node-agent --timeout=90s > /dev/null; kubectl get pods -l app=node-agent -o custom-columns=NODE:.spec.nodeName --no-headers
g02-worker2
$ kubectl label node g02-worker2 agent-
node/g02-worker2 unlabeled
$ kubectl delete daemonset node-agent
daemonset.apps "node-agent" deleted from default namespace
```

### Updates

- `RollingUpdate` (default): replace Pods node by node. `maxUnavailable` (default 1, or a percentage) sets how many nodes may be without a ready agent at once. `maxSurge` (default 0) lets the new Pod start **before** the old one on the same node is stopped, which avoids a gap for agents that support two instances at once (not for agents using a host port, which would clash).
- `OnDelete`: a node's Pod is replaced only when you delete it; useful for agents whose restart you want to schedule (a CNI plugin on a busy node).
- `minReadySeconds` works as in Deployments, and `kubectl rollout status/history/undo` work on DaemonSets.

## 21. Jobs

A **Job** runs Pods until a given number of them **succeed**. Failed Pods are retried (with back-off: 10 s, 20 s, 40 s… up to 6 minutes) until `backoffLimit` is reached. Jobs are for migrations, batch processing, report generation, test runs: anything that has an end.

The Pod template must have `restartPolicy: OnFailure` (failed containers are restarted inside the same Pod) or `Never` (each failure is a new Pod; easier to debug, required for most advanced features).

### A simple Job

```yaml
# file: jobs/simple.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
spec:
  backoffLimit: 2                   # retries before the Job is marked failed (default 6)
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo processing; sleep 1; echo finished"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/simple.yaml
job.batch/hello-job created
$ kubectl wait --for=condition=Complete job/hello-job --timeout=60s
job.batch/hello-job condition met
$ kubectl get job hello-job
NAME        STATUS     COMPLETIONS   DURATION   AGE
hello-job   Complete   1/1           <any>   <any>
$ kubectl logs job/hello-job
processing
finished
$ kubectl get pods -l batch.kubernetes.io/job-name=hello-job -o custom-columns=PHASE:.status.phase,CONTROLLED-BY:.metadata.ownerReferences[0].kind
PHASE       CONTROLLED-BY
Succeeded   Job
$ kubectl get job hello-job -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
SuccessCriteriaMet=True
Complete=True
```

The Job's Pods carry the labels `batch.kubernetes.io/job-name` and `batch.kubernetes.io/controller-uid`. They are kept after completion (so you can read their logs) until the Job is deleted. A finished Job has the condition `Complete` or `Failed` (preceded by `SuccessCriteriaMet` or `FailureTarget` while remaining Pods are being cleaned up). A Job's `spec.template` is immutable: to run it again, delete and recreate it (or use `kubectl replace --force`).

### Completions and parallelism

`completions` is how many Pods must succeed (default 1); `parallelism` how many run at once (default 1). Leaving `completions` unset with `parallelism > 1` makes a **work-queue** Job: Pods coordinate through an external queue, and the Job is done when one succeeds and the rest have exited.

```yaml
# file: jobs/parallel.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-job
spec:
  completions: 6
  parallelism: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo item done by $HOSTNAME; sleep 2"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/parallel.yaml
job.batch/parallel-job created
$ kubectl wait --for=jsonpath='{.status.active}'=2 job/parallel-job --timeout=60s
job.batch/parallel-job condition met
$ kubectl wait --for=condition=Complete job/parallel-job --timeout=120s
job.batch/parallel-job condition met
$ kubectl get job parallel-job -o jsonpath='succeeded={.status.succeeded} failed={.status.failed}{"\n"}'
succeeded=6 failed=
$ kubectl get pods -l batch.kubernetes.io/job-name=parallel-job --no-headers | wc -l
6
```

### Failure: backoffLimit and activeDeadlineSeconds

```yaml
# file: jobs/failing.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: always-fails
spec:
  backoffLimit: 2                       # 1 try + 2 retries
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo 'cannot connect'; exit 1"]
---
apiVersion: batch/v1
kind: Job
metadata:
  name: too-slow
spec:
  activeDeadlineSeconds: 5              # the whole Job, retries included
  template:
    spec:
      restartPolicy: Never
      terminationGracePeriodSeconds: 1
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/failing.yaml
job.batch/always-fails created
job.batch/too-slow created
$ kubectl wait --for=condition=Failed job/always-fails job/too-slow --timeout=180s
job.batch/always-fails condition met
job.batch/too-slow condition met
$ kubectl get jobs always-fails too-slow -o custom-columns=NAME:.metadata.name,FAILED:.status.failed,REASON:.status.conditions[-1:].reason
NAME           FAILED   REASON
always-fails   3        BackoffLimitExceeded
too-slow       1        DeadlineExceeded
$ kubectl delete job always-fails too-slow parallel-job hello-job
job.batch "always-fails" deleted from default namespace
job.batch "too-slow" deleted from default namespace
job.batch "parallel-job" deleted from default namespace
job.batch "hello-job" deleted from default namespace
```

Three Pods failed (one try plus two retries) before `BackoffLimitExceeded`; the slow Job was stopped by its deadline. With `restartPolicy: OnFailure`, retries are container restarts inside one Pod and count against the same `backoffLimit`, but a failed Job then leaves no failed Pods to inspect, which is why `Never` is usually preferred.

### Indexed Jobs

With `completionMode: Indexed`, each Pod gets an **index** from 0 to `completions - 1`, in the `JOB_COMPLETION_INDEX` environment variable, the `batch.kubernetes.io/job-completion-index` annotation and label, and the hostname `<job>-<index>`. The Job is complete when every index has succeeded once. It is the simplest way to split static work ("shard 3 of 10", "file number 7"):

```yaml
# file: jobs/indexed.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: shards
spec:
  completionMode: Indexed
  completions: 4
  parallelism: 4
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: busybox:1.37.0
        command: ["sh", "-c", "echo \"shard $JOB_COMPLETION_INDEX of 4 on host $(hostname)\""]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/indexed.yaml
job.batch/shards created
$ kubectl wait --for=condition=Complete job/shards --timeout=90s
job.batch/shards condition met
$ kubectl logs -l batch.kubernetes.io/job-name=shards | sort
shard 0 of 4 on host shards-0
shard 1 of 4 on host shards-1
shard 2 of 4 on host shards-2
shard 3 of 4 on host shards-3
$ kubectl get job shards -o jsonpath='completedIndexes={.status.completedIndexes}{"\n"}'
completedIndexes=0-3
```

The Pod names have a random suffix (`shards-2-x7k9q`), but the **hostname** inside each Pod is the stable `shards-<index>`. Add a headless Service and set `subdomain` in the Pod template, and each index also gets a DNS name (`shards-2.<service>`), which is how indexed workers of MPI or PyTorch-style distributed jobs find each other.

### Backoff limit per index

In an Indexed Job, `backoffLimitPerIndex` (stable since 1.33) gives each index its own retry budget, so one bad shard does not use up the retries of all the others, and the others still run to the end. `maxFailedIndexes` stops the whole Job early when too many indexes have failed:

```yaml
# file: jobs/per-index.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: per-index
spec:
  completionMode: Indexed
  completions: 4
  parallelism: 4
  backoffLimitPerIndex: 1               # each index: 1 try + 1 retry
  maxFailedIndexes: 2
  template:
    spec:
      restartPolicy: Never              # required with backoffLimitPerIndex
      containers:
      - name: worker
        image: busybox:1.37.0
        command: ["sh", "-c", "if [ $JOB_COMPLETION_INDEX = 2 ]; then echo 'bad input in shard 2'; exit 1; fi; echo ok"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/per-index.yaml
job.batch/per-index created
$ kubectl wait --for=condition=Failed job/per-index --timeout=120s
job.batch/per-index condition met
$ kubectl get job per-index -o jsonpath='completed={.status.completedIndexes} failed={.status.failedIndexes} failedPods={.status.failed} reason={.status.conditions[-1:].reason}{"\n"}'
completed=0,1,3 failed=2 failedPods=2 reason=FailedIndexes
$ kubectl delete job shards per-index
job.batch "shards" deleted from default namespace
job.batch "per-index" deleted from default namespace
```

Indexes 0, 1 and 3 succeeded; index 2 failed twice and is listed in `failedIndexes`; the Job as a whole is `Failed` with reason `FailedIndexes`, and you know exactly which shard to look at.

### Pod failure policy

Not all failures deserve a retry. A **`podFailurePolicy`** (stable since 1.31) inspects each failed Pod and decides, by exit code or Pod condition:

- `FailJob`: fail the whole Job now (a bug or bad configuration: retrying is pointless);
- `Ignore`: do not count this failure against `backoffLimit` (the Pod was evicted or preempted: not the app's fault);
- `FailIndex`: fail only this index (with `backoffLimitPerIndex`);
- `Count`: the default behaviour.

```yaml
# file: jobs/failure-policy.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: failure-policy
spec:
  backoffLimit: 6
  podFailurePolicy:
    rules:
    - action: FailJob                    # exit 42 = "invalid configuration": stop now
      onExitCodes:
        containerName: main
        operator: In
        values: [42]
    - action: Ignore                     # evicted/preempted Pods do not count
      onPodConditions:
      - type: DisruptionTarget
  template:
    spec:
      restartPolicy: Never               # required with podFailurePolicy
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["sh", "-c", "echo 'config file invalid'; exit 42"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/failure-policy.yaml
job.batch/failure-policy created
$ kubectl wait --for=condition=Failed job/failure-policy --timeout=60s
job.batch/failure-policy condition met
$ kubectl get job failure-policy -o jsonpath='failed={.status.failed} reason={.status.conditions[-1:].reason}{"\n"}message={.status.conditions[-1:].message}{"\n"}'
failed=1 reason=PodFailurePolicy
message=Container main for pod default/failure-policy-<any> failed with exit code 42 matching FailJob rule at index 0
$ kubectl delete job failure-policy
job.batch "failure-policy" deleted from default namespace
```

One Pod, not seven: the policy recognised a non-retriable error. With a pod failure policy, the Job also uses `podReplacementPolicy: Failed` (below).

### Success policy

The opposite question: when is a Job "good enough"? A **`successPolicy`** (stable since 1.33, Indexed Jobs only) declares the Job successful as soon as certain indexes, or a certain number of them, have succeeded, and stops the rest. Typical uses: a leader/worker computation where only the leader's result matters, or "any 2 of 5 attempts".

```yaml
# file: jobs/success-policy.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: leader-decides
spec:
  completionMode: Indexed
  completions: 3
  parallelism: 3
  successPolicy:
    rules:
    - succeededIndexes: "0"             # index 0 (the leader) succeeding is enough
  template:
    spec:
      restartPolicy: Never
      terminationGracePeriodSeconds: 1
      containers:
      - name: main
        image: busybox:1.37.0
        # The leader finishes quickly; the workers would run for an hour.
        command: ["sh", "-c", "if [ $JOB_COMPLETION_INDEX = 0 ]; then sleep 2; echo leader done; else sleep 3600; fi"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/success-policy.yaml
job.batch/leader-decides created
$ kubectl wait --for=condition=Complete job/leader-decides --timeout=90s
job.batch/leader-decides condition met
$ kubectl get job leader-decides -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}completed={.status.completedIndexes} succeeded={.status.succeeded}{"\n"}'
SuccessCriteriaMet=True SuccessPolicy
Complete=True SuccessPolicy
completed=0 succeeded=1
$ kubectl delete job leader-decides
job.batch "leader-decides" deleted from default namespace
```

Rules can combine `succeededIndexes` (a list like `"0,2-4"`) and `succeededCount` ("at least N of those"). If a failure policy terminates the Job first, the failure wins.

### Cleaning up: ttlSecondsAfterFinished

Finished Jobs and their Pods stay forever unless something deletes them. `ttlSecondsAfterFinished` lets the TTL controller delete a Job (and, through owner references, its Pods) that many seconds after it finishes, successfully or not. CronJobs have their own history limits instead ([section 22](#22-cronjobs)).

```yaml
# file: jobs/ttl.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: short-lived
spec:
  ttlSecondsAfterFinished: 5
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: main
        image: busybox:1.37.0
        command: ["echo", "done"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f jobs/ttl.yaml
job.batch/short-lived created
$ kubectl wait --for=condition=Complete job/short-lived --timeout=60s
job.batch/short-lived condition met
$ kubectl wait --for=delete job/short-lived --timeout=60s
job.batch/short-lived condition met
$ kubectl get pods -l batch.kubernetes.io/job-name=short-lived
No resources found in default namespace.
```

### Suspending, and other Job features

`spec.suspend: true` creates a Job without starting Pods (or stops the running ones, which are terminated); setting it back to `false` starts it. Queueing systems such as Kueue use this to admit Jobs when capacity is available.

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl create job later --image=busybox:1.37.0 --dry-run=client -o json -- echo "finally running" | python3 -c 'import json,sys; j=json.load(sys.stdin); j["spec"]["suspend"]=True; print(json.dumps(j))' | kubectl apply -f -
job.batch/later created
$ kubectl get job later -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}active={.status.active}{"\n"}'
Suspended=True
active=
$ kubectl patch job later -p '{"spec":{"suspend":false}}'
job.batch/later patched
$ kubectl wait --for=condition=Complete job/later --timeout=60s
job.batch/later condition met
$ kubectl logs job/later
finally running
$ kubectl delete job later
job.batch "later" deleted from default namespace
```

More fields, briefly:

- **`podReplacementPolicy`** (stable since 1.34): `TerminatingOrFailed` (default) creates a replacement as soon as a Pod starts terminating; `Failed` waits until the old Pod has fully stopped. Use `Failed` when two Pods of the same task must never run at once (or when they would compete for scarce resources such as GPUs). It is the only allowed value with a pod failure policy.
- **`managedBy`** (stable since 1.35): hand the Job to an external controller (for example MultiKueue, which runs it on another cluster); the built-in controller ignores it.
- **Elastic Indexed Jobs**: `completions` and `parallelism` of an Indexed Job may be changed together (keeping them equal) to scale it.
- `kubectl create job NAME --from=cronjob/CRON` starts a one-off Job from a CronJob's template ([section 22](#22-cronjobs)).

## 22. CronJobs

A **CronJob** creates a Job on a schedule. It is a thin layer: a schedule, a policy for overlaps and history, and a `jobTemplate`.

```yaml
# file: cron/report.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: report
spec:
  schedule: "* * * * *"               # every minute (min hour day-of-month month day-of-week)
  timeZone: Etc/UTC                   # IANA time zone; default is the controller manager's zone
  concurrencyPolicy: Forbid           # skip a run while the previous one is still running
  startingDeadlineSeconds: 30         # a run that cannot start within 30 s is skipped
  successfulJobsHistoryLimit: 2       # finished Jobs kept (default 3)
  failedJobsHistoryLimit: 1           # failed Jobs kept (default 1)
  jobTemplate:
    spec:
      backoffLimit: 1
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: report
            image: busybox:1.37.0
            command: ["sh", "-c", "echo report generated at $(date -u +%H:%M)"]
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f cron/report.yaml
cronjob.batch/report created
$ kubectl get cronjob report
NAME     SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
report   * * * * *   Etc/UTC    False     0        <none>          <any>
$ kubectl wait --for=jsonpath='{.status.lastSuccessfulTime}' cronjob/report --timeout=150s
cronjob.batch/report condition met
$ kubectl get jobs -l batch.kubernetes.io/job-name -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].kind | grep CronJob
report-<any>   CronJob
$ kubectl logs job/$(kubectl get jobs -o jsonpath='{.items[?(@.metadata.ownerReferences[0].name=="report")].metadata.name}' | cut -d' ' -f1)
report generated at <any>
```

The Job's name is the CronJob's name plus the scheduled time in minutes since the Unix epoch, so each scheduled run has a unique, predictable name.

### Schedule syntax and time zones

Five fields: minute (0–59), hour (0–23), day of month (1–31), month (1–12 or JAN–DEC), day of week (0–6, Sunday = 0, or SUN–SAT). Each field takes `*`, a value, a list `1,15`, a range `1-5`, or a step `*/15`. Macros: `@hourly`, `@daily` (`@midnight`), `@weekly`, `@monthly`, `@yearly` (`@annually`). Examples: `*/5 * * * *` (every 5 minutes), `30 2 * * *` (02:30 every day), `0 9 * * MON-FRI` (09:00 on weekdays), `0 0 1 * *` (midnight on the 1st of every month). If both day-of-month and day-of-week are restricted, a run happens when *either* matches (classic cron behaviour).

`timeZone` (stable since 1.27) takes an IANA name such as `Europe/Rome` or `America/New_York`; without it, the schedule uses the time zone of the kube-controller-manager process, which on managed clusters is usually UTC but is not guaranteed. Always set it. Daylight-saving time changes can skip or repeat a run for schedules inside the jumped hour. Writing `CRON_TZ=` or `TZ=` inside `schedule` is rejected; use the field:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl create cronjob bad-tz --image=busybox:1.37.0 --schedule="TZ=Europe/Rome 0 9 * * *" --dry-run=server -- echo hi 2>&1 | grep -o 'cannot use.*'
cannot use TZ or CRON_TZ in schedule, use timeZone field instead
$ kubectl create cronjob bad-zone --image=busybox:1.37.0 --schedule="0 9 * * *" --dry-run=client -o json -- echo hi | python3 -c 'import json,sys; c=json.load(sys.stdin); c["spec"]["timeZone"]="Mars/Olympus_Mons"; print(json.dumps(c))' | kubectl apply --dry-run=server -f - 2>&1 | grep -o 'spec.timeZone.*'
spec.timeZone: Invalid value: "Mars/Olympus_Mons": unknown time zone Mars/Olympus_Mons
```

### Concurrency, deadlines and history

- **`concurrencyPolicy`**: `Allow` (default: runs may overlap), `Forbid` (skip the new run if the previous is still running), `Replace` (stop the running Job and start the new one). Most jobs that touch shared state want `Forbid`.
- **`startingDeadlineSeconds`**: if a run could not start on time (controller down, `Forbid` blocking it), it is still started within this many seconds, otherwise skipped. Without it, a controller that was down for a long time catches up on missed runs, but if more than 100 runs were missed the CronJob logs an error and stops scheduling: set a deadline.
- **History limits** keep the last N successful and failed Jobs (with their Pods and logs); older ones are deleted.
- Jobs should be **idempotent**: CronJobs guarantee "about once", not "exactly once". Rarely a run can be created twice or skipped.

### Running one now, and suspending

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl create job report-manual --from=cronjob/report
job.batch/report-manual created
$ kubectl wait --for=condition=Complete job/report-manual --timeout=60s
job.batch/report-manual condition met
$ kubectl logs job/report-manual
report generated at <any>
$ kubectl get job report-manual -o jsonpath='{.metadata.annotations.cronjob\.kubernetes\.io/instantiate}{"\n"}'
manual
$ kubectl patch cronjob report -p '{"spec":{"suspend":true}}'
cronjob.batch/report patched
$ kubectl get cronjob report -o custom-columns=NAME:.metadata.name,SUSPEND:.spec.suspend
NAME     SUSPEND
report   true
$ kubectl get job report-manual -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}{"\n"}'
CronJob/report
$ kubectl delete cronjob report
cronjob.batch "report" deleted from default namespace
$ kubectl wait --for=delete job/report-manual --timeout=60s > /dev/null; kubectl get jobs
No resources found in default namespace.
```

`kubectl create job --from=cronjob/...` is how you test a CronJob or re-run a failed night's report without waiting. `kubectl` gives the manual Job an owner reference to the CronJob, so deleting the CronJob garbage-collects it along with the scheduled Jobs. Suspending stops future runs without deleting anything; runs missed while suspended count as missed when you resume, which `startingDeadlineSeconds` limits.

## 23. Graceful shutdown end to end

[Section 12](#12-termination-sigterm-and-the-grace-period) described the race at the heart of every Pod shutdown: the kubelet sends SIGTERM to the app *at the same time* as the endpoint of the Pod is being removed from every Service, kube-proxy rule and load balancer. Those updates travel through the API server, the EndpointSlice controller and a watch on every node, and take from milliseconds to seconds. An app that stops listening the moment it receives SIGTERM refuses the connections that are still on their way. Multiplied by every Pod of every rollout, scale-down and node drain, that is a steady trickle of errors.

The cure has four parts, and they work together:

1. **Keep serving for a few seconds after SIGTERM** (or use a `preStop` sleep, which delays the SIGTERM itself). New connections still arriving are served normally.
2. **Fail the readiness probe** during that time. Kubernetes already marks a terminating Pod's endpoints as not ready, but other load balancers (an ingress controller, a cloud load balancer with its own health checks) learn it this way.
3. **Then stop accepting, finish in-flight requests, and exit 0**.
4. **Set `terminationGracePeriodSeconds`** larger than the delay plus the longest request.

The `orders-api` service of this series does exactly that. Here is its code: a small HTTP service written with the Python standard library, which section 25 deploys for real. On SIGTERM it marks itself not ready, keeps serving for `SHUTDOWN_DELAY` seconds, then shuts the server down and exits:

```python
# file: orders/api/app.py
"""orders-api: a tiny HTTP service for the Kubernetes guides (Python standard library only).

GET  /orders[?status=NEW]   list orders          POST /orders {"item": "..."}  create
GET  /orders/<id>           one order            POST /orders/<id>/ship         mark shipped
GET  /healthz/live          liveness             GET  /healthz/ready            readiness
GET  /version               version and pod name
On SIGTERM: report not-ready, wait SHUTDOWN_DELAY seconds for load balancers to
notice, finish in-flight requests, then exit 0.
"""
import json, os, signal, sys, threading, time
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

VERSION = os.environ.get("APP_VERSION", "dev")
POD = os.environ.get("POD_NAME", os.uname().nodename)
PORT = int(os.environ.get("PORT", "8080"))
SHUTDOWN_DELAY = float(os.environ.get("SHUTDOWN_DELAY", "5"))

orders, lock = {}, threading.Lock()
state = {"ready": True, "next_id": 1}

def log(msg, **kv):
    print(json.dumps({"msg": msg, "pod": POD, **kv}), flush=True)

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def send(self, code, body):
        data = json.dumps(body).encode() + b"\n"
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def log_message(self, fmt, *args):          # silence the default access log
        pass

    def do_GET(self):
        path, _, query = self.path.partition("?")
        if path == "/healthz/live":
            return self.send(200, {"status": "alive"})
        if path == "/healthz/ready":
            return self.send(200 if state["ready"] else 503,
                             {"status": "ready" if state["ready"] else "shutting down"})
        if path == "/version":
            return self.send(200, {"version": VERSION, "pod": POD})
        if path == "/orders":
            status = dict(p.split("=", 1) for p in query.split("&") if "=" in p).get("status")
            with lock:
                items = [o for o in orders.values() if status in (None, o["status"])]
            return self.send(200, items)
        if path.startswith("/orders/"):
            with lock:
                order = orders.get(path.split("/")[2])
            return self.send(200, order) if order else self.send(404, {"error": "not found"})
        self.send(404, {"error": "not found"})

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = json.loads(self.rfile.read(length) or b"{}")
        parts = self.path.strip("/").split("/")
        if parts == ["orders"]:
            with lock:
                oid = str(state["next_id"]); state["next_id"] += 1
                orders[oid] = {"id": oid, "item": body.get("item", "?"), "status": "NEW"}
                order = orders[oid]
            log("order created", id=oid)
            return self.send(201, order)
        if len(parts) == 3 and parts[0] == "orders" and parts[2] == "ship":
            with lock:
                order = orders.get(parts[1])
                if order:
                    order["status"] = "SHIPPED"
            if order:
                log("order shipped", id=parts[1])
            return self.send(200, order) if order else self.send(404, {"error": "not found"})
        self.send(404, {"error": "not found"})

server = ThreadingHTTPServer(("0.0.0.0", PORT), Handler)

def on_sigterm(signum, frame):
    def shutdown():
        log("SIGTERM received, failing readiness", delay=SHUTDOWN_DELAY)
        state["ready"] = False
        time.sleep(SHUTDOWN_DELAY)        # let endpoints and proxies stop sending traffic
        server.shutdown()                 # stop accepting, finish the serve loop
    threading.Thread(target=shutdown).start()

signal.signal(signal.SIGTERM, on_sigterm)
log("orders-api starting", version=VERSION, port=PORT)
server.serve_forever()
server.server_close()
log("orders-api stopped cleanly")
sys.exit(0)
```

```dockerfile
# file: orders/api/Dockerfile
FROM python:3.14-alpine
WORKDIR /app
COPY app.py .
USER 10001
EXPOSE 8080
ENTRYPOINT ["python", "-u", "app.py"]
```

Build the image and load it into the kind nodes. Locally built images have a single platform, so plain `kind load docker-image` works for them (unlike the pulled images in [section 2](#2-the-cluster-for-this-guide)):

```console
$ docker build -q -t orders-api:guide orders/api > /dev/null && kind load docker-image orders-api:guide --name g02 > /dev/null 2>&1 && echo loaded
loaded
```

Never use the `:latest` tag for images loaded into kind: it makes `imagePullPolicy` default to `Always`, and the node then tries to pull from Docker Hub instead of using the loaded image. A fixed tag like `:guide` keeps the default `IfNotPresent`.

A Deployment that uses everything above:

```yaml
# file: graceful/graceful.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: graceful
spec:
  replicas: 3
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: graceful
  template:
    metadata:
      labels:
        app: graceful
    spec:
      terminationGracePeriodSeconds: 20     # > SHUTDOWN_DELAY + longest request
      containers:
      - name: api
        image: orders-api:guide
        env:
        - name: SHUTDOWN_DELAY
          value: "5"
        ports:
        - name: http
          containerPort: 8080
        readinessProbe:
          httpGet:
            path: /healthz/ready
            port: http
          periodSeconds: 1
          failureThreshold: 1
---
apiVersion: v1
kind: Service
metadata:
  name: graceful
spec:
  selector:
    app: graceful
  ports:
  - port: 80
    targetPort: http
```

The test: a client Pod inside the cluster sends requests through the Service as fast as it can for 25 seconds, counting successes and failures, while we restart the whole Deployment (every Pod is replaced, so every Pod goes through a shutdown):

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f graceful/graceful.yaml
deployment.apps/graceful created
service/graceful created
$ kubectl rollout status deployment/graceful --timeout=120s
...
deployment "graceful" successfully rolled out
$ kubectl run load --image=busybox:1.37.0 --restart=Never -- sh -c 'ok=0; fail=0; end=$(($(date +%s)+25)); while [ $(date +%s) -lt $end ]; do if wget -q -T 2 -O /dev/null http://graceful/orders; then ok=$((ok+1)); else fail=$((fail+1)); fi; done; echo "ok=$ok failed=$fail"'
pod/load created
$ kubectl wait --for=condition=Ready pod/load --timeout=60s > /dev/null; kubectl rollout restart deployment/graceful
deployment.apps/graceful restarted
$ kubectl rollout status deployment/graceful --timeout=120s
...
deployment "graceful" successfully rolled out
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/load --timeout=90s
pod/load condition met
$ kubectl logs load
ok=<any> failed=0
```

Thousands of requests, zero failures, while all three Pods were replaced. The Pods that received SIGTERM are gone, and their logs with them (centralised logging, [guide 08](08-observability-and-troubleshooting.md), keeps them). To see one shutdown in the log, follow a Pod while deleting it:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl get pods -l app=graceful -o jsonpath='{.items[0].metadata.name}' > graceful-pod.txt
$ kubectl logs -f $(cat graceful-pod.txt) > graceful.log &
$ kubectl delete pod $(cat graceful-pod.txt)
pod "graceful-<any>" deleted from default namespace
$ cut -d, -f1 graceful.log
{"msg": "orders-api starting"
{"msg": "SIGTERM received
{"msg": "orders-api stopped cleanly"
$ kubectl delete -f graceful/graceful.yaml; kubectl delete pod load
deployment.apps "graceful" deleted from default namespace
service "graceful" deleted from default namespace
pod "load" deleted from default namespace
```

`kubectl delete pod` took about five seconds (the `SHUTDOWN_DELAY`), and the app exited cleanly long before the 20-second grace period. Without the delay, the same test usually shows a handful of failed requests per rollout, depending on timing: a race is not reproducible, which is exactly why it goes unnoticed until production. (That variant is not shown as a verified example for that reason.)

If you cannot change the app, put the delay in a **`preStop` hook** instead (`sleep: {seconds: 5}`): it runs before SIGTERM is sent, so the unmodified app keeps serving during the delay and receives SIGTERM after it. The grace period counts from the start of the hook, so increase it accordingly.

The same principles apply to other kinds of work:

- **Queue consumers** (like the `shipping` worker below): on SIGTERM, stop fetching new messages, finish (or hand back) the current one, then exit. Give them a grace period longer than the longest message.
- **Long-lived connections** (WebSockets, gRPC streams, HTTP keep-alive): send the protocol's "going away" signal (a close frame, GOAWAY, `Connection: close`) so clients reconnect elsewhere.
- **Batch Pods**: checkpoint progress so a restarted Pod can continue.
- A **PodDisruptionBudget** ([guide 05](05-scheduling-resources-autoscaling.md)) limits how many Pods voluntary evictions (node drains, cluster upgrades) may take down at once; graceful shutdown makes each of those evictions harmless.

## 24. In-place Pod resize

Changing a container's CPU or memory used to require a new Pod. Since Kubernetes 1.35 (stable; the feature appeared as alpha in 1.27), the **requests and limits of a running Pod can be changed in place**, through the Pod's `resize` subresource, often without even restarting the container. This is what lets the Vertical Pod Autoscaler and similar tools adjust resources without disruption ([guide 05](05-scheduling-resources-autoscaling.md) covers requests, limits and QoS in depth).

Each container's `resizePolicy` says, per resource, whether a change needs a container restart:

- `NotRequired` (default): apply the change to the running container (the kubelet updates its cgroup).
- `RestartContainer`: restart the container with the new value. Useful for memory, when the app reads its limit only at startup (the JVM heap size, for example).

```yaml
# file: resize/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: resize-demo
spec:
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sh", "-c", "trap 'exit 0' TERM; sleep 3600 & wait"]
    resizePolicy:
    - resourceName: cpu
      restartPolicy: NotRequired        # change CPU live
    - resourceName: memory
      restartPolicy: RestartContainer   # restart on memory change
    resources:
      requests:
        cpu: 100m
        memory: 32Mi
      limits:
        cpu: 200m
        memory: 64Mi
```

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f resize/pod.yaml
pod/resize-demo created
$ kubectl wait --for=condition=Ready pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/cpu.max
20000 100000
$ kubectl patch pod resize-demo --subresource resize -p '{"spec":{"containers":[{"name":"main","resources":{"requests":{"cpu":"150m"},"limits":{"cpu":"300m"}}}]}}'
pod/resize-demo patched
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].resources.limits.cpu}'=300m pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/cpu.max
30000 100000
$ kubectl get pod resize-demo -o jsonpath='restarts={.status.containerStatuses[0].restartCount} qos={.status.qosClass}{"\n"}'
restarts=0 qos=Burstable
```

The CPU limit went from 200m to 300m: the container's cgroup now allows 30 ms of CPU time per 100 ms period instead of 20 ms, and the container was not restarted. `spec` holds the **desired** resources and `status.containerStatuses[].resources` the **actual** ones; the kubelet also records what it has `allocatedResources`. Waiting until status matches spec is how you know the resize is done.

Memory, with `RestartContainer`:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch pod resize-demo --subresource resize -p '{"spec":{"containers":[{"name":"main","resources":{"requests":{"memory":"48Mi"},"limits":{"memory":"96Mi"}}}]}}'
pod/resize-demo patched
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].resources.limits.memory}'=96Mi pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl get pod resize-demo -o jsonpath='restarts={.status.containerStatuses[0].restartCount}{"\n"}'
restarts=1
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/memory.max
100663296
```

96 MiB = 100663296 bytes, applied by restarting the container (same Pod, same IP, same node).

What cannot be done, and how it shows:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch pod resize-demo -p '{"spec":{"containers":[{"name":"main","resources":{"limits":{"cpu":"400m"}}}]}}' 2>&1 | head -1 | cut -c1-100
The Pod "resize-demo" is invalid: spec: Forbidden: pod updates may not change fields other than `spe
$ kubectl patch pod resize-demo --subresource resize -p '{"spec":{"containers":[{"name":"main","resources":{"requests":{"cpu":"200m","memory":"96Mi"},"limits":{"cpu":"200m"}}}]}}' 2>&1 | cut -c1-120
The Pod "resize-demo" is invalid: spec: Invalid value: "Burstable": Pod QOS Class may not change as a result of resizing
$ kubectl patch pod resize-demo --subresource resize -p '{"spec":{"containers":[{"name":"main","resources":{"requests":{"cpu":"500"},"limits":{"cpu":"500"}}}]}}'
Error from server (Forbidden): pods "resize-demo" is forbidden: node didn't have enough allocatable resources: cpu, requested: 500000, allocatable: <any>
$ kubectl delete pod resize-demo
pod "resize-demo" deleted from default namespace
```

- Resources can only be changed through the **`resize` subresource** (`--subresource resize`); a normal update is rejected.
- The **QoS class** (Guaranteed, Burstable, BestEffort) must stay the same: you cannot turn a Burstable Pod into a Guaranteed one by resizing.
- A resize larger than the node's whole allocatable capacity (500 CPUs here, on a 12-CPU node) is refused straight away by the API server. A resize that fits the node in principle but not next to the other Pods is accepted and then marked by the kubelet with the condition **`PodResizePending`**: reason `Deferred` means "not now, retried when resources free up", reason `Infeasible` means "never on this node". While the kubelet applies a resize, the Pod has the condition `PodResizePending`'s sibling, `PodResizeInProgress`. (Since 1.37 an alpha feature lets the scheduler preempt lower-priority Pods to make room for a deferred resize.)
- Only CPU and memory can be resized, and decreasing a memory limit below current usage is refused by the kubelet (it would trigger an OOM kill).
- Resizing a **Pod** does not change its Deployment's template: the next rollout uses the template's values again. Controllers like the VPA keep both in step.

## 25. The orders system: first deployment

The running example of this series is a small **orders** system: an `orders-api` web service where orders are created, a PostgreSQL database, and a `shipping` worker that picks up new orders and ships them. This section deploys the two application components; the database arrives in [guide 04](04-configuration-and-storage.md), so for now `orders-api` keeps its orders **in memory**. Later guides add a proper Service and Ingress ([03](03-networking.md)), configuration and the database ([04](04-configuration-and-storage.md)), resources and autoscaling ([05](05-scheduling-resources-autoscaling.md)), security ([06](06-security.md)), packaging ([07](07-packaging-and-delivery.md)) and monitoring ([08](08-observability-and-troubleshooting.md)).

The `orders-api` image was built in [section 23](#23-graceful-shutdown-end-to-end). The `shipping` worker polls `orders-api` for new orders and ships them; on SIGTERM it finishes the current batch and exits:

```python
# file: orders/shipping/worker.py
"""shipping: a background worker that ships NEW orders (Python standard library only).

Every POLL_SECONDS it asks orders-api for NEW orders and ships them.
On SIGTERM it finishes the current batch and exits 0.
"""
import json, os, signal, sys, time, urllib.request

API = os.environ.get("ORDERS_API_URL", "http://orders-api")
POLL = float(os.environ.get("POLL_SECONDS", "2"))
POD = os.environ.get("POD_NAME", os.uname().nodename)
stopping = False

def log(msg, **kv):
    print(json.dumps({"msg": msg, "pod": POD, **kv}), flush=True)

def on_sigterm(signum, frame):
    global stopping
    stopping = True
    log("SIGTERM received, finishing current batch")

signal.signal(signal.SIGTERM, on_sigterm)
log("shipping worker starting", api=API)
while not stopping:
    try:
        with urllib.request.urlopen(f"{API}/orders?status=NEW", timeout=5) as r:
            for order in json.load(r):
                req = urllib.request.Request(f"{API}/orders/{order['id']}/ship", method="POST", data=b"{}")
                urllib.request.urlopen(req, timeout=5).close()
                log("shipped", id=order["id"], item=order["item"])
    except OSError as e:
        log("orders-api not reachable", error=str(e))
    for _ in range(int(POLL * 10)):        # sleep in small steps so SIGTERM is handled fast
        if stopping:
            break
        time.sleep(0.1)
log("shipping worker stopped cleanly")
sys.exit(0)
```

```dockerfile
# file: orders/shipping/Dockerfile
FROM python:3.14-alpine
WORKDIR /app
COPY worker.py .
USER 10001
ENTRYPOINT ["python", "-u", "worker.py"]
```

```console
$ docker build -q -t orders-shipping:guide orders/shipping > /dev/null && kind load docker-image orders-shipping:guide --name g02 > /dev/null 2>&1 && echo loaded
loaded
$ docker image ls --format '{{.Repository}}:{{.Tag}} {{.Size}}' | grep -E '^orders-(api|shipping):guide ' | sort
orders-api:guide <any>
orders-shipping:guide <any>
```

The manifests: a namespace, the API as a Deployment with a Service, and the worker as a second Deployment. They use the recommended labels ([guide 01](01-concepts-and-first-cluster.md)) and everything from this guide: probes, graceful shutdown, a rolling-update strategy, the downward API.

```yaml
# file: orders/k8s/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
  labels:
    app.kubernetes.io/part-of: orders
```

```yaml
# file: orders/k8s/orders-api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: orders
  labels: &labels
    app.kubernetes.io/name: orders-api
    app.kubernetes.io/component: api
    app.kubernetes.io/part-of: orders
spec:
  # ONE replica for now: orders live in this process's memory, so two replicas
  # would each have their own, different list of orders. Guide 04 moves the
  # data to PostgreSQL; then the API can scale out.
  replicas: 1
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app.kubernetes.io/name: orders-api
  template:
    metadata:
      labels: *labels
    spec:
      terminationGracePeriodSeconds: 20
      containers:
      - name: api
        image: orders-api:guide
        env:
        - name: APP_VERSION
          value: "1.0.0"
        - name: SHUTDOWN_DELAY
          value: "5"
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        ports:
        - name: http
          containerPort: 8080
        startupProbe:
          httpGet:
            path: /healthz/live
            port: http
          periodSeconds: 1
          failureThreshold: 30
        readinessProbe:
          httpGet:
            path: /healthz/ready
            port: http
          periodSeconds: 2
          failureThreshold: 1
        livenessProbe:
          httpGet:
            path: /healthz/live
            port: http
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
  namespace: orders
  labels:
    app.kubernetes.io/name: orders-api
    app.kubernetes.io/part-of: orders
spec:
  selector:
    app.kubernetes.io/name: orders-api
  ports:
  - name: http
    port: 80
    targetPort: http
```

```yaml
# file: orders/k8s/shipping.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
  namespace: orders
  labels: &labels
    app.kubernetes.io/name: shipping
    app.kubernetes.io/component: worker
    app.kubernetes.io/part-of: orders
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: shipping
  template:
    metadata:
      labels: *labels
    spec:
      terminationGracePeriodSeconds: 30      # longer than one batch
      containers:
      - name: worker
        image: orders-shipping:guide
        env:
        - name: ORDERS_API_URL
          value: http://orders-api           # the Service, in the same namespace
        - name: POLL_SECONDS
          value: "2"
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
```

(The anchors `&labels`/`*labels` reuse the label map inside one document, as [guide 01](01-concepts-and-first-cluster.md) explains.) The worker has no probes: it serves no traffic, and if it crashes it exits and is restarted. Deploy, wait, and check:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl apply -f orders/k8s/
namespace/orders created
deployment.apps/orders-api created
service/orders-api created
deployment.apps/shipping created
$ kubectl rollout status deployment/orders-api -n orders --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl rollout status deployment/shipping -n orders --timeout=120s
...
deployment "shipping" successfully rolled out
$ kubectl get deployments,pods -n orders -L app.kubernetes.io/component
NAME<any>READY   UP-TO-DATE   AVAILABLE   AGE<any>COMPONENT
deployment.apps/orders-api   1/1     1            1           <any>   api
deployment.apps/shipping     1/1     1            1           <any>   worker

NAME<any>READY   STATUS    RESTARTS   AGE<any>COMPONENT
pod/orders-api-<any>   1/1     Running   0          <any>   api
pod/shipping-<any>   1/1     Running   0          <any>   worker
```

(`kubectl apply -f orders/k8s/` applies the files of a folder in alphabetical order; `namespace.yaml` sorts before the files that use the namespace. With less lucky names, prefix files with numbers, `00-namespace.yaml`, or apply the namespace first.)

Create two orders through a port-forward, and watch the worker ship them:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl port-forward -n orders service/orders-api 54020:80 > /dev/null &
$ curl -s http://127.0.0.1:54020/version
{"version": "1.0.0", "pod": "orders-api-<any>"}
$ curl -s -X POST http://127.0.0.1:54020/orders -d '{"item": "keyboard"}'
{"id": "1", "item": "keyboard", "status": "NEW"}
$ curl -s -X POST http://127.0.0.1:54020/orders -d '{"item": "mouse"}'
{"id": "2", "item": "mouse", "status": "NEW"}
$ for i in $(seq 30); do curl -s 'http://127.0.0.1:54020/orders?status=NEW' | grep -q '\[\]' && break; sleep 1; done; curl -s http://127.0.0.1:54020/orders
[{"id": "1", "item": "keyboard", "status": "SHIPPED"}, {"id": "2", "item": "mouse", "status": "SHIPPED"}]
$ kubectl logs -n orders deployment/shipping | grep shipped | cut -d, -f1,3,4
{"msg": "shipped", "id": "1", "item": "keyboard"}
{"msg": "shipped", "id": "2", "item": "mouse"}
```

The worker reached the API at `http://orders-api`: a Service name resolves within its namespace ([guide 03](03-networking.md)). The loop polls the API until no order is left in `NEW` (at most 30 s), which is how you wait for asynchronous work in a script.

A new version of the API is a template change, so it is a rolling update with the graceful shutdown from section 23. Let's release 1.1.0, and record the change cause:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl patch deployment orders-api -n orders -p '{"metadata":{"annotations":{"kubernetes.io/change-cause":"release 1.1.0"}},"spec":{"template":{"spec":{"containers":[{"name":"api","env":[{"name":"APP_VERSION","value":"1.1.0"}]}]}}}}'
deployment.apps/orders-api patched
$ kubectl rollout status deployment/orders-api -n orders --timeout=120s
...
deployment "orders-api" successfully rolled out
$ kubectl rollout history deployment/orders-api -n orders
deployment.apps/orders-api
REVISION  CHANGE-CAUSE
1         <none>
2         release 1.1.0
$ { kubectl run check -n orders --image=busybox:1.37.0 --restart=Never -- sh -c 'sleep 1; wget -qO- http://orders-api/version; wget -qO- http://orders-api/orders' > /dev/null && kubectl wait -n orders --for=jsonpath='{.status.phase}'=Succeeded pod/check --timeout=90s > /dev/null && kubectl logs -n orders check; kubectl delete pod -n orders check > /dev/null; }
{"version": "1.1.0", "pod": "orders-api-<any>"}
[]
```

Version 1.1.0 is live, and the order list is **empty**: the new Pod started with fresh memory, and the two orders died with the old Pod. That is the point where an application needs real storage, which is exactly where [guide 04](04-configuration-and-storage.md) picks up the orders system (with PostgreSQL in a StatefulSet). The change cause and the new version went in **one** patch: had we annotated first and changed the template afterwards, the annotation would also have been copied onto revision 1, which is currently live, and both revisions would show `release 1.1.0`. (The strategic merge patch merges the `env` list by `name`, so only `APP_VERSION` changed.) Also note that the patch changed the cluster, not `orders/k8s/orders-api.yaml`: in real work, change the file and apply it.

Leave the cluster clean:

```console
$ kubectl config use-context kind-g02
Switched to context "kind-g02".
$ kubectl delete namespace orders
namespace "orders" deleted
$ kind delete cluster --name g02
Deleting cluster "g02" ...
Deleted nodes: <any>
```

The images `orders-api:guide` and `orders-shipping:guide` stay in your local Docker for the next guides (`docker rmi` removes them).

## 26. Legacy you will still see

| You see | Status | Use instead |
|---|---|---|
| **ReplicationController** (`v1`) | Legacy, still served; equality-only selectors, no rollouts | Deployment |
| `kubectl rolling-update` | Removed (1.18) | Deployments and `kubectl rollout` |
| `extensions/v1beta1`, `apps/v1beta1`, `apps/v1beta2` Deployments, DaemonSets, ReplicaSets, StatefulSets | Removed in 1.16 | `apps/v1`; `spec.selector` is now required and immutable |
| `batch/v1beta1` CronJob | Removed in 1.25 | `batch/v1` |
| `kubectl run --generator=...`, `kubectl run --replicas` | Removed; `run` creates only Pods | `kubectl create deployment/job/cronjob` |
| `--record` on `kubectl` commands | Deprecated | `kubernetes.io/change-cause` annotation |
| Sidecars as plain containers + "kill the sidecar from the main container" hacks for Jobs | Workaround from before 1.28 | Native sidecars ([section 9](#9-native-sidecar-containers)) |
| `initialDelaySeconds: 120` on liveness probes for slow starters | Works, but delays hang detection forever | `startupProbe` |
| `preStop: exec: command: ["sleep", "5"]` | Works only if the image has `sleep` | `preStop: sleep: {seconds: 5}` |
| `CRON_TZ=` in a CronJob schedule | Rejected | `spec.timeZone` |
| `spec.template.spec.containers[].resources` changed by deleting Pods | Still needed for Deployments' own template | In-place resize ([section 24](#24-in-place-pod-resize)) for running Pods |
| PodPresets (`settings.k8s.io/v1alpha1`) | Removed (1.20) | Mutating admission policies or webhooks ([guide 06](06-security.md)), Kustomize ([guide 07](07-packaging-and-delivery.md)) |
| Job tracking with Pods kept until counted ("orphan" Pods with `batch.kubernetes.io/job-tracking` finalizers stuck) | Old behaviour fixed in 1.26 | Nothing to do; remove stuck finalizers if an old controller left them |

## 27. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| No readiness probe | Errors during every rollout; broken versions roll out "successfully" | Add a readiness probe that reflects "can serve" |
| Liveness probe checks a dependency (DB, another service) | All replicas restart together when the dependency blips | Liveness checks only the process itself; dependencies belong in readiness (if anywhere) |
| Liveness probe without startup probe on a slow app | `CrashLoopBackOff`; *Liveness probe failed* right after start | `startupProbe` with `failureThreshold × periodSeconds` > worst start time |
| `timeoutSeconds: 1` (the default) under load | Random restarts under load | Realistic timeouts; cheap probe endpoints |
| App ignores SIGTERM (shell as PID 1) | Every shutdown takes the full grace period; exit code 137 | Handle SIGTERM; `exec` the program; use `tini` |
| App exits immediately on SIGTERM | A few failed requests on every rollout | Keep serving a few seconds (or `preStop` sleep), fail readiness, then exit |
| `terminationGracePeriodSeconds` shorter than the work in flight | Interrupted requests/batches, SIGKILL | Set it above the longest shutdown + preStop time |
| Setting only `command` | The image's CMD arguments are lost | Use `args` to keep the ENTRYPOINT, or set both |
| `$$` or `$(VAR)` in `command`/`args` | Shell variables disappear or are replaced | Kubernetes expands `$(VAR)`; write `$$` for a literal `$` |
| Unquoted env values (`value: 8080`, `value: true`) | *cannot unmarshal number/bool into ... string* | Quote them |
| `:latest` (or no tag) with images loaded into kind | `ErrImagePull`/`ImagePullBackOff` | Fixed tags; `imagePullPolicy: IfNotPresent` |
| Changing a Deployment's selector | *field is immutable* | Create a new Deployment (or delete with `--cascade=orphan` and recreate) |
| `maxUnavailable` > 0 with few replicas | Capacity drops during rollouts | `maxSurge: 1, maxUnavailable: 0` for small services |
| Expecting a failed rollout to roll back | Stuck rollout, `ProgressDeadlineExceeded`, nobody notices | `kubectl rollout status` in CI (non-zero exit), alerts, or progressive delivery tooling |
| `kubectl rollout undo` without updating the manifest | Next apply re-deploys the bad version | Fix the manifest (Git) too |
| Plain sidecar container in a Job | Job never completes | Native sidecar (`initContainers` + `restartPolicy: Always`) |
| Init container that is not idempotent | Corrupted state after node reboot or retry | Make init steps safe to repeat |
| Deleting a StatefulSet and expecting the data gone (or kept) | Leftover PVCs (or deleted data) | Know your `persistentVolumeClaimRetentionPolicy`; delete PVCs explicitly |
| `--force --grace-period=0` on StatefulSet Pods | Two Pods with the same identity, data corruption | Only when the node is really dead |
| StatefulSet stuck after a bad update | Rollout waits forever on a broken Pod | Fix the template, then delete the stuck Pod |
| DaemonSet missing on some nodes | `DESIRED` lower than the node count | Tolerations for the nodes' taints; check `nodeSelector` |
| Job with `restartPolicy: OnFailure` | No failed Pods left to debug | `Never` (plus `podFailurePolicy`/`backoffLimitPerIndex`) |
| Finished Jobs piling up | Thousands of completed Pods | `ttlSecondsAfterFinished`; CronJob history limits |
| CronJob without `timeZone` | Runs at unexpected hours | Set `timeZone` |
| CronJob without `startingDeadlineSeconds` after a long outage | *too many missed start times*, CronJob stops | Set a deadline |
| Overlapping CronJob runs | Duplicate work, lock contention | `concurrencyPolicy: Forbid`; idempotent jobs |
| In-memory state with several replicas | Different answers from different Pods; data lost on rollout | External state (database, cache); see [guide 04](04-configuration-and-storage.md) |
| Resizing with a normal patch | *Forbidden: pod updates may not change fields...* | `kubectl patch --subresource resize` |

## 28. Cheat sheet

```sh
# Pods
kubectl run NAME --image=IMG [--restart=Never] [--rm -i] -- CMD ARGS
kubectl get pod NAME -o jsonpath='{.status.phase} {.status.containerStatuses[0].state}'
kubectl logs POD [-c C] [--previous] [-f] [--all-containers --prefix]
kubectl exec -it POD [-c C] -- sh                 kubectl debug POD --image=busybox --target=C -it
kubectl wait --for=condition=Ready pod/NAME       kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/NAME
kubectl delete pod NAME [--grace-period=N] [--force --grace-period=0]
kubectl patch pod NAME --subresource resize -p '{"spec":{"containers":[{"name":"c","resources":{...}}]}}'

# Deployments and rollouts
kubectl create deployment NAME --image=IMG --replicas=N --dry-run=client -o yaml
kubectl set image deploy/NAME C=IMG                kubectl set env deploy/NAME K=V
kubectl scale deploy/NAME --replicas=N
kubectl rollout status deploy/NAME --timeout=5m   (exit code != 0 on failure)
kubectl rollout history deploy/NAME [--revision=N]
kubectl rollout undo deploy/NAME [--to-revision=N]
kubectl rollout pause|resume|restart deploy/NAME
kubectl annotate deploy/NAME kubernetes.io/change-cause="..." --overwrite

# StatefulSets and DaemonSets
kubectl rollout status sts/NAME                    kubectl scale sts/NAME --replicas=N
kubectl patch sts NAME -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'
kubectl get pvc -l app=NAME                        kubectl rollout status ds/NAME

# Jobs and CronJobs
kubectl create job NAME --image=IMG -- CMD         kubectl create job NAME --from=cronjob/CRON
kubectl wait --for=condition=Complete job/NAME     kubectl wait --for=condition=Failed job/NAME
kubectl logs job/NAME                              kubectl get pods -l batch.kubernetes.io/job-name=NAME
kubectl patch job NAME -p '{"spec":{"suspend":false}}'
kubectl create cronjob NAME --image=IMG --schedule="*/5 * * * *" -- CMD
kubectl patch cronjob NAME -p '{"spec":{"suspend":true}}'
```

Key fields at a glance:

```yaml
# Pod / Pod template
restartPolicy: Always | OnFailure | Never
terminationGracePeriodSeconds: 30
activeDeadlineSeconds: 600
initContainers: [{..., restartPolicy: Always}]     # native sidecar
containers:
- command: [...]   args: [...]   env: [{name, value | valueFrom}]
  startupProbe | readinessProbe | livenessProbe:
    httpGet|tcpSocket|grpc|exec, periodSeconds, timeoutSeconds, failureThreshold, successThreshold
  lifecycle: {postStart: ..., preStop: {sleep: {seconds: 5}}}
  resizePolicy: [{resourceName: cpu, restartPolicy: NotRequired}]
  restartPolicy: Never
  restartPolicyRules: [{action: Restart, exitCodes: {operator: In, values: [42]}}]
# Deployment
strategy: {type: RollingUpdate, rollingUpdate: {maxSurge: 25%, maxUnavailable: 25%}} | {type: Recreate}
minReadySeconds, progressDeadlineSeconds: 600, revisionHistoryLimit: 10, paused: false
# StatefulSet
serviceName, podManagementPolicy: OrderedReady|Parallel, volumeClaimTemplates,
updateStrategy: {type: RollingUpdate, rollingUpdate: {partition: 0, maxUnavailable: 1}} | {type: OnDelete}
persistentVolumeClaimRetentionPolicy: {whenDeleted: Retain, whenScaled: Retain}, ordinals: {start: 0}
# DaemonSet
updateStrategy: {type: RollingUpdate, rollingUpdate: {maxUnavailable: 1, maxSurge: 0}} | {type: OnDelete}
# Job
completions, parallelism, completionMode: NonIndexed|Indexed, backoffLimit: 6, backoffLimitPerIndex,
maxFailedIndexes, activeDeadlineSeconds, ttlSecondsAfterFinished, suspend, podFailurePolicy,
successPolicy, podReplacementPolicy: TerminatingOrFailed|Failed, managedBy
# CronJob
schedule, timeZone, concurrencyPolicy: Allow|Forbid|Replace, startingDeadlineSeconds,
successfulJobsHistoryLimit: 3, failedJobsHistoryLimit: 1, suspend, jobTemplate
```

## 29. Official references

- Workloads overview: https://kubernetes.io/docs/concepts/workloads/
- Pods: https://kubernetes.io/docs/concepts/workloads/pods/ ; Pod lifecycle: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- Init containers: https://kubernetes.io/docs/concepts/workloads/pods/init-containers/ ; sidecar containers: https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/
- Ephemeral containers: https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/
- Downward API: https://kubernetes.io/docs/concepts/workloads/pods/downward-api/
- Define command and arguments: https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/ ; dependent environment variables: https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/
- Probes: https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/ and https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Container lifecycle hooks: https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
- Pod termination: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination
- ReplicaSet: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/
- Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- StatefulSets: https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/
- DaemonSet: https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/
- Jobs: https://kubernetes.io/docs/concepts/workloads/controllers/job/ ; handling retriable failures with pod failure policy: https://kubernetes.io/docs/tasks/job/pod-failure-policy/ ; TTL controller: https://kubernetes.io/docs/concepts/workloads/controllers/ttlafterfinished/
- CronJob: https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- Resize CPU and memory assigned to containers: https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/
- Workload API reference: https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/
- Kubernetes v1.37 release blog: https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/
