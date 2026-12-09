# Production operations

Running Kubernetes for real is mostly about the parts nobody sees in a demo: how the cluster was installed, what happens when a control-plane machine dies, how to upgrade without downtime, how to get the cluster's state back after a disaster, how to drain a node for maintenance, when certificates expire, how teams share a cluster safely, and what all of it costs. This guide covers each of those, on real (local) clusters, and ends by deploying the complete **orders** system end to end on a fresh cluster.

It covers: installing with **kubeadm** (what `init` and `join` do and create, inspected inside kind's nodes); **high availability** (three control planes, etcd quorum, a control plane stopped for real); **etcd backup and restore** with `etcdctl` and `etcdutl`; **upgrades** (the version skew policy, `kubeadm upgrade plan/apply/node`, a real in-place upgrade from 1.36 to 1.37); **Velero** with MinIO (back up a namespace with its volume, delete it, restore it); **node maintenance** (cordon, drain, PodDisruptionBudgets); **certificates**; **multi-tenancy** (namespaces, quotas, RBAC, network policies; vcluster and Capsule); **cost**; **managed Kubernetes** (EKS, AKS, GKE) compared; a **disaster recovery** strategy; a **production readiness checklist**; and the **finale**.

Workloads, networking, storage, scheduling, security, packaging and observability have their own guides ([02](02-workloads.md) to [08](08-observability-and-troubleshooting.md)); operators and admission control are in [guide 09](09-extending-kubernetes.md). This guide links to them instead of repeating them.

> **Every example was run.** Every file with a `# file:` header was written to disk and applied to real kind clusters, and every `console` block shows the real commands and their real output. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (ages, random name suffixes, IP addresses, timestamps, durations). Things that need a cloud account (EKS, AKS, GKE, cloud load balancers and IAM) or real machines (kubeadm on bare servers) are shown in blocks marked `# skip-test` or without a file header, and the text says so.

Versions (December 2026): Kubernetes 1.37.0 and 1.36.4 (kind 0.33.0 node images), kubectl 1.37.3, Helm 4.3.2, Kustomize 5.8.3, Docker 29.9. etcd 3.7.0. Velero 1.19.0 with velero-plugin-for-aws 1.15.0, MinIO RELEASE.2026-12-07 (Chainguard image), Traefik 3.8 (Helm chart 43.1.0), Gateway API 1.7.0 CRDs, metrics-server 0.9.1, PostgreSQL 18.7, Python 3.13 with psycopg 3.3.10.

## Table of Contents

1. [From a demo cluster to production](#1-from-a-demo-cluster-to-production)
2. [The lab clusters](#2-the-lab-clusters)
3. [Installing a cluster with kubeadm](#3-installing-a-cluster-with-kubeadm)
4. [High availability](#4-high-availability)
5. [etcd backup and restore](#5-etcd-backup-and-restore)
6. [Upgrades](#6-upgrades)
7. [Backup and restore of applications with Velero](#7-backup-and-restore-of-applications-with-velero)
8. [Node maintenance](#8-node-maintenance)
9. [Certificates](#9-certificates)
10. [Multi-tenancy](#10-multi-tenancy)
11. [Cost management](#11-cost-management)
12. [Managed Kubernetes compared](#12-managed-kubernetes-compared)
13. [Disaster recovery strategy](#13-disaster-recovery-strategy)
14. [Production readiness checklist](#14-production-readiness-checklist)
15. [Finale: the orders system end to end](#15-finale-the-orders-system-end-to-end)
16. [Legacy you will still see](#16-legacy-you-will-still-see)
17. [Common pitfalls](#17-common-pitfalls)
18. [Cheat sheet](#18-cheat-sheet)
19. [Official references](#19-official-references)

---

## 1. From a demo cluster to production

A cluster on a laptop and a production cluster run the same software. What differs is everything around it:

| Concern | Demo cluster | Production cluster | Section |
|---|---|---|---|
| Installation | One command, defaults | Reproducible, versioned configuration (kubeadm config, Terraform, Cluster API, or a managed service) | [3](#3-installing-a-cluster-with-kubeadm), [12](#12-managed-kubernetes-compared) |
| Control plane | One node | Three (or five) control-plane nodes behind a load balancer; etcd quorum | [4](#4-high-availability) |
| Cluster state | Disposable | etcd snapshots, tested restores | [5](#5-etcd-backup-and-restore) |
| Versions | Whatever was current | A new minor every 4 months, each supported for about 14 months: upgrades are routine work | [6](#6-upgrades) |
| Application data | Disposable | Backups of objects and volumes, restore drills | [7](#7-backup-and-restore-of-applications-with-velero) |
| Nodes | Never touched | Patched, rebooted and replaced regularly without downtime | [8](#8-node-maintenance) |
| Certificates | Never expire during a demo | Expire after one year unless rotated | [9](#9-certificates) |
| Users | You, as cluster-admin | Many teams, least privilege, quotas, isolation | [10](#10-multi-tenancy), [guide 06](06-security.md) |
| Cost | Free | Requests decide the bill | [11](#11-cost-management) |
| Disasters | Delete and recreate | RPO/RTO targets, runbooks, drills | [13](#13-disaster-recovery-strategy) |

The **shared responsibility** also changes with the platform: on a managed service (EKS, AKS, GKE) the provider runs the control plane and etcd, backs them up, and patches them; you still own upgrades (you choose when), nodes (unless you use a fully managed mode), workloads, application backups, RBAC and cost.

## 2. The lab clusters

This guide uses three kind clusters, one after the other, so they never run at the same time:

- **`g10`**: three control-plane nodes and two workers, for high availability, Velero, maintenance, certificates and multi-tenancy. kind puts a load balancer container in front of the three API servers, exactly like a production HA setup.
- **`g10-ops`**: one node running Kubernetes **1.36.4**, for etcd backup and restore and for a real in-place upgrade to 1.37.0.
- **`g10-orders`**: a fresh cluster for the finale, with a host port for the gateway.

```yaml
# file: kind-g10.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g10
nodes:
  - role: control-plane
  - role: control-plane
  - role: control-plane
  - role: worker
  - role: worker
```

```console
$ kind create cluster --config kind-g10.yaml --wait 300s 2>&1 | grep "✓"
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 ✓ Preparing nodes 📦 📦 📦 📦 📦
 ✓ Configuring the external load balancer ⚖️
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining more control-plane nodes 🎮
 ✓ Joining worker nodes 🚜
 ✓ Waiting ≤ 5m0s for control-plane = Ready ⏳
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,ROLES:.metadata.labels.node-role\\.kubernetes\\.io/control-plane,VERSION:.status.nodeInfo.kubeletVersion
NAME                 ROLES    VERSION
g10-control-plane             v1.37.0
g10-control-plane2            v1.37.0
g10-control-plane3            v1.37.0
g10-worker           <none>   v1.37.0
g10-worker2          <none>   v1.37.0
$ docker ps --filter label=io.x-k8s.kind.cluster=g10 --format '{{.Names}} {{.Image}}' | sort
g10-control-plane kindest/node:v1.37.0
g10-control-plane2 kindest/node:v1.37.0
g10-control-plane3 kindest/node:v1.37.0
g10-external-load-balancer envoyproxy/envoy:v1.36.2
g10-worker kindest/node:v1.37.0
g10-worker2 kindest/node:v1.37.0
```

Five node containers plus `g10-external-load-balancer`, an Envoy proxy that spreads API requests over the three API servers. Your kubeconfig points at the load balancer, not at one control-plane node:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}{"\n"}' | sed 's/:[0-9]*$/:<port>/'
https://127.0.0.1:<port>
$ docker port g10-external-load-balancer 6443/tcp | sed 's/:[0-9]*$/:<port>/'
127.0.0.1:<port>
```

## 3. Installing a cluster with kubeadm

**kubeadm** is the official tool that turns machines with a container runtime and a kubelet into a Kubernetes cluster. It does the "bootstrap" part (certificates, kubeconfigs, static Pods for the control plane, the first RBAC objects and tokens) and nothing else: it does not create machines, install the runtime, or install add-ons beyond CoreDNS and kube-proxy. Many tools are built on it: kind, Cluster API's kubeadm providers, Kubespray. Managed services use their own installers.

### What you need on each machine

- A supported Linux, unique hostname, MAC and `product_uuid`, swap handled (disabled, or the kubelet configured for it), the ports of the control plane open (6443, 2379-2380, 10250, 10257, 10259).
- A container runtime with a CRI socket (containerd or CRI-O), configured with the `systemd` cgroup driver.
- `kubeadm`, `kubelet` and `kubectl` packages from `pkgs.k8s.io`, pinned to the same minor version (`apt-mark hold`).
- For HA, a load balancer (or virtual IP) in front of port 6443 of all control-plane nodes: the **control-plane endpoint**.

### `kubeadm init` and `kubeadm join` (not run here)

These commands are for real machines; they change the host (systemd services, `/etc/kubernetes`, iptables), so they are not run in this guide. kind runs the same steps inside its node containers, which the rest of this section inspects.

```console
$ # skip-test
$ # run on real Linux machines, not on a workstation
$ cat kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.37.0
controlPlaneEndpoint: k8s-api.example.internal:6443     # the load balancer: required for HA
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/16
etcd:
  local:
    dataDir: /var/lib/etcd
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
$ sudo kubeadm init --config kubeadm-config.yaml --upload-certs
...
Your Kubernetes control-plane has initialized successfully!
...
You can now join any number of control-plane nodes running the following command on each as root:

  kubeadm join k8s-api.example.internal:6443 --token 9vr73a.a8uxyaju799qwdjv \
    --discovery-token-ca-cert-hash sha256:7c2e69131a36ae2a042a339b33381c6d0d43887e2de83720eff5359e26aec866 \
    --control-plane --certificate-key f8902e114ef118304e561c3ecd4d0b543adc226b7a07f675f56564185ffe0c07

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join k8s-api.example.internal:6443 --token 9vr73a.a8uxyaju799qwdjv \
    --discovery-token-ca-cert-hash sha256:7c2e69131a36ae2a042a339b33381c6d0d43887e2de83720eff5359e26aec866
$ kubectl apply -f calico-or-cilium.yaml        # a CNI: nodes stay NotReady until one is installed
```

`kubeadm init` runs a series of **phases** (each can be run alone with `kubeadm init phase <name>`):

| Phase | What it does | Result on disk / in the cluster |
|---|---|---|
| `preflight` | Checks the machine (ports, swap, runtime, kernel modules), pulls images | Nothing |
| `certs` | Creates three CAs (cluster, etcd, front-proxy) and the serving/client certificates | `/etc/kubernetes/pki/` |
| `kubeconfig` | Writes kubeconfigs for the admin, the controller manager, the scheduler and the kubelet | `/etc/kubernetes/*.conf` |
| `etcd` | Writes the static Pod manifest of a local etcd member | `/etc/kubernetes/manifests/etcd.yaml` |
| `control-plane` | Writes static Pod manifests for kube-apiserver, kube-controller-manager, kube-scheduler | `/etc/kubernetes/manifests/` |
| `kubelet-start` | Writes the kubelet configuration and (re)starts the kubelet, which starts the static Pods | `/var/lib/kubelet/config.yaml` |
| `wait-control-plane` | Waits until the API server answers | |
| `upload-config` | Stores the cluster configuration in the cluster | ConfigMaps `kubeadm-config`, `kubelet-config` in `kube-system` |
| `upload-certs` | With `--upload-certs`: encrypts the CA keys into a Secret for 2 hours, so other control planes can join | Secret `kubeadm-certs` |
| `mark-control-plane` | Labels and taints the node | `node-role.kubernetes.io/control-plane` label and `NoSchedule` taint |
| `bootstrap-token` | Creates a join token and the RBAC that lets nodes join and get certificates | Secret `bootstrap-token-*`, ConfigMap `cluster-info` in `kube-public` |
| `kubelet-finalize` | Switches the kubelet to a rotating client certificate | |
| `addon` | Installs CoreDNS and kube-proxy | Deployments and DaemonSets in `kube-system` |

`kubeadm join` does the reverse on a new machine: it downloads `cluster-info` with the bootstrap token, checks the CA against `--discovery-token-ca-cert-hash` (protection against a fake API server), and uses **TLS bootstrapping** to get a kubelet certificate signed by the cluster CA. With `--control-plane --certificate-key`, it also downloads the CA keys and creates a local etcd member and control-plane static Pods.

### Inspecting what kubeadm created, inside kind

kind generates a kubeadm configuration and runs `kubeadm init` on the first control-plane node and `kubeadm join` on the others. The configuration it used is in the node:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker exec g10-control-plane sed -n '1,24p' /kind/kubeadm.conf
apiServer:
  certSANs:
  - localhost
  - 127.0.0.1
  extraArgs:
  - name: runtime-config
    value: ""
apiVersion: kubeadm.k8s.io/v1beta4
clusterName: g10
controlPlaneEndpoint: g10-external-load-balancer:6443
controllerManager:
  extraArgs:
  - name: enable-hostpath-provisioner
    value: "true"
kind: ClusterConfiguration
kubernetesVersion: v1.37.0
networking:
  podSubnet: 10.244.0.0/16
  serviceSubnet: 10.96.0.0/16
scheduler:
  extraArgs: null
---
apiVersion: kubeadm.k8s.io/v1beta4
bootstrapTokens:
```

Note `controlPlaneEndpoint: g10-external-load-balancer:6443`: every component and every node reach the API through the load balancer, which is what makes the control plane replaceable. The certificates, kubeconfigs and static Pod manifests are where the phase table says:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker exec g10-control-plane ls /etc/kubernetes /etc/kubernetes/manifests /etc/kubernetes/pki /etc/kubernetes/pki/etcd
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

/etc/kubernetes/pki:
apiserver-etcd-client.crt
apiserver-etcd-client.key
apiserver-kubelet-client.crt
apiserver-kubelet-client.key
apiserver.crt
apiserver.key
ca.crt
ca.key
etcd
front-proxy-ca.crt
front-proxy-ca.key
front-proxy-client.crt
front-proxy-client.key
sa.key
sa.pub

/etc/kubernetes/pki/etcd:
ca.crt
ca.key
healthcheck-client.crt
healthcheck-client.key
peer.crt
peer.key
server.crt
server.key
$ docker exec g10-control-plane grep -E "^    - --(etcd-servers|service-cluster-ip-range|authorization-mode|enable-admission-plugins|tls-cert-file)" /etc/kubernetes/manifests/kube-apiserver.yaml
    - --authorization-mode=Node,RBAC
    - --enable-admission-plugins=NodeRestriction
    - --etcd-servers=https://127.0.0.1:2379
    - --service-cluster-ip-range=10.96.0.0/16
    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
$ docker exec g10-control-plane grep -E "^    - --(initial-cluster|data-dir|listen-client-urls)=" /etc/kubernetes/manifests/etcd.yaml | sed -E 's/https:\/\/[0-9.]+/https:\/\/<ip>/g'
    - --data-dir=/var/lib/etcd
    - --initial-cluster=g10-control-plane=https://<ip>:2380
    - --listen-client-urls=https://<ip>:2379,https://<ip>:2379
$ docker exec g10-control-plane grep -E "^(staticPodPath|cgroupDriver|rotateCertificates|serverTLSBootstrap)" /var/lib/kubelet/config.yaml
cgroupDriver: systemd
rotateCertificates: true
staticPodPath: /etc/kubernetes/manifests
```

The kubelet watches `staticPodPath` and runs every manifest it finds there as a **static Pod**: that is how the control plane starts before there is an API server to schedule anything. The API server shows them as **mirror Pods**, named after the node, which you can see but not really delete or edit through the API (edit the file instead):

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl -n kube-system get pods -l tier=control-plane -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName --sort-by=.metadata.name
NAME                                         NODE
etcd-g10-control-plane                       g10-control-plane
etcd-g10-control-plane2                      g10-control-plane2
etcd-g10-control-plane3                      g10-control-plane3
kube-apiserver-g10-control-plane             g10-control-plane
kube-apiserver-g10-control-plane2            g10-control-plane2
kube-apiserver-g10-control-plane3            g10-control-plane3
kube-controller-manager-g10-control-plane    g10-control-plane
kube-controller-manager-g10-control-plane2   g10-control-plane2
kube-controller-manager-g10-control-plane3   g10-control-plane3
kube-scheduler-g10-control-plane             g10-control-plane
kube-scheduler-g10-control-plane2            g10-control-plane2
kube-scheduler-g10-control-plane3            g10-control-plane3
$ kubectl -n kube-system get pod kube-apiserver-g10-control-plane -o jsonpath='{.metadata.annotations.kubernetes\.io/config\.source} {.metadata.ownerReferences[0].kind}{"\n"}'
file Node
$ kubectl -n kube-system get configmap kubeadm-config -o jsonpath='{.data.ClusterConfiguration}' | grep -E "kubernetesVersion|controlPlaneEndpoint|clusterName"
clusterName: g10
controlPlaneEndpoint: g10-external-load-balancer:6443
kubernetesVersion: v1.37.0
$ kubectl -n kube-public get configmap cluster-info -o jsonpath='{.data.kubeconfig}' | grep -E "server|certificate-authority-data" | sed -E 's/(certificate-authority-data: ).*/\1<base64 CA>/'
    certificate-authority-data: <base64 CA>
    server: https://g10-external-load-balancer:6443
$ docker exec g10-control-plane kubeadm token list -o jsonpath='{.token} {.usages}{"\n"}' | sed 's/^[a-z0-9]*\.[a-z0-9]*/<token>/'
<token> ["authentication","signing"]
```

`kubernetes.io/config.source: file` and an owner of kind `Node` mark a mirror Pod. The `cluster-info` ConfigMap in `kube-public` is readable without authentication: it gives a joining node the API address and CA. The bootstrap token (`abcdef.0123456789abcdef` in kind, random in real clusters) is what `kubeadm join` presents; tokens expire after 24 hours by default (`kubeadm token create --print-join-command` makes a new one).

Alternatives to kubeadm worth knowing: **Cluster API** (declarative clusters managed by a management cluster, with providers for clouds and bare metal), **Talos Linux** (an immutable OS that is only Kubernetes), **k3s** and **RKE2** (single-binary distributions), **Kubespray** (Ansible). They make machines and clusters reproducible; under the hood most still produce the same layout of certificates, static Pods and etcd.

## 4. High availability

A cluster is highly available when losing any single machine does not stop it. For the control plane this means:

- **several API servers** behind a load balancer (they are stateless: any of them can serve any request);
- **several kube-controller-managers and kube-schedulers**, of which one is active at a time through **leader election** (Lease objects, see [guide 09](09-extending-kubernetes.md));
- **an etcd cluster with a quorum**: etcd uses the Raft consensus algorithm, and a write succeeds only when a majority of members (the **quorum**) has stored it.

| etcd members | Quorum | Failures tolerated |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 (worse than 1: twice the chance of failure) |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

Use an **odd** number: three for most clusters, five when you must survive two failures (or one failure during maintenance of another). More members make writes slower, not faster. With kubeadm's default **stacked** topology each control-plane node runs one etcd member; the **external** topology runs etcd on its own machines, which costs more machines but separates the failure domains. Spread members across zones, with low latency between them (etcd is sensitive to disk and network latency; use SSDs).

The kind cluster has three etcd members:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl -n kube-system exec etcd-g10-control-plane -- etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member list | cut -d, -f2,3 | sort
 started, g10-control-plane
 started, g10-control-plane2
 started, g10-control-plane3
$ kubectl get lease -n kube-system kube-controller-manager kube-scheduler -o custom-columns=NAME:.metadata.name,HOLDER:.spec.holderIdentity | sed -E 's/_[0-9a-f-]+$//; s/g10-control-plane[23]?$/g10-control-plane<N>/'
NAME                      HOLDER
kube-controller-manager   g10-control-plane<N>
kube-scheduler            g10-control-plane<N>
```

### Losing one control-plane node

Stop the container of the second control-plane node, as if the machine had lost power:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker stop g10-control-plane2
g10-control-plane2
$ kubectl create deployment ha-test --image=nginx:1.30-alpine --replicas=2
deployment.apps/ha-test created
$ kubectl rollout status deployment/ha-test --timeout=180s | tail -1
deployment "ha-test" successfully rolled out
$ kubectl -n kube-system exec etcd-g10-control-plane -- etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint health --cluster -w json 2>/dev/null | jq -r '.[] | "healthy=\(.health)"' | sort | uniq -c
      1 healthy=false
      2 healthy=true
$ kubectl wait --for=condition=Ready=Unknown node/g10-control-plane2 --timeout=120s
node/g10-control-plane2 condition met
```

Writes and reads still work: two of three etcd members form a quorum, two API servers remain behind the load balancer, and a surviving controller manager took over the lease if needed. After about 40 seconds without heartbeats, the node controller marks the node's `Ready` condition `Unknown`.

### Losing quorum

Stop a second control-plane node. One etcd member out of three is not a majority, so etcd refuses reads and writes, and the API server can no longer serve anything that needs etcd:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker stop g10-control-plane3
g10-control-plane3
$ kubectl get deployment ha-test --request-timeout=10s > /dev/null 2>&1 || echo "the API cannot serve the request"
the API cannot serve the request
$ docker exec g10-control-plane crictl logs --tail=300 $(docker exec g10-control-plane crictl ps --name etcd -q) 2>&1 | grep -m1 -o "is starting a new election"
is starting a new election
```

The cluster is not "down" for the workloads: Pods already running keep running and serving traffic, because kubelets and kube-proxy work from what they already know. But nothing can change: no scaling, no rescheduling, no deployments. Starting the two nodes again restores the quorum, and the cluster heals itself:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker start g10-control-plane2 g10-control-plane3
g10-control-plane2
g10-control-plane3
$ timeout 300 bash -c 'until kubectl get --raw /readyz >/dev/null 2>&1; do sleep 2; done'; echo "API ready"
API ready
$ kubectl wait --for=condition=Ready node --all --timeout=300s
node/g10-control-plane condition met
node/g10-control-plane2 condition met
node/g10-control-plane3 condition met
node/g10-worker condition met
node/g10-worker2 condition met
$ kubectl delete deployment ha-test
deployment.apps "ha-test" deleted from default namespace
```

Lessons:

- **One** lost control-plane node is invisible to users. **Two** lost out of three freeze the control plane. Recovering a lost quorum when the members are truly gone means restoring etcd from a snapshot ([section 5](#5-etcd-backup-and-restore)) or forcing a new single-member cluster (`--force-new-cluster`), both disruptive.
- The load balancer in front of the API servers is part of the control plane: make it redundant too (cloud load balancer, keepalived + HAProxy, kube-vip).
- Worker-node HA is the application's job: several replicas, spread across nodes and zones (topology spread constraints, [guide 05](05-scheduling-resources-autoscaling.md)), with PodDisruptionBudgets ([section 8](#8-node-maintenance)).

## 5. etcd backup and restore

etcd holds the **entire state** of the cluster: every object, Secret, lease and custom resource. A snapshot of etcd plus the cluster's certificates (`/etc/kubernetes/pki`) is enough to rebuild the control plane. It does **not** contain the data inside persistent volumes; that is what Velero and storage snapshots are for ([section 7](#7-backup-and-restore-of-applications-with-velero)).

On managed services you cannot reach etcd: the provider backs it up, and you back up your objects (with Velero or by keeping everything in Git). On self-managed clusters, etcd snapshots are your job.

This section and the next use a second, single-node cluster with Kubernetes **1.36.4**, so that [section 6](#6-upgrades) can upgrade it for real:

```yaml
# file: kind-g10-ops.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g10-ops
nodes:
  - role: control-plane
    image: kindest/node:v1.36.4@sha256:099e049362a1526b2db71494e1947aae99bd16290d7c895f2b7ea312e3cbfaed
```

The node images available for kind 0.33.0 are listed in its release notes: v1.37.0 (the default), v1.36.4, v1.35.8 and v1.34.11, each pinned by digest. Always use the digest form: the same tag can be rebuilt.

```console
$ kind create cluster --config kind-g10-ops.yaml --wait 300s 2>&1 | grep "Ready after" | sed 's/after .*/after <time>/'
 • Ready after <time>
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion
NAME                    VERSION
g10-ops-control-plane   v1.36.4
$ kubectl -n kube-system get pod etcd-g10-ops-control-plane -o jsonpath='{.spec.containers[0].image}{"\n"}'
registry.k8s.io/etcd:3.6.8-0
```

### Getting etcdctl and etcdutl onto the node

`etcdctl` talks to a running etcd (snapshot, member list, health); `etcdutl` works offline on files (restore, snapshot status). The etcd container image contains them but no shell, so administrators install them on the control-plane nodes, in the version of the cluster's etcd (3.6.8 here):

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ mkdir -p etcd-3.6.8 && curl -sL https://github.com/etcd-io/etcd/releases/download/v3.6.8/etcd-v3.6.8-linux-amd64.tar.gz | tar xz -C etcd-3.6.8 --strip-components=1 etcd-v3.6.8-linux-amd64/etcdctl etcd-v3.6.8-linux-amd64/etcdutl
$ docker cp etcd-3.6.8/etcdctl g10-ops-control-plane:/usr/local/bin/ && docker cp etcd-3.6.8/etcdutl g10-ops-control-plane:/usr/local/bin/
$ docker exec g10-ops-control-plane etcdctl version
etcdctl version: 3.6.8
API version: 3.6
```

### Taking a snapshot

`etcdctl` needs the etcd endpoint and a client certificate signed by the etcd CA. kubeadm's etcd certificates are in `/etc/kubernetes/pki/etcd/`. A small wrapper script keeps the commands readable:

```bash
# file: etcd-backup.sh
# Runs on a control-plane node: snapshot etcd to /var/backups/etcd/snapshot.db
set -eu
mkdir -p /var/backups/etcd
etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/backups/etcd/snapshot.db 2>/dev/null
etcdutl snapshot status /var/backups/etcd/snapshot.db -w table | sed -E 's/\| [0-9a-f]{8} \|/| <hash>   |/'
```

Create an object that should survive, take the snapshot, then make changes that the restore will undo:

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ kubectl create configmap before-backup --from-literal=state=old
configmap/before-backup created
$ docker cp etcd-backup.sh g10-ops-control-plane:/root/ && docker exec g10-ops-control-plane sh /root/etcd-backup.sh | sed -E 's/\| +[0-9]+ \| +[0-9]+ \| +[0-9.]+ [kM]B \|/| <rev> | <keys> | <size> |/'
Snapshot saved at /var/backups/etcd/snapshot.db
Server version 3.6.0
+----------+----------+------------+------------+---------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE | VERSION |
+----------+----------+------------+------------+---------+
| <hash>   | <rev> | <keys> | <size> |   3.6.0 |
+----------+----------+------------+------------+---------+
$ kubectl create configmap after-backup --from-literal=state=new
configmap/after-backup created
$ kubectl delete configmap before-backup
configmap "before-backup" deleted from default namespace
```

In production, run this from a systemd timer or a CronJob on the control-plane nodes, **copy the file off the machine** (object storage in another region or account), encrypt it (it contains every Secret in clear text unless you enabled encryption at rest, [guide 06](06-security.md)), keep several generations, and alert when the newest one is too old.

### Restoring

A restore replaces the cluster's state with the snapshot. Every change made after the snapshot is lost. The procedure for a kubeadm control-plane node:

1. Stop the API server and etcd, by moving their static Pod manifests out of `/etc/kubernetes/manifests` (the kubelet stops static Pods whose file disappears).
2. Restore the snapshot into a **new** data directory with `etcdutl snapshot restore`, giving the member its name and peer URL.
3. Swap the data directories, then move the manifests back.
4. For a multi-member cluster, restore the **same** snapshot on every member (with each member's own name and URL, and the full `--initial-cluster` list) before starting any of them.

```bash
# file: etcd-restore.sh
# Runs on the control-plane node: restore /var/backups/etcd/snapshot.db
set -eu
NAME=$(hostname)
PEER=$(grep -oE 'initial-advertise-peer-urls=https://[0-9.]+:2380' /etc/kubernetes/manifests/etcd.yaml | cut -d= -f2)

# 1. stop kube-apiserver and etcd
mkdir -p /etc/kubernetes/manifests-stopped
mv /etc/kubernetes/manifests/kube-apiserver.yaml /etc/kubernetes/manifests/etcd.yaml /etc/kubernetes/manifests-stopped/
for i in $(seq 60); do crictl ps --name 'etcd|kube-apiserver' -q | grep -q . || break; sleep 1; done
echo "control plane stopped"

# 2. restore into a new data directory
rm -rf /var/lib/etcd-restored
etcdutl snapshot restore /var/backups/etcd/snapshot.db --data-dir /var/lib/etcd-restored \
  --name "$NAME" --initial-cluster "$NAME=$PEER" --initial-advertise-peer-urls "$PEER" > /dev/null 2>&1
echo "snapshot restored"

# 3. swap the data directories and start etcd and the API server again
rm -rf /var/lib/etcd-before-restore
mv /var/lib/etcd /var/lib/etcd-before-restore
mv /var/lib/etcd-restored /var/lib/etcd
mv /etc/kubernetes/manifests-stopped/*.yaml /etc/kubernetes/manifests/
echo "control plane starting"
```

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ docker cp etcd-restore.sh g10-ops-control-plane:/root/ && docker exec g10-ops-control-plane sh /root/etcd-restore.sh
control plane stopped
snapshot restored
control plane starting
$ timeout 300 bash -c 'until kubectl get --raw /readyz >/dev/null 2>&1; do sleep 2; done'; echo "API ready"
API ready
$ kubectl get configmap before-backup after-backup
NAME            DATA   AGE
before-backup   1      <any>
Error from server (NotFound): configmaps "after-backup" not found
```

`before-backup` is back and `after-backup` never existed, as far as the cluster knows. Things to know after a restore:

- Controllers and kubelets had newer state in memory than the restored etcd. Restart the controller manager and scheduler (on a kubeadm node: move their manifests out and back, or restart the kubelet), and expect Pods to be re-created or adjusted to match the restored objects.
- Resource versions went **back in time**. Clients with watches resume poorly; restart operators and other long-running clients.
- Anything outside etcd (volumes, cloud load balancers, DNS records) was not rolled back: controllers reconcile it to the restored objects, which may delete or recreate real resources.
- Restoring is a disruptive, last-resort operation. Practise it on a test cluster, regularly ([section 13](#13-disaster-recovery-strategy)).

## 6. Upgrades

Kubernetes releases a new **minor** version about every four months (1.36, 1.37, ...), and each is supported with **patch** releases (1.37.1, 1.37.2, ...) for about 14 months. Staying supported therefore means upgrading two or three times a year. Patches contain bug and security fixes only; minors add features, promote APIs, and occasionally remove deprecated APIs.

### The version skew policy

Components may run different versions during an upgrade, within limits:

| Component | Allowed versions relative to the newest kube-apiserver |
|---|---|
| kube-apiserver (HA) | Newest and newest−1 during an upgrade |
| kube-controller-manager, kube-scheduler, cloud-controller-manager | Not newer than any API server; at most one minor older |
| kubelet, kube-proxy | Not newer than the API server; up to **three** minors older |
| kubectl | One minor newer or older than the API server |

Consequences: upgrade the **control plane first, then the nodes**; one minor at a time (1.35 → 1.36 → 1.37, never 1.35 → 1.37 for the control plane); nodes may lag behind, which lets you upgrade them in smaller batches or replace them later.

### Before every upgrade

1. Read the release notes and the **deprecated API migration guide**; find out which removed APIs you still use. The API server counts requests to deprecated APIs:

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ kubectl get --raw /metrics | grep '^apiserver_requested_deprecated_apis' | sed -E 's/ [0-9]+$//'
apiserver_requested_deprecated_apis{group="",removed_release="",resource="endpoints",subresource="",version="v1"}
```

   The metric shows which deprecated APIs were called since the API server started. Here something in the kind cluster read core `v1` `Endpoints`, deprecated since Kubernetes 1.33 in favour of EndpointSlices; `removed_release` is empty because no removal is planned. A non-empty `removed_release` equal to your target version is a blocker. In a real cluster, also scan your manifests and charts (`kubent`, `pluto`, or `kubeconform` with the new schemas).
2. Upgrade add-ons that have a version matrix (CNI, CSI drivers, ingress or gateway controllers, operators) to versions that support the target.
3. Take an etcd snapshot ([section 5](#5-etcd-backup-and-restore)) and an application backup.
4. Check PodDisruptionBudgets: drains will respect them, and a PDB that allows zero disruptions blocks the upgrade ([section 8](#8-node-maintenance)).
5. Upgrade a staging cluster first.

### The kubeadm upgrade, for real

The procedure for a kubeadm cluster:

1. On the **first** control-plane node: install the new `kubeadm`, run `kubeadm upgrade plan`, then `kubeadm upgrade apply v1.37.x`. It upgrades etcd and the control-plane static Pods one by one, the kubeadm and kubelet ConfigMaps, CoreDNS and kube-proxy, and renews the certificates.
2. On the **other** control-plane nodes: install the new `kubeadm`, run `kubeadm upgrade node`.
3. On **every** node, one at a time (or in small batches): `kubectl drain`, install the new `kubelet` (and `kubectl`), `systemctl daemon-reload && systemctl restart kubelet`, `kubectl uncordon`. Worker nodes also run `kubeadm upgrade node` first, to update their kubelet configuration.

Here it runs on the single node of `g10-ops`, from 1.36.4 to 1.37.3, the newest 1.37 patch at the time of writing. The new binaries come from `dl.k8s.io` (on real machines you would upgrade the `kubeadm` package from `pkgs.k8s.io`):

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ mkdir -p k8s-1.37.3 && for b in kubeadm kubelet; do curl -sfL -o k8s-1.37.3/$b https://dl.k8s.io/release/v1.37.3/bin/linux/amd64/$b; done; chmod +x k8s-1.37.3/*; ls k8s-1.37.3
kubeadm
kubelet
$ docker cp k8s-1.37.3/kubeadm g10-ops-control-plane:/usr/bin/kubeadm && docker exec g10-ops-control-plane kubeadm version -o short
v1.37.3
$ docker exec g10-ops-control-plane kubeadm upgrade plan 2>/dev/null | sed -n '/Upgrade to the latest stable version/,/kubeadm upgrade apply v1.37/p'
Upgrade to the latest stable version:

COMPONENT                 NODE                    CURRENT   TARGET
kube-apiserver            g10-ops-control-plane   v1.36.4   v1.37.3
kube-controller-manager   g10-ops-control-plane   v1.36.4   v1.37.3
kube-scheduler            g10-ops-control-plane   v1.36.4   v1.37.3
kube-proxy                                        1.36.4    v1.37.3
CoreDNS                                           v1.14.2   v1.14.6
etcd                      g10-ops-control-plane   3.6.8-0   3.7.0-0

You can now apply the upgrade by executing the following command:

	kubeadm upgrade apply v1.37.3
```

`kubeadm upgrade plan` checks the cluster's health, looks up the newest stable versions on the internet, and lists what will change, including etcd (3.6 → 3.7) and CoreDNS. Now apply it. It takes a few minutes, because each static Pod is replaced and checked in turn:

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ docker exec g10-ops-control-plane kubeadm upgrade apply v1.37.3 --yes 2>&1 | grep -E '^\[upgrade\] (SUCCESS|Now please)|upgraded successfully'
[upgrade/staticpods] Component "etcd" upgraded successfully!
[upgrade/staticpods] Component "kube-apiserver" upgraded successfully!
[upgrade/staticpods] Component "kube-controller-manager" upgraded successfully!
[upgrade/staticpods] Component "kube-scheduler" upgraded successfully!
[upgrade] SUCCESS! A control plane node of your cluster was upgraded to "v1.37.3".
[upgrade] Now please proceed with upgrading the rest of the nodes by following the right order.
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion
NAME                    KUBELET
g10-ops-control-plane   v1.36.4
$ kubectl -n kube-system get pods -l tier=control-plane -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image
NAME                                            IMAGE
etcd-g10-ops-control-plane                      registry.k8s.io/etcd:3.7.0-0
kube-apiserver-g10-ops-control-plane            registry.k8s.io/kube-apiserver:v1.37.3
kube-controller-manager-g10-ops-control-plane   registry.k8s.io/kube-controller-manager:v1.37.3
kube-scheduler-g10-ops-control-plane            registry.k8s.io/kube-scheduler:v1.37.3
```

The control plane runs 1.37.3, but the node still reports kubelet **1.36.4**: `kubeadm upgrade apply` never touches the kubelet binary. That is allowed by the skew policy, and it is the next step. On a multi-node cluster you would `kubectl drain` the node first; on this single node, `cordon` (no new Pods) is enough:

```console
$ kubectl config use-context kind-g10-ops
Switched to context "kind-g10-ops".
$ kubectl cordon g10-ops-control-plane
node/g10-ops-control-plane cordoned
$ docker cp k8s-1.37.3/kubelet g10-ops-control-plane:/usr/bin/kubelet && docker exec g10-ops-control-plane systemctl restart kubelet
$ timeout 180 bash -c "until kubectl get node g10-ops-control-plane -o jsonpath='{.status.nodeInfo.kubeletVersion}' 2>/dev/null | grep -q v1.37.3; do sleep 2; done"
$ sleep 5; timeout 300 bash -c 'until kubectl get --raw /readyz >/dev/null 2>&1 && kubectl auth can-i get nodes >/dev/null 2>&1; do sleep 2; done'; echo "API ready"
API ready
$ kubectl uncordon g10-ops-control-plane
node/g10-ops-control-plane uncordoned
$ kubectl wait --for=condition=Ready node/g10-ops-control-plane --timeout=120s
node/g10-ops-control-plane condition met
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion
NAME                    KUBELET
g10-ops-control-plane   v1.37.3
$ kubectl get configmap before-backup -o jsonpath='{.data.state}{"\n"}'
old
```

The node is on 1.37.3, and the data survived the upgrade. Note the wait for the API right after the kubelet restart: the new kubelet computes container hashes differently and restarts the static Pods, including the API server, whose authorizer needs a moment to load RBAC again. In earlier runs, commands issued too early failed with `User "kubernetes-admin" cannot get resource "nodes"`. On a multi-node cluster the other API servers would have served the request. Done with this cluster:

```console
$ kind delete cluster --name g10-ops
Deleting cluster "g10-ops" ...
Deleted nodes: ["g10-ops-control-plane"]
```

### Other ways to upgrade

- **Managed clusters**: you trigger the control-plane upgrade (or let a release channel / maintenance window do it), then upgrade node pools; the provider replaces nodes with surge capacity ([section 12](#12-managed-kubernetes-compared)).
- **Replace nodes instead of upgrading them in place**: new nodes from a new image join, old nodes are drained and deleted. Cluster API, Karpenter and managed node groups work this way. It also patches the OS in the same step.
- **Blue/green clusters**: build a new cluster on the new version, move the workloads (GitOps makes this practical), switch traffic, delete the old cluster. More expensive, but every upgrade is reversible until the switch.
- **kind**: kind clusters cannot be upgraded by kind itself; you recreate them with a newer node image (`kind delete cluster` then `kind create cluster --image kindest/node:v1.37.0@sha256:...`), which is what you normally do for local and CI clusters. The in-place procedure above was shown to practise the real kubeadm workflow.

## 7. Backup and restore of applications with Velero

An etcd snapshot restores the **whole** cluster to a point in time; you cannot use it to bring back one namespace, and it contains no volume data. **Velero** (a CNCF project, version 1.19.0) works at the level of the Kubernetes API:

- a **Backup** collects the objects you select (namespaces, labels, resource types) through the API and stores them as JSON in **object storage** (S3, Azure Blob, GCS, or anything S3-compatible);
- volume data is saved either with **volume snapshots** (CSI snapshots, cloud disk snapshots) or with **file-system backup**: the `node-agent` DaemonSet reads the files of each Pod volume and uploads them with **Kopia** (deduplicated, encrypted, incremental);
- a **Restore** re-creates the objects (optionally into another namespace or another cluster) and the volume data;
- **Schedules** create backups periodically, with a time to live (TTL).

Because it works through the API, Velero also migrates applications between clusters, including from an old cluster to a new one during a blue/green upgrade.

### Object storage: MinIO

Velero needs an object storage bucket. In the cloud you would use S3, Blob Storage or GCS. Here, **MinIO** runs inside the cluster and speaks the S3 API. MinIO's own registries no longer publish free images, so this uses the Chainguard build, pinned by digest. A small init container creates the bucket directory, which MinIO serves as the bucket `velero`; it runs as MinIO's user (65532), otherwise MinIO cannot write into it and every upload fails with `Access Denied`:

```yaml
# file: velero/minio.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: minio
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: minio
  namespace: minio
spec:
  replicas: 1
  selector: {matchLabels: {app: minio}}
  template:
    metadata: {labels: {app: minio}}
    spec:
      initContainers:
        - name: make-bucket
          image: busybox:1.37
          command: [mkdir, -p, /data/velero]
          securityContext: {runAsUser: 65532, runAsGroup: 65532}
          volumeMounts: [{name: data, mountPath: /data}]
      containers:
        - name: minio
          image: cgr.dev/chainguard/minio@sha256:b76ffa2ab2e8ce1e2616995370c6c512c8acca40643f3c4240be6b1a67ae504c
          args: [server, /data]
          env:
            - {name: MINIO_ROOT_USER, value: velero}
            - {name: MINIO_ROOT_PASSWORD, value: velero-secret-key}
          ports: [{containerPort: 9000, name: s3}]
          readinessProbe:
            httpGet: {path: /minio/health/ready, port: s3}
          volumeMounts: [{name: data, mountPath: /data}]
      volumes:
        - name: data
          emptyDir: {}            # a demo: real backup storage lives outside the cluster
---
apiVersion: v1
kind: Service
metadata:
  name: minio
  namespace: minio
spec:
  selector: {app: minio}
  ports: [{port: 9000, targetPort: s3, name: s3}]
```

```text
# file: velero/credentials-velero
[default]
aws_access_key_id = velero
aws_secret_access_key = velero-secret-key
```

Backups stored **inside** the cluster they protect are useless when the cluster is lost: this layout is only for the demo. In production the bucket is in another account or region, with versioning and object lock against deletion.

### Installing Velero

The `velero` command-line tool installs the server (a Deployment and the `node-agent` DaemonSet) and the S3 plug-in, and talks to the server through custom resources (`Backup`, `Restore`, `Schedule`, `BackupStorageLocation`). The plug-in version must match the server: plug-in 1.15 goes with Velero 1.19.

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ mkdir -p bin && curl -sfL https://github.com/vmware-tanzu/velero/releases/download/v1.19.0/velero-v1.19.0-linux-amd64.tar.gz | tar xz -C bin --strip-components=1 velero-v1.19.0-linux-amd64/velero
$ bin/velero version --client-only | head -2
Client:
	Version: v1.19.0
$ kubectl apply -f velero/minio.yaml
namespace/minio created
deployment.apps/minio created
service/minio created
$ kubectl -n minio rollout status deployment/minio --timeout=300s | tail -1
deployment "minio" successfully rolled out
$ bin/velero install --provider aws --plugins velero/velero-plugin-for-aws:v1.15.0 --bucket velero --secret-file velero/credentials-velero --use-volume-snapshots=false --backup-location-config region=minio,s3ForcePathStyle=true,s3Url=http://minio.minio.svc:9000 --use-node-agent --default-volumes-to-fs-backup --wait 2>&1 | tail -1
Velero is installed! ⛵ Use 'kubectl logs deployment/velero -n velero' to view the status.
$ kubectl -n velero wait --for=jsonpath='{.status.phase}'=Available backupstoragelocation/default --timeout=180s
backupstoragelocation.velero.io/default condition met
$ kubectl -n velero get deployment,daemonset -o name
deployment.apps/velero
daemonset.apps/node-agent
```

The options: `s3ForcePathStyle` and `s3Url` point the AWS plug-in at MinIO; `--use-volume-snapshots=false` because kind has no snapshot-capable storage; `--use-node-agent` installs the file-system backup DaemonSet; `--default-volumes-to-fs-backup` backs up every Pod volume with Kopia unless a Pod opts out.

### An application with data

The application is a PostgreSQL database in namespace `shop`. Two details matter for Velero:

- The volume uses a StorageClass that creates **`local`** PersistentVolumes. kind's default class creates `hostPath` volumes, and Velero's file-system backup **skips hostPath volumes** (the backup completes with the warning `is a hostPath volume which is not supported for pod volume backup`, and the restored database is empty). The provisioner creates `local` volumes when the StorageClass has the annotation `defaultVolumeType: local`.
- A **backup hook** runs `CHECKPOINT` in the database just before its volume is copied, so the files on disk are as fresh as possible. For strict consistency use a logical dump (`pg_dump`) in a pre-hook, or database-native backups (WAL archiving, an operator such as CloudNativePG): copying the files of a running database is crash-consistent at best.

```yaml
# file: velero/shop.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-volume
  annotations:
    defaultVolumeType: local         # local-path provisioner: create "local" PVs, not hostPath
provisioner: rancher.io/local-path
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: v1
kind: Secret
metadata: {name: db, namespace: shop}
stringData: {POSTGRES_PASSWORD: shop-password, POSTGRES_DB: orders}
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: db, namespace: shop}
spec:
  serviceName: db
  replicas: 1
  selector: {matchLabels: {app: db}}
  template:
    metadata:
      labels: {app: db}
      annotations:
        pre.hook.backup.velero.io/command: '["psql", "-U", "postgres", "-c", "CHECKPOINT"]'
    spec:
      containers:
        - name: postgres
          image: postgres:18.7-alpine
          envFrom: [{secretRef: {name: db}}]
          env: [{name: PGDATA, value: /var/lib/postgresql/data/pgdata}]
          readinessProbe:
            exec: {command: [pg_isready, -h, 127.0.0.1, -U, postgres]}
            periodSeconds: 2
          volumeMounts: [{name: data, mountPath: /var/lib/postgresql/data}]
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        storageClassName: local-volume
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 1Gi}}
```

The readiness probe uses `-h 127.0.0.1` on purpose: the image's entrypoint first starts a temporary server on the Unix socket only (to run init scripts), stops it, then starts the real one. `pg_isready` on the socket says "ready" during that first phase, and a client connecting then gets `the database system is shutting down`.

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl apply -f velero/shop.yaml
storageclass.storage.k8s.io/local-volume created
namespace/shop created
secret/db created
statefulset.apps/db created
$ kubectl -n shop rollout status statefulset/db --timeout=300s | tail -1
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n shop exec db-0 -- psql -U postgres -d orders -c "CREATE TABLE orders (id int PRIMARY KEY, item text); INSERT INTO orders VALUES (1, 'book'), (2, 'lamp');"
CREATE TABLE
INSERT 0 2
$ kubectl get pv -o custom-columns=CLAIM:.spec.claimRef.name,TYPE:.spec.local.path | sed -E 's|/var/local-path-provisioner/.*|local|'
CLAIM       TYPE
data-db-0   local
```

### Back up, lose, restore

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ bin/velero backup create shop-1 --include-namespaces shop --wait | tail -1
Backup completed with status: Completed. You may check for more information using the commands `velero backup describe shop-1` and `velero backup logs shop-1`.
$ kubectl -n velero exec deployment/velero -c velero -- /velero backup describe shop-1 --details | grep -E "^Phase|Items backed up|Hooks(Attempted|Failed)|shop/db-0: data" | sed -E 's/\(size: [0-9]+, incremental size: [0-9]+\)/(size: <bytes>)/'
Phase:  Completed
Items backed up:              <any>
      shop/db-0: data (size: <bytes>)
HooksAttempted:  1
HooksFailed:     0
$ kubectl delete namespace shop
namespace "shop" deleted
$ kubectl get namespace shop
Error from server (NotFound): namespaces "shop" not found
$ bin/velero restore create shop-1-restore --from-backup shop-1 --wait | tail -1
Restore completed with status: Completed. You may check for more information using the commands `velero restore describe shop-1-restore` and `velero restore logs shop-1-restore`.
$ kubectl -n shop rollout status statefulset/db --timeout=300s | tail -1
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n shop exec db-0 -c postgres -- psql -U postgres -d orders -c "SELECT * FROM orders ORDER BY id"
 id | item
----+------
  1 | book
  2 | lamp
(2 rows)
```

The namespace, the StatefulSet, the Secret, the PVC and the data came back. During the restore, Velero adds an init container (`restore-wait`) to the Pod that waits until the node-agent has written the files back into the new volume, so PostgreSQL starts on the restored data.

`velero backup describe` runs **inside** the Velero Pod here, because the CLI downloads details from the bucket with URLs that use the in-cluster name `minio.minio.svc`, which a laptop cannot resolve (in production the bucket has a public endpoint, or you set `publicUrl` in the BackupStorageLocation).

### Schedules and what to back up

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ bin/velero schedule create shop-nightly --schedule="0 2 * * *" --include-namespaces shop --ttl 720h
Schedule "shop-nightly" created successfully.
$ kubectl -n velero get schedule shop-nightly -o jsonpath='{.spec.schedule} ttl={.spec.template.ttl}{"\n"}'
0 2 * * * ttl=720h0m0s
$ bin/velero schedule delete shop-nightly --confirm
Schedule deleted: shop-nightly
```

Guidelines:

- Back up **by namespace or label** for application restores, and the **whole cluster** (all namespaces, cluster-scoped resources like CRDs, ClusterRoles, StorageClasses) for disaster recovery.
- Keep the **cluster's configuration in Git** anyway (GitOps, [guide 07](07-packaging-and-delivery.md)): a new cluster can be rebuilt from Git, and Velero then only needs to bring back the state that is not in Git (volumes, custom resources created at run time, Secrets from external systems).
- Restore into a **test** namespace or cluster regularly (`--namespace-mappings shop:shop-restore-test`); an untested backup is a hope, not a backup.
- Velero restores **resources that exist** only if you ask (`--existing-resource-policy=update`); by default it skips them.

## 8. Node maintenance

Nodes need maintenance: OS patches, kernel upgrades, kubelet upgrades, hardware replacement. The safe sequence is always:

1. **`kubectl cordon <node>`**: mark the node unschedulable; running Pods are untouched.
2. **`kubectl drain <node>`**: cordon, then **evict** every Pod (except DaemonSet Pods and static Pods) through the Eviction API, which respects **PodDisruptionBudgets**. Controllers re-create the evicted Pods on other nodes.
3. Do the maintenance (reboot, upgrade, replace).
4. **`kubectl uncordon <node>`**: allow scheduling again. Pods do **not** move back by themselves; new Pods and later rollouts use the node again (or a descheduler rebalances).

A **PodDisruptionBudget** (PDB) limits voluntary disruptions of a set of Pods: `minAvailable` (how many must stay up) or `maxUnavailable` (how many may be down). Drains, node upgrades in managed services and the cluster autoscaler all respect it. A PDB that can never be satisfied blocks maintenance:

```yaml
# file: maintenance/web.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: maint
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: maint
spec:
  replicas: 4
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      topologySpreadConstraints:          # two Pods on each worker
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          nodeTaintsPolicy: Honor         # ignore the (tainted) control-plane nodes
          labelSelector: {matchLabels: {app: web}}
      containers:
        - name: web
          image: nginx:1.30-alpine
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: maint
spec:
  minAvailable: 4                         # "never lose a Pod": blocks every drain
  selector: {matchLabels: {app: web}}
```

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl apply -f maintenance/web.yaml
namespace/maint created
deployment.apps/web created
poddisruptionbudget.policy/web created
$ kubectl -n maint rollout status deployment/web --timeout=180s | tail -1
deployment "web" successfully rolled out
$ kubectl -n maint get pods -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
      2 g10-worker
      2 g10-worker2
$ kubectl drain g10-worker --ignore-daemonsets --delete-emptydir-data --timeout=20s 2>&1 | grep -m1 -o "Cannot evict pod as it would violate the pod's disruption budget"
Cannot evict pod as it would violate the pod's disruption budget
$ kubectl get node g10-worker -o custom-columns=NAME:.metadata.name,UNSCHEDULABLE:.spec.unschedulable
NAME         UNSCHEDULABLE
g10-worker   true
$ kubectl -n maint get pdb web -o custom-columns=NAME:.metadata.name,MIN:.spec.minAvailable,ALLOWED:.status.disruptionsAllowed
NAME   MIN   ALLOWED
web    4     0
```

The drain cordoned the node, then retried the evictions until its timeout: the PDB allows zero disruptions. In a managed upgrade this shows up as a node pool upgrade stuck for hours. Fix the PDB to allow one Pod down at a time, and the drain succeeds:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl -n maint patch pdb web --type=json -p '[{"op":"remove","path":"/spec/minAvailable"},{"op":"add","path":"/spec/maxUnavailable","value":1}]'
poddisruptionbudget.policy/web patched
$ kubectl drain g10-worker --ignore-daemonsets --delete-emptydir-data --timeout=180s > /dev/null 2>&1; echo "drain exit code $?"
drain exit code 0
$ kubectl -n maint get pods -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
      4 g10-worker2
$ kubectl uncordon g10-worker
node/g10-worker uncordoned
$ kubectl -n maint get pods -o custom-columns=NODE:.spec.nodeName --no-headers | sort | uniq -c
      4 g10-worker2
$ kubectl delete namespace maint
namespace "maint" deleted
```

All four Pods now run on `g10-worker2`. The topology spread constraint did not block them, because a cordoned node is excluded from the spread calculation. Note `nodeTaintsPolicy: Honor` in the constraint: by default, spreading counts every node that matches the Pod's node selection, **including tainted nodes the Pod cannot run on**. Without it the three empty control-plane nodes count as domains with zero Pods, `maxSkew: 1` cannot be satisfied, and two of the four Pods stay `Pending`, which is what happened on the first run of this example. And after `uncordon`, nothing moved back: Kubernetes never moves running Pods by itself.

Notes for real clusters:

- Drain with `--ignore-daemonsets` (DaemonSet Pods would be re-created at once anyway) and `--delete-emptydir-data` (acknowledging that `emptyDir` data is lost).
- Pods without a controller (bare Pods) are not re-created anywhere; `drain` refuses to delete them without `--force`.
- Pods with long `terminationGracePeriodSeconds` slow drains down; drains wait for them ([guide 02](02-workloads.md) covers graceful shutdown).
- **Graceful node shutdown** (`shutdownGracePeriod` in the kubelet configuration) lets the kubelet terminate Pods cleanly when the OS shuts down, for unplanned reboots.
- Tools like **kured** (reboot after OS updates, one node at a time) and the cluster autoscaler's scale-down use the same cordon/drain mechanics.

## 9. Certificates

kubeadm clusters run on certificates: the API server's serving certificate, client certificates for the controller manager, the scheduler, the admin kubeconfig, the API server's connections to etcd and to kubelets, etcd's peer and server certificates, and the front proxy used by aggregated APIs. Their lifetimes:

- the three **CAs**: 10 years;
- everything kubeadm signs: **1 year**;
- kubelet client certificates: rotated automatically by the kubelet (`rotateCertificates: true`) before they expire.

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker exec g10-control-plane kubeadm certs check-expiration 2>/dev/null | sed -E 's/[A-Z][a-z]{2} [0-9]{2}, [0-9]{4} [0-9:]{5} UTC/<date>/' | sed -n '3,15p;17,21p'

CERTIFICATE                EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf                 <date>   364d            ca                      no
apiserver                  <date>   364d            ca                      no
apiserver-etcd-client      <date>   364d            etcd-ca                 no
apiserver-kubelet-client   <date>   364d            ca                      no
controller-manager.conf    <date>   364d            ca                      no
etcd-healthcheck-client    <date>   364d            etcd-ca                 no
etcd-peer                  <date>   364d            etcd-ca                 no
etcd-server                <date>   364d            etcd-ca                 no
front-proxy-client         <date>   364d            front-proxy-ca          no
scheduler.conf             <date>   364d            ca                      no
super-admin.conf           <date>   364d            ca                      no
CERTIFICATE AUTHORITY   EXPIRES                  RESIDUAL TIME   EXTERNALLY MANAGED
ca                      <date>   9y              no
etcd-ca                 <date>   9y              no
front-proxy-ca          <date>   9y              no
$ docker exec g10-worker ls -l /var/lib/kubelet/pki/ | awk '{print $9, $10, $11}' | sed -E 's/[0-9]{4}-[0-9]{2}-[0-9]{2}-[0-9]{2}-[0-9]{2}-[0-9]{2}/<timestamp>/' | grep -v '^ *$'
kubelet-client-<timestamp>.pem
kubelet-client-current.pem -> /var/lib/kubelet/pki/kubelet-client-<timestamp>.pem
kubelet.crt
kubelet.key
```

The kubelet keeps its rotating client certificate as `kubelet-client-<timestamp>.pem` with a `kubelet-client-current.pem` symlink to the newest. kubeadm renews **all** its certificates during every `kubeadm upgrade apply`, so a cluster upgraded at least once a year never sees them expire. A cluster that is not upgraded needs a manual renewal:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ docker exec g10-control-plane kubeadm certs renew all 2>&1 | tail -1
Done renewing certificates. You must restart the kube-apiserver, kube-controller-manager, kube-scheduler and etcd, so that they can use the new certificates.
$ docker exec g10-control-plane sh -c 'mkdir -p /etc/kubernetes/manifests-paused && mv /etc/kubernetes/manifests/*.yaml /etc/kubernetes/manifests-paused/ && sleep 20 && mv /etc/kubernetes/manifests-paused/*.yaml /etc/kubernetes/manifests/'
$ timeout 300 bash -c 'until kubectl get --raw /readyz >/dev/null 2>&1; do sleep 2; done'; echo "API ready"
API ready
$ timeout 300 bash -c 'until kubectl -n kube-system wait --for=condition=Ready pod -l tier=control-plane --field-selector spec.nodeName=g10-control-plane --timeout=10s >/dev/null 2>&1; do sleep 3; done'; echo "control plane on g10-control-plane ready"
control plane on g10-control-plane ready
```

The renewal only writes new files: the static Pods must be restarted to load them, which moving the manifests out and back does (on one control-plane node at a time; the other two kept the API available). Then, on every control-plane node, copy the renewed `/etc/kubernetes/admin.conf` to wherever admins keep their kubeconfig.

What goes wrong in practice:

- An **expired API server certificate** makes every client fail with `x509: certificate has expired or is not yet valid`. Monitor expiry (`kubeadm certs check-expiration`, or the `apiserver_client_certificate_expiration_seconds` metric, or blackbox probes).
- An expired **front-proxy** or **etcd** certificate breaks aggregated APIs or the whole control plane in less obvious ways.
- **Rotating a CA** is a multi-step procedure (trust both old and new CAs, reissue everything, drop the old CA); plan it years ahead, or rebuild the cluster.
- On managed clusters, control-plane certificates are the provider's problem; your problem are certificates for workloads (use cert-manager) and any client certificates you hand out (prefer OIDC users, [guide 06](06-security.md)).

## 10. Multi-tenancy

Several teams (or customers) sharing one cluster is **multi-tenancy**. Kubernetes gives you building blocks; combined, they give **soft multi-tenancy**, enough for teams of the same company. **Hard** isolation between mutually untrusted tenants needs more (separate clusters, virtual clusters, sandboxed runtimes).

The standard pattern is **namespace as a service**: each team gets one or more namespaces with:

| Building block | Purpose | Guide |
|---|---|---|
| Namespace + labels | The unit of ownership and policy | [01](01-concepts-and-first-cluster.md) |
| RBAC: RoleBinding of the built-in `edit` (or a custom) ClusterRole | Team members can work only in their namespaces | [06](06-security.md) |
| ResourceQuota | Caps total CPU, memory, object counts per namespace | [05](05-scheduling-resources-autoscaling.md) |
| LimitRange | Defaults and limits per container, so every Pod has requests | [05](05-scheduling-resources-autoscaling.md) |
| NetworkPolicy | Default deny between namespaces; allow what is needed | [03](03-networking.md), [06](06-security.md) |
| Pod Security Admission | `restricted` profile on tenant namespaces | [06](06-security.md) |
| Admission policies | Rules like "only images from our registry" | [06](06-security.md), [09](09-extending-kubernetes.md) |
| Separate node pools (taints, node affinity) | Noisy or sensitive tenants on their own machines | [05](05-scheduling-resources-autoscaling.md) |

A tenant template:

```yaml
# file: tenancy/team-a.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    tenant: team-a
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-a-edit
  namespace: team-a
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: edit}
subjects:
  - {apiGroup: rbac.authorization.k8s.io, kind: Group, name: team-a}
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a
  namespace: team-a
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.memory: 4Gi
    pods: "20"
    services.loadbalancers: "0"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: team-a
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 50m, memory: 64Mi}
      default: {memory: 128Mi}
      max: {memory: 1Gi}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: same-tenant-only
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {tenant: team-a}
```

`team-b` is the same file with `team-a` replaced by `team-b`. kind's default CNI (kindnet) enforces NetworkPolicies, so the isolation can be tested:

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl apply -f tenancy/team-a.yaml
namespace/team-a created
rolebinding.rbac.authorization.k8s.io/team-a-edit created
resourcequota/team-a created
limitrange/defaults created
networkpolicy.networking.k8s.io/same-tenant-only created
$ sed 's/team-a/team-b/g' tenancy/team-a.yaml | kubectl apply -f -
namespace/team-b created
rolebinding.rbac.authorization.k8s.io/team-b-edit created
resourcequota/team-b created
limitrange/defaults created
networkpolicy.networking.k8s.io/same-tenant-only created
$ kubectl auth can-i create deployments -n team-a --as=alice --as-group=team-a
yes
$ kubectl auth can-i create deployments -n team-b --as=alice --as-group=team-a
no
$ kubectl auth can-i list nodes --as=alice --as-group=team-a
Warning: resource 'nodes' is not namespace scoped

no
```

`alice` (in group `team-a`) can work in `team-a` only, and cannot even list nodes. Now a test server in each namespace. Because the namespaces enforce the `restricted` Pod Security profile, the Pod must run as non-root, drop all capabilities and use a seccomp profile:

```yaml
# file: tenancy/api.yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  labels: {app: api}
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: api
      image: busybox:1.37
      command: ["sh", "-c", "mkdir -p /tmp/www && echo hello from $(hostname) > /tmp/www/index.html && httpd -f -p 8080 -h /tmp/www"]
      ports: [{containerPort: 8080}]
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
      securityContext:
        allowPrivilegeEscalation: false
        capabilities: {drop: [ALL]}
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports: [{port: 80, targetPort: 8080}]
```

```yaml
# file: tenancy/greedy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: greedy
spec:
  replicas: 3
  selector: {matchLabels: {app: greedy}}
  template:
    metadata: {labels: {app: greedy}}
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: app
          image: busybox:1.37
          command: [sleep, "3600"]
          resources:
            requests: {cpu: "1", memory: 64Mi}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
```

A probe Pod calls both services from `team-a`:

```yaml
# file: tenancy/probe.yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe
spec:
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile: {type: RuntimeDefault}
  containers:
    - name: probe
      image: busybox:1.37
      command:
        - sh
        - -c
        - |
          # wait until both names resolve (DNS can be slow right after the Pod starts)
          for n in api.team-a.svc.cluster.local api.team-b.svc.cluster.local; do
            until nslookup "$n" >/dev/null 2>&1; do sleep 1; done
          done
          # policies are enforced asynchronously: a brand-new Pod may be blocked for a moment
          for i in $(seq 15); do
            wget -qO- -T 3 http://api.team-a.svc.cluster.local/ 2>/dev/null && break
            sleep 2
          done
          wget -qO- -T 3 http://api.team-b.svc.cluster.local/ || echo team-b is unreachable
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
      securityContext:
        allowPrivilegeEscalation: false
        capabilities: {drop: [ALL]}
```

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl -n team-a apply -f tenancy/api.yaml
pod/api created
service/api created
$ kubectl -n team-b apply -f tenancy/api.yaml
pod/api created
service/api created
$ kubectl -n team-a wait --for=condition=Ready pod/api --timeout=120s
pod/api condition met
$ kubectl -n team-b wait --for=condition=Ready pod/api --timeout=120s
pod/api condition met
$ kubectl -n team-a apply -f tenancy/probe.yaml
pod/probe created
$ kubectl -n team-a wait --for=jsonpath='{.status.phase}'=Succeeded pod/probe --timeout=120s
pod/probe condition met
$ kubectl -n team-a logs probe
hello from api
wget: download timed out
team-b is unreachable
$ kubectl -n team-a run root-pod --image=busybox:1.37 -- sleep 60
Error from server (Forbidden): pods "root-pod" is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "root-pod" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "root-pod" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "root-pod" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "root-pod" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
$ kubectl -n team-a apply -f tenancy/greedy.yaml
deployment.apps/greedy created
$ kubectl -n team-a wait --for=jsonpath='{.status.readyReplicas}'=1 deployment/greedy --timeout=120s > /dev/null
$ kubectl -n team-a get deployment greedy -o jsonpath='{.status.readyReplicas} ready of {.spec.replicas}{"\n"}'
1 ready of 3
$ kubectl -n team-a get events --field-selector reason=FailedCreate -o custom-columns=MESSAGE:.message | grep -m1 -o 'exceeded quota: team-a, requested: requests.cpu=1, used: requests.cpu=[0-9]*m*, limited: requests.cpu=2'
exceeded quota: team-a, requested: requests.cpu=1, used: requests.cpu=1010m, limited: requests.cpu=2
$ kubectl -n team-a get resourcequota team-a -o jsonpath='{.status.used.requests\.cpu} of {.status.hard.requests\.cpu} CPU requested{"\n"}'
1010m of 2 CPU requested
$ kubectl delete namespace team-a team-b
namespace "team-a" deleted
namespace "team-b" deleted
```

What the tenant template achieved:

- Inside `team-a`, the probe reached `api.team-a`; the call to `team-b` timed out, because `team-b`'s policy only admits traffic from namespaces labelled `tenant: team-b`. The retry loop in the probe is there for a real reason: the network plug-in applies policies asynchronously, and in some test runs the first requests of the brand-new probe Pod were dropped even towards its own namespace, until the plug-in had learned the Pod's IP address. Clients should retry anyway.
- A Pod that violates the `restricted` profile (`root-pod`) was rejected at admission.
- The quota let only one `greedy` replica in: the `api` Pod requests 10m (the finished `probe` Pod no longer counts), one 1-CPU replica brings the total to 1010m, and a second would exceed the 2 CPUs. The API accepted the Deployment, but the ReplicaSet controller could not create the other Pods, and the reason is only visible in **events** (a classic "my Deployment has fewer Pods than replicas" puzzle).

### Beyond namespaces

- **Hierarchical namespaces and tenant operators.** **Capsule** (0.15) groups namespaces into a `Tenant` object owned by a team, which can then create its own namespaces that automatically get the tenant's quotas, network policies, allowed registries and storage classes. It is a policy layer on one shared control plane.
- **Virtual clusters.** **vcluster** (0.38) runs a complete Kubernetes control plane (API server, controller manager, its own etcd or SQLite) *inside a namespace* of the host cluster. Tenants get their own API, CRDs and cluster-admin rights; a syncer copies their Pods into the host namespace to run them. Good for CI environments, development clusters, and tenants who need cluster-scoped resources, at the cost of one small control plane per tenant.
- **Separate clusters.** The strongest isolation (separate control planes, nodes, failure domains), usually managed as a fleet (Cluster API, GitOps, managed services). The cost is operations and money per cluster.
- **Sandboxed runtimes** (gVisor, Kata Containers via `RuntimeClass`) add kernel-level isolation for untrusted code on shared nodes.

None of these replace the basics: per-tenant RBAC, quotas, network policies and Pod Security apply inside every option.

## 11. Cost management

In Kubernetes, the bill follows **requests**, not usage: the scheduler places Pods by their requests, and the cluster autoscaler adds nodes when requests do not fit. A Pod that requests 2 CPUs and uses 50m still blocks 2 CPUs. Right-sizing requests is therefore the first and biggest lever.

### Measuring requests against usage

metrics-server provides current CPU and memory usage (it is also what the HPA uses):

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml > /dev/null
$ kubectl -n kube-system patch deployment metrics-server --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]' > /dev/null
$ kubectl -n kube-system rollout status deployment/metrics-server --timeout=300s | tail -1
deployment "metrics-server" successfully rolled out
$ timeout 300 bash -c 'until kubectl top pods -n velero 2>/dev/null | grep -q "^velero-"; do sleep 3; done'; echo "metrics available"
metrics available
```

This script compares, for each container, what it requests with what it uses right now:

```bash
# file: cost/requests-vs-usage.sh
# Usage: requests-vs-usage.sh NAMESPACE
# Prints CPU and memory requests next to current usage, per Pod.
set -eu
ns=$1
printf "%-28s %12s %10s %12s %10s\n" POD CPU_REQUEST CPU_USED MEM_REQUEST MEM_USED
kubectl -n "$ns" top pods --no-headers | while read -r pod cpu mem; do
  req=$(kubectl -n "$ns" get pod "$pod" -o jsonpath='{range .spec.containers[*]}{.resources.requests.cpu}/{.resources.requests.memory} {end}')
  printf "%-28s %12s %10s %12s %10s\n" "$pod" "${req%%/*}" "$cpu" "$(echo "${req#*/}" | tr -d ' ')" "$mem"
done
```

```console
$ kubectl config use-context kind-g10
Switched to context "kind-g10".
$ bash cost/requests-vs-usage.sh velero | grep -v node-agent | sed -E 's/velero-[a-z0-9]+-[a-z0-9]+/velero-<hash>/' | awk '{print $1, $2, $4}' | column -t
POD            CPU_REQUEST  MEM_REQUEST
velero-<hash>  500m         128Mi
$ kubectl -n velero get deployment velero -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
{"limits":{"cpu":"1","memory":"512Mi"},"requests":{"cpu":"500m","memory":"128Mi"}}
```

(The usage columns are left out above because they change every second; run the script yourself to see them.) Velero's installer sets requests of 500m CPU and 128Mi memory for the server, while an idle Velero uses a few millicores. Multiply such gaps by hundreds of Deployments and you have the typical cluster that is "full" at 15% real utilisation.

### Levers, from cheap to elaborate

1. **Right-size requests** from observed usage (p95 over a week, not a moment): the **Vertical Pod Autoscaler** in recommendation mode (`updateMode: "Off"`) computes recommendations without changing anything ([guide 05](05-scheduling-resources-autoscaling.md)); Goldilocks presents them per namespace.
2. **Set memory limits equal to requests** for predictable behaviour, and avoid CPU limits unless you need them (they cause throttling while the node is idle).
3. **Scale with demand**: HPA or KEDA for Pods, the cluster autoscaler or **Karpenter** for nodes; scale non-production environments to zero at night.
4. **Bin packing**: fewer, larger nodes waste less per-node overhead (DaemonSets, system reservations); a scheduler profile with `MostAllocated` scoring packs Pods tighter ([guide 09](09-extending-kubernetes.md) shows one).
5. **Cheaper capacity**: spot/preemptible nodes for stateless and batch workloads (with PDBs and enough replicas), ARM nodes, committed-use discounts for the baseline.
6. **Storage and network**: delete orphaned PersistentVolumes (`reclaimPolicy: Retain` leftovers), use the right disk classes, watch cross-zone traffic (topology-aware routing).
7. **Show the cost**: per-namespace or per-label cost reports make teams care.

### OpenCost

**OpenCost** (a CNCF incubating project, version 2.5) is the open standard for Kubernetes cost allocation. It runs in the cluster, reads Prometheus metrics (requests, usage, node prices from the cloud's pricing API or a custom price sheet) and attributes cost to namespaces, labels, Deployments and Pods, including idle cost (capacity nobody requested). Kubecost, the commercial product built on it, and the cost views of the cloud providers (GKE cost allocation, AKS cost analysis, EKS split cost allocation) provide similar reports. It was not installed for this guide: on kind there are no real prices, so the numbers would be meaningless. Installation is a Helm chart plus Prometheus ([guide 08](08-observability-and-troubleshooting.md)).

## 12. Managed Kubernetes compared

None of this section was run: it needs cloud accounts. On a managed service the provider runs the control plane (API servers, etcd, controllers), patches it, backs it up and keeps it highly available; you manage node pools (or let the provider do that too), workloads and upgrades timing.

| | Amazon EKS | Azure AKS | Google GKE |
|---|---|---|---|
| Control plane | Managed, multi-AZ; paid per cluster-hour | Managed; free tier or paid Standard/Premium tier with SLA | Managed; a monthly free-tier credit covers one zonal or Autopilot cluster, paid otherwise; regional clusters for HA |
| Nodes | Managed node groups, self-managed groups, **Fargate** (serverless Pods), **EKS Auto Mode** (AWS manages nodes with Karpenter) | Node pools on VM Scale Sets, virtual nodes (ACI), **AKS Automatic** | Node pools, **Autopilot** (Google manages nodes; you pay per Pod request) |
| Networking | **VPC CNI**: Pods get real VPC IPs (watch IP exhaustion; prefix delegation helps); Cilium-based options | **Azure CNI** (VNet IPs), **Azure CNI Overlay**, **Azure CNI powered by Cilium**; kubenet is being retired | **VPC-native** (alias IPs); **GKE Dataplane V2** (Cilium-based, eBPF, NetworkPolicy built in) |
| Load balancing | AWS Load Balancer Controller: NLB for Services, ALB for Ingress/Gateway | Azure Load Balancer for Services; Application Gateway for Containers for Ingress/Gateway | Cloud Load Balancing; GKE Gateway controller built in |
| Identity for users | IAM principals mapped with **EKS access entries** (the old `aws-auth` ConfigMap is legacy) | **Microsoft Entra ID** integration, Azure RBAC for Kubernetes | Google accounts/groups via IAM, plus Kubernetes RBAC |
| Identity for Pods | **EKS Pod Identity** (or IRSA, IAM roles for service accounts) | **Microsoft Entra Workload ID** | **Workload Identity Federation for GKE** |
| Storage | EBS CSI, EFS CSI, FSx | Azure Disk CSI, Azure Files CSI, Azure Blob CSI | Persistent Disk / Hyperdisk CSI, Filestore CSI |
| Upgrades | You start control-plane upgrades (one minor at a time); node groups follow; **extended support** costs extra after standard support ends | Auto-upgrade channels (patch, stable, rapid, node-image); planned maintenance windows; long-term support option | **Release channels** (rapid, regular, stable, extended) with automatic upgrades, maintenance windows and exclusions |
| Version support | About 14 months standard, plus 12 months extended (paid) | About 12 months, plus LTS (paid, Premium tier) | About 14 months, plus extended channel |
| Observability | CloudWatch Container Insights, Amazon Managed Prometheus | Azure Monitor, Managed Prometheus, Container Insights | Cloud Logging/Monitoring, Managed Service for Prometheus |

What stays your responsibility everywhere: choosing **when** to upgrade (and testing it), node OS upgrades unless automated, your workloads' availability (replicas, PDBs, topology spread), application backups (Velero works on all three, with the provider's object storage and disk snapshots), RBAC and Pod identity, network policies, and cost.

How to choose: usually by the cloud your organisation already uses. Differences that matter in practice are the networking model (Pod IPs from the VPC or an overlay), the identity integration, the upgrade cadence and automation, and the serverless options (Fargate, Autopilot, AKS Automatic) if you do not want to manage nodes at all.

## 13. Disaster recovery strategy

A disaster recovery (DR) plan starts with two numbers per application, agreed with the business:

- **RPO** (recovery point objective): how much data you may lose, measured in time. Daily backups mean an RPO of up to 24 hours.
- **RTO** (recovery time objective): how long the service may be down.

Then decide what failure you are planning for, because each needs a different answer:

| Failure | Example | Recovery |
|---|---|---|
| Bad change | A wrong manifest deleted a Deployment | GitOps revert; `kubectl rollout undo`; Velero restore of one namespace |
| Lost data | A bug corrupted the database | Database point-in-time recovery; Velero volume backup; storage snapshots |
| Lost node / zone | Hardware failure, zone outage | Replicas spread over zones, PDBs, multi-zone control plane: no manual action |
| Lost control plane | etcd quorum lost, cluster corrupted | etcd snapshot restore (self-managed); or rebuild the cluster from Git + Velero |
| Lost region / account | Region outage, compromised cloud account | A second cluster in another region (warm or cold), with backups replicated to another account |
| Ransomware / malicious deletion | Attacker deletes clusters and backups | Immutable backups (object lock), separate credentials for the backup account |

Building blocks of a solid strategy:

1. **Everything declarative in Git**: cluster configuration (Terraform/Cluster API), add-ons, applications (Argo CD/Flux). A new cluster becomes reproducible in minutes to hours.
2. **State backed up separately**: databases with their native tools (WAL archiving, managed database backups), volumes with snapshots or Velero, etcd snapshots for self-managed control planes, Secrets in an external manager (Vault, cloud secret stores) rather than only in the cluster.
3. **Backups off-site and immutable**: another region and account, versioning, object lock, encryption, retention.
4. **Runbooks**: written, step-by-step procedures for each scenario above (who decides, which commands, how to verify).
5. **Drills**: restore regularly into a scratch cluster and measure the real RTO. The first restore should never be during the disaster. This guide's sections 5 and 7 are small drills.
6. **Active-active or active-passive across clusters** for the strictest RTOs: global load balancing in front of two clusters, data replicated by the database layer.

## 14. Production readiness checklist

Cluster:

- [ ] Control plane: 3+ nodes across zones (or a managed control plane), API behind a redundant load balancer.
- [ ] etcd: odd member count, SSD storage, regular snapshots copied off-site, a tested restore procedure.
- [ ] Version: a supported Kubernetes minor; an upgrade plan for the next one; deprecated API usage checked.
- [ ] Certificates: expiry monitored; renewal (or yearly upgrades) planned.
- [ ] Nodes: automated OS patching (kured, node image upgrades), graceful node shutdown configured, enough headroom to drain one node (or one zone).
- [ ] Autoscaling: cluster autoscaler or Karpenter, with sane limits.
- [ ] Add-ons pinned and upgraded deliberately: CNI, CSI, DNS, ingress/gateway, cert-manager, metrics-server.

Security ([guide 06](06-security.md)):

- [ ] Users through OIDC/cloud IAM; no shared admin kubeconfigs; RBAC least privilege; break-glass procedure.
- [ ] Pod Security `restricted` (or `baseline` with exceptions) enforced on application namespaces.
- [ ] Default-deny NetworkPolicies; egress controlled.
- [ ] Secrets encrypted at rest; external secret manager for sensitive values.
- [ ] Images from trusted registries, scanned and signed; admission policy enforcing it.
- [ ] Audit logging enabled and shipped.

Workloads ([guides 02](02-workloads.md), [05](05-scheduling-resources-autoscaling.md)):

- [ ] Requests on every container (LimitRange defaults as a safety net), memory limits; right-sized from real usage.
- [ ] Readiness and liveness probes that mean what they say; startup probes for slow starters.
- [ ] At least 2 replicas for anything user-facing, spread across nodes and zones; PodDisruptionBudgets that allow one disruption.
- [ ] Graceful shutdown (SIGTERM handling, `preStop` where needed).
- [ ] HPA (or KEDA) where load varies.
- [ ] Pinned image tags (or digests), no `latest`.

Operations ([guides 07](07-packaging-and-delivery.md), [08](08-observability-and-troubleshooting.md)):

- [ ] Everything deployed from Git (GitOps), environments as overlays or values files.
- [ ] Metrics, logs and traces collected; alerts on SLOs, on cluster health (nodes, etcd, API latency, certificate expiry, failed backups).
- [ ] Velero (or equivalent) schedules with off-cluster storage; restores drilled.
- [ ] Runbooks for the failures in [section 13](#13-disaster-recovery-strategy); on-call knows them.
- [ ] Multi-tenancy controls per team: namespaces, quotas, RBAC, policies.
- [ ] Cost visibility per team.

## 15. Finale: the orders system end to end

The series' running example, deployed the way this guide recommends: on a fresh cluster, from versioned manifests (Kustomize), behind a Gateway API gateway, with probes, resource requests, an HPA, PodDisruptionBudgets, network policies, the `restricted` Pod Security profile, and a smoke test that places an order through the front door.

```text
 curl ──► 127.0.0.1:54100 ──► Traefik (Gateway API, namespace traefik)
                                   │ HTTPRoute orders.localtest.me /orders
                                   ▼
                        orders-api (Deployment, 2-6 replicas, HPA, PDB)
                                   │ SQL
                                   ▼
                        db (PostgreSQL StatefulSet + PVC)
                                   ▲ SQL: ship NEW orders (FOR UPDATE SKIP LOCKED)
                        shipping (Deployment, 2 replicas, PDB)
```

### A fresh cluster

First delete `g10`: the finale starts from nothing.

```yaml
# file: kind-g10-orders.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g10-orders
nodes:
  - role: control-plane
  - role: worker
    extraPortMappings:
      - containerPort: 30080          # the gateway's NodePort
        hostPort: 54100
        listenAddress: 127.0.0.1
  - role: worker
```

```console
$ kind delete cluster --name g10
Deleting cluster "g10" ...
Deleted nodes: <any>
$ kind create cluster --config kind-g10-orders.yaml --wait 300s 2>&1 | grep "Ready after" | sed 's/after .*/after <time>/'
 • Ready after <time>
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion
NAME                       VERSION
g10-orders-control-plane   v1.37.0
g10-orders-worker          v1.37.0
g10-orders-worker2         v1.37.0
```

### The application

Both services are small Python programs using the standard library HTTP server and **psycopg** for PostgreSQL. They follow the same contract as the orders services of the other series: `POST /orders` creates an order with status `NEW`, `GET /orders/{id}` reads it, and the shipping worker moves `NEW` orders to `SHIPPED`.

```python
# file: orders/app/api.py
"""orders-api: a tiny HTTP API over PostgreSQL (standard library + psycopg)."""
import json, logging, os, re, signal, sys, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

import psycopg
from psycopg_pool import ConnectionPool

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("orders-api")
DSN = os.environ["DATABASE_URL"]
pool = ConnectionPool(DSN, min_size=1, max_size=5, open=False)

SCHEMA = """
CREATE TABLE IF NOT EXISTS orders (
    id          BIGSERIAL PRIMARY KEY,
    item        TEXT NOT NULL,
    quantity    INT  NOT NULL CHECK (quantity > 0),
    status      TEXT NOT NULL DEFAULT 'NEW',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    shipped_at  TIMESTAMPTZ
)"""


def row_to_json(row):
    oid, item, qty, status = row
    return {"id": oid, "item": item, "quantity": qty, "status": status}


class Handler(BaseHTTPRequestHandler):
    def send_json(self, code, body):
        data = json.dumps(body).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self):
        if self.path == "/healthz":                      # liveness: the process works
            return self.send_json(200, {"status": "ok"})
        if self.path == "/readyz":                       # readiness: the database answers
            try:
                with pool.connection(timeout=2) as conn:
                    conn.execute("SELECT 1")
                return self.send_json(200, {"status": "ready"})
            except Exception as e:
                return self.send_json(503, {"status": "not ready", "error": str(e)})
        m = re.fullmatch(r"/orders/(\d+)", self.path)
        if m:
            with pool.connection() as conn:
                row = conn.execute("SELECT id, item, quantity, status FROM orders WHERE id = %s",
                                   (int(m.group(1)),)).fetchone()
            return self.send_json(200, row_to_json(row)) if row else self.send_json(404, {"error": "not found"})
        if self.path == "/orders":
            with pool.connection() as conn:
                rows = conn.execute("SELECT id, item, quantity, status FROM orders ORDER BY id").fetchall()
            return self.send_json(200, [row_to_json(r) for r in rows])
        self.send_json(404, {"error": "not found"})

    def do_POST(self):
        if self.path != "/orders":
            return self.send_json(404, {"error": "not found"})
        try:
            body = json.loads(self.rfile.read(int(self.headers.get("Content-Length", 0))))
            item, qty = str(body["item"]), int(body["quantity"])
        except (ValueError, KeyError, TypeError):
            return self.send_json(400, {"error": "expected JSON {item, quantity}"})
        try:
            with pool.connection() as conn:
                row = conn.execute("INSERT INTO orders (item, quantity) VALUES (%s, %s) "
                                   "RETURNING id, item, quantity, status", (item, qty)).fetchone()
        except psycopg.errors.CheckViolation:
            return self.send_json(400, {"error": "quantity must be positive"})
        log.info("order %s created: %s x %s", row[0], qty, item)
        self.send_json(201, row_to_json(row))

    def log_message(self, *args):
        pass


def main():
    pool.open()
    for attempt in range(30):                           # wait for PostgreSQL at startup
        try:
            with pool.connection(timeout=5) as conn:
                conn.execute(SCHEMA)
            break
        except Exception as e:
            log.info("database not ready (%s), retrying", e.__class__.__name__)
            time.sleep(2)
    server = ThreadingHTTPServer(("0.0.0.0", 8080), Handler)
    # Kubernetes sends SIGTERM on shutdown: stop accepting requests, finish, exit 0
    signal.signal(signal.SIGTERM, lambda *_: (log.info("SIGTERM: shutting down"), server.shutdown()))
    log.info("orders-api listening on :8080")
    import threading
    t = threading.Thread(target=server.serve_forever)
    t.start()
    t.join()
    pool.close()
    sys.exit(0)


if __name__ == "__main__":
    main()
```

```python
# file: orders/app/shipping.py
"""shipping worker: ships NEW orders every few seconds. Safe to run with several replicas."""
import logging, os, signal, time

import psycopg

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("shipping")
running = True


def stop(*_):
    global running
    log.info("SIGTERM: finishing the current batch")
    running = False


signal.signal(signal.SIGTERM, stop)

# SKIP LOCKED lets several workers take different orders without blocking each other
SHIP = """
UPDATE orders SET status = 'SHIPPED', shipped_at = now()
WHERE id IN (SELECT id FROM orders WHERE status = 'NEW' ORDER BY id
             FOR UPDATE SKIP LOCKED LIMIT 10)
RETURNING id"""

while running:
    try:
        with psycopg.connect(os.environ["DATABASE_URL"], connect_timeout=5) as conn:
            log.info("shipping worker connected")
            while running:
                ids = [r[0] for r in conn.execute(SHIP).fetchall()]
                conn.commit()
                for oid in ids:
                    log.info("order %s shipped", oid)
                time.sleep(float(os.environ.get("POLL_SECONDS", "2")))
    except psycopg.Error as e:
        log.info("database error (%s), retrying", e.__class__.__name__)
        time.sleep(2)
log.info("shipping worker stopped")
```

```dockerfile
# file: orders/app/Dockerfile
FROM python:3.13-alpine AS base
RUN pip install --no-cache-dir --disable-pip-version-check "psycopg[binary]==3.3.10" "psycopg-pool==3.3.4"
COPY api.py shipping.py /app/
USER 65534:65534
ENV PYTHONUNBUFFERED=1

FROM base AS api
EXPOSE 8080
CMD ["python", "/app/api.py"]

FROM base AS shipping
CMD ["python", "/app/shipping.py"]
```

Design points that matter in Kubernetes:

- `/healthz` (liveness) only says "the process works"; `/readyz` (readiness) checks the database, so a Pod that lost its database connection stops receiving traffic but is not restarted in a loop.
- On `SIGTERM` the API stops accepting connections and finishes in-flight requests; the worker finishes its batch. Kubernetes sends `SIGTERM` on every rollout, drain and scale-down ([guide 02](02-workloads.md)).
- The worker can run with several replicas: `FOR UPDATE SKIP LOCKED` makes each worker take different orders, so a PDB and two replicas give it availability without double shipping.
- One Dockerfile with two **targets** builds both images from the same base layer.

The images are tagged `guide-10` (other guides of the series build their own `orders-api` images):

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ docker build -q --target api -t orders-api:guide-10 orders/app > /dev/null
$ docker build -q --target shipping -t orders-shipping:guide-10 orders/app > /dev/null
$ docker pull -q postgres:18.7-alpine > /dev/null; for i in orders-api:guide-10 orders-shipping:guide-10 postgres:18.7-alpine; do kind load docker-image $i --name g10-orders > /dev/null 2>&1; done; echo loaded
loaded
```

(`postgres:18.7-alpine` is pulled once on the host and loaded into the nodes, which avoids pulling it again on each node.)

### The manifests

A Kustomize **base** holds everything environment-independent; the **prod overlay** sets the namespace, image tags, replicas, labels and the real database password ([guide 07](07-packaging-and-delivery.md) covers Kustomize and Helm in depth).

```yaml
# file: orders/deploy/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
labels:
  - pairs: {app.kubernetes.io/part-of: orders}
resources:
  - postgres.yaml
  - api.yaml
  - shipping.yaml
  - network-policies.yaml
  - route.yaml
secretGenerator:
  - name: db
    literals:
      - POSTGRES_USER=orders
      - POSTGRES_DB=orders
      - POSTGRES_PASSWORD=change-me      # overlays replace this; real secrets come from a secret manager
```

```yaml
# file: orders/deploy/base/postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None                     # headless: stable DNS name db-0.db for the StatefulSet Pod
  selector: {app.kubernetes.io/name: db}
  ports: [{name: postgres, port: 5432}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 1
  selector:
    matchLabels: {app.kubernetes.io/name: db}
  template:
    metadata:
      labels: {app.kubernetes.io/name: db}
    spec:
      securityContext:
        runAsUser: 70                 # the postgres user of the alpine image
        runAsGroup: 70
        fsGroup: 70
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: postgres
          image: postgres:18.7-alpine
          envFrom: [{secretRef: {name: db}}]
          env: [{name: PGDATA, value: /var/lib/postgresql/data/pgdata}]
          ports: [{name: postgres, containerPort: 5432}]
          readinessProbe:
            exec: {command: [pg_isready, -h, 127.0.0.1, -U, orders, -d, orders]}
            periodSeconds: 3
          resources:
            requests: {cpu: 100m, memory: 256Mi}
            limits: {memory: 512Mi}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql/data}
            - {name: run, mountPath: /var/run/postgresql}
      volumes:
        - name: run
          emptyDir: {}
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 1Gi}}
```

```yaml
# file: orders/deploy/base/api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 2
  selector:
    matchLabels: {app.kubernetes.io/name: orders-api}
  template:
    metadata:
      labels: {app.kubernetes.io/name: orders-api}
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: {matchLabels: {app.kubernetes.io/name: orders-api}}
      containers:
        - name: api
          image: orders-api:guide
          imagePullPolicy: IfNotPresent
          env:
            - name: DB_PASSWORD
              valueFrom: {secretKeyRef: {name: db, key: POSTGRES_PASSWORD}}
            - name: DATABASE_URL
              value: postgresql://orders:$(DB_PASSWORD)@db:5432/orders
          ports: [{name: http, containerPort: 8080}]
          readinessProbe:
            httpGet: {path: /readyz, port: http}
            periodSeconds: 3
            timeoutSeconds: 3          # /readyz queries the database: the 1 s default is too short under load
          livenessProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 10
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {memory: 128Mi}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
spec:
  selector: {app.kubernetes.io/name: orders-api}
  ports: [{name: http, port: 80, targetPort: http}]
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: orders-api}
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 70}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders-api
spec:
  maxUnavailable: 1
  selector:
    matchLabels: {app.kubernetes.io/name: orders-api}
```

```yaml
# file: orders/deploy/base/shipping.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
spec:
  replicas: 2                          # safe: workers lock rows with FOR UPDATE SKIP LOCKED
  selector:
    matchLabels: {app.kubernetes.io/name: shipping}
  template:
    metadata:
      labels: {app.kubernetes.io/name: shipping}
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      terminationGracePeriodSeconds: 20
      containers:
        - name: shipping
          image: orders-shipping:guide
          imagePullPolicy: IfNotPresent
          env:
            - name: DB_PASSWORD
              valueFrom: {secretKeyRef: {name: db, key: POSTGRES_PASSWORD}}
            - name: DATABASE_URL
              value: postgresql://orders:$(DB_PASSWORD)@db:5432/orders
          resources:
            requests: {cpu: 20m, memory: 48Mi}
            limits: {memory: 96Mi}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: shipping
spec:
  maxUnavailable: 1
  selector:
    matchLabels: {app.kubernetes.io/name: shipping}
```

```yaml
# file: orders/deploy/base/network-policies.yaml
# Default deny for incoming traffic, then allow exactly the three paths the system needs.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-gateway
spec:
  podSelector:
    matchLabels: {app.kubernetes.io/name: orders-api}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: traefik}
      ports: [{port: 8080}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-from-app
spec:
  podSelector:
    matchLabels: {app.kubernetes.io/name: db}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchExpressions:
              - {key: app.kubernetes.io/name, operator: In, values: [orders-api, shipping]}
      ports: [{port: 5432}]
```

```yaml
# file: orders/deploy/base/route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: orders-api
spec:
  parentRefs:
    - {name: traefik-gateway, namespace: traefik}
  hostnames: [orders.localtest.me]
  rules:
    - matches:
        - path: {type: PathPrefix, value: /orders}
      backendRefs:
        - {name: orders-api, port: 80}
```

```yaml
# file: orders/deploy/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: orders
resources:
  - namespace.yaml
  - ../../base
labels:
  - pairs: {environment: prod}
replicas:
  - {name: shipping, count: 2}
images:
  - {name: orders-api, newTag: guide-10}
  - {name: orders-shipping, newTag: guide-10}
secretGenerator:
  - name: db
    behavior: merge
    envs: [db.env]                     # not committed in a real repository
```

```yaml
# file: orders/deploy/overlays/prod/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

```text
# file: orders/deploy/overlays/prod/db.env
POSTGRES_PASSWORD=s3cret-prod-password
```

Notes on the manifests:

- **PostgreSQL** runs as the image's `postgres` user (uid 70) with all capabilities dropped, so it passes the `restricted` Pod Security profile that the namespace enforces. An `emptyDir` at `/var/run/postgresql` gives it a writable socket directory. One replica with a PVC is fine for a demo; production uses an operator (CloudNativePG, Crunchy, Zalando) or a managed database, with replication and backups.
- **DATABASE_URL** is built from the Secret with `$(DB_PASSWORD)` substitution: Kubernetes expands references to earlier environment variables in `value`.
- The **secretGenerator** appends a hash of the content to the Secret's name (`db-<hash>`) and rewrites every reference, so changing the password rolls the Pods. A literal password in Git is only for the demo: use an external secret manager ([guide 04](04-configuration-and-storage.md)).
- **Network policies**: default deny for incoming traffic; the API accepts traffic only from the gateway's namespace on port 8080; the database only from the API and the worker. kindnet enforces them.
- The **HTTPRoute** attaches to the Gateway that the Traefik chart creates in namespace `traefik`; the chart's listener is configured to accept routes from all namespaces. `orders.localtest.me` is a public DNS name that resolves to 127.0.0.1, handy for local tests; here `curl` sets the `Host` header explicitly.

### Platform add-ons

The cluster needs three add-ons: the Gateway API CRDs (the Traefik chart does not ship them), Traefik itself as the gateway controller, and metrics-server for the HPA.

```yaml
# file: orders/platform/traefik-values.yaml
providers:
  kubernetesGateway:
    enabled: true                     # Traefik acts as a Gateway API controller
gateway:
  listeners:
    web:
      namespacePolicy:
        from: All                     # accept HTTPRoutes from every namespace
service:
  spec:
    type: NodePort                    # kind has no cloud load balancer
ports:
  web:
    nodePort: 30080                   # mapped to 127.0.0.1:54100 by the kind config
```

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml > /dev/null; echo "Gateway API CRDs installed"
Gateway API CRDs installed
$ helm install traefik traefik --repo https://traefik.github.io/charts --version 43.1.0 --namespace traefik --create-namespace -f orders/platform/traefik-values.yaml --wait --timeout 5m > /dev/null 2>&1; echo "traefik installed"
traefik installed
$ kubectl wait --for=condition=Programmed gateway/traefik-gateway -n traefik --timeout=180s
gateway.gateway.networking.k8s.io/traefik-gateway condition met
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml > /dev/null
$ kubectl -n kube-system patch deployment metrics-server --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]' > /dev/null
$ kubectl -n kube-system rollout status deployment/metrics-server --timeout=300s | tail -1
deployment "metrics-server" successfully rolled out
```

### Validate, then deploy

In CI, render and validate the manifests before they reach a cluster: `kustomize build` renders, `kubeconform` checks every object against the Kubernetes schemas (`-ignore-missing-schemas` skips the HTTPRoute, a CRD without a bundled schema), and a server-side dry run checks them against the real API, admission included:

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ kustomize build orders/deploy/overlays/prod | kubeconform -summary -ignore-missing-schemas -kubernetes-version 1.37.0
Summary: 14 resources found parsing stdin - Valid: 13, Invalid: 0, Errors: 0, Skipped: 1
$ kustomize build orders/deploy/overlays/prod | grep -E '^kind:' | sort | uniq -c
      2 kind: Deployment
      1 kind: HTTPRoute
      1 kind: HorizontalPodAutoscaler
      1 kind: Namespace
      3 kind: NetworkPolicy
      2 kind: PodDisruptionBudget
      1 kind: Secret
      2 kind: Service
      1 kind: StatefulSet
$ kubectl apply -k orders/deploy/overlays/prod
namespace/orders created
secret/db-48f9c5bh55 created
service/db created
service/orders-api created
deployment.apps/orders-api created
deployment.apps/shipping created
statefulset.apps/db created
poddisruptionbudget.policy/orders-api created
poddisruptionbudget.policy/shipping created
horizontalpodautoscaler.autoscaling/orders-api created
httproute.gateway.networking.k8s.io/orders-api created
networkpolicy.networking.k8s.io/api-from-gateway created
networkpolicy.networking.k8s.io/db-from-app created
networkpolicy.networking.k8s.io/default-deny-ingress created
$ kubectl -n orders rollout status statefulset/db --timeout=300s | tail -1
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n orders rollout status deployment/orders-api --timeout=300s | tail -1
deployment "orders-api" successfully rolled out
$ kubectl -n orders rollout status deployment/shipping --timeout=300s | tail -1
deployment "shipping" successfully rolled out
$ kubectl -n orders get pods -o 'custom-columns=APP:.metadata.labels.app\.kubernetes\.io/name,READY:.status.containerStatuses[0].ready' --no-headers | sort | uniq -c
      1 db           true
      2 orders-api   true
      2 shipping     true
```

### The smoke test

A smoke test proves the whole path works: gateway, route, API, database, worker. It runs after every deployment, in CI and in production:

```bash
# file: orders/smoke-test.sh
#!/usr/bin/env bash
# Place an order through the gateway and wait until the shipping worker ships it.
set -euo pipefail
BASE=${BASE:-http://127.0.0.1:54100}
ORDERS_HOST=${ORDERS_HOST:-orders.localtest.me}   # not $HOST: many shells set HOST to the machine name

for i in $(seq 60); do                                   # wait for the route to be served
  curl -sf -o /dev/null -H "Host: $ORDERS_HOST" "$BASE/orders" && break
  sleep 2
done

order=$(curl -sf -H "Host: $ORDERS_HOST" -H 'Content-Type: application/json' \
  -d '{"item": "Kubernetes reference, printed", "quantity": 2}' "$BASE/orders")
echo "created: $order"
id=$(echo "$order" | jq -r .id)

for i in $(seq 30); do
  status=$(curl -sf -H "Host: $ORDERS_HOST" "$BASE/orders/$id" | jq -r .status)
  if [ "$status" = "SHIPPED" ]; then
    echo "order $id shipped"
    exit 0
  fi
  sleep 1
done
echo "order $id not shipped (status $status)" >&2
exit 1
```

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ bash orders/smoke-test.sh
created: {"id": 1, "item": "Kubernetes reference, printed", "quantity": 2, "status": "NEW"}
order 1 shipped
$ curl -s -o /dev/null -w "%{http_code}\n" -H 'Host: orders.localtest.me' -d '{"item": "nothing", "quantity": 0}' http://127.0.0.1:54100/orders
400
$ curl -s -H 'Host: orders.localtest.me' http://127.0.0.1:54100/orders | jq -c '[.[] | {id, status}]'
[{"id":1,"status":"SHIPPED"}]
$ kubectl -n orders logs -l app.kubernetes.io/name=shipping --tail=50 | grep -h "shipped"
INFO order 1 shipped
```

An order placed with `curl` on the host went through Traefik, the HTTPRoute and the API into PostgreSQL, and one of the two shipping workers shipped it. An invalid order (quantity 0) was rejected with 400 by the database's `CHECK` constraint.

### Checking the production features

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ timeout 180 bash -c 'until kubectl -n orders get hpa orders-api -o jsonpath="{.status.currentMetrics[0].resource.current.averageUtilization}" | grep -q .; do sleep 3; done'; kubectl -n orders get hpa orders-api -o custom-columns=NAME:.metadata.name,MIN:.spec.minReplicas,MAX:.spec.maxReplicas,REPLICAS:.status.currentReplicas
NAME         MIN   MAX   REPLICAS
orders-api   2     6     2
$ kubectl -n orders wait --for=jsonpath='{.status.disruptionsAllowed}'=1 pdb/orders-api pdb/shipping --timeout=120s
poddisruptionbudget.policy/orders-api condition met
poddisruptionbudget.policy/shipping condition met
$ kubectl run netcheck --image=busybox:1.37 --restart=Never --rm -i --quiet -- sh -c 'wget -qO- -T 3 http://orders-api.orders/orders >/dev/null 2>&1 && echo "api reachable" || echo "api blocked"; nc -z -w 3 db.orders 5432 && echo "db reachable" || echo "db blocked"'
api blocked
db blocked
$ kubectl -n orders run root --image=busybox:1.37 -- true 2>&1 | grep -o 'violates PodSecurity "restricted:latest"'
violates PodSecurity "restricted:latest"
```

The HPA has metrics and keeps two replicas while idle. Each PDB allows one disruption. A Pod in the `default` namespace can reach neither the API directly nor the database: only the gateway path is open. A root Pod is refused in the `orders` namespace.

### Maintenance without downtime

Drain the worker that does **not** hold the database (the database Pod is pinned to its node by its local volume; draining that node would stop the database until the node returns, which is exactly why production databases need replication or a managed service), then run the smoke test again:

```console
$ kubectl config use-context kind-g10-orders
Switched to context "kind-g10-orders".
$ DBNODE=$(kubectl -n orders get pod db-0 -o jsonpath='{.spec.nodeName}'); OTHER=$(kubectl get nodes -l '!node-role.kubernetes.io/control-plane' -o name | grep -vx "node/$DBNODE" | cut -d/ -f2); kubectl drain "$OTHER" --ignore-daemonsets --delete-emptydir-data --timeout=180s > /dev/null 2>&1 && echo "drained the worker without the database"
drained the worker without the database
$ kubectl -n orders rollout status deployment/orders-api --timeout=180s | tail -1
deployment "orders-api" successfully rolled out
$ bash orders/smoke-test.sh | tail -1
order 3 shipped
$ kubectl uncordon $(kubectl get nodes -o jsonpath='{.items[?(@.spec.unschedulable==true)].metadata.name}') > /dev/null && echo "uncordoned"
uncordoned
```

Both workers' Pods were evicted one at a time within the PDBs, rescheduled onto the remaining worker, and the system kept taking and shipping orders.

### Cleaning up

```console
$ kind delete cluster --name g10-orders
Deleting cluster "g10-orders" ...
Deleted nodes: <any>
$ docker image rm orders-api:guide-10 orders-shipping:guide-10 > /dev/null; echo removed
removed
```

## 16. Legacy you will still see

| You will see | What it is | Today |
|---|---|---|
| `apt.kubernetes.io` / `yum.kubernetes.io` package repositories | Google-hosted Kubernetes packages | Frozen since 2023; use `pkgs.k8s.io` (one repository per minor version) |
| `kubeadm.k8s.io/v1beta3` configuration | Older kubeadm config API with map-style `extraArgs` | `v1beta4` (list-style `extraArgs: [{name, value}]`); `kubeadm config migrate` converts |
| `master` node role and `node-role.kubernetes.io/master` taint | Old name of control-plane nodes | `node-role.kubernetes.io/control-plane` |
| Docker Engine as the runtime (dockershim) | The kubelet talked to Docker directly | Removed in 1.24; containerd or CRI-O (cri-dockerd if you must) |
| `etcdctl snapshot restore` and `ETCDCTL_API=3` | Restore via etcdctl; v2 API switch | `etcdutl snapshot restore`; etcdctl 3.6+ ignores `ETCDCTL_API` (and warns) |
| `kubectl drain --delete-local-data` | Old flag name | `--delete-emptydir-data` |
| PodSecurityPolicy | Old Pod security mechanism | Removed in 1.25; Pod Security Admission ([guide 06](06-security.md)) |
| `aws-auth` ConfigMap on EKS | IAM-to-RBAC mapping | EKS access entries |
| IRSA (IAM roles for service accounts) annotations | Pod identity on EKS | EKS Pod Identity (IRSA still works) |
| AAD Pod Identity on AKS | Pod identity | Microsoft Entra Workload ID |
| ingress-nginx | The most common Ingress controller | Retired by the Kubernetes project in March 2026; migrate to a maintained Ingress controller or to the Gateway API |
| Restic in Velero (`--use-restic`, `restic` DaemonSet) | Old file-system backup engine | Kopia with the node-agent |
| Heapster | Old metrics pipeline | metrics-server |

## 17. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Two etcd members (or any even number) | Less available than one member | Use 3 or 5 |
| Control plane without a stable endpoint (`controlPlaneEndpoint` missing at `kubeadm init`) | Cannot add control-plane nodes later | Always set it, even for one node |
| Losing two of three control-plane nodes | API hangs or times out; workloads keep running but nothing changes | Restart members; restore etcd from a snapshot if they are gone |
| etcd snapshots kept only on the control-plane node | No backup when the node is lost | Copy snapshots off-site, encrypted |
| Restoring etcd on one member of a multi-member cluster | Cluster split or member refuses to start | Restore the same snapshot on every member with the full `--initial-cluster` |
| Restore without restarting controllers | Controllers act on stale caches | Restart controller manager, scheduler, operators |
| Skipping minor versions | `kubeadm upgrade` refuses; skew errors | One minor at a time |
| Forgetting the kubelet after `kubeadm upgrade apply` | Nodes report the old version | Drain, upgrade kubelet, restart, uncordon each node |
| Removed APIs still in manifests | Deploys fail after the upgrade | Check `apiserver_requested_deprecated_apis`, scan manifests before upgrading |
| PDB with `minAvailable` equal to replicas | Drains and node upgrades hang | `maxUnavailable: 1` or `minAvailable` below replicas |
| Single-replica workloads | Downtime on every drain | 2+ replicas, spread across nodes |
| Velero backing up `hostPath` volumes | Backup "Completed" with a warning; restored volume empty | Volumes of a supported type (CSI, `local`), or snapshots |
| Velero bucket in the same cluster | Backups lost with the cluster | Off-cluster object storage, another account/region |
| MinIO data directory not writable by MinIO | Velero: `Access Denied` on every upload | Create the bucket directory as MinIO's user |
| Readiness probe on the PostgreSQL socket | `the database system is shutting down` right after start | Probe TCP `-h 127.0.0.1` |
| Expired kubeadm certificates | `x509: certificate has expired` everywhere | Renew yearly (or upgrade yearly); monitor expiry |
| Quota exceeded silently | Deployment has fewer Pods than replicas, no error on `apply` | Look at ReplicaSet events (`FailedCreate`) |
| Requests far above usage | Cluster "full" at low utilisation, high bill | Right-size from usage (VPA recommendations) |
| Image tag reused by another project | Wrong application runs | Unique tags or digests |
| Draining the node of a single-replica database with a local volume | Database down until the node returns | Replicated databases or network storage; drain other nodes first |

## 18. Cheat sheet

```bash
# kubeadm (on nodes)
kubeadm init --config kubeadm-config.yaml --upload-certs
kubeadm token create --print-join-command
kubeadm upgrade plan && kubeadm upgrade apply v1.37.3      # first control-plane node
kubeadm upgrade node                                         # other nodes
kubeadm certs check-expiration && kubeadm certs renew all

# etcd (on a control-plane node)
E="--endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key"
etcdctl $E member list -w table
etcdctl $E endpoint health --cluster -w table
etcdctl $E snapshot save /var/backups/etcd/snapshot.db
etcdutl snapshot status /var/backups/etcd/snapshot.db -w table
etcdutl snapshot restore snapshot.db --data-dir /var/lib/etcd-restored --name <node> \
  --initial-cluster <node>=https://<ip>:2380 --initial-advertise-peer-urls https://<ip>:2380

# nodes
kubectl cordon NODE; kubectl drain NODE --ignore-daemonsets --delete-emptydir-data; kubectl uncordon NODE
kubectl get pdb -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,ALLOWED:.status.disruptionsAllowed

# Velero
velero install --provider aws --plugins velero/velero-plugin-for-aws:v1.15.0 --bucket B --secret-file creds \
  --backup-location-config region=R,s3ForcePathStyle=true,s3Url=URL --use-node-agent --default-volumes-to-fs-backup
velero backup create NAME --include-namespaces NS --wait
velero restore create --from-backup NAME --wait
velero schedule create NAME --schedule="0 2 * * *" --ttl 720h

# tenancy and cost
kubectl auth can-i VERB RESOURCE -n NS --as=USER --as-group=GROUP
kubectl describe resourcequota -n NS
kubectl top pods -A --sort-by=cpu
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis

# deploy and verify
kustomize build overlays/prod | kubeconform -summary -ignore-missing-schemas
kubectl apply -k overlays/prod && kubectl rollout status deployment/NAME -n NS
```

## 19. Official references

- kubeadm: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ ; creating a cluster: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/ ; HA topologies: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/ and https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
- Implementation details of kubeadm: https://kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/
- Operating etcd (backup, restore): https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/ ; etcd disaster recovery: https://etcd.io/docs/v3.6/op-guide/recovery/
- Version skew policy: https://kubernetes.io/releases/version-skew-policy/ ; release cycle: https://kubernetes.io/releases/
- Upgrading kubeadm clusters: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ ; deprecated API migration guide: https://kubernetes.io/docs/reference/using-api/deprecation-guide/
- Certificate management with kubeadm: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/ ; PKI requirements: https://kubernetes.io/docs/setup/best-practices/certificates/
- Safely drain a node: https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/ ; disruptions and PDBs: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
- Multi-tenancy: https://kubernetes.io/docs/concepts/security/multi-tenancy/ ; resource quotas: https://kubernetes.io/docs/concepts/policy/resource-quotas/
- Production environment overview: https://kubernetes.io/docs/setup/production-environment/ ; large clusters: https://kubernetes.io/docs/setup/best-practices/cluster-large/
- kind: https://kind.sigs.k8s.io/ ; kind 0.33.0 release notes (node images): https://github.com/kubernetes-sigs/kind/releases/tag/v0.33.0
- Velero: https://velero.io/docs/v1.19/ ; file-system backup: https://velero.io/docs/v1.19/file-system-backup/ ; AWS plugin: https://github.com/vmware-tanzu/velero-plugin-for-aws
- OpenCost: https://opencost.io/docs/ ; Capsule: https://projectcapsule.dev/ ; vcluster: https://www.vcluster.com/docs
- EKS: https://docs.aws.amazon.com/eks/latest/userguide/ ; AKS: https://learn.microsoft.com/azure/aks/ ; GKE: https://cloud.google.com/kubernetes-engine/docs
- Gateway API: https://gateway-api.sigs.k8s.io/ ; Traefik Gateway API provider: https://doc.traefik.io/traefik/providers/kubernetes-gateway/ ; metrics-server: https://github.com/kubernetes-sigs/metrics-server
