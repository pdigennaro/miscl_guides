# Kubernetes Reference

A reference series for Kubernetes: the concepts and architecture, workloads, networking, configuration and storage, scheduling and autoscaling, security, packaging and delivery (Helm, Kustomize, GitOps), observability and troubleshooting, extending the API with your own resources and operators, and running clusters in production.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Concepts and your first cluster](01-concepts-and-first-cluster.md) | start: what Kubernetes is and is not, the architecture (API server, etcd, scheduler, controllers, kubelet, kube-proxy, CNI/CSI/CRI), the declarative model and reconciliation, objects and YAML, `kubectl` in depth, namespaces, labels and selectors, local clusters (kind, minikube, k3d) |
| 02 | [Workloads](02-workloads.md) | run applications: Pods in depth (multi-container, init and sidecar containers, probes, lifecycle hooks, restart policies), Deployments and rollouts, ReplicaSets, StatefulSets, DaemonSets, Jobs and CronJobs, graceful shutdown |
| 03 | [Networking](03-networking.md) | connect things: the network model, Services (ClusterIP, NodePort, LoadBalancer, headless, ExternalName), DNS, EndpointSlices, Ingress, the Gateway API, NetworkPolicies, service meshes in brief |
| 04 | [Configuration and storage](04-configuration-and-storage.md) | give applications config and data: ConfigMaps, Secrets (and their limits), the downward API, volumes, PersistentVolumes and claims, StorageClasses and dynamic provisioning, snapshots, stateful data patterns, external secret managers |
| 05 | [Scheduling, resources and autoscaling](05-scheduling-resources-autoscaling.md) | control where and how big things run: requests and limits, QoS classes, LimitRanges and ResourceQuotas, node selectors, affinity, taints and tolerations, topology spread, priority and preemption, PodDisruptionBudgets, HPA, VPA, cluster autoscaling, KEDA |
| 06 | [Security](06-security.md) | lock a cluster down: authentication, RBAC, ServiceAccounts and tokens, Pod Security Standards and admission, security contexts, NetworkPolicies for isolation, admission policies (ValidatingAdmissionPolicy, Kyverno), image security, secrets encryption, audit logs |
| 07 | [Packaging and delivery](07-packaging-and-delivery.md) | ship applications: Kustomize, Helm (using and writing charts), comparing them, CI/CD pipelines, GitOps with Argo CD and Flux, progressive delivery (canary, blue/green) |
| 08 | [Observability and troubleshooting](08-observability-and-troubleshooting.md) | find out what is wrong: events, logs, `kubectl debug` and ephemeral containers, metrics-server, Prometheus and Grafana, OpenTelemetry, a troubleshooting playbook for every common failure (`CrashLoopBackOff`, `ImagePullBackOff`, `Pending`, OOMKilled, DNS, Services without endpoints) |
| 09 | [Extending Kubernetes](09-extending-kubernetes.md) | add your own APIs: CustomResourceDefinitions, validation with OpenAPI and CEL, the controller pattern, writing an operator (Rust `kube-rs`, with Kubebuilder and the Operator SDK compared), admission webhooks, the client libraries, finalizers and owner references |
| 10 | [Production operations](10-production-operations.md) | run clusters for real: installing with kubeadm, high availability, upgrades, etcd backup and restore, Velero, node maintenance, multi-tenancy, cost, managed clusters (EKS, AKS, GKE) compared; ends by deploying the orders service end to end |

Suggested paths:

- **New to Kubernetes**: 01 → 02 → 03 → 04, then 08.
- **Application developer**: 01 → 02 → 03 → 04 → 07 → 08.
- **Platform or operations engineer**: 01 → 05 → 06 → 08 → 10.
- **Building platforms and operators**: 01 → 06 → 09.

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: Kubernetes **1.37**, `kubectl` 1.37, Helm 4, Kustomize 5.8, kind 0.33. API versions in manifests are the current stable ones; removed or deprecated APIs appear only in *Legacy you will still see* sections.
- **Every example was run.** Every manifest and file with a `# file:` header was applied to a real local cluster (kind on Docker) and the `console` blocks show the real `kubectl` and `helm` output. Things that need a cloud provider (cloud load balancers, managed clusters, cloud IAM) are shown and explained, and labeled as not run.
- **Structure**: each guide has a table of contents, numbered sections, *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.
- **Running example**: the guides deploy a small **orders** system: an `orders-api` web service, a PostgreSQL database and a `shipping` worker, the same domain as the [Java](../java/README.md), [.NET](../dotnet/README.md) and [Rust](../rust/README.md) series.

## Quick start

```sh
kind create cluster --name demo            # a one-node cluster in Docker
kubectl create deployment web --image=nginx:1.29-alpine --replicas=2
kubectl expose deployment web --port=80
kubectl get pods,services
kubectl port-forward service/web 8080:80   # then open http://localhost:8080
kind delete cluster --name demo
```
