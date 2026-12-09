# Networking

Kubernetes networking answers four questions: how does a Pod get an address and reach other Pods, how do clients find a *changing* set of Pods behind one stable name, how does traffic get *into* the cluster from outside, and how do you *restrict* who may talk to whom. This guide answers all four, from the bottom up: the network model and CNI plugins, Services of every type and how kube-proxy implements them with real kernel rules, EndpointSlices, DNS with CoreDNS, Ingress, the Gateway API, NetworkPolicies, service meshes in brief, dual-stack, and a playbook for debugging connectivity.

Pods themselves, probes and Deployments are in [Workloads](02-workloads.md); here we only use them. Using NetworkPolicies as part of a security design (tenancy, zero trust, admission control) is in [Security](06-security.md); this guide teaches the mechanics. Diagnosing failures in general is in [Observability and troubleshooting](08-observability-and-troubleshooting.md).

> **Every example was run.** Each manifest and script starts with a `# file:` comment. The `console` blocks show the real commands and their real output, captured on three local kind clusters (Kubernetes 1.37.0, kind 0.33.0, Docker 29, Linux x86-64). A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (Pod name suffixes, IP addresses, ages). Each block begins with `kubectl config use-context ...` so that you always know which cluster it talks to; with only one cluster that line is harmless.

