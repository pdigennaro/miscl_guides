# Concepts and your first cluster

Kubernetes is a system that runs containers on a group of machines and keeps them running the way you described. You tell it *what* you want ("three copies of this web server, reachable on port 80"), and a set of cooperating programs works continuously to make the cluster look like that description. This guide explains what Kubernetes is and is not, where it came from, every part of its architecture (and then opens a real cluster to look at each part), the declarative model and reconciliation, API objects and the YAML you write them in, `kubectl` in depth, namespaces, labels, selectors, annotations, owner references, garbage collection and finalizers, the local cluster tools, and the difference between managed and self-hosted clusters. It ends by deploying a small application from start to finish.

Running applications in detail (Pods, Deployments, StatefulSets, Jobs) is in [Workloads](02-workloads.md); Services, DNS and Ingress in [Networking](03-networking.md); ConfigMaps, Secrets and volumes in [Configuration and storage](04-configuration-and-storage.md); requests, limits and autoscaling in [Scheduling, resources and autoscaling](05-scheduling-resources-autoscaling.md); RBAC and authentication in [Security](06-security.md); debugging in [Observability and troubleshooting](08-observability-and-troubleshooting.md); custom resources and operators in [Extending Kubernetes](09-extending-kubernetes.md); kubeadm, upgrades and etcd backups in [Production operations](10-production-operations.md).

> **Every example was run.** Each manifest or file starts with a `# file:` comment. The `console` blocks show the real commands and their real output, produced on Linux with Docker 29.9, kind 0.33 (node image `kindest/node:v1.37.0`) and `kubectl` 1.37.3, against a three-node kind cluster called `g01`. Kubernetes output is full of things that change on every run: ages (`AGE 12s`), random name suffixes (`web-7d9f8c-x2kq`), IP addresses, timestamps and IDs. In the outputs, `<any>` marks such a spot, and a line `...` stands for lines that were left out. Every block starts with `kubectl config use-context kind-g01`: harmless if you have only one cluster, and it makes sure you talk to the right one if you have several.

Versions (December 2026): Kubernetes 1.37.0 (released 26 August 2026), `kubectl` 1.37.3, kind 0.33.0, containerd 2.3.4 inside the kind nodes, etcd 3.7.0. Images: `nginx:1.30-alpine`, `nginx:1.29-alpine`, `busybox:1.37.0`, `hashicorp/http-echo:1.0.0`, `traefik/whoami:v1.11.0`.

## Table of Contents

