# Scheduling, Resources and Autoscaling

Kubernetes decides **where** each pod runs and **how much** of a node it may use. This guide covers both questions, and then the third one that follows: **how many** pods (and nodes) you need right now. You will learn requests and limits down to the Linux cgroup files they turn into, see a container get OOMKilled and another one get CPU-throttled, learn the QoS classes and the eviction order, cap namespaces with LimitRanges and ResourceQuotas, steer pods with node selectors, affinity, taints, tolerations and topology spread constraints, protect important pods with priority and preemption, survive node maintenance with PodDisruptionBudgets, and finally scale with the HorizontalPodAutoscaler, the VerticalPodAutoscaler, the cluster autoscalers and KEDA.

Pods, Deployments and probes are in [guide 02](02-workloads.md). How `kubectl top`, Prometheus and the troubleshooting of `Pending` and `OOMKilled` pods fit into day-to-day debugging is in [guide 08](08-observability-and-troubleshooting.md). Quotas as a multi-tenancy tool, node maintenance at scale and the managed-cluster autoscalers are in [guide 10](10-production-operations.md).

> **Every example was run.** Each manifest starts with a `# file:` comment and was applied to a real kind cluster. The `console` blocks show the real commands and their real output. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (ages, random pod-name suffixes, IP addresses, timings). Every block starts with `kubectl config use-context kind-g05`: it is harmless when you have only one cluster, and it made it possible to test several guides at the same time.

Versions (December 2026): Kubernetes **1.37.0** (kind 0.33 node image), `kubectl` 1.37.3, Helm 4.3.2, metrics-server 0.9.1, Vertical Pod Autoscaler 1.8.1 (Helm chart 0.18.0), KEDA 2.21.1. Images: `busybox:1.38`, `nginx:1.31-alpine`, `redis:8.6-alpine`, `registry.k8s.io/pause:3.10`, `registry.k8s.io/kube-scheduler:v1.37.0`. The cluster runs on cgroup v2, which is the default on every current Linux distribution.

## Table of Contents