Versions used (December 2026): kindnet `v20260820` (kind's default CNI), CoreDNS 1.14.6 (bundled with Kubernetes 1.37), Calico 3.33.1, MetalLB 0.16.2, ingress-nginx controller 1.15.1 (the last release; the project is retired, see [section 11](#11-ingress)), Envoy Gateway 1.10.0 (which installs the Gateway API 1.6.1 CRDs; the latest Gateway API release is 1.7.0), images `traefik/whoami:v1.12.0`, `nicolaka/netshoot:v0.17`, `busybox:1.38`, `hashicorp/http-echo:1.0`.

## Table of Contents

1. [The lab clusters](#1-the-lab-clusters)
2. [The Kubernetes network model](#2-the-kubernetes-network-model)
3. [CNI plugins](#3-cni-plugins)
4. [Services: a stable address for a set of Pods](#4-services-a-stable-address-for-a-set-of-pods)
5. [Service types](#5-service-types)
6. [Traffic policies and source IP](#6-traffic-policies-and-source-ip)
7. [EndpointSlices](#7-endpointslices)
8. [How kube-proxy implements Services](#8-how-kube-proxy-implements-services)
9. [DNS](#9-dns)
10. [Getting traffic into the cluster](#10-getting-traffic-into-the-cluster)
11. [Ingress](#11-ingress)
12. [The Gateway API](#12-the-gateway-api)
13. [Gateway API: TLS, cross-namespace references and gRPC](#13-gateway-api-tls-cross-namespace-references-and-grpc)
14. [NetworkPolicies](#14-networkpolicies)
15. [The orders system on the network](#15-the-orders-system-on-the-network)
16. [Service meshes in brief](#16-service-meshes-in-brief)
17. [IPv4/IPv6 dual-stack](#17-ipv4ipv6-dual-stack)
18. [Debugging connectivity](#18-debugging-connectivity)
19. [Cleaning up](#19-cleaning-up)
20. [Legacy you will still see](#20-legacy-you-will-still-see)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet](#22-cheat-sheet)
23. [Official references](#23-official-references)

---

## 1. The lab clusters

The guide uses three clusters. You can create all of them at the start or each one when you reach it.

| Cluster | Used in | What is special |
|---|---|---|
| `g03` | sections 2–13 and 18 | one control plane, two workers, kind's default CNI (kindnet), kube-proxy in `iptables` mode, host ports for Ingress and NodePort |
| `g03-calico` | sections 8 (nftables), 14–15 | the default CNI disabled, Calico installed instead (it enforces NetworkPolicies), kube-proxy in `nftables` mode |
| `g03-dual` | section 17 | a one-node dual-stack (IPv4 + IPv6) cluster |

The first cluster has two worker nodes so that we can watch traffic cross from one node to another, and it maps three ports of the control-plane container to `127.0.0.1` on your machine: 54380 (HTTP) and 54343 (HTTPS) for the Ingress controller, and 54301 for a NodePort Service.

```yaml
# file: kind-g03.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g03
nodes:
- role: control-plane
  labels:
    ingress-ready: "true"        # the ingress-nginx kind manifest selects this label
  extraPortMappings:
  - containerPort: 80            # Ingress HTTP
    hostPort: 54380
    listenAddress: "127.0.0.1"
  - containerPort: 443           # Ingress HTTPS
    hostPort: 54343
    listenAddress: "127.0.0.1"
  - containerPort: 30080         # a fixed NodePort, see section 5
    hostPort: 54301
    listenAddress: "127.0.0.1"
- role: worker
- role: worker
```

```console
$ kind create cluster --config kind-g03.yaml
Creating cluster "g03" ...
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
Set kubectl context to "kind-g03"
You can now use your cluster with:

kubectl cluster-info --context kind-g03

<any>
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g03-control-plane condition met
node/g03-worker condition met
node/g03-worker2 condition met
```

`extraPortMappings` can only be set when a cluster is created; plan the ports first. In kind each "node" is a Docker container, so a node's IP is an address on the Docker network called `kind`.

## 2. The Kubernetes network model

Kubernetes does not implement Pod networking itself. It states rules, and a **CNI plugin** (Container Network Interface) makes them true. The rules are:

1. **Every Pod gets its own IP address**, shared by all containers in the Pod (they talk to each other over `localhost`, see [guide 02](02-workloads.md)).
2. **Every Pod can reach every other Pod by its IP, on any node, without NAT.** The address a Pod sees as its own is the address others see as the source of its packets.
3. **Agents on a node** (the kubelet, system daemons) can reach all Pods on that node.

The result is a **flat network**: from a Pod's point of view, the cluster is one big LAN. There are no port mappings between containers as in plain Docker, and two Pods can both listen on port 8080 because they have different IPs. Note what the model does *not* say: it does not promise that Pod IPs are stable (they are not: a replaced Pod gets a new IP), and it does not restrict traffic (everything may talk to everything until you add NetworkPolicies, [section 14](#14-networkpolicies)).

Three address ranges exist in every cluster, and they must not overlap with each other or with your real network:

| Range | Who assigns it | Default in kind | Where you see it |
|---|---|---|---|
| Node IPs | your infrastructure (here: Docker) | `172.18.0.0/16` (the `kind` Docker network) | `kubectl get nodes -o wide` |
| Pod CIDR (cluster CIDR) | the CNI plugin, usually one slice per node | `10.244.0.0/16`, a `/24` per node | `.spec.podCIDR` of each Node, Pod IPs |
| Service CIDR | the API server | `10.96.0.0/16` | `ClusterIP` of each Service |

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,INTERNAL-IP:.status.addresses[0].address,POD-CIDR:.spec.podCIDR
NAME                INTERNAL-IP<any> POD-CIDR
g03-control-plane   172.18.0.<any> 10.244.<any>/24
g03-worker          172.18.0.<any> 10.244.<any>/24
g03-worker2         172.18.0.<any> 10.244.<any>/24
$ kubectl get servicecidr
NAME         CIDRS          AGE
kubernetes   10.96.0.0/16   <any>
```

The Pod CIDR slices are handed out by the controller manager (`--allocate-node-cidrs`) in the order nodes join, so which worker got which `/24` differs between runs. The `ServiceCIDR` object (stable since Kubernetes 1.33) holds the Service range; you can add more ranges at run time by creating another `ServiceCIDR`, which used to need an API server restart.

### Pods talking across nodes, without NAT

Let's prove rule 2. We pin a server Pod to one worker and a client Pod to the other. `traefik/whoami` is a tiny web server that answers with its hostname, its IPs and the address the request came from (`RemoteAddr`). `nicolaka/netshoot` is a toolbox image with `curl`, `dig`, `nslookup`, `tcpdump`, `ip` and more.

```yaml
# file: net/pods.yaml
apiVersion: v1
kind: Pod
metadata:
  name: server
  labels: {app: server}
spec:
  nodeSelector: {kubernetes.io/hostname: g03-worker2}
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    ports: [{containerPort: 80}]
    readinessProbe:              # Ready only when it really answers HTTP
      httpGet: {path: /, port: 80}
      periodSeconds: 2
---
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  nodeSelector: {kubernetes.io/hostname: g03-worker}
  containers:
  - name: netshoot
    image: nicolaka/netshoot:v0.17
    command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: client-w2                  # a second toolbox, on the other worker
spec:
  nodeSelector: {kubernetes.io/hostname: g03-worker2}
  containers:
  - name: netshoot
    image: nicolaka/netshoot:v0.17
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f net/pods.yaml
pod/server created
pod/client created
pod/client-w2 created
$ kubectl wait --for=condition=Ready pod/server pod/client pod/client-w2 --timeout=180s
pod/server condition met
pod/client condition met
pod/client-w2 condition met
$ kubectl get pods -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName
NAME        IP<any> NODE
client      10.244.<any> g03-worker
client-w2   10.244.<any> g03-worker2
server      10.244.<any> g03-worker2
$ kubectl exec client -- curl -s http://$(kubectl get pod server -o jsonpath='{.status.podIP}')
Hostname: server
IP: 127.0.0.1
IP: ::1
IP: 10.244.<any>
IP: fe80::<any>
RemoteAddr: 10.244.<any>
GET / HTTP/1.1
Host: 10.244.<any>
User-Agent: curl/8.23.0
Accept: */*
```

`RemoteAddr` is exactly the client Pod's IP: the packet crossed from one node to another and nobody rewrote its source address. This is what "no NAT" means, and it is why a server's access log in Kubernetes shows real Pod IPs (unless the traffic came through a Service from *outside* the cluster, [section 6](#6-traffic-policies-and-source-ip)).

### What is inside a node

How did the packet get there? Look inside the worker node (a Docker container, so `docker exec` works like SSH):

```console
$ docker exec g03-worker ip route
default via 172.18.0.1 dev eth0
10.244.<any>/24 via 172.18.0.<any> dev eth0
10.244.<any>/24 via 172.18.0.<any> dev eth0
10.244.<any> dev veth<any> scope host
172.18.0.0/16 dev eth0 proto kernel scope link src 172.18.0.<any>
```

The route table tells the whole story for kindnet: each *other* node's Pod CIDR is routed **via that node's IP**, and each local Pod has a `/32` route to its own virtual Ethernet device (`veth...`). No tunnel, no encapsulation: this works because all kind nodes sit on one L2 network. A CNI plugin for a real data center either does the same (and asks your routers to learn the routes, for example with BGP) or wraps Pod packets in a tunnel (VXLAN, Geneve, IP-in-IP) when it cannot change the underlying network.

Each Pod has its own **network namespace** with an `eth0`. That `eth0` is one end of a veth pair; the other end lives in the node's root namespace:

```console
$ kubectl exec client -- ip -4 addr show eth0
<any>: eth0@if<any>: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000 link-netnsid 0
    inet 10.244.<any>/24 brd 10.244.<any>.255 scope global eth0
       valid_lft forever preferred_lft forever
$ kubectl exec client -- ip route
default via 10.244.<any>.1 dev eth0
10.244.<any>.0/24 via 10.244.<any>.1 dev eth0 src 10.244.<any>
10.244.<any>.1 dev eth0 scope link src 10.244.<any>
```

The Pod's default route points to a gateway on the node. Containers in one Pod share this namespace: that is the "pause" (sandbox) container's job, it holds the namespace open while app containers come and go.

## 3. CNI plugins

### What a CNI plugin does

When the kubelet starts a Pod, it asks the container runtime (containerd) to create the Pod sandbox. containerd creates a network namespace and runs the CNI plugin binaries named in the first config file in `/etc/cni/net.d/`, passing the namespace path. The plugin must:

- create an interface in the namespace (usually a veth pair) and give it an IP (**IPAM**, IP address management);
- set up routes so that the Pod can reach other Pods and they can reach it;
- undo all of that when the Pod is deleted.

Most plugins also run a **DaemonSet** (an agent on every node) that programs routes, tunnels, BGP sessions or eBPF programs, and many implement **NetworkPolicy**. Some (Cilium, Calico eBPF mode) can also *replace kube-proxy*.

```console
$ docker exec g03-worker ls /etc/cni/net.d /opt/cni/bin
/etc/cni/net.d:
10-kindnet.conflist

/opt/cni/bin:
host-local
loopback
portmap
ptp
$ docker exec g03-worker cat /etc/cni/net.d/10-kindnet.conflist

{
	"cniVersion": "0.3.1",
	"name": "kindnet",
	"plugins": [
	{
		"type": "ptp",
		"ipMasq": false,
		"ipam": {
			"type": "host-local",
			"dataDir": "/run/cni-ipam-state",
			"routes": [


				{ "dst": "0.0.0.0/0" }
			],
			"ranges": [


				[ { "subnet": "10.244.<any>/24" } ]
			]
		}
		,
		"mtu": 1500

	},
	{
		"type": "portmap",
		"capabilities": {
			"portMappings": true
		}
	}
	]
}
```

kindnet writes a *chain* of standard reference plugins: `ptp` (a point-to-point veth pair) with `host-local` IPAM (hands out addresses from this node's `/24`, keeping state in files) and `portmap` (supports `hostPort`). The kindnet DaemonSet installs the routes you saw above and, in the version bundled with kind 0.33, also enforces NetworkPolicies with nftables.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl -n kube-system get daemonset -o custom-columns=NAME:.metadata.name,DESIRED:.status.desiredNumberScheduled,READY:.status.numberReady,IMAGE:.spec.template.spec.containers[0].image
NAME         DESIRED   READY   IMAGE
kindnet      3         3       docker.io/kindest/kindnetd:v20260820-69b56db7
kube-proxy   3         3       registry.k8s.io/kube-proxy:v1.37.0
```

### The plugins compared

| Plugin | Data plane | Pod-to-Pod across nodes | NetworkPolicy | Notable extras | Typical use |
|---|---|---|---|---|---|
| **kindnet** | Linux routing; nftables for policies | plain routes (nodes on one L2 network) | yes (the kindnet bundled with kind 0.33 enforces standard NetworkPolicies; older kind versions did not) | none; tiny | kind test clusters only |
| **Flannel** | Linux routing | VXLAN overlay (default) or host-gw routes | **no** (pair it with Calico: "Canal") | very simple, small | k3s default, simple clusters |
| **Calico** | iptables, nftables or eBPF | BGP routes (no overlay), or IP-in-IP / VXLAN | yes, plus its own richer `NetworkPolicy`/`GlobalNetworkPolicy` (ordered, deny rules, host endpoints) | BGP peering with routers, eBPF mode replaces kube-proxy, WireGuard encryption | on-premises and cloud, very common |
| **Cilium** | eBPF | VXLAN/Geneve, or native routing | yes, plus L7 (HTTP, DNS name) policies in `CiliumNetworkPolicy` | replaces kube-proxy, Hubble flow observability, transparent encryption, Gateway API, Cluster Mesh, a sidecar-less mesh | large clusters, observability, default in GKE Dataplane V2 |
| **Cloud VPC CNIs** (AWS VPC CNI, Azure CNI, GKE) | cloud routing | Pods get real VPC IPs | via Calico/Cilium add-on or built in | Pods directly routable from the VPC | managed clusters |

Things to decide when you pick one:

- **Overlay or not.** An overlay (VXLAN, Geneve) works on any network but adds 50 bytes of header per packet (lower MTU) and some CPU. Native routing (BGP, cloud routes) is faster but needs the network to know the Pod routes.
- **NetworkPolicy support.** If the plugin does not enforce policies, the API server still *accepts* NetworkPolicy objects and nothing happens. This is the single most surprising fact in this guide, see [section 14](#14-networkpolicies).
- **kube-proxy replacement and observability.** eBPF data planes (Cilium, Calico eBPF) skip iptables, scale better with thousands of Services and give per-flow visibility.
- **Pod IP budget.** VPC-native plugins consume real subnet addresses; plan the subnet size.

Changing the CNI of a running cluster is painful (every Pod must be recreated). Choose at cluster creation; in kind that means `networking.disableDefaultCNI: true` and installing your plugin right after, which we do with Calico in [section 14](#14-networkpolicies).

### Installing a different CNI: Calico on kind

To see what a cluster looks like *before* it has a CNI, create the second lab cluster with kind's CNI disabled. We also choose `192.168.0.0/16` as the Pod range (Calico's default pool) and run kube-proxy in `nftables` mode, which we inspect in [section 8](#8-how-kube-proxy-implements-services).

```yaml
# file: kind-g03-calico.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g03-calico
networking:
  disableDefaultCNI: true        # no kindnet: we install Calico ourselves
  podSubnet: 192.168.0.0/16      # Calico's default IP pool
  kubeProxyMode: nftables        # iptables (default), nftables or ipvs
nodes:
- role: control-plane
- role: worker
```

```console
$ kind create cluster --config kind-g03-calico.yaml
Creating cluster "g03-calico" ...
 • Ensuring node image (kindest/node:v1.37.0) 🖼️  ...
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 • Preparing nodes 📦 📦   ...
 ✓ Preparing nodes 📦 📦
 • Writing configuration 📜  ...
 ✓ Writing configuration 📜
 • Starting control-plane 🕹️  ...
 ✓ Starting control-plane 🕹️
 • Installing StorageClass 💾  ...
 ✓ Installing StorageClass 💾
 • Joining worker nodes 🚜  ...
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-g03-calico"
You can now use your cluster with:

kubectl cluster-info --context kind-g03-calico

<any>
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl get nodes
NAME                       STATUS     ROLES           AGE<any> VERSION
g03-calico-control-plane   NotReady   control-plane   <any> v1.37.0
g03-calico-worker          NotReady   <none>          <any> v1.37.0
$ kubectl get node g03-calico-worker -o jsonpath='{.status.conditions[?(@.type=="Ready")].message}{"\n"}'
[container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized<any>
$ kubectl -n kube-system get deployment coredns
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
coredns   0/2     2            0           <any>
```

The nodes are `NotReady` and CoreDNS cannot start: the kubelet reports `NetworkReady=false` until a CNI config file appears in `/etc/cni/net.d/`, and the scheduler does not place ordinary Pods on a node that is not ready (the CoreDNS Pods stay `Pending`). kube-proxy runs anyway because it uses the host network. Now install Calico 3.33.1 from its manifest (the Tigera operator is the other supported way; the manifest is simpler for a lab):

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/calico.yaml | tail -n 3
clusterrolebinding.rbac.authorization.k8s.io/calico-tier-getter created
daemonset.apps/calico-node created
deployment.apps/calico-kube-controllers created
$ kubectl -n kube-system rollout status daemonset/calico-node --timeout=300s
...
daemon set "calico-node" successfully rolled out
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g03-calico-control-plane condition met
node/g03-calico-worker condition met
$ docker exec g03-calico-worker ls /etc/cni/net.d
10-calico.conflist
calico-kubeconfig
```

Calico wrote its own CNI config (`10-calico.conflist`) and the nodes became `Ready`. Unlike kindnet, Calico runs a full agent on each node (`calico-node`: the Felix policy engine plus the BIRD BGP daemon) and a controller Deployment. We come back to this cluster for nftables and for NetworkPolicies.

## 4. Services: a stable address for a set of Pods

Pods come and go and their IPs change. A **Service** gives a set of Pods one stable virtual IP (the **ClusterIP**), one stable DNS name and a port, and load-balances connections across the Pods that are *ready*. Three objects work together:

- the **Service** says *which* Pods (a label selector) and *which ports*;
- the **EndpointSlice** controller watches Pods and writes the list of matching, ready Pod IPs into **EndpointSlices** ([section 7](#7-endpointslices));
- **kube-proxy** on every node watches Services and EndpointSlices and programs the kernel so that packets sent to `ClusterIP:port` are rewritten to one of the Pod IPs ([section 8](#8-how-kube-proxy-implements-services)).

### A first ClusterIP Service

```yaml
# file: svc/web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.12.0
        ports:
        - name: http               # a named port: the Service can refer to it by name
          containerPort: 80
        readinessProbe:
          httpGet: {path: /health, port: http}
          periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP                  # the default; you may leave it out
  selector:
    app: web                       # every ready Pod with this label is a backend
  ports:
  - name: http
    port: 80                       # the port clients use on the ClusterIP
    targetPort: http               # the container port, by name or number
    protocol: TCP                  # the default; UDP and SCTP also work
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/web.yaml
deployment.apps/web created
service/web created
$ kubectl rollout status deployment/web --timeout=180s
...
deployment "web" successfully rolled out
$ kubectl wait endpointslices -l kubernetes.io/service-name=web --for=jsonpath='{.endpoints[2].conditions.ready}'=true --timeout=60s
endpointslice.discovery.k8s.io/web-<any> condition met
$ kubectl get service web
NAME   TYPE        CLUSTER-IP<any> EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.<any> <none>        80/TCP    <any>
$ kubectl get endpointslices -l kubernetes.io/service-name=web
NAME<any> ADDRESSTYPE   PORTS   ENDPOINTS<any> AGE
web-<any> IPv4          80      10.244.<any>,10.244.<any>,10.244.<any> <any>
```

The ClusterIP comes from the Service CIDR (`10.96.0.0/16` in kind). The EndpointSlice lists the three Pod IPs and the *resolved* target port 80. Now call the Service from the `client` Pod, by name and by IP. `whoami` answers with its hostname, which is the Pod name, so we can count which Pods answered:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- curl -s --retry 5 --retry-connrefused --retry-delay 1 http://web/ | head -n 1
Hostname: web-<any>
$ kubectl exec client -- sh -c 'for i in $(seq 60); do curl -s http://web/ | head -n 1; done | sort | uniq -c | wc -l'
3
$ kubectl exec client -- curl -s -o /dev/null -w '%{http_code}\n' http://$(kubectl get service web -o jsonpath='{.spec.clusterIP}')/
200
```

A new Service needs a moment before every kube-proxy has programmed it (usually well under a second, longer on a busy machine); the first request of this guide to a new Service therefore uses curl's `--retry --retry-connrefused`, so that a request sent too early is repeated instead of failing. Sixty requests reached three different Pods. (The `kubectl wait` on the EndpointSlice makes sure all three Pods are listed as ready before we count.) Each new **TCP connection** picks a backend at random (in iptables mode); requests on one keep-alive connection all go to the same Pod. That detail matters for HTTP/2 and gRPC clients, which open *one* long-lived connection and therefore stick to one Pod: a Service balances connections, not requests.

### The ClusterIP is virtual

No interface on any node owns the ClusterIP. kube-proxy only rewrites packets addressed to *ClusterIP + a Service port*. So `ping` does not work, and a port the Service does not declare goes nowhere:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- ping -c 1 -W 2 web
PING web.default.svc.cluster.local (10.96.<any>) 56(84) bytes of data.

--- web.default.svc.cluster.local ping statistics ---
1 packets transmitted, 0 received, 100% packet loss, time 0ms

command terminated with exit code 1
$ kubectl exec client -- curl -s -m 3 http://web:8080/
command terminated with exit code 28
```

"Ping fails" is therefore **not** a sign of a broken Service. Test Services with the real protocol (`curl`, `nc -zv`, a database client).

### `port`, `targetPort`, `nodePort` and named ports

| Field | Meaning |
|---|---|
| `port` | the port on the ClusterIP (and on the load balancer IP) |
| `targetPort` | the port on the Pod; a number or the **name** of a container port; defaults to `port` |
| `nodePort` | for `NodePort` and `LoadBalancer` Services, the port opened on every node (30000–32767) |
| `appProtocol` | an optional hint (`http`, `https`, `kubernetes.io/h2c`, `kubernetes.io/ws`...) that Gateways and meshes use |

A **named** `targetPort` is resolved *per Pod*. That lets one Service front Pods that listen on different port numbers, for example during a migration from an old version that listens on 8080 to a new one on 9090. `whoami` takes `--port`:

```yaml
# file: svc/named-ports.yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-old
  labels: {app: api}
spec:
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    args: ["--port", "8080", "--name", "old"]
    ports: [{name: api, containerPort: 8080}]
---
apiVersion: v1
kind: Pod
metadata:
  name: api-new
  labels: {app: api}
spec:
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    args: ["--port", "9090", "--name", "new"]
    ports: [{name: api, containerPort: 9090}]
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
  - port: 80
    targetPort: api                # 8080 on one Pod, 9090 on the other
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/named-ports.yaml
pod/api-old created
pod/api-new created
service/api created
$ kubectl wait --for=condition=Ready pod/api-old pod/api-new --timeout=120s
pod/api-old condition met
pod/api-new condition met
$ kubectl get endpointslices -l kubernetes.io/service-name=api -o jsonpath='{range .items[*]}{.ports[0].port}{"\n"}{end}' | sort
8080
9090
$ kubectl exec client -- sh -c 'until [ "$(for i in $(seq 20); do curl -s http://api/ | grep Name; done | sort -u | wc -l)" -eq 2 ]; do sleep 1; done; echo "both versions answer"'
both versions answer
```

The loop waits until kube-proxy has programmed both endpoints (a few seconds at most), then reports. The API split the Pods into **two EndpointSlices**, one per distinct port number, because one slice carries one set of ports. Both versions answer through the same Service. (`--name` makes `whoami` print a `Name:` line.)

### Multi-port Services

A Service can expose several ports. When it has more than one, **every port must have a name** (the names appear in DNS SRV records and in EndpointSlices). A typical case is an application port plus a metrics port:

```yaml
# file: svc/multi-port.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi
  labels: {app: multi}
spec:
  containers:
  - name: app
    image: traefik/whoami:v1.12.0
    args: ["--port", "8080", "--name", "app"]
    ports: [{name: http, containerPort: 8080}]
  - name: metrics                  # a second container in the same Pod
    image: traefik/whoami:v1.12.0
    args: ["--port", "9100", "--name", "metrics"]
    ports: [{name: metrics, containerPort: 9100}]
---
apiVersion: v1
kind: Service
metadata:
  name: multi
spec:
  selector: {app: multi}
  ports:
  - name: http
    port: 80
    targetPort: http
  - name: metrics
    port: 9100
    targetPort: metrics
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/multi-port.yaml
pod/multi created
service/multi created
$ kubectl wait --for=condition=Ready pod/multi --timeout=120s
pod/multi condition met
$ kubectl get service multi
NAME    TYPE        CLUSTER-IP<any> EXTERNAL-IP   PORT(S)           AGE
multi   ClusterIP   10.96.<any> <none>        80/TCP,9100/TCP   <any>
$ kubectl exec client -- sh -c 'curl -s --retry 5 --retry-connrefused http://multi/ | grep Name; curl -s http://multi:9100/ | grep Name'
Name: app
Name: metrics
```

A Service port may also be the same number with two protocols (DNS uses `53/UDP` and `53/TCP`, which is exactly what the `kube-dns` Service does).

### Creating Services imperatively

`kubectl expose` builds a Service from an existing object's selector and ports, and `kubectl create service` builds one from flags. Both support `--dry-run=client -o yaml`, which is a quick way to get a manifest to edit:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl expose deployment web --name web-copy --port 8080 --target-port http --dry-run=client -o yaml
apiVersion: v1
kind: Service
metadata:
  name: web-copy
spec:
  ports:
  - port: 8080
    protocol: TCP
    targetPort: http
  selector:
    app: web
status:
  loadBalancer: {}
```

### Service environment variables

When a Pod starts, the kubelet injects variables for every Service that *already exists* in the Pod's namespace: `WEB_SERVICE_HOST`, `WEB_SERVICE_PORT`, plus Docker-link style `WEB_PORT_80_TCP...`. The `client` Pod was created before `web`, so it has none; a new Pod has them:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- sh -c 'env | grep -c ^WEB_ || true'
0
$ kubectl run envcheck --image=busybox:1.38 -- sleep 3600
pod/envcheck created
$ kubectl wait --for=condition=Ready pod/envcheck --timeout=120s
pod/envcheck condition met
$ kubectl exec envcheck -- sh -c 'env | grep ^WEB_SERVICE | sort'
WEB_SERVICE_HOST=10.96.<any>
WEB_SERVICE_PORT=80
WEB_SERVICE_PORT_HTTP=80
```

Two reasons to avoid relying on them: the ordering dependency you just saw, and in a namespace with hundreds of Services every Pod gets thousands of variables (this has broken applications at startup). Use DNS names instead and set `enableServiceLinks: false` in the Pod spec to turn the Docker-link variables off.

## 5. Service types

`spec.type` decides how far a Service reaches. Each type builds on the previous one:

| Type | Reachable from | How | Typical use |
|---|---|---|---|
| `ClusterIP` (default) | inside the cluster | virtual IP from the Service CIDR | everything internal |
| `NodePort` | anyone who can reach a node | ClusterIP **plus** a port (30000–32767) open on **every** node | bare metal, behind your own load balancer, labs |
| `LoadBalancer` | the outside world | NodePort **plus** an external load balancer created by a cloud controller (or MetalLB) | exposing one service per IP; the entry point of Ingress/Gateway controllers |
| `ExternalName` | inside the cluster | a DNS `CNAME` only; no proxying | an alias for an external host name |

Two variants are not types but settings: **headless** Services (`clusterIP: None`) and Services **without a selector**.

### NodePort

```yaml
# file: svc/nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector: {app: web}
  ports:
  - name: http
    port: 80
    targetPort: http
    nodePort: 30080                # optional; if omitted the API server picks a free one
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/nodeport.yaml
service/web-nodeport created
$ kubectl get service web-nodeport
NAME           TYPE       CLUSTER-IP<any> EXTERNAL-IP   PORT(S)        AGE
web-nodeport   NodePort   10.96.<any> <none>        80:30080/TCP   <any>
$ curl -s http://127.0.0.1:54301/ | grep -E '^(Hostname|RemoteAddr)'
Hostname: web-<any>
RemoteAddr: 172.18.0.<any>
```

The `PORT(S)` column reads `80:30080/TCP`: port 80 on the ClusterIP, 30080 on every node. Our kind config maps the control-plane container's port 30080 to `127.0.0.1:54301`, and that is the request you just made. Note two things:

- The control-plane node runs **no** `web` Pod (it is tainted), yet it answered: kube-proxy on *every* node forwards NodePort traffic to *any* ready endpoint, on any node.
- `RemoteAddr` is the control-plane node's own IP, not your machine: to make the reply come back through the same node, kube-proxy **SNATs** (source-NATs) the forwarded packet to the node's address. [Section 6](#6-traffic-policies-and-source-ip) shows how `externalTrafficPolicy: Local` avoids that.

Pick `nodePort` values only when something outside must know them (like our port mapping); otherwise let the API server choose and avoid collisions. The range is a flag of the API server (`--service-node-port-range`). NodePorts are opened on *every* node, so they are also a firewall concern.

### LoadBalancer

A `LoadBalancer` Service asks the **cloud controller manager** of your provider to create an external load balancer (an AWS NLB, an Azure Load Balancer, a Google Cloud forwarding rule...) that sends traffic to the NodePorts, or directly to Pod IPs with VPC-native networking. When the load balancer exists, its address appears in `status.loadBalancer.ingress` and in the `EXTERNAL-IP` column. Without a cloud controller, the Service stays `<pending>` forever (it still works as a NodePort):

```yaml
# file: svc/lb.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector: {app: web}
  ports:
  - name: http
    port: 80
    targetPort: http
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/lb.yaml
service/web-lb created
$ kubectl get service web-lb
NAME     TYPE           CLUSTER-IP<any> EXTERNAL-IP   PORT(S)<any> AGE
web-lb   LoadBalancer   10.96.<any> <pending>     80:<any>/TCP <any>
```

On a laptop there are two good ways to fill that gap:

- **cloud-provider-kind** (by the kind maintainers, current release 0.12.0) runs as a process on your machine, watches *all* kind clusters, and starts an Envoy container on the `kind` Docker network for each LoadBalancer Service. Since 0.9 it also implements Ingress and the Gateway API itself. Usage: `cloud-provider-kind` in a second terminal, nothing to install in the cluster. We did **not** run it for this guide because it acts on every kind cluster of the machine at once (several guides were tested in parallel), but it is the simplest choice for a single cluster.
- **MetalLB** runs *inside* the cluster and is what many bare-metal clusters use in production. In **Layer 2 mode** one node answers ARP requests for the Service IP, so the IP must come from the node network. In **BGP mode** the speakers announce the IPs to your routers.

We install MetalLB 0.16.2 and give it a small range from the `kind` Docker network:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ docker network inspect kind -f '{{range .IPAM.Config}}{{.Subnet}} {{end}}'
fc00:f853:ccd:e793::/64 172.18.0.0/16
$ kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml > /dev/null
$ kubectl -n metallb-system rollout status deployment/controller --timeout=300s
...
deployment "controller" successfully rolled out
$ kubectl -n metallb-system rollout status daemonset/speaker --timeout=300s
...
daemon set "speaker" successfully rolled out
```

```yaml
# file: svc/metallb-pool.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: kind-pool
  namespace: metallb-system
spec:
  addresses:
  - 172.18.203.0-172.18.203.15     # unused addresses on the kind Docker network
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement              # announce the pool with ARP (Layer 2 mode)
metadata:
  name: kind-l2
  namespace: metallb-system
spec:
  ipAddressPools: [kind-pool]
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/metallb-pool.yaml
ipaddresspool.metallb.io/kind-pool created
l2advertisement.metallb.io/kind-l2 created
$ kubectl wait service/web-lb --for=jsonpath='{.status.loadBalancer.ingress[0].ip}' --timeout=120s
service/web-lb condition met
$ kubectl get service web-lb
NAME     TYPE           CLUSTER-IP<any> EXTERNAL-IP    PORT(S)<any> AGE
web-lb   LoadBalancer   10.96.<any> 172.18.203.0   80:<any>/TCP <any>
$ curl -s http://$(kubectl get service web-lb -o jsonpath='{.status.loadBalancer.ingress[0].ip}')/ | head -n 1
Hostname: web-<any>
```

The Service got `172.18.203.0`, the first address of the pool, and a request from your machine to that IP reached a Pod. (On Linux the host can reach the `kind` Docker network directly. On macOS and Windows, Docker runs in a VM and these IPs are not reachable from the host; use `kubectl port-forward` there, [section 10](#10-getting-traffic-into-the-cluster).) The pool range only has to avoid addresses Docker gives to nodes; Docker hands those out from the bottom of `172.18.0.0/16`.

Useful LoadBalancer fields:

| Field | What it does |
|---|---|
| `loadBalancerClass` | picks a specific load balancer implementation when several exist; the default one ignores Services that set a class |
| `allocateLoadBalancerNodePorts: false` | skip the NodePorts when the load balancer sends traffic straight to Pod IPs |
| `loadBalancerSourceRanges` | allowed client CIDRs (enforced by the cloud LB or by kube-proxy) |
| `externalTrafficPolicy` | `Cluster` or `Local`, see [section 6](#6-traffic-policies-and-source-ip) |
| `status.loadBalancer.ingress[].ipMode` | `VIP` (default) or `Proxy`: tells kube-proxy whether to short-circuit in-cluster traffic to the LB IP |
| annotations | provider specifics, for example `service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing` or `metallb.io/loadBalancerIPs: 172.18.203.5` for a fixed IP |

`spec.loadBalancerIP` is deprecated (it cannot express dual-stack); use the provider's annotation instead.

### ExternalName

An `ExternalName` Service is only a DNS alias: CoreDNS answers queries for the Service name with a `CNAME` to `spec.externalName`. There is no ClusterIP, no proxying and no port translation. It is handy to give an external dependency an in-cluster name that you can later switch to a real Service without touching the clients.

```yaml
# file: svc/externalname.yaml
apiVersion: v1
kind: Service
metadata:
  name: docs
spec:
  type: ExternalName
  externalName: kubernetes.io
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/externalname.yaml
service/docs created
$ kubectl get service docs
NAME   TYPE           CLUSTER-IP   EXTERNAL-IP     PORT(S)   AGE
docs   ExternalName   <none>       kubernetes.io   <none>    <any>
$ kubectl exec client -- dig +noall +answer docs.default.svc.cluster.local
docs.default.svc.cluster.local.	<any>	CNAME	kubernetes.io.
...
```

Limits of ExternalName: HTTP clients send `Host: docs` and TLS clients ask for a certificate for `docs`, which the external server does not have. It works well for protocols that do not care about the name (databases, many TCP protocols), and badly for HTTPS.

### Headless Services

Set `clusterIP: None` and you get a **headless** Service: no virtual IP, no kube-proxy rules. DNS returns the IPs of the ready Pods directly, one `A` record per Pod. Clients then choose a Pod themselves. Uses: client-side load balancing (gRPC clients that balance across all Pods), databases and clusters whose members must address each other, and StatefulSets, which need a headless Service for their stable per-Pod names (`web-0.web-headless...`, see [guide 02](02-workloads.md)).

```yaml
# file: svc/headless.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  selector: {app: web}
  ports:
  - name: http
    port: 80
    targetPort: http
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/headless.yaml
service/web-headless created
$ kubectl get service web-headless
NAME           TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
web-headless   ClusterIP   None         <none>        80/TCP    <any>
$ kubectl exec client -- dig +short web-headless.default.svc.cluster.local | sort | wc -l
3
$ kubectl exec client -- dig +short web.default.svc.cluster.local
10.96.<any>
```

Three addresses for the headless Service, one virtual address for the normal one.

### Services without a selector

Leave out the selector and Kubernetes creates **no** EndpointSlices: you write them yourself. Clients still get a ClusterIP, a DNS name and kube-proxy load balancing, but the backends can be anything with an IP: a database on a VM, a service in another cluster, a host you are migrating. Here a container outside Kubernetes plays "the legacy server": we start it on the `kind` Docker network, so it has an IP the Pods can route to.

```console
$ docker run -d --quiet --name g03-legacy --network kind traefik/whoami:v1.12.0 --name legacy-vm > /dev/null
$ docker inspect g03-legacy -f '{{.NetworkSettings.Networks.kind.IPAddress}}'
172.18.0.<any>
```

```yaml
# file: svc/legacy.yaml
apiVersion: v1
kind: Service
metadata:
  name: legacy
spec:                              # no selector
  ports:
  - name: http
    port: 80
    targetPort: 80
```

The EndpointSlice must carry the label `kubernetes.io/service-name` to be linked to the Service, and a `managedBy` label that is *not* the EndpointSlice controller's own, so the controller leaves it alone. We fill in the container's IP with `sed`, because Docker assigns it:

```yaml
# file: svc/legacy-slice.yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-1
  labels:
    kubernetes.io/service-name: legacy
    endpointslice.kubernetes.io/managed-by: guide-03.example.com
addressType: IPv4
ports:
- name: http                       # must match the Service port name
  port: 80
  protocol: TCP
endpoints:
- addresses: ["LEGACY_IP"]
  conditions:
    ready: true
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/legacy.yaml
service/legacy created
$ sed "s/LEGACY_IP/$(docker inspect g03-legacy -f '{{.NetworkSettings.Networks.kind.IPAddress}}')/" svc/legacy-slice.yaml | kubectl apply -f -
endpointslice.discovery.k8s.io/legacy-1 created
$ kubectl exec client -- curl -s --retry 10 --retry-connrefused --retry-delay 1 http://legacy/ | grep Name
Name: legacy-vm
```

A Service without a selector is also the right tool when the backend is in another namespace's Service... no: for that, call the other Service's DNS name directly (`web.other-ns`). Use selector-less Services for things *outside* Kubernetes. You cannot put another Service's ClusterIP into an EndpointSlice: kube-proxy does not proxy to virtual IPs.

### `externalIPs` (avoid)

`spec.externalIPs` makes kube-proxy accept traffic for arbitrary IPs that you route to a node yourself. Any user who can create Services can use it to capture traffic for any IP (CVE-2020-8554), so most clusters block it with an admission policy. Prefer LoadBalancer.

## 6. Traffic policies and source IP

Four Service fields change *which* endpoint a connection goes to.

| Field | Values | Applies to | Effect |
|---|---|---|---|
| `sessionAffinity` | `None` (default), `ClientIP` | all traffic | the same client IP keeps going to the same Pod |
| `externalTrafficPolicy` | `Cluster` (default), `Local` | NodePort, LoadBalancer (traffic from outside) | `Local`: only endpoints on the receiving node, no SNAT, client IP preserved |
| `internalTrafficPolicy` | `Cluster` (default), `Local` | ClusterIP traffic from Pods in the cluster | `Local`: only endpoints on the client's node |
| `trafficDistribution` | `PreferSameZone`, `PreferSameNode` (and the older alias `PreferClose`) | ClusterIP traffic | a *preference* for nearby endpoints, falling back to others |

### Session affinity

`sessionAffinity: ClientIP` pins each client IP to one Pod for `timeoutSeconds` (default 10800, three hours). It works per *client IP*, so every Pod behind one NAT gateway looks like one client. It is not a substitute for a shared session store.

```yaml
# file: svc/sticky.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-sticky
spec:
  selector: {app: web}
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 600
  ports:
  - name: http
    port: 80
    targetPort: http
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/sticky.yaml
service/web-sticky created
$ kubectl exec client -- curl -s --retry 5 --retry-connrefused --retry-delay 1 -o /dev/null http://web-sticky/
$ kubectl exec client -- sh -c 'for i in $(seq 30); do curl -s http://web-sticky/ | head -n 1; done | sort | uniq -c | wc -l'
1
```

All 30 requests landed on one Pod (`web` spreads them over three, as we saw).

### `externalTrafficPolicy`: keeping the client's IP

With the default `Cluster` policy, a node that receives external traffic forwards it to any endpoint and SNATs it, so the Pod sees a node IP (we saw `RemoteAddr: 172.18.0.x` in [section 5](#5-service-types)). With `Local`, a node only forwards to endpoints **on itself**, without SNAT, so the Pod sees the real client IP. The price: a node with no local endpoint *drops* the traffic. A cloud load balancer avoids those nodes by probing the **health check node port** that Kubernetes allocates for `Local` LoadBalancer Services: it answers 200 only on nodes that have local endpoints.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl patch service web-nodeport -p '{"spec":{"externalTrafficPolicy":"Local"}}'
service/web-nodeport patched
$ until ! curl -s -m 2 -o /dev/null http://127.0.0.1:54301/; do sleep 1; done
$ curl -s -m 3 http://127.0.0.1:54301/ ; echo "exit code $?"
exit code 28
$ curl -s http://$(kubectl get node $(kubectl get pods -l app=web -o jsonpath='{.items[0].spec.nodeName}') -o jsonpath='{.status.addresses[0].address}'):30080/ | grep RemoteAddr
RemoteAddr: 172.18.0.<any>
```

kube-proxy needs a moment to apply a change, so the `until` loop waits until the old behavior is gone. Then the request to the control-plane node, which runs no `web` Pod, is dropped (curl timed out, exit code 28). The second went straight to the NodePort of a worker that runs a `web` Pod, and this time `RemoteAddr` is `172.18.0.1`, the Docker bridge gateway, which is your machine: the real client address. (Reaching a node IP from the host only works on Linux.)

Rules of thumb: use `Local` when the application must see client IPs (logging, rate limiting, geo-IP) and the load balancer supports health checks; Ingress and Gateway controllers often run with `Local` for that reason. An alternative that keeps `Cluster` is the PROXY protocol or the `X-Forwarded-For` header set by a proxy in front.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl patch service web-nodeport -p '{"spec":{"externalTrafficPolicy":"Cluster"}}'
service/web-nodeport patched
```

### `internalTrafficPolicy: Local`

The same idea for in-cluster clients: only endpoints on the client's own node. It suits node-local agents (a log collector or a cache in a DaemonSet), where crossing nodes is pointless. If the client's node has no endpoint, the connection fails; there is no fallback. To see it, we run one backend on `g03-worker2` only; `client` is on `g03-worker`:

```yaml
# file: svc/node-local.yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-w2
  labels: {app: agent}
spec:
  nodeSelector: {kubernetes.io/hostname: g03-worker2}
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    args: ["--name", "agent-on-worker2"]
    readinessProbe:
      httpGet: {path: /health, port: 80}
      periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: agent
spec:
  selector: {app: agent}
  internalTrafficPolicy: Local
  ports:
  - port: 80
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/node-local.yaml
pod/agent-w2 created
service/agent created
$ kubectl wait --for=condition=Ready pod/agent-w2 --timeout=120s
pod/agent-w2 condition met
$ kubectl exec client-w2 -- curl -s --retry 5 --retry-connrefused http://agent/ | grep Name
Name: agent-on-worker2
$ kubectl exec client -- curl -s -m 3 http://agent/ ; echo "exit code $?"
command terminated with exit code 28
exit code 28
```

From `client-w2`, a second toolbox Pod on `g03-worker2`, it works (the `--retry` flags give kube-proxy a moment to program the new Service). From `g03-worker` the Service is unreachable: the packets are dropped and curl times out.

### `trafficDistribution`: prefer close endpoints

`trafficDistribution` is softer: kube-proxy *prefers* endpoints in the same zone (`PreferSameZone`) or on the same node (`PreferSameNode`) and falls back to all endpoints when there is none nearby. It saves cross-zone data transfer costs in the cloud and latency everywhere. The EndpointSlice controller implements it by writing **hints** into the EndpointSlices, and kube-proxy filters on them:

```yaml
# file: svc/prefer-node.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-near
spec:
  selector: {app: web}
  trafficDistribution: PreferSameNode
  ports:
  - name: http
    port: 80
    targetPort: http
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/prefer-node.yaml
service/web-near created
$ kubectl exec client -- curl -s --retry 5 --retry-connrefused --retry-delay 1 -o /dev/null http://web-near/
$ kubectl get endpointslices -l kubernetes.io/service-name=web-near -o jsonpath='{range .items[0].endpoints[*]}{.nodeName}: hints={.hints}{"\n"}{end}' | sort -u
g03-worker2: hints={"forNodes":[{"name":"g03-worker2"}]}
g03-worker: hints={"forNodes":[{"name":"g03-worker"}]}
$ kubectl exec client -- sh -c 'for i in $(seq 20); do curl -s http://web-near/ | head -n 1; done | sort -u' | sed 's/^Hostname: //' | xargs -I{} kubectl get pod {} -o jsonpath='{.spec.nodeName}{"\n"}' | sort -u
g03-worker
```

Every endpoint got a `forNodes` hint naming its own node, and all 20 requests from `client` (on `g03-worker`) were answered by Pods on `g03-worker`. Older material describes **topology-aware routing** with the annotation `service.kubernetes.io/topology-mode: Auto`, which balances by zone CPU capacity; `trafficDistribution` replaces it for most uses.

## 7. EndpointSlices

An **EndpointSlice** (`discovery.k8s.io/v1`) lists up to 100 endpoints (by default) of one Service, with one address type (`IPv4`, `IPv6` or `FQDN`) and one set of ports. Big Services get several slices, so a change to one Pod rewrites one small object instead of one giant list that every kube-proxy must download again. That was the problem with the old `Endpoints` object.

Each endpoint carries **conditions**:

| Condition | Meaning |
|---|---|
| `ready` | the Pod is Ready and not terminating; normal traffic goes only to ready endpoints |
| `serving` | the Pod passes its readiness probe, even if it is terminating |
| `terminating` | the Pod is shutting down |

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{range .items[0].endpoints[*]}{.targetRef.name} ready={.conditions.ready} serving={.conditions.serving} terminating={.conditions.terminating}{"\n"}{end}'
web-<any> ready=true serving=true terminating=false
web-<any> ready=true serving=true terminating=false
web-<any> ready=true serving=true terminating=false
```

### Readiness takes a Pod out of rotation

`whoami` lets us change its `/health` answer with a `POST`, and our readiness probe calls `/health`. Make one Pod report 500 and watch it leave the Service:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- curl -s -X POST -d 500 http://$(kubectl get pods -l app=web -o jsonpath='{.items[0].status.podIP}')/health
$ kubectl wait --for=condition=Ready=false pod/$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}') --timeout=60s
pod/web-<any> condition met
$ until kubectl get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{.items[0].endpoints[*].conditions.ready}' | grep -q false; do sleep 1; done
$ kubectl get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{range .items[0].endpoints[*]}ready={.conditions.ready} serving={.conditions.serving}{"\n"}{end}' | sort
ready=false serving=false
ready=true serving=true
ready=true serving=true
$ kubectl exec client -- sh -c 'until [ "$(for i in $(seq 30); do curl -s http://web/ | head -n 1; done | sort -u | wc -l)" -eq 2 ]; do sleep 1; done; echo "only 2 Pods answer now"'
only 2 Pods answer now
$ kubectl exec client -- curl -s -X POST -d 200 http://$(kubectl get pods -l app=web -o jsonpath='{.items[0].status.podIP}')/health
$ kubectl wait --for=condition=Ready pod/$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}') --timeout=60s
pod/web-<any> condition met
```

The change is not instant: the probe must fail three times in a row (`failureThreshold`), the EndpointSlice is updated, and then every kube-proxy rewrites its rules, so the loop waits until only two Pods answer. The Pod was not restarted (readiness never restarts anything; liveness does). It simply stopped receiving new connections until it was healthy again. This is how a Pod should signal "I am overloaded" or "my database is down", and why readiness probes must not check *other* services too eagerly: if every Pod depends on the same database, they all leave the Service at once.

### Terminating endpoints

When a Pod is deleted, it immediately becomes `ready=false, terminating=true`, while `serving` keeps tracking its readiness probe. kube-proxy stops sending *new* connections to it. If **all** endpoints are terminating (a full rollout gone wrong, a scale to zero), kube-proxy falls back to the ones still `serving`, rather than dropping traffic. Watch a Pod with a 20-second `preStop` sleep (the built-in `sleep` action needs no shell in the image):

```yaml
# file: svc/slow.yaml
apiVersion: v1
kind: Pod
metadata:
  name: slow
  labels: {app: slow}
spec:
  terminationGracePeriodSeconds: 30
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    readinessProbe:
      httpGet: {path: /health, port: 80}
      periodSeconds: 2
    lifecycle:
      preStop:
        sleep: {seconds: 20}
---
apiVersion: v1
kind: Service
metadata:
  name: slow
spec:
  selector: {app: slow}
  ports:
  - port: 80
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f svc/slow.yaml
pod/slow created
service/slow created
$ kubectl wait --for=condition=Ready pod/slow --timeout=120s
pod/slow condition met
$ kubectl get endpointslices -l kubernetes.io/service-name=slow -o jsonpath='{range .items[0].endpoints[*]}ready={.conditions.ready} serving={.conditions.serving} terminating={.conditions.terminating}{"\n"}{end}'
ready=true serving=true terminating=false
$ kubectl delete pod slow --wait=false
pod "slow" deleted from default namespace
$ kubectl wait endpointslices -l kubernetes.io/service-name=slow --for=jsonpath='{.endpoints[0].conditions.terminating}'=true --timeout=30s
endpointslice.discovery.k8s.io/slow-<any> condition met
$ kubectl get endpointslices -l kubernetes.io/service-name=slow -o jsonpath='{range .items[0].endpoints[*]}ready={.conditions.ready} serving={.conditions.serving} terminating={.conditions.terminating}{"\n"}{end}'
ready=false serving=true terminating=true
$ kubectl exec client -- curl -s -m 3 http://slow/ | head -n 1
Hostname: slow
```

During the 20 seconds the Pod was terminating but still serving, and the Service kept answering through it because it was the only endpoint left. Graceful shutdown in detail (why `preStop` sleeps exist at all) is in [guide 02](02-workloads.md).

### `publishNotReadyAddresses`

Some clustered software (databases, Elasticsearch, etcd) must find its peers *before* they are ready, to form the cluster. `publishNotReadyAddresses: true` on a (usually headless) Service publishes all endpoints regardless of readiness, in DNS and in EndpointSlices.

### The legacy `Endpoints` API

The old `v1 Endpoints` object still exists (the EndpointSlice *mirroring* controller even copies hand-written Endpoints into slices), but it is deprecated since Kubernetes 1.33 and holds at most 1000 addresses. `kubectl` tells you so:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl get endpoints web
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME   ENDPOINTS<any> AGE
web    10.244.<any>,10.244.<any>,10.244.<any> <any>
```

Use EndpointSlices in new code and in tools; `kubectl get endpointslices -l kubernetes.io/service-name=NAME` is the command to remember.

## 8. How kube-proxy implements Services

kube-proxy runs on every node (a DaemonSet in kind and kubeadm clusters). It does not carry traffic itself; it watches Services and EndpointSlices and writes kernel rules. It has three modes on Linux:

| Mode | Status (Kubernetes 1.37) | How it works | Scales |
|---|---|---|---|
| `iptables` | default, stable | chains in the `nat` table, a random jump per endpoint | rule updates and first-packet matching grow with the number of Services |
| `nftables` | stable since 1.33, recommended for new clusters on kernel 5.13+ | one nftables table with verdict maps | lookups are hash-map based; much faster updates |
| `ipvs` | **deprecated** since 1.35, removal planned for 1.40 | the kernel's IP Virtual Server load balancer | was the fast option before nftables |

In all modes the first packet of a connection is translated and **conntrack** (the kernel's connection tracking) remembers the choice, so later packets of the same connection skip the rules.

### iptables mode, rule by rule

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl -n kube-system get configmap kube-proxy -o jsonpath='{.data.config\.conf}' | grep -E '^(mode|clusterCIDR):'
clusterCIDR: 10.244.0.0/16
mode: iptables
$ docker exec g03-worker iptables-save -t nat | grep -F '"default/web:http'
-A KUBE-SEP-<any> -s 10.244.<any>/32 -m comment --comment "default/web:http" -j KUBE-MARK-MASQ
-A KUBE-SEP-<any> -p tcp -m comment --comment "default/web:http" -m tcp -j DNAT --to-destination 10.244.<any>
-A KUBE-SEP-<any> -s 10.244.<any>/32 -m comment --comment "default/web:http" -j KUBE-MARK-MASQ
-A KUBE-SEP-<any> -p tcp -m comment --comment "default/web:http" -m tcp -j DNAT --to-destination 10.244.<any>
-A KUBE-SEP-<any> -s 10.244.<any>/32 -m comment --comment "default/web:http" -j KUBE-MARK-MASQ
-A KUBE-SEP-<any> -p tcp -m comment --comment "default/web:http" -m tcp -j DNAT --to-destination 10.244.<any>
-A KUBE-SERVICES -d 10.96.<any>/32 -p tcp -m comment --comment "default/web:http cluster IP" -m tcp --dport 80 -j KUBE-SVC-CDGGSHYLG3RE2FKL
-A KUBE-SVC-CDGGSHYLG3RE2FKL ! -s 10.244.0.0/16 -d 10.96.<any>/32 -p tcp -m comment --comment "default/web:http cluster IP" -m tcp --dport 80 -j KUBE-MARK-MASQ
-A KUBE-SVC-CDGGSHYLG3RE2FKL -m comment --comment "default/web:http -> 10.244.<any>" -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-<any>
-A KUBE-SVC-CDGGSHYLG3RE2FKL -m comment --comment "default/web:http -> 10.244.<any>" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-<any>
-A KUBE-SVC-CDGGSHYLG3RE2FKL -m comment --comment "default/web:http -> 10.244.<any>" -j KUBE-SEP-<any>
```

Read it from the bottom up, as a packet does:

1. `KUBE-SERVICES` (jumped to from `PREROUTING` for Pod traffic and from `OUTPUT` for the node's own traffic) matches *destination = ClusterIP, port 80* and jumps to the Service chain `KUBE-SVC-...`. The chain name is a hash of `namespace/name:port`.
2. `KUBE-SVC-...` first marks traffic that does not come from a Pod (`! -s 10.244.0.0/16`) for masquerading. Then it picks an endpoint: the first rule matches with probability 1/3, the second with 1/2 of the remaining, the last always. That gives each endpoint one third.
3. `KUBE-SEP-...` (service endpoint) DNATs the packet to `PodIP:80`. Its first rule marks hairpin traffic (a Pod calling its own Service and landing on itself) for masquerading.

The `nfacct` matches count packets for kube-proxy's metrics. NodePorts go through `KUBE-NODEPORTS` and `KUBE-EXT-...` chains; the filter table rejects connections to Services with *no endpoints at all* with an instant "connection refused" (curl exit code 7), which is easier to diagnose than a timeout. Now look at conntrack on the client's node after a request:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- curl -s -o /dev/null http://web/
$ docker exec g03-worker conntrack -L -p tcp -d $(kubectl get service web -o jsonpath='{.spec.clusterIP}') 2>/dev/null | head -n 1
tcp      6 <any> TIME_WAIT src=10.244.<any> dst=10.96.<any> sport=<any> dport=80 src=10.244.<any> dst=10.244.<any> sport=80 dport=<any> [ASSURED] mark=0 <any>
```

The entry shows the original direction (client Pod → ClusterIP:80) and the reply direction (Pod IP:80 → client Pod): the DNAT lives in conntrack for the lifetime of the connection. That is why deleting a backend does not break *established* connections immediately, and why long-lived connections never move to new Pods.

### nftables mode

The `g03-calico` cluster runs kube-proxy in nftables mode. Give it a Service and look at its table:

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl create deployment web --image=traefik/whoami:v1.12.0 --replicas=2
deployment.apps/web created
$ kubectl expose deployment web --port 80
service/web exposed
$ kubectl rollout status deployment/web --timeout=180s
...
deployment "web" successfully rolled out
$ docker exec g03-calico-worker nft list table ip kube-proxy | grep -c 'chain '
20
$ docker exec g03-calico-worker nft list map ip kube-proxy service-ips
table ip kube-proxy {
	map service-ips {
		type ipv4_addr . inet_proto . inet_service : verdict
		comment "ClusterIP, ExternalIP and LoadBalancer IP traffic"
...
<any>10.96.<any> . tcp . 80 : goto service-<any>-default/web/tcp/<any>
...
	}
}
$ docker exec g03-calico-worker nft list table ip kube-proxy | grep -A 2 'chain service-.*-default/web/tcp/ {'
	chain service-PFISGYVC-default/web/tcp/ {
		meta l4proto tcp dnat ip to numgen random mod 2 map { 0 : 192.168.<any> . 80, 1 : 192.168.<any> . 80 }
	}
$ docker exec g03-calico-worker nft list table ip kube-proxy | grep -A 3 'chain cluster-ips-check'
	chain cluster-ips-check {
		ip daddr @cluster-ips reject comment "Reject traffic to invalid ports of ClusterIPs"
		ip daddr 10.96.0.0/16 drop comment "Drop traffic to unallocated ClusterIPs"
	}
```

Instead of a linear list of rules, the `service-ips` **map** goes straight from *(ClusterIP, protocol, port)* to the Service chain, and the Service chain DNATs to an endpoint chosen with `numgen random mod 2` from a small map. The cost of a lookup no longer depends on how many Services exist. The `cluster-ips-check` chain also *rejects* traffic to a ClusterIP on an undeclared port and drops traffic to unallocated ClusterIPs, instead of letting it leave through the default route as iptables mode does (our `curl http://web:8080/` timed out on `g03`; here it would be refused at once). The element order of an nftables map listing is not stable, hence the `...` lines.

### IPVS mode (deprecated)

IPVS mode programs the kernel's IPVS load balancer (with scheduling algorithms such as round-robin and least-connection) and was the high-scale choice before nftables. It is deprecated since 1.35 and SIG Network plans to remove it in 1.40; kubeadm clusters using it should migrate to nftables by setting `mode: nftables` in the `kube-proxy` ConfigMap and restarting the kube-proxy Pods. Not run here:

```yaml
# kube-proxy configuration fragment (not run)
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: ipvs                 # deprecated; use nftables
ipvs:
  scheduler: lc            # least connection
```

### Replacing kube-proxy

Cilium (and Calico in eBPF mode) can take over Service load balancing entirely with eBPF programs attached to network interfaces and sockets. Connections are translated once, at `connect()` time, so there is no per-packet NAT for in-cluster traffic, and the cost does not grow with the number of Services. You install the cluster without kube-proxy (`kubeProxyMode: none` in kind) and turn on the plugin's replacement (`kubeProxyReplacement: true` in Cilium's Helm values). Not run here.

## 9. DNS

Service discovery in Kubernetes is DNS. Every cluster runs a DNS server, almost always **CoreDNS**, as a Deployment behind a Service that is still called `kube-dns` for compatibility. The kubelet writes its ClusterIP into every Pod's `/etc/resolv.conf`.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl -n kube-system get service kube-dns
NAME       TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP   <any>
$ kubectl -n kube-system get deployment coredns -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
registry.k8s.io/coredns/coredns:v1.14.6
$ kubectl exec client -- cat /etc/resolv.conf
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

Three lines do all the work:

- `nameserver 10.96.0.10`: the `kube-dns` ClusterIP (the tenth address of the Service CIDR, by kubeadm convention).
- `search default.svc.cluster.local svc.cluster.local cluster.local`: short names are tried with these suffixes. The first one contains the **Pod's own namespace**, which is why `web` works inside `default` and `web.other-namespace` works across namespaces. On many machines kind also copies the host's search domains here (our host has none).
- `options ndots:5`: a name with **fewer than five dots** is tried with every search suffix *first*, and only then as written. That is the source of the most common DNS performance surprise; see below.

### The records

| Query | Answer |
|---|---|
| `web.default.svc.cluster.local` (A/AAAA) | the ClusterIP; for a headless Service, the IPs of all ready Pods |
| `_http._tcp.web.default.svc.cluster.local` (SRV) | port and target for each *named* port |
| reverse lookup of a ClusterIP (PTR) | `web.default.svc.cluster.local` |
| `10-244-1-4.default.pod.cluster.local` (A) | `10.244.1.4`; Pod "records" are synthesized from the name, without any check (`pods insecure`) |
| `10-244-1-4.web-headless.default.svc.cluster.local` | a Pod behind a headless Service |
| `HOSTNAME.SUBDOMAIN.default.svc.cluster.local` | a Pod with `hostname` and `subdomain` set, when a headless Service named like the subdomain selects it (StatefulSets do this for you) |
| `docs.default.svc.cluster.local` (ExternalName) | a CNAME to the external name |

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- nslookup web
;; Got recursion not available from 10.96.0.10
Server:		10.96.0.10
Address:	10.96.0.10#53

Name:	web.default.svc.cluster.local
Address: 10.96.<any>
;; Got recursion not available from 10.96.0.10
$ kubectl exec client -- dig +short web.default.svc.cluster.local
10.96.<any>
$ kubectl exec client -- dig +short SRV _http._tcp.web.default.svc.cluster.local
0 100 80 web.default.svc.cluster.local.
$ kubectl exec client -- dig +short SRV _http._tcp.web-headless.default.svc.cluster.local | sort
0 33 80 10-244-<any>.web-headless.default.svc.cluster.local.
0 33 80 10-244-<any>.web-headless.default.svc.cluster.local.
0 33 80 10-244-<any>.web-headless.default.svc.cluster.local.
$ kubectl exec client -- dig +short -x $(kubectl get service web -o jsonpath='{.spec.clusterIP}')
web.default.svc.cluster.local.
$ kubectl exec client -- dig +short $(kubectl get pod server -o jsonpath='{.status.podIP}' | tr . -).default.pod.cluster.local
10.244.<any>
$ kubectl exec client -- dig +short does-not-exist.default.svc.cluster.local; echo "(empty answer)"
(empty answer)
```

`dig` does **not** use the search list unless you pass `+search`, so give it full names; `nslookup`, `host`, `getent hosts` and applications do use it. The `Got recursion not available` line from `nslookup` is harmless: CoreDNS answers cluster names authoritatively.

### Names across namespaces

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl create namespace shop
namespace/shop created
$ kubectl -n shop create deployment catalog --image=traefik/whoami:v1.12.0
deployment.apps/catalog created
$ kubectl -n shop expose deployment catalog --port 80
service/catalog exposed
$ kubectl -n shop rollout status deployment/catalog --timeout=120s
...
deployment "catalog" successfully rolled out
$ kubectl exec client -- curl -s -m 3 http://catalog/ ; echo "exit code $?"
command terminated with exit code 6
exit code 6
$ kubectl exec client -- curl -s --retry 5 --retry-connrefused --retry-delay 1 http://catalog.shop/ | head -n 1
Hostname: catalog-<any>
$ kubectl exec client -- curl -s http://catalog.shop.svc.cluster.local/ | head -n 1
Hostname: catalog-<any>
```

`catalog` alone becomes `catalog.default.svc.cluster.local`, which does not exist (curl exit code 6: could not resolve host). `catalog.shop` matches the second search suffix. In configuration files, prefer the full name `catalog.shop.svc.cluster.local` (or with a trailing dot, see below): it is unambiguous and resolves in one query.

### Stable names for single Pods: `hostname` and `subdomain`

```yaml
# file: dns/named-pod.yaml
apiVersion: v1
kind: Service
metadata:
  name: boxes                      # must equal the Pods' subdomain
spec:
  clusterIP: None
  selector: {app: boxes}
  ports:
  - port: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: box-pod
  labels: {app: boxes}
spec:
  hostname: box1
  subdomain: boxes
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f dns/named-pod.yaml
service/boxes created
pod/box-pod created
$ kubectl wait --for=condition=Ready pod/box-pod --timeout=120s
pod/box-pod condition met
$ kubectl exec client -- curl -s http://box1.boxes/ | head -n 1
Hostname: box1
```

The Pod's hostname is now `box1` and its fully qualified name `box1.boxes.default.svc.cluster.local`. This is exactly what a StatefulSet sets up for `name-0`, `name-1`... ([guide 02](02-workloads.md)).

### CoreDNS configuration: the Corefile

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl -n kube-system get configmap coredns -o jsonpath='{.data.Corefile}'
.:53 {
    errors
    health {
       lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf {
       max_concurrent 1000
    }
    cache 30 {
       disable success cluster.local
       disable denial cluster.local
    }
    loop
    reload
    loadbalance
}
```

Each line is a **plugin**:

| Plugin | Job |
|---|---|
| `errors`, `log` | log errors; `log` (not enabled by default) logs every query |
| `health`, `ready` | liveness (`:8080/health`) and readiness (`:8181/ready`) endpoints for the probes |
| `kubernetes cluster.local in-addr.arpa ip6.arpa` | answers for Services and Pods from the API; `pods insecure` synthesizes Pod records; `ttl 30` |
| `prometheus :9153` | metrics |
| `forward . /etc/resolv.conf` | everything else goes to the node's upstream resolvers |
| `cache 30` | caches answers (here: not for `cluster.local`, which is always fresh) |
| `loop` | detects forwarding loops (a classic when the node's resolver is `127.0.0.53`) |
| `reload` | re-reads the Corefile when the ConfigMap changes (within about a minute) |
| `loadbalance` | shuffles the order of A records |

We change it to log every query (to see the `ndots` problem) and to answer for a private zone `corp.example` from a static list, the way you would wire a company DNS zone (with `forward corp.example 10.0.0.53` for a real DNS server):

```yaml
# file: dns/coredns.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        log
        health {
           lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
           ttl 30
        }
        prometheus :9153
        forward . /etc/resolv.conf {
           max_concurrent 1000
        }
        cache 30 {
           disable success cluster.local
           disable denial cluster.local
        }
        loop
        reload
        loadbalance
    }
    corp.example:53 {
        errors
        hosts {
           172.18.0.1 gateway.corp.example
           fallthrough
        }
    }
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl replace -f dns/coredns.yaml
configmap/coredns replaced
$ kubectl -n kube-system get pods -l k8s-app=kube-dns -o name > old-coredns.txt
$ kubectl -n kube-system rollout restart deployment coredns
deployment.apps/coredns restarted
$ kubectl -n kube-system rollout status deployment coredns --timeout=120s
...
deployment "coredns" successfully rolled out
$ kubectl -n kube-system wait --for=delete $(cat old-coredns.txt) --timeout=120s > /dev/null
```

Restarting is faster than waiting for `reload`; waiting until the old Pods are gone makes sure no query is still answered by the old configuration. We test the new `corp.example` zone below. A broken Corefile makes CoreDNS crash, and with it all name resolution in the cluster: on a real cluster keep a copy of the working version and watch `kubectl -n kube-system logs -l k8s-app=kube-dns` after each change. Managed clusters often protect the main Corefile and offer a separate ConfigMap for custom zones (for example `coredns-custom` on AKS).

### The `ndots:5` pitfall

With `ndots:5`, a lookup of `kubernetes.io` (one dot) is first tried as `kubernetes.io.default.svc.cluster.local`, then `kubernetes.io.svc.cluster.local`, then `kubernetes.io.cluster.local`, and only then as `kubernetes.io`. Each try is an `A` and an `AAAA` query. Watch it in the CoreDNS log:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- getent ahosts kubernetes.io > /dev/null
$ kubectl -n kube-system logs -l k8s-app=kube-dns --since=5m | sed -nE 's/.*"(A|AAAA) IN ([^ ]*kubernetes\.io\.[^ ]*) .*" ([A-Z]+) .*/\2 \1 \3/p' | sort -u
kubernetes.io. A NOERROR
kubernetes.io. AAAA NOERROR
kubernetes.io.cluster.local. A NXDOMAIN
kubernetes.io.cluster.local. AAAA NXDOMAIN
kubernetes.io.default.svc.cluster.local. A NXDOMAIN
kubernetes.io.default.svc.cluster.local. AAAA NXDOMAIN
kubernetes.io.svc.cluster.local. A NXDOMAIN
kubernetes.io.svc.cluster.local. AAAA NXDOMAIN
```

`getent ahosts` resolves a name the way most programs do (`getaddrinfo()`, asking for both IPv4 and IPv6). Eight different queries for one name, six of them doomed (`NXDOMAIN`). Multiply by every outgoing HTTP call of a busy service and CoreDNS load and latency go up; with UDP packet loss each failure can also cost a 5-second timeout. Three fixes:

1. **Trailing dot**: `kubernetes.io.` is a fully qualified name and skips the search list. Works in most clients and in URLs (`https://api.example.com./`), though some TLS and HTTP stacks dislike it.
2. **Lower `ndots`** per Pod with `dnsConfig` (below). `ndots: 2` keeps `web.shop` style names working through the search list.
3. **NodeLocal DNSCache**, a DaemonSet that caches on every node, which cuts latency and conntrack trouble for UDP.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec client -- getent ahosts k8s.io. > /dev/null
$ kubectl -n kube-system logs -l k8s-app=kube-dns --since=5m | sed -nE 's/.*"(A|AAAA) IN ([^ ]*k8s\.io\.[^ ]*) .*" ([A-Z]+) .*/\2 \1 \3/p' | sort -u
k8s.io. A NOERROR
k8s.io. AAAA NOERROR
```

This time we looked up `k8s.io.` with a trailing dot: only the name itself was queried, no search suffixes, no `NXDOMAIN`.

### `dnsPolicy`, `dnsConfig` and `hostAliases`

| `dnsPolicy` | Pod resolv.conf |
|---|---|
| `ClusterFirst` (default) | cluster DNS, cluster search list |
| `Default` | **the node's** resolv.conf (confusingly, not the default); no cluster names |
| `ClusterFirstWithHostNet` | cluster DNS for Pods with `hostNetwork: true` (they get `Default` behavior otherwise) |
| `None` | nothing; you must supply everything in `dnsConfig` |

`dnsConfig` *adds* nameservers, search domains and options to what the policy produced. `hostAliases` adds lines to the Pod's `/etc/hosts`, for a name that is not in any DNS:

```yaml
# file: dns/dns-config.yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-tuned
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
    - name: ndots
      value: "2"
    - name: timeout
      value: "2"
    searches:
    - corp.example
  hostAliases:
  - ip: 10.1.2.3
    hostnames: [legacy-db.internal]
  containers:
  - name: shell
    image: nicolaka/netshoot:v0.17
    command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: dns-default
spec:
  dnsPolicy: Default               # the node's resolver, no cluster names
  containers:
  - name: shell
    image: nicolaka/netshoot:v0.17
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f dns/dns-config.yaml
pod/dns-tuned created
pod/dns-default created
$ kubectl wait --for=condition=Ready pod/dns-tuned pod/dns-default --timeout=120s
pod/dns-tuned condition met
pod/dns-default condition met
$ kubectl exec dns-tuned -- cat /etc/resolv.conf
search default.svc.cluster.local svc.cluster.local cluster.local corp.example
nameserver 10.96.0.10
options <any>
$ kubectl exec dns-tuned -- sh -c "grep -o -E '(ndots|timeout):[0-9]+' /etc/resolv.conf | sort"
ndots:2
timeout:2
$ kubectl exec dns-tuned -- grep legacy-db /etc/hosts
10.1.2.3	legacy-db.internal
$ kubectl exec dns-tuned -- getent hosts gateway
172.18.0.1        gateway.corp.example  gateway.corp.example gateway
$ kubectl exec dns-tuned -- getent hosts legacy-db.internal
10.1.2.3          legacy-db.internal  legacy-db.internal
$ kubectl exec dns-default -- cat /etc/resolv.conf
nameserver 172.18.0.1
options ndots:0
$ kubectl exec dns-default -- getent hosts web.default.svc.cluster.local ; echo "exit code $?"
command terminated with exit code 2
exit code 2
```

`dns-tuned` resolves the short name `gateway` through the extra search domain, and CoreDNS answered it from the `corp.example` zone we added. `/etc/hosts` entries win over DNS for `legacy-db.internal`. `dns-default` got the kind node's own resolv.conf (which Docker generated: its resolver on the `kind` network, `172.18.0.1`) and cannot see cluster names at all (`getent` exit code 2: not found).

### DNS operations notes

- **Scale CoreDNS** with the cluster: the `cluster-proportional-autoscaler` adds replicas per nodes/cores. Two replicas are the minimum for availability.
- **Negative caching** and Pod churn: a Service created *after* a client cached its `NXDOMAIN` will fail until the TTL expires (here caching of `cluster.local` is disabled; many clusters keep `cache 30`).
- **Musl vs glibc**: Alpine images (musl) send queries for all search domains in parallel and handle `ndots` and TCP fallback differently from glibc; some old musl versions did not support TCP DNS at all. If DNS works in a Debian image but not in Alpine, this is why.
- **Headless Services and client caching**: many runtimes (the JVM, some HTTP clients) cache DNS answers longer than the record TTL. Client-side load balancing over a headless Service needs a client that re-resolves.

## 10. Getting traffic into the cluster

| Way in | Layer | One per | Good for | Not good for |
|---|---|---|---|---|
| `kubectl port-forward` | TCP through the API server | developer | debugging, local access | anything production |
| `NodePort` | L4 | Service | labs, your own external LB | many services (port range, every node opens it) |
| `LoadBalancer` | L4 | Service | non-HTTP protocols, one IP per service | dozens of HTTP services (one LB each costs money) |
| **Ingress** | L7 HTTP(S) | many hosts and paths behind one LB | classic HTTP routing, TLS termination | non-HTTP, header-based routing, multi-team ownership (all in annotations) |
| **Gateway API** | L4 and L7 | many routes, many teams | the modern replacement for Ingress: HTTP, gRPC, TLS, TCP; roles; traffic splitting | (it is the recommended path for new setups) |

In all real cases there is a load balancer (cloud, MetalLB, hardware) that sends traffic to an **L7 proxy** running in the cluster (NGINX, Envoy, HAProxy, Traefik...), and that proxy, configured by Ingress or Gateway objects, sends it to Pods. Usually the proxy talks **directly to Pod IPs** from the EndpointSlices, skipping the Service's ClusterIP, which gives it real per-request load balancing, retries and sticky sessions.

`kubectl port-forward` is the universal way in on any laptop (including Docker Desktop on macOS and Windows, where the kind network is not reachable). It tunnels a local port through the API server to one Pod; when you name a Service it picks **one** Pod of it and stays there:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl port-forward service/web 54302:80 > /dev/null &
$ curl -s --retry 10 --retry-connrefused --retry-delay 1 http://127.0.0.1:54302/ | head -n 1
Hostname: web-<any>
```

## 11. Ingress

An **Ingress** (`networking.k8s.io/v1`) is a set of HTTP routing rules: host names and paths mapped to Services, plus TLS settings. The API server only stores it; an **Ingress controller** (a proxy plus a controller that watches Ingresses) implements it. No controller, no effect.

> **ingress-nginx is retired.** The Kubernetes project's `ingress-nginx` controller, the most widely used one, ended maintenance in **March 2026** (announced in November 2025): no more releases, bug fixes or security patches, and its GitHub repository is archived (we checked: the last release is controller v1.15.1 of 19 March 2026). Existing installations keep working, but the Kubernetes Steering and Security Response Committees urge users to migrate. The **Ingress API itself is not deprecated**: it is stable and frozen, and many controllers implement it (Traefik, HAProxy, F5 NGINX Ingress Controller, Contour, cloud controllers such as AWS Load Balancer Controller and GKE Ingress). For new work the project recommends the **Gateway API** ([section 12](#12-the-gateway-api)). We still install ingress-nginx here because you will meet it in countless existing clusters, and because its kind manifest is the simplest way to see Ingress work.

### Installing ingress-nginx on kind

The kind-specific manifest runs the controller with `hostPort` 80 and 443 on the node labeled `ingress-ready=true`, which is our control-plane node, whose ports 80 and 443 are mapped to `127.0.0.1:54380` and `127.0.0.1:54343`.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/kind/deploy.yaml > /dev/null
$ kubectl -n ingress-nginx wait --for=condition=Ready pod -l app.kubernetes.io/component=controller --timeout=300s
pod/ingress-nginx-controller-<any> condition met
$ kubectl get ingressclass
NAME    CONTROLLER             PARAMETERS   AGE
nginx   k8s.io/ingress-nginx   <none>       <any>
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:54380/
404
```

An **IngressClass** names a controller. An Ingress selects one with `spec.ingressClassName`; an IngressClass annotated `ingressclass.kubernetes.io/is-default-class: "true"` catches Ingresses that name none. The 404 comes from the controller's built-in default backend: it is running, but no rule matches yet.

### Two backends

`hashicorp/http-echo` answers every request with a fixed text, which makes routing results easy to read:

```yaml
# file: ingress/apps.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ing
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
  namespace: ing
spec:
  selector:
    matchLabels: {app: blue}
  template:
    metadata:
      labels: {app: blue}
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:1.0
        args: ["-listen=:8080", "-text=blue"]
        ports: [{name: http, containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: blue
  namespace: ing
spec:
  selector: {app: blue}
  ports: [{name: http, port: 80, targetPort: http}]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: green
  namespace: ing
spec:
  selector:
    matchLabels: {app: green}
  template:
    metadata:
      labels: {app: green}
    spec:
      containers:
      - name: echo
        image: hashicorp/http-echo:1.0
        args: ["-listen=:8080", "-text=green"]
        ports: [{name: http, containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: green
  namespace: ing
spec:
  selector: {app: green}
  ports: [{name: http, port: 80, targetPort: http}]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo
  namespace: ing
spec:
  selector:
    matchLabels: {app: echo}
  template:
    metadata:
      labels: {app: echo}
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.12.0
        ports: [{name: http, containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata:
  name: echo
  namespace: ing
spec:
  selector: {app: echo}
  ports: [{name: http, port: 80, targetPort: http}]
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f ingress/apps.yaml
namespace/ing created
deployment.apps/blue created
service/blue created
deployment.apps/green created
service/green created
deployment.apps/echo created
service/echo created
$ kubectl -n ing wait --for=condition=Available deployment --all --timeout=180s
deployment.apps/blue condition met
deployment.apps/echo condition met
deployment.apps/green condition met
```

### Host and path routing

```yaml
# file: ingress/routing.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: ing
spec:
  ingressClassName: nginx
  rules:
  - host: blue.example.test        # name-based virtual hosting
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: {name: blue, port: {name: http}}
  - host: shop.example.test
    http:
      paths:
      - path: /green               # Prefix matches /green and /green/..., not /greenish
        pathType: Prefix
        backend:
          service: {name: green, port: {number: 80}}
      - path: /exact
        pathType: Exact            # only /exact
        backend:
          service: {name: echo, port: {name: http}}
      - path: /
        pathType: Prefix
        backend:
          service: {name: blue, port: {name: http}}
```

`curl --resolve` pins a host name to an address without touching DNS, so the `Host` header and (later) TLS SNI are right:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f ingress/routing.yaml
ingress.networking.k8s.io/shop created
$ kubectl -n ing wait ingress/shop --for=jsonpath='{.status.loadBalancer.ingress[0].hostname}'=localhost --timeout=120s
ingress.networking.k8s.io/shop condition met
$ kubectl -n ing get ingress shop
NAME   CLASS   HOSTS                                 ADDRESS     PORTS   AGE
shop   nginx   blue.example.test,shop.example.test   localhost   80      <any>
$ curl -s --resolve blue.example.test:54380:127.0.0.1 http://blue.example.test:54380/anything
blue
$ curl -s --resolve shop.example.test:54380:127.0.0.1 http://shop.example.test:54380/green/stuff
green
$ curl -s --resolve shop.example.test:54380:127.0.0.1 http://shop.example.test:54380/greenish
blue
$ curl -s --resolve shop.example.test:54380:127.0.0.1 http://shop.example.test:54380/exact | head -n 1
Hostname: echo-<any>
$ curl -s --resolve shop.example.test:54380:127.0.0.1 http://shop.example.test:54380/exact/more
blue
$ curl -s -o /dev/null -w '%{http_code}\n' --resolve other.example.test:54380:127.0.0.1 http://other.example.test:54380/
404
```

Matching rules worth memorizing:

- **Host** first: exact host, then wildcard hosts (`*.example.test` matches exactly one label), then rules without a host.
- **Path**: `Exact` beats `Prefix`; among prefixes the **longest** wins; `Prefix` matches whole path *elements* (`/green` matches `/green/stuff` but not `/greenish`). `ImplementationSpecific` means "whatever the controller does" (for ingress-nginx: regex-capable).
- No match: the Ingress's `spec.defaultBackend`, else the controller's default 404.

The `ADDRESS` column shows `localhost` because the kind manifest tells the controller to publish that; with a LoadBalancer Service in front of the controller it shows the load balancer IP.

### TLS termination

The controller terminates TLS with a certificate from a Secret of type `kubernetes.io/tls` in the Ingress's namespace. For a lab, a self-signed certificate from `openssl` will do; in production, **cert-manager** obtains and renews certificates (for example from Let's Encrypt) and creates exactly this Secret for you when you annotate the Ingress with `cert-manager.io/cluster-issuer: NAME`.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj '/CN=shop.example.test' -addext 'subjectAltName=DNS:shop.example.test,DNS:*.example.test' -keyout tls.key -out tls.crt 2>/dev/null
$ kubectl -n ing create secret tls shop-tls --cert=tls.crt --key=tls.key
secret/shop-tls created
```

```yaml
# file: ingress/tls.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  namespace: ing
spec:
  ingressClassName: nginx
  tls:
  - hosts: [shop.example.test]
    secretName: shop-tls
  rules:
  - host: shop.example.test
    http:
      paths:
      - path: /green
        pathType: Prefix
        backend:
          service: {name: green, port: {number: 80}}
      - path: /
        pathType: Prefix
        backend:
          service: {name: blue, port: {name: http}}
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f ingress/tls.yaml
ingress.networking.k8s.io/shop configured
$ curl -s --cacert tls.crt --resolve shop.example.test:54343:127.0.0.1 https://shop.example.test:54343/green
green
$ curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve shop.example.test:54380:127.0.0.1 http://shop.example.test:54380/green
308 https://shop.example.test/green
$ curl -s --resolve shop.example.test:54343:127.0.0.1 https://shop.example.test:54343/green ; echo "exit code $?"
exit code 60
```

`curl` trusted the certificate only because we passed it with `--cacert`; without it the handshake fails (exit code 60). `kubectl wait` on the Ingress status is the reliable way to know that the controller has picked up a new Ingress: it writes the address into the status after it has loaded the configuration (a request sent before that gets the default 404). Once a host has TLS, ingress-nginx redirects its plain HTTP requests to HTTPS with a `308` (annotation `nginx.ingress.kubernetes.io/ssl-redirect: "false"` turns that off). The redirect URL has no port because the controller only knows it listens on 443; behind a real load balancer that is exactly right.

### Annotations: the controller-specific part

The Ingress spec covers hosts, paths and TLS and nothing else. Everything else (rewrites, timeouts, body size, rate limits, CORS, auth, canaries) is done with **annotations** that only one controller understands. This is the main reason the Gateway API exists. Two ingress-nginx examples:

```yaml
# file: ingress/annotations.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: ing
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2       # keep only what follows /api
    nginx.ingress.kubernetes.io/limit-rps: "2"            # per client IP
    nginx.ingress.kubernetes.io/limit-burst-multiplier: "1"
spec:
  ingressClassName: nginx
  rules:
  - host: api.example.test
    http:
      paths:
      - path: /api(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service: {name: echo, port: {name: http}}
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f ingress/annotations.yaml
ingress.networking.k8s.io/api created
$ kubectl -n ing wait ingress/api --for=jsonpath='{.status.loadBalancer.ingress[0].hostname}'=localhost --timeout=120s
ingress.networking.k8s.io/api condition met
$ curl -s --resolve api.example.test:54380:127.0.0.1 http://api.example.test:54380/api/orders/42 | grep '^GET'
GET /orders/42 HTTP/1.1
$ for i in $(seq 10); do curl -s -o /dev/null -w '%{http_code}\n' --resolve api.example.test:54380:127.0.0.1 http://api.example.test:54380/api/; done | sort -u
200
503
```

The backend received `GET /orders/42`, and ten quick requests exceeded the rate limit, so some were answered `503` by the controller. Other frequently used ingress-nginx annotations: `proxy-body-size`, `proxy-read-timeout`, `backend-protocol: "GRPC"`, `affinity: cookie`, `auth-url`, `canary` plus `canary-weight` (see [guide 07](07-packaging-and-delivery.md) for canary releases), `configuration-snippet` (disabled by default since it allowed injecting arbitrary NGINX config, the root of CVE-2025-1974 "IngressNightmare").

### Moving from Ingress to Gateway

The `ingress2gateway` tool (kubernetes-sigs) converts Ingress objects, including many ingress-nginx annotations, into Gateway API resources. The concepts map like this: IngressClass → GatewayClass, the controller's Service and listeners → Gateway, each Ingress rule → an HTTPRoute, annotations → typed fields and filters.

## 12. The Gateway API

The **Gateway API** (`gateway.networking.k8s.io`) is the successor of Ingress, developed by SIG Network as CRDs that you install into the cluster. It fixes Ingress's three big problems:

- **Expressiveness without annotations**: header, query and method matching, traffic weights, header rewriting, redirects, mirroring, timeouts and retries are typed fields, portable between implementations.
- **Role separation**: different objects for different owners.
- **More than HTTP**: gRPC, TLS passthrough, TCP and UDP routes.

| Resource | Owner | Says |
|---|---|---|
| `GatewayClass` (cluster-scoped) | infrastructure provider | "gateways of this class are implemented by controller X" (like IngressClass) |
| `Gateway` | cluster operator / platform team | "run a proxy with these listeners (ports, protocols, host names, TLS certs), and accept routes from these namespaces" |
| `HTTPRoute`, `GRPCRoute`, `TLSRoute`, `TCPRoute`, `UDPRoute` | application teams | "send this traffic to these backends"; they attach to Gateways through `parentRefs` |
| `ReferenceGrant` | owner of the target namespace | "routes from namespace A may reference my Services" |
| `BackendTLSPolicy` | application team | "use TLS from the gateway to this backend, verified with this CA" |
| `ListenerSet` | application teams | extra listeners (host names, certificates) merged into a shared Gateway |

The API has two **release channels**. *Standard* contains GA resources and fields: in Gateway API 1.7.0 (October 2026) that is GatewayClass, Gateway, HTTPRoute, GRPCRoute, ReferenceGrant, BackendTLSPolicy, ListenerSet, TLSRoute, TCPRoute and UDPRoute at `v1`. *Experimental* adds fields and resources still in development (`X`-prefixed ones such as `XBackendTrafficPolicy`). Install the CRDs **once per cluster**, matching what your implementation supports. Implementations include Envoy Gateway, NGINX Gateway Fabric, Istio, Cilium, Traefik, Kong, HAProxy, Contour, kgateway, Google/AWS/Azure cloud gateways, and cloud-provider-kind.

### Installing Envoy Gateway

We use **Envoy Gateway 1.10.0**. Its Helm chart installs the Gateway API CRDs it supports (version 1.6.1, experimental channel) and the controller. For each `Gateway`, the controller creates an Envoy proxy Deployment and a `LoadBalancer` Service, which MetalLB gives an address.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.0 -n envoy-gateway-system --create-namespace > /dev/null
$ kubectl -n envoy-gateway-system wait --for=condition=Available deployment/envoy-gateway --timeout=300s
deployment.apps/envoy-gateway condition met
$ kubectl get crd -o custom-columns=NAME:.metadata.name,VERSIONS:.spec.versions[*].name | grep gateway.networking.k8s.io
backendtlspolicies.gateway.networking.k8s.io          v1,v1alpha3
gatewayclasses.gateway.networking.k8s.io              v1,v1beta1
gateways.gateway.networking.k8s.io                    v1,v1beta1
grpcroutes.gateway.networking.k8s.io                  v1
httproutes.gateway.networking.k8s.io                  v1,v1beta1
listenersets.gateway.networking.k8s.io                v1
referencegrants.gateway.networking.k8s.io             v1,v1beta1
tcproutes.gateway.networking.k8s.io                   v1,v1alpha2
tlsroutes.gateway.networking.k8s.io                   v1,v1alpha2,v1alpha3
udproutes.gateway.networking.k8s.io                   v1,v1alpha2
```

### GatewayClass and Gateway

```yaml
# file: gateway/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: v1
kind: Namespace
metadata:
  name: gw-infra                   # the platform team's namespace
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared
  namespace: gw-infra
spec:
  gatewayClassName: eg
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: All                  # Same (default), All, or Selector
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/gateway.yaml
gatewayclass.gateway.networking.k8s.io/eg created
namespace/gw-infra created
gateway.gateway.networking.k8s.io/shared created
$ kubectl wait --for=condition=Programmed -n gw-infra gateway/shared --timeout=300s
gateway.gateway.networking.k8s.io/shared condition met
$ kubectl get gatewayclass
NAME   CONTROLLER                                      ACCEPTED   AGE
eg     gateway.envoyproxy.io/gatewayclass-controller   True       <any>
$ kubectl -n gw-infra get gateway shared
NAME     CLASS   ADDRESS<any> PROGRAMMED   AGE
shared   eg      172.18.203.<any> True         <any>
$ kubectl -n envoy-gateway-system get service -l gateway.envoyproxy.io/owning-gateway-name=shared
NAME<any> TYPE           CLUSTER-IP<any> EXTERNAL-IP<any> PORT(S)<any> AGE
envoy-gw-infra-shared-<any> LoadBalancer   10.96.<any> 172.18.203.<any> 80:<any>/TCP <any>
```

The Gateway is `PROGRAMMED` and has an address: Envoy Gateway created an Envoy Deployment and a LoadBalancer Service in its own namespace, and MetalLB assigned the next free IP of our pool. `Accepted` (the controller took the Gateway) and `Programmed` (the data plane is configured) are the two status conditions to check on every Gateway.

To keep the commands short, we store the Gateway's address in a small script and source it:

```sh
# file: gateway/env.sh
GW=$(kubectl -n gw-infra get gateway shared -o jsonpath='{.status.addresses[0].value}')
```

### A first HTTPRoute, in another namespace

Routes live with the applications. This one is in the `ing` namespace (with the `blue`, `green` and `echo` apps from section 11) and attaches to the Gateway in `gw-infra`, which is allowed because the listener says `from: All`:

```yaml
# file: gateway/route-basic.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
  hostnames: ["shop.example.test"]
  rules:
  - matches:
    - path: {type: PathPrefix, value: /green}
    backendRefs:
    - name: green
      port: 80
  - backendRefs:                   # no matches = PathPrefix /
    - name: blue
      port: 80
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/route-basic.yaml
httproute.gateway.networking.k8s.io/shop created
$ kubectl -n ing wait httproute/shop --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True --timeout=60s
httproute.gateway.networking.k8s.io/shop condition met
$ kubectl -n ing get httproute shop
NAME   HOSTNAMES               AGE
shop   ["shop.example.test"]   <any>
$ kubectl -n ing get httproute shop -o jsonpath='{range .status.parents[0].conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
Accepted=True (Accepted)
ResolvedRefs=True (ResolvedRefs)
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' http://$GW/green/x
green
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' http://$GW/
blue
$ . gateway/env.sh; curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: unknown.example.test' http://$GW/
404
```

Always read the **route status**: `Accepted` says whether a parent Gateway took the route (a wrong `parentRefs`, a listener that does not allow the namespace or a host name that matches no listener make it `False`), and `ResolvedRefs` says whether every backend exists and may be referenced. A host name that no route claims gets a `404` from Envoy.

### Matching: paths, headers, query parameters, methods

Within one route, rules are matched by precedence, not by order: an `Exact` path beats a `PathPrefix`, longer prefixes beat shorter ones, then the rule with more header matches, then more query parameter matches. Inside one `matches` entry all conditions must hold (AND); several `matches` entries are alternatives (OR).

```yaml
# file: gateway/route-match.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
  hostnames: ["shop.example.test"]
  rules:
  - matches:
    - headers:                     # header match: x-version: green
      - name: x-version
        value: green
    - queryParams:                 # OR query parameter ?version=green
      - name: version
        value: green
    backendRefs:
    - name: green
      port: 80
  - matches:
    - method: POST                 # method AND path
      path: {type: Exact, value: /orders}
    backendRefs:
    - name: echo
      port: 80
  - matches:
    - path: {type: RegularExpression, value: "/items/[0-9]+"}   # implementation-specific regex flavor
    backendRefs:
    - name: echo
      port: 80
  - backendRefs:
    - name: blue
      port: 80
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/route-match.yaml
httproute.gateway.networking.k8s.io/shop configured
$ . gateway/env.sh; until [ "$(curl -s -H 'Host: shop.example.test' -H 'x-version: green' http://$GW/)" = green ]; do sleep 1; done
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' -H 'x-version: green' http://$GW/
green
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' "http://$GW/?version=green"
green
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' -X POST http://$GW/orders | head -n 1
Hostname: echo-<any>
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' http://$GW/orders
blue
$ . gateway/env.sh; curl -s -H 'Host: shop.example.test' http://$GW/items/42 | grep '^GET'
GET /items/42 HTTP/1.1
```

The `until` loop waits for Envoy to receive the new configuration (it is pushed over xDS within a second or two, but not instantly). `GET /orders` did not match the `POST` rule and fell through to `blue`.

### Traffic splitting

`backendRefs` with **weights** split requests (not connections, unlike a Service) between backends. This is the building block of canary and blue/green releases ([guide 07](07-packaging-and-delivery.md) automates it with Argo Rollouts and Flagger):

```yaml
# file: gateway/route-split.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: split
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
  hostnames: ["split.example.test"]
  rules:
  - backendRefs:
    - name: blue
      port: 80
      weight: 80
    - name: green
      port: 80
      weight: 20
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/route-split.yaml
httproute.gateway.networking.k8s.io/split created
$ . gateway/env.sh; until curl -sf -o /dev/null -H 'Host: split.example.test' http://$GW/; do sleep 1; done
$ . gateway/env.sh; for i in $(seq 200); do curl -s -H 'Host: split.example.test' http://$GW/; done | sort | uniq -c
<any> blue
<any> green
```

About 80/20, as asked; the exact counts change on every run. Weight `0` drains a backend completely, which is how you finish a canary.

### Filters: modify requests and responses

Filters run on matching requests. The standard ones: `RequestHeaderModifier`, `ResponseHeaderModifier`, `RequestRedirect`, `URLRewrite`, `RequestMirror` and (extended) `CORS`; implementations add their own through `ExtensionRef`.

```yaml
# file: gateway/route-filters.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: filters
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
  hostnames: ["filters.example.test"]
  rules:
  - matches:
    - path: {type: PathPrefix, value: /api/v1}
    filters:
    - type: URLRewrite             # /api/v1/orders -> /orders
      urlRewrite:
        path: {type: ReplacePrefixMatch, replacePrefixMatch: /}
    - type: RequestHeaderModifier
      requestHeaderModifier:
        set: [{name: x-api-version, value: "1"}]
        remove: [x-debug]
    - type: ResponseHeaderModifier
      responseHeaderModifier:
        add: [{name: x-served-by, value: envoy-gateway}]
    backendRefs:
    - name: echo
      port: 80
  - matches:
    - path: {type: PathPrefix, value: /old}
    filters:
    - type: RequestRedirect
      requestRedirect:
        path: {type: ReplacePrefixMatch, replacePrefixMatch: /new}
        statusCode: 301
  - matches:
    - path: {type: PathPrefix, value: /}
    timeouts:
      request: 2s                  # whole request, including retries
    backendRefs:
    - name: echo
      port: 80
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/route-filters.yaml
httproute.gateway.networking.k8s.io/filters created
$ . gateway/env.sh; until curl -sf -o /dev/null -H 'Host: filters.example.test' http://$GW/; do sleep 1; done
$ . gateway/env.sh; curl -s -H 'Host: filters.example.test' -H 'x-debug: 1' http://$GW/api/v1/orders | grep -E '^(GET|X-Api-Version|X-Debug)'
GET /orders HTTP/1.1
X-Api-Version: 1
$ . gateway/env.sh; curl -s -D - -o /dev/null -H 'Host: filters.example.test' http://$GW/api/v1/orders | grep -i '^x-served-by'
x-served-by: envoy-gateway
$ . gateway/env.sh; curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' -H 'Host: filters.example.test' http://$GW/old/page
301 http://filters.example.test/new/page
$ . gateway/env.sh; curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: filters.example.test' "http://$GW/?wait=5s"
504
```

The backend saw `/orders`, the added header and not the removed one; the client saw the response header; `/old/page` was redirected; and a request that `whoami` delays by 5 seconds (`?wait=5s`) was cut off after 2 seconds with `504 Gateway Timeout`. Retries (`retry` with `codes`, `attempts` and `backoff`) became standard in Gateway API 1.7; Envoy Gateway 1.10 ships the 1.6.1 CRDs, where they are still experimental, so we do not use them here.

## 13. Gateway API: TLS, cross-namespace references and gRPC

### HTTPS listeners and HTTP-to-HTTPS redirects

TLS is configured on the **Gateway** (the platform team owns certificates), not on routes. We add an HTTPS listener for `*.example.test` with the self-signed certificate from section 11, stored as a Secret next to the Gateway. We also add a TLS **passthrough** listener for later.

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl -n gw-infra create secret tls example-tls --cert=tls.crt --key=tls.key
secret/example-tls created
```

```yaml
# file: gateway/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: v1
kind: Namespace
metadata:
  name: gw-infra
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shared
  namespace: gw-infra
spec:
  gatewayClassName: eg
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: All
  - name: https
    protocol: HTTPS
    port: 443
    hostname: "*.example.test"
    tls:
      mode: Terminate              # the Gateway decrypts
      certificateRefs:
      - name: example-tls          # a kubernetes.io/tls Secret in the Gateway's namespace
    allowedRoutes:
      namespaces:
        from: Selector             # only namespaces with this label
        selector:
          matchLabels:
            gateway-access: "true"
  - name: tls-passthrough
    protocol: TLS
    port: 8443
    hostname: pass.example.test
    tls:
      mode: Passthrough            # the Gateway routes on SNI and forwards encrypted bytes
    allowedRoutes:
      namespaces:
        from: All
      kinds:
      - kind: TLSRoute
```

```yaml
# file: gateway/route-secure.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: secure
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
    sectionName: https             # attach to one listener only
  hostnames: ["secure.example.test"]
  rules:
  - backendRefs:
    - name: green
      port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: secure-redirect
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
    sectionName: http
  hostnames: ["secure.example.test"]
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/gateway.yaml
gatewayclass.gateway.networking.k8s.io/eg unchanged
namespace/gw-infra unchanged
gateway.gateway.networking.k8s.io/shared configured
$ kubectl apply -f gateway/route-secure.yaml
httproute.gateway.networking.k8s.io/secure created
httproute.gateway.networking.k8s.io/secure-redirect created
$ kubectl -n ing wait httproute/secure --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].reason}'=NotAllowedByListeners --timeout=60s
httproute.gateway.networking.k8s.io/secure condition met
$ kubectl label namespace ing gateway-access=true
namespace/ing labeled
$ kubectl -n ing wait httproute/secure --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True --timeout=60s
httproute.gateway.networking.k8s.io/secure condition met
$ . gateway/env.sh; until curl -sf -o /dev/null --cacert tls.crt --resolve secure.example.test:443:$GW https://secure.example.test/; do sleep 1; done
$ . gateway/env.sh; curl -s --cacert tls.crt --resolve secure.example.test:443:$GW https://secure.example.test/
green
$ . gateway/env.sh; curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve secure.example.test:80:$GW http://secure.example.test/path
301 https://secure.example.test/path
```

The HTTPS listener first refused the route (`Accepted` is `False` with reason `NotAllowedByListeners`): it only accepts routes from namespaces labeled `gateway-access=true`. That is how a platform team controls who may publish on a shared, certificate-bearing listener. After labeling the namespace, the route was accepted. With cert-manager installed, an annotation on the Gateway (`cert-manager.io/cluster-issuer`) makes it issue the listener certificates automatically.

### TLS passthrough with TLSRoute

With `mode: Passthrough` the Gateway does not decrypt; it reads only the SNI host name from the TLS ClientHello and forwards the encrypted stream. The backend holds the certificate. Use it when the application must terminate TLS itself (mutual TLS with client certificates, compliance rules). `TLSRoute` is `v1` (standard channel) since Gateway API 1.5.

```yaml
# file: gateway/passthrough.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tls-app
  namespace: ing
spec:
  selector:
    matchLabels: {app: tls-app}
  template:
    metadata:
      labels: {app: tls-app}
    spec:
      containers:
      - name: whoami
        image: traefik/whoami:v1.12.0
        args: ["--port", "8443", "--cert", "/certs/tls.crt", "--key", "/certs/tls.key", "--name", "tls-app"]
        ports: [{containerPort: 8443}]
        volumeMounts:
        - {name: certs, mountPath: /certs, readOnly: true}
      volumes:
      - name: certs
        secret: {secretName: shop-tls}  # the certificate from section 11
---
apiVersion: v1
kind: Service
metadata:
  name: tls-app
  namespace: ing
spec:
  selector: {app: tls-app}
  ports: [{port: 8443}]
---
apiVersion: gateway.networking.k8s.io/v1
kind: TLSRoute
metadata:
  name: tls-app
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
    sectionName: tls-passthrough
  hostnames: ["pass.example.test"]
  rules:
  - backendRefs:
    - name: tls-app
      port: 8443
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/passthrough.yaml
deployment.apps/tls-app created
service/tls-app created
tlsroute.gateway.networking.k8s.io/tls-app created
$ kubectl -n ing rollout status deployment/tls-app --timeout=120s
...
deployment "tls-app" successfully rolled out
$ . gateway/env.sh; until curl -sf -o /dev/null --cacert tls.crt --resolve pass.example.test:8443:$GW https://pass.example.test:8443/; do sleep 1; done
$ . gateway/env.sh; curl -s --cacert tls.crt --resolve pass.example.test:8443:$GW https://pass.example.test:8443/ | grep -E '^(Name|GET)'
Name: tls-app
GET / HTTP/1.1
```

The answer came from the Pod itself over TLS (`whoami` was started with the certificate); Envoy only saw the SNI.

### Cross-namespace backends and ReferenceGrant

A route may *attach* to a Gateway in another namespace if the listener allows it. Pointing a route at a **backend** in another namespace is a different matter: the target namespace must agree, with a `ReferenceGrant`. Otherwise any team could route traffic to any Service in the cluster.

```yaml
# file: gateway/route-catalog.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: catalog
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
    sectionName: http
  hostnames: ["catalog.example.test"]
  rules:
  - backendRefs:
    - name: catalog
      namespace: shop                # a Service in another namespace
      port: 80
```

```yaml
# file: gateway/refgrant.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: ReferenceGrant
metadata:
  name: allow-ing-routes
  namespace: shop                    # lives in the namespace being referenced
spec:
  from:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    namespace: ing
  to:
  - group: ""                        # core API group
    kind: Service
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/route-catalog.yaml
httproute.gateway.networking.k8s.io/catalog created
$ kubectl -n ing wait httproute/catalog --for=jsonpath='{.status.parents[0].conditions[?(@.type=="ResolvedRefs")].reason}'=RefNotPermitted --timeout=60s
httproute.gateway.networking.k8s.io/catalog condition met
$ . gateway/env.sh; curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: catalog.example.test' http://$GW/
500
$ kubectl apply -f gateway/refgrant.yaml
referencegrant.gateway.networking.k8s.io/allow-ing-routes created
$ kubectl -n ing wait httproute/catalog --for=jsonpath='{.status.parents[0].conditions[?(@.type=="ResolvedRefs")].status}'=True --timeout=60s
httproute.gateway.networking.k8s.io/catalog condition met
$ . gateway/env.sh; until curl -sf -o /dev/null -H 'Host: catalog.example.test' http://$GW/; do sleep 1; done
$ . gateway/env.sh; curl -s -H 'Host: catalog.example.test' http://$GW/ | head -n 1
Hostname: catalog-<any>
```

Without the grant, the route is accepted but its backend is not resolved, and Envoy answers `500` for it. A Gateway's `certificateRefs` to a Secret in another namespace need a ReferenceGrant the same way.

### gRPC with GRPCRoute

gRPC runs over HTTP/2, so an HTTPRoute can carry it, but `GRPCRoute` matches on gRPC concepts: **service** and **method** instead of paths. The backend here is `yages`, a small gRPC echo server with server reflection, and the client is `grpcurl`, run as a container on the kind network.

```yaml
# file: gateway/grpc.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: yages
  namespace: ing
spec:
  selector:
    matchLabels: {app: yages}
  template:
    metadata:
      labels: {app: yages}
    spec:
      containers:
      - name: grpc-echo
        image: ghcr.io/projectcontour/yages:v0.1.0
        ports: [{name: grpc, containerPort: 9000}]
---
apiVersion: v1
kind: Service
metadata:
  name: yages
  namespace: ing
spec:
  selector: {app: yages}
  ports:
  - name: grpc
    port: 9000
    appProtocol: kubernetes.io/h2c   # HTTP/2 without TLS to the backend
---
apiVersion: gateway.networking.k8s.io/v1
kind: GRPCRoute
metadata:
  name: yages
  namespace: ing
spec:
  parentRefs:
  - name: shared
    namespace: gw-infra
    sectionName: http
  hostnames: ["grpc.example.test"]
  rules:
  - matches:
    - method:
        service: yages.Echo          # all methods of this service
    - method:
        service: grpc.reflection.v1alpha.ServerReflection
    backendRefs:
    - name: yages
      port: 9000
```

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl apply -f gateway/grpc.yaml
deployment.apps/yages created
service/yages created
grpcroute.gateway.networking.k8s.io/yages created
$ kubectl -n ing rollout status deployment/yages --timeout=120s
...
deployment "yages" successfully rolled out
$ kubectl -n ing wait grpcroute/yages --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True --timeout=60s
grpcroute.gateway.networking.k8s.io/yages condition met
$ docker pull -q fullstorydev/grpcurl:v1.9.3 > /dev/null
$ . gateway/env.sh; until docker run --rm --network kind fullstorydev/grpcurl:v1.9.3 -plaintext -authority grpc.example.test $GW:80 list > /dev/null 2>&1; do sleep 1; done
$ . gateway/env.sh; docker run --rm --network kind fullstorydev/grpcurl:v1.9.3 -plaintext -authority grpc.example.test $GW:80 list
grpc.health.v1.Health
grpc.reflection.v1alpha.ServerReflection
yages.Echo
$ . gateway/env.sh; docker run --rm --network kind fullstorydev/grpcurl:v1.9.3 -plaintext -authority grpc.example.test $GW:80 yages.Echo/Ping
{
  "text": "pong"
}
```

Because one HTTP/2 connection carries many gRPC calls, a plain Kubernetes Service would pin all calls of a client to one Pod ([section 4](#4-services-a-stable-address-for-a-set-of-pods)); a Gateway (or a mesh) balances **per call**.

### More of the Gateway API

- **`TCPRoute` and `UDPRoute`** forward raw L4 traffic from a listener port to backends (databases, DNS, game servers). They joined the standard channel in Gateway API 1.6 (TLSRoute and ListenerSet in 1.5).
- **`BackendTLSPolicy`** makes the Gateway use TLS to the backend and verify its certificate (re-encryption).
- **`ListenerSet`** lets application teams add listeners (their own host names and certificates) to a shared Gateway without editing it.
- **Implementation policies** attach to Gateways or routes with `targetRefs` for features outside the standard: in Envoy Gateway, `ClientTrafficPolicy` (timeouts, HTTP/3, client IP detection), `BackendTrafficPolicy` (retries, circuit breaking, rate limits, load-balancing algorithm), `SecurityPolicy` (JWT, OIDC, basic auth, CORS, external authorization).
- **GAMMA** (Gateway API for Mesh) uses the same HTTPRoute with a *Service* as `parentRef` to configure east-west traffic inside a service mesh ([section 16](#16-service-meshes-in-brief)).

## 14. NetworkPolicies

By default every Pod accepts traffic from everywhere and may send traffic anywhere. A **NetworkPolicy** (`networking.k8s.io/v1`) restricts that for the Pods it selects. The model in five sentences:

1. A policy **selects Pods** in its own namespace with `podSelector` (`{}` = all Pods of the namespace).
2. A Pod selected by *any* policy with `Ingress` in `policyTypes` becomes **isolated for ingress**: only traffic allowed by *some* policy gets in. The same holds for `Egress`. A Pod selected by no policy is not isolated.
3. Policies only **allow**; there are no deny rules and no order. The allowed set is the **union** of all policies that select the Pod.
4. A connection needs **both** ends to agree: egress allowed at the source Pod *and* ingress allowed at the destination Pod.
5. Replies to allowed connections are always allowed (the implementation is stateful).

And the most important fact: **NetworkPolicies are enforced by the CNI plugin**. With a plugin that does not implement them (Flannel alone, many older setups), the API server stores them and nothing happens, without any warning. Test your policies.

We use the `g03-calico` cluster, where Calico enforces them. (kindnet in kind 0.33 enforces them too, but most production clusters use Calico or Cilium, and their behavior is what you will meet.)

### The test bed

Namespace `prod` has a `frontend`, an `api` and a `db`. Each Pod has a `whoami` server (the `db` one on port 5432) and a `netshoot` container to act as a client: containers of a Pod share its network identity, so a request from the `netshoot` container *is* a request from that Pod. Namespace `dev` has an `intruder`.

```yaml
# file: np/testbed.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
---
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: Pod
metadata: {name: frontend, namespace: prod, labels: {app: frontend}}
spec:
  containers:
  - {name: web, image: "traefik/whoami:v1.12.0"}
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
---
apiVersion: v1
kind: Pod
metadata: {name: api, namespace: prod, labels: {app: api}}
spec:
  containers:
  - {name: web, image: "traefik/whoami:v1.12.0"}
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
---
apiVersion: v1
kind: Pod
metadata: {name: db, namespace: prod, labels: {app: db}}
spec:
  containers:
  - {name: web, image: "traefik/whoami:v1.12.0", args: ["--port", "5432"]}
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
---
apiVersion: v1
kind: Service
metadata: {name: api, namespace: prod}
spec:
  selector: {app: api}
  ports: [{port: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: db, namespace: prod}
spec:
  selector: {app: db}
  ports: [{port: 5432}]
---
apiVersion: v1
kind: Pod
metadata: {name: intruder, namespace: dev, labels: {app: intruder}}
spec:
  containers:
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
```

A small script prints the connectivity matrix. It uses Service names, so DNS is part of every test, exactly as for a real application:

```sh
# file: np/check.sh
#!/bin/sh
# usage: sh np/check.sh  -- tries every interesting connection and prints OK or BLOCKED
try() {  # try NAMESPACE POD URL
  if kubectl -n "$1" exec "$2" -c sh -- curl -s -o /dev/null -m 2 "$3" 2>/dev/null; then r=OK; else r=BLOCKED; fi
  printf '%-16s -> %-30s %s\n' "$1/$2" "$3" "$r"
}
try prod frontend http://api.prod
try prod frontend http://db.prod:5432
try prod api      http://db.prod:5432
try dev  intruder http://api.prod
try dev  intruder http://db.prod:5432
try prod frontend https://kubernetes.io
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/testbed.yaml
namespace/prod created
namespace/dev created
pod/frontend created
pod/api created
pod/db created
service/api created
service/db created
pod/intruder created
$ kubectl wait --for=condition=Ready pod --all -n prod --timeout=180s
pod/api condition met
pod/db condition met
pod/frontend condition met
$ kubectl wait --for=condition=Ready pod/intruder -n dev --timeout=180s
pod/intruder condition met
$ sh np/check.sh
prod/frontend    -> http://api.prod                OK
prod/frontend    -> http://db.prod:5432            OK
prod/api         -> http://db.prod:5432            OK
dev/intruder     -> http://api.prod                OK
dev/intruder     -> http://db.prod:5432            OK
prod/frontend    -> https://kubernetes.io          OK
```

Everything is open, including the path from `dev` into the database and from the frontend to the internet.

### Default deny

The first policy of every protected namespace: select all Pods, allow nothing.

```yaml
# file: np/default-deny-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: prod
spec:
  podSelector: {}                  # every Pod in prod
  policyTypes: [Ingress]           # no ingress rules listed = nothing allowed in
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/default-deny-ingress.yaml
networkpolicy.networking.k8s.io/default-deny-ingress created
$ sh np/check.sh
prod/frontend    -> http://api.prod                BLOCKED
prod/frontend    -> http://db.prod:5432            BLOCKED
prod/api         -> http://db.prod:5432            BLOCKED
dev/intruder     -> http://api.prod                BLOCKED
dev/intruder     -> http://db.prod:5432            BLOCKED
prod/frontend    -> https://kubernetes.io          OK
```

All traffic *into* `prod` is blocked; egress is still open (the frontend still reaches the internet).

### Allowing specific traffic

```yaml
# file: np/allow-app.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-frontend
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}        # protects the api Pods
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: frontend}   # from frontend Pods of the SAME namespace
    ports:
    - port: 80                     # the Pod's port, not the Service's
      protocol: TCP
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-from-api
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: db}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: api}
    ports:
    - port: 5432
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/allow-app.yaml
networkpolicy.networking.k8s.io/api-from-frontend created
networkpolicy.networking.k8s.io/db-from-api created
$ sh np/check.sh
prod/frontend    -> http://api.prod                OK
prod/frontend    -> http://db.prod:5432            BLOCKED
prod/api         -> http://db.prod:5432            OK
dev/intruder     -> http://api.prod                BLOCKED
dev/intruder     -> http://db.prod:5432            BLOCKED
prod/frontend    -> https://kubernetes.io          OK
$ kubectl -n prod get networkpolicy
NAME                   POD-SELECTOR   AGE
api-from-frontend      app=api        <any>
db-from-api            app=db         <any>
default-deny-ingress   <none>         <any>
```

The frontend may call the API, the API may call the database, and nothing else gets in. Note that policies see traffic **after** the Service DNAT: they match Pod IPs and **target ports**. If a Service maps port 80 to container port 8080, the policy must allow 8080. Named ports (`port: http`) work too and follow the container.

### Selecting other namespaces, and the AND/OR trap

`namespaceSelector` selects namespaces by **label**. Every namespace has the automatic label `kubernetes.io/metadata.name: NAME`, so you can select one namespace by name. Combining `namespaceSelector` and `podSelector` has a subtle syntax trap:

```yaml
# AND: one list item with both selectors = Pods labeled role=monitor IN namespaces labeled team=ops
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {team: ops}}
      podSelector: {matchLabels: {role: monitor}}

# OR: two list items = ANY Pod in team=ops namespaces, OR role=monitor Pods in this namespace
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {team: ops}}
    - podSelector: {matchLabels: {role: monitor}}
```

The only difference is one `-`. Let's prove it: namespace `ops` gets a monitoring Pod and an unrelated Pod, and we try both versions.

```yaml
# file: np/ops.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ops
  labels: {team: ops}
---
apiVersion: v1
kind: Pod
metadata: {name: prometheus, namespace: ops, labels: {role: monitor}}
spec:
  containers:
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
---
apiVersion: v1
kind: Pod
metadata: {name: random, namespace: ops}
spec:
  containers:
  - {name: sh, image: "nicolaka/netshoot:v0.17", command: ["sleep", "infinity"]}
```

```yaml
# file: np/monitor-or.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-monitoring
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {team: ops}}     # WRONG: two separate items
    - podSelector: {matchLabels: {role: monitor}}
```

```yaml
# file: np/monitor-and.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-monitoring
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {team: ops}}     # RIGHT: one item, both conditions
      podSelector: {matchLabels: {role: monitor}}
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/ops.yaml
namespace/ops created
pod/prometheus created
pod/random created
$ kubectl wait --for=condition=Ready pod --all -n ops --timeout=180s
pod/prometheus condition met
pod/random condition met
$ kubectl apply -f np/monitor-or.yaml
networkpolicy.networking.k8s.io/api-from-monitoring created
$ for p in prometheus random; do kubectl -n ops exec $p -- curl -s -o /dev/null -m 2 http://api.prod && echo "$p: OK" || echo "$p: BLOCKED"; done
prometheus: OK
random: OK
$ kubectl apply -f np/monitor-and.yaml
networkpolicy.networking.k8s.io/api-from-monitoring configured
$ for p in prometheus random; do kubectl -n ops exec $p -- curl -s -o /dev/null -m 2 http://api.prod && echo "$p: OK" || echo "$p: BLOCKED"; done
prometheus: OK
command terminated with exit code 28
random: BLOCKED
```

With the OR version, the unrelated `random` Pod got in. `kubectl describe networkpolicy` spells the rule out in words, which helps catch this before it bites:

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl -n prod describe networkpolicy api-from-monitoring
Name:         api-from-monitoring
Namespace:    prod
Created on:   <any>
Labels:       <none>
Annotations:  <none>
Spec:
  PodSelector:     app=api
  Allowing ingress traffic:
    To Port: <any> (traffic allowed to all ports)
    From:
      NamespaceSelector: team=ops
      PodSelector: role=monitor
  Not affecting egress traffic
  Policy Types: Ingress
```

### Egress, and the DNS gotcha

Now lock down egress too. A namespace-wide default deny for egress, then allow the frontend to call the API:

```yaml
# file: np/egress-v1.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-egress
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: frontend}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector:
        matchLabels: {app: api}
    ports:
    - port: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector:
        matchLabels: {app: db}
    ports:
    - port: 5432
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/egress-v1.yaml
networkpolicy.networking.k8s.io/default-deny-egress created
networkpolicy.networking.k8s.io/frontend-egress created
networkpolicy.networking.k8s.io/api-egress created
$ sh np/check.sh
prod/frontend    -> http://api.prod                BLOCKED
prod/frontend    -> http://db.prod:5432            BLOCKED
prod/api         -> http://db.prod:5432            BLOCKED
dev/intruder     -> http://api.prod                BLOCKED
dev/intruder     -> http://db.prod:5432            BLOCKED
prod/frontend    -> https://kubernetes.io          BLOCKED
$ kubectl -n prod exec frontend -c sh -- nslookup -timeout=2 -retry=1 api.prod ; echo "exit code $?"
;; communications error to 10.96.0.10#53: timed out
;; no servers could be reached

command terminated with exit code 1
exit code 1
$ kubectl -n prod exec frontend -c sh -- curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://$(kubectl -n prod get pod api -o jsonpath='{.status.podIP}')/
200
```

Everything broke, including the paths we explicitly allowed. The reason is **DNS**: `api.prod` must be resolved by CoreDNS in `kube-system` over UDP and TCP port 53, and egress to CoreDNS is now denied. `nslookup` times out because its queries never reach CoreDNS, and calling the Pod IP directly works. (Applications usually report this as a timeout or as "could not resolve host", rarely as "DNS blocked".) Every egress lockdown needs a DNS rule:

```yaml
# file: np/allow-dns.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: prod
spec:
  podSelector: {}                  # all Pods in prod may resolve names
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP                # large answers and retries use TCP
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/allow-dns.yaml
networkpolicy.networking.k8s.io/allow-dns created
$ sh np/check.sh
prod/frontend    -> http://api.prod                OK
prod/frontend    -> http://db.prod:5432            BLOCKED
prod/api         -> http://db.prod:5432            OK
dev/intruder     -> http://api.prod                BLOCKED
dev/intruder     -> http://db.prod:5432            BLOCKED
prod/frontend    -> https://kubernetes.io          BLOCKED
```

Back to the intended matrix, and now the frontend can no longer reach the internet either. If you use NodeLocal DNSCache, the DNS rule must allow its node-local address instead (it is not a Pod selected by `k8s-app: kube-dns`), typically with an `ipBlock`.

### `ipBlock`: traffic to and from outside the cluster

`ipBlock` selects CIDRs, with optional `except`. Use it for traffic that does not come from Pods: external APIs, a database outside the cluster, corporate networks. Do not use it for Pod IPs (they change; use selectors). Allow the frontend HTTPS to the internet but not to private ranges:

```yaml
# file: np/frontend-internet.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-internet
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: frontend}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16]
    ports:
    - port: 443
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f np/frontend-internet.yaml
networkpolicy.networking.k8s.io/frontend-internet created
$ sh np/check.sh
prod/frontend    -> http://api.prod                OK
prod/frontend    -> http://db.prod:5432            BLOCKED
prod/api         -> http://db.prod:5432            OK
dev/intruder     -> http://api.prod                BLOCKED
dev/intruder     -> http://db.prod:5432            BLOCKED
prod/frontend    -> https://kubernetes.io          OK
```

Caveats: for *ingress* from outside, the source IP the policy sees may already be SNATed to a node IP (`externalTrafficPolicy: Cluster`, [section 6](#6-traffic-policies-and-source-ip)), so `ipBlock` rules for clients often need `Local`. And traffic from the node itself (kubelet probes) is allowed by most plugins regardless of policies, so probes keep working under default deny.

### Other selectors and features

- **`endPort`**: `port: 32000` plus `endPort: 32768` allows a port range.
- **Empty `from`/`to` item**: `- {}` in `ingress` allows from *everywhere*; `ingress: []` (or no rules) allows nothing. `podSelector: {}` *inside* a rule means "all Pods of this namespace", and `namespaceSelector: {}` means "all namespaces".
- **No L7, no logging, no explicit deny, no node or cluster scope** in the standard API. Plugins extend it: Calico's `NetworkPolicy`/`GlobalNetworkPolicy` (`projectcalico.org/v3`) have order, `Deny` and `Log` actions and host endpoints; Cilium's `CiliumNetworkPolicy` adds HTTP method/path rules and DNS-name based egress (`toFQDNs`).
- **Cluster-wide admin policies**: SIG Network's `AdminNetworkPolicy` and `BaselineAdminNetworkPolicy` (alpha CRDs in the `policy.networking.k8s.io` group, being consolidated into a single `ClusterNetworkPolicy`) let cluster administrators set rules that namespace owners cannot override. Support varies by plugin; check yours before relying on it.
- **Designing policies** for multi-tenant isolation and zero-trust is in [guide 06](06-security.md).

## 15. The orders system on the network

The running example of this series is the **orders** system: an `orders-api` web service, a PostgreSQL database and a `shipping` worker. Here we wire its networking on the `g03-calico` cluster: a Service per component, DNS names in configuration, and a default-deny policy set that allows exactly the flows the design needs. Real images and the full deployment come later ([guide 04](04-configuration-and-storage.md) adds configuration and storage, [guide 10](10-production-operations.md) deploys everything end to end); here `orders-api` is a stand-in: a `whoami` container that serves HTTP plus a `postgres` client container that plays the API's database connection.

| Flow | Allowed? |
|---|---|
| `shipping` → `orders-api` port 8080 | yes |
| `orders-api` → `postgres` port 5432 | yes |
| everything in `orders` → CoreDNS port 53 | yes |
| `shipping` → `postgres` | **no** (the worker has no business with the database) |
| anything else into `orders` | no |

```yaml
# file: orders/orders.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: orders
spec:
  selector:
    matchLabels: {app: postgres}
  template:
    metadata:
      labels: {app: postgres}
    spec:
      containers:
      - name: postgres
        image: postgres:18.7-alpine
        env:
        - {name: POSTGRES_USER, value: orders}
        - {name: POSTGRES_PASSWORD, value: orders-dev-only}    # guide 04 moves this into a Secret
        - {name: POSTGRES_DB, value: orders}
        ports: [{name: postgres, containerPort: 5432}]
        readinessProbe:
          exec: {command: ["pg_isready", "-U", "orders"]}
          periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: orders
spec:
  selector: {app: postgres}
  ports: [{name: postgres, port: 5432, targetPort: postgres}]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: orders
spec:
  replicas: 2
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      containers:
      - name: api                                   # stand-in for the HTTP API
        image: traefik/whoami:v1.12.0
        args: ["--port", "8080", "--name", "orders-api"]
        ports: [{name: http, containerPort: 8080}]
        env:
        - {name: DATABASE_HOST, value: postgres.orders.svc.cluster.local}
      - name: db-client                             # stand-in for the API's database connection
        image: postgres:18.7-alpine
        command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
  namespace: orders
spec:
  selector: {app: orders-api}
  ports: [{name: http, port: 80, targetPort: http}]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
  namespace: orders
spec:
  selector:
    matchLabels: {app: shipping}
  template:
    metadata:
      labels: {app: shipping}
    spec:
      containers:
      - name: worker                                # stand-in for the shipping worker
        image: nicolaka/netshoot:v0.17
        command: ["sleep", "infinity"]
        env:
        - {name: ORDERS_API_URL, value: http://orders-api.orders.svc.cluster.local}
```

```yaml
# file: orders/policies.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: orders
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]   # both directions closed
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: orders
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector:
        matchLabels: {kubernetes.io/metadata.name: kube-system}
      podSelector:
        matchLabels: {k8s-app: kube-dns}
    ports:
    - {port: 53, protocol: UDP}
    - {port: 53, protocol: TCP}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: shipping-to-api
  namespace: orders
spec:
  podSelector:
    matchLabels: {app: shipping}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector: {matchLabels: {app: orders-api}}
    ports: [{port: http}]          # named port: follows the container
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-ingress
  namespace: orders
spec:
  podSelector:
    matchLabels: {app: orders-api}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {app: shipping}}
    ports: [{port: http}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-db
  namespace: orders
spec:
  podSelector:
    matchLabels: {app: orders-api}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector: {matchLabels: {app: postgres}}
    ports: [{port: 5432}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-ingress
  namespace: orders
spec:
  podSelector:
    matchLabels: {app: postgres}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {app: orders-api}}
    ports: [{port: postgres}]
```

```console
$ kubectl config use-context kind-g03-calico
Switched to context "kind-g03-calico".
$ kubectl apply -f orders/orders.yaml -f orders/policies.yaml
namespace/orders created
deployment.apps/postgres created
service/postgres created
deployment.apps/orders-api created
service/orders-api created
deployment.apps/shipping created
networkpolicy.networking.k8s.io/default-deny created
networkpolicy.networking.k8s.io/allow-dns created
networkpolicy.networking.k8s.io/shipping-to-api created
networkpolicy.networking.k8s.io/api-ingress created
networkpolicy.networking.k8s.io/api-to-db created
networkpolicy.networking.k8s.io/db-ingress created
$ kubectl -n orders wait --for=condition=Available deployment --all --timeout=300s
deployment.apps/orders-api condition met
deployment.apps/postgres condition met
deployment.apps/shipping condition met
$ kubectl -n orders exec deploy/shipping -- sh -c 'curl -s --retry 5 --retry-connrefused --retry-delay 1 $ORDERS_API_URL/ | grep Name'
Name: orders-api
$ kubectl -n orders exec deploy/orders-api -c db-client -- sh -c 'for i in $(seq 30); do pg_isready -q -h postgres.orders.svc.cluster.local && break; sleep 1; done; pg_isready -h postgres.orders.svc.cluster.local -p 5432'
postgres.orders.svc.cluster.local:5432 - accepting connections
$ kubectl -n orders exec deploy/shipping -- nc -z -w 2 postgres.orders.svc.cluster.local 5432 ; echo "exit code $?"
command terminated with exit code 1
exit code 1
$ kubectl -n orders exec deploy/shipping -- curl -s -m 3 https://kubernetes.io ; echo "exit code $?"
command terminated with exit code 28
exit code 28
```

(The loop retries for up to 30 seconds, because the policies, the new Services and the database start at the same moment and need a few seconds to settle.) The worker reaches the API by its DNS name, the API reaches the database, and the worker is kept away from the database and from the internet. Configuration like this belongs in a ConfigMap, the password in a Secret: that is [guide 04](04-configuration-and-storage.md).

## 16. Service meshes in brief

A **service mesh** moves networking concerns out of application code into the platform: mutual TLS between all workloads (encryption plus workload identity), per-request load balancing, retries, timeouts and circuit breaking, traffic splitting between versions, authorization policies by identity, and uniform metrics and traces for every call. It does this with proxies on the data path, configured by a control plane.

| | **Istio** (1.32, December 2026) | **Linkerd** (2.x) |
|---|---|---|
| Data plane | **ambient mode**: a per-node `ztunnel` (Rust) for L4 mTLS, plus optional per-namespace **waypoint** Envoy proxies for L7; or classic sidecars (Envoy in every Pod) | a tiny Rust sidecar proxy (`linkerd2-proxy`) in every Pod |
| Configuration | Gateway API (HTTPRoute, GAMMA) and Istio CRDs (`AuthorizationPolicy`, `PeerAuthentication`, `DestinationRule`...) | Gateway API HTTPRoute and Linkerd CRDs (`Server`, `AuthorizationPolicy`) |
| Strengths | broadest feature set, ingress/egress gateways, multi-cluster, ambient mode removes sidecar cost | simplicity, low overhead, fast to adopt |
| Packaging | open source (CNCF graduated) | open source (CNCF graduated); stable release artifacts come from Buoyant |

Others: **Cilium Service Mesh** (eBPF plus per-node Envoy, no sidecars), Kuma/Kong Mesh, Consul. Since Kubernetes 1.33, **native sidecar containers** (init containers with `restartPolicy: Always`, see [guide 02](02-workloads.md)) fixed the old start-up and Job-completion problems of sidecar meshes.

Do you need one? Consider the cost first: more moving parts, more resources, a new failure domain, and debugging through proxies. Good reasons: a compliance requirement for encryption in transit inside the cluster, identity-based authorization between many services, and consistent L7 telemetry across many teams. If you only need north-south HTTP routing, a Gateway is enough; if you only need encryption, CNI-level WireGuard (Calico, Cilium) may be enough.

Meshes were **not run** for this guide; installing one into kind is straightforward (`istioctl install --set profile=ambient`, `linkerd install`) and their own getting-started guides cover it.

## 17. IPv4/IPv6 dual-stack

Kubernetes supports **dual-stack** networking (stable since 1.23): Pods and Services get an IPv4 *and* an IPv6 address. It needs both address families configured on the API server (two Service CIDRs), the controller manager (two Pod CIDRs) and the CNI. kind does all of that with one setting:

```yaml
# file: kind-g03-dual.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g03-dual
networking:
  ipFamily: dual                   # ipv4 (default), ipv6 or dual
nodes:
- role: control-plane
```

```console
$ kind create cluster --config kind-g03-dual.yaml > /dev/null 2>&1
$ kubectl config use-context kind-g03-dual
Switched to context "kind-g03-dual".
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g03-dual-control-plane condition met
$ kubectl get node g03-dual-control-plane -o jsonpath='{.spec.podCIDRs}{"\n"}'
["10.244.0.0/24","fd00:10:244::/64"]
$ kubectl get servicecidr kubernetes -o jsonpath='{.spec.cidrs}{"\n"}'
["10.96.0.0/16","fd00:10:96::/112"]
```

A Service chooses its families with `ipFamilyPolicy` and `ipFamilies`:

| `ipFamilyPolicy` | Result |
|---|---|
| `SingleStack` (default) | one ClusterIP, of the first family in `ipFamilies` (or the cluster's primary family) |
| `PreferDualStack` | two ClusterIPs if the cluster is dual-stack, otherwise one |
| `RequireDualStack` | two ClusterIPs, or the Service is rejected |

```yaml
# file: dual/web.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels: {app: web}
spec:
  containers:
  - name: whoami
    image: traefik/whoami:v1.12.0
    readinessProbe:
      httpGet: {path: /health, port: 80}
      periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ipFamilyPolicy: RequireDualStack
  ipFamilies: [IPv6, IPv4]         # order decides the primary family (spec.clusterIP)
  ports:
  - port: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot:v0.17
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g03-dual
Switched to context "kind-g03-dual".
$ kubectl apply -f dual/web.yaml
pod/web created
service/web created
pod/client created
$ kubectl wait --for=condition=Ready pod/web pod/client --timeout=180s
pod/web condition met
pod/client condition met
$ kubectl get pod web -o jsonpath='{.status.podIPs}{"\n"}'
[{"ip":"10.244.0.<any>"},{"ip":"fd00:10:244::<any>"}]
$ kubectl get service web -o jsonpath='{.spec.ipFamilies} {.spec.clusterIPs}{"\n"}'
["IPv6","IPv4"] ["fd00:10:96::<any>","10.96.<any>"]
$ kubectl exec client -- dig +short web.default.svc.cluster.local A web.default.svc.cluster.local AAAA
10.96.<any>
fd00:10:96::<any>
$ kubectl exec client -- curl -s -6 http://web/ | grep RemoteAddr
RemoteAddr: [fd00:10:244::<any>]:<any>
$ kubectl exec client -- curl -s -4 http://web/ | grep RemoteAddr
RemoteAddr: 10.244.0.<any>
$ kubectl get endpointslices -l kubernetes.io/service-name=web -o custom-columns=NAME:.metadata.name,TYPE:.addressType --no-headers | sed 's/^web-[a-z0-9]*/web-<suffix>/' | sort -k2
web-<suffix>   IPv4
web-<suffix>   IPv6
```

The Pod has two IPs, the Service two ClusterIPs (IPv6 first, as requested), DNS has an `A` and an `AAAA` record, and each family has its own EndpointSlice. Things to know: `spec.clusterIP` always equals `clusterIPs[0]`; you can change `ipFamilyPolicy` of an existing Service but not remove its primary family; the client's choice of family follows its resolver (most prefer IPv6 when both exist), so both paths must work; and a NetworkPolicy `ipBlock` must list CIDRs of both families.

```console
$ kind delete cluster --name g03-dual
Deleting cluster "g03-dual" ...
Deleted nodes: [<any>]
```

## 18. Debugging connectivity

Work from the outside in and test **one layer at a time**. Most "network problems" turn out to be selectors, ports, readiness or DNS, not the network.

| Step | Question | Command |
|---|---|---|
| 1 | Is the Pod running and **Ready**? | `kubectl get pods -o wide`, `kubectl describe pod` |
| 2 | Does the app listen on the port I think, on `0.0.0.0` (not `127.0.0.1`)? | `kubectl exec POD -- ss -ltnp` or `netstat`; `kubectl port-forward pod/POD` |
| 3 | Does the Service have **endpoints**? | `kubectl get endpointslices -l kubernetes.io/service-name=SVC` (empty: wrong selector or no ready Pod) |
| 4 | Does `targetPort` match the container port? | `kubectl get svc SVC -o yaml`, compare with the Pod spec |
| 5 | Does the **name** resolve from the client? | `kubectl exec CLIENT -- nslookup SVC.NS` |
| 6 | Can the client reach the **Pod IP** directly? If yes but not the ClusterIP: kube-proxy | `curl PODIP:PORT`, then `curl CLUSTERIP:PORT` |
| 7 | Is a **NetworkPolicy** in the way? | `kubectl get networkpolicy -A`, `kubectl describe networkpolicy` (remember: both directions, plus DNS) |
| 8 | For Ingress/Gateway: is the route **accepted** and are refs **resolved**? | `kubectl describe ingress`, route `.status.parents[].conditions`, controller logs |
| 9 | Look at packets | `tcpdump` in the Pod's network namespace or on the node |

### A toolbox in any Pod: `kubectl debug`

Production images rarely contain `curl` or `dig`. An **ephemeral container** joins a running Pod's network namespace with whatever tools you want, without restarting it:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl debug -q server --image=nicolaka/netshoot:v0.17 --profile=netadmin -it --attach=false -c dbg -- sleep 600
$ kubectl wait --for=jsonpath='{.status.ephemeralContainerStatuses[0].state.running}' pod/server --timeout=120s
pod/server condition met
$ kubectl exec server -c dbg -- ss -ltn
State  Recv-Q Send-Q Local Address:Port Peer Address:Port
LISTEN 0      4096               *:80              *:*
$ kubectl exec server -c dbg -- dig +short web.default.svc.cluster.local
10.96.<any>
```

`ss -ltn` shows that `whoami` listens on `*:80`. The ephemeral container stays in the Pod spec until the Pod is deleted. More on `kubectl debug` (copies of Pods, node debugging) is in [guide 08](08-observability-and-troubleshooting.md).

### Watching packets with tcpdump

With `--profile=netadmin` the debug container has `NET_ADMIN` and `NET_RAW`, which `tcpdump` needs. Capture three requests from `client`:

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ kubectl exec server -c dbg -- timeout 60 tcpdump -i eth0 -nn -l -c 3 "src host $(kubectl get pod client -o jsonpath='{.status.podIP}') and tcp dst port 80 and tcp[tcpflags] & tcp-syn != 0" > tcpdump.txt 2> tcpdump.err &
$ until grep -qs 'listening on' tcpdump.err; do sleep 1; done
$ for i in 1 2 3; do kubectl exec client -- curl -s -o /dev/null http://$(kubectl get pod server -o jsonpath='{.status.podIP}')/; done
$ until [ "$(wc -l < tcpdump.txt)" -ge 3 ]; do sleep 1; done
$ cut -d ' ' -f 2-6 tcpdump.txt
IP 10.244.<any> > 10.244.<any>.80: Flags
IP 10.244.<any> > 10.244.<any>.80: Flags
IP 10.244.<any> > 10.244.<any>.80: Flags
```

Three SYN packets (connection openings), straight from the client Pod's IP to the server Pod's port 80. The filter left out the kubelet's readiness probes, which also hit port 80. On a node without debug tools in the Pod, the general technique is to find the Pod's process (`crictl inspect`) and enter its network namespace with `nsenter -t PID -n`, then run the host's `tcpdump` there.

### Common symptoms and their usual causes

| Symptom | Usual cause |
|---|---|
| `connection refused` to a Service, instantly | the Service has **no endpoints** (selector typo, no ready Pod) |
| timeout to a Service | NetworkPolicy, wrong `targetPort`, app listening on `127.0.0.1`, `internalTrafficPolicy: Local` without a local endpoint |
| `could not resolve host` / `NXDOMAIN` | wrong namespace in the name, CoreDNS down, egress policy without DNS rule |
| works by Pod IP, not by ClusterIP | kube-proxy not running or not synced; hairpin traffic issues |
| works from inside, not from outside | NodePort not open in a firewall, `externalTrafficPolicy: Local` on a node without endpoints, LoadBalancer `<pending>` |
| Ingress/Gateway `404` | host name or path not matched; route not accepted (check status); wrong IngressClass/GatewayClass |
| Ingress/Gateway `502`/`503` | backend Pods not ready, wrong Service port, backend speaks TLS or HTTP/2 when the proxy expects HTTP/1 |
| one Pod gets all the traffic | long-lived connections (gRPC, HTTP/2, keep-alive, WebSockets) through a ClusterIP Service |
| intermittent 5-second delays | DNS over UDP losing packets (conntrack races); `ndots:5` multiplying lookups |

## 19. Cleaning up

```console
$ kubectl config use-context kind-g03
Switched to context "kind-g03".
$ docker rm -f g03-legacy > /dev/null
$ kind delete cluster --name g03
Deleting cluster "g03" ...
Deleted nodes: [<any>]
$ kind delete cluster --name g03-calico
Deleting cluster "g03-calico" ...
Deleted nodes: [<any>]
```

## 20. Legacy you will still see

| Old | Status | Use instead |
|---|---|---|
| `extensions/v1beta1` and `networking.k8s.io/v1beta1` Ingress | removed in Kubernetes 1.22 | `networking.k8s.io/v1` (`pathType` required, `service.name`/`service.port`) |
| annotation `kubernetes.io/ingress.class: nginx` | deprecated | `spec.ingressClassName` |
| ingress-nginx controller | retired March 2026, repository archived | another Ingress controller, or the Gateway API |
| `v1 Endpoints` | deprecated since 1.33 (warning on use) | `discovery.k8s.io/v1` EndpointSlices |
| `discovery.k8s.io/v1beta1` EndpointSlice | removed in 1.25 | `discovery.k8s.io/v1` |
| `topologyKeys` on Services | removed (alpha only, 1.22) | `trafficDistribution` |
| annotation `service.kubernetes.io/topology-aware-hints` / `topology-mode: Auto` | superseded for most uses | `trafficDistribution: PreferSameZone` |
| `trafficDistribution: PreferClose` | kept as an alias | `PreferSameZone` (same meaning, clearer name) |
| `spec.loadBalancerIP` | deprecated (no dual-stack) | provider annotations, for example `metallb.io/loadBalancerIPs` |
| kube-proxy `ipvs` mode | deprecated in 1.35, removal planned for 1.40 | `nftables` mode |
| kube-proxy `userspace` mode | removed in 1.26 | `iptables` or `nftables` |
| Gateway API `v1alpha2`/`v1beta1` resources (`GRPCRoute`, `ReferenceGrant`, `TLSRoute` alpha versions) | superseded | `gateway.networking.k8s.io/v1` |
| MetalLB `ConfigMap` configuration | removed in MetalLB 0.13 | `IPAddressPool` and `L2Advertisement`/`BGPAdvertisement` CRDs |
| Docker-link Service environment variables | still injected | DNS names; `enableServiceLinks: false` |

## 21. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Service selector does not match Pod labels | `connection refused`; no EndpointSlice endpoints | compare `kubectl get svc -o yaml` selector with `kubectl get pods --show-labels` |
| `targetPort` is the Service port, not the container port | timeouts or refused connections; endpoints exist | set `targetPort` to the container port, preferably by **name** |
| App listens on `127.0.0.1` | works with `kubectl exec ... curl localhost`, fails via the Service | listen on `0.0.0.0` / `::` |
| Testing a Service with `ping` | "100% packet loss" although the Service works | test with the real protocol (`curl`, `nc -z`) |
| NetworkPolicies with a CNI that does not enforce them | policies exist, nothing is blocked | use Calico, Cilium or another enforcing plugin; test with a deny-all |
| Egress default-deny without a DNS rule | every name lookup times out | allow UDP and TCP 53 to `kube-dns` in `kube-system` |
| One `-` too many in `from:` | unintended namespaces or Pods can connect | one list item = AND; two items = OR; check with `kubectl describe networkpolicy` |
| Policy allows the Service port instead of the Pod port | allowed traffic is blocked | NetworkPolicies match the Pod's port after DNAT |
| `externalTrafficPolicy: Local` without load balancer health checks | some requests time out | let the LB use the health check node port, or use `Cluster` |
| Client IP is a node IP | access logs and IP allow-lists are wrong | `externalTrafficPolicy: Local`, PROXY protocol or `X-Forwarded-For` |
| gRPC/HTTP2 through a ClusterIP Service | one Pod overloaded, others idle | per-request balancing: Gateway/GRPCRoute, a mesh, or a headless Service with client-side balancing |
| `ndots:5` with many external calls | DNS load, slow lookups, NXDOMAIN storms | trailing dots in FQDNs, `dnsConfig` with lower `ndots`, NodeLocal DNSCache |
| Short names across namespaces | `could not resolve host` | use `svc.namespace` or the full `svc.namespace.svc.cluster.local` |
| Checking too fast after a change | an old route or rule still answers | `kubectl wait` on status conditions (Ingress address, route `Accepted`, Gateway `Programmed`); allow kube-proxy a moment |
| HTTPRoute in another namespace not accepted | route `Accepted=False` (`NotAllowedByListeners`) | listener `allowedRoutes.namespaces` (`All` or a label selector) |
| Backend in another namespace | `ResolvedRefs=False` (`RefNotPermitted`), 500 errors | a `ReferenceGrant` in the backend's namespace |
| Ingress annotations copied between controllers | silently ignored | annotations are controller-specific; port them or move to the Gateway API |
| `LoadBalancer` stays `<pending>` | no external IP | no cloud controller: install MetalLB or cloud-provider-kind on labs, check cloud permissions in clouds |
| Overlapping Pod/Service CIDRs with the company network | some destinations unreachable from Pods | plan CIDRs before creating the cluster |
| MTU mismatch with overlays | small requests work, large ones hang | set the CNI MTU to the underlay MTU minus encapsulation overhead |

## 22. Cheat sheet

```sh
# Services
kubectl expose deployment web --port 80 --target-port http         # ClusterIP Service from a Deployment
kubectl create service nodeport web --tcp=80:8080 --node-port=30080
kubectl get svc,endpointslices -l kubernetes.io/service-name=web
kubectl get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{range .items[*].endpoints[*]}{.addresses[0]} {.conditions}{"\n"}{end}'
kubectl port-forward service/web 8080:80

# Service fields
#   type: ClusterIP | NodePort | LoadBalancer | ExternalName      clusterIP: None   (headless)
#   sessionAffinity: ClientIP    externalTrafficPolicy: Local    internalTrafficPolicy: Local
#   trafficDistribution: PreferSameZone | PreferSameNode         publishNotReadyAddresses: true
#   ipFamilyPolicy: SingleStack | PreferDualStack | RequireDualStack

# DNS
#   svc.ns.svc.cluster.local   _port._proto.svc.ns.svc.cluster.local (SRV)   1-2-3-4.ns.pod.cluster.local
kubectl exec POD -- cat /etc/resolv.conf
kubectl exec POD -- nslookup web.shop
kubectl -n kube-system get configmap coredns -o jsonpath='{.data.Corefile}'
kubectl -n kube-system logs -l k8s-app=kube-dns

# kube-proxy (on a node)
iptables-save -t nat | grep 'default/web'
nft list table ip kube-proxy
conntrack -L -d CLUSTER_IP

# Ingress
kubectl get ingressclass; kubectl get ingress -A
kubectl create ingress shop --class=nginx --rule='shop.example.test/*=web:80'
kubectl create secret tls shop-tls --cert=tls.crt --key=tls.key

# Gateway API
kubectl get gatewayclass,gateway -A; kubectl get httproute,grpcroute,tlsroute -A
kubectl get httproute NAME -o jsonpath='{range .status.parents[*].conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
kubectl wait --for=condition=Programmed gateway/NAME

# NetworkPolicy
kubectl get networkpolicy -A; kubectl describe networkpolicy NAME
#   default deny: podSelector: {}  policyTypes: [Ingress, Egress]   + allow DNS to kube-dns on 53 UDP/TCP

# Debugging
kubectl debug -it POD --image=nicolaka/netshoot:v0.17 --profile=netadmin
kubectl run tmp --rm -it --image=nicolaka/netshoot:v0.17 -- bash
curl -s -m 3 http://svc.ns/ ; echo $?      # 6 = DNS, 7 = refused, 28 = timeout
```

## 23. Official references

- Services, load balancing and networking (concepts): https://kubernetes.io/docs/concepts/services-networking/
- The Kubernetes network model: https://kubernetes.io/docs/concepts/services-networking/#the-kubernetes-network-model
- Service: https://kubernetes.io/docs/concepts/services-networking/service/
- Virtual IPs and service proxies (kube-proxy modes): https://kubernetes.io/docs/reference/networking/virtual-ips/
- Scheduling the removal of the kube-proxy IPVS backend (blog, November 2026): https://kubernetes.io/blog/2026/11/16/ipvs-removal/
- EndpointSlices: https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/
- Service traffic policies and traffic distribution: https://kubernetes.io/docs/reference/networking/virtual-ips/#traffic-policies and https://kubernetes.io/docs/concepts/services-networking/service/#traffic-distribution
- DNS for Services and Pods: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
- Customizing DNS: https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/ ; debugging DNS: https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/
- CoreDNS plugins: https://coredns.io/plugins/
- Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/ ; Ingress controllers: https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/
- Ingress NGINX retirement: https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/ and the January 2026 statement: https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/
- Gateway API: https://gateway-api.sigs.k8s.io/ ; implementations: https://gateway-api.sigs.k8s.io/implementations/ ; releases: https://github.com/kubernetes-sigs/gateway-api/releases
- Envoy Gateway: https://gateway.envoyproxy.io/docs/ ; compatibility matrix: https://gateway.envoyproxy.io/news/releases/matrix/
- ingress2gateway: https://github.com/kubernetes-sigs/ingress2gateway
- Network Policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Network Policy API (AdminNetworkPolicy): https://network-policy-api.sigs.k8s.io/
- IPv4/IPv6 dual-stack: https://kubernetes.io/docs/concepts/services-networking/dual-stack/
- kind configuration (networking, port mappings): https://kind.sigs.k8s.io/docs/user/configuration/ ; LoadBalancer on kind: https://kind.sigs.k8s.io/docs/user/loadbalancer/
- cloud-provider-kind: https://github.com/kubernetes-sigs/cloud-provider-kind
- MetalLB: https://metallb.io/
- Calico: https://docs.tigera.io/calico/latest/ ; Cilium: https://docs.cilium.io/ ; Flannel: https://github.com/flannel-io/flannel
- Istio ambient mode: https://istio.io/latest/docs/ambient/ ; Linkerd: https://linkerd.io/2/overview/
- Debugging Services: https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/