1. [What Kubernetes is and is not](#1-what-kubernetes-is-and-is-not)
2. [A short history](#2-a-short-history)
3. [The architecture at a glance](#3-the-architecture-at-a-glance)
4. [Your first cluster with kind](#4-your-first-cluster-with-kind)
5. [The control plane, inspected](#5-the-control-plane-inspected)
6. [The nodes, inspected: kubelet, CRI, kube-proxy, CNI, CSI](#6-the-nodes-inspected-kubelet-cri-kube-proxy-cni-csi)
7. [The declarative model and reconciliation](#7-the-declarative-model-and-reconciliation)
8. [API objects: apiVersion, kind, metadata, spec, status](#8-api-objects-apiversion-kind-metadata-spec-status)
9. [YAML for Kubernetes](#9-yaml-for-kubernetes)
10. [kubeconfig and contexts](#10-kubeconfig-and-contexts)
11. [kubectl: reading the cluster](#11-kubectl-reading-the-cluster)
12. [kubectl: output formats](#12-kubectl-output-formats)
13. [kubectl: changing the cluster](#13-kubectl-changing-the-cluster)
14. [Server-side apply and field managers](#14-server-side-apply-and-field-managers)
15. [Dry runs and diffs](#15-dry-runs-and-diffs)
16. [Discovering the API: api-resources, api-versions, explain](#16-discovering-the-api-api-resources-api-versions-explain)
17. [The raw API: get --raw, kubectl proxy and curl](#17-the-raw-api-get---raw-kubectl-proxy-and-curl)
18. [kubectl plugins and krew](#18-kubectl-plugins-and-krew)
19. [Namespaces](#19-namespaces)
20. [Labels and selectors](#20-labels-and-selectors)
21. [Annotations](#21-annotations)
22. [Field selectors](#22-field-selectors)
23. [Owner references and garbage collection](#23-owner-references-and-garbage-collection)
24. [Finalizers](#24-finalizers)
25. [Local clusters compared](#25-local-clusters-compared)
26. [Managed versus self-hosted clusters](#26-managed-versus-self-hosted-clusters)
27. [A first application, end to end](#27-a-first-application-end-to-end)
28. [Legacy you will still see](#28-legacy-you-will-still-see)
29. [Common pitfalls](#29-common-pitfalls)
30. [Cheat sheet](#30-cheat-sheet)
31. [Official references](#31-official-references)

---

## 1. What Kubernetes is and is not

Kubernetes (from the Greek word for *helmsman*; often written **K8s**, "K, eight letters, s") is an open-source **container orchestrator**. It takes a group of machines, called **nodes**, and turns them into one pool of compute. You give it a description of the applications you want to run, and it decides on which node each container runs, starts it, restarts it when it crashes, replaces it when its node dies, connects it to the network, gives it storage, and rolls out new versions without downtime.

The core ideas, in one list:

- **Declarative configuration.** You describe the *desired state* ("3 replicas of image `orders-api:1.4`") as data, not as a sequence of commands. Kubernetes compares the desired state with the *actual state* and acts on the difference. This loop is called **reconciliation**, and it never stops.
- **An API at the centre.** Everything is an **object** stored behind one HTTP API: Pods, Deployments, Services, Nodes, even the permissions of users. Every tool (`kubectl`, dashboards, CI pipelines, controllers inside the cluster) reads and writes the same objects through the same API.
- **Controllers.** Small programs (most of them inside the `kube-controller-manager`) each watch one kind of object and do the work to make reality match it. A Deployment controller creates ReplicaSets; a ReplicaSet controller creates Pods; the scheduler picks nodes; the kubelet on each node starts containers.
- **Pluggable everything.** The container runtime (CRI), the network (CNI), the storage (CSI), the cloud integration, authentication, admission policies and even the API itself (custom resources) are extension points, so the same Kubernetes runs on a laptop, a Raspberry Pi cluster and every large cloud.

What Kubernetes gives you out of the box:

| Capability | Kubernetes feature | Guide |
|---|---|---|
| Run N copies, replace failed ones | Deployment, ReplicaSet | [02](02-workloads.md) |
| Rolling updates and rollbacks | Deployment rollouts | [02](02-workloads.md) |
| Stateful apps with stable names and disks | StatefulSet, PersistentVolumeClaim | [02](02-workloads.md), [04](04-configuration-and-storage.md) |
| Batch and scheduled work | Job, CronJob | [02](02-workloads.md) |
| Service discovery and load balancing | Service, DNS, EndpointSlice | [03](03-networking.md) |
| HTTP routing from outside | Ingress, Gateway API | [03](03-networking.md) |
| Configuration and secrets | ConfigMap, Secret | [04](04-configuration-and-storage.md) |
| Bin packing, placement rules, autoscaling | requests/limits, affinity, HPA | [05](05-scheduling-resources-autoscaling.md) |
| Multi-user access control | RBAC, ServiceAccounts, admission | [06](06-security.md) |
| Self-healing | probes, restart policies, controllers | [02](02-workloads.md) |

And what Kubernetes **is not**:

- **Not a PaaS** (Platform as a Service) like Heroku or Cloud Foundry. It does not build your code, does not deploy from a Git push, and does not include a database, a message broker or a logging pipeline. Those are things you (or a platform team, or a vendor) add on top. Kubernetes is often described as *a platform for building platforms*.
- **Not a container runtime.** It does not run containers itself. It tells a runtime (containerd or CRI-O) on each node what to run, through an interface called CRI. Docker Engine is no longer used as the runtime inside clusters (see [section 28](#28-legacy-you-will-still-see)), but images built with Docker run unchanged, because they are standard OCI images.
- **Not a VM manager.** It schedules containers (processes with isolation), not virtual machines. Projects such as KubeVirt add VMs on top, through the extension mechanisms.
- **Not magic for state.** It can keep a database process running and attach the same disk to it, but it does not make a database highly available, backed up or consistent. That logic lives in the database itself or in an *operator* ([guide 09](09-extending-kubernetes.md)).
- **Not always the right tool.** For one or two services on one machine, Docker Compose or a plain systemd unit is simpler. Kubernetes pays off when you have many services, several machines, several teams, or need rolling updates, self-healing and a uniform API.

A useful mental model: **Kubernetes is a database of desired state (etcd behind the API server) plus a swarm of control loops that keep the world in sync with that database.** Almost everything in this series is a consequence of that sentence.

## 2. A short history

- **2003–2013, Borg and Omega.** Google ran its services on an internal cluster manager called **Borg**, and later experimented with **Omega**. Ideas that came from there: packing many workloads onto shared machines, labels instead of fixed hierarchies, one IP address per group of containers, and controllers that reconcile state.
- **2013, Docker.** Docker made Linux containers easy to build and ship as images. It did not answer "how do I run thousands of them on hundreds of machines?".
- **June 2014, Kubernetes announced.** Google open-sourced Kubernetes, created by Joe Beda, Brendan Burns and Craig McLuckie, and soon joined by Red Hat, Microsoft, IBM and others.
- **July 2015, version 1.0**, and Google donates it to the new **Cloud Native Computing Foundation** (CNCF, part of the Linux Foundation). In March 2018 Kubernetes becomes the first CNCF project to *graduate*.
- **2016–2017, the plug-in interfaces.** The **Container Runtime Interface** (CRI, 1.5) separates Kubernetes from Docker; the **Container Network Interface** (CNI) and later the **Container Storage Interface** (CSI, GA in 1.13) do the same for networking and storage. Docker Swarm and Mesos/Marathon lose the "orchestrator wars".
- **2017, extensibility.** ThirdPartyResources are replaced by **CustomResourceDefinitions** (1.7), which lets anyone add new object types. **RBAC** becomes stable (1.8). Every major cloud launches a managed service (GKE was first, in 2015; AKS and EKS follow in 2017–2018).
- **2020–2022, simplifications.** `dockershim`, the built-in Docker adapter, is deprecated (1.20) and removed (1.24); clusters use containerd or CRI-O. **PodSecurityPolicy** is removed (1.25) and replaced by Pod Security Admission. Since 2021 there are **three minor releases per year**, each supported for about 14 months.
- **2023–2026, maturity.** The **Gateway API** reaches GA (October 2023) as the successor to Ingress. **Native sidecar containers** become stable in 1.33 (April 2025). **In-place Pod resize** becomes stable in 1.35. **Dynamic Resource Allocation** for GPUs and other devices becomes stable. **Kubernetes 1.37**, the baseline of this series, was released on 26 August 2026.

Version numbers follow `MAJOR.MINOR.PATCH`. The major version has been 1 since 2015; minors add features; patches fix bugs. Features move through **alpha** (off by default, may change or disappear), **beta** (usually on by default since 1.24 only for features without new beta APIs, well tested) and **stable/GA** (General Availability: on, cannot be turned off, will not be removed in v1). [Section 5](#5-the-control-plane-inspected) shows how to ask a running cluster which features it has enabled.

## 3. The architecture at a glance

A Kubernetes cluster has two kinds of machines: the **control plane**, which stores state and makes decisions, and the **worker nodes**, which run your containers. In small clusters (including kind and minikube) one machine can be both.

```text
                         ┌──────────────────── control plane ─────────────────────┐
  kubectl, CI,           │                                                         │
  dashboards ──HTTPS──▶  │  kube-apiserver  ◀──────▶  etcd (key-value store)       │
                         │     ▲    ▲    ▲                                          │
                         │     │    │    └── kube-scheduler  (assigns Pods to nodes)│
                         │     │    └─────── kube-controller-manager (controllers) │
                         │     └──────────── cloud-controller-manager (optional)   │
                         └─────┼───────────────────────────────────────────────────┘
                               │ watch / update (HTTPS)
           ┌───────────────────┼──────────────────────┐
           ▼                   ▼                      ▼
   ┌─ worker node ───┐  ┌─ worker node ───┐   ┌─ worker node ───┐
   │ kubelet         │  │ kubelet         │   │ kubelet         │
   │   │ CRI (gRPC)  │  │   │             │   │   │             │
   │ containerd      │  │ containerd      │   │ containerd      │
   │   └ Pods        │  │   └ Pods        │   │   └ Pods        │
   │ kube-proxy      │  │ kube-proxy      │   │ kube-proxy      │
   │ CNI plugin      │  │ CNI plugin      │   │ CNI plugin      │
   │ CSI node plugin │  │ CSI node plugin │   │ CSI node plugin │
   └─────────────────┘  └─────────────────┘   └─────────────────┘
```

The rules that make this design work:

1. **Only the API server talks to etcd.** Every other component, including the scheduler and the controllers, is a *client* of the API server. They never talk to each other directly.
2. **Components watch, they are not called.** The scheduler does not receive "please schedule this Pod" calls. It **watches** the API for Pods with no node assigned, picks a node, and writes the decision back. The kubelet watches for Pods assigned to its node. This is why components can restart at any time: after a restart they list the current state and continue.
3. **Everything is level-triggered.** A controller acts on "what is the state now?", not on "what event did I just get?". A missed event does no harm, because the next look at the state shows the same difference.

What each component does:

| Component | Runs on | Job |
|---|---|---|
| **kube-apiserver** | control plane | The front door. Serves the REST API over HTTPS, authenticates and authorizes every request, runs admission (defaulting, validation, policies), stores objects in etcd, and streams changes to watchers. Stateless: you can run several behind a load balancer. |
| **etcd** | control plane (or separate machines) | A distributed, strongly consistent key-value store using the Raft consensus algorithm. Holds every object. Losing etcd without a backup means losing the cluster ([guide 10](10-production-operations.md)). |
| **kube-scheduler** | control plane | Picks a node for every new Pod: *filters* nodes that cannot run it (not enough CPU, taints, affinity), *scores* the rest, and writes `spec.nodeName` (a *binding*). Details in [guide 05](05-scheduling-resources-autoscaling.md). |
| **kube-controller-manager** | control plane | One process with dozens of built-in controllers: Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, CronJob, Node lifecycle, EndpointSlice, ServiceAccount, namespace deletion, garbage collector, and more. |
| **cloud-controller-manager** | control plane (cloud only) | The cloud-specific controllers: creates cloud load balancers for `type: LoadBalancer` Services, sets node addresses and zones, removes nodes whose VM was deleted, configures routes. Absent on kind. |
| **kubelet** | every node | The node agent. Registers the node, watches Pods assigned to it, asks the runtime (through CRI) to create them, runs probes, mounts volumes, reports status, and keeps a heartbeat Lease. |
| **container runtime** | every node | containerd or CRI-O. Pulls images, creates the Pod *sandbox* and the containers, using a low-level OCI runtime (runc or crun) that sets up Linux namespaces and cgroups. |
| **kube-proxy** | every node (optional) | Implements Services: programs iptables or nftables rules so that traffic to a Service's virtual IP goes to one of its Pods. Some CNI plugins (Cilium) replace it. |
| **CNI plugin** | every node | Gives every Pod an IP address and connects Pods across nodes. kind uses its own simple plugin, *kindnet*; production clusters use Calico, Cilium, Flannel or the cloud's plugin. |
| **CSI drivers** | controller + every node | Provision, attach and mount storage volumes (cloud disks, NFS, Ceph). |
| **Add-ons** | as Pods | CoreDNS (cluster DNS), metrics-server, an Ingress or Gateway controller, dashboards. They are ordinary workloads that happen to serve the cluster. |

The path of one command, `kubectl apply -f deployment.yaml`, through this architecture:

1. `kubectl` reads your kubeconfig, sends an HTTPS request to the API server.
2. The API server authenticates you (client certificate, token, OIDC), authorizes the verb with RBAC, runs **mutating admission** (adds defaults), validates the object, runs **validating admission** (policies), and writes it to etcd.
3. The Deployment controller (watching Deployments) creates a ReplicaSet. The ReplicaSet controller creates three Pod objects with no node.
4. The scheduler sees three unscheduled Pods and binds each one to a node.
5. The kubelet on each chosen node sees a new Pod for itself, asks containerd to pull the image and start the containers, after CNI gave the Pod an IP.
6. The kubelet writes Pod status (`Running`, IP, readiness) back to the API server. The EndpointSlice controller adds ready Pods to the Service; kube-proxy on every node updates its rules.

Nothing in this chain is a direct call between components. Each step is a controller noticing a change in the API and writing another change.

## 4. Your first cluster with kind

**kind** ("Kubernetes IN Docker") runs each Kubernetes *node* as a Docker container. Inside each node container are systemd, containerd and the kubelet, exactly as on a real machine, and the control plane is set up with **kubeadm**, the official installer. That makes kind both fast (a cluster in well under a minute) and realistic. It is what the Kubernetes project itself uses to test Kubernetes. [Section 25](#25-local-clusters-compared) compares it with minikube, k3d and Docker Desktop.

kind is configured with a small YAML file. This one asks for one control-plane node and two workers, so that scheduling, node failure and DaemonSets have something to show:

```yaml
# file: kind-g01.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g01
nodes:
- role: control-plane
- role: worker
  labels:
    tier: frontend          # node labels, used later for selectors
- role: worker
  labels:
    tier: backend
```

Create it. kind pulls the node image the first time (about 400 MB), creates three containers, runs `kubeadm init` on the control plane and `kubeadm join` on the workers, installs its CNI plugin and a storage class, and writes a **kubeconfig** entry so that `kubectl` can reach the cluster:

```console
$ kind create cluster --config kind-g01.yaml --wait 120s
Creating cluster "g01" ...
 • Ensuring node image (kindest/node:v1.37.0) 🖼️  ...
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 • Preparing nodes 📦 📦 📦   ...
 ✓ Preparing nodes 📦 📦 📦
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
 • Waiting ≤ <any> for control-plane = Ready ⏳  ...
 ✓ Waiting ≤ <any> for control-plane = Ready ⏳
 • Ready after <any> 💚
Set kubectl context to "kind-g01"
You can now use your cluster with:

kubectl cluster-info --context kind-g01

<any>
```

`--wait 120s` waits until the control plane is ready. Without it, `kind create` returns as soon as the containers are up, and the nodes are `NotReady` for a few more seconds while the network plugin starts.

The nodes are just Docker containers:

```console
$ docker ps --filter label=io.x-k8s.kind.cluster=g01 --format '{{.Names}}\t{{.Image}}' | sort
g01-control-plane	kindest/node:v1.37.0
g01-worker	kindest/node:v1.37.0
g01-worker2	kindest/node:v1.37.0
```

And from Kubernetes' point of view they are nodes:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:<any>
CoreDNS is running at https://127.0.0.1:<any>/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
$ kubectl wait --for=condition=Ready nodes --all --timeout=120s
node/g01-control-plane condition met
node/g01-worker condition met
node/g01-worker2 condition met
$ kubectl get nodes
NAME                STATUS   ROLES           AGE<any>VERSION
g01-control-plane   Ready    control-plane   <any>   v1.37.0
g01-worker          Ready    <none>          <any>   v1.37.0
g01-worker2         Ready    <none>          <any>   v1.37.0
$ kubectl version
Client Version: v1.37.3
Kustomize Version: v5.8.1
Server Version: v1.37.0
```

`kubectl version` shows two versions: the client (`kubectl` itself) and the server (the API server). `kubectl` supports a server one minor version older or newer than itself (the *version skew policy*), so keep them close.

`-o wide` adds useful columns: the node's IP on the Docker network, the OS of the node image, the kernel (shared with your machine, because containers share the host kernel) and the container runtime:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get nodes -o wide
NAME                STATUS   ROLES           AGE<any>VERSION   INTERNAL-IP<any>EXTERNAL-IP   OS-IMAGE                       KERNEL-VERSION<any>CONTAINER-RUNTIME
g01-control-plane   Ready    control-plane   <any>   v1.37.0   <any>   <none>        Debian GNU/Linux 13 (trixie)   <any>   containerd://2.3.4
g01-worker          Ready    <none>          <any>   v1.37.0   <any>   <none>        Debian GNU/Linux 13 (trixie)   <any>   containerd://2.3.4
g01-worker2         Ready    <none>          <any>   v1.37.0   <any>   <none>        Debian GNU/Linux 13 (trixie)   <any>   containerd://2.3.4
```

### Loading images into kind

Each kind node has its own containerd with its own image store; it does **not** see the images in your local Docker. When a Pod needs an image, the node pulls it from the registry. Two consequences:

- An image you built locally with `docker build` is invisible to the cluster until you copy it in with `kind load docker-image`. [Guide 02](02-workloads.md) does this for the orders images.
- Every node pulls public images separately. Pre-loading the images this guide uses saves time and avoids registry rate limits (Docker Hub limits anonymous pulls):

```console
$ docker pull -q nginx:1.30-alpine
docker.io/library/nginx:1.30-alpine
$ docker pull -q nginx:1.29-alpine
docker.io/library/nginx:1.29-alpine
$ docker pull -q busybox:1.37.0
docker.io/library/busybox:1.37.0
$ docker pull -q hashicorp/http-echo:1.0.0
docker.io/hashicorp/http-echo:1.0.0
$ docker pull -q traefik/whoami:v1.11.0
docker.io/traefik/whoami:v1.11.0
$ kind load docker-image --name g01 nginx:1.30-alpine 2>&1 | grep -o 'ERROR: failed to load image'
ERROR: failed to load image
```

The first attempt fails, and the reason is worth knowing. Docker 29 stores images in its *containerd image store* by default, where a pulled image is a multi-platform *index* of which only your platform's layers were downloaded. `kind load docker-image` exports the image with `docker save` and imports it into the nodes with `ctr images import --all-platforms`, which then looks for the layers of the other platforms and gives up (`content digest ...: not found`). The fix is to export only your platform into an archive and load the archive:

```console
$ docker save --platform linux/amd64 -o images.tar nginx:1.30-alpine nginx:1.29-alpine busybox:1.37.0 hashicorp/http-echo:1.0.0 traefik/whoami:v1.11.0
$ kind load image-archive images.tar --name g01
$ rm images.tar
$ docker exec g01-worker crictl images | grep -E 'nginx|busybox|echo|whoami'
docker.io/hashicorp/http-echo                   1.0.0                <any>
docker.io/library/busybox                       1.37.0               <any>
docker.io/library/nginx                         1.29-alpine          <any>
docker.io/library/nginx                         1.30-alpine          <any>
docker.io/traefik/whoami                        v1.11.0              <any>
```

(Use `linux/arm64` on an ARM machine such as an Apple-silicon Mac.) Images you build yourself with `docker build` have only one platform, so for them plain `kind load docker-image` works.

`crictl` is the command-line client for any CRI runtime; it is installed in kind nodes and on most real nodes. [Section 6](#6-the-nodes-inspected-kubelet-cri-kube-proxy-cni-csi) uses it more.

To delete the cluster at the end: `kind delete cluster --name g01`. kind also has `kind get clusters`, `kind get nodes --name g01`, `kind get kubeconfig --name g01` and `kind export logs`, which collects every log file of every node into a folder (useful for bug reports).

## 5. The control plane, inspected

Everything from [section 3](#3-the-architecture-at-a-glance) can be seen in the running cluster. The control-plane components run as Pods in the `kube-system` namespace:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get pods -n kube-system -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName --sort-by=.metadata.name
NAME                                        NODE
coredns-<any>
coredns-<any>
etcd-g01-control-plane                      g01-control-plane
kindnet-<any>   <any>
kindnet-<any>   <any>
kindnet-<any>   <any>
kube-apiserver-g01-control-plane            g01-control-plane
kube-controller-manager-g01-control-plane   g01-control-plane
kube-proxy-<any>   <any>
kube-proxy-<any>   <any>
kube-proxy-<any>   <any>
kube-scheduler-g01-control-plane            g01-control-plane
```

Two patterns are visible in the names:

- `etcd-`, `kube-apiserver-`, `kube-controller-manager-` and `kube-scheduler-` end with the **node name**. They are **static Pods**: the kubelet on the control-plane node starts them from YAML files in a directory on disk, without asking the API server (which cannot answer before it is running itself). The kubelet then creates a read-only *mirror Pod* in the API so that you can see them.
- `kube-proxy-` and `kindnet-` have one Pod per node with a random suffix: they are **DaemonSets** ([guide 02](02-workloads.md)). `coredns-` has two replicas from a **Deployment**.

### Static Pods and kubeadm's files

kind runs kubeadm, so the control-plane node has the standard kubeadm layout. Look inside the node container:

```console
$ docker exec g01-control-plane ls /etc/kubernetes /etc/kubernetes/manifests
/etc/kubernetes:
admin.conf
controller-manager.conf
kubelet.conf
manifests
pki
scheduler.conf
super-admin.conf

/etc/kubernetes/manifests:
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
kube-scheduler.yaml
$ docker exec g01-control-plane grep staticPodPath /var/lib/kubelet/config.yaml
staticPodPath: /etc/kubernetes/manifests
```

`manifests/` is the static Pod directory; the `*.conf` files are kubeconfigs that each component uses to authenticate to the API server; `pki/` holds the cluster's certificate authority and the certificates of every component. The API server's command line shows how it is wired:

```console
$ docker exec g01-control-plane grep -E -- '- --(etcd-servers|service-cluster-ip-range|authorization-mode|enable-admission-plugins|secure-port|client-ca-file)' /etc/kubernetes/manifests/kube-apiserver.yaml
    - --authorization-mode=Node,RBAC
    - --client-ca-file=/etc/kubernetes/pki/ca.crt
    - --enable-admission-plugins=NodeRestriction
    - --etcd-servers=https://127.0.0.1:2379
    - --secure-port=6443
    - --service-cluster-ip-range=10.96.0.0/16
```

- `--etcd-servers`: the only component that talks to etcd is the API server, here over TLS on localhost.
- `--authorization-mode=Node,RBAC`: the Node authorizer limits kubelets to their own node's objects; RBAC handles everyone else ([guide 06](06-security.md)).
- `--enable-admission-plugins`: plugins turned on in addition to the default set.
- `--service-cluster-ip-range`: the range from which Services get their virtual IPs ([guide 03](03-networking.md)).
- `--secure-port=6443`: the HTTPS port. kind maps it to a random port on `127.0.0.1` of your machine, which is the `https://127.0.0.1:<port>` you saw in `cluster-info`.

Edit a file in `manifests/` and the kubelet restarts that component within seconds: this is how kubeadm-based clusters are reconfigured ([guide 10](10-production-operations.md)).

### The API server

The API server reports its own health on `/livez` and `/readyz`, with one line per internal check when you add `?verbose`:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get --raw '/readyz?verbose' | head -5
[+]ping ok
[+]log ok
[+]etcd ok
[+]etcd-readiness ok
[+]informer-sync ok
$ kubectl get --raw '/readyz?verbose' | tail -1
readyz check passed
```

It also reports which **feature gates** are on, through its metrics. The `stage` label is `ALPHA`, `BETA`, `DEPRECATED`, or empty for features that are stable (GA):

```console
$ kubectl get --raw /metrics | grep -E 'kubernetes_feature_enabled\{name="(InPlacePodVerticalScaling|ContainerRestartRules|PodLevelResources|ContainerStopSignals|NFTablesProxyMode)"'
kubernetes_feature_enabled{name="ContainerRestartRules",stage="BETA"} 1
kubernetes_feature_enabled{name="ContainerStopSignals",stage="ALPHA"} 0
kubernetes_feature_enabled{name="InPlacePodVerticalScaling",stage=""} 1
kubernetes_feature_enabled{name="NFTablesProxyMode",stage=""} 1
kubernetes_feature_enabled{name="PodLevelResources",stage="BETA"} 1
```

This is a reliable way to answer "does my cluster have feature X?": in 1.37, in-place Pod resize and the nftables proxy mode are stable; container restart rules and Pod-level resources are beta and enabled; custom stop signals are alpha and disabled. A feature that is missing from the list entirely has usually graduated and had its gate removed (native sidecars, for example).

### etcd

etcd stores every object under keys that start with `/registry/`. Its client, `etcdctl`, is inside the etcd container. etcd requires client certificates, which kubeadm put in `/etc/kubernetes/pki/etcd/`:

```console
$ docker exec g01-control-plane sh -c 'crictl exec $(crictl ps --name etcd -q) etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key get /registry/namespaces --prefix --keys-only'
/registry/namespaces/default

/registry/namespaces/kube-node-lease

/registry/namespaces/kube-public

/registry/namespaces/kube-system

/registry/namespaces/local-path-storage
$ docker exec g01-control-plane sh -c 'crictl exec $(crictl ps --name etcd -q) etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint health'
https://127.0.0.1:2379 is healthy: successfully committed proposal: took = <any>
$ docker exec g01-control-plane sh -c 'crictl exec $(crictl ps --name etcd -q) etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key get /registry/namespaces/default --print-value-only' | head -c 32 | od -c | head -2
0000000   k   8   s  \0  \n 017  \n 002   v   1 022  \t   N   a   m   e
0000020   s   p   a   c   e 022 206 002  \n 353 001  \n  \a   d   e   f
```

Keys have the form `/registry/<resource>/<namespace>/<name>`. The values are not JSON: the API server stores built-in objects in a compact binary encoding (Protocol Buffers), recognisable by the `k8s\0` prefix followed by the apiVersion (`v1`) and kind (`Namespace`); custom resources are stored as JSON, and Secrets can be encrypted at rest ([guide 06](06-security.md)). You should never write to etcd directly; the API server is the only writer, because it does validation, admission and versioning. Backups of etcd are the real disaster-recovery tool for a cluster ([guide 10](10-production-operations.md)).

### Scheduler and controller manager: leader election

You can run several copies of the scheduler and of the controller manager for high availability, but only one copy of each may act at a time. They coordinate with **Lease** objects (in the `coordination.k8s.io` API group): whoever holds and keeps renewing the lease is the leader. The kubelets use Leases too, in `kube-node-lease`, as cheap heartbeats:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get leases -A -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,DURATION:.spec.leaseDurationSeconds --sort-by=.metadata.name | grep -v apiserver-
NAMESPACE         NAME                                   DURATION
kube-node-lease   g01-control-plane                      40
kube-node-lease   g01-worker                             40
kube-node-lease   g01-worker2                            40
kube-system       kube-controller-manager                15
kube-system       kube-scheduler                         15
$ kubectl get lease kube-scheduler -n kube-system -o jsonpath='{.spec.holderIdentity}{"\n"}'
g01-control-plane_<any>
```

If the node Lease of a kubelet is not renewed within 40 seconds, the node lifecycle controller marks the node `NotReady` and, after a grace period, Pods on it are evicted and recreated elsewhere. (The `apiserver-…` leases that were filtered out are how API servers announce themselves to each other.)

The controller manager runs many controllers in one process. Its `--controllers` flag selects them (`*` means "all the default ones"); the scheduler's flags show it is configured by a kubeconfig, like any client:

```console
$ docker exec g01-control-plane grep -E -- '- --(controllers|leader-elect|cluster-cidr|kubeconfig)=' /etc/kubernetes/manifests/kube-controller-manager.yaml
    - --cluster-cidr=10.244.0.0/16
    - --controllers=*,bootstrapsigner,tokencleaner
    - --kubeconfig=/etc/kubernetes/controller-manager.conf
    - --leader-elect=true
```

`--cluster-cidr` is the range from which each node gets a slice of Pod IPs (its `spec.podCIDR`), which the CNI plugin then hands out:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR
NAME                POD-CIDR
g01-control-plane   10.244.0.0/24
g01-worker          10.244.<any>.0/24
g01-worker2         10.244.<any>.0/24
```

### The cloud controller manager

On a cloud (EKS, AKS, GKE, or a self-managed cluster on a cloud), the **cloud-controller-manager** runs the controllers that need the cloud's API: the *service controller* creates a cloud load balancer for every `type: LoadBalancer` Service, the *node controller* labels nodes with their region and zone and deletes Node objects whose VM is gone, and the *route controller* sets up network routes. Keeping this in a separate binary lets each cloud ship its own release cycle. kind has no cloud, so there is no such Pod. For `LoadBalancer` Services on kind there is a separate project, `cloud-provider-kind`, used in [guide 03](03-networking.md).

## 6. The nodes, inspected: kubelet, CRI, kube-proxy, CNI, CSI

### The kubelet

The kubelet is not a Pod: it is a normal system service on every node (it has to exist *before* any Pod can run). In a kind node it is a systemd unit, next to containerd:

```console
$ docker exec g01-worker systemctl is-active kubelet containerd
active
active
$ docker exec g01-worker sh -c 'ps -eo comm | grep -E "^(kubelet|containerd|kube-proxy|kindnetd)$" | sort -u'
containerd
kindnetd
kube-proxy
kubelet
$ docker exec g01-worker grep -E '^(cgroupDriver|clusterDNS|containerRuntimeEndpoint|staticPodPath)' /var/lib/kubelet/config.yaml
cgroupDriver: systemd
clusterDNS:
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
staticPodPath: /etc/kubernetes/manifests
```

The kubelet reads a `KubeletConfiguration` file (here `/var/lib/kubelet/config.yaml`). Its main jobs:

- **Register the node** and report its capacity (CPU, memory, Pods), conditions (`Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`) and addresses.
- **Run Pods**: watch the API for Pods with `spec.nodeName` equal to its node, and drive the runtime to match. It also runs static Pods from `staticPodPath`.
- **Probes**: run liveness, readiness and startup probes ([guide 02](02-workloads.md)).
- **Volumes**: mount Secrets, ConfigMaps, `emptyDir` and CSI volumes.
- **Eviction**: when the node runs low on memory or disk, evict Pods to protect the node ([guide 05](05-scheduling-resources-autoscaling.md)).
- **Report status** of every Pod and container back to the API server, and renew the node Lease.

The node's capacity, as the kubelet reported it (`allocatable` is what is left for Pods after system reservations):

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get node g01-worker -o jsonpath='{.status.capacity.pods}{" pods, "}{.status.nodeInfo.kubeletVersion}{", "}{.status.nodeInfo.containerRuntimeVersion}{"\n"}'
110 pods, v1.37.0, containerd://2.3.4
$ kubectl get node g01-worker -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
MemoryPressure=False
DiskPressure=False
PIDPressure=False
Ready=True
```

110 Pods per node is the kubelet's default limit (`maxPods`).

### The container runtime and the CRI

The kubelet never runs containers itself. It calls a **container runtime** over the **Container Runtime Interface** (CRI), a gRPC API with two services: `RuntimeService` (create a Pod sandbox, create/start/stop containers, exec, logs) and `ImageService` (pull and list images). The common runtimes are **containerd** (used by kind, most clouds and k3s) and **CRI-O** (used by OpenShift). Each uses a low-level **OCI runtime** such as `runc` or `crun` to create the Linux namespaces and cgroups.

`crictl` speaks CRI directly, so it shows what the kubelet sees. Every Pod has a **sandbox** (on Linux, a tiny `pause` container that holds the Pod's network namespace) plus its containers:

```console
$ docker exec g01-worker crictl version
Version:  0.1.0
RuntimeName:  containerd
RuntimeVersion:  v2.3.4
RuntimeApiVersion:  v1
$ docker exec g01-worker crictl pods | awk 'NR>1 {print $(NF-2), $(NF-3), $(NF-4)}' | sort
kube-system kindnet-<any> Ready
kube-system kube-proxy-<any> Ready
$ docker exec g01-worker crictl ps | awk 'NR>1 {print $(NF-1), $(NF-4), $(NF-5)}' | sort
kindnet-<any> kindnet-cni Running
kube-proxy-<any> kube-proxy Running
$ docker exec g01-worker crictl images | grep pause
registry.k8s.io/pause                           3.10                 <any>
```

`crictl pods` lists sandboxes, `crictl ps` lists containers (with the Pod each one belongs to), and `crictl images` the node's image store. Other useful commands: `crictl logs <container-id>`, `crictl inspect <container-id>`, `crictl exec -it <container-id> sh`, and `crictl rmi --prune` to delete unused images. On a real node they are often the last resort when the API server is down.

The `pause` image is the sandbox; its only job is to exist, so that the Pod's network namespace survives container restarts. You can see the runtime's configuration, including which `pause` image it uses and that it drives runc through the systemd cgroup driver:

```console
$ docker exec g01-worker sh -c "containerd config dump 2>/dev/null | grep -E 'sandbox = |SystemdCgroup' | sort -u"
            SystemdCgroup = true
      sandbox = 'registry.k8s.io/pause:3.10'
```

Because the kubelet only talks CRI, **you cannot use `docker ps` inside a node to see Pods** (there is no Docker Engine in it). From your own machine, `docker ps` shows only the node containers; the Pods are containers *inside* those containers.

### kube-proxy

A Service gets a stable virtual IP (the *ClusterIP*) that no machine really owns. kube-proxy, a DaemonSet Pod on every node, watches Services and EndpointSlices and programs the node's packet filter so that connections to that IP are rewritten (DNAT) to one of the Service's Pods. It has two modes on Linux: **iptables** (the long-time default) and **nftables** (stable since 1.33, better performance for large clusters). The older **ipvs** mode is deprecated. kind configures iptables mode:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get configmap kube-proxy -n kube-system -o jsonpath='{.data.config\.conf}' | grep -E '^(mode|clusterCIDR):'
clusterCIDR: 10.244.0.0/16
mode: iptables
$ docker exec g01-worker sh -c 'iptables-save -t nat | grep -- "-A KUBE-SERVICES.*default/kubernetes:https"'
-A KUBE-SERVICES -d 10.96.0.1/32 -p tcp -m comment --comment "default/kubernetes:https cluster IP" -m tcp --dport 443 -j KUBE-SVC-NPX46M4PTMTKRN6Y
$ docker exec g01-worker sh -c 'iptables-save -t nat | grep -- "-A KUBE-SVC-NPX46M4PTMTKRN6Y.*->"'
-A KUBE-SVC-NPX46M4PTMTKRN6Y -m comment --comment "default/kubernetes:https -> <any>:6443" -j KUBE-SEP-<any>
```

`default/kubernetes` is the Service through which Pods reach the API server; it always gets the first IP of the Service range, `10.96.0.1`. The first rule says "TCP to 10.96.0.1:443 jumps to the chain `KUBE-SVC-…`"; that chain jumps to one `KUBE-SEP-…` chain (*service endpoint*) per backend, which DNATs to the API server's real address on port 6443. With several backends, the jumps use random probabilities to spread connections. The full story, with Service types and DNS, is in [guide 03](03-networking.md).

### CNI: the Pod network

Kubernetes requires a flat network: **every Pod gets its own IP address, and every Pod can reach every other Pod without NAT**, on any node. Kubernetes does not implement this itself. When the runtime creates a Pod sandbox, it calls a **CNI plugin** (Container Network Interface): an executable in `/opt/cni/bin` configured by a file in `/etc/cni/net.d`. The plugin creates the Pod's network interface, assigns an IP from the node's `podCIDR`, and sets up routes. kind installs **kindnet**: it uses the standard `ptp` (point-to-point veth) and `host-local` (IP allocation) plugins on each node, and the `kindnetd` DaemonSet adds routes between nodes:

```console
$ docker exec g01-worker ls /etc/cni/net.d /opt/cni/bin
/etc/cni/net.d:
10-kindnet.conflist

/opt/cni/bin:
host-local
loopback
portmap
ptp
$ docker exec g01-worker sh -c "grep -E '\"type\"|subnet' /etc/cni/net.d/10-kindnet.conflist | tr -d ' \t'"
"type":"ptp",
"type":"host-local",
[{"subnet":"10.244.<any>.0/24"}]
"type":"portmap",
```

Production CNI plugins (Calico, Cilium, Flannel, the AWS VPC CNI, Azure CNI) also implement **NetworkPolicies** (firewall rules between Pods), encryption and observability; kindnet does basic NetworkPolicy support too. [Guide 03](03-networking.md) and [guide 06](06-security.md) go into those. Until a CNI plugin is installed, nodes stay `NotReady`, which is the first thing to check when a fresh cluster never becomes ready.

### CSI: storage drivers

Storage works the same way: the **Container Storage Interface** (CSI) is a gRPC API that storage vendors implement. A CSI driver normally has a *controller* part (create and delete volumes, attach them to nodes) and a *node* part (a DaemonSet that formats and mounts the volume into Pods). Installed drivers register a `CSIDriver` object. kind ships a simpler provisioner that creates directories on the node (`rancher.io/local-path`, not a CSI driver), exposed as the default **StorageClass**:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get csidrivers
No resources found
$ kubectl get storageclass
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  <any>
$ kubectl get pods -n local-path-storage -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME                                      STATUS
local-path-provisioner-<any>   Running
```

On a cloud you would see drivers such as `ebs.csi.aws.com`, `disk.csi.azure.com` or `pd.csi.storage.gke.io`. PersistentVolumes, claims and StorageClasses are covered in [guide 04](04-configuration-and-storage.md).

### Add-ons: CoreDNS

Cluster DNS is an ordinary Deployment (CoreDNS) behind an ordinary Service called `kube-dns`. Every kubelet writes that Service's IP into each Pod's `/etc/resolv.conf`, so Pods can resolve names like `orders-api.orders.svc.cluster.local`:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment,service -n kube-system -l k8s-app=kube-dns
NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns   2/2     2            2           <any>

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
service/kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP   <any>
```

DNS is explained properly in [guide 03](03-networking.md).

## 7. The declarative model and reconciliation

There are two ways to tell a system what to do:

- **Imperative**: a sequence of commands. "Start a container. Start another. Start a third. If one dies, start a new one." The person (or script) owns the logic, and has to know the current state to choose the next command.
- **Declarative**: a description of the result. "There should be three containers running this image." The system owns the logic of getting there and staying there.

Kubernetes is declarative at its core. Every object has a **spec** (the desired state, written by you) and a **status** (the observed state, written by the system). Controllers run an endless **reconciliation loop**:

```text
            ┌───────────────────────────────────────────┐
            ▼                                           │
   observe actual state ──▶ compare with spec ──▶ act to reduce the difference
   (watch the API, ask        (diff)                (create/delete Pods, call the
    the runtime, the cloud)                          runtime, update status)
```

Three properties make this robust:

1. **Level-triggered, not edge-triggered.** The loop compares *states*, not *events*. If a controller crashes and misses ten events, it simply looks at the current state when it comes back and does the right thing.
2. **Idempotent.** Applying the same desired state twice changes nothing the second time. That makes `kubectl apply -f` safe to run in a loop, from CI, or from a GitOps tool ([guide 07](07-packaging-and-delivery.md)).
3. **Self-healing.** Anything that drifts away from the spec (a crashed container, a deleted Pod, a dead node) is a difference, and the loop removes differences.

Let us see it. This is a Deployment, the usual way to run a stateless application ([guide 02](02-workloads.md) explains every field):

```yaml
# file: hello/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  labels:
    app: hello
spec:
  replicas: 3                 # desired state: three Pods
  selector:
    matchLabels:
      app: hello              # "my Pods are the ones with app=hello"
  template:                   # the Pod to create, repeated 3 times
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: web
        image: nginx:1.30-alpine
        ports:
        - containerPort: 80
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f hello/deployment.yaml
deployment.apps/hello created
$ kubectl rollout status deployment/hello --timeout=120s
...
deployment "hello" successfully rolled out
$ kubectl get pods -l app=hello
NAME                     READY   STATUS    RESTARTS   AGE
hello-<any>   1/1     Running   0          <any>
hello-<any>   1/1     Running   0          <any>
hello-<any>   1/1     Running   0          <any>
```

Now break the actual state: delete one Pod. Within a second, a new one exists, because the ReplicaSet controller sees two Pods where three are wanted:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ VICTIM=$(kubectl get pods -l app=hello -o jsonpath='{.items[0].metadata.name}'); kubectl delete pod $VICTIM --wait=true; echo "deleted $VICTIM" > victim.txt
pod "hello-<any>" deleted from default namespace
$ kubectl wait --for=condition=Available deployment/hello --timeout=60s
deployment.apps/hello condition met
$ kubectl get pods -l app=hello --no-headers | wc -l
3
$ kubectl get pods -l app=hello -o name | grep -c "$(cut -d' ' -f2 victim.txt)"
0
$ kubectl get events --field-selector reason=SuccessfulCreate,involvedObject.kind=ReplicaSet -o custom-columns=REASON:.reason,MESSAGE:.message | tail -1
SuccessfulCreate   Created pod: hello-<any>
```

The victim's name is gone; a Pod with a new name took its place. Pods are **cattle, not pets**: they are replaceable, they get new names and new IPs, and nothing should depend on a particular Pod. (Stable identity, when you need it, is what StatefulSets are for, in [guide 02](02-workloads.md).)

Try the opposite drift: change the spec in the cluster by hand with `kubectl scale`, then re-apply the file. The file wins again, because apply makes the cluster match the file:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl scale deployment hello --replicas=1
deployment.apps/hello scaled
$ kubectl get deployment hello -o jsonpath='{.spec.replicas}{"\n"}'
1
$ kubectl apply -f hello/deployment.yaml
deployment.apps/hello configured
$ kubectl rollout status deployment/hello --timeout=60s
...
deployment "hello" successfully rolled out
$ kubectl get deployment hello
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
hello   3/3     3            3           <any>
```

This is the heart of "configuration as code": the YAML in Git is the source of truth, and manual changes are temporary. GitOps tools ([guide 07](07-packaging-and-delivery.md)) run this re-apply continuously.

### Generation and observedGeneration

How do you know a controller has *seen* your latest change? Every object has `metadata.generation`, which the API server increments whenever the spec changes. Controllers write `status.observedGeneration` when they have processed that generation. If `observedGeneration < generation`, the status you are reading is stale:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment hello -o jsonpath='generation={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
generation=3 observed=3
```

Generation 3: created (1), scaled to 1 (2), re-applied with 3 replicas (3). Changes to `status` or to labels do not bump the generation, only spec changes do. `kubectl rollout status` and `kubectl wait` check exactly these fields for you.

### The chain of controllers

One `kubectl apply` started a chain of controllers, each owning one step:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ timeout 90 sh -c 'until [ "$(kubectl get pods -l app=hello --no-headers | wc -l)" = 3 ]; do sleep 1; done'; kubectl get deployment,replicaset,pods -l app=hello
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/hello   3/3     3            3           <any>

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/hello-<any>   3         3         3       <any>

NAME                         READY   STATUS    RESTARTS   AGE
pod/hello-<any>   1/1     Running   0          <any>
pod/hello-<any>   1/1     Running   0          <any>
pod/hello-<any>   1/1     Running   0          <any>
```

- The **Deployment controller** owns ReplicaSets (one per version of the Pod template; that is how rollouts work).
- The **ReplicaSet controller** owns Pods and keeps their number right.
- The **scheduler** sets `spec.nodeName` on each new Pod.
- The **kubelet** on that node runs the containers and writes the Pod's status.

The same pattern (an object, a controller that reconciles it, status written back) is how you extend Kubernetes with your own types ([guide 09](09-extending-kubernetes.md)).

## 8. API objects: apiVersion, kind, metadata, spec, status

Every Kubernetes object has the same top-level shape:

```yaml
apiVersion: apps/v1        # API group "apps", version "v1"
kind: Deployment           # the type
metadata:                  # identity and bookkeeping, the same for every kind
  name: hello
  namespace: default
  labels: {app: hello}
  annotations: {}
spec: {}                   # desired state (most kinds; written by you)
status: {}                 # observed state (written by controllers; read-only for you)
```

### apiVersion and kind

The API is split into **groups**, each with its own **versions**:

| apiVersion | Group | Examples of kinds |
|---|---|---|
| `v1` | the *core* group (its name is the empty string) | Pod, Service, ConfigMap, Secret, Namespace, Node, PersistentVolumeClaim |
| `apps/v1` | `apps` | Deployment, ReplicaSet, StatefulSet, DaemonSet |
| `batch/v1` | `batch` | Job, CronJob |
| `networking.k8s.io/v1` | `networking.k8s.io` | Ingress, NetworkPolicy, IngressClass |
| `rbac.authorization.k8s.io/v1` | `rbac.authorization.k8s.io` | Role, ClusterRole, RoleBinding |
| `gateway.networking.k8s.io/v1` | Gateway API (installed as CRDs) | Gateway, HTTPRoute |

Versions are `v1alpha1` → `v1beta1` → `v1`. Alpha and beta APIs are off or limited by default, and they are removed after they graduate (the reason old manifests with `extensions/v1beta1` fail today; see [section 28](#28-legacy-you-will-still-see)). The same object can be served in several versions at once; the API server converts between them.

A **kind** is the type name in your YAML (`Deployment`, CamelCase, singular). A **resource** is the name used in the URL and in `kubectl` (`deployments`, lowercase plural). The URL path of an object follows directly:

```text
/api/v1/namespaces/default/pods/web-1                     core group (/api)
/apis/apps/v1/namespaces/default/deployments/hello         named group (/apis/<group>/<version>)
/api/v1/nodes/g01-worker                                   cluster-scoped: no namespace
/apis/apps/v1/namespaces/default/deployments/hello/scale   a subresource
```

Some resources have **subresources**: `status` (controllers update status through it, so your `kubectl apply` cannot overwrite status and controllers cannot overwrite spec), `scale` (used by `kubectl scale` and autoscalers), `log`, `exec`, `portforward`, `eviction`, `binding`, `resize`.

### metadata

`metadata` is the same for every kind. Look at it on the live Deployment:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment hello -o yaml | sed -n '/^metadata:/,/^spec:/p'
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment","metadata":{"annotations":{},"labels":{"app":"hello"},"name":"hello","namespace":"default"},"spec":{"replicas":3,"selector":{"matchLabels":{"app":"hello"}},"template":{"metadata":{"labels":{"app":"hello"}},"spec":{"containers":[{"image":"nginx:1.30-alpine","name":"web","ports":[{"containerPort":80}]}]}}}}
  creationTimestamp: "<any>"
  generation: 3
  labels:
    app: hello
  name: hello
  namespace: default
  resourceVersion: "<any>"
  uid: <any>
spec:
```

| Field | Meaning |
|---|---|
| `name` | Unique per kind and namespace. Most names must be DNS subdomain names: lowercase letters, digits, `-` and `.`, at most 253 characters, starting and ending with an alphanumeric character. Some kinds (Services, Namespaces) need the stricter DNS label form: at most 63 characters and no dots. |
| `generateName` | A prefix; the server adds a random suffix. Only works with `kubectl create`, not `apply`. Controllers use it for Pod names. |
| `namespace` | The namespace; absent for cluster-scoped kinds. |
| `uid` | A unique ID for this *incarnation*. Delete and recreate an object with the same name and it gets a new uid. Owner references use it. |
| `resourceVersion` | An opaque version string that changes on every write. Used for optimistic concurrency and as a watch bookmark. Never parse it. |
| `generation` | Incremented on every spec change (see [section 7](#7-the-declarative-model-and-reconciliation)). |
| `creationTimestamp`, `deletionTimestamp` | When it was created; when deletion was requested (set while finalizers run). |
| `labels` | Identifying key/value pairs, used by selectors ([section 20](#20-labels-and-selectors)). |
| `annotations` | Non-identifying key/value metadata, for tools and humans ([section 21](#21-annotations)). |
| `ownerReferences` | Which object owns this one, for garbage collection ([section 23](#23-owner-references-and-garbage-collection)). |
| `finalizers` | Keys that block deletion until removed ([section 24](#24-finalizers)). |
| `managedFields` | Who set which field, for server-side apply ([section 14](#14-server-side-apply-and-field-managers)). Hidden by `kubectl get -o yaml` unless you pass `--show-managed-fields`. |

### Optimistic concurrency with resourceVersion

Two clients that read, modify and write the same object would overwrite each other's changes. The API server prevents this: a write that carries a `resourceVersion` succeeds only if the object has not changed since that version. `kubectl replace` sends the version that is in your file:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create configmap settings --from-literal=color=blue
configmap/settings created
$ kubectl get configmap settings -o yaml > settings-old.yaml
$ kubectl label configmap settings team=orders
configmap/settings labeled
$ kubectl replace -f settings-old.yaml
Error from server (Conflict): error when replacing "settings-old.yaml": Operation cannot be fulfilled on configmaps "settings": the object has been modified; please apply your changes to the latest version and try again
```

The label written in between changed the `resourceVersion`, so the stale write was refused with HTTP 409 Conflict. Controllers handle this by re-reading and retrying. `kubectl apply` and `kubectl patch` do not send a `resourceVersion` by default, so they do not hit this error: they merge their change into whatever is current.

### spec and status

`spec` is yours; `status` belongs to the controllers. The Deployment's status, as its controller last wrote it:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment hello -o jsonpath='{.status.replicas} replicas, {.status.readyReplicas} ready, {.status.availableReplicas} available{"\n"}'
3 replicas, 3 ready, 3 available
$ kubectl get deployment hello -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
Progressing=True (NewReplicaSetAvailable)
Available=True (MinimumReplicasAvailable)
```

**Conditions** are the standard way to report status: a list of `{type, status: True|False|Unknown, reason, message, lastTransitionTime}`. `kubectl wait --for=condition=Available` waits on them. A few kinds have no spec/status split: ConfigMaps and Secrets have `data`, RBAC Roles have `rules`, Events have their own fields.

### Names that are not allowed

Validation happens on the server, and the error says exactly which rule was broken:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create configmap My_Settings --from-literal=a=b
error: failed to create configmap: ConfigMap "My_Settings" is invalid: metadata.name: Invalid value: "My_Settings": a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.', and must start and end with an alphanumeric character (e.g. 'example.com', regex used for validation is '[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*')
```

## 9. YAML for Kubernetes

Manifests are usually written in YAML. The API itself speaks JSON (and Protocol Buffers); `kubectl` converts YAML to JSON before sending it. Since JSON is valid YAML, a `.json` manifest works too. The YAML features you need:

```yaml
# file: yaml/basics.yaml
# A comment. Indentation uses SPACES only; two per level is the convention.
apiVersion: v1
kind: ConfigMap
metadata:
  name: yaml-basics
  labels:                     # a map
    app: demo
data:
  plain: hello world          # unquoted string
  quoted: "007"               # quoted: stays the string "007", not the number 7
  literal: |                  # literal block: newlines kept
    line one
    line two
  folded: >                   # folded block: newlines become spaces
    this is
    one line
  inline-list: "[not, a, list]"
  flow: '{"json": "inside a string"}'
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/basics.yaml
configmap/yaml-basics created
$ kubectl get configmap yaml-basics -o jsonpath='{.data.literal}'
line one
line two
$ kubectl get configmap yaml-basics -o jsonpath='{.data.folded}'
this is one line
$ kubectl get configmap yaml-basics -o jsonpath='{.data.quoted}{"\n"}'
007
```

`|` keeps newlines and adds one at the end; `>` joins lines with spaces. `|-` and `>-` drop the final newline. These matter for config files and scripts embedded in ConfigMaps and in `command:` arrays.

### Several objects in one file

Separate documents with a line containing only `---`. `kubectl apply -f` applies them in order. A file, a directory (`-f dir/`, add `-R` for subdirectories) and a URL all work:

```yaml
# file: yaml/multi.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: yaml-demo
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: first
  namespace: yaml-demo
data:
  n: "1"
---
# a comment-only document is ignored
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: second
  namespace: yaml-demo
data:
  n: "2"
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/multi.yaml
namespace/yaml-demo created
configmap/first created
configmap/second created
$ kubectl get configmaps -n yaml-demo -o name
configmap/first
configmap/kube-root-ca.crt
configmap/second
```

Put the Namespace first: within one file `kubectl apply` creates objects in document order, and a ConfigMap cannot be created in a namespace that does not exist yet. (`kube-root-ca.crt` is created automatically in every namespace; it holds the cluster CA certificate so Pods can verify the API server.)

The other way to group objects is `kind: List` with an `items:` array, which is what `kubectl get -o yaml` prints when it returns several objects.

### Pitfall: YAML guesses types

YAML 1.1, which the Kubernetes YAML library follows, turns unquoted `true`, `false`, `yes`, `no`, `on`, `off` (any case) into booleans, and digits into numbers. Label values, annotation values, ConfigMap data and environment variable values must be **strings**, so these fail:

```yaml
# file: yaml/norway.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: norway
data:
  country: NO               # YAML 1.1: the boolean false
```

```yaml
# file: yaml/version.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: version
  labels:
    release: 1.10           # a number: 1.1
data:
  ok: "yes"
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/norway.yaml
Error from server (BadRequest): error when creating "yaml/norway.yaml": ConfigMap in version "v1" cannot be handled as a ConfigMap: json: cannot unmarshal bool into Go struct field ConfigMap.data of type string
$ kubectl apply -f yaml/version.yaml
error: unable to decode "yaml/version.yaml": json: cannot unmarshal number into Go struct field ObjectMeta.metadata.labels of type string
```

Quote such values: `country: "NO"`, `release: "1.10"`. This is the "Norway problem", and it also bites environment variables (`value: "8080"`, `value: "true"`) and port names. Note that the two errors come from different places: labels are decoded by `kubectl` itself (client side), ConfigMap data by the API server.

### Pitfall: duplicate keys are silently merged

```yaml
# file: yaml/dup.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dup
data:
  mode: fast
  mode: safe                # the second one silently wins
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/dup.yaml
configmap/dup created
$ kubectl get configmap dup -o jsonpath='{.data}{"\n"}'
{"mode":"safe"}
```

No warning. In a long Deployment, a second `env:` or `resources:` key under the same container replaces the first one completely. Linters (`yamllint`, `kubeconform` in [guide 07](07-packaging-and-delivery.md)) catch this.

### Pitfall: unknown fields are rejected

A misspelled field name used to be ignored silently. Since 1.27, `kubectl` asks the server for **strict field validation** by default, which rejects unknown and duplicate fields in the JSON it receives:

```yaml
# file: yaml/typo.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: typo
  lables:                    # typo
    app: demo
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/typo.yaml
Error from server (BadRequest): error when creating "yaml/typo.yaml": ConfigMap in version "v1" cannot be handled as a ConfigMap: strict decoding error: unknown field "metadata.lables"
$ kubectl apply -f yaml/typo.yaml --validate=warn
Warning: unknown field "metadata.lables"
configmap/typo created
```

`--validate=strict` (the default), `warn` or `ignore` choose the behaviour.

### Anchors and aliases

YAML **anchors** (`&name`) and **aliases** (`*name`), and the merge key `<<:`, are resolved by `kubectl` before sending, so they work inside one document:

```yaml
# file: yaml/anchors.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: anchors
  labels: &common            # define the anchor
    app: demo
    team: orders
  annotations:
    <<: *common              # merge the anchored map...
    owner: platform          # ...and add a key
data:
  a: "1"
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f yaml/anchors.yaml
configmap/anchors created
$ kubectl get configmap anchors -o jsonpath='{.metadata.labels}{"\n"}{.metadata.annotations.owner} {.metadata.annotations.team}{"\n"}'
{"app":"demo","team":"orders"}
platform orders
```

Their limits are the pitfalls:

- An anchor exists only **inside one document**: an alias after a `---` cannot refer to it.
- There is nowhere to *define* an anchor outside the object: a top-level helper key such as `x-common: &common` (the Docker Compose habit) becomes an unknown field and is rejected by strict validation.
- After `kubectl get -o yaml` the anchors are gone (the server only ever saw the expanded JSON), so round-tripping loses them.

For real reuse across objects, use Kustomize or Helm ([guide 07](07-packaging-and-delivery.md)).

### Pitfall: tabs

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ printf 'apiVersion: v1\nkind: ConfigMap\nmetadata:\n\tname: tabs\n' > yaml/tabs.yaml
$ kubectl apply -f yaml/tabs.yaml
error: error parsing yaml/tabs.yaml: error converting YAML to JSON: yaml: line 4: found character that cannot start any token
```

YAML forbids tabs for indentation. Configure your editor to insert spaces in `.yaml` files.

## 10. kubeconfig and contexts

`kubectl` finds clusters through a **kubeconfig** file: `~/.kube/config` by default, or the files listed in the `KUBECONFIG` environment variable (colon-separated on Linux and macOS, semicolon on Windows; they are merged), or `--kubeconfig FILE`. A kubeconfig has three lists and a pointer:

- **clusters**: name, API server URL, CA certificate to trust;
- **users**: name and credentials (client certificate and key, a token, or an `exec` plugin that fetches a token, which is what EKS, AKS and GKE use);
- **contexts**: a named triple *(cluster, user, default namespace)*;
- **current-context**: the context `kubectl` uses when you do not pass `--context`.

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl config get-contexts
CURRENT   NAME       CLUSTER    AUTHINFO   NAMESPACE
*         kind-g01   kind-g01   kind-g01
$ kubectl config current-context
kind-g01
$ kubectl config view --minify
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://127.0.0.1:<any>
  name: kind-g01
contexts:
- context:
    cluster: kind-g01
    user: kind-g01
  name: kind-g01
current-context: kind-g01
kind: Config
users:
- name: kind-g01
  user:
    client-certificate-data: DATA+OMITTED
    client-key-data: DATA+OMITTED
```

(If you have other clusters, `get-contexts` lists them too.) `--minify` shows only what the current context uses; secrets are replaced by `DATA+OMITTED` unless you add `--raw`. kind's user is a client certificate signed by the cluster CA, whose subject puts it in the `kubeadm:cluster-admins` group: full admin rights. `kubectl auth whoami` asks the API server who you are:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl auth whoami
ATTRIBUTE                                           VALUE
Username                                            kubernetes-admin
Groups                                              [kubeadm:cluster-admins system:authenticated]
Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<any>]
```

### Contexts with a default namespace

A context can carry a default namespace, so you do not have to type `-n` all the time. Create a second context for the same cluster and user:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl config set-context g01-yaml --cluster=kind-g01 --user=kind-g01 --namespace=yaml-demo
Context "g01-yaml" created.
$ kubectl --context g01-yaml get configmaps -o name
configmap/first
configmap/kube-root-ca.crt
configmap/second
$ kubectl config use-context g01-yaml
Switched to context "g01-yaml".
$ kubectl get configmap first -o jsonpath='{.data}{"\n"}'
{"false":"1"}
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl config delete-context g01-yaml
deleted context g01-yaml from <any>
```

Look at the data that came back: `{"false":"1"}`. The manifest in [section 9](#9-yaml-for-kubernetes) said `n: "1"`, and the **key** `n` was read as the YAML 1.1 boolean *false* (`y`, `n`, `yes`, `no`, `on`, `off` are all booleans there), then turned into the string `"false"` because ConfigMap keys are strings. No error, no warning. Quote short keys like this (`"n": "1"`) or choose longer names.

`kubectl config set-context --current --namespace=NAME` changes the namespace of the current context in place. Tools like `kubectx` and `kubens` are shortcuts for exactly these commands. Some useful habits:

- **Pass `--context` in scripts.** The current context is global state shared by every terminal; a script that relies on it can act on the wrong cluster.
- **Keep one file per cluster** and combine them with `KUBECONFIG=~/.kube/dev:~/.kube/prod`. `kubectl config view --flatten` merges them into one self-contained file.
- **Show the context in your prompt** (kube-ps1, starship) so you always know where `kubectl delete` goes.
- kind writes its entries into the active kubeconfig; `kind get kubeconfig --name g01` prints them again, and `kind export kubeconfig --name g01` re-adds them if you deleted them.

## 11. kubectl: reading the cluster

The general form is `kubectl VERB [TYPE] [NAME] [flags]`. Types accept the plural, the singular, a short name, or `kind.group`: `pods`, `pod`, `po`, `deployments.apps`, `deploy`. Several types can be listed with commas, and `TYPE/NAME` works anywhere.

### get

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deploy,cm -l app=hello
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/hello   3/3     3            3           <any>
$ kubectl get deployment/hello configmap/settings
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/hello   3/3     3            3           <any>

NAME                 DATA   AGE
configmap/settings   1      <any>
$ kubectl get pods -A --no-headers | wc -l
<any>
$ kubectl get pods -l app=hello --show-labels --no-headers | head -1
hello-<any>   1/1   Running   0     <any>   app=hello,pod-template-hash=<any>
$ kubectl get nodes -L tier
NAME                STATUS   ROLES           AGE<any>VERSION   TIER
g01-control-plane   Ready    control-plane   <any>   v1.37.0
g01-worker          Ready    <none>          <any>   v1.37.0   frontend
g01-worker2         Ready    <none>          <any>   v1.37.0   backend
```

- `-A` (`--all-namespaces`) lists across namespaces; `-n NAME` picks one.
- `-l` filters by label; `--show-labels` prints all labels; `-L key` adds a column per label key.
- `--no-headers` is handy in pipelines, `-w` (watch) keeps the command open and prints changes as they happen, and `--watch-only` prints only the changes.
- `kubectl get all` lists only a fixed set of common types (Pods, Services, Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs, HPAs). It does **not** show ConfigMaps, Secrets, Ingresses or custom resources, despite its name.

### describe and events

`describe` combines the object, related objects and recent **events** into a human-readable report. It is the first command to run when something does not work:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl describe deployment hello | grep -E '^(Name|Namespace|Selector|Replicas|StrategyType|RollingUpdateStrategy):'
Name:                   hello
Namespace:              default
Selector:               app=hello
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
RollingUpdateStrategy:  25% max unavailable, 25% max surge
$ kubectl describe $(kubectl get pod -l app=hello -o name | head -1) | grep -A7 '^Events:'
Events:
  Type    Reason     Age<any>From<any>Message
  ----    ------     ----<any>----<any>-------
  Normal  Scheduled  <any>   default-scheduler  Successfully assigned default/hello-<any> to <any>
  Normal  Pulled     <any>   kubelet            spec.containers{web}: Container image "nginx:1.30-alpine" already present on machine and can be accessed by the pod
  Normal  Created    <any>   kubelet            spec.containers{web}: Container created
  Normal  Started    <any>   kubelet            spec.containers{web}: Container started
```

**Events** are objects too (kind `Event`), written by controllers and kubelets. They are kept for one hour by default. `kubectl events` lists them sorted by time, and `--for` narrows them to one object:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl events --for deployment/hello -o jsonpath='{range .items[*]}{.reason}: {.message}{"\n"}{end}'
ScalingReplicaSet: Scaled up replica set hello-<any> from 0 to 3
ScalingReplicaSet: Scaled down replica set hello-<any> from 3 to 1
ScalingReplicaSet: Scaled up replica set hello-<any> from 1 to 3
```

The story of [section 7](#7-the-declarative-model-and-reconciliation) is all there. Warning events (`kubectl events --types=Warning`) are the quickest way to find what is broken in a namespace; [guide 08](08-observability-and-troubleshooting.md) builds a troubleshooting method on them.

### logs, exec, port-forward, cp

Four commands reach *into* Pods. They are used throughout the series and in depth in [guide 08](08-observability-and-troubleshooting.md):

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl exec deploy/hello -- nginx -v
nginx version: nginx/1.30.8
$ kubectl exec deploy/hello -- sh -c 'echo "<h1>hello from $(hostname)</h1>" > /usr/share/nginx/html/index.html'
$ kubectl port-forward deploy/hello 54010:80 > /dev/null &
$ curl -s http://127.0.0.1:54010/
<h1>hello from hello-<any></h1>
$ kubectl cp default/$(kubectl get pod -l app=hello -o jsonpath='{.items[0].metadata.name}'):/etc/nginx/nginx.conf nginx.conf > /dev/null && head -3 nginx.conf

user  nginx;
worker_processes  auto;
$ kubectl logs -l app=hello --prefix --tail=-1 | grep '"GET / '
[pod/hello-<any>/web] 127.0.0.1 - - [<any>] "GET / HTTP/1.1" 200 <any>
```

- `kubectl exec POD -- CMD` runs a command in a container (`-it` for an interactive shell; `-c NAME` to pick a container). `deploy/hello` picks one Pod of the Deployment.
- `kubectl logs` prints a container's stdout and stderr (`-f` to follow, `--previous` for the crashed previous instance, `-l app=hello` for several Pods, `--all-containers`, `--since=10m`).
- `kubectl port-forward` tunnels a local port through the API server to a Pod. It picks one Pod and sticks to it, which is why every request above reached the same Pod. It is a debugging tool, not a way to publish an app.
- `kubectl cp` copies files in and out (it needs `tar` in the container).

Note that the file written with `exec` lives only in that one container: the other two Pods still serve the default page, and the change disappears when the Pod is replaced. Containers are disposable; configuration belongs in the manifests ([guide 04](04-configuration-and-storage.md)).

## 12. kubectl: output formats

`-o` (`--output`) chooses how `get` prints objects. Learning the formats turns `kubectl` into a query tool.

| Format | Prints |
|---|---|
| (none) | A table with the most useful columns |
| `-o wide` | The table plus extra columns (node, IP, images, selectors) |
| `-o yaml`, `-o json` | The full objects, exactly as the API returns them |
| `-o name` | `kind.group/name`, one per line: ideal for pipelines |
| `-o jsonpath='…'` | Values picked with a JSONPath template |
| `-o custom-columns=H1:path,H2:path` | Your own table |
| `-o go-template='…'` | A Go template, for logic that JSONPath cannot do |
| `-o kyaml` | KYAML, a stricter YAML dialect that quotes every string and uses braces, so none of the pitfalls of [section 9](#9-yaml-for-kubernetes) can happen (introduced in 1.34) |

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get pods -l app=hello -o wide | head -2
NAME<any>READY   STATUS    RESTARTS   AGE<any>IP<any>NODE<any>NOMINATED NODE   READINESS GATES
hello-<any>   1/1     Running   0          <any>   <any>   <none>           <none>
$ kubectl get deployment hello -o name
deployment.apps/hello
$ kubectl get pods -l app=hello -o name | wc -l
3
$ kubectl get configmap settings -o json | head -8
{
    "apiVersion": "v1",
    "data": {
        "color": "blue"
    },
    "kind": "ConfigMap",
    "metadata": {
        "creationTimestamp": "<any>",
$ kubectl get configmap settings -o kyaml | head -6
---
{
  apiVersion: "v1",
  data: {
    color: "blue",
  },
```

### JSONPath

JSONPath templates are written in `{}`; anything outside braces is printed as is. `{.a.b}` walks fields, `[0]` indexes, `[*]` takes all elements, `{range}…{end}` loops, `[?(@.field=="x")]` filters, and `{"\n"}` prints a newline:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment hello -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
nginx:1.30-alpine
$ kubectl get nodes -o jsonpath='{.items[*].metadata.name}{"\n"}'
g01-control-plane g01-worker g01-worker2
$ kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels.tier}{"\n"}{end}'
g01-control-plane
g01-worker	frontend
g01-worker2	backend
$ kubectl get node g01-worker -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}{"\n"}'
True
$ kubectl get nodes -o jsonpath='{.items[?(@.metadata.labels.tier=="backend")].metadata.name}{"\n"}'
g01-worker2
$ kubectl get node g01-worker -o jsonpath='{.metadata.labels.kubernetes\.io/hostname}{"\n"}'
g01-worker
$ kubectl get pods -l app=hello -o jsonpath-as-json='{.items[*].spec.containers[0].name}'
[
    "web",
    "web",
    "web"
]
```

Two things trip people up: keys that contain dots must be escaped (`kubernetes\.io/hostname`), and the whole template should be in single quotes so the shell does not touch `{`, `$`, `"` or `\n`. `kubectl` uses its own JSONPath dialect; regular expressions are not supported. For anything more complex, pipe `-o json` into `jq`.

### custom-columns and sort-by

`custom-columns` builds a table from JSONPath expressions (without the braces). `--sort-by` sorts by any field, which is the easiest way to get stable output:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,TIER:.metadata.labels.tier,CPU:.status.capacity.cpu,RUNTIME:.status.nodeInfo.containerRuntimeVersion' --sort-by=.metadata.name
NAME                TIER       CPU   RUNTIME
g01-control-plane   <none>     <any>   containerd://2.3.4
g01-worker          frontend   <any>   containerd://2.3.4
g01-worker2         backend    <any>   containerd://2.3.4
$ kubectl get pods -A -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name' --sort-by=.metadata.namespace --no-headers | cut -c1-20 | sort -u
default
kube-system
local-path-storage
$ printf 'NAME            IMAGE\n.metadata.name  .spec.template.spec.containers[0].image\n' > columns.txt
$ cat columns.txt
NAME            IMAGE
.metadata.name  .spec.template.spec.containers[0].image
$ kubectl get deployments -o custom-columns-file=columns.txt
NAME    IMAGE
hello   nginx:1.30-alpine
```

Missing fields print `<none>`. `custom-columns-file` keeps a favourite table in a file.

### go-template

Go templates allow conditions and functions, at the cost of verbosity:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get nodes -o go-template='{{range .items}}{{.metadata.name}}{{if .metadata.labels.tier}} ({{.metadata.labels.tier}}){{end}}{{"\n"}}{{end}}'
g01-control-plane
g01-worker (frontend)
g01-worker2 (backend)
```

## 13. kubectl: changing the cluster

### Imperative commands, and using them to write YAML

`kubectl create`, `run`, `expose`, `scale`, `set`, `label` and friends change the cluster directly. They are fine for experiments and one-off fixes, but they leave no file behind. Their best use in real work is as **YAML generators**: add `--dry-run=client -o yaml` and they print the object instead of creating it:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create deployment web --image=nginx:1.30-alpine --replicas=2 --port=80 --dry-run=client -o yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: web
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  strategy: {}
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - image: nginx:1.30-alpine
        name: nginx
        ports:
        - containerPort: 80
        resources: {}
status: {}
$ kubectl create job once --image=busybox:1.37.0 --dry-run=client -o yaml -- echo hi | grep -A3 containers
      containers:
      - command:
        - echo
        - hi
$ kubectl create configmap app --from-literal=LOG_LEVEL=debug --dry-run=client -o yaml
apiVersion: v1
data:
  LOG_LEVEL: debug
kind: ConfigMap
metadata:
  name: app
```

Generators exist for deployments, jobs, cronjobs, configmaps, secrets, services, ingresses, namespaces, roles, rolebindings, quotas, serviceaccounts, priority classes and more (`kubectl create --help`). Delete the empty `status: {}`, `strategy: {}` and `resources: {}` lines and you have a clean starting manifest.

The common imperative commands, on a throwaway Deployment:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create deployment scratch --image=nginx:1.29-alpine
deployment.apps/scratch created
$ kubectl scale deployment scratch --replicas=2
deployment.apps/scratch scaled
$ kubectl set image deployment/scratch nginx=nginx:1.30-alpine
deployment.apps/scratch image updated
$ kubectl set env deployment/scratch MODE=demo
deployment.apps/scratch env updated
$ kubectl rollout status deployment/scratch --timeout=60s > /dev/null; kubectl get deployment scratch -o jsonpath='{.spec.replicas} {.spec.template.spec.containers[0].image} {.spec.template.spec.containers[0].env}{"\n"}'
2 nginx:1.30-alpine [{"name":"MODE","value":"demo"}]
$ kubectl run one-off --image=busybox:1.37.0 --restart=Never -- echo "a Pod that ran once"
pod/one-off created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/one-off --timeout=60s
pod/one-off condition met
$ kubectl logs one-off
a Pod that ran once
$ kubectl delete pod one-off
pod "one-off" deleted from default namespace
$ kubectl delete deployment scratch
deployment.apps "scratch" deleted from default namespace
```

`kubectl run` creates a single bare Pod; `--restart=Never` makes it run once instead of being restarted. Waiting for the `Succeeded` phase, reading the log and deleting the Pod is the robust way to run a one-off command in the cluster (a DNS lookup, a `curl`), and the later examples do exactly that in one line. The interactive shortcut is `kubectl run NAME --image=... --restart=Never --rm -i -- CMD`, which attaches to the Pod and deletes it at the end. It is handy at a terminal, but when the command finishes before `kubectl` manages to attach (or the node is slow to answer), it prints *couldn't attach to pod ... falling back to streaming logs* and may show the output twice, which happened while testing this guide.

### apply

`kubectl apply -f` is the declarative workhorse: it creates objects that do not exist and updates those that do, so the same command works on the first and the hundredth run. By default it is **client-side apply**: `kubectl` computes a patch from three inputs, the file, the live object, and the `kubectl.kubernetes.io/last-applied-configuration` annotation it stored last time. The annotation is what lets it notice that you *removed* a field from the file:

```yaml
# file: apply/web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
    stage: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.30-alpine
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f apply/web.yaml
deployment.apps/web created
$ kubectl apply -f apply/web.yaml
deployment.apps/web unchanged
$ kubectl label deployment web owner=alice
deployment.apps/web labeled
$ sed -i '/stage: dev/d' apply/web.yaml && kubectl apply -f apply/web.yaml
deployment.apps/web configured
$ kubectl get deployment web -o jsonpath='{.metadata.labels}{"\n"}'
{"app":"web","owner":"alice"}
```

`stage: dev` was removed from the file, and apply removed it from the cluster because it was in the last-applied annotation. `owner: alice` was never in the file, so apply leaves it alone. That three-way merge is the whole idea: apply manages *the fields in your file*, and leaves fields set by others in peace.

### delete

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create configmap temp-a --from-literal=x=1 && kubectl create configmap temp-b --from-literal=x=2 && kubectl label configmap temp-a temp-b purpose=temp
configmap/temp-a created
configmap/temp-b created
configmap/temp-a labeled
configmap/temp-b labeled
$ kubectl delete configmap -l purpose=temp
configmap "temp-a" deleted from default namespace
configmap "temp-b" deleted from default namespace
$ kubectl delete configmap temp-a --ignore-not-found
$ kubectl delete configmap temp-a
Error from server (NotFound): configmaps "temp-a" not found
```

Ways to choose what to delete: by name, `-f FILE` (everything in the manifest), `-l` selector, `--all` in a namespace. Options: `--ignore-not-found`, `--wait=false` (do not wait for finalizers), `--grace-period=N` (seconds for Pods to shut down; [guide 02](02-workloads.md)), `--cascade=background|foreground|orphan` ([section 23](#23-owner-references-and-garbage-collection)), and `--force --grace-period=0` which removes a Pod from the API immediately without waiting for the kubelet (dangerous for StatefulSets: two Pods with the same identity can run at once). `kubectl` 1.37 prints the namespace in its delete messages (`deleted from default namespace`), so you notice when you deleted in the wrong one.

`kubectl delete -i` (interactive) asks for confirmation for each object, a good habit on production clusters.

### edit

`kubectl edit` opens the live object in your editor (`KUBE_EDITOR`, then `EDITOR`, then `vi`) and applies the change when you save. Any program that edits a file works as an editor, which makes it scriptable:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ KUBE_EDITOR="sed -i 's/replicas: 2/replicas: 3/'" kubectl edit deployment web
deployment.apps/web edited
$ kubectl get deployment web -o jsonpath='{.spec.replicas}{"\n"}'
3
```

If what you save is invalid, `kubectl edit` reopens the file with the error at the top (or, if the editor fails, saves your version in a temporary file). `edit` changes are not in any manifest, so the next `apply` of the file undoes them: use it for investigating, not for real changes.

### patch

`kubectl patch` sends a partial change. There are three patch types:

| `--type` | Format | Lists are… |
|---|---|---|
| `strategic` (default) | A partial object | Merged by a key field (containers by `name`, ports by `containerPort`) where the API defines one |
| `merge` | JSON Merge Patch (RFC 7386): a partial object | Replaced completely |
| `json` | JSON Patch (RFC 6902): a list of operations (`add`, `remove`, `replace`, `test`, `move`, `copy`) | Addressed by index |

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl patch deployment web -p '{"spec":{"template":{"spec":{"containers":[{"name":"sidecar","image":"busybox:1.37.0","command":["sleep","3600"]}]}}}}'
deployment.apps/web patched
$ kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'
sidecar nginx
$ kubectl patch deployment web --type=merge -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.30-alpine"}]}}}}'
deployment.apps/web patched
$ kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'
nginx
$ kubectl patch deployment web --type=json -p '[{"op":"replace","path":"/spec/replicas","value":1},{"op":"add","path":"/metadata/labels/patched","value":"yes"}]'
deployment.apps/web patched
$ kubectl get deployment web -o jsonpath='{.spec.replicas} {.metadata.labels.patched}{"\n"}'
1 yes
$ kubectl patch deployment web --type=json -p '[{"op":"test","path":"/spec/replicas","value":5},{"op":"replace","path":"/spec/replicas","value":9}]'
The request is invalid: the server rejected our request due to an error in our request
```

- The **strategic** patch *added* a container to the list (at the front), because it merges the `containers` list by `name`.
- The **merge** patch *replaced* the whole list with the one-element list in the patch: the sidecar is gone.
- The **json** patch made two precise changes. Its `test` operation makes the patch conditional: the second patch failed because `replicas` was not 5, and nothing was changed.

Custom resources support only `merge` and `json`, because strategic merge needs metadata compiled into Kubernetes.

### replace

`kubectl replace -f` sends the whole object and overwrites everything (fields not in the file are reset). With `--force` it deletes and recreates the object, which is sometimes needed for fields that cannot be changed in place (a Deployment's selector, a Job's template). `apply` is almost always the better choice.

## 14. Server-side apply and field managers

Client-side apply has weaknesses: the merge logic lives in `kubectl` (other clients have to reimplement it), the `last-applied-configuration` annotation can be large (it is capped by the 256 KiB annotation limit), and two tools that apply the same object silently overwrite each other. **Server-side apply** (SSA, stable since 1.22) moves apply into the API server and tracks **who owns which field**:

- Every field of every object has zero or more **field managers**, recorded in `metadata.managedFields`.
- When you apply, you send your *complete intent* for the fields you care about. Fields you send become yours; fields you used to own and no longer send are removed.
- If you try to change a field that **another manager** owns, the request fails with a **conflict**, unless you force it, which transfers ownership to you.

```yaml
# file: ssa/app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ssa-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ssa-demo
  template:
    metadata:
      labels:
        app: ssa-demo
    spec:
      containers:
      - name: web
        image: nginx:1.30-alpine
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply --server-side -f ssa/app.yaml
deployment.apps/ssa-demo serverside-applied
$ kubectl rollout status deployment/ssa-demo --timeout=90s > /dev/null; echo ready
ready
$ kubectl get deployment ssa-demo --show-managed-fields -o jsonpath='{range .metadata.managedFields[*]}{.manager}{" "}{.operation}{" "}{.subresource}{"\n"}{end}'
kubectl Apply
kube-controller-manager Update status
$ kubectl get deployment ssa-demo --show-managed-fields -o jsonpath='{.metadata.managedFields[0].fieldsV1}' | head -c 120; echo
{"f:spec":{"f:replicas":{},"f:selector":{},"f:template":{"f:metadata":{"f:labels":{"f:app":{}}},"f:spec":{"f:containers"
```

Two managers: `kubectl` with operation `Apply` (your apply; the default field manager name of `kubectl apply --server-side` is `kubectl`) owns the spec fields you sent, and the controller manager owns `status`, through the status subresource. `fieldsV1` is the set of field paths, with `f:` for fields and `k:` for list items identified by key.

Now a second tool, say an autoscaler or another team's pipeline, applies its own opinion about `replicas` under its own manager name:

```yaml
# file: ssa/scale.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ssa-demo
spec:
  replicas: 5
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply --server-side --field-manager=team-b -f ssa/scale.yaml
error: Apply failed with 1 conflict: conflict with "kubectl": .spec.replicas
Please review the fields above--they currently have other managers. Here
are the ways you can resolve this warning:
* If you intend to manage all of these fields, please re-run the apply
  command with the `--force-conflicts` flag.
* If you do not intend to manage all of the fields, please edit your
  manifest to remove references to the fields that should keep their
  current managers.
* You may co-own fields by updating your manifest to match the existing
  value; in this case, you'll become the manager if the other manager(s)
  stop managing the field (remove it from their configuration).
See https://kubernetes.io/docs/reference/using-api/server-side-apply/#conflicts
$ kubectl apply --server-side --field-manager=team-b --force-conflicts -f ssa/scale.yaml
deployment.apps/ssa-demo serverside-applied
$ kubectl get deployment ssa-demo -o jsonpath='{.spec.replicas}{"\n"}'
5
$ kubectl get deployment ssa-demo --show-managed-fields -o jsonpath='{range .metadata.managedFields[*]}{.manager}: {.fieldsV1.f:spec}{"\n"}{end}' | cut -c1-60
kubectl: {"f:selector":{},"f:template":{"f:metadata":{"f:lab
team-b: {"f:replicas":{}}
kube-controller-manager:
```

The conflict stopped `team-b` from silently changing a field that `kubectl` manages. With `--force-conflicts`, `team-b` took ownership of `.spec.replicas`; `kubectl` keeps the rest. If the first manifest is applied again *without* `replicas`, it no longer fights over the field. This is exactly how you should combine a Deployment with a HorizontalPodAutoscaler: leave `replicas` out of the manifest and let the autoscaler own it ([guide 05](05-scheduling-resources-autoscaling.md)).

Guidelines:

- Use SSA (`kubectl apply --server-side`) for new work; controllers and operators use it through the client libraries ([guide 09](09-extending-kubernetes.md)). GitOps tools (Argo CD, Flux) support it.
- Give every tool its own `--field-manager` name so conflicts are reported between the right parties.
- In a CI pipeline that is *the* owner of the manifests, `--force-conflicts` is normal: the pipeline's version should win.
- Objects created with client-side apply can be switched to SSA by running `kubectl apply --server-side`; `kubectl` migrates the ownership automatically.
- Imperative commands also record managers: `kubectl scale` appears as `kubectl` with operation `Update` on the `scale` subresource, `kubectl edit` as `kubectl-edit`, `kubectl patch` as `kubectl-patch`.

## 15. Dry runs and diffs

Before changing a cluster, find out what will happen.

- `--dry-run=client` only builds the object in `kubectl`. Nothing is sent. It catches YAML errors, nothing else.
- `--dry-run=server` sends the request through the **whole** server pipeline (authentication, authorization, mutating admission, validation, validating admission policies and webhooks) but does not store the result. It catches everything a real request would, and shows defaults the server fills in.
- `kubectl diff -f` does a server-side dry run and shows the difference between the live object and the result, as a unified diff.

```yaml
# file: dry/bad-port.yaml
apiVersion: v1
kind: Service
metadata:
  name: bad-port
spec:
  selector:
    app: web
  ports:
  - port: 70000              # ports must be 1..65535
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f dry/bad-port.yaml --dry-run=client
service/bad-port created (dry run)
$ kubectl apply -f dry/bad-port.yaml --dry-run=server
The Service "bad-port" is invalid:
* spec.ports[0].port: Invalid value: 70000: must be between 1 and 65535, inclusive
* spec.ports[0].targetPort: Invalid value: 70000: must be between 1 and 65535, inclusive
$ kubectl create deployment dry --image=nginx:1.30-alpine --dry-run=server -o jsonpath='{.spec.strategy}{"\n"}{.spec.template.spec.containers[0].imagePullPolicy} {.spec.template.spec.restartPolicy} {.spec.template.spec.terminationGracePeriodSeconds}{"\n"}'
{"rollingUpdate":{"maxSurge":"25%","maxUnavailable":"25%"},"type":"RollingUpdate"}
IfNotPresent Always 30
```

The client dry run happily "created" an invalid Service; only the server knew the rule. The server dry run of a Deployment shows the **defaults** the API server adds (strategy, pull policy, restart policy, grace period); [guide 02](02-workloads.md) explains each one.

`kubectl diff` before an apply is the standard review step, in CI and by hand. Its exit code is 0 when nothing would change, 1 when something would, and greater than 1 on errors:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl diff -f hello/deployment.yaml; echo "exit $?"
exit 0
$ sed 's/replicas: 3/replicas: 4/; s/nginx:1.30-alpine/nginx:1.29-alpine/' hello/deployment.yaml > hello/deployment-v2.yaml
$ kubectl diff -f hello/deployment-v2.yaml | grep -E '^[-+] '; echo "exit ${PIPESTATUS[0]}"
-  generation: 3
+  generation: 4
-  replicas: 3
+  replicas: 4
-      - image: nginx:1.30-alpine
+      - image: nginx:1.29-alpine
exit 1
```

`KUBECTL_EXTERNAL_DIFF` chooses the diff program (for example `KUBECTL_EXTERNAL_DIFF="diff -u -N --color=always"` or `dyff`).

## 16. Discovering the API: api-resources, api-versions, explain

You never need to memorise the API: the cluster describes itself.

`kubectl api-resources` lists every resource type the cluster serves, built-in and custom, with its short names, group/version, whether it is namespaced, and its kind:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl api-resources --api-group=apps
NAME                  SHORTNAMES   APIVERSION   NAMESPACED   KIND
controllerrevisions                apps/v1      true         ControllerRevision
daemonsets            ds           apps/v1      true         DaemonSet
deployments           deploy       apps/v1      true         Deployment
replicasets           rs           apps/v1      true         ReplicaSet
statefulsets          sts          apps/v1      true         StatefulSet
$ kubectl api-resources --namespaced=false -o name | head -8
componentstatuses
namespaces
nodes
persistentvolumes
mutatingadmissionpolicies.admissionregistration.k8s.io
mutatingadmissionpolicybindings.admissionregistration.k8s.io
mutatingwebhookconfigurations.admissionregistration.k8s.io
validatingadmissionpolicies.admissionregistration.k8s.io
$ kubectl api-resources -o wide | grep -E '^(NAME|pods |deployments )'
NAME<any>SHORTNAMES<any>APIVERSION<any>NAMESPACED<any>KIND<any>VERBS<any>CATEGORIES
pods<any>po<any>v1<any>true<any>Pod<any>create,delete,deletecollection,get,list,patch,update,watch   all
deployments<any>deploy<any>apps/v1<any>true<any>Deployment<any>create,delete,deletecollection,get,list,patch,update,watch   all
$ kubectl api-resources --no-headers | wc -l
<any>
```

The `VERBS` column tells you what you can do with each resource (useful when writing RBAC rules, [guide 06](06-security.md)), and `CATEGORIES` explains `kubectl get all`: it means "every resource in the category `all`".

`kubectl api-versions` lists every `group/version` the server serves:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl api-versions | grep -E '^(v1|apps/v1|batch/v1|networking.k8s.io/v1|autoscaling/v2|coordination.k8s.io/v1|resource.k8s.io/v1)$'
apps/v1
autoscaling/v2
batch/v1
coordination.k8s.io/v1
networking.k8s.io/v1
resource.k8s.io/v1
v1
```

`kubectl explain` is the built-in API reference, generated from the cluster's OpenAPI schema (so it also works for custom resources). Give it a dotted field path:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl explain deployment.spec.replicas | grep -v '^ *$'
GROUP:      apps
KIND:       Deployment
VERSION:    v1
FIELD: replicas <integer>
DESCRIPTION:
    Number of desired pods. This is a pointer to distinguish between explicit
    zero and not specified. Defaults to 1.
$ kubectl explain pod.spec --recursive | grep -E '^  (containers|initContainers|restartPolicy|nodeSelector|terminationGracePeriodSeconds)\b'
  containers	<[]Container> -required-
  initContainers	<[]Container>
  nodeSelector	<map[string]string>
  restartPolicy	<string>
  terminationGracePeriodSeconds	<integer>
$ kubectl explain pod.spec.restartPolicy | sed -n '/DESCRIPTION/,$p'
DESCRIPTION:
    Restart policy for all containers within the pod. One of Always, OnFailure,
    Never. In some contexts, only a subset of those values may be permitted.
    Default to Always. More info:
    https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy
...
```

`--recursive` prints the whole tree of fields, which is the fastest way to find the name of a field you half remember. `--api-version=apps/v1` picks a version when several exist.

## 17. The raw API: get --raw, kubectl proxy and curl

`kubectl` is just an HTTP client. Seeing the requests it makes demystifies the API and helps when you write your own tools. `-v=6` logs each request with its URL and status code:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get deployment hello -v=6 2>&1 | grep -o 'verb="GET" url="[^"]*" status="[^"]*"' | sed 's/127.0.0.1:[0-9]*/<server>/'
verb="GET" url="https://<server>/apis/apps/v1/namespaces/default/deployments/hello" status="200 OK"
```

(`-v=8` also prints the request and response bodies.) `kubectl get --raw` sends a GET for any path, with your credentials, and prints the raw response:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get --raw /api/v1/namespaces/default/configmaps/settings | python3 -m json.tool | head -6
{
    "kind": "ConfigMap",
    "apiVersion": "v1",
    "metadata": {
        "name": "settings",
        "namespace": "default",
$ kubectl get --raw '/apis/apps/v1/namespaces/default/deployments?labelSelector=app%3Dhello' | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["kind"], [i["metadata"]["name"] for i in d["items"]])'
DeploymentList ['hello']
$ kubectl get --raw /apis/apps/v1/namespaces/default/deployments/hello/scale | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["kind"], d["spec"], d["status"]["selector"])'
Scale {'replicas': 3} app=hello
$ kubectl get --raw /api | python3 -m json.tool | head -4
{
    "kind": "APIVersions",
    "versions": [
        "v1"
```

Lists have kind `<Kind>List` and an `items` array, plus `metadata.resourceVersion` that a watch can start from. Query parameters include `labelSelector`, `fieldSelector`, `limit` and `continue` (pagination), `watch=true`, and `dryRun=All`.

### kubectl proxy

`kubectl proxy` starts a local HTTP server that forwards requests to the API server, adding your credentials. Any HTTP client (curl, a browser, a script) can then use the API without dealing with certificates:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl proxy --port=54011 > /dev/null &
$ curl -s http://127.0.0.1:54011/version | grep gitVersion
  "gitVersion": "v1.37.0",
$ curl -s http://127.0.0.1:54011/api/v1/namespaces/default/configmaps/settings | grep '"color"'
    "color": "blue"
$ curl -s -X POST -H 'Content-Type: application/json' http://127.0.0.1:54011/api/v1/namespaces/default/configmaps -d '{"apiVersion":"v1","kind":"ConfigMap","metadata":{"name":"from-curl"},"data":{"made":"with curl"}}' | grep -E '"(name|made)"'
    "name": "from-curl",
    "made": "with curl"
$ curl -s -X PATCH -H 'Content-Type: application/merge-patch+json' http://127.0.0.1:54011/api/v1/namespaces/default/configmaps/from-curl -d '{"data":{"patched":"yes"}}' | grep '"patched"'
    "patched": "yes"
$ curl -s -X PATCH -H 'Content-Type: application/apply-patch+yaml' 'http://127.0.0.1:54011/api/v1/namespaces/default/configmaps/from-curl?fieldManager=curl-demo' --data-binary $'apiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: from-curl\ndata:\n  applied: "by ssa"\n' | grep '"applied"'
    "applied": "by ssa",
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:54011/api/v1/namespaces/default/configmaps/does-not-exist
404
$ curl -s -X DELETE http://127.0.0.1:54011/api/v1/namespaces/default/configmaps/from-curl | grep '"status"'
  "status": "Success",
$ curl -s -N --max-time 3 'http://127.0.0.1:54011/api/v1/namespaces/default/configmaps?watch=true&fieldSelector=metadata.name%3Dsettings' | python3 -c 'import json,sys; [print(json.loads(l)["type"], json.loads(l)["object"]["metadata"]["name"]) for l in sys.stdin]'
ADDED settings
```

The REST mapping is direct: `POST` to a collection creates, `GET` reads, `PUT` replaces, `PATCH` patches (the `Content-Type` selects the patch type: `application/merge-patch+json`, `application/json-patch+json`, `application/strategic-merge-patch+json`, or `application/apply-patch+yaml` for server-side apply, which also needs `fieldManager`), and `DELETE` deletes. A watch is a long-running GET that streams one JSON event per line (`ADDED`, `MODIFIED`, `DELETED`, `BOOKMARK`); it is the mechanism every controller and every `kubectl get -w` uses.

`kubectl proxy` listens only on localhost and should never be exposed: anyone who can reach it has your permissions. Programs running *inside* the cluster do not need it: they use their ServiceAccount token, mounted in every Pod, and the `kubernetes.default.svc` Service ([guide 06](06-security.md), [guide 09](09-extending-kubernetes.md)).

## 18. kubectl plugins and krew

Any executable on your `PATH` named `kubectl-something` becomes the command `kubectl something` (for a subcommand with a dash, name the file with an underscore: `kubectl-foo_bar` runs as `kubectl foo-bar`). The plugin receives the remaining arguments and inherits the environment, so it can call `kubectl` itself with the user's context. Plugins are how the community extends `kubectl` without changing it:

```console
$ mkdir -p plugins && printf '#!/bin/sh\n# A kubectl plugin: any executable named kubectl-<name> on the PATH\necho "hello from a plugin, args: $*"\necho "current context: $(kubectl config current-context)"\n' > plugins/kubectl-hello
$ cat plugins/kubectl-hello
#!/bin/sh
# A kubectl plugin: any executable named kubectl-<name> on the PATH
echo "hello from a plugin, args: $*"
echo "current context: $(kubectl config current-context)"
$ chmod +x plugins/kubectl-hello
$ PATH="$PWD/plugins:$PATH" kubectl hello one two
hello from a plugin, args: one two
current context: kind-g01
$ PATH="$PWD/plugins:$PATH" kubectl plugin list 2>/dev/null | grep hello
<any>/plugins/kubectl-hello
```

**Krew** (<https://krew.sigs.k8s.io>) is the plugin manager for `kubectl`, itself a plugin, with an index of a few hundred plugins. It was not installed for this guide (it writes to `~/.krew` and needs to be added to your shell's `PATH`), so the commands below were not run:

```console
$ # skip-test
$ kubectl krew install ctx ns neat tree      # install plugins from the index
$ kubectl ctx                                # list/switch contexts (kubectx)
$ kubectl ns orders                          # switch the namespace of the current context (kubens)
$ kubectl get deploy hello -o yaml | kubectl neat   # strip managedFields, status and defaults
$ kubectl tree deployment hello              # show the owner-reference tree
$ kubectl krew upgrade                       # update all installed plugins
```

Popular plugins: `ctx`/`ns` (switch context and namespace), `neat` (clean YAML), `tree` (ownership trees), `stern` (tail logs from many Pods), `who-can` and `rbac-tool` (RBAC questions, [guide 06](06-security.md)), `node-shell` (a root shell on a node), `view-secret` (decode Secrets). Plugins run with your credentials, so install only ones you trust.

## 19. Namespaces

A **namespace** is a named scope for objects. Names must be unique within a namespace, not across namespaces, so two teams can both have a Deployment called `api`. Namespaces are also the unit for access control (RBAC RoleBindings, [guide 06](06-security.md)), quotas and default limits ([guide 05](05-scheduling-resources-autoscaling.md)), network policies ([guide 03](03-networking.md)) and Pod Security levels. They are **not** a hard security boundary on their own: Pods in different namespaces can talk to each other and may run on the same nodes, unless you add policies.

Every cluster starts with four:

| Namespace | Contents |
|---|---|
| `default` | Where objects go when you do not say otherwise. Fine for experiments; real apps should have their own. |
| `kube-system` | Components of the cluster itself: control plane Pods, kube-proxy, CNI, CoreDNS. Do not put apps here. |
| `kube-public` | Readable by everyone, even unauthenticated users. Holds the `cluster-info` ConfigMap used by `kubeadm join`. |
| `kube-node-lease` | One Lease per node: the kubelet heartbeats ([section 5](#5-the-control-plane-inspected)). |

(kind adds `local-path-storage` for its storage provisioner.)

```yaml
# file: ns/namespaces.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    team: a
---
apiVersion: v1
kind: Namespace
metadata:
  name: team-b
  labels:
    team: b
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f ns/namespaces.yaml
namespace/team-a created
namespace/team-b created
$ kubectl get namespaces -l team
NAME     STATUS   AGE
team-a   Active   <any>
team-b   Active   <any>
$ kubectl create configmap config --from-literal=owner=a -n team-a
configmap/config created
$ kubectl create configmap config --from-literal=owner=b -n team-b
configmap/config created
$ kubectl get configmaps -A --field-selector metadata.name=config -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,OWNER:.data.owner
NAMESPACE   NAME     OWNER
team-a      config   a
team-b      config   b
$ kubectl get configmap config
Error from server (NotFound): configmaps "config" not found
```

The same name in two namespaces is two different objects, and without `-n` you are looking in `default` (or in the namespace of your context).

### Namespaced and cluster-scoped resources

Not everything lives in a namespace. Nodes, PersistentVolumes, StorageClasses, Namespaces themselves, ClusterRoles, CustomResourceDefinitions and admission configurations are **cluster-scoped**:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl api-resources --namespaced=true --no-headers | wc -l
<any>
$ kubectl get nodes -n team-a --no-headers | wc -l
3
$ kubectl get namespace team-a -o jsonpath='{.metadata.namespace}{"<- empty\n"}'
<- empty
```

`-n` is silently ignored for cluster-scoped resources: you get the same three nodes in any namespace.

### Deleting a namespace deletes everything in it

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl delete namespace team-b
namespace "team-b" deleted
$ kubectl get configmap config -n team-b
Error from server (NotFound): namespaces "team-b" not found
$ kubectl get namespace team-b
Error from server (NotFound): namespaces "team-b" not found
```

Deletion is not instant: the namespace goes to `Terminating`, the namespace controller deletes every object in it, and the namespace disappears when its `kubernetes` finalizer is removed ([section 24](#24-finalizers)). A namespace stuck in `Terminating` almost always means some object inside has a finalizer that nobody removes, often because the controller that owned it (a CRD's operator) was uninstalled first. `kubectl delete` waits by default; add `--wait=false` to return immediately.

Namespaces also shape DNS: a Service `api` in namespace `team-a` is `api.team-a.svc.cluster.local`, and Pods in the same namespace can use just `api` ([guide 03](03-networking.md)).

## 20. Labels and selectors

**Labels** are key/value pairs on any object. They are how Kubernetes groups things: a Service finds its Pods by label, a Deployment finds its ReplicaSets and Pods by label, the scheduler matches nodes by label, `kubectl` filters by label. There is no fixed hierarchy: you can slice the same objects by application, tier, environment, team or version at the same time.

Syntax rules:

- **Key**: an optional **prefix** (a DNS subdomain, at most 253 characters, followed by `/`) and a **name** (at most 63 characters: alphanumerics, `-`, `_`, `.`, starting and ending with an alphanumeric). Prefixes `kubernetes.io/` and `k8s.io/` are reserved for Kubernetes.
- **Value**: at most 63 characters, same character set, may be empty. Always a string (see the YAML pitfall in [section 9](#9-yaml-for-kubernetes)).

The **recommended labels**, which tools such as Helm, dashboards and cost tools understand:

| Label | Example | Meaning |
|---|---|---|
| `app.kubernetes.io/name` | `orders-api` | The application |
| `app.kubernetes.io/instance` | `orders-api-prod` | This installation of it |
| `app.kubernetes.io/version` | `1.4.2` | Its version |
| `app.kubernetes.io/component` | `api`, `worker`, `database` | Its role in the architecture |
| `app.kubernetes.io/part-of` | `orders` | The larger system |
| `app.kubernetes.io/managed-by` | `helm`, `kustomize` | The tool that manages it |

Plus well-known labels that Kubernetes itself sets, such as `kubernetes.io/hostname`, `kubernetes.io/os`, `kubernetes.io/arch`, `topology.kubernetes.io/zone` and `node-role.kubernetes.io/control-plane` on nodes, and `pod-template-hash` on Pods of a Deployment.

### Selectors

**Equality-based** selectors use `=` (or `==`) and `!=`. **Set-based** selectors use `in`, `notin`, a bare key ("has this label") and `!key` ("does not have it"). A comma means AND; there is no OR across different keys.

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get nodes -l tier=frontend -o name
node/g01-worker
$ kubectl get nodes -l 'tier in (frontend,backend)' -o name
node/g01-worker
node/g01-worker2
$ kubectl get nodes -l '!tier' -o name
node/g01-control-plane
$ kubectl get nodes -l 'tier,tier!=frontend' -o name
node/g01-worker2
$ kubectl get nodes -l 'kubernetes.io/os=linux,node-role.kubernetes.io/control-plane' -o name
node/g01-control-plane
$ kubectl get nodes -l 'tier notin (frontend)' -o name
node/g01-control-plane
node/g01-worker2
```

Note the last one: `notin` also matches objects that do not have the key at all. Add the bare key (`tier,tier notin (frontend)`) if you want only labelled ones.

In manifests, newer resources (Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, NetworkPolicies, affinity rules) take a structured selector with `matchLabels` and `matchExpressions` (operators `In`, `NotIn`, `Exists`, `DoesNotExist`); both parts are ANDed:

```yaml
selector:
  matchLabels:
    app.kubernetes.io/name: orders-api
  matchExpressions:
  - {key: environment, operator: In, values: [staging, production]}
  - {key: canary, operator: DoesNotExist}
```

Older resources (Services, ReplicationControllers) and `nodeSelector` accept only a plain map, which means equality and AND.

### Labels in action: placing a Pod on a node

The kind configuration in [section 4](#4-your-first-cluster-with-kind) gave the workers a `tier` label. A Pod's `nodeSelector` restricts it to nodes with matching labels:

```yaml
# file: labels/backend-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: on-backend
  labels:
    app.kubernetes.io/name: demo
    app.kubernetes.io/component: backend
spec:
  nodeSelector:
    tier: backend
  containers:
  - name: main
    image: busybox:1.37.0
    command: ["sleep", "3600"]
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f labels/backend-pod.yaml
pod/on-backend created
$ kubectl wait --for=condition=Ready pod/on-backend --timeout=60s
pod/on-backend condition met
$ kubectl get pod on-backend -o jsonpath='{.spec.nodeName}{"\n"}'
g01-worker2
```

Scheduling with labels, affinity, taints and topology spread is [guide 05](05-scheduling-resources-autoscaling.md).

### Changing labels

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl label pod on-backend environment=dev
pod/on-backend labeled
$ kubectl label pod on-backend environment=prod
error: 'environment' already has a value (dev), and --overwrite is false
$ kubectl label pod on-backend environment=prod --overwrite
pod/on-backend labeled
$ kubectl label pod on-backend environment-
pod/on-backend unlabeled
$ kubectl get pod on-backend --show-labels --no-headers | awk '{print $NF}'
app.kubernetes.io/component=backend,app.kubernetes.io/name=demo
```

`key-` removes a label, and changing an existing value needs `--overwrite`, a small safety net.

### Labels are live: taking a Pod out of a ReplicaSet

Because ownership is decided by labels, changing a Pod's labels changes who owns it. This is a real debugging technique: take a misbehaving Pod **out of rotation** by relabelling it. Its ReplicaSet no longer counts it (and creates a replacement), a Service no longer sends it traffic, but the Pod keeps running so you can investigate it:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ SICK=$(kubectl get pods -l app=hello -o jsonpath='{.items[0].metadata.name}'); echo $SICK > sick.txt; kubectl label pod $SICK app=quarantine --overwrite
pod/hello-<any> labeled
$ kubectl wait --for=condition=Available deployment/hello --timeout=60s
deployment.apps/hello condition met
$ kubectl get pods -l app=hello --no-headers | wc -l
3
$ kubectl get pod $(cat sick.txt) -o jsonpath='{.metadata.labels.app} owners={.metadata.ownerReferences}{"\n"}'
quarantine owners=
$ kubectl delete pod $(cat sick.txt) --wait=false
pod "hello-<any>" deleted from default namespace
```

The ReplicaSet created a fourth Pod to get back to three with `app=hello`, and **released** the relabelled Pod: it removed its owner reference, so deleting the Deployment later will not delete it. (The opposite also happens: a ReplicaSet **adopts** an ownerless Pod whose labels match its selector. Never create bare Pods with labels that match a controller's selector.)

## 21. Annotations

**Annotations** are also key/value pairs in `metadata`, with the same key syntax, but they are **not** used for selection. Values can be any string (long, multi-line, JSON), with a total limit of 256 KiB per object. They carry information for tools and people:

- **Build and ownership info**: Git commit, CI build URL, owning team, on-call contact.
- **Configuration for controllers**: ingress controllers, service meshes, Prometheus scraping, cloud load balancers and cert-manager all read annotations (for example `service.beta.kubernetes.io/aws-load-balancer-type` on a Service).
- **State that Kubernetes itself keeps**: `kubectl.kubernetes.io/last-applied-configuration` (client-side apply), `deployment.kubernetes.io/revision` (rollouts), `kubernetes.io/change-cause` (shown by `rollout history`), `kubectl.kubernetes.io/restartedAt` (set by `kubectl rollout restart`), `kubectl.kubernetes.io/default-container` (which container `kubectl logs/exec` pick).

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl annotate deployment hello team.example.com/owner='orders team <orders@example.com>' kubernetes.io/change-cause='first version'
deployment.apps/hello annotated
$ kubectl get deployment hello -o jsonpath='{.metadata.annotations.team\.example\.com/owner}{"\n"}'
orders team <orders@example.com>
$ kubectl rollout restart deployment/hello
deployment.apps/hello restarted
$ kubectl rollout status deployment/hello --timeout=90s > /dev/null; kubectl get deployment hello -o jsonpath='{.spec.template.metadata.annotations}{"\n"}'
{"kubectl.kubernetes.io/restartedAt":"<any>"}
$ kubectl rollout history deployment/hello
deployment.apps/hello
REVISION  CHANGE-CAUSE
1         first version
2         first version
```

`kubectl rollout restart` works by changing an annotation in the **Pod template**: any change to the template makes the Deployment roll out new Pods, and an annotation is a change that does nothing else. Note how the `change-cause` annotation on the Deployment was copied into both revisions: it is recorded per revision when the revision is created, so set it together with the change it describes. [Guide 02](02-workloads.md) covers rollouts.

Rule of thumb: if you will ever **select** on it, make it a label; otherwise make it an annotation.

## 22. Field selectors

**Field selectors** filter by the value of object fields instead of labels. Only a few fields per resource are supported (they are indexed in the API server): `metadata.name` and `metadata.namespace` for every resource, plus specific ones like `spec.nodeName`, `status.phase`, `spec.restartPolicy`, `spec.serviceAccountName` and `status.podIP` for Pods, `spec.unschedulable` for Nodes, `type` for Secrets, `involvedObject.*`, `reason` and `type` for Events. Operators are `=`, `==` and `!=`; commas mean AND.

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get pods -A --field-selector spec.nodeName=g01-worker2 -l k8s-app=kube-proxy -o name
pod/kube-proxy-<any>
$ kubectl get pods -A --field-selector status.phase!=Running,status.phase!=Succeeded
No resources found
$ kubectl get pods --field-selector spec.nodeName=g01-worker2 -l app.kubernetes.io/name=demo -o name
pod/on-backend
$ kubectl get pods --field-selector spec.containers.image=busybox:1.37.0
Error from server (BadRequest): Unable to find "/v1, Resource=pods" that match label selector "", field selector "spec.containers.image=busybox:1.37.0": field label not supported: spec.containers.image
$ kubectl get events -A --field-selector type=Warning,involvedObject.kind=Pod -o name 2>/dev/null | wc -l
<any>
```

- "Every Pod on this node" (`spec.nodeName=`) is the classic use, for example before draining a node; here it is combined with a label selector to find the kube-proxy Pod of one node.
- "Everything not Running" quickly finds stuck Pods.
- Fields that are not supported give a clear error. For anything else, fetch JSON and filter with JSONPath or `jq`.
- Custom resources can declare their own selectable fields (`selectableFields` in the CRD, [guide 09](09-extending-kubernetes.md)).

## 23. Owner references and garbage collection

Objects created by controllers point to their creator with `metadata.ownerReferences`. The **garbage collector** (a controller in the controller manager) deletes objects whose owners are gone. That is why deleting a Deployment deletes its ReplicaSets and their Pods.

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get pods -l app=hello -o jsonpath='{.items[0].metadata.ownerReferences[0]}' | python3 -m json.tool
{
    "apiVersion": "apps/v1",
    "blockOwnerDeletion": true,
    "controller": true,
    "kind": "ReplicaSet",
    "name": "hello-<any>",
    "uid": "<any>"
}
$ RS=$(kubectl get pods -l app=hello -o jsonpath='{.items[0].metadata.ownerReferences[0].name}'); kubectl get rs $RS -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}{"\n"}'
Deployment/hello
```

- `uid` ties the reference to one *incarnation* of the owner: a new object with the same name is not the owner.
- `controller: true` marks the managing controller; an object can have several owners but only one controller.
- `blockOwnerDeletion: true` makes a *foreground* deletion of the owner wait for this object.
- Owners must be in the same namespace as their dependents, or cluster-scoped.

### Cascading deletion: background, foreground, orphan

`kubectl delete --cascade=` chooses what happens to dependents:

| Mode | Behaviour |
|---|---|
| `background` (default) | The owner is deleted at once; the garbage collector deletes dependents afterwards. |
| `foreground` | The owner gets a `deletionTimestamp` and the `foregroundDeletion` finalizer; dependents with `blockOwnerDeletion` are deleted first; then the owner disappears. |
| `orphan` | The owner is deleted; dependents are kept, and their owner references are removed. |

Orphaning is useful to change something about a controller that cannot be updated in place, without restarting its Pods. Delete the Deployment but keep the ReplicaSet and Pods, then re-create the Deployment: it **adopts** the existing ReplicaSet because labels and template match, and the running Pod is kept. (The commands select the *current* ReplicaSet by its `pod-template-hash` label, and list Pods with a Go template that skips Pods with a `deletionTimestamp`, because Pods from the scale-down and patches above may still be terminating. A terminating Pod is still listed by `kubectl get pods`, first as `Terminating`, and after its containers stopped as `Completed` or `Error` until the kubelet has finished.)

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get rs -l app=web -o jsonpath='{.items[?(@.spec.replicas>0)].metadata.labels.pod-template-hash}' > web-hash.txt; kubectl get pods -l app=web,pod-template-hash=$(cat web-hash.txt) -o go-template='{{range .items}}{{if not .metadata.deletionTimestamp}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | tee web-pods-before.txt | wc -l
1
$ kubectl delete deployment web --cascade=orphan
deployment.apps "web" deleted from default namespace
$ kubectl get rs -l app=web,pod-template-hash=$(cat web-hash.txt) -o jsonpath='{.items[0].metadata.ownerReferences}{"<- no owner\n"}'
<- no owner
$ kubectl get pods -l app=web,pod-template-hash=$(cat web-hash.txt) -o go-template='{{range .items}}{{if not .metadata.deletionTimestamp}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | diff - web-pods-before.txt && echo "same Pod, still running"
same Pod, still running
$ kubectl apply -f apply/web.yaml
deployment.apps/web created
$ kubectl rollout status deployment/web --timeout=60s > /dev/null; kubectl get rs -l app=web,pod-template-hash=$(cat web-hash.txt) -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name} replicas={.items[0].spec.replicas}{"\n"}'
Deployment/web replicas=2
$ kubectl get pods -l app=web -o go-template='{{range .items}}{{if not .metadata.deletionTimestamp}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | grep -c -f web-pods-before.txt
1
$ kubectl delete deployment web --cascade=foreground
deployment.apps "web" deleted from default namespace
$ kubectl get rs,pods -l app=web
No resources found in default namespace.
```

The re-created Deployment took over the orphaned ReplicaSet (it is again `Deployment/web`, now scaled to the file's 2 replicas) and the original Pod is still among its Pods. With `--cascade=foreground`, `kubectl delete` returned only after the ReplicaSets and Pods were gone.

### Owner references on your own objects

Any object can own any other. A common use: an operator makes its custom resource the owner of everything it creates, so deleting the custom resource cleans everything up ([guide 09](09-extending-kubernetes.md)). Here, a ConfigMap owns another one:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl create configmap parent --from-literal=role=parent
configmap/parent created
$ PUID=$(kubectl get configmap parent -o jsonpath='{.metadata.uid}'); kubectl create configmap child --from-literal=role=child --dry-run=client -o json | python3 -c "import json,sys; o=json.load(sys.stdin); o['metadata']['ownerReferences']=[{'apiVersion':'v1','kind':'ConfigMap','name':'parent','uid':'$PUID'}]; print(json.dumps(o))" | kubectl apply -f -
configmap/child created
$ kubectl delete configmap parent
configmap "parent" deleted from default namespace
$ kubectl wait --for=delete configmap/child --timeout=30s > /dev/null; echo "child is gone"
child is gone
$ kubectl get configmap child
Error from server (NotFound): configmaps "child" not found
```

The garbage collector noticed that `child`'s owner no longer exists and deleted it within a moment. `kubectl wait --for=delete` waits for that.

## 24. Finalizers

A **finalizer** is a string in `metadata.finalizers` that tells the API server: *do not remove this object yet; someone has cleanup to do*. Deleting an object with finalizers only sets `metadata.deletionTimestamp`. The object stays until every finalizer has been removed, by the controllers that put them there. Then it disappears.

Finalizers you will meet:

| Finalizer | Set by | Waits for |
|---|---|---|
| `kubernetes` (in `spec.finalizers` of a Namespace) | namespace controller | All objects in the namespace to be deleted |
| `kubernetes.io/pvc-protection` | PVC protection controller | No Pod using the PersistentVolumeClaim |
| `kubernetes.io/pv-protection` | PV protection controller | The volume to be unbound |
| `foregroundDeletion` | API server on `--cascade=foreground` | Dependents with `blockOwnerDeletion` to be deleted |
| `batch.kubernetes.io/job-tracking` | Job controller | The Job to have counted the Pod's result |
| `service.kubernetes.io/load-balancer-cleanup` | cloud controller manager | The cloud load balancer to be deleted |
| `example.com/...` | your operator | Your cleanup of external resources ([guide 09](09-extending-kubernetes.md)) |

Watch one work by playing the controller yourself:

```yaml
# file: finalizers/protected.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: protected
  finalizers:
  - example.com/backup-first      # "do not delete until a backup was taken"
data:
  important: "yes"
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f finalizers/protected.yaml
configmap/protected created
$ kubectl delete configmap protected --wait=false
configmap "protected" deleted from default namespace
$ kubectl get configmap protected -o jsonpath='deletionTimestamp={.metadata.deletionTimestamp} finalizers={.metadata.finalizers}{"\n"}'
deletionTimestamp=<any> finalizers=["example.com/backup-first"]
$ kubectl label configmap protected still=writable
configmap/protected labeled
$ kubectl patch configmap protected --type=merge -p '{"metadata":{"finalizers":["example.com/backup-first","example.com/one-more"]}}'
The ConfigMap "protected" is invalid: metadata.finalizers: Forbidden: no new finalizers can be added if the object is being deleted, found new finalizers []string{"example.com/one-more"}
$ kubectl patch configmap protected --type=json -p '[{"op":"remove","path":"/metadata/finalizers"}]'
configmap/protected patched
$ kubectl get configmap protected
Error from server (NotFound): configmaps "protected" not found
```

"Deleted" printed, yet the object was still there with a `deletionTimestamp` until the finalizer was removed. While it waits, the object can still be updated (the label went through), but no **new** finalizers may be added, and the deletion cannot be cancelled. Without `--wait=false`, `kubectl delete` would have waited forever.

Removing finalizers by hand is the standard fix for objects stuck in `Terminating`, but think first: the finalizer exists because some cleanup did not happen (a cloud load balancer not deleted, a volume still attached, a backup not taken). Removing it skips that cleanup.

## 25. Local clusters compared

You need a cluster to learn and to test manifests, and it should start in a minute and cost nothing. The main options, all CNCF-conformant Kubernetes:

| Tool | How nodes run | Multi-node | Start time | Strengths | Weaknesses |
|---|---|---|---|---|---|
| **kind** | Docker (or Podman) containers, kubeadm inside | Yes, also several control planes | ~30–60 s | Upstream Kubernetes exactly; config file; ideal for CI; used to test Kubernetes itself | No LoadBalancer out of the box; images must be loaded or pulled per node |
| **minikube** | A VM (KVM, Hyper-V, VirtualBox, QEMU) or a container (Docker/Podman driver) | Yes (`--nodes`) | ~1–2 min | Add-ons (`minikube addons enable ingress`), `minikube tunnel`, `minikube service`, GPU support, many drivers | Heavier; the VM driver needs virtualisation |
| **k3d** | Docker containers running **k3s** | Yes | ~20 s | Very fast and light; built-in registry and load balancer | k3s, not upstream: SQLite instead of etcd by default, Traefik and a service load balancer pre-installed, some components merged |
| **k3s** (alone) | A single binary on a Linux machine or VM | Yes | seconds | Production-capable on edge devices and small servers | Same differences as above; needs a Linux host |
| **Docker Desktop** | A built-in single node (kubeadm) or, in recent versions, several nodes (kind-based) | Depends on mode | ~1 min | One checkbox on macOS and Windows | Tied to Docker Desktop's licence and release cycle |
| **Rancher Desktop**, **Podman Desktop**, **OrbStack** | k3s (Rancher), kind (Podman Desktop), a light VM (OrbStack, macOS) | Varies | ~1 min | Desktop apps with a GUI, free | Less control over versions |
| **MicroK8s** | Snap package on Linux | Yes | ~1 min | Add-ons, used on Ubuntu servers | Snap-based; Linux only |

This series uses **kind** throughout: it runs upstream Kubernetes 1.37 with kubeadm, so what you see (static Pods, certificates, kube-proxy, leases) is what you will see on real clusters, and every guide can create its own cluster from a small file.

The commands for the other tools, for reference. They were **not run** for this guide (only kind is installed on the test machine):

```console
$ # skip-test
$ minikube start --kubernetes-version=v1.37.0 --nodes=3 --driver=docker
$ minikube addons enable ingress
$ minikube service web --url           # a URL for a NodePort Service
$ minikube image load orders-api:guide # like kind load
$ minikube delete

$ k3d cluster create demo --agents 2 -p "8080:80@loadbalancer"
$ k3d image import orders-api:guide -c demo
$ k3d cluster delete demo

$ curl -sfL https://get.k3s.io | sh -  # k3s on a Linux server; kubeconfig in /etc/rancher/k3s/k3s.yaml
```

### kind configuration in depth

The kind config file can change almost everything about the cluster. A reference of the most useful fields (not a cluster this guide creates; the parts that are used below were run):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: dev
featureGates:                       # Kubernetes feature gates for all components
  ContainerStopSignals: true
runtimeConfig:                      # enable extra API versions
  "resource.k8s.io/v1beta2": true
networking:
  ipFamily: ipv4                    # ipv4, ipv6 or dual
  apiServerAddress: 127.0.0.1       # where the API server is published on the host
  apiServerPort: 6443               # fixed port instead of a random one
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/16
  disableDefaultCNI: true           # install Calico or Cilium yourself (guide 03 and 06)
  kubeProxyMode: nftables           # iptables (default), nftables, ipvs, or none
containerdConfigPatches:            # e.g. a local registry mirror
- |-
  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"
nodes:
- role: control-plane
  image: kindest/node:v1.37.0       # pin the Kubernetes version
  extraPortMappings:                # host port -> node port (for NodePort Services or an ingress)
  - containerPort: 30080
    hostPort: 8080
    listenAddress: 127.0.0.1
  extraMounts:                      # host directory -> node directory
  - hostPath: ./data
    containerPath: /data
  kubeadmConfigPatches:             # patch kubeadm's configuration
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
- role: control-plane               # three control planes = HA control plane (guide 10)
- role: worker
  labels: {tier: frontend}
```

To see that the configuration really changes the cluster, create a second, one-node cluster with the nftables proxy mode, an alpha feature gate, and a port mapping that publishes a NodePort on your machine:

```yaml
# file: kind-g01-nft.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g01-nft
featureGates:
  ContainerStopSignals: true         # alpha in 1.37, off by default
networking:
  kubeProxyMode: nftables
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 30080              # the NodePort used below
    hostPort: 54012
    listenAddress: 127.0.0.1
```

```console
$ kind create cluster --config kind-g01-nft.yaml --wait 120s > /dev/null 2>&1; echo "exit $?"
exit 0
$ kubectl config use-context kind-g01-nft
Switched to context "kind-g01-nft".
$ kubectl get configmap kube-proxy -n kube-system -o jsonpath='{.data.config\.conf}' | grep '^mode:'
mode: nftables
$ kubectl get --raw /metrics | grep 'kubernetes_feature_enabled{name="ContainerStopSignals"'
kubernetes_feature_enabled{name="ContainerStopSignals",stage="ALPHA"} 1
$ docker exec g01-nft-control-plane nft list tables | sort
table inet kindnet-network-policies
table ip kube-proxy
table ip6 kube-proxy
```

kube-proxy now programs nftables tables instead of iptables chains (the `kindnet-network-policies` table belongs to kindnet's NetworkPolicy support), and the alpha gate is on. The port mapping makes `127.0.0.1:54012` on your machine reach port 30080 of the node container, so a NodePort Service ([guide 03](03-networking.md)) on that port is reachable with plain `curl`:

```yaml
# file: nft/whoami.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami
spec:
  replicas: 1
  selector:
    matchLabels: {app: whoami}
  template:
    metadata:
      labels: {app: whoami}
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.11.0
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  type: NodePort
  selector: {app: whoami}
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

```console
$ docker save --platform linux/amd64 -o whoami.tar traefik/whoami:v1.11.0 && kind load image-archive whoami.tar --name g01-nft && rm whoami.tar
$ kubectl config use-context kind-g01-nft
Switched to context "kind-g01-nft".
$ kubectl apply -f nft/whoami.yaml
deployment.apps/whoami created
service/whoami created
$ kubectl rollout status deployment/whoami --timeout=90s
...
deployment "whoami" successfully rolled out
$ curl -s http://127.0.0.1:54012/ | grep -E '^(Hostname|GET)'
Hostname: whoami-<any>
GET / HTTP/1.1
$ kind delete cluster --name g01-nft
Deleting cluster "g01-nft" ...
Deleted nodes: ["g01-nft-control-plane"]
```

`extraPortMappings` can only be set when the cluster is created; plan the ports you need (an ingress controller usually wants 80 and 443). Deleting a kind cluster also removes its kubeconfig entry.

## 26. Managed versus self-hosted clusters

In production you choose between running the control plane yourself and renting it.

**Managed Kubernetes** (Amazon EKS, Azure AKS, Google GKE, DigitalOcean DOKS, Linode LKE, OVHcloud, Scaleway, IBM, Oracle OKE, and others): the provider runs and upgrades the API server, etcd, the scheduler and the controllers, usually across availability zones, with an SLA. You get an endpoint and credentials, and you manage the **worker nodes** (or let the provider manage them too: GKE Autopilot, EKS Auto Mode and AKS Automatic hide nodes almost entirely).

**Self-hosted** means installing the control plane yourself, with `kubeadm` (the upstream tool kind uses), or with a distribution: Red Hat **OpenShift**, SUSE **RKE2** and **k3s**, **Talos Linux** (an immutable OS just for Kubernetes), Canonical **Charmed Kubernetes**/**MicroK8s**, VMware **vSphere Kubernetes Service**, or tools such as Kubespray and Cluster API.

| Concern | Managed | Self-hosted |
|---|---|---|
| Control plane availability, etcd backups | Provider | You ([guide 10](10-production-operations.md)) |
| Kubernetes upgrades | One click or command; you still upgrade nodes and test your apps | You run every step |
| Cloud integration (load balancers, disks, IAM) | Built in | You install the cloud controller manager and CSI drivers |
| Cost | A fee per cluster per hour (or free control plane), plus nodes | Only machines, but people's time |
| Control | Limited: no access to control plane flags, admission plugins chosen by the provider | Full |
| Where it runs | Provider's cloud (or its on-premises edition: EKS Anywhere, AKS on Azure Local, GKE on-prem/Google Distributed Cloud) | Anywhere: bare metal, VMs, edge, air-gapped |

Most teams should start with a managed service and spend their effort on their applications. Self-hosting makes sense on premises, at the edge, in air-gapped environments, when regulations require it, or at a scale where a platform team pays for itself. [Guide 10](10-production-operations.md) compares EKS, AKS and GKE in detail and walks through kubeadm. None of the cloud commands were run for this series, because they need cloud accounts.

## 27. A first application, end to end

Time to put the pieces together: a namespace, a Deployment, a Service, a check from inside the cluster, a look from outside, scaling, an update and a rollback. The application is `hashicorp/http-echo`, a tiny web server that answers every request with a fixed text. The text includes the Pod's name, injected with the downward API ([guide 04](04-configuration-and-storage.md)), so we can see which Pod answered.

```yaml
# file: greeter/app.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: greeter
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: greeter
  namespace: greeter
  labels:
    app.kubernetes.io/name: greeter
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: greeter
  template:
    metadata:
      labels:
        app.kubernetes.io/name: greeter
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:1.0.0
        args:
        - -listen=:5678
        - -text=v1 from $(POD_NAME)     # $(VAR) is expanded by Kubernetes, not by a shell
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        ports:
        - name: http
          containerPort: 5678
        readinessProbe:                 # only send traffic when the server answers
          httpGet:
            path: /
            port: http
---
apiVersion: v1
kind: Service
metadata:
  name: greeter
  namespace: greeter
spec:
  selector:
    app.kubernetes.io/name: greeter     # the Pods behind the Service
  ports:
  - name: http
    port: 80                            # the Service's port
    targetPort: http                    # the container's named port
```

Validate on the server, then apply and wait:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f greeter/app.yaml --dry-run=server
namespace/greeter created (server dry run)
Error from server (NotFound): error when creating "greeter/app.yaml": namespaces "greeter" not found
Error from server (NotFound): error when creating "greeter/app.yaml": namespaces "greeter" not found
$ kubectl apply -f greeter/app.yaml
namespace/greeter created
deployment.apps/greeter created
service/greeter created
$ kubectl rollout status deployment/greeter -n greeter --timeout=120s
...
deployment "greeter" successfully rolled out
$ kubectl get all -n greeter
NAME<any>READY   STATUS    RESTARTS   AGE
pod/greeter-<any>   1/1     Running   0          <any>
pod/greeter-<any>   1/1     Running   0          <any>
pod/greeter-<any>   1/1     Running   0          <any>

NAME<any>TYPE        CLUSTER-IP<any>EXTERNAL-IP   PORT(S)   AGE
service/greeter   ClusterIP   <any>   <none>        80/TCP    <any>

NAME<any>READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/greeter   3/3     3            3           <any>

NAME<any>DESIRED   CURRENT   READY   AGE
replicaset.apps/greeter-<any>   3         3         3       <any>
```

The server dry run shows a real limitation: a dry-run namespace is not stored, so objects *in* it cannot be checked in the same run. Dry-run the namespace first, or create it for real.

The Service has a stable virtual IP and a DNS name. From a temporary Pod inside the cluster, 30 requests are spread over the three Pods:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl get endpointslices -n greeter -l kubernetes.io/service-name=greeter -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name} ready={.conditions.ready}{"\n"}{end}' | sed 's/greeter-[a-z0-9]*-[a-z0-9]*/greeter-POD/'
greeter-POD ready=true
greeter-POD ready=true
greeter-POD ready=true
$ { kubectl run client -n greeter --image=busybox:1.37.0 --restart=Never -- sh -c 'sleep 2; for i in $(seq 30); do wget -qO- http://greeter.greeter.svc.cluster.local; done' > /dev/null && kubectl wait -n greeter --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=90s > /dev/null && kubectl logs -n greeter client; kubectl delete pod -n greeter client > /dev/null; } > answers.txt; sort -u answers.txt | wc -l; cut -d' ' -f1-2 answers.txt | sort -u
3
v1 from
```

Three different Pods answered. From your own machine, `kubectl port-forward` reaches the Service (one Pod of it):

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl port-forward -n greeter service/greeter 54013:80 > /dev/null &
$ curl -s http://127.0.0.1:54013/
v1 from greeter-<any>
```

Scale up and down; the Service follows automatically because it selects by label:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl scale deployment greeter -n greeter --replicas=5
deployment.apps/greeter scaled
$ kubectl rollout status deployment/greeter -n greeter --timeout=60s > /dev/null; kubectl get endpointslices -n greeter -l kubernetes.io/service-name=greeter -o jsonpath='{range .items[*].endpoints[*]}{.conditions.ready}{"\n"}{end}' | grep -c true
5
$ kubectl scale deployment greeter -n greeter --replicas=3
deployment.apps/greeter scaled
```

Release version 2: change the text in a copy of the manifest and apply it. The Deployment replaces the Pods gradually (a *rolling update*); `rollout undo` goes back:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ sed 's/-text=v1 from/-text=v2 from/' greeter/app.yaml > greeter/app-v2.yaml
$ kubectl diff -f greeter/app-v2.yaml | grep -E '^[-+] +- -text'
-        - -text=v1 from $(POD_NAME)
+        - -text=v2 from $(POD_NAME)
$ kubectl apply -f greeter/app-v2.yaml
namespace/greeter unchanged
deployment.apps/greeter configured
service/greeter unchanged
$ kubectl rollout status deployment/greeter -n greeter --timeout=120s > /dev/null; { kubectl run client -n greeter --image=busybox:1.37.0 --restart=Never -- sh -c 'sleep 2; wget -qO- http://greeter' > /dev/null && kubectl wait -n greeter --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=90s > /dev/null && kubectl logs -n greeter client; kubectl delete pod -n greeter client > /dev/null; } | cut -d' ' -f1-2
v2 from
$ kubectl rollout history deployment/greeter -n greeter
deployment.apps/greeter
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
$ kubectl rollout undo deployment/greeter -n greeter
Warning: resource deployments/greeter was previously managed with 'kubectl apply'. Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation, which may cause unexpected behavior on future 'kubectl apply' operations. Consider using 'kubectl apply' with your previous configuration file instead.
deployment.apps/greeter rolled back
$ kubectl rollout status deployment/greeter -n greeter --timeout=120s > /dev/null; { kubectl run client -n greeter --image=busybox:1.37.0 --restart=Never -- sh -c 'sleep 2; wget -qO- http://greeter' > /dev/null && kubectl wait -n greeter --for=jsonpath='{.status.phase}'=Succeeded pod/client --timeout=90s > /dev/null && kubectl logs -n greeter client; kubectl delete pod -n greeter client > /dev/null; } | cut -d' ' -f1-2
v1 from
```

`rollout undo` printed a warning worth reading: it changed the Deployment directly, so the `last-applied-configuration` annotation still describes v2, and the next client-side `apply` computes its patch from that stale state. Notice also that the `scale` did not show up as a revision: only changes to the Pod template create revisions. Also note that the cluster now runs v1 while `app-v2.yaml` says v2, and `app.yaml` says v1: after a `rollout undo`, update your files too, or the next apply rolls forward again. [Guide 02](02-workloads.md) covers rollouts in depth.

Clean up by deleting the namespace, which deletes everything in it:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl delete -f greeter/app.yaml
namespace "greeter" deleted
deployment.apps "greeter" deleted from greeter namespace
service "greeter" deleted from greeter namespace
$ kubectl get namespace greeter
Error from server (NotFound): namespaces "greeter" not found
```

That was the full loop: **write YAML → validate (`--dry-run=server`, `diff`) → apply → wait (`rollout status`) → verify (`get`, `endpointslices`, a client Pod) → change → roll back → delete**. Every guide that follows uses the same loop with more interesting objects.

## 28. Legacy you will still see

Old blog posts, Stack Overflow answers and inherited manifests use things that no longer exist or are on their way out:

| You see | Status | Use instead |
|---|---|---|
| `apiVersion: extensions/v1beta1`, `apps/v1beta1`, `apps/v1beta2` for Deployments, DaemonSets, ReplicaSets | Removed in 1.16 | `apps/v1` (note: `spec.selector` is required there) |
| `extensions/v1beta1` / `networking.k8s.io/v1beta1` Ingress | Removed in 1.22 | `networking.k8s.io/v1` Ingress, or the Gateway API ([guide 03](03-networking.md)) |
| `batch/v1beta1` CronJob | Removed in 1.25 | `batch/v1` |
| PodSecurityPolicy (`policy/v1beta1`) | Removed in 1.25 | Pod Security Admission, policy engines ([guide 06](06-security.md)) |
| Docker Engine as the container runtime ("dockershim") | Removed in 1.24 | containerd or CRI-O; Docker-built images still work |
| `kubectl get componentstatuses` (`cs`) | Deprecated since 1.19, incomplete | `kubectl get --raw='/readyz?verbose'` and `/livez` |
| `kubectl run` creating Deployments or Jobs (generators) | Removed in 1.18; `run` makes only Pods | `kubectl create deployment`, `kubectl create job` |
| `kubectl ... --record` | Deprecated | Set the `kubernetes.io/change-cause` annotation |
| `kubectl rolling-update`, ReplicationController | Removed / legacy | Deployments ([guide 02](02-workloads.md)) |
| `node-role.kubernetes.io/master` label and taint, "master nodes" | Removed in 1.24–1.25 | `node-role.kubernetes.io/control-plane` |
| `kube-dns` Deployment | Replaced by CoreDNS (the Service is still called `kube-dns`) | CoreDNS |
| Heapster | Retired | metrics-server ([guide 08](08-observability-and-troubleshooting.md)) |
| `Endpoints` objects | Deprecated in 1.33 (still served) | `EndpointSlice` ([guide 03](03-networking.md)) |
| `kubectl apply --prune` with `--prune-allowlist` | Still alpha-quality and risky | ApplySets (alpha), Helm, Kustomize with GitOps ([guide 07](07-packaging-and-delivery.md)) |

Removed API versions fail loudly, which is good:

```yaml
# file: legacy/old-deployment.yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: old
spec:
  template:
    metadata:
      labels: {app: old}
    spec:
      containers:
      - name: web
        image: nginx:1.30-alpine
```

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl apply -f legacy/old-deployment.yaml
error: resource mapping not found for name: "old" namespace: "" from "legacy/old-deployment.yaml": no matches for kind "Deployment" in version "extensions/v1beta1"
ensure CRDs are installed first
$ kubectl get componentstatuses 2>&1 | head -1
Warning: v1 ComponentStatus is deprecated in v1.19+
```

The `kubectl convert` plugin rewrites old manifests to current API versions. Before each upgrade, check the deprecation guide (<https://kubernetes.io/docs/reference/using-api/deprecation-guide/>) and the API server metric `apiserver_requested_deprecated_apis`, which counts requests to deprecated APIs ([guide 10](10-production-operations.md)).

That is the end of the hands-on part. Delete everything this guide created, including the cluster:

```console
$ kubectl config use-context kind-g01
Switched to context "kind-g01".
$ kubectl delete deployment hello ssa-demo
deployment.apps "hello" deleted from default namespace
deployment.apps "ssa-demo" deleted from default namespace
$ kind delete cluster --name g01
Deleting cluster "g01" ...
Deleted nodes: <any>
```

## 29. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Running `kubectl` against the wrong cluster | Changes appear "nowhere", or in production | Check `kubectl config current-context`; pass `--context` in scripts; show the context in your prompt |
| Forgetting `-n` | `NotFound` for objects you just saw | Add `-n NAME`, `-A`, or set the context's namespace |
| Unquoted `yes`/`no`/`on`/`off`/`y`/`n`/numbers in YAML | *cannot unmarshal bool/number into ... of type string*, or a key silently renamed to `"false"` | Quote values (and short keys) that must be strings |
| Duplicate keys in YAML | The first `env:` or `resources:` block silently ignored | Lint with yamllint or kubeconform; review diffs |
| Tabs in YAML | *found character that cannot start any token* | Indent with spaces |
| A bare Pod with labels matching a ReplicaSet's selector | The Pod is adopted, then deleted as "too many replicas" | Unique labels per controller; do not create bare Pods |
| Editing live objects with `kubectl edit` or `scale` | Changes vanish on the next `apply` or GitOps sync | Change the manifest and apply it |
| `kubectl replace` with an old file | *the object has been modified* (409 Conflict) | Re-read the object, or use `apply` |
| Two tools applying the same fields | Values flip back and forth | Server-side apply with distinct `--field-manager` names; remove the field from one tool (e.g. `replicas` with an HPA) |
| Relying on `--dry-run=client` for validation | Invalid objects "created (dry run)" | `--dry-run=server` or `kubectl diff` |
| `kubectl get all` to see "everything" | ConfigMaps, Secrets, Ingresses, CRs missing | List types explicitly, or use `kubectl api-resources --verbs=list -o name` in a loop |
| Namespace stuck in `Terminating` | Never disappears | Find objects with finalizers inside (`kubectl api-resources` + `get -n`); fix or reinstall the controller; remove finalizers only as a last resort |
| Removing finalizers casually | Leaked cloud load balancers, disks, DNS records | Find out which controller owns the finalizer and why it is stuck |
| `kind load docker-image` with Docker's containerd image store | *failed to load image ... content digest ... not found* | `docker save --platform linux/amd64 -o x.tar IMAGE && kind load image-archive x.tar` |
| Expecting kind images to come from local Docker | `ImagePullBackOff` for an image you just built | `kind load docker-image IMAGE --name CLUSTER`; do not use the `:latest` tag (it forces `imagePullPolicy: Always`) |
| `kubectl proxy` bound to a public address | Anyone on the network has your permissions | Keep it on `127.0.0.1`; use port-forward for app traffic |
| Old `apiVersion`s from blog posts | *no matches for kind "Deployment" in version "extensions/v1beta1"* | Current versions (`kubectl explain`, `api-resources`); `kubectl convert` |
| Client and server versions far apart | Missing fields, odd errors | Keep `kubectl` within one minor version of the server |

## 30. Cheat sheet

```sh
# Clusters and contexts
kind create cluster --config kind.yaml --wait 120s      kind delete cluster --name NAME
kind load docker-image IMG --name NAME                   kind load image-archive x.tar --name NAME
kubectl config get-contexts | current-context | use-context CTX
kubectl config set-context --current --namespace=NS
kubectl config view --minify [--raw]                    kubectl auth whoami
kubectl cluster-info                                     kubectl version

# Reading
kubectl get TYPE [NAME] [-n NS | -A] [-l sel] [--field-selector f=v] [-o wide|yaml|json|name]
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu --sort-by=.metadata.name
kubectl describe TYPE NAME                               kubectl events [--for TYPE/NAME] [--types=Warning]
kubectl logs POD [-c C] [-f] [--previous] [-l sel]       kubectl exec -it POD -- sh
kubectl port-forward svc/NAME LOCAL:REMOTE               kubectl cp NS/POD:/path ./local

# Writing
kubectl apply -f FILE|DIR|URL [-R] [--server-side [--field-manager=X] [--force-conflicts]]
kubectl diff -f FILE                                     kubectl apply -f FILE --dry-run=server
kubectl create deployment NAME --image=IMG --dry-run=client -o yaml > deploy.yaml
kubectl delete -f FILE | TYPE NAME | -l sel  [--cascade=background|foreground|orphan] [--wait=false]
kubectl edit TYPE NAME                                   kubectl replace -f FILE [--force]
kubectl patch TYPE NAME [--type=strategic|merge|json] -p '...'
kubectl label TYPE NAME k=v [--overwrite] | k-           kubectl annotate TYPE NAME k=v
kubectl scale deploy NAME --replicas=N                   kubectl set image deploy/NAME c=IMG
kubectl wait --for=condition=Ready pod -l app=x --timeout=60s
kubectl wait --for=delete TYPE/NAME                      kubectl rollout status|history|undo|restart deploy/NAME

# Discovering
kubectl api-resources [--namespaced=false] [--api-group=apps] [-o wide]
kubectl api-versions                                     kubectl explain TYPE.field.path [--recursive]
kubectl get --raw /apis/apps/v1/namespaces/default/deployments
kubectl proxy --port=8001 &  then  curl localhost:8001/api/v1/namespaces
kubectl get --raw '/readyz?verbose'                      kubectl VERB ... -v=6 (show HTTP requests)

# Selectors
-l 'app=web,tier!=db'   -l 'env in (dev,prod)'   -l 'canary'   -l '!canary'
--field-selector spec.nodeName=NODE,status.phase=Running

# Inside a kind node
docker exec NODE crictl ps | pods | images | logs ID
docker exec NODE ls /etc/kubernetes/manifests            (static Pods)
```

## 31. Official references

- Kubernetes documentation: https://kubernetes.io/docs/home/
- Overview and components: https://kubernetes.io/docs/concepts/overview/ and https://kubernetes.io/docs/concepts/overview/components/
- Cluster architecture (nodes, control plane communication, controllers, leases, garbage collection): https://kubernetes.io/docs/concepts/architecture/
- Kubernetes objects, names, namespaces, labels, annotations, field selectors, finalizers, owners: https://kubernetes.io/docs/concepts/overview/working-with-objects/
- API concepts (REST, watches, resourceVersion, dry run, field validation): https://kubernetes.io/docs/reference/using-api/api-concepts/
- Server-side apply: https://kubernetes.io/docs/reference/using-api/server-side-apply/
- API reference for 1.37: https://kubernetes.io/docs/reference/kubernetes-api/
- Deprecated API migration guide: https://kubernetes.io/docs/reference/using-api/deprecation-guide/
- Feature gates: https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/
- Version skew policy: https://kubernetes.io/releases/version-skew-policy/
- kubectl reference and quick reference: https://kubernetes.io/docs/reference/kubectl/ and https://kubernetes.io/docs/reference/kubectl/quick-reference/
- JSONPath support in kubectl: https://kubernetes.io/docs/reference/kubectl/jsonpath/
- kubectl plugins: https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/ ; krew: https://krew.sigs.k8s.io/
- Managing objects (imperative, declarative, Kustomize): https://kubernetes.io/docs/tasks/manage-kubernetes-objects/
- Container runtimes and CRI: https://kubernetes.io/docs/setup/production-environment/container-runtimes/ ; crictl: https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/
- Network plugins: https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/
- Virtual IPs and kube-proxy modes: https://kubernetes.io/docs/reference/networking/virtual-ips/
- Static Pods: https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/
- Recommended labels: https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/ ; well-known labels and annotations: https://kubernetes.io/docs/reference/labels-annotations-taints/
- Kubernetes v1.37 release blog: https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/
- kind: https://kind.sigs.k8s.io/ (configuration: https://kind.sigs.k8s.io/docs/user/configuration/)
- minikube: https://minikube.sigs.k8s.io/ ; k3d: https://k3d.io/ ; k3s: https://docs.k3s.io/
- etcd: https://etcd.io/docs/