1. [The lab cluster](#1-the-lab-cluster)
2. [How the scheduler places a pod](#2-how-the-scheduler-places-a-pod)
3. [Requests and limits](#3-requests-and-limits)
4. [Memory limits and OOMKilled](#4-memory-limits-and-oomkilled)
5. [CPU limits and throttling](#5-cpu-limits-and-throttling)
6. [QoS classes and eviction](#6-qos-classes-and-eviction)
7. [Pod-level resources](#7-pod-level-resources)
8. [LimitRange: defaults and bounds per namespace](#8-limitrange-defaults-and-bounds-per-namespace)
9. [ResourceQuota: caps per namespace](#9-resourcequota-caps-per-namespace)
10. [Node labels and nodeSelector](#10-node-labels-and-nodeselector)
11. [Node affinity](#11-node-affinity)
12. [Pod affinity and anti-affinity](#12-pod-affinity-and-anti-affinity)
13. [Taints and tolerations](#13-taints-and-tolerations)
14. [Topology spread constraints](#14-topology-spread-constraints)
15. [Priority classes and preemption](#15-priority-classes-and-preemption)
16. [PodDisruptionBudgets and kubectl drain](#16-poddisruptionbudgets-and-kubectl-drain)
17. [RuntimeClass and pod overhead](#17-runtimeclass-and-pod-overhead)
18. [Scheduling gates, nodeName and scheduler profiles](#18-scheduling-gates-nodename-and-scheduler-profiles)
19. [Dynamic Resource Allocation (DRA)](#19-dynamic-resource-allocation-dra)
20. [Metrics for autoscaling: metrics-server and `kubectl top`](#20-metrics-for-autoscaling-metrics-server-and-kubectl-top)
21. [HorizontalPodAutoscaler](#21-horizontalpodautoscaler)
22. [HPA behavior and other metric types](#22-hpa-behavior-and-other-metric-types)
23. [VerticalPodAutoscaler](#23-verticalpodautoscaler)
24. [In-place pod resize](#24-in-place-pod-resize)
25. [Cluster autoscaling: Cluster Autoscaler and Karpenter](#25-cluster-autoscaling-cluster-autoscaler-and-karpenter)
26. [KEDA: event-driven autoscaling](#26-keda-event-driven-autoscaling)
27. [Legacy you will still see](#27-legacy-you-will-still-see)
28. [Common pitfalls](#28-common-pitfalls)
29. [Cheat sheet](#29-cheat-sheet)
30. [Official references](#30-official-references)

---

## 1. The lab cluster

Scheduling is only interesting when there is a choice, so this guide uses a kind cluster with one control-plane node and **three workers**. The workers carry the well-known label `topology.kubernetes.io/zone`, which on a cloud is set by the cloud provider and here is set by kind: `g05-worker` is in `zone-a`, the two others are in `zone-b`. The uneven zones make topology spreading visible later.

```yaml
# file: kind-g05.yaml
# A 4-node cluster: 1 control plane + 3 workers in two fake zones.
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g05
nodes:
- role: control-plane
- role: worker
  labels:
    topology.kubernetes.io/zone: zone-a
- role: worker
  labels:
    topology.kubernetes.io/zone: zone-b
- role: worker
  labels:
    topology.kubernetes.io/zone: zone-b
```

```console
$ kind create cluster --config kind-g05.yaml --quiet
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g05-control-plane condition met
node/g05-worker condition met
node/g05-worker2 condition met
node/g05-worker3 condition met
$ kubectl wait --for=condition=Ready pods --all -n kube-system --timeout=180s >/dev/null && echo system pods ready
system pods ready
$ kubectl get nodes -L topology.kubernetes.io/zone
NAME                STATUS   ROLES           AGE<any>VERSION   ZONE
g05-control-plane   Ready    control-plane   <any>v1.37.0
g05-worker          Ready    <none>          <any>v1.37.0   zone-a
g05-worker2         Ready    <none>          <any>v1.37.0   zone-b
g05-worker3         Ready    <none>          <any>v1.37.0   zone-b
```

Every kind node is a Docker container, and each worker pulls images on its own. To save time and Docker Hub pulls, pull the small images used in this guide once on the host and copy them into the nodes. This step is optional: without it, each node pulls the images itself.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ for i in busybox:1.38 nginx:1.31-alpine redis:8.6-alpine; do docker pull -q $i; done
docker.io/library/busybox:1.38
docker.io/library/nginx:1.31-alpine
docker.io/library/redis:8.6-alpine
$ docker save --platform linux/amd64 -o images.tar busybox:1.38 nginx:1.31-alpine redis:8.6-alpine
$ kind load image-archive images.tar --name g05 && rm images.tar && echo loaded
loaded
```

Why `docker save` plus `kind load image-archive` and not the shorter `kind load docker-image`? When Docker uses the containerd image store (`docker info` shows `driver-type: io.containerd.snapshotter.v1`; it is the default for new Docker installations since Docker 29), a pulled image is a multi-platform *index* of which only your platform's layers are present, and `kind load docker-image` then fails with `ctr: content digest sha256:...: not found`. Saving one platform explicitly avoids that. Use `linux/arm64` on an ARM machine such as an Apple-silicon Mac.

A kind node sees the whole host: on the machine used for this guide each node reports 12 CPUs and about 31 GiB of memory, because they all share the same laptop. Your numbers will differ. The examples are written so that they do not depend on those numbers: they either use tiny requests, impossible requests (100 CPUs), or a **fake extended resource** that we add to the nodes ourselves (section 2).

## 2. How the scheduler places a pod

The **scheduler** (`kube-scheduler`, one of the control-plane components from [guide 01](01-concepts-and-first-cluster.md)) watches for pods whose `spec.nodeName` is empty. For each one it picks a node and writes a **Binding**, which sets `spec.nodeName`. From then on the kubelet on that node owns the pod. The scheduler never starts containers, and it never moves a running pod: once bound, a pod stays on its node until it ends or is deleted (or evicted).

Each pod goes through a **scheduling cycle** made of extension points. Every built-in feature you meet in this guide is a **plugin** at one or more of these points:

| Phase | What happens | Examples of plugins |
|---|---|---|
| Queue sort | Which pending pod goes first | `PrioritySort` (higher priority first) |
| PreFilter / **Filter** | Remove nodes that cannot run the pod | `NodeResourcesFit`, `NodeAffinity`, `NodeName`, `TaintToleration`, `PodTopologySpread`, `InterPodAffinity`, `VolumeBinding`, `NodeUnschedulable`, `DynamicResources` |
| PostFilter | Runs only when **no** node passed: try preemption | `DefaultPreemption` |
| PreScore / **Score** | Rank the remaining nodes, 0–100 per plugin, weighted | `NodeResourcesFit` (strategy `LeastAllocated` by default), `NodeResourcesBalancedAllocation`, `ImageLocality`, `InterPodAffinity`, `NodeAffinity`, `PodTopologySpread`, `TaintToleration` |
| Reserve / Permit | Hold the resources; optionally wait for a signal | `VolumeBinding`, `DynamicResources` |
| PreBind / **Bind** | Write the Binding to the API server | `DefaultBinder` |

Two consequences matter every day:

- **Filters are hard rules, scores are preferences.** "Must run on SSD nodes" is a filter (required node affinity); "prefer SSD nodes" is a score (preferred node affinity). If filters leave zero nodes, the pod is `Pending`, with an event that names every reason.
- **The scheduler only counts requests**, never real usage. A node whose pods request 90% of its CPU is "full" for the scheduler even when the CPU is idle, and a node whose pods request 10% is "empty" even when they burn every core.

### Capacity and allocatable

A node reports two sets of numbers. **Capacity** is the hardware. **Allocatable** is what the scheduler may hand out: capacity minus `kube-reserved` (for the kubelet and the container runtime), `system-reserved` (for the OS) and the hard eviction threshold. kind sets no reservations, so here the two are equal; on a real cluster (and on every managed one) allocatable is noticeably smaller.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get node g05-worker -o jsonpath='{.status.capacity.pods} pods, {.status.allocatable.pods} allocatable{"\n"}'
110 pods, 110 allocatable
$ kubectl describe node g05-worker | sed -n '/Allocated resources/,/Events/p'
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests   Limits
  --------           --------   ------
  cpu                100m (0%)  0 (0%)
  memory             50Mi (0%)  0 (0%)
  ephemeral-storage  0 (0%)     0 (0%)
  hugepages-1Gi      0 (0%)     0 (0%)
  hugepages-2Mi      0 (0%)     0 (0%)
Events:<any>
```

*Allocated resources* is the sum of the **requests** and **limits** of the pods on the node; here the `kindnet` and `kube-proxy` DaemonSet pods ask for 100m CPU and 50Mi in total. The note in brackets is real: limits may add up to more than the node has (**overcommit**), requests may not.

### A pod that fits nowhere

Ask for 100 CPUs and watch the scheduler explain itself:

```yaml
# file: huge.yaml
apiVersion: v1
kind: Pod
metadata:
  name: huge
spec:
  containers:
  - name: app
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        cpu: "100"
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f huge.yaml
pod/huge created
$ kubectl wait --for=condition=PodScheduled=false pod/huge --timeout=30s
pod/huge condition met
$ kubectl get pod huge -o jsonpath='{.status.conditions[0].reason}: {.status.conditions[0].message}{"\n"}'
Unschedulable: 0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 Insufficient cpu. preemption: 0/4 nodes are available: 4 Preemption is not helpful for scheduling.
$ kubectl delete pod huge --now
pod "huge" deleted from default namespace
```

Read that message carefully, because you will see many of them. It counts nodes per reason: the control-plane node is excluded by its taint (section 13), the three workers by `Insufficient cpu`. Then it says preemption cannot help either: even evicting every lower-priority pod would not free 100 CPUs.

### Extended resources: a fake device for the demos

Besides CPU, memory, `ephemeral-storage` and `hugepages-*`, a node can advertise **extended resources**: any name with a domain prefix, counted in whole units. Device plugins use this for GPUs (`nvidia.com/gpu`); you can also add one by hand by patching the node's status. Pods request it like CPU, but extended resources cannot be overcommitted: `limits` must equal `requests` (or be the only value given).

We give every worker two `example.com/dongle`s. Unlike CPU, the count is the same on every machine, which makes the packing and preemption demos later in this guide reproducible.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ for n in g05-worker g05-worker2 g05-worker3; do kubectl patch node $n --subresource=status --type=json -p '[{"op":"add","path":"/status/capacity/example.com~1dongle","value":"2"}]'; done
node/g05-worker patched
node/g05-worker2 patched
node/g05-worker3 patched
$ kubectl wait --for=jsonpath='{.status.allocatable.example\.com/dongle}'=2 node/g05-worker node/g05-worker2 node/g05-worker3 --timeout=60s
node/g05-worker condition met
node/g05-worker2 condition met
node/g05-worker3 condition met
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,DONGLES:.status.allocatable.example\.com/dongle'
NAME                DONGLES
g05-control-plane   <none>
g05-worker          2
g05-worker2         2
g05-worker3         2
```

`~1` is how JSON Patch writes a `/` inside a key. You patch `capacity`; the kubelet copies it into `allocatable` at its next status update, which is why we wait for it.

## 3. Requests and limits

Every container can declare, per resource, a **request** and a **limit**:

```yaml
resources:
  requests:        # what the container is guaranteed; what the scheduler counts
    cpu: 250m
    memory: 64Mi
  limits:          # the most it may use; enforced by the kernel
    cpu: 500m
    memory: 128Mi
```

| | Request | Limit |
|---|---|---|
| Used by the scheduler | **yes**: the sum of requests on a node may not exceed allocatable | no |
| CPU at run time | a **weight**: under contention, CPU time is shared in proportion to requests | a hard **quota** per 100 ms period: above it the container is **throttled** |
| Memory at run time | protects the pod during node-pressure eviction; sets the OOM score | a hard ceiling: above it the kernel **OOM-kills** the container |
| Missing | defaults to the limit if a limit is set, otherwise 0 (or a LimitRange default) | unlimited (up to the node), or a LimitRange default |

The key difference between the two resources: **CPU is compressible, memory is not.** A container that wants more CPU than it may have simply runs slower. A container that wants more memory than it may have cannot be slowed down: the kernel has to kill something.

### Units

- **CPU** is measured in cores (a vCPU, or a hyperthread): `1`, `0.5`, `500m` (milli-cores; 500m = 0.5). The smallest unit is `1m`. `0.1` and `100m` are the same; the API stores and prints `100m`.
- **Memory** is measured in bytes, with decimal suffixes `k`, `M`, `G`, `T` (powers of 1000) or binary suffixes `Ki`, `Mi`, `Gi`, `Ti` (powers of 1024). `128Mi` = 134,217,728 bytes; `128M` = 128,000,000 bytes. Use the binary suffixes; mixing them up is a classic source of "why did it get OOMKilled at 122 MiB?".
- The lower-case `m` suffix is valid for every quantity, and that is a trap: `memory: 400m` means **0.4 bytes**, not 400 MiB. The API server accepts it and only prints a warning.
- **ephemeral-storage** (bytes, same suffixes) covers the container's writable layer, its logs and `emptyDir` volumes that are not memory-backed.

Here are the defaulting rule and the `m` trap together:

```yaml
# file: units.yaml
apiVersion: v1
kind: Pod
metadata:
  name: only-limits
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      limits:                  # no requests given...
        cpu: 300m
        memory: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: tiny-mem
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests:
        memory: 400m           # a typo for 400Mi: 0.4 bytes!
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f units.yaml
pod/only-limits created
Warning: spec.containers[0].resources.requests[memory]: fractional byte value "400m" is invalid, must be an integer
pod/tiny-mem created
$ kubectl get pod only-limits -o jsonpath='{.spec.containers[0].resources}{"\n"}'
{"limits":{"cpu":"300m","memory":"100Mi"},"requests":{"cpu":"300m","memory":"100Mi"}}
$ kubectl delete -f units.yaml --now
pod "only-limits" deleted from default namespace
pod "tiny-mem" deleted from default namespace
```

The API server copied the limits into the requests: **a limit without a request means request = limit.** This is often not what people want for CPU (see section 5), so be explicit.

### What requests and limits become on the node

The kubelet turns the numbers into **cgroup v2** settings. A cgroup (control group) is the Linux kernel feature that limits and accounts resources for a group of processes; every container gets its own cgroup, inside a cgroup for its pod, inside a cgroup for its QoS class. A container sees its own cgroup at `/sys/fs/cgroup`, so you can read the settings from inside:

```yaml
# file: cgroup-demo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cgroup-demo
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests:
        cpu: 250m
        memory: 64Mi
      limits:
        cpu: 500m
        memory: 128Mi
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f cgroup-demo.yaml
pod/cgroup-demo created
$ kubectl wait --for=condition=Ready pod/cgroup-demo --timeout=90s
pod/cgroup-demo condition met
$ kubectl exec cgroup-demo -- sh -c 'cd /sys/fs/cgroup; for f in cpu.max cpu.weight memory.max memory.oom.group; do echo "$f: $(cat $f)"; done'
cpu.max: 50000 100000
cpu.weight: 35
memory.max: 134217728
memory.oom.group: 1
```

- `cpu.max: 50000 100000` is the **CFS quota**: at most 50,000 µs of CPU time in every 100,000 µs period, that is half a core. This comes from the CPU **limit**.
- `cpu.weight: 35` comes from the CPU **request**. Kubernetes counts 1 core as 1024 "shares" (so 250m = 256 shares), and the container runtime converts shares to a cgroup v2 weight (range 1–10000) with a curve chosen so that 1 core (1024 shares) maps to weight 100, the default weight of any other process on the machine. The weight matters only when the CPU is busy: two containers with weights 35 and 70 that both want all the CPU get it in a 1:2 ratio.
- `memory.max: 134217728` is the memory **limit** in bytes (128 MiB).
- `memory.oom.group: 1` means "if the OOM killer strikes, kill every process in this container together" (section 4).

From the node you can see the whole hierarchy. A kind node is a Docker container, so `docker exec` gets you onto it; `crictl` is the CRI command-line tool (see [guide 01](01-concepts-and-first-cluster.md)):

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ NODE=$(kubectl get pod cgroup-demo -o jsonpath='{.spec.nodeName}'); UID_=$(kubectl get pod cgroup-demo -o jsonpath='{.metadata.uid}' | tr - _); docker exec $NODE sh -c "ls -d /sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice/kubelet-kubepods-burstable.slice/*$UID_*/" | sed "s/$UID_/<uid>/"
/sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice/kubelet-kubepods-burstable.slice/kubelet-kubepods-burstable-pod<uid>.slice/
$ kubectl delete pod cgroup-demo --now
pod "cgroup-demo" deleted from default namespace
```

The path reads: all pods (`kubepods`) → the **Burstable** QoS class (section 6) → this pod → (one level deeper, not shown) each container. On a normal machine the top is `/sys/fs/cgroup/kubepods.slice/...`; kind nests it under `kubelet.slice` because the whole node is itself a container.

### Rules of thumb

- **Always set requests**, for CPU and memory. Without them the scheduler thinks the pod costs nothing and will pack too many pods on a node, and the pod is the first to be evicted.
- **Set a memory limit**, usually equal to the memory request (more in section 6). Memory is not compressible: a pod using more than it requested is "borrowing" memory that another pod may need later.
- **Think twice about CPU limits** (section 5). Many teams set a CPU request and no CPU limit for latency-sensitive services.
- **Size requests from measurements**, not guesses: `kubectl top` (section 20), Prometheus ([guide 08](08-observability-and-troubleshooting.md)) or VPA recommendations (section 23).

### Ephemeral storage

Disk space has requests and limits too. When a pod writes more than its `ephemeral-storage` limit (container layer + logs + `emptyDir`), the kubelet **evicts** the whole pod; there is no "throttling" for disk. The kubelet checks every 10 seconds or so, so the eviction is not instant.

```yaml
# file: disk-hog.yaml
apiVersion: v1
kind: Pod
metadata:
  name: disk-hog
spec:
  restartPolicy: Never
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "dd if=/dev/zero of=/scratch/big bs=1M count=50 2>/dev/null; sleep 3600"]
    resources:
      limits:
        ephemeral-storage: 20Mi
    volumeMounts:
    - name: scratch
      mountPath: /scratch
  volumes:
  - name: scratch
    emptyDir: {}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f disk-hog.yaml
pod/disk-hog created
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/disk-hog --timeout=180s
pod/disk-hog condition met
$ kubectl get pod disk-hog -o jsonpath='{.status.reason}: {.status.message}{"\n"}'
Evicted: Pod ephemeral local storage usage exceeds the total limit of containers 20Mi.
$ kubectl delete pod disk-hog --now
pod "disk-hog" deleted from default namespace
```

An `emptyDir` can also have its own `sizeLimit`; an `emptyDir` with `medium: Memory` is a tmpfs and counts against the container's **memory** limit instead (see [guide 04](04-configuration-and-storage.md)).

## 4. Memory limits and OOMKilled

When a container's memory use reaches `memory.max`, the kernel first tries to reclaim memory (drop page cache), and when that is not enough it runs the **OOM killer** (out-of-memory killer) inside that cgroup. The kubelet sees the container die, records the reason `OOMKilled` and exit code **137** (128 + signal 9, `SIGKILL`), and then applies the pod's restart policy.

The easiest memory hog needs no special image: `tail /dev/zero` reads an endless stream with no newline characters and keeps all of it in memory, waiting for a line that never ends.

```yaml
# file: oom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom
spec:
  restartPolicy: Never
  containers:
  - name: hog
    image: busybox:1.38
    command: ["sh", "-c", "echo eating memory; tail /dev/zero; echo tail exited with $?"]
    resources:
      requests:
        memory: 64Mi
      limits:
        memory: 64Mi
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f oom.yaml
pod/oom created
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/oom --timeout=90s
pod/oom condition met
$ kubectl get pod oom
NAME   READY   STATUS      RESTARTS   AGE
oom    0/1     OOMKilled   0          <any>
$ kubectl get pod oom -o jsonpath='{.status.containerStatuses[0].state.terminated.reason} exit={.status.containerStatuses[0].state.terminated.exitCode}{"\n"}'
OOMKilled exit=137
$ kubectl logs oom
eating memory
$ kubectl describe pod oom | grep -A3 '^    State:'
    State:          Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      <any>
```

Notice what the log does **not** contain: `tail exited with 137`. The shell (PID 1 of the container) was not the process that used the memory, yet it died too. That is `memory.oom.group: 1` from section 3: since Kubernetes 1.32 the kubelet asks the kernel to kill **the whole container** on OOM, because a container with a randomly killed helper process is usually broken in subtle ways. (A kubelet option, `singleProcessOOMKill: true`, restores the old behaviour of killing only the biggest process.)

### OOMKilled with restarts

With the default `restartPolicy: Always` (every Deployment), the kubelet restarts the container, which grows again and is killed again. The pod alternates between `OOMKilled` and `CrashLoopBackOff`, and the reason moves into `lastState`:

```yaml
# file: oom-loop.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-loop
spec:
  containers:
  - name: hog
    image: busybox:1.38
    command: ["sh", "-c", "sleep 2; tail /dev/zero"]
    resources:
      limits:
        memory: 32Mi
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f oom-loop.yaml
pod/oom-loop created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].restartCount}'=2 pod/oom-loop --timeout=120s
pod/oom-loop condition met
$ kubectl get pod oom-loop -o jsonpath='restarts={.status.containerStatuses[0].restartCount} last={.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'
restarts=2 last=OOMKilled
$ kubectl delete pod oom oom-loop --now
pod "oom" deleted from default namespace
pod "oom-loop" deleted from default namespace
```

`kubectl get pods` alone would often just say `CrashLoopBackOff`; `lastState.terminated.reason` (or `kubectl describe`, *Last State*) tells you it was memory. [Guide 08](08-observability-and-troubleshooting.md) has the full troubleshooting playbook.

### Three different "out of memory" events

| What | Who acts | What you see | Typical cause |
|---|---|---|---|
| Container exceeds its own **limit** | the kernel, inside the container's cgroup | `OOMKilled`, exit 137, container restarted | limit too low, or a leak |
| **Node** runs low on memory, kubelet notices first | the kubelet: **node-pressure eviction** | pod `Failed`, reason `Evicted`, message *The node was low on resource: memory*; the pod is not restarted, its controller creates a new one | pods using more than they requested (Burstable/BestEffort) |
| Node runs out before the kubelet reacts | the kernel's **global** OOM killer, choosing by `oom_score_adj` | a container `OOMKilled` although it was **under** its limit | same; the QoS class decides who dies (section 6) |

### Runtimes that do not know about the limit

The limit is enforced by the kernel, but the program inside should know it too. Modern runtimes read the cgroup limit: the JVM sizes its heap from it (`-XX:MaxRAMPercentage`), .NET sets its GC heap limit to 75% of it, Go 1.19+ honours `GOMEMLIMIT` (which you can set from the limit with the downward API, [guide 04](04-configuration-and-storage.md)), recent Node.js versions take it into account when sizing the V8 heap (or set `--max-old-space-size` yourself). Old runtimes and many C programs see the node's memory instead and are OOMKilled while "they think" there is plenty left.

## 5. CPU limits and throttling

A CPU limit becomes `cpu.max = quota period`. The kernel's CFS bandwidth control lets the container's threads run until they have used `quota` microseconds of CPU in the current 100 ms period, and then **stops them until the next period starts**. That pause is called **throttling**. Nothing is killed and nothing is logged; the program just gets slower.

The kernel counts it in `cpu.stat`:

- `nr_periods`: periods in which the cgroup wanted to run;
- `nr_throttled`: periods in which it hit the quota and was paused;
- `throttled_usec`: total time spent paused.

Here is a small script that samples `cpu.stat` twice, 10 seconds apart, and prints how many periods were throttled and how much CPU the container used:

```sh
# file: cpustat.sh
# Run inside a container: prints CPU use and throttling over 10 seconds.
s() { awk '$1=="usage_usec"{u=$2} $1=="nr_periods"{p=$2} $1=="nr_throttled"{t=$2} END{print u, p, t}' /sys/fs/cgroup/cpu.stat; }
set -- $(s); u0=$1 p0=$2 t0=$3
sleep 10
set -- $(s); u1=$1 p1=$2 t1=$3
echo "periods=$((p1-p0)) throttled=$((t1-t0)) cpu=$(( (u1-u0+50000)/100000 ))% of one core"
```

Two pods run the same busy loop, one with a 200m limit and one without a limit:

```yaml
# file: burn.yaml
apiVersion: v1
kind: Pod
metadata:
  name: burn-limited
spec:
  containers:
  - name: burn
    image: busybox:1.38
    command: ["sh", "-c", "while :; do :; done"]
    resources:
      requests:
        cpu: 200m
      limits:
        cpu: 200m
---
apiVersion: v1
kind: Pod
metadata:
  name: burn-free
spec:
  containers:
  - name: burn
    image: busybox:1.38
    command: ["sh", "-c", "while :; do :; done"]
    resources:
      requests:
        cpu: 200m
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f burn.yaml
pod/burn-limited created
pod/burn-free created
$ kubectl wait --for=condition=Ready pod/burn-limited pod/burn-free --timeout=90s
pod/burn-limited condition met
pod/burn-free condition met
$ kubectl exec -i burn-limited -- sh < cpustat.sh | sed -E 's/cpu=(19|20|21)%/cpu=~20%/'
periods=<any> throttled=<any> cpu=~20% of one core
$ kubectl exec burn-limited -- cat /sys/fs/cgroup/cpu.max
20000 100000
$ kubectl exec -i burn-free -- sh < cpustat.sh | sed 's/periods=[0-9]*/periods=N/; s/cpu=[0-9]*%/cpu=X%/'
periods=N throttled=0 cpu=X% of one core
$ kubectl exec burn-free -- cat /sys/fs/cgroup/cpu.max
max 100000
```

The limited pod used exactly 20% of a core and was throttled in practically every period (the two counters are within one or two of each other). The free pod used as much as the node had to spare (one full core for a single-threaded loop, on an idle node) and was never throttled. Its `cpu.max` is `max`: no quota at all. Both have the same request, so if the node became busy they would get the same **weight**.

### Throttling with several threads

The quota is per container, not per thread. A program with 4 busy threads and a limit of 1 CPU uses its 100 ms of quota in the first 25 ms of each period and then waits 75 ms. For a web server that means a request that needs 30 ms of CPU can take more than 100 ms of wall time, although the average CPU use looks "fine" at 100%.

```yaml
# file: burn4.yaml
apiVersion: v1
kind: Pod
metadata:
  name: burn4
spec:
  containers:
  - name: burn
    image: busybox:1.38
    command: ["sh", "-c", "for i in 1 2 3 4; do (while :; do :; done) & done; wait"]
    resources:
      requests:
        cpu: "1"
      limits:
        cpu: "1"
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f burn4.yaml
pod/burn4 created
$ kubectl wait --for=condition=Ready pod/burn4 --timeout=90s
pod/burn4 condition met
$ kubectl exec -i burn4 -- sh < cpustat.sh | sed -E 's/cpu=(9[5-9]|10[0-5])%/cpu=~100%/'
periods=<any> throttled=<any> cpu=~100% of one core
$ kubectl exec burn4 -- sh -c 'awk "/throttled_usec/ {print int(\$2/1000000) \" s paused so far\"}" /sys/fs/cgroup/cpu.stat'
<any> s paused so far
$ kubectl delete -f burn.yaml -f burn4.yaml --now
pod "burn-limited" deleted from default namespace
pod "burn-free" deleted from default namespace
pod "burn4" deleted from default namespace
```

`throttled_usec` counts the paused time of every runnable thread, which is why it grows about three times faster than the wall clock here: three threads out of four are always waiting.

### Should you set CPU limits?

There is no single answer, but the trade-off is clear:

| With CPU limits | Without CPU limits (request only) |
|---|---|
| Predictable: the pod never gets more than its limit, so load tests match production | The pod can use idle CPU on the node: faster, cheaper |
| Noisy neighbours are contained | A busy pod still cannot starve others below their **requests**, because weights are proportional to requests |
| Throttling adds latency even when the node is idle | Performance varies with what else runs on the node |
| Needed for the **Guaranteed** QoS class (section 6) and for exclusive CPUs with the static CPU manager | |

A common policy: **always set CPU requests; set CPU limits for batch jobs, untrusted tenants and Guaranteed pods; leave them off for latency-sensitive services** and watch the throttling metric (`container_cpu_cfs_throttled_periods_total` in Prometheus, [guide 08](08-observability-and-troubleshooting.md)). A namespace can force limits with a LimitRange (section 8).

## 6. QoS classes and eviction

From the requests and limits of its containers, every pod gets a **Quality of Service (QoS) class**, stored in `status.qosClass`. You never set it directly.

| Class | Rule | Meaning |
|---|---|---|
| **Guaranteed** | every container has CPU **and** memory limits, and requests equal to the limits | gets exactly what it asked for; last to be evicted or OOM-killed |
| **Burstable** | not Guaranteed, but at least one container has a CPU or memory request or limit | guaranteed its requests, may burst above them |
| **BestEffort** | no container has any CPU or memory request or limit | gets leftovers; first to go |

(Only CPU and memory count; ephemeral storage and extended resources do not change the class.)

```yaml
# file: qos.yaml
apiVersion: v1
kind: Pod
metadata:
  name: qos-guaranteed
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
      limits: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: qos-burstable
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: qos-besteffort
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f qos.yaml
pod/qos-guaranteed created
pod/qos-burstable created
pod/qos-besteffort created
$ kubectl wait --for=condition=Ready pod/qos-guaranteed pod/qos-burstable pod/qos-besteffort --timeout=90s
pod/qos-guaranteed condition met
pod/qos-burstable condition met
pod/qos-besteffort condition met
$ kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
NAME             QOS
qos-besteffort   BestEffort
qos-burstable    Burstable
qos-guaranteed   Guaranteed
$ for p in qos-guaranteed qos-burstable qos-besteffort; do echo "$p oom_score_adj=$(kubectl exec $p -- cat /proc/1/oom_score_adj)"; done
qos-guaranteed oom_score_adj=-997
qos-burstable oom_score_adj=999
qos-besteffort oom_score_adj=1000
```

### Who dies first: `oom_score_adj`

When the **whole node** runs out of memory, the kernel's OOM killer picks a victim by its `oom_score`, which is roughly "the share of memory this process uses" plus `oom_score_adj` (range −1000 to 1000). The kubelet sets `oom_score_adj` per QoS class:

- **Guaranteed**: −997, almost never killed (the kubelet and container runtime themselves run at −999).
- **BestEffort**: 1000, always killed first.
- **Burstable**: `1000 − 1000 × memoryRequest / nodeMemory`, clamped to 2..999. A pod that requests half of the node's memory gets about 500; our 64Mi request on a 31 GiB node gives the maximum, 999. The bigger the request, the safer the pod.

### Node-pressure eviction

The kubelet does not wait for the kernel. It watches **eviction signals** and evicts pods before the node runs out:

| Signal | Default hard threshold (Linux) |
|---|---|
| `memory.available` | `< 100Mi` |
| `nodefs.available` (kubelet's disk) | `< 10%` |
| `nodefs.inodesFree` | `< 5%` |
| `imagefs.available` (images and container layers) | `< 15%` |
| `pid.available` | none by default |

When a signal crosses its threshold the node gets a condition (`MemoryPressure`, `DiskPressure`, `PIDPressure`) and a matching `NoSchedule` taint (`node.kubernetes.io/memory-pressure` and so on, section 13), so no new pods arrive, and the kubelet evicts pods one at a time until the signal recovers. **Hard** thresholds evict at once and without grace period; **soft** thresholds (`evictionSoft` plus `evictionSoftGracePeriod`) wait and honour a maximum grace period. All of these are kubelet configuration (`KubeletConfiguration.evictionHard`, ...), set per node pool.

For memory pressure the kubelet ranks pods in this order:

1. pods whose usage **exceeds their requests** come before pods that stay within them;
2. then by **priority** (section 15), lowest first;
3. then by how far usage exceeds the request, biggest first.

So BestEffort pods (request 0, so any usage exceeds it) go first, then Burstable pods above their requests. A Guaranteed pod, or a Burstable pod within its requests, is evicted only when system daemons themselves need the memory. Evicted pods end in phase `Failed` with reason `Evicted`; their controllers (Deployment, StatefulSet...) create replacements elsewhere. Evicted pods stay around as objects until garbage collected, which is why you sometimes see dozens of them after an incident.

**Practical consequence**: for anything that matters, set memory request = memory limit. The pod is then either Guaranteed (if CPU is also equal) or a Burstable pod that can never exceed its request, which keeps it at the back of the eviction queue.

### The pod cgroups per QoS class

The kubelet groups pod cgroups by class, which you can see on the node:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ NODE=$(kubectl get pod qos-guaranteed -o jsonpath='{.spec.nodeName}'); docker exec $NODE ls /sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice | grep -v '^cgroup\|^cpu\|^memory\|^io\|^pids\|^hugetlb\|^rdma\|^misc\|^dmem' | sed 's/pod[0-9a-f_]*\.slice/pod<uid>.slice/' | sort -u
kubelet-kubepods-besteffort.slice
kubelet-kubepods-burstable.slice
kubelet-kubepods-pod<uid>.slice
```

Guaranteed pods sit directly under `kubepods` (here `kubelet-kubepods-pod<uid>.slice` is `qos-guaranteed`), Burstable and BestEffort pods go into their own sub-trees. The QoS cgroups let the kubelet reserve memory for higher classes when `MemoryQoS` or `--qos-reserved` are used.

## 7. Pod-level resources

Until recently resources could only be set per container, and a pod's total was the sum. **Pod-level resources** (`spec.resources`, beta and enabled by default since Kubernetes 1.34; still beta in 1.37) let you give the pod one budget that its containers share. That is handy for pods with sidecars: you do not have to split 1 CPU into 900m + 100m and hope the split is right.

```yaml
# file: podlevel.yaml
apiVersion: v1
kind: Pod
metadata:
  name: podlevel
spec:
  resources:                     # one budget for the whole pod
    requests: {cpu: 200m, memory: 128Mi}
    limits: {cpu: 200m, memory: 128Mi}
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
  - name: helper
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:                   # containers may still set their own, within the pod budget
      limits: {memory: 32Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f podlevel.yaml
pod/podlevel created
$ kubectl wait --for=condition=Ready pod/podlevel --timeout=90s
pod/podlevel condition met
$ kubectl get pod podlevel -o jsonpath='{.status.qosClass}{"\n"}'
Guaranteed
$ kubectl exec podlevel -c app -- sh -c 'cd /sys/fs/cgroup; echo "app:    cpu.max=$(cat cpu.max) memory.max=$(cat memory.max)"'
app:    cpu.max=20000 100000 memory.max=134217728
$ kubectl exec podlevel -c helper -- sh -c 'cd /sys/fs/cgroup; echo "helper: cpu.max=$(cat cpu.max) memory.max=$(cat memory.max)"'
helper: cpu.max=20000 100000 memory.max=33554432
$ kubectl delete -f qos.yaml -f podlevel.yaml --now
pod "qos-guaranteed" deleted from default namespace
pod "qos-burstable" deleted from default namespace
pod "qos-besteffort" deleted from default namespace
pod "podlevel" deleted from default namespace
```

The pod is Guaranteed because its **pod-level** requests equal its pod-level limits, even though no container says so. A container without its own limit is capped by the pod's limit; `helper` adds its own, smaller memory cap. The scheduler uses the pod-level requests instead of the sum of the containers'. Only CPU, memory and hugepages can be set at pod level.

## 8. LimitRange: defaults and bounds per namespace

A **LimitRange** is a namespaced object that the `LimitRanger` admission plugin applies to every new pod (and PVC) in the namespace. It can:

- fill in **default requests and limits** for containers that do not set them;
- reject containers whose values are below a **min** or above a **max**;
- reject containers whose limit is too far above their request (**maxLimitRequestRatio**);
- bound the total of a **Pod** and the size of a **PersistentVolumeClaim**.

It acts only at creation time: changing a LimitRange never touches running pods.

The running example of this series is the **orders** system. Its development namespace gets sensible defaults:

```yaml
# file: orders-dev-limits.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders-dev
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: orders-dev
spec:
  limits:
  - type: Container
    defaultRequest:            # used when a container has no request
      cpu: 100m
      memory: 128Mi
    default:                   # used when a container has no limit
      cpu: 500m
      memory: 256Mi
    min:
      cpu: 50m
      memory: 32Mi
    max:
      cpu: "1"
      memory: 512Mi
    maxLimitRequestRatio:
      memory: "2"              # limit at most 2x the request
  - type: Pod
    max:
      memory: 1Gi              # sum over all containers
  - type: PersistentVolumeClaim
    min:
      storage: 1Gi
    max:
      storage: 10Gi
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-dev-limits.yaml
namespace/orders-dev created
limitrange/defaults created
$ kubectl describe limitrange defaults -n orders-dev
Name:                  defaults
Namespace:             orders-dev
Type                   Resource  Min   Max    Default Request  Default Limit  Max Limit/Request Ratio
----                   --------  ---   ---    ---------------  -------------  -----------------------
Container              cpu       50m   1      100m             500m           -
Container              memory    32Mi  512Mi  128Mi            256Mi          2
Pod                    memory    -     1Gi    -                -              -
PersistentVolumeClaim  storage   1Gi   10Gi   -                -              -
```

A pod with no resources at all gets the defaults, and an annotation says so:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl run plain -n orders-dev --image=busybox:1.38 -- sleep 3600
pod/plain created
$ kubectl get pod plain -n orders-dev -o jsonpath='{.spec.containers[0].resources}{"\n"}'
{"limits":{"cpu":"500m","memory":"256Mi"},"requests":{"cpu":"100m","memory":"128Mi"}}
$ kubectl get pod plain -n orders-dev -o jsonpath='{.metadata.annotations.kubernetes\.io/limit-ranger}{"\n"}'
LimitRanger plugin set: cpu, memory request for container plain; cpu, memory limit for container plain
```

Now three pods the LimitRange rejects. `kubectl run --overrides` merges a JSON fragment into the generated pod, which is handy for one-line experiments:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl run too-big -n orders-dev --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"too-big","image":"busybox:1.38","resources":{"limits":{"memory":"1Gi"}}}]}}'
Error from server (Forbidden): pods "too-big" is forbidden: maximum memory usage per Container is 512Mi, but limit is 1Gi
$ kubectl run bad-ratio -n orders-dev --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"bad-ratio","image":"busybox:1.38","resources":{"requests":{"memory":"64Mi"},"limits":{"memory":"512Mi"}}}]}}'
Error from server (Forbidden): pods "bad-ratio" is forbidden: memory max limit to request ratio per Container is 2, but provided ratio is 8.000000
$ kubectl run only-request -n orders-dev --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"only-request","image":"busybox:1.38","resources":{"requests":{"memory":"300Mi"}}}]}}'
The Pod "only-request" is invalid: spec.containers[0].resources.requests: Invalid value: "300Mi": must be less than or equal to memory limit of 256Mi
```

The third one surprises people. The container set a 300Mi **request** but no limit, so the LimitRange filled in the **default limit**, 256Mi, and a request above its limit is invalid. The error comes from validation, after defaulting. If you raise requests in a namespace with a LimitRange, set limits too.

Things to know:

- If a container sets only a limit, the request defaults to that limit (section 3), not to `defaultRequest`.
- Several LimitRanges in one namespace are all applied, and which default wins is not defined. Use one per namespace.
- LimitRanges also accept `type: Container` defaults for extended resources and `ephemeral-storage`.

## 9. ResourceQuota: caps per namespace

A **ResourceQuota** caps the **total** a namespace may consume: the sum of requests and limits of all its pods, the number of objects of each kind, storage. The `ResourceQuota` admission plugin checks every create (and every update that changes resources); the quota controller keeps `status.used` up to date.

```yaml
# file: orders-dev-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute
  namespace: orders-dev
spec:
  hard:
    requests.cpu: "1"            # sum of CPU requests of all non-terminal pods
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
    pods: "6"
    count/configmaps: "3"        # object counts: count/<resource>.<group>
    services.nodeports: "0"      # no NodePort services in this namespace
    requests.storage: 20Gi       # sum of PVC requests
    persistentvolumeclaims: "4"
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-dev-quota.yaml
resourcequota/compute created
$ kubectl wait --for=jsonpath='{.status.used.pods}'=1 resourcequota/compute -n orders-dev --timeout=30s
resourcequota/compute condition met
$ kubectl describe quota compute -n orders-dev
Name:                   compute
Namespace:              orders-dev
Resource                Used   Hard
--------                ----   ----
count/configmaps        1      3
limits.cpu              500m   2
limits.memory           256Mi  2Gi
persistentvolumeclaims  0      4
pods                    1      6
requests.cpu            100m   1
requests.memory         128Mi  1Gi
requests.storage        0      20Gi
services.nodeports      0      0
```

The existing `plain` pod is already counted, and so is one ConfigMap: `kube-root-ca.crt`, which Kubernetes creates in every namespace. Object-count quotas include objects you did not create yourself.

### Quota rejections

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ for c in a b c; do kubectl create configmap cfg-$c -n orders-dev; done
configmap/cfg-a created
configmap/cfg-b created
error: failed to create configmap: configmaps "cfg-c" is forbidden: exceeded quota: compute, requested: count/configmaps=1, used: count/configmaps=3, limited: count/configmaps=3
$ kubectl create service nodeport orders-np -n orders-dev --tcp=80:80
error: failed to create NodePort service: services "orders-np" is forbidden: exceeded quota: compute, requested: services.nodeports=1, used: services.nodeports=0, limited: services.nodeports=0
```

For pods created by a controller, the rejection does **not** appear when you apply the Deployment. The Deployment is accepted; it is the ReplicaSet's attempt to create pods that fails, and the error ends up in events and in the Deployment's `ReplicaFailure` condition:

```yaml
# file: orders-api-dev.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: orders-dev
spec:
  replicas: 5
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      containers:
      - name: api
        image: nginx:1.31-alpine
        resources:
          requests: {cpu: 250m, memory: 128Mi}
          limits: {cpu: 250m, memory: 128Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-api-dev.yaml
deployment.apps/orders-api created
$ kubectl wait --for=condition=ReplicaFailure deployment/orders-api -n orders-dev --timeout=60s
deployment.apps/orders-api condition met
$ kubectl get deployment orders-api -n orders-dev -o jsonpath='{.status.conditions[?(@.type=="ReplicaFailure")].message}{"\n"}'
pods "orders-api-<any>" is forbidden: exceeded quota: compute, requested: requests.cpu=250m, used: requests.cpu=850m, limited: requests.cpu=1
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 deployment/orders-api -n orders-dev --timeout=90s
deployment.apps/orders-api condition met
$ kubectl get deployment orders-api -n orders-dev
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
orders-api   3/5     3            3           <any>
$ kubectl describe quota compute -n orders-dev | grep -E 'Resource|requests.cpu|pods'
Resource                Used   Hard
pods                    4      6
requests.cpu            850m   1
```

Three replicas fit (100m for `plain` + 3 × 250m = 850m); the fourth would make 1100m. The `pods: 6` limit was never reached: **the first quota to run out wins**. A Deployment stuck at `3/5` with no `Pending` pods is a typical sign of a quota problem; `kubectl get pods` shows nothing wrong because the missing pods were never created.

### Quotas and LimitRanges work together

Once a namespace has a quota on `requests.cpu` or `limits.memory`, **every** new pod must set those values, or it is rejected with `must specify limits.cpu for: ...`. The usual cure is a LimitRange with defaults in the same namespace, which is exactly what `orders-dev` has: `plain` was created with no resources at all, and was accepted because the LimitRange filled them in before the quota looked. In a namespace with a quota but no LimitRange:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl create namespace quota-only
namespace/quota-only created
$ kubectl create quota cpu-only -n quota-only --hard=requests.cpu=1
resourcequota/cpu-only created
$ kubectl run noreq -n quota-only --image=busybox:1.38 -- sleep 3600
Error from server (Forbidden): pods "noreq" is forbidden: failed quota: cpu-only: must specify requests.cpu for: noreq
$ kubectl delete namespace quota-only --wait=false
namespace "quota-only" deleted
```

### Quota scopes and other resources

A quota can be limited to a subset of pods with `scopes` or `scopeSelector`:

| Scope | Matches pods that... |
|---|---|
| `BestEffort` / `NotBestEffort` | are / are not in the BestEffort QoS class |
| `Terminating` / `NotTerminating` | have / do not have `activeDeadlineSeconds` (typically Jobs) |
| `PriorityClass` (with `scopeSelector`) | use one of the listed priority classes |
| `CrossNamespacePodAffinity` | use pod affinity terms across namespaces (section 12) |
| `VolumeAttributesClass` | (for PVCs) use one of the listed volume attributes classes |

The priority-class scope is the standard way to stop ordinary teams from using a high priority (section 15): a quota of `pods: "0"` scoped to the `critical` class in every tenant namespace. Quota keys also exist for extended resources (`requests.example.com/dongle`), for storage per StorageClass (`fast.storageclass.storage.k8s.io/requests.storage`), for `ephemeral-storage`, for DRA devices (`<device-class>.deviceclass.resource.k8s.io/devices`), and for any namespaced object (`count/deployments.apps`, `count/jobs.batch`, `count/secrets`).

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete namespace orders-dev --wait=false
namespace "orders-dev" deleted
```

Quotas are the main fairness tool for multi-tenant clusters; [guide 10](10-production-operations.md) builds a full tenant setup (namespace, quota, LimitRange, RBAC, NetworkPolicy).

## 10. Node labels and nodeSelector

Every node carries **labels**, and the simplest way to restrict a pod to some nodes is a `nodeSelector`: a map of labels the node must have, all of them.

The kubelet and the cloud provider set the **well-known labels**:

| Label | Example | Set by |
|---|---|---|
| `kubernetes.io/hostname` | `g05-worker` | kubelet |
| `kubernetes.io/os` | `linux`, `windows` | kubelet |
| `kubernetes.io/arch` | `amd64`, `arm64` | kubelet |
| `topology.kubernetes.io/zone` | `eu-west-1a` | cloud provider (here: kind config) |
| `topology.kubernetes.io/region` | `eu-west-1` | cloud provider |
| `node.kubernetes.io/instance-type` | `m7i.large` | cloud provider |
| `node-role.kubernetes.io/control-plane` | `""` | kubeadm |

Your own labels describe what matters for placement: hardware (`disktype=ssd`), pools (`pool=batch`), teams. Let us label the workers:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl label node g05-worker disktype=hdd example.com/generation=1
node/g05-worker labeled
$ kubectl label node g05-worker2 disktype=ssd example.com/generation=2
node/g05-worker2 labeled
$ kubectl label node g05-worker3 disktype=ssd example.com/generation=3
node/g05-worker3 labeled
$ kubectl get nodes -L disktype,example.com/generation,topology.kubernetes.io/zone
NAME                STATUS   ROLES           AGE<any>VERSION   DISKTYPE   GENERATION   ZONE
g05-control-plane   Ready    control-plane   <any>v1.37.0
g05-worker          Ready    <none>          <any>v1.37.0   hdd        1            zone-a
g05-worker2         Ready    <none>          <any>v1.37.0   ssd        2            zone-b
g05-worker3         Ready    <none>          <any>v1.37.0   ssd        3            zone-b
$ kubectl get nodes -l 'disktype=ssd,example.com/generation!=2' -o name
node/g05-worker3
```

A Deployment whose pods must land on SSD nodes:

```yaml
# file: ssd-only.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ssd-only
spec:
  replicas: 4
  selector:
    matchLabels: {app: ssd-only}
  template:
    metadata:
      labels: {app: ssd-only}
    spec:
      nodeSelector:
        disktype: ssd
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f ssd-only.yaml
deployment.apps/ssd-only created
$ kubectl rollout status deployment/ssd-only --timeout=120s | tail -1
deployment "ssd-only" successfully rolled out
$ kubectl get pods -l app=ssd-only -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
      2 g05-worker2
      2 g05-worker3
```

The command `... -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c` counts pods per node. You will see it often in this guide.

A selector that no node satisfies leaves the pod `Pending`:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl run nvme --image=busybox:1.38 --overrides='{"spec":{"nodeSelector":{"disktype":"nvme"}}}' -- sleep 3600
pod/nvme created
$ kubectl wait --for=condition=PodScheduled=false pod/nvme --timeout=30s
pod/nvme condition met
$ kubectl get pod nvme -o jsonpath='{.status.conditions[0].message}{"\n"}'
0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 node(s) didn't match Pod's node affinity/selector. preemption: 0/4 nodes are available: 4 Preemption is not helpful for scheduling.
$ kubectl label node g05-worker disktype=nvme --overwrite
node/g05-worker labeled
$ kubectl wait --for=condition=Ready pod/nvme --timeout=60s
pod/nvme condition met
$ kubectl get pod nvme -o jsonpath='{.spec.nodeName}{"\n"}'
g05-worker
```

The scheduler retries pending pods whenever the cluster changes in a way that could help (a node label changed, a pod was deleted...), so labelling a node is enough; you never need to re-create the pod.

Labels are matched **only at scheduling time**. Removing the label again does not touch the running pod:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl label node g05-worker disktype=hdd --overwrite
node/g05-worker labeled
$ kubectl get pod nvme -o jsonpath='{.status.phase} on {.spec.nodeName}{"\n"}'
Running on g05-worker
$ kubectl delete pod nvme --now
pod "nvme" deleted from default namespace
```

Security note: a kubelet may label its own Node object, so a compromised node could claim to be "special". The `NodeRestriction` admission plugin forbids kubelets from setting labels with the prefix `node-restriction.kubernetes.io/`; use that prefix for labels that steer sensitive workloads, and let only administrators set them.

## 11. Node affinity

**Node affinity** is the expressive form of `nodeSelector`, in `spec.affinity.nodeAffinity`:

- `requiredDuringSchedulingIgnoredDuringExecution`: a **filter**. A list of `nodeSelectorTerms`; terms are **ORed**, the `matchExpressions` inside one term are **ANDed**.
- `preferredDuringSchedulingIgnoredDuringExecution`: a **score**. A list of terms with a `weight` from 1 to 100; for each node the scheduler adds the weights of the terms it matches.
- Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` (the last two compare a label value as an integer).
- "IgnoredDuringExecution" means what section 10 showed: once running, the pod stays even if the node's labels change.

If both `nodeSelector` and `nodeAffinity` are given, the node must satisfy both.

```yaml
# file: affinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: affinity-demo
spec:
  replicas: 4
  selector:
    matchLabels: {app: affinity-demo}
  template:
    metadata:
      labels: {app: affinity-demo}
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:            # term 1: an SSD node of generation 3 or newer
              - {key: disktype, operator: In, values: [ssd]}
              - {key: example.com/generation, operator: Gt, values: ["2"]}
            - matchExpressions:            # OR term 2: any node in zone-a
              - {key: topology.kubernetes.io/zone, operator: In, values: [zone-a]}
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f affinity.yaml
deployment.apps/affinity-demo created
$ kubectl rollout status deployment/affinity-demo --timeout=120s | tail -1
deployment "affinity-demo" successfully rolled out
$ kubectl get pods -l app=affinity-demo -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
<any> g05-worker
<any> g05-worker3
```

`g05-worker2` (SSD but generation 2, and in zone-b) matches neither term, so no pod goes there. How the 4 pods split between the two allowed nodes depends on the scores, so the counts vary.

### Preferred node affinity

Preferences add points; the node with the highest total wins. Here a single pod prefers SSD (weight 20) and strongly prefers generation 3 (weight 80):

```yaml
# file: preferred.yaml
apiVersion: v1
kind: Pod
metadata:
  name: preferred
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
          - {key: example.com/generation, operator: In, values: ["3"]}
      - weight: 20
        preference:
          matchExpressions:
          - {key: disktype, operator: In, values: [ssd]}
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f preferred.yaml
pod/preferred created
$ kubectl wait --for=condition=Ready pod/preferred --timeout=60s
pod/preferred condition met
$ kubectl get pod preferred -o jsonpath='{.spec.nodeName}{"\n"}'
g05-worker3
$ kubectl delete -f preferred.yaml -f affinity.yaml -f ssd-only.yaml --now
pod "preferred" deleted from default namespace
deployment.apps "affinity-demo" deleted from default namespace
deployment.apps "ssd-only" deleted from default namespace
```

Preferences compete with the other scoring plugins (spreading, resource balance, image locality), each normalized to 0–100 and then weighted. A preference therefore usually wins for a single pod on an empty cluster, but it is not a guarantee: if you **need** a placement, use the required form.

## 12. Pod affinity and anti-affinity

**Inter-pod affinity** places pods relative to **other pods** instead of node labels: "run next to the cache" (affinity) or "never two replicas together" (anti-affinity). Each term has:

- a `labelSelector` (and optionally `namespaces` or a `namespaceSelector`; by default only the pod's own namespace) that picks the *other* pods;
- a `topologyKey`: a node label that defines what "together" means. `kubernetes.io/hostname` means the same node; `topology.kubernetes.io/zone` means the same zone;
- optionally `matchLabelKeys` / `mismatchLabelKeys`: label keys whose values are copied from the incoming pod into the selector (explained below).

Like node affinity, each comes in a required (filter) and a preferred (score, with weight) form.

### Co-locating with affinity

The orders API keeps a small Redis cache. We want every API pod in the **same zone** as the cache, to keep latency low:

```yaml
# file: cache-affinity.yaml
apiVersion: v1
kind: Pod
metadata:
  name: orders-cache
  labels: {app: orders-cache}
spec:
  nodeSelector:
    kubernetes.io/hostname: g05-worker      # pin the cache to zone-a for the demo
  containers:
  - name: redis
    image: redis:8.6-alpine
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels: {app: orders-cache}
            topologyKey: topology.kubernetes.io/zone
      containers:
      - name: api
        image: nginx:1.31-alpine
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f cache-affinity.yaml
pod/orders-cache created
deployment.apps/orders-api created
$ kubectl rollout status deployment/orders-api --timeout=120s | tail -1
deployment "orders-api" successfully rolled out
$ kubectl get pods -l 'app in (orders-api,orders-cache)' -o jsonpath='{range .items[*]}{.metadata.labels.app} {.spec.nodeName}{"\n"}{end}' | sort | uniq -c
      3 orders-api g05-worker
      1 orders-cache g05-worker
$ kubectl delete -f cache-affinity.yaml --now
pod "orders-cache" deleted from default namespace
deployment.apps "orders-api" deleted from default namespace
```

`zone-a` has only one node, so "same zone" became "same node". With `topologyKey: kubernetes.io/hostname` it would always be the same node.

### Spreading replicas with anti-affinity

Required anti-affinity on `hostname` guarantees at most one replica per node. That also means **at most as many replicas as nodes**:

```yaml
# file: one-per-node.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: one-per-node
spec:
  replicas: 4
  selector:
    matchLabels: {app: one-per-node}
  template:
    metadata:
      labels: {app: one-per-node}
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels: {app: one-per-node}
            topologyKey: kubernetes.io/hostname
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f one-per-node.yaml
deployment.apps/one-per-node created
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 deployment/one-per-node --timeout=120s
deployment.apps/one-per-node condition met
$ kubectl get pods -l app=one-per-node -o jsonpath='{range .items[*]}{.status.phase} {.spec.nodeName}{"\n"}{end}' | sort
Pending
Running g05-worker
Running g05-worker2
Running g05-worker3
$ kubectl get pods -l app=one-per-node --field-selector=status.phase=Pending -o jsonpath='{.items[0].status.conditions[0].message}{"\n"}'
0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 node(s) didn't match pod anti-affinity rules. preemption: 0/4 nodes are available: 1 Preemption is not helpful for scheduling, 3 No preemption victims found for incoming pod.
```

The fourth replica stays `Pending` until a fourth node appears. If "at most one per node" is a wish, not a rule, use `preferredDuringSchedulingIgnoredDuringExecution`, or better, a topology spread constraint (section 14), which expresses "evenly" instead of "never together".

### The rolling-update trap and `matchLabelKeys`

Now scale down to 3 and roll out a new version. The Deployment uses the default strategy (`maxSurge: 25%`, `maxUnavailable: 25%`, which for 3 replicas means 1 extra pod and 0 unavailable). The surge pod must avoid **every** pod with `app=one-per-node`, including the old ones it is supposed to replace, so it can never be scheduled, and the rollout never makes progress:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl scale deployment one-per-node --replicas=3
deployment.apps/one-per-node scaled
$ kubectl rollout status deployment/one-per-node --timeout=60s | tail -1
deployment "one-per-node" successfully rolled out
$ kubectl set env deployment/one-per-node VERSION=2
deployment.apps/one-per-node env updated
$ kubectl rollout status deployment/one-per-node --timeout=30s
Waiting for deployment "one-per-node" rollout to finish: <any>
...
error: timed out waiting for the condition
$ kubectl get pods -l app=one-per-node -o jsonpath='{range .items[*]}{.status.phase} {.spec.nodeName}{"\n"}{end}' | sort
Pending
Running g05-worker
Running g05-worker2
Running g05-worker3
```

The fix is `matchLabelKeys: [pod-template-hash]`. The Deployment controller labels every pod with the hash of its template; `matchLabelKeys` takes the value of that label **from the incoming pod** and adds it to the selector, so new pods only avoid other new pods.

You cannot repair the stuck rollout just by applying the fixed manifest, though. Required anti-affinity is **symmetric**: the old pods still carry the old rule ("keep every `app=one-per-node` pod away from me"), and the scheduler honours the anti-affinity of pods that are already running, too. So we delete the Deployment and create it again with the new rule:

```yaml
# file: one-per-node.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: one-per-node
spec:
  replicas: 3
  selector:
    matchLabels: {app: one-per-node}
  template:
    metadata:
      labels: {app: one-per-node}
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels: {app: one-per-node}
            matchLabelKeys: [pod-template-hash]    # only compare with pods of the same revision
            topologyKey: kubernetes.io/hostname
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete deployment one-per-node --now
deployment.apps "one-per-node" deleted from default namespace
$ kubectl apply -f one-per-node.yaml
deployment.apps/one-per-node created
$ kubectl rollout status deployment/one-per-node --timeout=120s | tail -1
deployment "one-per-node" successfully rolled out
$ kubectl set env deployment/one-per-node VERSION=2
deployment.apps/one-per-node env updated
$ kubectl rollout status deployment/one-per-node --timeout=180s | tail -1
deployment "one-per-node" successfully rolled out
$ kubectl get pods -l app=one-per-node -o go-template='{{range .items}}{{if not .metadata.deletionTimestamp}}{{.spec.nodeName}}{{"\n"}}{{end}}{{end}}' | sort | uniq -c
      1 g05-worker
      1 g05-worker2
      1 g05-worker3
$ kubectl delete -f one-per-node.yaml --now
deployment.apps "one-per-node" deleted from default namespace
```

(The Go template skips pods that are still terminating; `kubectl get` shows those as `Running` until they are gone.) During the rollout a new pod may share a node with an old one (they have different hashes), but never with another new one.

`matchLabelKeys` in pod affinity is GA in Kubernetes 1.37 (it was beta and on by default since 1.31). The same field exists in topology spread constraints (section 14). `mismatchLabelKeys` is the opposite: "avoid pods whose value for this key **differs** from mine", useful to keep tenants apart (`mismatchLabelKeys: [tenant]`).

### Costs and limits of inter-pod affinity

- Inter-pod affinity is the most expensive scheduling feature: for each candidate node the scheduler must look at pods on other nodes. The docs advise against it in clusters of more than several hundred nodes; prefer topology spread constraints for spreading.
- Every node must carry the `topologyKey` label; nodes without it are treated as not matching.
- Required **anti**-affinity is symmetric: an existing pod's anti-affinity also keeps new pods away from it, even if the new pod has no rules.
- Terms across namespaces (`namespaceSelector: {}` means all namespaces) can be restricted by a quota with the `CrossNamespacePodAffinity` scope.

## 13. Taints and tolerations

Affinity **attracts** pods to nodes. Taints do the opposite: a **taint** on a node **repels** every pod that does not have a matching **toleration**. A taint has a key, an optional value and an **effect**:

| Effect | New pods without a toleration | Pods already running without a toleration |
|---|---|---|
| `NoSchedule` | are not scheduled here | stay |
| `PreferNoSchedule` | avoided if possible (a score, not a filter) | stay |
| `NoExecute` | are not scheduled here | are **evicted**, at once or after `tolerationSeconds` |

A toleration matches a taint when the keys and effects match and either `operator: Equal` with the same value, or `operator: Exists` (any value). A toleration with an empty `key` and `operator: Exists` tolerates **everything**; DaemonSets for networking and logging use it.

### The taints you already have

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'
NAME                TAINTS
g05-control-plane   node-role.kubernetes.io/control-plane
g05-worker          <none>
g05-worker2         <none>
g05-worker3         <none>
$ kubectl run tol-peek --image=busybox:1.38 -- sleep 3600
pod/tol-peek created
$ kubectl get pod tol-peek -o jsonpath='{range .spec.tolerations[*]}{.key} {.effect} {.tolerationSeconds}{"\n"}{end}'
node.kubernetes.io/not-ready NoExecute 300
node.kubernetes.io/unreachable NoExecute 300
$ kubectl delete pod tol-peek --now
pod "tol-peek" deleted from default namespace
```

- The control-plane node has a `NoSchedule` taint, which is why no demo pod ever landed there.
- Every pod gets two tolerations it did not ask for, added by the `DefaultTolerationSeconds` admission plugin. When a node becomes `NotReady` or unreachable, the node lifecycle controller taints it with `node.kubernetes.io/not-ready` or `node.kubernetes.io/unreachable` (effect `NoExecute`), and these tolerations mean: "stay bound to a dead node for **5 minutes** before being evicted". That is why pods on a crashed node take five minutes to be replaced. Set a shorter `tolerationSeconds` for these two keys on pods that must fail over quickly.

Other taints the system adds by itself: `node.kubernetes.io/memory-pressure`, `disk-pressure`, `pid-pressure` (section 6), `network-unavailable`, `unschedulable` (from `kubectl cordon`), and `node.cloudprovider.kubernetes.io/uninitialized` while a cloud controller sets the node up. The DaemonSet controller adds matching tolerations to DaemonSet pods automatically, so node agents keep running on unhealthy or cordoned nodes.

### NoSchedule: dedicated nodes

Taint `g05-worker3` for batch work. Ordinary pods no longer go there:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl taint node g05-worker3 dedicated=batch:NoSchedule
node/g05-worker3 tainted
$ kubectl create deployment plain --image=busybox:1.38 --replicas=6 -- sleep 3600
deployment.apps/plain created
$ kubectl rollout status deployment/plain --timeout=120s | tail -1
deployment "plain" successfully rolled out
$ kubectl get pods -l app=plain -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort -u
g05-worker
g05-worker2
```

A toleration only **allows** a pod onto the tainted node; it does not **send** it there. To build a dedicated pool you need both: the taint keeps others out, and node affinity (or a nodeSelector) keeps the batch pods in.

```yaml
# file: batch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch
spec:
  replicas: 4
  selector:
    matchLabels: {app: batch}
  template:
    metadata:
      labels: {app: batch}
    spec:
      tolerations:                       # allowed onto the batch node...
      - key: dedicated
        operator: Equal
        value: batch
        effect: NoSchedule
      nodeSelector:                      # ...and required to go there
        kubernetes.io/hostname: g05-worker3
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f batch.yaml
deployment.apps/batch created
$ kubectl rollout status deployment/batch --timeout=120s | tail -1
deployment "batch" successfully rolled out
$ kubectl get pods -l app=batch -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
      4 g05-worker3
$ kubectl delete deployment plain batch --now
deployment.apps "plain" deleted from default namespace
deployment.apps "batch" deleted from default namespace
$ kubectl taint node g05-worker3 dedicated=batch:NoSchedule-
node/g05-worker3 untainted
```

In real clusters you would label the pool (`pool=batch`) rather than pin a hostname. The trailing `-` removes a taint (`kubectl taint node NAME KEY[:EFFECT]-`), just like `kubectl label node NAME KEY-` removes a label.

### NoExecute and tolerationSeconds

`NoExecute` also acts on pods that are already running. Three pods on `g05-worker2`:

```yaml
# file: noexecute.yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-toleration
  labels: {demo: noexecute}
spec:
  nodeName: g05-worker2        # bypasses the scheduler (section 18); fine for a demo
  terminationGracePeriodSeconds: 0
  containers:
  - {name: app, image: busybox:1.38, command: ["sleep", "3600"]}
---
apiVersion: v1
kind: Pod
metadata:
  name: tolerates-20s
  labels: {demo: noexecute}
spec:
  nodeName: g05-worker2
  terminationGracePeriodSeconds: 0
  tolerations:
  - {key: maintenance, operator: Exists, effect: NoExecute, tolerationSeconds: 20}
  containers:
  - {name: app, image: busybox:1.38, command: ["sleep", "3600"]}
---
apiVersion: v1
kind: Pod
metadata:
  name: tolerates-forever
  labels: {demo: noexecute}
spec:
  nodeName: g05-worker2
  terminationGracePeriodSeconds: 0
  tolerations:
  - {key: maintenance, operator: Exists, effect: NoExecute}
  containers:
  - {name: app, image: busybox:1.38, command: ["sleep", "3600"]}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f noexecute.yaml
pod/no-toleration created
pod/tolerates-20s created
pod/tolerates-forever created
$ kubectl wait --for=condition=Ready pod/no-toleration pod/tolerates-20s pod/tolerates-forever --timeout=60s
pod/no-toleration condition met
pod/tolerates-20s condition met
pod/tolerates-forever condition met
$ date +%s > t0; kubectl taint node g05-worker2 maintenance=now:NoExecute
node/g05-worker2 tainted
$ kubectl wait --for=delete pod/no-toleration --timeout=30s >/dev/null && echo no-toleration is gone
no-toleration is gone
$ kubectl get pods -l demo=noexecute -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME                STATUS
tolerates-20s       Running
tolerates-forever   Running
$ kubectl wait --for=delete pod/tolerates-20s --timeout=60s
pod/tolerates-20s condition met
$ echo "gone about $(( ($(date +%s) - $(cat t0) + 5) / 10 * 10 )) seconds after the taint"
gone about 20 seconds after the taint
$ kubectl get pods -l demo=noexecute -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME                STATUS
tolerates-forever   Running
$ kubectl taint node g05-worker2 maintenance-
node/g05-worker2 untainted
$ kubectl delete pod tolerates-forever --now
pod "tolerates-forever" deleted from default namespace
```

The pod without a toleration was evicted immediately, the one with `tolerationSeconds: 20` about 20 seconds after the taint appeared, and the one with an unlimited toleration stayed. The eviction is done by the **taint eviction controller** in `kube-controller-manager`. A pod deleted this way gets the condition `DisruptionTarget` with reason `DeletionByTaintManager`, which Jobs can match in a `podFailurePolicy` ([guide 02](02-workloads.md)).

### Cordon is a taint

`kubectl cordon` marks a node unschedulable; the node controller turns that into a taint:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl cordon g05-worker
node/g05-worker cordoned
$ kubectl get node g05-worker -o jsonpath='{.spec.unschedulable} {.spec.taints[*].key}:{.spec.taints[*].effect}{"\n"}'
true node.kubernetes.io/unschedulable:NoSchedule
$ kubectl get nodes g05-worker
NAME         STATUS                     ROLES    AGE<any>VERSION
g05-worker   Ready,SchedulingDisabled   <none>   <any>v1.37.0
$ kubectl uncordon g05-worker
node/g05-worker uncordoned
```

### When to use what

| Goal | Tool |
|---|---|
| Pod must run on nodes with property X | nodeSelector or required node affinity |
| Keep everyone **else** off special nodes (GPUs, licensed software, a team's pool) | taint the nodes + tolerations on the allowed pods (+ affinity to keep them there) |
| Drain a node for maintenance | `kubectl drain` (cordon + evictions respecting PDBs, section 16), not a raw `NoExecute` taint |
| Fail over faster when a node dies | lower `tolerationSeconds` for `not-ready` / `unreachable` |

## 14. Topology spread constraints

Anti-affinity says "never together"; **topology spread constraints** say "evenly". They are the recommended way to spread replicas over zones and nodes for high availability. Each constraint in `spec.topologySpreadConstraints` has:

| Field | Meaning |
|---|---|
| `topologyKey` | node label that defines the domains (`topology.kubernetes.io/zone`, `kubernetes.io/hostname`) |
| `labelSelector` | which pods are counted (normally your own app's pods) |
| `maxSkew` | the largest allowed difference between the domain with the most matching pods and the domain with the fewest |
| `whenUnsatisfiable` | `DoNotSchedule` (a filter: stay Pending rather than break the rule) or `ScheduleAnyway` (a score: prefer the least-skewed placement) |
| `minDomains` | with `DoNotSchedule`: treat the rule as if there were at least this many domains (empty domains count as 0) |
| `matchLabelKeys` | label keys copied from the incoming pod into the selector; `[pod-template-hash]` spreads each Deployment revision separately |
| `nodeAffinityPolicy` | `Honor` (default): only nodes the pod could run on (nodeSelector/affinity) count as domains; `Ignore`: all nodes count |
| `nodeTaintsPolicy` | `Ignore` (default): tainted nodes count as domains; `Honor`: nodes whose taints the pod does not tolerate are left out |

A small helper prints how many pods of an app run in each zone:

```sh
# file: zones.sh
# Usage: sh zones.sh APP  -> number of Running pods with label app=APP per zone
for n in $(kubectl get pods -l app=$1 --field-selector=status.phase=Running -o jsonpath='{range .items[*]}{.spec.nodeName}{" "}{end}'); do
  kubectl get node $n -o jsonpath='{.metadata.labels.topology\.kubernetes\.io/zone}{"\n"}'
done | sort | uniq -c
echo "pending: $(kubectl get pods -l app=$1 --field-selector=status.phase=Pending --no-headers 2>/dev/null | wc -l)"
```

### Spreading over zones

Our zones are deliberately uneven: `zone-a` has one node, `zone-b` two. Without any rule, the default scoring spreads pods per **node**, so `zone-b` would get about two thirds of them. With a zone constraint:

```yaml
# file: spread.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread
spec:
  replicas: 6
  selector:
    matchLabels: {app: spread}
  template:
    metadata:
      labels: {app: spread}
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels: {app: spread}
        matchLabelKeys: [pod-template-hash]
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f spread.yaml
deployment.apps/spread created
$ kubectl rollout status deployment/spread --timeout=120s | tail -1
deployment "spread" successfully rolled out
$ sh zones.sh spread
      3 zone-a
      3 zone-b
pending: 0
$ kubectl scale deployment spread --replicas=7
deployment.apps/spread scaled
$ kubectl rollout status deployment/spread --timeout=120s | tail -1
deployment "spread" successfully rolled out
$ sh zones.sh spread | sed -n '$p'
pending: 0
```

Six pods split 3/3 even though `zone-a` is a single node. The seventh pod may go to either zone (skew 4−3 = 1 is allowed). `zone-a`'s only node now carries as many pods as the two `zone-b` nodes together: spreading over zones is about surviving the loss of a zone, not about balancing nodes. Add a second constraint on `kubernetes.io/hostname` (usually `ScheduleAnyway`) for that.

### Conflicting constraints

Constraints are ANDed. Ask for an even spread over zones **and** over nodes, both as hard rules, and they cannot both hold for 6 pods on this lopsided cluster:

```yaml
# file: spread-strict.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-strict
spec:
  replicas: 6
  selector:
    matchLabels: {app: spread-strict}
  template:
    metadata:
      labels: {app: spread-strict}
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels: {app: spread-strict}
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels: {app: spread-strict}
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f spread-strict.yaml
deployment.apps/spread-strict created
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=5 deployment/spread-strict --timeout=120s
deployment.apps/spread-strict condition met
$ sh zones.sh spread-strict
      2 zone-a
      3 zone-b
pending: 1
$ kubectl get pods -l app=spread-strict --field-selector=status.phase=Pending -o jsonpath='{.items[0].status.conditions[0].message}{"\n"}'
0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 node(s) didn't match pod topology spread constraints. preemption: 0/4 nodes are available: 1 Preemption is not helpful for scheduling, 3 No preemption victims found for incoming pod.
```

Five pods run, 2/3 over zones and 2/2/1 over nodes. The sixth would have to go to `zone-a` (zone rule) but `g05-worker` already has 2 pods against the 1 of another node (node rule). The message does not say which constraint failed on which node, so you have to reason it out as above. The fix is a softer rule: make one of the two `ScheduleAnyway`.

### minDomains

`minDomains` protects against a zone that has temporarily no nodes (or, with the cluster autoscaler, no nodes **yet**). With `minDomains: 3` and only two zones, the scheduler treats the missing third zone as a domain with 0 pods, so with `maxSkew: 1` each real zone may hold at most 1 pod:

```yaml
# file: spread-mindomains.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-min
spec:
  replicas: 4
  selector:
    matchLabels: {app: spread-min}
  template:
    metadata:
      labels: {app: spread-min}
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        minDomains: 3
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels: {app: spread-min}
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f spread-mindomains.yaml
deployment.apps/spread-min created
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=2 deployment/spread-min --timeout=120s
deployment.apps/spread-min condition met
$ sh zones.sh spread-min
      1 zone-a
      1 zone-b
pending: 2
$ kubectl delete -f spread.yaml -f spread-strict.yaml -f spread-mindomains.yaml --now
deployment.apps "spread" deleted from default namespace
deployment.apps "spread-strict" deleted from default namespace
deployment.apps "spread-min" deleted from default namespace
$ kubectl wait --for=delete pod -l 'app in (spread,spread-strict,spread-min)' --timeout=180s >/dev/null 2>&1; kubectl get pods -l 'app in (spread,spread-strict,spread-min)' -o name | wc -l
0
```

On a cloud with the cluster autoscaler, those `Pending` pods are exactly what makes the autoscaler add a node in the third zone (section 25). Without `minDomains`, the scheduler would happily put all replicas into the two zones that exist.

### Things to know

- Spreading happens **only at scheduling time**. After a node failure and recovery, or a scale-down, pods are not moved back. The [descheduler](https://github.com/kubernetes-sigs/descheduler) (a separate project) can evict pods that violate constraints so they are rescheduled.
- When a Deployment scales **down**, the ReplicaSet controller does not consult the constraints; the result can be skewed.
- The `labelSelector` should match the pod's own labels. Without `matchLabelKeys: [pod-template-hash]`, old and new pods of a rolling update are counted together, which can skew the new revision.
- The scheduler has **cluster-wide default constraints** that apply to pods that define none: `maxSkew: 3` over `kubernetes.io/hostname` and `maxSkew: 5` over `topology.kubernetes.io/zone`, both `ScheduleAnyway`. That is why replicas spread over nodes even when you ask for nothing. They can be changed in the scheduler configuration (section 18).

## 15. Priority classes and preemption

When a cluster is full, which pods win? A **PriorityClass** is a cluster-scoped object that maps a name to an integer **priority**. A pod names one in `spec.priorityClassName`; the `Priority` admission plugin copies the value into `spec.priority`. Priority does two things:

1. **Queue order**: pending pods with a higher priority are tried first.
2. **Preemption**: if a pending pod fits nowhere, the scheduler looks for a node where evicting **lower-priority** pods would make room, deletes those "victims" (gracefully) and nominates the node for the waiting pod (`status.nominatedNodeName`).

It also matters for node-pressure eviction (section 6) and for graceful node shutdown.

Two classes always exist, for the cluster's own components:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get priorityclasses
NAME                      VALUE        GLOBAL-DEFAULT   AGE<any>PREEMPTIONPOLICY
system-cluster-critical   2000000000   false            <any>PreemptLowerPriority
system-node-critical      2000001000   false            <any>PreemptLowerPriority
$ kubectl get pods -n kube-system -l k8s-app=kube-dns -o custom-columns=NAME:.metadata.name,CLASS:.spec.priorityClassName,PRIORITY:.spec.priority
NAME<any>CLASS                     PRIORITY
coredns-<any>system-cluster-critical   2000000000
coredns-<any>system-cluster-critical   2000000000
```

User-defined classes may use values up to 1,000,000,000 (one billion); higher values are reserved. Pods without a class get the class marked `globalDefault: true`, or priority 0 if there is none.

```yaml
# file: priorityclasses.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: orders-batch
value: 1000
description: "Reports and other work that can wait."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: orders-critical
value: 100000
description: "The orders API. May preempt batch work."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: orders-important-polite
value: 50000
preemptionPolicy: Never          # jumps the queue but never evicts anyone
description: "High priority, but non-preempting."
```

### A preemption, step by step

The cluster has 6 dongles (2 per worker). Batch work takes all of them:

```yaml
# file: batch-filler.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: report-worker
spec:
  replicas: 6
  selector:
    matchLabels: {app: report-worker}
  template:
    metadata:
      labels: {app: report-worker}
    spec:
      priorityClassName: orders-batch
      terminationGracePeriodSeconds: 5
      containers:
      - name: worker
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {example.com/dongle: "1"}
          limits: {example.com/dongle: "1"}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f priorityclasses.yaml -f batch-filler.yaml
priorityclass.scheduling.k8s.io/orders-batch created
priorityclass.scheduling.k8s.io/orders-critical created
priorityclass.scheduling.k8s.io/orders-important-polite created
deployment.apps/report-worker created
$ kubectl rollout status deployment/report-worker --timeout=120s | tail -1
deployment "report-worker" successfully rolled out
$ kubectl describe node g05-worker | grep 'example.com/dongle  ' | awk '{print "requests:", $2, " limits:", $3}'
requests: 2  limits: 2
```

Now the critical orders API arrives and needs 2 dongles on one node:

```yaml
# file: critical.yaml
apiVersion: v1
kind: Pod
metadata:
  name: orders-api-critical
spec:
  priorityClassName: orders-critical
  containers:
  - name: api
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests: {example.com/dongle: "2"}
      limits: {example.com/dongle: "2"}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f critical.yaml
pod/orders-api-critical created
$ kubectl wait --for=condition=Ready pod/orders-api-critical --timeout=120s
pod/orders-api-critical condition met
$ kubectl get pod orders-api-critical -o jsonpath='priority={.spec.priority} node={.spec.nodeName}{"\n"}'
priority=100000 node=<any>
$ kubectl get events --field-selector reason=Preempted -o custom-columns=REASON:.reason,MESSAGE:.message
REASON      MESSAGE
Preempted   Preempted by pod <any> on node <any>
Preempted   Preempted by pod <any> on node <any>
$ kubectl get deployment report-worker
NAME            READY   UP-TO-DATE   AVAILABLE   AGE
report-worker   4/6     6            4           <any>
$ kubectl get pods -l app=report-worker --field-selector=status.phase=Pending -o jsonpath='{.items[0].status.conditions[0].message}{"\n"}'
0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 Insufficient example.com/dongle. preemption: <any>
```

What happened:

1. The critical pod failed the `NodeResourcesFit` filter on every node.
2. `DefaultPreemption` (a PostFilter plugin) simulated removing lower-priority pods node by node, and picked a node where removing the **fewest, lowest-priority** victims was enough: 2 batch pods on one node.
3. It deleted those two pods (they got a `DisruptionTarget` condition with reason `PreemptionByScheduler` and their normal graceful termination), set the critical pod's `nominatedNodeName`, and scheduled it there once the dongles were free.
4. The batch Deployment immediately created two replacement pods, which are now `Pending`: the scheduler finds no preemption victims for them, because the only pods they could evict have the same or a **higher** priority.

### Non-preempting priority

A pod with `preemptionPolicy: Never` gets the queue position of its priority but never evicts anybody. It waits for capacity to free up and then goes **before** lower-priority pending pods:

```yaml
# file: polite.yaml
apiVersion: v1
kind: Pod
metadata:
  name: polite
spec:
  priorityClassName: orders-important-polite
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests: {example.com/dongle: "1"}
      limits: {example.com/dongle: "1"}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f polite.yaml
pod/polite created
$ kubectl wait --for=condition=PodScheduled=false pod/polite --timeout=30s
pod/polite condition met
$ kubectl get pod polite -o jsonpath='{.status.phase}{"\n"}'
Pending
$ kubectl scale deployment report-worker --replicas=3
deployment.apps/report-worker scaled
$ kubectl wait --for=condition=Ready pod/polite --timeout=120s
pod/polite condition met
$ kubectl delete -f polite.yaml -f critical.yaml -f batch-filler.yaml --now
pod "polite" deleted from default namespace
pod "orders-api-critical" deleted from default namespace
deployment.apps "report-worker" deleted from default namespace
$ kubectl wait --for=delete pod -l app=report-worker --timeout=180s >/dev/null 2>&1; kubectl get pods -l app=report-worker -o name | wc -l
0
```

`polite` stayed Pending while the cluster was full, and got a dongle as soon as scaling down freed some.

### Things to know

- Preemption **ignores PodDisruptionBudgets if it has to**: it prefers victims whose PDBs allow the disruption, but will violate a PDB rather than fail (section 16).
- Preemption respects the victims' **graceful termination**: a victim with a 10-minute `terminationGracePeriodSeconds` keeps the resources for up to 10 minutes. Meanwhile the scheduler may place other pods; the nomination is not a reservation.
- If the pending pod has **inter-pod affinity** to lower-priority pods on a node, the scheduler will not preempt them on that node: without them, the affinity could not be satisfied anyway.
- Anyone who can create pods can use any PriorityClass. Restrict high classes with a ResourceQuota scoped by `PriorityClass` (section 9), and keep the two `system-*` classes for real cluster components (the docs show an admission configuration plus quota that limits them to `kube-system`).
- Priority is the right tool for **"which work matters more"**, not for **"which team pays more"**; for fair sharing between teams use quotas.

## 16. PodDisruptionBudgets and kubectl drain

Pods disappear for two kinds of reasons:

- **Involuntary disruptions**: a node crashes, a kernel panic, node-pressure eviction, a cloud VM is reclaimed. Nothing can prevent them; only replicas spread over nodes and zones help.
- **Voluntary disruptions**: someone or something chooses to remove a pod: `kubectl drain` for maintenance, a node upgrade, the cluster autoscaler removing an underused node, a descheduler. These go through the **Eviction API**, and the Eviction API respects **PodDisruptionBudgets**.

A **PodDisruptionBudget** (PDB) says how many pods matching a selector must stay available (`minAvailable`) or may be missing (`maxUnavailable`) during voluntary disruptions. Numbers or percentages; one of the two fields, not both. A pod counts as available when it is `Ready`.

Deleting a pod directly (`kubectl delete pod`), deleting a Deployment, or a rolling update do **not** use the Eviction API and ignore PDBs. Rolling updates have their own budget: `maxUnavailable` in the Deployment strategy ([guide 02](02-workloads.md)).

```yaml
# file: orders-api-pdb.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      topologySpreadConstraints:          # one replica per worker
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        nodeTaintsPolicy: Honor           # ignore cordoned/tainted nodes (explained below)
        labelSelector:
          matchLabels: {app: orders-api}
      containers:
      - name: api
        image: nginx:1.31-alpine
        readinessProbe:
          httpGet: {path: /, port: 80}
        resources:
          requests: {cpu: 10m, memory: 16Mi}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders-api
spec:
  minAvailable: 2
  selector:
    matchLabels: {app: orders-api}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-api-pdb.yaml
deployment.apps/orders-api created
poddisruptionbudget.policy/orders-api created
$ kubectl rollout status deployment/orders-api --timeout=120s | tail -1
deployment "orders-api" successfully rolled out
$ kubectl wait --for=jsonpath='{.status.disruptionsAllowed}'=1 pdb/orders-api --timeout=60s
poddisruptionbudget.policy/orders-api condition met
$ kubectl get pdb orders-api
NAME         MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
orders-api   2               N/A               1                     <any>
```

`ALLOWED DISRUPTIONS` is computed by the disruption controller: 3 healthy pods, 2 must stay, so 1 may be evicted right now.

### Draining a node

`kubectl drain` cordons the node (section 13) and then **evicts** every pod on it, retrying evictions that a PDB refuses. DaemonSet pods are skipped with `--ignore-daemonsets` (they would be recreated on the same node anyway), and pods with `emptyDir` data need `--delete-emptydir-data` because the data is lost.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl drain g05-worker --ignore-daemonsets --delete-emptydir-data --timeout=120s
node/g05-worker cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/kindnet-<any>, kube-system/kube-proxy-<any>
evicting pod default/orders-api-<any>
...
pod/orders-api-<any> evicted
...
node/g05-worker drained
$ kubectl get pods -l app=orders-api -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
<any> g05-worker2
<any> g05-worker3
```

One eviction, allowed by the budget, and the replacement pod went to another worker, which makes the spread 2/1 over the two schedulable workers.

That only worked because of `nodeTaintsPolicy: Honor`. A cordoned node carries the taint `node.kubernetes.io/unschedulable:NoSchedule`, and with the default `nodeTaintsPolicy: Ignore` it still counts as a spreading domain, now with **0** pods. Placing the replacement on either remaining worker would make the skew 2 − 0 = 2, more than `maxSkew: 1`, so the replacement stays `Pending` for the whole maintenance window. (This guide's first draft had exactly that bug; the test run caught it.) With `Honor`, nodes whose taints the pod does not tolerate are left out of the calculation.

Now make the budget strict and drain a second node. With `maxUnavailable: 0` no eviction is ever allowed, and the drain retries until its timeout:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl patch pdb orders-api --type=json -p '[{"op":"remove","path":"/spec/minAvailable"},{"op":"add","path":"/spec/maxUnavailable","value":0}]'
poddisruptionbudget.policy/orders-api patched
$ kubectl wait --for=jsonpath='{.status.disruptionsAllowed}'=0 pdb/orders-api --timeout=60s
poddisruptionbudget.policy/orders-api condition met
$ kubectl drain g05-worker2 --ignore-daemonsets --timeout=15s
node/g05-worker2 cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/kindnet-<any>, kube-system/kube-proxy-<any>
...
error when evicting pods/"orders-api-<any>" -n "default" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
...
error: unable to drain node "g05-worker2" due to error: <any>global timeout reached: 15s<any>
...
```

The pods stay where they are. In real life a too-strict PDB (`maxUnavailable: 0`, or `minAvailable` equal to the replica count) blocks node upgrades forever; managed Kubernetes services usually give up after a timeout and force the drain, so the budget does not even protect you. Make sure **at least one** disruption is always allowed.

You can call the Eviction API yourself; it answers HTTP 429 (Too Many Requests) when a PDB says no:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ POD=$(kubectl get pods -l app=orders-api -o jsonpath='{.items[0].metadata.name}'); printf '{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"%s"}}' $POD | kubectl create --raw /api/v1/namespaces/default/pods/$POD/eviction -f -
Error from server (TooManyRequests): Cannot evict pod as it would violate the pod's disruption budget.
$ kubectl uncordon g05-worker g05-worker2
node/g05-worker uncordoned
node/g05-worker2 uncordoned
$ kubectl delete -f orders-api-pdb.yaml --now
deployment.apps "orders-api" deleted from default namespace
poddisruptionbudget.policy "orders-api" deleted from default namespace
```

### Unhealthy pods and `unhealthyPodEvictionPolicy`

By default (`IfHealthyBudget`) a pod that is running but **not Ready** may only be evicted if the budget is currently satisfied. That can deadlock a drain: an application whose pods are all crash-looping never satisfies its budget, so its broken pods can never be evicted. Set:

```yaml
spec:
  unhealthyPodEvictionPolicy: AlwaysAllow   # not-Ready pods can always be evicted
```

`AlwaysAllow` is the recommended setting for most workloads (GA since Kubernetes 1.31); the default stays `IfHealthyBudget` for compatibility.

### PDB rules of thumb

| Workload | Budget |
|---|---|
| Stateless, 3+ replicas | `maxUnavailable: 1` (or `25%`) |
| Quorum-based (etcd, ZooKeeper, a 3-node database cluster) | `minAvailable: 2` of 3, i.e. never lose quorum |
| Single replica | a PDB cannot help: either accept the downtime or run 2 replicas. `minAvailable: 1` on one replica blocks every drain |
| Batch Jobs | usually no PDB; let them be retried |

Always combine a PDB with replicas **spread over nodes** (section 14); a PDB on three replicas that all run on the same node protects nothing against that node failing.

## 17. RuntimeClass and pod overhead

A node can offer more than one **container runtime handler**: plain `runc`, a sandboxed runtime such as **gVisor** (`runsc`, a user-space kernel) or **Kata Containers** (each pod in a lightweight VM), or `runc` with special settings. A **RuntimeClass** (cluster-scoped, `node.k8s.io/v1`) gives a handler a name that pods can ask for with `spec.runtimeClassName`. It can also carry:

- `overhead.podFixed`: resources the sandbox itself costs (the VM, the gVisor kernel), **added** to the pod's requests for scheduling, quota, and the pod cgroup;
- `scheduling.nodeSelector` / `tolerations`: merged into the pod, so pods using this class only land on nodes that have the handler installed.

kind's containerd is configured with a second handler named `test-handler` (identical to `runc`, it exists for Kubernetes' own tests). We use it to show the mechanics; [guide 06](06-security.md) discusses gVisor and Kata as security tools.

```yaml
# file: runtimeclass.yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: sandboxed
handler: test-handler            # the name in the container runtime's configuration
overhead:
  podFixed:                      # what the sandbox costs per pod
    cpu: 250m
    memory: 120Mi
scheduling:
  nodeSelector:
    disktype: ssd                # pretend only SSD nodes have the runtime installed
---
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc                   # not installed on kind nodes
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: sandboxed
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
      limits: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: gvisor-pod
spec:
  runtimeClassName: gvisor
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f runtimeclass.yaml
runtimeclass.node.k8s.io/sandboxed created
runtimeclass.node.k8s.io/gvisor created
pod/sandboxed created
pod/gvisor-pod created
$ kubectl wait --for=condition=Ready pod/sandboxed --timeout=90s
pod/sandboxed condition met
$ kubectl get pod sandboxed -o jsonpath='overhead={.spec.overhead} nodeSelector={.spec.nodeSelector}{"\n"}'
overhead={"cpu":"250m","memory":"120Mi"} nodeSelector={"disktype":"ssd"}
$ NODE=$(kubectl get pod sandboxed -o jsonpath='{.spec.nodeName}'); kubectl describe node $NODE | grep -E '^  Namespace|default +sandboxed'
  Namespace                   Name                CPU Requests  CPU Limits  Memory Requests  Memory Limits  Age
  default                     sandboxed           350m (<any>)     350m (<any>)   184Mi (0%)       184Mi (0%)     <any>
$ NODE=$(kubectl get pod sandboxed -o jsonpath='{.spec.nodeName}'); UID_=$(kubectl get pod sandboxed -o jsonpath='{.metadata.uid}' | tr - _); docker exec $NODE sh -c "cd /sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice/kubelet-kubepods-pod$UID_.slice && echo pod cpu.max=\$(cat cpu.max) memory.max=\$(cat memory.max)"
pod cpu.max=35000 100000 memory.max=192937984
$ kubectl wait --for=jsonpath='{.status.conditions[?(@.type=="PodReadyToStartContainers")].status}'=False pod/gvisor-pod --timeout=60s
pod/gvisor-pod condition met
$ kubectl get events --field-selector involvedObject.name=gvisor-pod,reason=FailedCreatePodSandBox -o jsonpath='{.items[0].message}{"\n"}'
Failed to create pod sandbox: rpc error: code = Unknown desc = unable to get OCI runtime for sandbox "<any>": no runtime for "runsc" is configured
$ kubectl delete -f runtimeclass.yaml --now
runtimeclass.node.k8s.io "sandboxed" deleted
runtimeclass.node.k8s.io "gvisor" deleted
pod "sandboxed" deleted from default namespace
pod "gvisor-pod" deleted from default namespace
```

- The admission plugin `RuntimeClass` copied the overhead and the node selector into the pod spec.
- The scheduler and the node now count **350m / 184Mi** for a pod whose container asks for 100m / 64Mi.
- The **pod** cgroup gets the overhead on top of the container limits: 35% of a CPU and 184 MiB (192,937,984 bytes). The container's own cgroup still has its 100m / 64Mi limits; the extra room is for the sandbox processes.
- The `gvisor` class points at a handler the node does not have. The scheduler cannot know that (unless the class has a nodeSelector), so the pod is scheduled and then fails in the kubelet with `no runtime for "runsc" is configured`.

## 18. Scheduling gates, nodeName and scheduler profiles

### Scheduling gates

A pod created with `spec.schedulingGates` is not even considered by the scheduler until **all** gates are removed. Its status is `SchedulingGated`. Gates are for controllers that must do something before the pod may be placed: check a quota in an external system, wait for a batch of pods to be complete (gang scheduling), provision something. Without gates, such pods would sit in the scheduler's queue and cause pointless retries (and, with the cluster autoscaler, pointless scale-ups). Gates can only be **removed** after creation, never added.

```yaml
# file: gated.yaml
apiVersion: v1
kind: Pod
metadata:
  name: gated
spec:
  schedulingGates:
  - name: example.com/quota-check
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f gated.yaml
pod/gated created
$ kubectl get pod gated
NAME    READY   STATUS            RESTARTS   AGE
gated   0/1     SchedulingGated   0          <any>
$ kubectl get pod gated -o jsonpath='{.status.conditions[0].reason}: {.status.conditions[0].message}{"\n"}'
SchedulingGated: Scheduling is blocked due to non-empty scheduling gates
$ kubectl patch pod gated --type=json -p '[{"op":"add","path":"/spec/schedulingGates/-","value":{"name":"example.com/another"}}]'
The Pod "gated" is invalid: spec.schedulingGates[1].name: Forbidden: only deletion is allowed, but found new scheduling gate 'example.com/another'
$ kubectl patch pod gated --type=json -p '[{"op":"remove","path":"/spec/schedulingGates"}]'
pod/gated patched
$ kubectl wait --for=condition=Ready pod/gated --timeout=60s
pod/gated condition met
$ kubectl delete pod gated --now
pod "gated" deleted from default namespace
```

While a pod is gated, its scheduling directives (node selector, affinity, tolerations) may be made **stricter**, which lets a controller decide the placement before releasing the pod. Kueue, the Kubernetes-native job queueing system, works this way.

### nodeName: skipping the scheduler

A pod created with `spec.nodeName` already set is never seen by the scheduler; the kubelet on that node simply runs it. That means **no filters at all**: taints with effect `NoSchedule` are ignored and resources are only checked by the kubelet, which rejects the pod if it does not fit:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl run on-control-plane --image=busybox:1.38 --overrides='{"spec":{"nodeName":"g05-control-plane"}}' -- sleep 3600
pod/on-control-plane created
$ kubectl run too-big --image=busybox:1.38 --overrides='{"spec":{"nodeName":"g05-worker","containers":[{"name":"too-big","image":"busybox:1.38","resources":{"requests":{"cpu":"100"}}}]}}'
pod/too-big created
$ kubectl wait --for=condition=Ready pod/on-control-plane --timeout=60s
pod/on-control-plane condition met
$ kubectl wait --for=jsonpath='{.status.phase}'=Failed pod/too-big --timeout=60s
pod/too-big condition met
$ kubectl get pod too-big -o jsonpath='{.status.reason}: {.status.message}{"\n"}'
OutOfcpu: Pod was rejected: Node didn't have enough resource: cpu, requested: 100000, used: <any>, capacity: <any>
$ kubectl delete pod on-control-plane too-big --now
pod "on-control-plane" deleted from default namespace
pod "too-big" deleted from default namespace
```

The first pod runs on the control-plane node despite its taint; the second is rejected by the kubelet with `OutOfcpu` and is not retried anywhere else. Use `nodeName` for debugging and demos; in manifests prefer a `nodeSelector` on `kubernetes.io/hostname`, which keeps every other check.

### Scheduler configuration and profiles

`kube-scheduler` reads a `KubeSchedulerConfiguration` file (API `kubescheduler.config.k8s.io/v1`). It can enable, disable and reweight plugins, set plugin arguments, and define several **profiles**: one scheduler process that behaves like several schedulers, each with its own `schedulerName`. A pod picks one with `spec.schedulerName` (default: `default-scheduler`).

On a kubeadm cluster you change the main scheduler by editing its static pod manifest on the control-plane nodes ([guide 10](10-production-operations.md)); managed services rarely let you. Here we take the other route the docs describe: run a **second scheduler** as an ordinary Deployment, with one profile, `bin-packing`, that prefers the **most** allocated node instead of the least. That fills nodes one by one so that the cluster autoscaler can remove the empty ones, which is the usual reason for this strategy.

```yaml
# file: bin-packing-scheduler.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: bin-packing-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: bin-packing-scheduler-as-kube-scheduler
subjects:
- {kind: ServiceAccount, name: bin-packing-scheduler, namespace: kube-system}
roleRef: {kind: ClusterRole, name: "system:kube-scheduler", apiGroup: rbac.authorization.k8s.io}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: bin-packing-scheduler-as-volume-scheduler
subjects:
- {kind: ServiceAccount, name: bin-packing-scheduler, namespace: kube-system}
roleRef: {kind: ClusterRole, name: "system:volume-scheduler", apiGroup: rbac.authorization.k8s.io}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bin-packing-scheduler-auth-reader
  namespace: kube-system
subjects:
- {kind: ServiceAccount, name: bin-packing-scheduler, namespace: kube-system}
roleRef: {kind: Role, name: extension-apiserver-authentication-reader, apiGroup: rbac.authorization.k8s.io}
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: bin-packing-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    leaderElection:
      leaderElect: false            # one replica; use true (and a unique resourceName) for HA
    profiles:
    - schedulerName: bin-packing
      pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: MostAllocated     # default: LeastAllocated
            resources:
            - {name: cpu, weight: 1}
            - {name: memory, weight: 1}
      - name: PodTopologySpread
        args:
          defaultingType: List      # replace the cluster default spread constraints...
          defaultConstraints: []    # ...with none, so they do not fight the packing
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bin-packing-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels: {component: bin-packing-scheduler}
  template:
    metadata:
      labels: {component: bin-packing-scheduler}
    spec:
      serviceAccountName: bin-packing-scheduler
      priorityClassName: system-cluster-critical
      containers:
      - name: scheduler
        image: registry.k8s.io/kube-scheduler:v1.37.0
        command: ["kube-scheduler", "--config=/etc/scheduler/config.yaml"]
        resources:
          requests: {cpu: 50m, memory: 64Mi}
        volumeMounts:
        - {name: config, mountPath: /etc/scheduler}
      volumes:
      - name: config
        configMap: {name: bin-packing-scheduler-config}
```

Two identical Deployments of 6 pods, one per scheduler:

```yaml
# file: packed.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: packed
spec:
  replicas: 6
  selector:
    matchLabels: {app: packed}
  template:
    metadata:
      labels: {app: packed}
    spec:
      schedulerName: bin-packing          # handled by the second scheduler
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 200m, memory: 64Mi}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-default
spec:
  replicas: 6
  selector:
    matchLabels: {app: spread-default}
  template:
    metadata:
      labels: {app: spread-default}
    spec:                                 # schedulerName: default-scheduler
      containers:
      - name: app
        image: busybox:1.38
        command: ["sleep", "3600"]
        resources:
          requests: {cpu: 200m, memory: 64Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f bin-packing-scheduler.yaml
serviceaccount/bin-packing-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/bin-packing-scheduler-as-kube-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/bin-packing-scheduler-as-volume-scheduler created
rolebinding.rbac.authorization.k8s.io/bin-packing-scheduler-auth-reader created
configmap/bin-packing-scheduler-config created
deployment.apps/bin-packing-scheduler created
$ kubectl rollout status deployment/bin-packing-scheduler -n kube-system --timeout=180s | tail -1
deployment "bin-packing-scheduler" successfully rolled out
$ kubectl apply -f packed.yaml
deployment.apps/packed created
deployment.apps/spread-default created
$ kubectl rollout status deployment/packed --timeout=120s | tail -1
deployment "packed" successfully rolled out
$ kubectl rollout status deployment/spread-default --timeout=120s | tail -1
deployment "spread-default" successfully rolled out
$ kubectl get pods -l app=packed -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort -u | wc -l
1
$ kubectl get pods -l app=spread-default -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort -u | wc -l
3
$ kubectl get events --field-selector reason=Scheduled -o custom-columns=BY:.reportingComponent,MESSAGE:.message | grep -m1 'default/packed'
bin-packing         Successfully assigned default/packed-<any>
$ kubectl delete -f packed.yaml --now
deployment.apps "packed" deleted from default namespace
deployment.apps "spread-default" deleted from default namespace
```

The bin-packing scheduler put all six pods on **one** node (which one depends on what already runs there); the default scheduler spread its six pods over all **three** workers (usually 2/2/2, sometimes 3/2/1: spreading is a score, not a rule). The event's reporting component shows which scheduler bound the pod. If you set a `schedulerName` that no scheduler serves, the pod simply stays `Pending` with no events at all, a confusing symptom worth remembering.

Other things a `KubeSchedulerConfiguration` controls:

- `percentageOfNodesToScore`: in big clusters the scheduler stops looking after finding enough feasible nodes (adaptive by default, from 50% for 100 nodes down to 5%).
- per-plugin `weight` in `plugins.score.enabled`;
- `NodeResourcesFit` strategy `RequestedToCapacityRatio`, a custom curve between "spread" and "pack";
- `NodeResourcesBalancedAllocation`, `InterPodAffinity` (`hardPodAffinityWeight`), `DefaultPreemption` (`minCandidateNodesPercentage`) arguments;
- **scheduler extenders** (HTTP webhooks, legacy) and out-of-tree plugins compiled into a custom scheduler binary with the scheduling framework (the [scheduler-plugins](https://github.com/kubernetes-sigs/scheduler-plugins) project has coscheduling, capacity scheduling, network-aware plugins).

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete -f bin-packing-scheduler.yaml
serviceaccount "bin-packing-scheduler" deleted from kube-system namespace
clusterrolebinding.rbac.authorization.k8s.io "bin-packing-scheduler-as-kube-scheduler" deleted
clusterrolebinding.rbac.authorization.k8s.io "bin-packing-scheduler-as-volume-scheduler" deleted
rolebinding.rbac.authorization.k8s.io "bin-packing-scheduler-auth-reader" deleted from kube-system namespace
configmap "bin-packing-scheduler-config" deleted from kube-system namespace
deployment.apps "bin-packing-scheduler" deleted from kube-system namespace
```

## 19. Dynamic Resource Allocation (DRA)

Extended resources (section 2) are just counters: "this node has 2 dongles". They cannot say *which* dongle, describe its properties (model, memory, firmware), share one device between pods, or configure it. **Dynamic Resource Allocation** replaces counters with **structured devices** for GPUs, FPGAs, network cards and similar hardware. DRA has been **GA since Kubernetes 1.34** (API `resource.k8s.io/v1`, enabled by default); 1.37 adds more beta features on top (partitionable devices, consumable capacity, device binding conditions).

The objects:

| Object | Created by | Meaning |
|---|---|---|
| **ResourceSlice** | the DRA **driver** on each node | the devices a node has, with attributes and capacities |
| **DeviceClass** | the cluster admin (often shipped with the driver) | a named category of devices, a CEL selector plus optional config |
| **ResourceClaim** | a user, or generated from a template | a request for devices: "one device of class X whose memory ≥ 32Gi" |
| **ResourceClaimTemplate** | a user | a claim blueprint: each pod gets its own claim |

The scheduler's `DynamicResources` plugin finds a node whose ResourceSlices can satisfy every claim of the pod, **allocates** concrete devices (written into the claim's status), and then the kubelet asks the driver to **prepare** them (for example, set up the GPU and pass its device nodes to the container through CDI).

To show the scheduling half without real hardware, we publish a ResourceSlice by hand, pretending to be a driver called `gpu.example.com`:

```yaml
# file: dra.yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu.example.com
spec:
  selectors:
  - cel:
      expression: device.driver == "gpu.example.com"
---
apiVersion: resource.k8s.io/v1
kind: ResourceSlice                    # normally published by the driver's kubelet plugin
metadata:
  name: g05-worker2-gpus
spec:
  driver: gpu.example.com
  nodeName: g05-worker2
  pool:
    name: g05-worker2
    generation: 1
    resourceSliceCount: 1
  devices:
  - name: gpu-0
    attributes:
      model: {string: "LX-100"}
    capacity:
      memory: {value: 16Gi}
  - name: gpu-1
    attributes:
      model: {string: "LX-200"}
    capacity:
      memory: {value: 40Gi}
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: big-gpu
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.example.com
          selectors:
          - cel:
              expression: device.capacity["gpu.example.com"].memory.compareTo(quantity("32Gi")) >= 0
---
apiVersion: v1
kind: Pod
metadata:
  name: trainer
spec:
  resourceClaims:
  - name: gpu
    resourceClaimTemplateName: big-gpu
  containers:
  - name: train
    image: busybox:1.38
    command: ["sleep", "3600"]
    resources:
      claims:
      - name: gpu                      # this container uses the claim
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f dra.yaml
deviceclass.resource.k8s.io/gpu.example.com created
resourceslice.resource.k8s.io/g05-worker2-gpus created
resourceclaimtemplate.resource.k8s.io/big-gpu created
pod/trainer created
$ kubectl wait --for=condition=PodScheduled pod/trainer --timeout=60s
pod/trainer condition met
$ kubectl get pod trainer -o jsonpath='{.spec.nodeName}{"\n"}'
g05-worker2
$ kubectl get resourceclaims
NAME                STATE                AGE
trainer-gpu-<any>   allocated,reserved   <any>
$ kubectl get resourceclaims -o jsonpath='{.items[0].status.allocation.devices.results[0]}{"\n"}'
{"device":"gpu-1","driver":"gpu.example.com","pool":"g05-worker2","request":"gpu"}
$ until kubectl get events --field-selector involvedObject.name=trainer,reason=FailedPrepareDynamicResources -o name | grep -q .; do sleep 2; done
$ kubectl get events --field-selector involvedObject.name=trainer,reason=FailedPrepareDynamicResources -o jsonpath='{.items[0].message}{"\n"}'
Failed to prepare dynamic resources: prepare dynamic resources: DRA driver gpu.example.com is not registered
$ kubectl delete -f dra.yaml --now
deviceclass.resource.k8s.io "gpu.example.com" deleted
resourceslice.resource.k8s.io "g05-worker2-gpus" deleted
resourceclaimtemplate.resource.k8s.io "big-gpu" deleted from default namespace
pod "trainer" deleted from default namespace
```

The scheduler read the slice, evaluated the CEL selector against both devices, picked `gpu-1` (the only one with at least 32Gi), allocated it to a claim generated from the template (`trainer-gpu-...`), and bound the pod to the node that has the device. The second half fails, as expected: no driver is running on the node to prepare the device, so the pod stays in `ContainerCreating`. With a real driver (NVIDIA's DRA driver for GPUs, or the [dra-example-driver](https://github.com/kubernetes-sigs/dra-example-driver) which runs on kind) the container would start with the device attached.

What DRA adds over device plugins, in short:

- **Selection by attributes** with CEL (model, memory, driver version, PCIe root), not by a resource name per model.
- **Sharing**: one ResourceClaim can be referenced by several pods (they all get the same device).
- **Alternatives**: `firstAvailable` lists ("an LX-200, or else two LX-100s"), GA as `DRAPrioritizedList` in 1.37.
- **Admin access**, **device taints**, **partitionable devices** (for example, GPU slices) and **consumable capacity** (a share of a device's bandwidth or memory).
- **Extended resource mapping** (`DRAExtendedResource`): a DeviceClass may declare an `extendedResourceName`, so old pods that request `example.com/gpu: 1` are served by a DRA driver.

## 20. Metrics for autoscaling: metrics-server and `kubectl top`

Autoscalers need numbers. Kubernetes defines three **metrics APIs**, served by add-ons through API aggregation:

| API | Group | Typical provider | Used for |
|---|---|---|---|
| Resource metrics | `metrics.k8s.io` | **metrics-server** | CPU and memory of pods and nodes: `kubectl top`, HPA `Resource` metrics, VPA |
| Custom metrics | `custom.metrics.k8s.io` | Prometheus Adapter, KEDA, Datadog... | metrics attached to Kubernetes objects (requests per second per pod, per Ingress) |
| External metrics | `external.metrics.k8s.io` | KEDA, Prometheus Adapter, cloud adapters | metrics from outside the cluster (queue length, a cloud monitoring query) |

**metrics-server** scrapes each kubelet's `/metrics/resource` endpoint every 15 seconds and keeps only the latest values in memory. It is not a monitoring system (no history; use Prometheus for that, [guide 08](08-observability-and-troubleshooting.md)). Managed clusters usually install it for you. On kind we install release 0.9.1 and add `--kubelet-insecure-tls`, because kind's kubelets serve self-signed certificates that metrics-server cannot verify. Never use that flag on a real cluster: give kubelets properly signed serving certificates instead.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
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
$ kubectl patch deployment metrics-server -n kube-system --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
deployment.apps/metrics-server patched
$ kubectl rollout status deployment/metrics-server -n kube-system --timeout=180s | tail -1
deployment "metrics-server" successfully rolled out
$ kubectl wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=180s
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io condition met
$ until kubectl top nodes >/dev/null 2>&1; do sleep 5; done; kubectl top nodes | sed 's/  */ /g' | cut -d' ' -f1 | sort
NAME
g05-control-plane
g05-worker
g05-worker2
g05-worker3
```

(The numbers change every time, so the output above keeps only the node names; a real run shows `CPU(cores)`, `CPU(%)`, `MEMORY(bytes)` and `MEMORY(%)` per node.) `kubectl top pods` works the same way, with `--containers` for one line per container and `--sort-by=cpu|memory`. The data is also available raw from the aggregated API:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes/g05-worker | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["kind"], sorted(d["usage"]), d["window"])'
NodeMetrics ['cpu', 'memory'] <any>
```

Two things surprise people:

- `kubectl top` memory is the **working set** (memory in use minus inactive page cache), the same value the kubelet uses for eviction decisions. It is lower than `RSS + cache` from inside the container.
- CPU(%) in `kubectl top nodes` is relative to **allocatable**, and `kubectl top pods` shows absolute usage. Neither shows requests; for "used versus requested" use `kubectl describe node` (requests) next to `top`, or Prometheus.

## 21. HorizontalPodAutoscaler

The **HorizontalPodAutoscaler** (HPA, `autoscaling/v2`) changes the `replicas` of a Deployment, StatefulSet or any resource with a `scale` subresource, based on metrics. The HPA controller in `kube-controller-manager` runs every 15 seconds:

```
desiredReplicas = ceil( currentReplicas × currentMetricValue / targetMetricValue )
```

- For a `Utilization` target, the metric is the **average of usage / request** over the pods, so CPU-based HPA **needs CPU requests**: without them the HPA reports `missing request for cpu` and does nothing.
- If the ratio is within the **tolerance** (10% by default), nothing changes: a target of 50% and a measured 54% is "close enough".
- With several metrics, the HPA computes a desired count for each and takes the **largest**.
- Pods that are not yet Ready, or just started (the first 30 seconds of CPU are ignored by default) are treated conservatively: missing metrics count as 0% for scale-up and 100% for scale-down, which damps flapping.
- The result is clamped to `[minReplicas, maxReplicas]` and passed through the **behavior** rules (section 22).

### The orders API under load

To autoscale on CPU we need something that burns CPU per request. The orders API here is BusyBox's tiny web server with a CGI script that counts to 20,000 in shell for every request: a few tens of milliseconds of CPU, which is enough to make the effect visible.

```yaml
# file: orders-api.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-cgi
data:
  order: |
    #!/bin/sh
    # Simulates CPU-heavy order processing.
    i=0; while [ $i -lt 20000 ]; do i=$((i+1)); done
    printf 'Content-Type: text/plain\r\n\r\norder accepted by %s\n' "$HOSTNAME"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 1
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      terminationGracePeriodSeconds: 5   # BusyBox httpd as PID 1 ignores SIGTERM
      containers:
      - name: api
        image: busybox:1.38
        command: ["httpd", "-f", "-p", "8080", "-h", "/www"]
        ports:
        - containerPort: 8080
        readinessProbe:
          tcpSocket: {port: 8080}
        resources:
          requests: {cpu: 200m, memory: 32Mi}     # the HPA's 100%
          limits: {cpu: 500m, memory: 64Mi}
        volumeMounts:
        - {name: cgi, mountPath: /www/cgi-bin}
      volumes:
      - name: cgi
        configMap: {name: orders-api-cgi, defaultMode: 0755}
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
spec:
  selector: {app: orders-api}
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  terminationGracePeriodSeconds: 0
  containers:
  - name: client
    image: busybox:1.38
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-api.yaml
configmap/orders-api-cgi created
deployment.apps/orders-api created
service/orders-api created
pod/client created
$ kubectl rollout status deployment/orders-api --timeout=120s | tail -1
deployment "orders-api" successfully rolled out
$ kubectl wait --for=condition=Ready pod/client --timeout=60s
pod/client condition met
$ kubectl exec client -- wget -q -O- http://orders-api/cgi-bin/order
order accepted by orders-api-<any>
```

The HPA keeps average CPU at 50% of the request (100m per pod), between 1 and 8 replicas:

```yaml
# file: orders-api-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders-api
  minReplicas: 1
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 30     # default 300; shortened for the demo
```

`kubectl autoscale deployment orders-api --cpu=50% --min=1 --max=8` creates the same HPA without the `behavior` part. (Older kubectl versions spelled the flag `--cpu-percent`.)

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-api-hpa.yaml
horizontalpodautoscaler.autoscaling/orders-api created
$ kubectl wait --for=condition=ScalingActive hpa/orders-api --timeout=180s
horizontalpodautoscaler.autoscaling/orders-api condition met
$ kubectl get hpa orders-api
NAME         REFERENCE               TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
orders-api   Deployment/orders-api   cpu: 0%/50%   1         8         1          <any>
```

Now the load generator: one pod that calls the API in a tight loop.

```yaml
# file: load.yaml
apiVersion: v1
kind: Pod
metadata:
  name: load
spec:
  terminationGracePeriodSeconds: 0
  containers:
  - name: load
    image: busybox:1.38
    command: ["sh", "-c", "while true; do wget -q -O /dev/null http://orders-api/cgi-bin/order; done"]
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f load.yaml
pod/load created
$ until [ "$(kubectl get hpa orders-api -o jsonpath='{.status.currentReplicas}')" -ge 3 ]; do sleep 5; done; echo scaled up
scaled up
$ kubectl get hpa orders-api
NAME         REFERENCE               TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
orders-api   Deployment/orders-api   cpu: <any>%/50%   1         8         <any>   <any>
$ kubectl get events --field-selector involvedObject.kind=HorizontalPodAutoscaler,reason=SuccessfulRescale --sort-by=.lastTimestamp -o jsonpath='{range .items[*]}{.message}{"\n"}{end}'
New size: <any>; reason: cpu resource utilization (percentage of request) above target
...
```

A single client loop keeps the equivalent of about one CPU busy on the server side, which at 100m per pod means "about 8 pods" in theory. In practice the HPA settles at whatever number of replicas brings the average near 50%; on the test machine it went to 4–6 replicas within a minute, sometimes bumping into `maxReplicas`. When that happens the `ScalingLimited` condition says so:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get hpa orders-api -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
AbleToScale=True (<any>)
ScalingActive=True (ValidMetricFound)
ScalingLimited=<any>
ScaledToZero=False (NotScaledToZero)
```

- `AbleToScale`: the controller can read and update the scale subresource; reason `ScaleDownStabilized` / `ScaleUpStabilized` when behavior rules hold it back.
- `ScalingActive`: metrics are available. `False` with `FailedGetResourceMetric` is the classic "metrics-server not installed" or "no requests".
- `ScalingLimited`: the desired count hit `minReplicas` or `maxReplicas`.
- `ScaledToZero`: new in 1.37 with the beta scale-to-zero support (section 22).

(The loop waits for `currentReplicas`, not `desiredReplicas`: the HPA updates both in the same status write, and `currentReplicas` is what the Deployment really had at that moment. Waiting on the wrong one makes scripts race.)

Stop the load. With our 30-second scale-down window the HPA returns to one replica within about a minute; with the default 5-minute window it would take more than five:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete pod load --now
pod "load" deleted from default namespace
$ kubectl wait --for=jsonpath='{.status.currentReplicas}'=1 hpa/orders-api --timeout=300s
horizontalpodautoscaler.autoscaling/orders-api condition met
$ kubectl get events --field-selector involvedObject.kind=HorizontalPodAutoscaler,reason=SuccessfulRescale --sort-by=.lastTimestamp -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | tail -1
New size: 1; reason: All metrics below target
```

### HPA rules that save you trouble

- **Do not set `replicas` in the Deployment manifest** once an HPA manages it. Every `kubectl apply` of the manifest would reset the count, and the HPA would fight back. Remove the field (or use server-side apply, where the HPA owns it).
- Requests are the HPA's yardstick. If requests are 10× too low, 50% utilization means "5× what you asked for" and the HPA scales far too eagerly; if they are too high, it never scales. Size requests first (VPA in recommendation mode helps, section 23).
- CPU utilization is a poor signal for I/O-bound services: they can be overloaded at 20% CPU. Scale them on requests per second, latency or queue length (custom/external metrics, KEDA).
- HPA and VPA must not both act on the **same** metric of the same workload: VPA raises requests, which lowers utilization, which makes HPA scale in, and so on.
- `minReplicas` should cover your PDB and zone spreading: an HPA that scales to 1 replica makes `minAvailable: 1` block every drain (section 16).

## 22. HPA behavior and other metric types

### `behavior`: how fast to scale

Each direction (`scaleUp`, `scaleDown`) has:

- `stabilizationWindowSeconds`: the HPA looks at all recommendations in this window and picks the **highest** (for scale-down) or **lowest** (for scale-up). This prevents flapping when the metric oscillates. Defaults: 0 for scale-up, 300 for scale-down.
- `policies`: rate limits, each either `type: Pods` (add/remove at most N pods) or `type: Percent` (at most N% of current replicas) per `periodSeconds`.
- `selectPolicy`: `Max` (default: the policy allowing the biggest change wins), `Min`, or `Disabled` (never scale in this direction).
- `tolerance`: a per-direction tolerance instead of the cluster-wide 10% (GA in Kubernetes 1.37 as the `HPAConfigurableTolerance` feature).

```yaml
# file: hpa-behavior.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders-api
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      tolerance: 0.05                # react to 5% over target
      selectPolicy: Max
      policies:
      - {type: Percent, value: 100, periodSeconds: 15}   # double every 15 s...
      - {type: Pods, value: 4, periodSeconds: 15}        # ...or +4, whichever is more
    scaleDown:
      stabilizationWindowSeconds: 300
      selectPolicy: Min
      policies:
      - {type: Percent, value: 10, periodSeconds: 60}    # shed at most 10% per minute...
      - {type: Pods, value: 2, periodSeconds: 60}        # ...or 2 pods, whichever is less
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f hpa-behavior.yaml
horizontalpodautoscaler.autoscaling/orders-api configured
$ kubectl get hpa orders-api -o jsonpath='{.spec.behavior.scaleUp.tolerance} {.spec.behavior.scaleDown.policies[*].type}{"\n"}'
50m Percent Pods
$ kubectl wait --for=jsonpath='{.status.currentReplicas}'=2 hpa/orders-api --timeout=120s
horizontalpodautoscaler.autoscaling/orders-api condition met
```

The tolerance is a Kubernetes **quantity**, so `0.05` is stored and printed as `50m` (50 thousandths). Raising `minReplicas` to 2 took effect at once: the HPA scaled up to the new minimum without waiting for any metric.

That is the typical production shape: **scale up fast, scale down slowly**. Traffic spikes need capacity now, and removing pods too early costs more (cold caches, re-scaling) than keeping them a few minutes.

### Metric types

| `type` | Source | Example | Target types |
|---|---|---|---|
| `Resource` | metrics.k8s.io, averaged over all containers of the pods | CPU, memory | `Utilization` (% of request), `AverageValue` |
| `ContainerResource` | metrics.k8s.io, **one named container** (GA since 1.30) | the `api` container's CPU, ignoring the sidecar | `Utilization`, `AverageValue` |
| `Pods` | custom.metrics.k8s.io, a metric per pod | `http_requests_per_second` | `AverageValue` |
| `Object` | custom.metrics.k8s.io, a metric of another object | requests per second on an Ingress | `Value`, `AverageValue` |
| `External` | external.metrics.k8s.io | messages in a cloud queue | `Value`, `AverageValue` |

```yaml
# file: hpa-metrics-examples.yaml
# Reference only: the Pods/Object/External metrics need a custom/external metrics adapter.
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: shipping
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: shipping}
  minReplicas: 1
  maxReplicas: 30
  metrics:
  - type: ContainerResource
    containerResource:
      name: memory
      container: worker                  # ignore the log-shipper sidecar
      target: {type: Utilization, averageUtilization: 70}
  - type: Pods
    pods:
      metric: {name: jobs_in_progress}
      target: {type: AverageValue, averageValue: "5"}
  - type: Object
    object:
      describedObject: {apiVersion: networking.k8s.io/v1, kind: Ingress, name: orders}
      metric: {name: requests_per_second}
      target: {type: Value, value: "2k"}
  - type: External
    external:
      metric:
        name: queue_messages_ready
        selector: {matchLabels: {queue: shipping}}
      target: {type: AverageValue, averageValue: "30"}   # 30 messages per replica
```

The API server validates this manifest even though nothing could serve the custom metrics here; `--dry-run=server` proves the shape is right:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f hpa-metrics-examples.yaml --dry-run=server
horizontalpodautoscaler.autoscaling/shipping created (server dry run)
```

**Custom and external metrics in practice.** Something must implement the custom/external metrics API. The usual choices:

- **Prometheus Adapter**: translates PromQL queries into custom/external metrics. Flexible, but its configuration (rules with regexes) is notoriously awkward.
- **KEDA** (section 26): serves the external metrics API for its 70+ scalers and creates the HPAs for you. The most common choice today.
- Cloud adapters (Google Cloud Managed Service for Prometheus, Azure Monitor, Datadog Cluster Agent).

Only **one** adapter can serve each of `custom.metrics.k8s.io` and `external.metrics.k8s.io` in a cluster, because each is a single APIService. That is a common reason to standardize on KEDA.

### Scaling to zero

Normally `minReplicas` is at least 1, because with zero pods there is no CPU to measure. With `Object` or `External` metrics, zero makes sense ("no messages in the queue, no workers"). The `HPAScaleToZero` feature allows `minReplicas: 0` in that case; it was alpha for years, and in Kubernetes **1.37 it is beta and enabled by default** (the `ScaledToZero` condition seen above comes with it). KEDA has supported scale to zero for years by doing the 0 ↔ 1 step itself and leaving 1 ↔ N to the HPA.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete -f orders-api-hpa.yaml
horizontalpodautoscaler.autoscaling "orders-api" deleted from default namespace
```

## 23. VerticalPodAutoscaler

The HPA changes **how many** pods; the **VerticalPodAutoscaler** (VPA) changes **how big** they are. It is not part of Kubernetes itself but a SIG Autoscaling add-on with three components:

- the **recommender** watches usage (from metrics-server, optionally with history from Prometheus) and computes recommended requests per container: a `target`, a `lowerBound` and an `upperBound`, from decaying histograms of CPU and memory use (by default roughly the 90th percentile plus a 15% margin);
- the **updater** compares running pods with the recommendation and, depending on the mode, resizes them in place or evicts them;
- the **admission controller** (a mutating webhook) sets the recommended requests on new pods as they are created.

| `updateMode` | What VPA does |
|---|---|
| `Off` | only computes recommendations; you read them and update manifests yourself. The safe starting point |
| `Initial` | sets requests when a pod is created, never touches running pods |
| `Recreate` | `Initial` + evicts running pods whose requests are far from the recommendation (the default in VPA 1.8) |
| `InPlaceOrRecreate` | tries an in-place resize (section 24) first, evicts if that is impossible |
| `InPlace` | only in-place resizes, never evicts; retries later if a resize is not possible |
| `Auto` | deprecated alias of `Recreate` |

### Installing VPA 1.8.1

The official Helm chart (`vertical-pod-autoscaler` 0.18.0, app version 1.8.1) installs the three components, the CRDs and the webhook with a self-generated certificate. One replica each is enough here:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ helm install vpa vertical-pod-autoscaler --repo https://kubernetes.github.io/autoscaler --version 0.18.0 --namespace vpa-system --create-namespace --set admissionController.replicas=1 --set recommender.replicas=1 --set updater.replicas=1 --wait --timeout 5m >/dev/null && echo installed
installed
$ kubectl get deployments -n vpa-system
NAME                                               READY   UP-TO-DATE   AVAILABLE   AGE
vpa-vertical-pod-autoscaler-admission-controller   1/1     1            1           <any>
vpa-vertical-pod-autoscaler-recommender            1/1     1            1           <any>
vpa-vertical-pod-autoscaler-updater                1/1     1            1           <any>
```

(`helm install --repo URL` installs straight from a chart repository without `helm repo add`; both work. The chart's README warns that it is still "under development"; the VPA components themselves are mature.)

### Recommendations only

The `shipping` worker of the orders system is a CPU-bound loop whose requests are far too small. We ask VPA for advice only, and set bounds so that its advice stays reasonable:

```yaml
# file: shipping-vpa.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
spec:
  replicas: 2
  selector:
    matchLabels: {app: shipping}
  template:
    metadata:
      labels: {app: shipping}
    spec:
      terminationGracePeriodSeconds: 0
      containers:
      - name: worker
        image: busybox:1.38
        command: ["sh", "-c", "while :; do :; done"]   # busy: about one full core each
        resources:
          requests: {cpu: 20m, memory: 16Mi}           # far too small
          limits: {memory: 256Mi}                      # no CPU limit
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: shipping
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: shipping
  updatePolicy:
    updateMode: "Off"
  resourcePolicy:
    containerPolicies:
    - containerName: worker
      controlledValues: RequestsOnly   # change requests, leave limits alone
      minAllowed: {cpu: 10m, memory: 16Mi}
      maxAllowed: {cpu: 500m, memory: 128Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f shipping-vpa.yaml
deployment.apps/shipping created
verticalpodautoscaler.autoscaling.k8s.io/shipping created
$ kubectl wait --for=condition=RecommendationProvided vpa/shipping --timeout=300s
verticalpodautoscaler.autoscaling.k8s.io/shipping condition met
$ kubectl get vpa shipping
NAME       MODE   CPU    MEM     PROVIDED   AGE
shipping   Off    500m   128Mi   True       <any>
$ kubectl get vpa shipping -o jsonpath='{range .status.recommendation.containerRecommendations[*]}target={.target} uncapped={.uncappedTarget}{"\n"}{end}'
target={"cpu":"500m","memory":"128Mi"} uncapped={"cpu":"<any>","memory":"250Mi"}
```

Read the two lines together:

- `uncappedTarget` is what the recommender really thinks: about a full core of CPU (each worker burns one), and **250Mi** of memory, which is not measured but VPA's **minimum memory recommendation** (a recommender flag, `--pod-recommendation-min-memory-mb=250`). For tiny containers, VPA's memory advice is therefore often too high.
- `target` is the uncapped value clamped to our `minAllowed` / `maxAllowed`. Always set `maxAllowed`: an uncapped VPA on a leaking pod recommends ever more memory.

The first recommendation arrives after about a minute, but it is based on very little data. VPA's confidence grows over days; the `lowerBound`/`upperBound` range is wide at first and narrows with history. In `Off` mode, a good routine is to let VPA watch a workload for a week and then copy `target` into the manifest.

### Applying recommendations in place

Switch the mode to `InPlaceOrRecreate`. The updater runs every minute and only acts on workloads with at least 2 replicas (so that evicting one never takes the whole workload down):

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl get pods -l app=shipping -o jsonpath='{range .items[*]}{.metadata.name} {.metadata.uid}{"\n"}{end}' | sort > pods-before.txt
$ kubectl patch vpa shipping --type=merge -p '{"spec":{"updatePolicy":{"updateMode":"InPlaceOrRecreate"}}}'
verticalpodautoscaler.autoscaling.k8s.io/shipping patched
$ until [ "$(kubectl get pods -l app=shipping -o jsonpath='{.items[*].status.containerStatuses[0].resources.requests.cpu}')" = "500m 500m" ]; do sleep 5; done; echo both resized
both resized
$ kubectl get pods -l app=shipping -o jsonpath='{range .items[*]}{.metadata.name} {.metadata.uid}{"\n"}{end}' | sort | diff - pods-before.txt && echo same pods as before
same pods as before
$ kubectl get pods -l app=shipping -o jsonpath='{range .items[*]}requests={.spec.containers[0].resources.requests} restarts={.status.containerStatuses[0].restartCount} qos={.status.qosClass} vpaInPlaceUpdated={.metadata.annotations.vpaInPlaceUpdated}{"\n"}{end}'
requests={"cpu":"500m","memory":"128Mi"} restarts=0 qos=Burstable vpaInPlaceUpdated=true
requests={"cpu":"500m","memory":"128Mi"} restarts=0 qos=Burstable vpaInPlaceUpdated=true
```

Same pods (same UIDs), no restarts, new requests, and an annotation recording that VPA resized them.

**A trap found while testing this example.** The first version had `limits: {cpu: 250m, memory: 64Mi}`. VPA capped its recommendation at the limits (with `RequestsOnly` a request may not exceed its limit), which made requests equal limits, which would have turned the pods from **Burstable** into **Guaranteed**. A resize may never change the QoS class, so the updater's log said:

```
"In-place resize failed, falling back to eviction" error="Pod \"shipping-...\" is invalid: spec: Invalid value: \"Burstable\": Pod QOS Class may not change as a result of resizing"
```

and VPA evicted the pods instead. `InPlaceOrRecreate` means exactly that: "or recreate". If you need a guarantee of no restarts, use `InPlace`.

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete -f shipping-vpa.yaml --now
deployment.apps "shipping" deleted from default namespace
verticalpodautoscaler.autoscaling.k8s.io "shipping" deleted from default namespace
```

### VPA with HPA, and other limits

- Do not let VPA and HPA both act on CPU (or both on memory) for the same workload. A working combination: HPA on a custom metric (requests per second) or on CPU, VPA in `Off` mode or controlling only memory (`controlledResources: [memory]`).
- VPA (in any mode but `Off`) needs a PDB-friendly workload: in `Recreate` mode it evicts through the Eviction API, so PDBs are respected, but a single-replica workload is never updated (unless you lower the updater's `--min-replicas`).
- VPA recommends per **container**; with pod-level resources (section 7) support is still evolving.
- Java and other runtimes that size heaps at startup do not benefit from a CPU or memory change without a restart; give them `resizePolicy: RestartContainer` for memory.
- The Helm release keeps the CRDs on `helm uninstall` (the chart marks them `helm.sh/resource-policy: keep`), so the VPA objects survive a reinstall. Delete the CRDs explicitly if you really want VPA gone.

## 24. In-place pod resize

For years, changing a container's requests or limits meant replacing the pod. **In-place pod resize** (GA since Kubernetes 1.35, the `InPlacePodVerticalScaling` feature) lets you change CPU and memory of a **running** pod through the pod's `resize` subresource; the kubelet updates the cgroups, usually without restarting anything. VPA's `InPlaceOrRecreate` mode (section 23) is built on it. Deployments still work the classic way: editing the pod template creates new pods.

Per container and resource, `resizePolicy` says whether the change needs a restart:

- `NotRequired` (default): apply the new value to the running container;
- `RestartContainer`: restart the container with the new value, for programs that size themselves once at startup (a JVM heap, a worker pool).

```yaml
# file: resize.yaml
apiVersion: v1
kind: Pod
metadata:
  name: resize-demo
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resizePolicy:
    - {resourceName: cpu, restartPolicy: NotRequired}
    - {resourceName: memory, restartPolicy: RestartContainer}
    resources:
      requests: {cpu: 100m, memory: 64Mi}
      limits: {cpu: 200m, memory: 64Mi}
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f resize.yaml
pod/resize-demo created
$ kubectl wait --for=condition=Ready pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/cpu.max
20000 100000
$ kubectl patch pod resize-demo --subresource resize --patch '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"400m"},"limits":{"cpu":"800m"}}}]}}'
pod/resize-demo patched
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].resources.limits.cpu}'=800m pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/cpu.max
80000 100000
$ kubectl get pod resize-demo -o jsonpath='restarts={.status.containerStatuses[0].restartCount}{"\n"}'
restarts=0
```

The CPU quota changed from 20% to 80% of a core while the process kept running. `spec.containers[].resources` is what you **asked** for; `status.containerStatuses[].resources` is what the kubelet has **applied**, so wait on the status. A memory change restarts the container, as its policy asks:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl patch pod resize-demo --subresource resize --patch '{"spec":{"containers":[{"name":"app","resources":{"requests":{"memory":"128Mi"},"limits":{"memory":"128Mi"}}}]}}'
pod/resize-demo patched
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].resources.limits.memory}'=128Mi pod/resize-demo --timeout=60s
pod/resize-demo condition met
$ kubectl get pod resize-demo -o jsonpath='restarts={.status.containerStatuses[0].restartCount}{"\n"}'
restarts=1
$ kubectl exec resize-demo -- cat /sys/fs/cgroup/memory.max
134217728
$ kubectl patch pod resize-demo --subresource resize --patch '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"800m"}}}]}}'
The Pod "resize-demo" is invalid: spec: Invalid value: "Burstable": Pod QOS Class may not change as a result of resizing
$ kubectl patch pod resize-demo --subresource resize --patch '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"100"},"limits":{"cpu":"200"}}}]}}'
Error from server (Forbidden): pods "resize-demo" is forbidden: node didn't have enough allocatable resources: cpu, requested: 100000, allocatable: <any>
$ kubectl delete pod resize-demo --now
pod "resize-demo" deleted from default namespace
```

Two failures to know. The first patch would make requests equal limits for both CPU and memory, which would turn the Burstable pod into a Guaranteed one; the QoS class may never change through a resize, so the API server rejects it. The second asks for 100 CPUs, more than the node's allocatable, and in Kubernetes 1.37 the API server rejects that at once too. A resize that fits the node's allocatable but not its current free capacity is accepted and then waits with the pod condition `PodResizePending`, reason `Deferred`, until other pods leave; the kubelet retries it. While the kubelet applies a resize, the pod has the condition `PodResizeInProgress`. Things to know: memory limits can only be lowered if usage allows it, and with `kubectl` versions before 1.32 you need `kubectl edit --subresource resize` or a raw API call.

## 25. Cluster autoscaling: Cluster Autoscaler and Karpenter

HPA and VPA change pods. When pods no longer fit on the existing nodes, something must add **nodes**; when nodes are mostly empty, something should remove them. Neither tool below can run on kind (they need a cloud API that creates machines), so this section is explanation only, **not run**.

### Cluster Autoscaler

The **Cluster Autoscaler** (CA, `kubernetes/autoscaler` repository, one release per Kubernetes minor version, for example 1.36.x for 1.36) works with **node groups** that you define in the cloud (AWS Auto Scaling groups, Azure VM Scale Sets, GKE node pools), each with a min and max size and one machine type.

- **Scale up**: it watches for pods that are `Pending` because the scheduler found no node (the `Unschedulable` condition). For each node group it simulates "would this pod fit on a new node from this group?" using the real scheduler code, picks a group with an **expander** (`least-waste`, `most-pods`, `priority`, `random`, `price`), and increases the group's size.
- **Scale down**: a node whose pods' requests are below a threshold (50% by default) for 10 minutes is a candidate. CA checks that every pod could move elsewhere and that **PDBs** allow it, then drains and deletes the node.
- It only reacts to **requests** and pending pods, never to real CPU usage. Wrong requests mean wrong node counts.
- Pods block scale-down when they have local storage, are not managed by a controller, have a restrictive PDB, or carry the annotation `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`.

### Karpenter

**Karpenter** (a CNCF project started by AWS; providers for AWS and Azure are maintained, others by the community) skips node groups. You describe what nodes are acceptable in a **NodePool**, and it launches whatever instance best fits the pending pods, directly through the cloud API:

```yaml
# Not run: needs Karpenter installed on AWS (EKS) or Azure (AKS).
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
      - {key: karpenter.sh/capacity-type, operator: In, values: [spot, on-demand]}
      - {key: kubernetes.io/arch, operator: In, values: [amd64, arm64]}
      - {key: karpenter.k8s.aws/instance-category, operator: In, values: [c, m, r]}
      nodeClassRef: {group: karpenter.k8s.aws, kind: EC2NodeClass, name: default}
      expireAfter: 720h                 # replace nodes after 30 days
  limits:
    cpu: "200"                          # never more than 200 vCPUs in this pool
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
    - nodes: "10%"                      # disrupt at most 10% of nodes at a time
```

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Unit of scaling | node groups you predefine | individual nodes, any instance type allowed by the NodePool |
| Decision speed | pending pods → resize a group → cloud creates a VM | pending pods → create the best-fitting VM directly; usually faster |
| Bin packing | limited to the group's machine type | picks instance sizes to fit the pending pods |
| Consolidation | removes underused nodes | removes **or replaces** nodes with cheaper ones, handles spot interruptions, expiry, drift |
| Clouds | almost all (and Cluster API) | AWS, Azure, a few community providers |

Both honour PDBs and the `karpenter.sh/do-not-disrupt` / `safe-to-evict` annotations, both need correct **requests**, and both interact with topology spread: `minDomains` (section 14) is how you tell them a zone is missing a node. Managed offerings wrap them: GKE Autopilot and node auto-provisioning, EKS Auto Mode (Karpenter inside), AKS node auto-provisioning (Karpenter inside). [Guide 10](10-production-operations.md) compares the managed services.

### Fitting the autoscalers together

```
          load ↑
            │
  HPA / KEDA: more replicas ──► pods Pending (no room) ──► Cluster Autoscaler / Karpenter: more nodes
            │
  VPA: right-sized requests  ──► better packing ──► fewer nodes after consolidation
```

The scale-up chain takes time: metrics window (15–60 s) + HPA sync (15 s) + node provisioning (1–3 min) + image pull + readiness. Keep some headroom: a realistic HPA target (60–70% rather than 90%), or **overprovisioning** with low-priority "balloon" pods (section 15) that real pods preempt instantly, while the autoscaler adds a node for the evicted balloons in the background.

## 26. KEDA: event-driven autoscaling

**KEDA** (Kubernetes Event-Driven Autoscaling, a CNCF graduated project) scales workloads on **events**: messages in a queue, rows in a table, a Prometheus query, a cron schedule, Kafka consumer lag, and about 70 other **scalers**. It does not replace the HPA; it drives it:

- the **operator** watches your `ScaledObject`s, creates and owns an HPA for each, and handles **0 ↔ 1** itself (the HPA cannot scale from zero on its own metrics);
- the **metrics API server** serves `external.metrics.k8s.io`, so that HPA can read the queue length and handle **1 ↔ N**;
- the **admission webhooks** validate ScaledObjects (for example, two ScaledObjects for the same Deployment).

Its CRDs: **ScaledObject** (scale a Deployment, StatefulSet or any `scale` subresource), **ScaledJob** (create one Job per batch of events instead), **TriggerAuthentication** / **ClusterTriggerAuthentication** (credentials for scalers, from Secrets, environment, or cloud workload identity).

### Installing KEDA 2.21.1

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ helm install keda keda --repo https://kedacore.github.io/charts --version 2.21.1 --namespace keda --create-namespace --wait --timeout 5m >/dev/null && echo installed
installed
$ kubectl get deployments -n keda
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
keda-admission-webhooks           1/1     1            1           <any>
keda-operator                     1/1     1            1           <any>
keda-operator-metrics-apiserver   1/1     1            1           <any>
$ kubectl get apiservice v1beta1.external.metrics.k8s.io -o custom-columns=NAME:.metadata.name,SERVICE:.spec.service.name,AVAILABLE:.status.conditions[0].status
NAME                              SERVICE                           AVAILABLE
v1beta1.external.metrics.k8s.io   keda-operator-metrics-apiserver   True
```

### A queue-driven shipping worker

In the orders system, the API pushes shipment jobs onto a Redis list and `shipping` workers pop them. With no jobs there should be **no** workers; with a backlog, one worker per 4 waiting jobs, at most 5.

```yaml
# file: shipping-keda.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  selector:
    matchLabels: {app: redis}
  template:
    metadata:
      labels: {app: redis}
    spec:
      containers:
      - name: redis
        image: redis:8.6-alpine
        ports:
        - containerPort: 6379
        readinessProbe:
          exec: {command: ["redis-cli", "ping"]}
---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector: {app: redis}
  ports:
  - port: 6379
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
spec:
  replicas: 0                         # KEDA owns the replica count from now on
  selector:
    matchLabels: {app: shipping}
  template:
    metadata:
      labels: {app: shipping}
    spec:
      terminationGracePeriodSeconds: 0
      containers:
      - name: worker
        image: redis:8.6-alpine         # only for redis-cli
        # Pop one job, "ship" it in 20 seconds, repeat.
        command: ["sh", "-c", "while true; do job=$(redis-cli -h redis BLPOP shipments 0 | tail -1); echo shipping $job; sleep 20; done"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: shipping
spec:
  scaleTargetRef:
    name: shipping                    # a Deployment in the same namespace
  minReplicaCount: 0                  # scale to zero when idle
  maxReplicaCount: 5
  pollingInterval: 5                  # check the queue every 5 s (default 30)
  cooldownPeriod: 30                  # wait 30 s of inactivity before going to 0 (default 300)
  triggers:
  - type: redis
    metadata:
      address: redis.default.svc:6379
      listName: shipments
      listLength: "4"                 # target: 4 waiting jobs per replica
      activationListLength: "0"       # active (scale from 0) when length > 0
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f shipping-keda.yaml
deployment.apps/redis created
service/redis created
deployment.apps/shipping created
scaledobject.keda.sh/shipping created
$ kubectl rollout status deployment/redis --timeout=120s | tail -1
deployment "redis" successfully rolled out
$ kubectl wait --for=condition=Ready scaledobject/shipping --timeout=120s
scaledobject.keda.sh/shipping condition met
$ kubectl wait --for=condition=Active=false scaledobject/shipping --timeout=120s
scaledobject.keda.sh/shipping condition met
$ kubectl get scaledobject shipping -o custom-columns='NAME:.metadata.name,MIN:.spec.minReplicaCount,MAX:.spec.maxReplicaCount,READY:.status.conditions[?(@.type=="Ready")].status,ACTIVE:.status.conditions[?(@.type=="Active")].status'
NAME       MIN   MAX   READY   ACTIVE
shipping   0     5     True    <any>
$ kubectl get hpa keda-hpa-shipping -o custom-columns=NAME:.metadata.name,MIN:.spec.minReplicas,MAX:.spec.maxReplicas,METRIC:.spec.metrics[0].external.metric.name
NAME                MIN   MAX   METRIC
keda-hpa-shipping   1     5     s0-redis-shipments
$ kubectl get deployment shipping
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
shipping   0/0     0            0           <any>
```

KEDA created an HPA named `keda-hpa-shipping` with `minReplicas: 1` and an **External** metric `s0-redis-shipments` (trigger 0, scaler `redis`, list `shipments`). The Deployment is at zero: the queue is empty, so the ScaledObject is not **active** (the `kubectl wait` saw `Active=False`; right after startup KEDA sometimes reports the condition as `Unknown` between polls, which is why the table shows `<any>` there), and KEDA keeps the workload at zero while the HPA sits idle.

Now 20 orders arrive:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl exec deploy/redis -- redis-cli RPUSH shipments $(seq -f 'order-%g' 1 20)
20
$ kubectl wait --for=condition=Active scaledobject/shipping --timeout=60s
scaledobject.keda.sh/shipping condition met
$ kubectl wait --for=jsonpath='{.status.replicas}'=5 deployment/shipping --timeout=180s
deployment.apps/shipping condition met
$ kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1/namespaces/default/s0-redis-shipments?labelSelector=scaledobject.keda.sh%2Fname%3Dshipping" | python3 -c 'import json,sys; i=json.load(sys.stdin)["items"][0]; print(i["metricName"], "value is a number:", i["value"].isdigit())'
s0-redis-shipments value is a number: True
$ kubectl logs deploy/shipping 2>/dev/null | head -1
shipping order-<any>
```

The HPA reads the queue length (through KEDA's metrics server) and computes `ceil(length / 4)`: 20 jobs → 5 replicas. Then the workers drain the list (5 workers × one job per 20 s, about 80 s for 20 jobs), the ScaledObject becomes inactive, and after the 30-second cooldown KEDA scales the Deployment back to **zero**:

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl wait --for=condition=Active=false scaledobject/shipping --timeout=300s
scaledobject.keda.sh/shipping condition met
$ kubectl wait --for=jsonpath='{.spec.replicas}'=0 deployment/shipping --timeout=300s
deployment.apps/shipping condition met
$ kubectl exec deploy/redis -- redis-cli LLEN shipments
0
$ kubectl get events --field-selector involvedObject.kind=ScaledObject,involvedObject.name=shipping -o jsonpath='{range .items[*]}{.reason}{"\n"}{end}' | sort -u
KEDAScaleTargetActivated
KEDAScaleTargetDeactivated
KEDAScalersStarted
ScaledObjectReady
```

Two warnings about this pattern:

- **Scaling down kills workers that may be busy.** The HPA picks pods to remove without knowing which ones hold a job. Make jobs idempotent and acknowledge them only when done (a Redis list with `BLPOP` loses an in-flight job; Redis Streams, RabbitMQ or SQS with acknowledgements do not), handle `SIGTERM` by finishing the current job, and set `terminationGracePeriodSeconds` to cover one job.
- For long jobs prefer a **ScaledJob**: KEDA creates one Kubernetes Job per message (or batch), and nothing is killed by a scale-down.

### More triggers

A ScaledObject may have several triggers (the HPA takes the maximum). The `cron` scaler keeps a minimum number of replicas during a time window, for example office hours; it is often combined with a load-based trigger:

```yaml
# file: orders-api-keda.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: orders-api-hours
spec:
  scaleTargetRef:
    name: orders-api
  minReplicaCount: 1
  maxReplicaCount: 10
  advanced:
    horizontalPodAutoscalerConfig:      # passed through to the generated HPA
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 120
  triggers:
  - type: cron                          # at least 3 replicas on weekdays 08:00-18:00 Rome time
    metadata:
      timezone: Europe/Rome
      start: 0 8 * * 1-5
      end: 0 18 * * 1-5
      desiredReplicas: "3"
  - type: cpu                           # and more if CPU says so
    metricType: Utilization
    metadata:
      value: "60"
---
apiVersion: keda.sh/v1alpha1
kind: ScaledJob
metadata:
  name: invoice-export
spec:
  jobTargetRef:
    template:
      spec:
        restartPolicy: Never
        containers:
        - name: export
          image: busybox:1.38
          command: ["sh", "-c", "echo exporting one invoice batch; sleep 10"]
  pollingInterval: 10
  maxReplicaCount: 3                    # at most 3 Jobs at a time
  successfulJobsHistoryLimit: 2
  triggers:
  - type: redis
    metadata:
      address: redis.default.svc:6379
      listName: invoices
      listLength: "1"                   # one Job per waiting item
```

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl apply -f orders-api-keda.yaml --dry-run=server
scaledobject.keda.sh/orders-api-hours created (server dry run)
scaledjob.keda.sh/invoice-export created (server dry run)
```

The server-side dry run passes KEDA's admission webhook, which checks, among other things, that the target exists and is not already scaled by another ScaledObject or HPA. (The `orders-api` Deployment from section 21 still exists, so the check passes.) We do not apply it for real: the CPU trigger and the cron window would make the demo depend on the time of day.

Other popular scalers: `prometheus` (any PromQL query), `kafka` (consumer lag), `rabbitmq`, `aws-sqs-queue`, `azure-servicebus`, `gcp-pubsub`, `postgresql` and `mysql` (a query that returns a number), `metrics-api` (any HTTP endpoint returning JSON). The separate **KEDA HTTP add-on** scales HTTP services to and from zero by buffering requests in an interceptor proxy.

**KEDA or plain HPA?** Use the HPA alone for CPU/memory scaling of always-on services. Use KEDA when the signal lives outside the pods (queues, streams, databases, schedules), when you need scale to zero, or when you would otherwise run the Prometheus Adapter. Remember that only one component can serve `external.metrics.k8s.io` per cluster (section 22).

```console
$ kubectl config use-context kind-g05
Switched to context "kind-g05".
$ kubectl delete -f shipping-keda.yaml
deployment.apps "redis" deleted from default namespace
service "redis" deleted from default namespace
deployment.apps "shipping" deleted from default namespace
scaledobject.keda.sh "shipping" deleted from default namespace
```

### Deleting the lab cluster

That is the end of the demos. Delete the cluster (the HPA's Deployment, metrics-server, VPA and KEDA go with it):

```console
$ kind delete cluster --name g05
Deleting cluster "g05" ...
Deleted nodes: [<any>]
```

## 27. Legacy you will still see

| Old | Now | Notes |
|---|---|---|
| `autoscaling/v2beta1`, `autoscaling/v2beta2` HPA | `autoscaling/v2` (GA since 1.23) | the beta versions were removed in 1.25 and 1.26 |
| `autoscaling/v1` HPA (`targetCPUUtilizationPercentage`) | `autoscaling/v2` `metrics:` list | v1 still served, CPU only; `kubectl autoscale` used to create v1 objects |
| `policy/v1beta1` PodDisruptionBudget | `policy/v1` (GA since 1.21) | v1beta1 removed in 1.25. In v1beta1 an empty selector matched **no** pods; in v1 it matches **all** pods in the namespace |
| `scheduling.k8s.io/v1beta1` PriorityClass | `scheduling.k8s.io/v1` | |
| `scheduler.alpha.kubernetes.io/critical-pod` annotation, "rescheduler" | PriorityClass `system-cluster-critical` / `system-node-critical` | |
| `kubescheduler.config.k8s.io/v1beta2`, `v1beta3`, scheduler `--policy-config-file` (Policy API) | `kubescheduler.config.k8s.io/v1` profiles | the Policy API was removed in 1.23 |
| `node.kubernetes.io/...` taints added by hand for "dedicated" nodes | your own taint keys (`dedicated=...`, `pool=...`) | system taint keys are owned by the control plane |
| `beta.kubernetes.io/arch`, `beta.kubernetes.io/os`, `failure-domain.beta.kubernetes.io/zone|region` labels | `kubernetes.io/arch`, `kubernetes.io/os`, `topology.kubernetes.io/zone|region` | the beta OS/arch labels are still set on nodes (see section 10); the `failure-domain` ones are gone |
| `resource.k8s.io/v1alpha3`, `v1beta1`, `v1beta2` DRA, and "classic DRA" with `ResourceClass` and control-plane controllers | `resource.k8s.io/v1` structured parameters | classic DRA was removed in 1.32 |
| VPA `updateMode: Auto` | `Recreate` or `InPlaceOrRecreate` | `Auto` is a deprecated alias of `Recreate` |
| VPA installed with `./hack/vpa-up.sh` | the Helm chart | the script still exists for development |
| `kubectl autoscale --cpu-percent=50` | `kubectl autoscale --cpu=50%` | the new flag also accepts absolute values and `--memory` |
| CPU `shares` / cgroup v1 (`cpu.cfs_quota_us`, `memory.limit_in_bytes`, `memory.oom_control`) | cgroup v2 (`cpu.max`, `cpu.weight`, `memory.max`, `memory.events`) | cgroup v1 support is deprecated; recent kubelets refuse to start on a cgroup v1 host unless `failCgroupV1: false` is set |
| Pod resize by deleting and recreating pods | `kubectl patch --subresource resize` | in-place resize is GA since 1.35 |

## 28. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| No requests on containers | Nodes overpacked, random OOM kills and evictions, HPA reports `missing request for cpu` | Always set CPU and memory requests; enforce with a LimitRange default |
| `memory: 512m` instead of `512Mi` | Pod accepted with a warning, behaves as if it requested ~0 bytes | Use binary suffixes (`Mi`, `Gi`); treat API warnings as errors in CI |
| Only a limit set, expecting a small request | Pod needs far more room than expected to schedule | A limit without a request means request = limit; set both |
| Memory limit far above the request | Pod OOMKilled or evicted under node pressure while "under its limit" | Set memory request = limit for important workloads |
| Tight CPU limit on a multi-threaded service | High tail latency, `nr_throttled` rising, low average CPU | Raise or remove the CPU limit; watch `container_cpu_cfs_throttled_periods_total` |
| Runtime unaware of its cgroup limit | OOMKilled at a fixed size, heap or GC settings ignore the container | Use container-aware runtimes, `-XX:MaxRAMPercentage`, `GOMEMLIMIT` |
| Quota on CPU/memory without a LimitRange | `must specify limits.cpu ...` for every pod without resources | Add a LimitRange with defaults in the same namespace |
| Deployment stuck at `3/5` with no Pending pods | Missing pods were never created | Check the Deployment's `ReplicaFailure` condition and ReplicaSet events for `exceeded quota` |
| LimitRange default limit below an explicit request | `must be less than or equal to memory limit` | Set limits explicitly when you set requests in such a namespace |
| Toleration without affinity for dedicated nodes | Tolerating pods land anywhere; dedicated nodes are not used | Combine the taint/toleration with node affinity or a nodeSelector |
| Required anti-affinity on hostname, `replicas` > nodes | Extra replicas `Pending` forever | Use topology spread constraints or preferred anti-affinity |
| Required anti-affinity without `matchLabelKeys: [pod-template-hash]` | Rolling update stuck with one `Pending` surge pod | Add `matchLabelKeys`; recreate the Deployment if it is already stuck (anti-affinity is symmetric) |
| Topology spread with default `nodeTaintsPolicy: Ignore` during a drain | Replacement pods `Pending` because the cordoned node still counts as an empty domain | `nodeTaintsPolicy: Honor`, or `ScheduleAnyway` |
| Two hard spread constraints that cannot both hold | Some replicas `Pending` with `didn't match pod topology spread constraints` | Make the less important one `ScheduleAnyway` |
| PDB `minAvailable` = replicas, or `maxUnavailable: 0` | `kubectl drain` and node upgrades never finish | Allow at least one disruption; `unhealthyPodEvictionPolicy: AlwaysAllow` |
| Everyone can use the high PriorityClass | Teams preempt each other's pods | Restrict classes with ResourceQuotas scoped by `PriorityClass` |
| Victims with long grace periods | Preempting pod waits minutes for room | Keep `terminationGracePeriodSeconds` short for low-priority work |
| `spec.nodeName` set in manifests | Taints ignored, `OutOfcpu`/`OutOfmemory` pods, no rescheduling | Use a nodeSelector on `kubernetes.io/hostname` instead |
| Pod uses a `schedulerName` nobody serves | Pod `Pending` with no events at all | Check the name; check the second scheduler's logs and RBAC |
| RuntimeClass handler not installed on a node | `FailedCreatePodSandBox ... no runtime for "runsc" is configured` | Give the RuntimeClass a `scheduling.nodeSelector` for nodes that have the handler |
| HPA without metrics-server, or without requests | `ScalingActive=False`, `TARGETS <unknown>` | Install metrics-server; set requests |
| `replicas:` kept in a Deployment managed by an HPA | Replica count jumps back on every `kubectl apply` | Remove `replicas` from the manifest |
| HPA and VPA both on CPU | Oscillation: VPA raises requests, HPA scales in, ... | VPA in `Off` mode or memory-only; HPA on CPU or custom metrics |
| Default 5-minute scale-down window "doesn't work" | Pods stay after load drops | It is working; tune `behavior.scaleDown.stabilizationWindowSeconds` |
| Waiting on `desiredReplicas` in scripts | Script continues before pods exist | Wait on `currentReplicas` or on the Deployment |
| VPA `InPlaceOrRecreate` with limits close to requests | Pods evicted anyway: `Pod QOS Class may not change as a result of resizing` | `controlledValues: RequestsAndLimits`, a wider gap, or `InPlace` mode |
| VPA memory advice on tiny containers | Recommends 250Mi for a 20Mi process | Minimum memory recommendation; set `maxAllowed` |
| KEDA scale-down kills busy workers | Lost or duplicated jobs | Ack jobs after completion, handle `SIGTERM`, or use ScaledJob |
| Two adapters for `external.metrics.k8s.io` | One of them silently stops working | One external metrics provider per cluster (usually KEDA) |

## 29. Cheat sheet

```sh
# ---------- Requests, limits, QoS ----------
resources: {requests: {cpu: 250m, memory: 128Mi}, limits: {cpu: 500m, memory: 128Mi}}
kubectl get pod P -o jsonpath='{.status.qosClass}'
kubectl exec P -- cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/memory.max /sys/fs/cgroup/cpu.stat
kubectl get pod P -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'   # OOMKilled?
kubectl describe node N | sed -n '/Allocated resources/,/Events/p'
kubectl top nodes; kubectl top pods --containers --sort-by=memory

# ---------- Namespace guardrails ----------
kubectl create quota q --hard=requests.cpu=4,requests.memory=8Gi,pods=20 -n NS
kubectl describe quota -n NS; kubectl describe limitrange -n NS

# ---------- Placement ----------
kubectl label node N disktype=ssd            # remove: disktype-
kubectl get nodes -L topology.kubernetes.io/zone,disktype
kubectl taint node N dedicated=batch:NoSchedule   # remove: dedicated=batch:NoSchedule-
kubectl cordon N; kubectl uncordon N
kubectl drain N --ignore-daemonsets --delete-emptydir-data --timeout=5m
kubectl get pods -l app=X -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c
kubectl get pod P -o jsonpath='{.status.conditions[?(@.type=="PodScheduled")].message}'

# ---------- Pod spec fragments ----------
nodeSelector: {disktype: ssd}
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms: [{matchExpressions: [{key: disktype, operator: In, values: [ssd]}]}]
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm: {topologyKey: kubernetes.io/hostname, labelSelector: {matchLabels: {app: X}}}
tolerations: [{key: dedicated, operator: Equal, value: batch, effect: NoSchedule}]
topologySpreadConstraints:
- {maxSkew: 1, topologyKey: topology.kubernetes.io/zone, whenUnsatisfiable: DoNotSchedule,
   labelSelector: {matchLabels: {app: X}}, matchLabelKeys: [pod-template-hash], nodeTaintsPolicy: Honor}
priorityClassName: high
schedulingGates: [{name: example.com/wait}]     # remove with a JSON patch to release

# ---------- Disruption ----------
kubectl create pdb X --selector=app=X --max-unavailable=1
kubectl get pdb    # ALLOWED DISRUPTIONS

# ---------- Autoscaling ----------
kubectl autoscale deployment X --cpu=60% --min=2 --max=10
kubectl get hpa X; kubectl describe hpa X     # conditions + SuccessfulRescale events
kubectl patch pod P --subresource resize -p '{"spec":{"containers":[{"name":"c","resources":{"requests":{"cpu":"500m"}}}]}}'
kubectl get vpa X -o jsonpath='{.status.recommendation.containerRecommendations[*].target}'
kubectl get scaledobject,scaledjob; kubectl get hpa keda-hpa-X
```

## 30. Official references

- Resource management for pods and containers: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Pod QoS classes: https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/
- Node-pressure eviction: https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/
- Pod-level resources: https://kubernetes.io/docs/tasks/configure-pod-container/assign-pod-level-resources/
- LimitRange: https://kubernetes.io/docs/concepts/policy/limit-range/ ; ResourceQuota: https://kubernetes.io/docs/concepts/policy/resource-quotas/
- Assigning pods to nodes (nodeSelector, affinity, nodeName): https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/
- Taints and tolerations: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- Topology spread constraints: https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
- Pod priority and preemption: https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/
- Disruptions and PDBs: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/ ; configuring a PDB: https://kubernetes.io/docs/tasks/run-application/configure-pdb/ ; safely draining a node: https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/
- API-initiated eviction: https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/
- RuntimeClass: https://kubernetes.io/docs/concepts/containers/runtime-class/ ; pod overhead: https://kubernetes.io/docs/concepts/scheduling-eviction/pod-overhead/
- Scheduling framework: https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/ ; scheduler configuration: https://kubernetes.io/docs/reference/scheduling/config/ ; multiple schedulers: https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/
- Pod scheduling readiness (scheduling gates): https://kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/
- Dynamic Resource Allocation: https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/
- Extended resources for a node: https://kubernetes.io/docs/tasks/administer-cluster/extended-resource-node/
- Resource metrics pipeline: https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/ ; metrics-server: https://github.com/kubernetes-sigs/metrics-server
- Horizontal Pod Autoscaling: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/ ; walkthrough: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/
- Resize CPU and memory in place: https://kubernetes.io/docs/tasks/configure-pod-container/resize-container-resources/
- Vertical Pod Autoscaler: https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler  ; workload autoscaling overview: https://kubernetes.io/docs/concepts/workloads/autoscaling/
- Cluster Autoscaler: https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler ; node autoscaling overview: https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/
- Karpenter: https://karpenter.sh/docs/
- KEDA: https://keda.sh/docs/ ; Redis lists scaler: https://keda.sh/docs/latest/scalers/redis-lists/ ; cron scaler: https://keda.sh/docs/latest/scalers/cron/
- Kubernetes 1.37 release notes and feature gates: https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/
