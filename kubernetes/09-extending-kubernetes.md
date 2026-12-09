# Extending Kubernetes

Kubernetes is built to be extended. Its API server accepts new resource types, its admission chain calls your code before objects are stored, and its controllers are ordinary programs that you can write yourself. Most of what people call "Kubernetes platforms" (cert-manager, Argo CD, Prometheus Operator, Crossplane, database operators) is built from the extension points in this guide.

This guide covers the map of extension points; **CustomResourceDefinitions** in depth (OpenAPI v3 schemas, structural schemas and pruning, defaults, CEL validation rules with transition rules, printer columns, the `status` and `scale` subresources, versions and conversion, `kubectl explain`); the **controller pattern** (informers, work queues, level-triggered reconciliation, idempotency, owner references, finalizers, status conditions, leader election); a complete **operator in Rust with kube-rs**, run both from a laptop and inside the cluster; Kubebuilder and the Operator SDK for comparison; the **client libraries**; **admission webhooks** (validating, mutating and a CRD conversion webhook, all running for real); **kubectl plugins**; **API aggregation**; and the plug-in interfaces for scheduling, networking, storage and container runtimes.

RBAC, ServiceAccounts and the built-in admission policies (ValidatingAdmissionPolicy, Kyverno) are in [guide 06](06-security.md). Helm charts and GitOps, which are how operators are usually installed, are in [guide 07](07-packaging-and-delivery.md). Events, logs and debugging are in [guide 08](08-observability-and-troubleshooting.md).

> **Every example was run.** Every file with a `# file:` (or `// file:`) header was written to disk and applied to a real kind cluster, and every `console` block shows the real commands and their real output. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (ages, random name suffixes, IP addresses, timestamps). Code that needs a Go toolchain (Kubebuilder, client-go) is shown without a file header and is labeled as not run.

Versions (December 2026): Kubernetes 1.37.0 (kind 0.33.0 node image), kubectl 1.37.3, Docker 29.9. Rust 1.100.1 (edition 2024) with `kube` 5.3.0, `k8s-openapi` 0.29.0 (feature `v1_37`), `kube-lease-manager` 0.13.2, `schemars` 1.2.3, `tokio` 1.54.1. Python 3.13 with the `kubernetes` client 37.0.3. metrics-server 0.9.1. Kubebuilder 4.16.0 and Operator SDK 1.42.3 are mentioned for comparison only.

## Table of Contents

1. [The extension points map](#1-the-extension-points-map)
2. [The lab cluster](#2-the-lab-cluster)
3. [A first CustomResourceDefinition](#3-a-first-customresourcedefinition)
4. [Schemas: OpenAPI v3, structural schemas and pruning](#4-schemas-openapi-v3-structural-schemas-and-pruning)
5. [Defaults, nullable fields and unknown fields](#5-defaults-nullable-fields-and-unknown-fields)
6. [Validation rules with CEL](#6-validation-rules-with-cel)
7. [Printer columns, short names, categories and field selectors](#7-printer-columns-short-names-categories-and-field-selectors)
8. [Subresources: status and scale](#8-subresources-status-and-scale)
9. [Versions and conversion](#9-versions-and-conversion)
10. [kubectl explain, discovery and the lifecycle of a CRD](#10-kubectl-explain-discovery-and-the-lifecycle-of-a-crd)
11. [The controller pattern](#11-the-controller-pattern)
12. [Owner references, garbage collection and finalizers by hand](#12-owner-references-garbage-collection-and-finalizers-by-hand)
13. [Status conditions and leader election](#13-status-conditions-and-leader-election)
14. [An operator in Rust with kube-rs](#14-an-operator-in-rust-with-kube-rs)
15. [Running the operator from your laptop](#15-running-the-operator-from-your-laptop)
16. [Running the operator in the cluster](#16-running-the-operator-in-the-cluster)
17. [Kubebuilder and the Operator SDK compared](#17-kubebuilder-and-the-operator-sdk-compared)
18. [Client libraries](#18-client-libraries)
19. [Admission webhooks](#19-admission-webhooks)
20. [A conversion webhook](#20-a-conversion-webhook)
21. [Admission policies without webhooks](#21-admission-policies-without-webhooks)
22. [kubectl plugins](#22-kubectl-plugins)
23. [API aggregation](#23-api-aggregation)
24. [Scheduler, network, storage and runtime plug-ins](#24-scheduler-network-storage-and-runtime-plug-ins)
25. [Legacy you will still see](#25-legacy-you-will-still-see)
26. [Common pitfalls](#26-common-pitfalls)
27. [Cheat sheet](#27-cheat-sheet)
28. [Official references](#28-official-references)

---

## 1. The extension points map

A request to Kubernetes travels through a fixed pipeline. Almost every step of it has a hook where your code can plug in:

```text
 kubectl / client library
        │  HTTPS
        ▼
 ┌──────────────────────────── kube-apiserver ────────────────────────────┐
 │ authentication ─► authorization ─► mutating admission ─► schema        │
 │ (webhook token    (RBAC, webhook)   (MutatingAdmission-    validation  │
 │  authn, OIDC)                        Policy, webhooks)     (CRD schema,│
 │                                                             CEL rules) │
 │                                  ─► validating admission ─► etcd       │
 │                                     (ValidatingAdmission-              │
 │                                      Policy, webhooks)                 │
 │ /apis/<group>  served by: built-in │ CRDs (apiextensions) │ aggregated │
 │                                    │                      │ API server │
 └───────────────────────────────────┬────────────────────────────────────┘
                                     │ watch
          ┌──────────────────────────┼──────────────────────────┐
          ▼                          ▼                          ▼
   controllers/operators      kube-scheduler              kubelet on each node
   (yours: reconcile          (scheduling framework       ├─ CRI  → containerd / CRI-O
    custom and built-in        plug-ins, extra             ├─ CNI  → Pod networking
    resources)                 schedulers)                 ├─ CSI  → volumes
                                                           └─ device plug-ins / DRA
```

| Extension point | What you add | How it plugs in | Typical examples | Section |
|---|---|---|---|---|
| **CustomResourceDefinition (CRD)** | A new resource type (kind) stored in etcd, with schema validation | Apply a `CustomResourceDefinition` object; the API server serves the new type | `Certificate` (cert-manager), `Application` (Argo CD), `ServiceMonitor` | [3](#3-a-first-customresourcedefinition)–[10](#10-kubectl-explain-discovery-and-the-lifecycle-of-a-crd) |
| **Controller / operator** | Behaviour: code that makes reality match the desired state | A program that watches the API and writes to it (usually a Deployment) | Every built-in controller, all operators | [11](#11-the-controller-pattern)–[17](#17-kubebuilder-and-the-operator-sdk-compared) |
| **Aggregated API server** | A whole API group served by your own server, with custom storage and verbs | An `APIService` object routes `/apis/<group>/<version>` to a Service | metrics-server (`metrics.k8s.io`), custom metrics adapters | [23](#23-api-aggregation) |
| **Admission webhooks** | Code that changes (mutating) or rejects (validating) any request | `MutatingWebhookConfiguration`, `ValidatingWebhookConfiguration` pointing to an HTTPS endpoint | Istio sidecar injection, Gatekeeper, Kyverno | [19](#19-admission-webhooks) |
| **Admission policies** | Validation or mutation in CEL, inside the API server, no webhook | `ValidatingAdmissionPolicy`, `MutatingAdmissionPolicy` plus bindings | "replicas ≤ 5 in dev", "add a default label" | [21](#21-admission-policies-without-webhooks) |
| **Conversion webhook** | Translation between versions of a CRD | `spec.conversion.strategy: Webhook` in the CRD | Any CRD that renamed a field between versions | [20](#20-a-conversion-webhook) |
| **Authentication / authorization webhooks** | Who the caller is, and what they may do | API server flags (`--authentication-token-webhook-config-file`, `--authorization-config`) | Cloud IAM integration ([guide 06](06-security.md)) | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **Scheduler plug-ins** | Where Pods run | Scheduling framework plug-ins compiled into a scheduler, or a second scheduler (`spec.schedulerName`) | Coscheduling, capacity scheduling | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **CNI** (Container Network Interface) | Pod networking and NetworkPolicy | Binaries plus config in `/etc/cni/net.d` on each node, usually installed by a DaemonSet | Calico, Cilium, kindnet | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **CSI** (Container Storage Interface) | Volumes | A CSI driver (controller Deployment plus node DaemonSet) and a `CSIDriver` object | EBS, Azure Disk, Longhorn, Rook-Ceph | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **CRI** (Container Runtime Interface) | How containers run | A gRPC socket the kubelet talks to | containerd, CRI-O | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **Device plug-ins and DRA** | Special hardware (GPUs, FPGAs, NICs) | Device plug-in gRPC service, or Dynamic Resource Allocation drivers (`ResourceSlice`, `ResourceClaim`) | NVIDIA GPU operator | [24](#24-scheduler-network-storage-and-runtime-plug-ins) |
| **kubectl plugins** | New `kubectl` subcommands | An executable named `kubectl-<name>` on your `PATH` | `kubectl krew`, `kubectl tree`, `kubectl neat` | [22](#22-kubectl-plugins) |

### Which one do I need?

- **"I want users to declare a new kind of thing"** (a database, a site, a queue): a **CRD**, plus a **controller** that acts on it. Together they are called an **operator** when the controller encodes operational knowledge (install, upgrade, back up, fail over).
- **"I want to enforce a rule or set a default on objects"**: first try a **ValidatingAdmissionPolicy** or **MutatingAdmissionPolicy** (CEL, no server to run). Use a **webhook** when the logic needs data outside the object or a real programming language.
- **"I want an API whose data does not live in etcd"** (computed on the fly, stored elsewhere, special verbs like `exec`): an **aggregated API server**. This is rare; it is far more work than a CRD.
- **"I want to change how Pods are placed, networked, stored or run"**: the scheduler, CNI, CSI or CRI interfaces. You usually *install* these rather than write them.
- **"I want a shortcut for my team"**: a **kubectl plugin**.

Two ideas make everything in this guide fit together:

1. **The API server is a database with a REST front end, validation and watch.** It stores objects and notifies watchers. It does not *do* anything with a `Deployment` or a `StaticSite`.
2. **Controllers do the work.** The Deployment controller turns a `Deployment` into ReplicaSets; the kubelet turns a Pod into containers. Your operator turns your custom resource into whatever it stands for. Adding a CRD without a controller gives you a typed, validated, RBAC-protected place to store data, and nothing more.

## 2. The lab cluster

This guide uses a kind cluster named `g09` with one control-plane node and one worker. kind runs each "node" as a Docker container, and it installs Kubernetes with kubeadm inside them ([guide 01](01-concepts-and-first-cluster.md) explains kind; [guide 10](10-production-operations.md) explains kubeadm).

```yaml
# file: kind-g09.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g09
nodes:
  - role: control-plane
  - role: worker
```

```console
$ kind create cluster --config kind-g09.yaml --wait 180s 2>&1 | grep "✓"
 ✓ Ensuring node image (kindest/node:v1.37.0) 🖼️
 ✓ Preparing nodes 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
 ✓ Waiting ≤ 3m0s for control-plane = Ready ⏳
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get nodes -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion
NAME                VERSION   RUNTIME
g09-control-plane   v1.37.0   containerd://2.3.4
g09-worker          v1.37.0   containerd://2.3.4
```

Every later `console` block starts with `kubectl config use-context kind-g09`. If you only have one cluster this is harmless; here several clusters run side by side.

## 3. A first CustomResourceDefinition

A **CustomResourceDefinition** (CRD) tells the API server: "serve a new resource type with this group, these names, these versions and this schema". The API server then exposes a full REST API for it (`GET`, `LIST`, `WATCH`, `POST`, `PUT`, `PATCH`, `DELETE`), stores the objects in etcd, validates them against the schema, applies RBAC to them and shows them in `kubectl`. All of this without writing any code.

The running example of sections 3 to 10 is an `OrderQueue`: a declaration of a message queue that the orders system needs. The first version is deliberately small:

```yaml
# file: crds/orderqueue-v1.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com   # must be <plural>.<group>
spec:
  group: orders.example.com              # the API group: apiVersion will be orders.example.com/v1
  scope: Namespaced                      # or Cluster
  names:
    kind: OrderQueue                     # CamelCase kind used in YAML
    singular: orderqueue                 # used by kubectl: kubectl get orderqueue
    plural: orderqueues                  # used in the URL: /apis/orders.example.com/v1/.../orderqueues
    listKind: OrderQueueList             # optional, defaults to <kind>List
  versions:
    - name: v1
      served: true                       # the API server answers requests for this version
      storage: true                      # objects are stored in etcd in this version (exactly one)
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [queueName]
              properties:
                queueName:
                  type: string
                maxLength:
                  type: integer
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com created
$ kubectl wait --for=condition=Established crd/orderqueues.orders.example.com --timeout=60s
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com condition met
$ kubectl api-resources --api-group=orders.example.com
NAME          SHORTNAMES   APIVERSION              NAMESPACED   KIND
orderqueues                orders.example.com/v1   true         OrderQueue
```

Wait for the `Established` condition before you create objects: right after the CRD is created, the API server may still be setting up the new endpoint, and a create can fail with "no matches for kind". Another condition, `NamesAccepted`, tells you whether the names conflict with an existing resource.

Now the new type behaves like any built-in one:

```yaml
# file: queues/payments.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: payments
spec:
  queueName: payments
  maxLength: 5000
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/payments.yaml
orderqueue.orders.example.com/payments created
$ kubectl get orderqueues
NAME       AGE
payments   <any>
$ kubectl get orderqueue payments -o jsonpath='{.spec}{"\n"}'
{"maxLength":5000,"queueName":"payments"}
$ kubectl get --raw /apis/orders.example.com/v1/namespaces/default/orderqueues/payments | jq '{apiVersion, kind, name: .metadata.name, generation: .metadata.generation, spec}'
{
  "apiVersion": "orders.example.com/v1",
  "kind": "OrderQueue",
  "name": "payments",
  "generation": 1,
  "spec": {
    "maxLength": 5000,
    "queueName": "payments"
  }
}
```

The object has the usual `metadata` (name, namespace, uid, resourceVersion, generation, labels, annotations, ownerReferences, finalizers) for free; the API server fills it in exactly as for built-in kinds. The schema validates the rest:

```yaml
# file: queues/broken.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: broken
spec:
  maxLength: "a lot"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/broken.yaml
The OrderQueue "broken" is invalid:
* spec.maxLength: Invalid value: "string": spec.maxLength in body must be of type integer: "string"
* spec.queueName: Required value
```

Both errors come back at once: the API server validates the whole object and reports every problem. Nothing was stored.

### Naming rules

- `metadata.name` of the CRD must be exactly `<plural>.<group>`; otherwise the API server rejects it.
- The group should be a DNS name you own (`orders.example.com`), so it never collides with other vendors. Groups ending in `.k8s.io` or `.kubernetes.io` are reserved for the Kubernetes project and need an approval annotation.
- `kind` is CamelCase and singular; `plural` and `singular` are lowercase.
- Versions follow the Kubernetes convention `v1alpha1` → `v1beta1` → `v1`. `kubectl` and clients pick the "highest" served version by this ordering, not by the order in the CRD.

### What a CRD gives you, and what it does not

| You get for free | You do not get |
|---|---|
| REST API, `kubectl` support, `watch` | Any behaviour: nothing happens when you create an `OrderQueue` until a controller acts on it |
| Storage in etcd, optimistic concurrency (`resourceVersion`) | Custom storage (use an aggregated API server) |
| Schema validation, defaulting, CEL rules | Validation that needs other objects or external data (use a webhook) |
| RBAC on the new resource, audit logging | Custom verbs other than `status` and `scale` subresources |
| Server-side apply, field managers, labels, field selectors on chosen fields | Strong per-object size: objects are limited to about 1.5 MiB like everything in etcd |

## 4. Schemas: OpenAPI v3, structural schemas and pruning

The schema under `versions[].schema.openAPIV3Schema` is a subset of OpenAPI v3 (JSON Schema). It does three jobs:

1. **Validation**: types, formats, ranges, patterns, required fields.
2. **Pruning**: fields not in the schema are *removed* before the object is stored.
3. **Documentation**: `kubectl explain` and client generators read it.

The keywords you will use most:

| Keyword | Applies to | Meaning |
|---|---|---|
| `type` | all | `object`, `array`, `string`, `integer`, `number`, `boolean` |
| `properties`, `required` | object | Named fields and which ones must be present |
| `additionalProperties` | object | A map: every value has this schema (cannot be combined with `properties`) |
| `items` | array | Schema of every element |
| `minLength`, `maxLength`, `pattern`, `format` | string | Length limits, a regular expression, or a known format (`date-time`, `email`, `uri`, `byte`, ...) |
| `minimum`, `maximum`, `exclusiveMinimum`, `multipleOf` | integer, number | Ranges |
| `minItems`, `maxItems`, `uniqueItems` | array | Size limits (`uniqueItems: true` is not allowed; use `x-kubernetes-list-type: set`) |
| `minProperties`, `maxProperties` | object | Map size limits |
| `enum` | all | The value must be one of a list |
| `default` | all | Value set when the field is missing ([section 5](#5-defaults-nullable-fields-and-unknown-fields)) |
| `nullable` | all | `null` is accepted and kept instead of being pruned |
| `description` | all | Shown by `kubectl explain` |
| `oneOf`, `anyOf`, `allOf`, `not` | all | Logical combinations (with restrictions, see below) |

Kubernetes adds its own extensions:

| Extension | Meaning |
|---|---|
| `x-kubernetes-preserve-unknown-fields: true` | Do not prune unknown fields under this node (free-form config) |
| `x-kubernetes-embedded-resource: true` | The value is a complete Kubernetes object (`apiVersion`, `kind`, `metadata` validated) |
| `x-kubernetes-int-or-string: true` | Accept an integer or a string (like `targetPort` or `maxSurge: 25%`) |
| `x-kubernetes-list-type: atomic \| set \| map` | How server-side apply merges the list; `set` also requires unique items |
| `x-kubernetes-list-map-keys: [name]` | For `map` lists: the key fields that identify an element |
| `x-kubernetes-map-type: atomic \| granular` | Whether server-side apply replaces the object as a whole |
| `x-kubernetes-validations` | CEL rules ([section 6](#6-validation-rules-with-cel)) |

### Structural schemas

Since `apiextensions.k8s.io/v1`, every CRD schema must be **structural**. In short:

- every node has a `type` (except where `x-kubernetes-int-or-string` or `x-kubernetes-preserve-unknown-fields` says otherwise);
- the *shape* of the object (which fields exist and their types) is fully described by `properties`, `items` and `additionalProperties`, not hidden inside `oneOf`/`anyOf`/`allOf`/`not`;
- inside those logical combinators you may only use value checks (`required`, `minimum`, `pattern`, ...), not new `type`s, `default`s, `description`s or `nullable`.

The reason is pruning and defaulting: the API server must know, without evaluating any condition, which fields exist. A non-structural schema is rejected:

```yaml
# file: crds/nonstructural.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names: {kind: Widget, plural: widgets, singular: widget}
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              anyOf:                      # the shape of spec depends on which branch matches
                - properties:
                    size: {type: integer}
                - properties:
                    size: {type: string}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/nonstructural.yaml
The CustomResourceDefinition "widgets.orders.example.com" is invalid:
* spec.validation.openAPIV3Schema.properties[spec].anyOf[0].properties[size].type: Forbidden: must be empty to be structural
* spec.validation.openAPIV3Schema.properties[spec].anyOf[1].properties[size].type: Forbidden: must be empty to be structural
* spec.validation.openAPIV3Schema.properties[spec].type: Required value: must not be empty for specified object fields
```

(The messages say `spec.validation` even though the schema is under `spec.versions[0].schema`: when all versions share one schema, the API server validates it in that internal, older place.)

The fix is to describe the shape outside the combinator (for "integer or string", the special `x-kubernetes-int-or-string: true`) and keep only value checks inside `anyOf`.

### Pruning: unknown fields disappear

With a structural schema the API server **prunes** every field that the schema does not declare, before it stores the object. This protects the API: nobody can smuggle data into fields that controllers do not know about, and adding a field to the schema later cannot suddenly give meaning to old garbage.

The surprising part is what happens to a typo. `kubectl apply` asks the server for **strict field validation** by default, so a typo is an error:

```yaml
# file: queues/typo.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: shipping
spec:
  queueName: shipping
  maxLenght: 200
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/typo.yaml
Error from server (BadRequest): error when creating "queues/typo.yaml": OrderQueue in version "v1" cannot be handled as a OrderQueue: strict decoding error: unknown field "spec.maxLenght"
$ kubectl apply --validate=warn -f queues/typo.yaml
Warning: unknown field "spec.maxLenght"
orderqueue.orders.example.com/shipping created
$ kubectl get orderqueue shipping -o jsonpath='{.spec}{"\n"}'
{"queueName":"shipping"}
```

With `--validate=warn` (or `--validate=false`, or any client that does not ask for strict validation, which includes most client libraries by default; see the `fieldValidation` query parameter) the object is accepted and the misspelled field is **silently dropped**: `maxLenght` is not in the stored object. A controller would then use the default for `maxLength` and nobody would notice. Keep strict validation on in CI (`kubectl apply --dry-run=server` against a real cluster catches these errors), and use `x-kubernetes-preserve-unknown-fields` only where free-form data is really intended.

## 5. Defaults, nullable fields and unknown fields

Here is the complete version 1 schema of `OrderQueue`. It is the same file as before, now with descriptions, defaults, limits and the Kubernetes extensions. Applying it updates the CRD in place:

```yaml
# file: crds/orderqueue-v1.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names:
    kind: OrderQueue
    singular: orderqueue
    plural: orderqueues
    listKind: OrderQueueList
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          description: An OrderQueue declares a message queue used by the orders system.
          properties:
            spec:
              type: object
              description: The desired state of the queue.
              required: [queueName]
              properties:
                queueName:
                  type: string
                  description: Name of the queue on the message broker.
                  minLength: 3
                  maxLength: 40
                  pattern: '^[a-z][a-z0-9-]*$'
                tier:
                  type: string
                  description: Service tier, standard or premium.
                  enum: [standard, premium]
                  default: standard
                maxLength:
                  type: integer
                  format: int32
                  description: Maximum number of messages kept in the queue.
                  minimum: 1
                  maximum: 1000000
                  default: 1000
                consumers:
                  type: integer
                  format: int32
                  description: Number of consumer Pods.
                  minimum: 0
                  default: 1
                retention:
                  x-kubernetes-int-or-string: true
                  description: How long messages are kept, in seconds (integer) or as a duration ("24h").
                  default: "24h"
                deadLetter:
                  type: object
                  description: Where messages go after too many failed deliveries.
                  default: {}
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    maxDeliveries:
                      type: integer
                      minimum: 1
                      default: 5
                    targetQueue:
                      type: string
                description:
                  type: string
                  nullable: true
                routingKeys:
                  type: array
                  description: Routing keys bound to the queue.
                  maxItems: 16
                  x-kubernetes-list-type: set
                  items:
                    type: string
                    maxLength: 64
                brokerConfig:
                  type: object
                  description: Free-form settings passed to the broker unchanged.
                  x-kubernetes-preserve-unknown-fields: true
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
```

### Defaulting

A `default` is applied by the API server when the field is **missing**. A minimal object gets every default:

```yaml
# file: queues/minimal.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: minimal
spec:
  queueName: minimal
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/minimal.yaml
orderqueue.orders.example.com/minimal created
$ kubectl get orderqueue minimal -o jsonpath='{.spec}' | jq .
{
  "consumers": 1,
  "deadLetter": {
    "enabled": false,
    "maxDeliveries": 5
  },
  "maxLength": 1000,
  "queueName": "minimal",
  "retention": "24h",
  "tier": "standard"
}
```

Three rules explain this output:

1. **Defaults of nested fields apply only if the parent object exists.** `deadLetter.enabled` got its default because `deadLetter` itself has `default: {}`. Without that line, a missing `deadLetter` stays missing, and so do its children.
2. **Defaults are applied when the object is read from etcd too**, not only when it is written. The `payments` queue was created before the CRD had defaults; reading it now shows them:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get orderqueue payments -o jsonpath='{.spec.tier} {.spec.consumers} {.spec.retention}{"\n"}'
standard 1 24h
```

   The stored bytes in etcd do not contain `tier` until the object is written again; every reader still sees it. This is why you must never *change* a default carelessly: existing objects silently take the new value on read.
3. **Defaults must validate against the schema**, and they are pruned like any other value. A default with a wrong type makes the CRD invalid.

### Null values, `nullable` and unknown fields

A field set to `null` is normally **pruned** and then defaulted, as if it were missing. With `nullable: true` the `null` is kept. `x-kubernetes-preserve-unknown-fields: true` keeps everything below `brokerConfig` as it is. This example uses **server-side apply** (`--server-side`), for a reason explained right after it:

```yaml
# file: queues/nulls.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: nulls
spec:
  queueName: nulls
  tier: null              # not nullable: pruned, then defaulted to "standard"
  description: null       # nullable: kept as null
  retention: 3600         # int-or-string accepts an integer...
  brokerConfig:           # preserve-unknown-fields: kept as is, any shape
    x-max-priority: 10
    arguments:
      lazy: true
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply --server-side -f queues/nulls.yaml
orderqueue.orders.example.com/nulls serverside-applied
$ kubectl get orderqueue nulls -o jsonpath='{.spec}' | jq -c .
{"brokerConfig":{"arguments":{"lazy":true},"x-max-priority":10},"consumers":1,"deadLetter":{"enabled":false,"maxDeliveries":5},"description":null,"maxLength":1000,"queueName":"nulls","retention":3600,"tier":"standard"}
$ kubectl delete orderqueue nulls
orderqueue.orders.example.com "nulls" deleted from default namespace
$ kubectl apply -f queues/nulls.yaml
orderqueue.orders.example.com/nulls created
$ kubectl get orderqueue nulls -o jsonpath='{.spec}' | jq -c .
{"brokerConfig":{"arguments":{"lazy":true},"x-max-priority":10},"consumers":1,"deadLetter":{"enabled":false,"maxDeliveries":5},"maxLength":1000,"queueName":"nulls","retention":3600,"tier":"standard"}
```

With server-side apply, `description` is stored as `null` while `tier: null` became `"standard"`. With classic (client-side) `kubectl apply`, `description` is **missing**: client-side apply treats `null` in a manifest as "delete this field" and strips it before creating the object. `kubectl create` and server-side apply send the `null` to the server. If a `null` must mean something in your API, document that users need server-side apply, or better, design the API so that "missing" and `null` mean the same thing.

`x-kubernetes-int-or-string` accepts `3600` and `"24h"`, and nothing else:

```yaml
# file: queues/bad-retention.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: bad-retention
spec:
  queueName: bad-retention
  retention: true
  routingKeys: [orders.created, orders.created]
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/bad-retention.yaml
The OrderQueue "bad-retention" is invalid:
* spec.retention: Invalid value: "boolean": spec.retention in body must be of type integer,string: "boolean"
* spec.routingKeys[1]: Duplicate value: "orders.created"
```

The second error comes from `x-kubernetes-list-type: set`: the items of a set must be unique. `x-kubernetes-list-type` also tells server-side apply how to merge the list when two managers own different items ([guide 07](07-packaging-and-delivery.md) covers server-side apply in practice): `atomic` replaces the whole list, `set` merges unique scalar items, `map` merges objects by the keys in `x-kubernetes-list-map-keys`.

## 6. Validation rules with CEL

OpenAPI keywords check one field at a time. **Validation rules** (`x-kubernetes-validations`) are expressions in **CEL**, the Common Expression Language, evaluated inside the API server. They can compare fields, look at lists and maps, and compare the new object with the old one (**transition rules**). They are stable since Kubernetes 1.29 and cost nothing to run compared with a webhook: no server, no network hop, no certificate.

Each rule is attached to a node of the schema, and inside the rule `self` is the value of that node:

| Field | Meaning |
|---|---|
| `rule` | The CEL expression; it must return `true` for valid objects |
| `message` | Fixed error message |
| `messageExpression` | A CEL expression that builds the message (it can include values) |
| `reason` | `FieldValueInvalid` (default), `FieldValueForbidden`, `FieldValueRequired`, `FieldValueDuplicate`: the error type clients see |
| `fieldPath` | Which field the error points to, relative to the node (`.maxLength`) |
| `optionalOldSelf` | Run the transition rule also when there is no old value; `oldSelf` is then an optional (`oldSelf.hasValue()`, `oldSelf.value()`) |

Before adding rules, create one object that the new rules will consider invalid: its queue name starts with `kube-`, which the rules below forbid. It shows *validation ratcheting* later.

```yaml
# file: queues/legacy.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: legacy
spec:
  queueName: kube-legacy
  maxLength: 5000
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/legacy.yaml
orderqueue.orders.example.com/legacy created
```

Now the CRD with rules. Only the `spec` part changed, so here is the whole file again with the rules marked by comments:

```yaml
# file: crds/orderqueue-v1.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names:
    kind: OrderQueue
    singular: orderqueue
    plural: orderqueues
    listKind: OrderQueueList
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          description: An OrderQueue declares a message queue used by the orders system.
          x-kubernetes-validations:                       # rule on the root: self is the whole object
            - rule: "self.metadata.name.size() <= 30"
              message: "OrderQueue names must be at most 30 characters"
          properties:
            spec:
              type: object
              description: The desired state of the queue.
              required: [queueName]
              x-kubernetes-validations:                   # cross-field rules: self is the spec
                - rule: "self.tier == 'premium' || self.maxLength <= 10000"
                  messageExpression: "'maxLength %d needs tier premium (the standard tier allows 10000)'.format([self.maxLength])"
                  fieldPath: .maxLength
                  reason: FieldValueForbidden
                - rule: "!self.deadLetter.enabled || has(self.deadLetter.targetQueue)"
                  message: "targetQueue is required when deadLetter is enabled"
                  fieldPath: .deadLetter.targetQueue
                  reason: FieldValueRequired
              properties:
                queueName:
                  type: string
                  description: Name of the queue on the message broker.
                  minLength: 3
                  maxLength: 40
                  pattern: '^[a-z][a-z0-9-]*$'
                  x-kubernetes-validations:
                    - rule: "!self.startsWith('kube-')"
                      message: 'queue names starting with "kube-" are reserved'
                tier:
                  type: string
                  description: Service tier, standard or premium. Immutable.
                  enum: [standard, premium]
                  default: standard
                  x-kubernetes-validations:
                    - rule: "self == oldSelf"               # transition rule: compares with the old value
                      message: "tier is immutable"
                maxLength:
                  type: integer
                  format: int32
                  description: Maximum number of messages kept in the queue. It can only grow.
                  minimum: 1
                  maximum: 1000000
                  default: 1000
                  x-kubernetes-validations:
                    - rule: "self >= oldSelf"
                      messageExpression: "'maxLength cannot shrink from %d to %d'.format([oldSelf, self])"
                consumers:
                  type: integer
                  format: int32
                  description: Number of consumer Pods.
                  minimum: 0
                  default: 1
                retention:
                  x-kubernetes-int-or-string: true
                  description: How long messages are kept, in seconds (integer) or as a duration ("24h").
                  default: "24h"
                deadLetter:
                  type: object
                  description: Where messages go after too many failed deliveries.
                  default: {}
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    maxDeliveries:
                      type: integer
                      minimum: 1
                      default: 5
                    targetQueue:
                      type: string
                description:
                  type: string
                  nullable: true
                routingKeys:
                  type: array
                  description: Routing keys bound to the queue.
                  maxItems: 16
                  x-kubernetes-list-type: set
                  items:
                    type: string
                    maxLength: 64
                  x-kubernetes-validations:
                    - rule: "self.all(k, k.matches('^[a-z0-9]+([.][a-z0-9*#]+)*$'))"
                      message: "routing keys are dot-separated lowercase words, * and # allowed"
                brokerConfig:
                  type: object
                  description: Free-form settings passed to the broker unchanged.
                  x-kubernetes-preserve-unknown-fields: true
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
```

### Rules on create

```yaml
# file: queues/rules-create.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: refunds
spec:
  queueName: kube-refunds
  maxLength: 50000
  deadLetter:
    enabled: true
  routingKeys: [refunds.created, Refunds.Failed]
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/rules-create.yaml 2>&1 | sort
* spec.deadLetter.targetQueue: Required value: targetQueue is required when deadLetter is enabled
* spec.maxLength: Forbidden: maxLength 50000 needs tier premium (the standard tier allows 10000)
* spec.queueName: Invalid value: "kube-refunds": queue names starting with "kube-" are reserved
* spec.routingKeys: Invalid value: routing keys are dot-separated lowercase words, * and # allowed
The OrderQueue "refunds" is invalid:
```

The output is piped through `sort` because the API server does not report CEL errors in a fixed order. All four rules fail together (the summary line sorts last), each pointing at the right field thanks to `fieldPath`, and the `maxLength` message includes the actual value thanks to `messageExpression`. A valid version:

```yaml
# file: queues/refunds.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: refunds
spec:
  queueName: refunds
  tier: premium
  maxLength: 50000
  deadLetter:
    enabled: true
    targetQueue: refunds-dlq
  routingKeys: [refunds.created, refunds.failed, refunds.#]
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/refunds.yaml
orderqueue.orders.example.com/refunds created
```

### Transition rules

A rule that mentions `oldSelf` is a **transition rule**. It runs only on updates (when there is an old value to compare with), so `self == oldSelf` makes a field immutable after creation, and `self >= oldSelf` lets it only grow:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl patch orderqueue refunds --type=merge -p '{"spec":{"tier":"standard"}}' 2>&1 | sort
* spec.maxLength: Forbidden: maxLength 50000 needs tier premium (the standard tier allows 10000)
* spec.tier: Invalid value: "standard": tier is immutable
The OrderQueue "refunds" is invalid:
$ kubectl patch orderqueue refunds --type=merge -p '{"spec":{"maxLength":20000}}'
The OrderQueue "refunds" is invalid: spec.maxLength: Invalid value: 20000: maxLength cannot shrink from 50000 to 20000
$ kubectl patch orderqueue refunds --type=merge -p '{"spec":{"maxLength":80000}}'
orderqueue.orders.example.com/refunds patched
```

Two details matter:

- A transition rule on a field that is **missing** in the old or the new object does not run. If `tier` could be absent, "immutable" would not stop someone from adding it later. Here the default makes sure it is always present. For other cases use `optionalOldSelf: true` and write the rule with the optional value, for example `oldSelf.hasValue() ? self == oldSelf.value() : true`; remember that such a rule also runs on create, where `oldSelf` has no value.
- Transition rules cannot be placed inside lists without `x-kubernetes-list-type: map` (or `set`), because the API server needs to know which old element matches which new element.

### Validation ratcheting

The `legacy` queue was created before the rules existed, and its `queueName` (`kube-legacy`) breaks the new rule. Kubernetes does not lock such objects. With **validation ratcheting** (stable since Kubernetes 1.33) an update is allowed if the invalid *field* is unchanged:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl patch orderqueue legacy --type=merge -p '{"spec":{"consumers":3}}'
Warning: spec.queueName: Invalid value: "kube-legacy": queue names starting with "kube-" are reserved
orderqueue.orders.example.com/legacy patched
$ kubectl patch orderqueue legacy --type=merge -p '{"spec":{"queueName":"kube-legacy2"}}'
The OrderQueue "legacy" is invalid: spec.queueName: Invalid value: "kube-legacy2": queue names starting with "kube-" are reserved
$ kubectl patch orderqueue legacy --type=merge -p '{"spec":{"queueName":"legacy"}}'
orderqueue.orders.example.com/legacy patched
```

The first patch changes another field, so the old error on `queueName` is tolerated: the API server accepts the update and returns the error as a **warning**, which `kubectl` prints. The second one changes `queueName` to another invalid value and is rejected. The third fixes it. Ratcheting works per schema node: a rule on `spec` that looks at several fields (like the `tier`/`maxLength` rule) is re-checked whenever *anything* in `spec` changes.

### Test rules without storing anything

`--dry-run=server` runs the whole admission and validation chain and stores nothing. It is the best way to test a CRD in CI:

```yaml
# file: queues/dryrun.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: a-name-that-is-much-too-long-for-a-queue
spec:
  queueName: orders
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply --dry-run=server -f queues/dryrun.yaml
The OrderQueue "a-name-that-is-much-too-long-for-a-queue" is invalid: <nil>: Invalid value: OrderQueue names must be at most 30 characters
$ kubectl apply --dry-run=server -f queues/refunds.yaml
The OrderQueue "refunds" is invalid: spec.maxLength: Invalid value: 50000: maxLength cannot shrink from 80000 to 50000
```

The second dry run is a useful surprise: `queues/refunds.yaml` in your repository still says `maxLength: 50000`, but the cluster object was raised to 80000 by the patch above, and the transition rule refuses to shrink it. A server-side dry run compares with the **live** object, so it catches drift between Git and the cluster that offline validation cannot see.

### The cost budget

CEL rules must finish quickly, so the API server **estimates the worst-case cost** of every rule when you apply the CRD, using `maxItems`, `maxLength` and `maxProperties` to bound the data. A rule over an unbounded list of unbounded strings can be rejected even if real objects are tiny:

```yaml
# file: crds/too-expensive.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: routes.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names: {kind: Route, plural: routes, singular: route}
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                keys:
                  type: array                 # no maxItems
                  items:
                    type: string              # no maxLength
                  x-kubernetes-validations:
                    - rule: "self.all(a, self.all(b, a == b || !a.startsWith(b)))"
                      message: "no key may be a prefix of another"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/too-expensive.yaml
The CustomResourceDefinition "routes.orders.example.com" is invalid:
* spec.validation.openAPIV3Schema.properties[spec].properties[keys].x-kubernetes-validations[0].rule: Forbidden: estimated rule cost exceeds budget by factor of more than 100x (try simplifying the rule, or adding maxItems, maxProperties, and maxLength where arrays, maps, and strings are declared)
* spec.validation.openAPIV3Schema.properties[spec].properties[keys].x-kubernetes-validations[0].rule: Forbidden: contributed to estimated rule cost total exceeding cost limit for entire OpenAPIv3 schema
* spec.validation.openAPIV3Schema: Forbidden: x-kubernetes-validations estimated rule cost total for entire OpenAPIv3 schema exceeds budget by factor of more than 100x (try simplifying the rule, or adding maxItems, maxProperties, and maxLength where arrays, maps, and strings are declared)
```

The fix is to add realistic limits (`maxItems: 32` on the list, `maxLength: 64` on the items); the estimate then falls far under the budget. Limits are good practice anyway: they also protect etcd and every controller that reads the objects.

The estimate also covers `messageExpression`, and one case is surprising: `'maxLength ' + string(self.maxLength) + ' needs tier premium'` is rejected with "estimated messageExpression cost exceeds budget by factor of more than 100x", even though `maxLength` is a bounded integer, because the cost estimator treats the result of `string()` as unbounded. The `format` function has a bounded estimate, which is why the CRD above writes `'maxLength %d needs tier premium ...'.format([self.maxLength])`.

### Useful CEL for CRDs

| Need | CEL |
|---|---|
| Field present | `has(self.field)` |
| One of two fields | `has(self.a) != has(self.b)` |
| String checks | `self.startsWith('x')`, `self.endsWith('x')`, `self.matches('^re$')`, `self.size() <= 10`, `self.lowerAscii()` |
| Lists | `self.all(x, cond)`, `self.exists(x, cond)`, `self.exists_one(x, cond)`, `self.filter(x, cond).size()`, `self.map(x, expr)` |
| Maps | `'key' in self`, `self.all(k, cond)` (iterates keys) |
| Durations and times | `duration(self.timeout) <= duration('1h')`, `timestamp(self.at) > timestamp('2026-01-01T00:00:00Z')` |
| Quantities (Kubernetes library) | `quantity(self.memory).isLessThan(quantity('1Gi'))` |
| Network values (Kubernetes library) | `isIP(self)`, `ip(self).family() == 4`, `isCIDR(self)`, `cidr(self).containsIP(ip('10.0.0.1'))` |
| URLs (Kubernetes library) | `isURL(self) && url(self).getScheme() == 'https'` |
| Formats | `!format.dns1123Label().validate(self).hasValue()` |
| Immutable | `self == oldSelf` |
| Only grows | `self >= oldSelf` |
| Immutable once set | `!has(oldSelf.x) \|\| (has(self.x) && self.x == oldSelf.x)` on the parent object |

The same language powers ValidatingAdmissionPolicy, MutatingAdmissionPolicy, webhook `matchConditions`, field selectors in authorization and DRA device selectors, so time spent learning CEL pays off across the API.

## 7. Printer columns, short names, categories and field selectors

By default `kubectl get` shows only `NAME` and `AGE` for a custom resource. The CRD can declare **additional printer columns** (JSONPath expressions), **short names**, **categories** (groups for `kubectl get <category>`) and **selectable fields** (fields usable with `--field-selector`). This final version 1 also adds the `status` and `scale` subresources explained in [section 8](#8-subresources-status-and-scale):

```yaml
# file: crds/orderqueue-v1.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names:
    kind: OrderQueue
    singular: orderqueue
    plural: orderqueues
    listKind: OrderQueueList
    shortNames: [oq]                           # kubectl get oq
    categories: [orders]                       # kubectl get orders
  versions:
    - name: v1
      served: true
      storage: true
      additionalPrinterColumns:
        - {name: Queue, type: string, jsonPath: .spec.queueName}
        - {name: Tier, type: string, jsonPath: .spec.tier}
        - {name: Max, type: integer, jsonPath: .spec.maxLength}
        - {name: Consumers, type: integer, jsonPath: .spec.consumers}
        - {name: Phase, type: string, jsonPath: .status.phase}
        - {name: DLQ, type: string, jsonPath: .spec.deadLetter.targetQueue, priority: 1}   # only with -o wide
        - {name: Age, type: date, jsonPath: .metadata.creationTimestamp}
      selectableFields:
        - jsonPath: .spec.tier                 # kubectl get oq --field-selector spec.tier=premium
      subresources:
        status: {}                             # /status: spec and status are written separately
        scale:                                 # /scale: kubectl scale and the HPA work on OrderQueues
          specReplicasPath: .spec.consumers
          statusReplicasPath: .status.consumers
          labelSelectorPath: .status.selector
      schema:
        openAPIV3Schema:
          type: object
          description: An OrderQueue declares a message queue used by the orders system.
          x-kubernetes-validations:
            - rule: "self.metadata.name.size() <= 30"
              message: "OrderQueue names must be at most 30 characters"
          properties:
            spec:
              type: object
              description: The desired state of the queue.
              required: [queueName]
              x-kubernetes-validations:
                - rule: "self.tier == 'premium' || self.maxLength <= 10000"
                  messageExpression: "'maxLength %d needs tier premium (the standard tier allows 10000)'.format([self.maxLength])"
                  fieldPath: .maxLength
                  reason: FieldValueForbidden
                - rule: "!self.deadLetter.enabled || has(self.deadLetter.targetQueue)"
                  message: "targetQueue is required when deadLetter is enabled"
                  fieldPath: .deadLetter.targetQueue
                  reason: FieldValueRequired
              properties:
                queueName:
                  type: string
                  description: Name of the queue on the message broker.
                  minLength: 3
                  maxLength: 40
                  pattern: '^[a-z][a-z0-9-]*$'
                  x-kubernetes-validations:
                    - rule: "!self.startsWith('kube-')"
                      message: 'queue names starting with "kube-" are reserved'
                tier:
                  type: string
                  description: Service tier, standard or premium. Immutable.
                  enum: [standard, premium]
                  default: standard
                  x-kubernetes-validations:
                    - rule: "self == oldSelf"
                      message: "tier is immutable"
                maxLength:
                  type: integer
                  format: int32
                  description: Maximum number of messages kept in the queue. It can only grow.
                  minimum: 1
                  maximum: 1000000
                  default: 1000
                  x-kubernetes-validations:
                    - rule: "self >= oldSelf"
                      messageExpression: "'maxLength cannot shrink from %d to %d'.format([oldSelf, self])"
                consumers:
                  type: integer
                  format: int32
                  description: Number of consumer Pods.
                  minimum: 0
                  default: 1
                retention:
                  x-kubernetes-int-or-string: true
                  description: How long messages are kept, in seconds (integer) or as a duration ("24h").
                  default: "24h"
                deadLetter:
                  type: object
                  description: Where messages go after too many failed deliveries.
                  default: {}
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    maxDeliveries:
                      type: integer
                      minimum: 1
                      default: 5
                    targetQueue:
                      type: string
                description:
                  type: string
                  nullable: true
                routingKeys:
                  type: array
                  description: Routing keys bound to the queue.
                  maxItems: 16
                  x-kubernetes-list-type: set
                  items:
                    type: string
                    maxLength: 64
                  x-kubernetes-validations:
                    - rule: "self.all(k, k.matches('^[a-z0-9]+([.][a-z0-9*#]+)*$'))"
                      message: "routing keys are dot-separated lowercase words, * and # allowed"
                brokerConfig:
                  type: object
                  description: Free-form settings passed to the broker unchanged.
                  x-kubernetes-preserve-unknown-fields: true
            status:
              type: object
              description: The observed state, written by the controller.
              properties:
                phase:
                  type: string
                  enum: [Pending, Ready, Failed]
                consumers:
                  type: integer
                  format: int32
                  description: Running consumer Pods (read by the scale subresource).
                selector:
                  type: string
                  description: Label selector of the consumer Pods (read by the scale subresource).
                observedGeneration:
                  type: integer
                  format: int64
                conditions:
                  type: array
                  x-kubernetes-list-type: map
                  x-kubernetes-list-map-keys: [type]
                  items:
                    type: object
                    required: [type, status]
                    properties:
                      type: {type: string}
                      status: {type: string, enum: ["True", "False", "Unknown"]}
                      reason: {type: string}
                      message: {type: string}
                      lastTransitionTime: {type: string, format: date-time}
                      observedGeneration: {type: integer, format: int64}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
$ timeout 60 bash -c 'until kubectl get oq >/dev/null 2>&1; do sleep 1; done'
$ kubectl get oq
NAME       QUEUE      TIER       MAX     CONSUMERS   PHASE   AGE
legacy     legacy     standard   5000    3                   <any>
minimal    minimal    standard   1000    1                   <any>
nulls      nulls      standard   1000    1                   <any>
payments   payments   standard   5000    1                   <any>
refunds    refunds    premium    80000   1                   <any>
shipping   shipping   standard   1000    1                   <any>
$ kubectl get oq -o wide
NAME       QUEUE      TIER       MAX     CONSUMERS   PHASE   DLQ           AGE
legacy     legacy     standard   5000    3                                 <any>
minimal    minimal    standard   1000    1                                 <any>
nulls      nulls      standard   1000    1                                 <any>
payments   payments   standard   5000    1                                 <any>
refunds    refunds    premium    80000   1                   refunds-dlq   <any>
shipping   shipping   standard   1000    1                                 <any>
$ kubectl get oq --field-selector spec.tier=premium
NAME      QUEUE     TIER      MAX     CONSUMERS   PHASE   AGE
refunds   refunds   premium   80000   1                   <any>
$ kubectl get orders
NAME       QUEUE      TIER       MAX     CONSUMERS   PHASE   AGE
legacy     legacy     standard   5000    3                   <any>
minimal    minimal    standard   1000    1                   <any>
nulls      nulls      standard   1000    1                   <any>
payments   payments   standard   5000    1                   <any>
refunds    refunds    premium    80000   1                   <any>
shipping   shipping   standard   1000    1                   <any>
```

The `until` loop waits for the new short name: the API server publishes changed names in its discovery document a moment after the CRD is updated, and until then `kubectl get oq` fails with `the server doesn't have a resource type "oq"`.

How the columns work:

- `type` is one of `integer`, `number`, `string`, `boolean`, `date`. A `date` column is shown as an age (`5m`), like the built-in `AGE`.
- `priority: 0` columns are always shown; `priority: 1` (or higher) only with `-o wide`.
- The `jsonPath` is evaluated on each object; when the field is missing the cell is simply empty, as the `Phase` column shows: no controller has written a status yet.
- Columns are per version: every entry in `versions` has its own list.
- The columns are computed **by the API server**, which returns a `Table` to `kubectl`. Any client can ask for it with the header `Accept: application/json;as=Table;g=meta.k8s.io;v=v1`.

Short names must not clash with other resources (`kubectl api-resources` shows the existing ones). Categories let one `kubectl get` list several kinds at once; the built-in `all` category is what `kubectl get all` uses, and adding your CRD to it is usually unwelcome. Selectable fields (stable since Kubernetes 1.32) allow up to eight fields to be used in `--field-selector` and in watches, so a controller can watch only the objects it cares about.

## 8. Subresources: status and scale

### The status subresource

With `subresources.status` enabled, an object is written through two endpoints:

- the **main endpoint** (`.../orderqueues/payments`) accepts changes to everything **except** `status`: a `status` in the request is ignored;
- the **status endpoint** (`.../orderqueues/payments/status`) accepts changes **only** to `status` (and to nothing in `spec`).

This split follows the Kubernetes convention: **users own `spec`, controllers own `status`**. RBAC can grant them separately (`orderqueues` versus `orderqueues/status`), so a user cannot fake a status and a controller does not need write access to the spec. It also means `metadata.generation` increases only when `spec` changes:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl patch oq minimal --type=merge -p '{"status":{"phase":"Ready"}}'
orderqueue.orders.example.com/minimal patched (no change)
$ kubectl patch oq minimal --subresource=status --type=merge -p '{"status":{"phase":"Ready","observedGeneration":1}}'
orderqueue.orders.example.com/minimal patched
$ kubectl get oq minimal -o jsonpath='{.status.phase} generation={.metadata.generation}{"\n"}'
Ready generation=1
$ kubectl patch oq minimal --type=merge -p '{"spec":{"consumers":2}}'
orderqueue.orders.example.com/minimal patched
$ kubectl get oq minimal -o jsonpath='{.status.phase} generation={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
Ready generation=2 observed=1
```

The first patch reports `(no change)`: the `status` in it was dropped. After the spec change, `generation` is 2 while `status.observedGeneration` is still 1: a client can tell that the controller has **not yet processed** the latest spec. This comparison is how `kubectl rollout status` and `kubectl wait` know whether a status is fresh, and every controller should write `observedGeneration`.

### The scale subresource

With `subresources.scale`, the API server exposes a generic `autoscaling/v1` `Scale` object for your resource. It maps three paths in your schema:

- `specReplicasPath`: the desired count (`.spec.consumers`);
- `statusReplicasPath`: the observed count (`.status.consumers`);
- `labelSelectorPath`: a label selector *string* in the status (`.status.selector`), needed by the HorizontalPodAutoscaler to find the Pods and their metrics.

Anything that understands `Scale` now works with `OrderQueue`: `kubectl scale`, the HPA, KEDA, and the PodDisruptionBudget controller.

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl scale oq payments --replicas=4
orderqueue.orders.example.com/payments scaled
$ kubectl get oq payments -o jsonpath='{.spec.consumers}{"\n"}'
4
$ kubectl patch oq payments --subresource=status --type=merge -p '{"status":{"consumers":4,"selector":"app=payments-consumer"}}'
orderqueue.orders.example.com/payments patched
$ kubectl get --raw /apis/orders.example.com/v1/namespaces/default/orderqueues/payments/scale | jq -c '{kind, apiVersion, spec, status}'
{"kind":"Scale","apiVersion":"autoscaling/v1","spec":{"replicas":4},"status":{"replicas":4,"selector":"app=payments-consumer"}}
```

`kubectl scale` wrote `.spec.consumers` through the scale endpoint. Reading the scale endpoint returns a `Scale` object built from the three paths. An HPA with `scaleTargetRef: {apiVersion: orders.example.com/v1, kind: OrderQueue, name: payments}` would scale consumers the same way it scales a Deployment ([guide 05](05-scheduling-resources-autoscaling.md) covers the HPA).

## 9. Versions and conversion

APIs change. A CRD can serve **several versions** of the same resource at the same time, for example `v1beta1` for old clients and `v1` for new ones. Exactly one version is the **storage version**: objects are written to etcd in that version. When a client reads or writes another version, the API server **converts** the object.

The conversion is configured in `spec.conversion`:

- `strategy: None` (the default): only `apiVersion` is changed; all fields are copied as they are. This is correct only when every version has the **same schema**.
- `strategy: Webhook`: the API server calls your HTTPS service to convert between versions. It is needed as soon as a field is renamed, moved or changes meaning. [Section 20](#20-a-conversion-webhook) builds one.

Here is a `v1beta1` that is still served for old clients, marked deprecated. Its schema is identical to `v1`, so `None` conversion is correct. YAML anchors (`&schema` and `*schema`) avoid repeating the long schema; `kubectl` expands them before sending the CRD.

```yaml
# file: crds/orderqueue-v1beta1.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names:
    kind: OrderQueue
    singular: orderqueue
    plural: orderqueues
    listKind: OrderQueueList
    shortNames: [oq]
    categories: [orders]
  conversion:
    strategy: None
  versions:
    - name: v1beta1
      served: true
      storage: false
      deprecated: true
      deprecationWarning: "orders.example.com/v1beta1 OrderQueue is deprecated; use orders.example.com/v1"
      schema:
        openAPIV3Schema: &schema
          type: object
          properties:
            spec:
              type: object
              required: [queueName]
              properties:
                queueName: {type: string, minLength: 3, maxLength: 40, pattern: '^[a-z][a-z0-9-]*$'}
                tier: {type: string, enum: [standard, premium], default: standard}
                maxLength: {type: integer, format: int32, minimum: 1, maximum: 1000000, default: 1000}
                consumers: {type: integer, format: int32, minimum: 0, default: 1}
                retention: {x-kubernetes-int-or-string: true, default: "24h"}
                deadLetter:
                  type: object
                  default: {}
                  properties:
                    enabled: {type: boolean, default: false}
                    maxDeliveries: {type: integer, minimum: 1, default: 5}
                    targetQueue: {type: string}
                description: {type: string, nullable: true}
                routingKeys:
                  type: array
                  maxItems: 16
                  x-kubernetes-list-type: set
                  items: {type: string, maxLength: 64}
                brokerConfig: {type: object, x-kubernetes-preserve-unknown-fields: true}
            status:
              type: object
              properties:
                phase: {type: string, enum: [Pending, Ready, Failed]}
                consumers: {type: integer, format: int32}
                selector: {type: string}
                observedGeneration: {type: integer, format: int64}
                conditions:
                  type: array
                  x-kubernetes-list-type: map
                  x-kubernetes-list-map-keys: [type]
                  items:
                    type: object
                    required: [type, status]
                    properties:
                      type: {type: string}
                      status: {type: string, enum: ["True", "False", "Unknown"]}
                      reason: {type: string}
                      message: {type: string}
                      lastTransitionTime: {type: string, format: date-time}
                      observedGeneration: {type: integer, format: int64}
      selectableFields:
        - jsonPath: .spec.tier
      subresources:
        status: {}
    - name: v1
      served: true
      storage: true
      additionalPrinterColumns:
        - {name: Queue, type: string, jsonPath: .spec.queueName}
        - {name: Tier, type: string, jsonPath: .spec.tier}
        - {name: Max, type: integer, jsonPath: .spec.maxLength}
        - {name: Consumers, type: integer, jsonPath: .spec.consumers}
        - {name: Phase, type: string, jsonPath: .status.phase}
        - {name: Age, type: date, jsonPath: .metadata.creationTimestamp}
      selectableFields:
        - jsonPath: .spec.tier
      subresources:
        status: {}
        scale:
          specReplicasPath: .spec.consumers
          statusReplicasPath: .status.consumers
          labelSelectorPath: .status.selector
      schema:
        openAPIV3Schema: *schema
```

This short version drops the CEL rules and descriptions to keep the listing readable; a real CRD would keep them in both versions.

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1beta1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
$ kubectl get orderqueues.v1beta1.orders.example.com payments -o jsonpath='{.apiVersion} {.spec.maxLength}{"\n"}'
Warning: orders.example.com/v1beta1 OrderQueue is deprecated; use orders.example.com/v1
orders.example.com/v1beta1 5000
$ kubectl get oq payments -o jsonpath='{.apiVersion}{"\n"}'
orders.example.com/v1
$ kubectl get crd orderqueues.orders.example.com -o jsonpath='{.status.storedVersions}{"\n"}'
["v1"]
```

- `kubectl get orderqueues.v1beta1.orders.example.com` (resource.version.group) asks for a specific version. The API server read the object (stored as `v1`), converted it with `None` (only `apiVersion` changed), and attached the **deprecation warning**, which `kubectl` prints on stderr.
- Plain `kubectl get oq` uses the **preferred version**: the highest version by Kubernetes ordering (`v1` > `v1beta1` > `v1alpha1`), not the first in the list.
- `status.storedVersions` lists every version that has *ever* been the storage version. Objects in etcd may still be encoded in any of them.

Writes through the old version work too, and are stored as `v1`. When no client uses `v1beta1` any more, remove it by applying the v1-only file again. This is allowed because `v1beta1` was never a storage version (it is not in `storedVersions`):

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/orderqueue-v1.yaml
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
$ kubectl get orderqueues.v1beta1.orders.example.com payments
Error from server (NotFound): the server could not find the requested resource (get orderqueues.orders.example.com payments)
```

### Removing a version safely

To retire a version completely:

1. Make the new version the storage version (`storage: true` on it, `false` on the old one).
2. **Migrate** existing objects: every object must be rewritten so etcd holds it in the new version. Kubernetes 1.37 has a built-in `StorageVersionMigration` API (`storagemigration.k8s.io/v1`) for this; [section 20](#20-a-conversion-webhook) uses it. Without it, a no-op update of every object (`kubectl get oq -A -o json | kubectl replace -f -`) does the same job.
3. Remove the old version from `status.storedVersions` (a status patch on the CRD).
4. Set `served: false` on the old version, wait, then delete it from the CRD.

Skipping step 2 is dangerous: if a version is removed from the CRD while objects are still stored in it, the API server can no longer decode them.

## 10. kubectl explain, discovery and the lifecycle of a CRD

The schema is published in the cluster's OpenAPI v3 document, so `kubectl explain` documents your types exactly like built-in ones. The API server rebuilds that document a few seconds *after* a CRD changes, so right after the `apply` in section 9 `explain` can still show the old schema; the `until` loop below waits for the new one:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ until kubectl explain orderqueue.spec | grep -q "desired state"; do sleep 1; done
$ kubectl explain orderqueue.spec.deadLetter
GROUP:      orders.example.com
KIND:       OrderQueue
VERSION:    v1

FIELD: deadLetter <Object>


DESCRIPTION:
    Where messages go after too many failed deliveries.

FIELDS:
  enabled	<boolean>
    <no description>

  maxDeliveries	<integer>
    <no description>

  targetQueue	<string>
    <no description>
$ kubectl explain orderqueue.spec --recursive
GROUP:      orders.example.com
KIND:       OrderQueue
VERSION:    v1

FIELD: spec <Object>


DESCRIPTION:
    The desired state of the queue.

FIELDS:
  brokerConfig	<Object>
  consumers	<integer>
  deadLetter	<Object>
    enabled	<boolean>
    maxDeliveries	<integer>
    targetQueue	<string>
  description	<string>
  maxLength	<integer>
  queueName	<string> -required-
  retention	<Object>
  routingKeys	<[]string>
  tier	<string>
  enum: standard, premium
```

The same document drives client generators, IDE completion for YAML (with the right schema plug-ins) and `kubeconform`-style offline validation. It is served per group-version. The API server rebuilds the document a few seconds after a CRD changes, so right after an `apply` a new version may not be listed yet; the first command below waits for it:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ timeout 60 bash -c 'until kubectl get --raw /openapi/v3 | grep -q orders.example.com/v1beta1; do sleep 2; done'
$ kubectl get --raw /openapi/v3 | jq -r '.paths | keys[]' | grep orders
apis/orders.example.com/v1
apis/orders.example.com/v1beta1
$ kubectl get --raw /openapi/v3/apis/orders.example.com/v1 | jq -r '.components.schemas | keys[]' | grep -i orderqueue
com.example.orders.v1.OrderQueue
com.example.orders.v1.OrderQueueList
```

Fields without a `description` show `<no description>`: write descriptions, they are the documentation your users will actually read. Note also that the int-or-string `retention` is shown as `<Object>`, and that `explain` does not show defaults; `kubectl get crd orderqueues.orders.example.com -o yaml` shows the full schema.

### Discovery

`kubectl` learns about resources through **discovery**: the API server lists every group, version and resource at `/api` and `/apis`. kubectl caches the result for a few minutes in `~/.kube/cache/discovery`, refreshing it when a resource is not found. This is why a brand-new CRD is usually visible at once, and why `kubectl api-resources` is the quickest way to check names:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get --raw /apis/orders.example.com | jq -c '{name, versions: [.versions[].version], preferred: .preferredVersion.version}'
{"name":"orders.example.com","versions":["v1"],"preferred":"v1"}
$ kubectl api-resources --categories=orders -o wide
NAME          SHORTNAMES   APIVERSION              NAMESPACED   KIND         VERBS                                                        CATEGORIES
orderqueues   oq           orders.example.com/v1   true         OrderQueue   delete,deletecollection,get,list,patch,create,update,watch   orders
```

### The CRD's own status

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get crd orderqueues.orders.example.com -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
NamesAccepted=True NoConflicts
Established=True InitialNamesAccepted
```

`NamesAccepted` turns `False` if a name conflicts with another CRD (for example two operators that both define `certificates` in different groups with the same short name). `Established` means the API is served.

### Deleting a CRD deletes every object of that type

Deleting a CRD is not like deleting a Deployment: the API server deletes **all custom resources of that type in all namespaces**, then removes the endpoint. There is no undo. Watch it happen with a throwaway CRD:

```yaml
# file: crds/notes-crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: notes.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names: {kind: Note, plural: notes, singular: note}
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            text: {type: string}
```

```yaml
# file: notes/remember.yaml
apiVersion: orders.example.com/v1
kind: Note
metadata:
  name: remember
text: "deleting the CRD deletes me"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f crds/notes-crd.yaml -f notes/remember.yaml
customresourcedefinition.apiextensions.k8s.io/notes.orders.example.com created
error: resource mapping not found for name: "remember" namespace: "" from "notes/remember.yaml": no matches for kind "Note" in version "orders.example.com/v1"
ensure CRDs are installed first
$ kubectl wait --for=condition=Established crd/notes.orders.example.com --timeout=60s
customresourcedefinition.apiextensions.k8s.io/notes.orders.example.com condition met
$ kubectl apply -f crds/notes-crd.yaml -f notes/remember.yaml
customresourcedefinition.apiextensions.k8s.io/notes.orders.example.com unchanged
note.orders.example.com/remember created
$ kubectl get notes
NAME       AGE
remember   <any>
$ kubectl delete crd notes.orders.example.com
customresourcedefinition.apiextensions.k8s.io "notes.orders.example.com" deleted
$ kubectl apply -f crds/notes-crd.yaml
customresourcedefinition.apiextensions.k8s.io/notes.orders.example.com created
$ kubectl wait --for=condition=Established crd/notes.orders.example.com --timeout=60s
customresourcedefinition.apiextensions.k8s.io/notes.orders.example.com condition met
$ kubectl get notes
No resources found in default namespace.
$ kubectl delete crd notes.orders.example.com
customresourcedefinition.apiextensions.k8s.io "notes.orders.example.com" deleted
```

The first `apply` created the CRD but failed on the `Note`: `kubectl` looked up the kind before the new API was served. This race is why Helm installs CRDs from a chart's separate `crds/` directory first, and why many projects ship CRDs as a separate manifest or chart: apply CRDs, wait for `Established`, then apply custom resources. After the delete and re-create, the CRD is back but the note is gone. Protect CRDs in production: keep them out of the application's Helm release (Helm never deletes CRDs from `crds/`), restrict `delete` on `customresourcedefinitions` with RBAC, and back up custom resources (Velero, [guide 10](10-production-operations.md)).

Also note that `Note` has no `spec`: a custom resource can have any top-level fields besides `apiVersion`, `kind` and `metadata`. The `spec`/`status` split is a convention (and needed for the status subresource), not a requirement.

## 11. The controller pattern

A **controller** is a loop that watches the desired state (usually `spec`), looks at the actual state of the world, and acts to make them match. It then records what it saw in `status`. Every Kubernetes feature you have used works this way: the Deployment controller, the ReplicaSet controller, the endpoint slice controller, the kubelet, the scheduler. An **operator** is a controller for a custom resource that encodes the knowledge a human operator would have (how to install, upgrade, back up and repair a piece of software).

```text
            ┌──────────── API server ────────────┐
            │  OrderQueue/payments (spec, status)│
            └───▲────────────┬───────────────▲───┘
     list+watch │            │ events        │ create/update/patch
      ┌─────────┴───┐        ▼               │
      │  informer   │  ┌───────────┐   ┌─────┴─────────────────────┐
      │  (cache)    │─►│ work queue│──►│ reconcile(namespace/name) │
      └─────────────┘  │ (keys,    │   │  1. read desired + actual │
                       │  dedup,   │   │     state from the cache  │
                       │  backoff) │   │  2. create/update/delete  │
                       └───────────┘   │  3. write status          │
                             ▲         │  4. requeue or wait       │
                             └─────────┤  on error: retry later    │
                                       └───────────────────────────┘
```

### The building blocks

- **Watch.** Every list in Kubernetes has a `resourceVersion`. A client lists once, then opens a *watch* from that version and receives `ADDED`, `MODIFIED` and `DELETED` events as they happen. If the watch breaks and the version is too old ("410 Gone"), the client lists again.
- **Informer** (client-go) or **reflector + store** (kube-rs). It runs list+watch for one resource type and keeps a **local cache** of all objects, so the controller reads from memory instead of hammering the API server. *Shared* informers let several controllers in one process share one watch per type. Since Kubernetes 1.32 the *watch-list* mode (`sendInitialEvents`) streams the initial list as watch events, which is cheaper for the API server than one huge list.
- **Work queue.** Event handlers do not reconcile directly: they put the object's **key** (`namespace/name`) into a queue. The queue **deduplicates** keys (ten events for one object in a burst cause one reconcile), guarantees that one key is never processed by two workers at once, and applies **rate-limited retries** with exponential backoff when reconcile fails.
- **Reconcile function.** It receives only the key (or the latest cached object), reads the *current* state, and does whatever is needed to converge. It must be **idempotent**: running it twice in a row must do no harm and the second run should change nothing.
- **Watches on owned objects.** A controller that creates Deployments also watches Deployments, maps each event back to the owning custom resource (through owner references), and reconciles the owner. This is how a deleted child is recreated within a second.
- **Resync / requeue.** Even with no events, controllers reconcile everything periodically (or schedule a requeue after a delay) to repair drift that events cannot reveal, such as a change in an external system.

### Level-triggered, not edge-triggered

An **edge-triggered** system reacts to *changes* ("consumers went from 2 to 3, so start one Pod"). A **level-triggered** system reacts to *state* ("there should be 3 Pods; there are 2; start one"). Kubernetes controllers are level-triggered by design:

- events can be lost, merged or delivered twice (a controller restart, a broken watch, deduplication in the queue), so acting on the *difference carried by an event* is fragile;
- the reconcile function therefore ignores what the event said and recomputes from the full current state;
- the consequence is that a controller can be stopped for an hour, restarted, and still converge: it simply compares desired and actual state again.

### Watching events with kubectl

`kubectl get --watch` shows the raw stream a controller receives. `--output-watch-events` prints the event type:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get oq --watch --output-watch-events -o custom-columns=EVENT:.type,NAME:.object.metadata.name,MAX:.object.spec.maxLength > watch.log &
$ timeout 30 bash -c 'until grep -q refunds watch.log; do sleep 0.2; done'
$ kubectl patch oq payments --type=merge -p '{"spec":{"maxLength":6000}}'
orderqueue.orders.example.com/payments patched
$ kubectl delete oq shipping
orderqueue.orders.example.com "shipping" deleted from default namespace
$ kubectl wait --for=delete oq/shipping --timeout=30s
$ timeout 30 bash -c 'until grep -q DELETED watch.log; do sleep 0.2; done'
$ cat watch.log
EVENT   NAME       MAX
ADDED   legacy     5000
ADDED   minimal    1000
ADDED   nulls      1000
ADDED   payments   5000
ADDED   refunds    80000
ADDED   shipping   1000
MODIFIED   payments   6000
DELETED    shipping   1000
```

The `until` loop only waits for the watch to print the initial list. Note the column paths: with `--output-watch-events` each item is a watch event (`{type, object}`), so the columns read `.object.metadata.name`, not `.metadata.name`; with the usual paths every cell would be `<none>`. The watch starts with one `ADDED` event per existing object (the initial list), then streams changes. A controller library hides this stream behind the cache and the queue.

### A controller in a few lines of shell

To see the pattern without any library, here is a toy controller in Bash. For every `OrderQueue` it makes sure that a ConfigMap `<name>-config` holds the queue's settings:

```bash
# file: shell-controller.sh
#!/usr/bin/env bash
# A toy level-triggered controller: OrderQueue <name>  ->  ConfigMap <name>-config
set -u

reconcile() {
  local name=$1 spec
  # 1. Read the CURRENT desired state; the event only told us which object to look at.
  if ! spec=$(kubectl get oq "$name" -o jsonpath='{.spec.maxLength} {.spec.consumers}' 2>/dev/null); then
    echo "reconcile $name: gone, nothing to do"
    return
  fi
  read -r max consumers <<<"$spec"
  # 2. Converge: create-or-update the ConfigMap. Running this twice changes nothing (idempotent).
  kubectl create configmap "$name-config" \
    --from-literal=maxLength="$max" --from-literal=consumers="$consumers" \
    --dry-run=client -o yaml | kubectl apply -f - >/dev/null
  echo "reconcile $name: maxLength=$max consumers=$consumers"
}

# 3. Watch: the initial list, then every change. Each line is one key to reconcile.
kubectl get oq --watch -o name | while read -r key; do
  reconcile "${key#*/}"
done
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ bash shell-controller.sh > controller.log 2>&1 &
$ kubectl wait --for=create configmap/payments-config --timeout=30s
configmap/payments-config condition met
$ kubectl patch oq payments --type=merge -p '{"spec":{"consumers":3}}'
orderqueue.orders.example.com/payments patched
$ timeout 30 bash -c 'until grep -q "payments: .*consumers=3" controller.log; do sleep 0.2; done'
$ sort controller.log | uniq
reconcile legacy: maxLength=5000 consumers=3
reconcile minimal: maxLength=1000 consumers=2
reconcile nulls: maxLength=1000 consumers=1
reconcile payments: maxLength=6000 consumers=3
reconcile payments: maxLength=6000 consumers=4
reconcile refunds: maxLength=80000 consumers=1
$ kubectl get configmap payments-config -o jsonpath='{.data}{"\n"}'
{"consumers":"3","maxLength":"6000"}
```

It works, and it shows the essence: watch, then reconcile by key from the current state. It also shows everything a real controller library adds:

| The toy lacks | Consequence | What libraries do |
|---|---|---|
| A cache | Each reconcile calls the API server | Informers / reflectors keep a local copy |
| A queue | A burst of 50 events runs 50 reconciles, and two can run in parallel for one object in a bigger version | Work queue with deduplication and one worker per key |
| Retries | A failed `kubectl apply` is simply lost until the next event | Rate-limited requeue with backoff |
| Owner references | Deleting the `OrderQueue` leaves the ConfigMap behind | `ownerReferences` plus a watch on owned objects |
| Watch of the children | Deleting the ConfigMap is not repaired until the queue changes | `.owns()` / `Owns()` |
| Resync | Drift is never noticed | Periodic requeue |
| Leader election | Two copies would fight | A `Lease` lock ([section 13](#13-status-conditions-and-leader-election)) |

## 12. Owner references, garbage collection and finalizers by hand

### Owner references and the garbage collector

An object can list its **owners** in `metadata.ownerReferences`. When every owner is gone, the **garbage collector** in kube-controller-manager deletes the object. This is how deleting a Deployment removes its ReplicaSets and Pods, and how an operator gets cleanup of its children for free.

An owner reference holds the owner's `apiVersion`, `kind`, `name` and **`uid`** (the uid makes it point to *this* object, not a future object with the same name). `controller: true` marks the one managing controller (at most one per object). `blockOwnerDeletion: true` makes a *foreground* deletion of the owner wait for this child.

Give the toy controller's ConfigMap an owner by hand:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ OWNER_UID=$(kubectl get oq payments -o jsonpath='{.metadata.uid}'); kubectl patch configmap payments-config --type=merge -p "{\"metadata\":{\"ownerReferences\":[{\"apiVersion\":\"orders.example.com/v1\",\"kind\":\"OrderQueue\",\"name\":\"payments\",\"uid\":\"$OWNER_UID\",\"controller\":true,\"blockOwnerDeletion\":true}]}}"
configmap/payments-config patched
$ kubectl get configmap payments-config -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name} controller={.metadata.ownerReferences[0].controller}{"\n"}'
OrderQueue/payments controller=true
```

Three deletion modes decide what happens to the children (`kubectl delete --cascade=...`, or `propagationPolicy` in the API):

| Mode | `kubectl` | What happens |
|---|---|---|
| Background (default) | `--cascade=background` | The owner is deleted at once; the garbage collector deletes the children afterwards |
| Foreground | `--cascade=foreground` | The owner gets a `foregroundDeletion` finalizer and stays (with a `deletionTimestamp`) until all children with `blockOwnerDeletion: true` are gone |
| Orphan | `--cascade=orphan` | The owner is deleted; children stay and lose the owner reference |

The toy controller is no longer running (it ran in the background of the earlier block; in a terminal you would stop it with Ctrl+C), so it will not recreate anything. It left a ConfigMap for every queue; give `minimal-config` an owner too, then try orphan and background deletion:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ OWNER_UID=$(kubectl get oq minimal -o jsonpath='{.metadata.uid}'); kubectl patch configmap minimal-config --type=merge -p "{\"metadata\":{\"ownerReferences\":[{\"apiVersion\":\"orders.example.com/v1\",\"kind\":\"OrderQueue\",\"name\":\"minimal\",\"uid\":\"$OWNER_UID\"}]}}"
configmap/minimal-config patched
$ kubectl delete oq minimal --cascade=orphan
orderqueue.orders.example.com "minimal" deleted from default namespace
$ kubectl get configmap minimal-config -o jsonpath='{.metadata.name} owners={.metadata.ownerReferences}{"\n"}'
minimal-config owners=
$ kubectl delete oq payments
orderqueue.orders.example.com "payments" deleted from default namespace
$ kubectl wait --for=delete configmap/payments-config --timeout=60s
```

With `--cascade=orphan`, `minimal-config` survived and its owner reference was removed. With the default background deletion, the garbage collector removed `payments-config` a moment after its owner.

Rules that bite:

- **Namespaces.** A namespaced object can be owned only by an object in the *same* namespace, or by a cluster-scoped object. A cluster-scoped object cannot be owned by a namespaced one. Invalid references are ignored, and the garbage collector reports an `OwnerRefInvalidNamespace` event.
- **The uid matters.** Recreating an owner with the same name gives it a new uid; children pointing to the old uid are garbage. Never copy owner references between clusters (Velero and similar tools handle this).
- **Owner references are not a cross-cluster or external mechanism.** For a cloud load balancer, a DNS record or a database user, use a finalizer.

### Finalizers

A **finalizer** is a string in `metadata.finalizers`. While the list is not empty, a delete does not remove the object: the API server only sets `metadata.deletionTimestamp` (the object is "terminating"). Whoever put the finalizer there (a controller) notices the timestamp, performs the cleanup (delete the cloud resource, deregister, flush data) and then removes its finalizer. When the list is empty, the object disappears.

Watch the mechanism by playing the controller by hand:

```yaml
# file: queues/audit.yaml
apiVersion: orders.example.com/v1
kind: OrderQueue
metadata:
  name: audit
  finalizers:
    - orders.example.com/drain-queue
spec:
  queueName: audit
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f queues/audit.yaml
orderqueue.orders.example.com/audit created
$ kubectl delete oq audit --wait=false
orderqueue.orders.example.com "audit" deleted from default namespace
$ kubectl get oq audit -o jsonpath='deletionTimestamp={.metadata.deletionTimestamp} finalizers={.metadata.finalizers}{"\n"}'
deletionTimestamp=<any> finalizers=["orders.example.com/drain-queue"]
$ kubectl patch oq audit --type=merge -p '{"metadata":{"finalizers":["orders.example.com/another"]}}'
The OrderQueue "audit" is invalid: metadata.finalizers: Forbidden: no new finalizers can be added if the object is being deleted, found new finalizers []string{"orders.example.com/another"}
$ kubectl patch oq audit --type=json -p '[{"op":"remove","path":"/metadata/finalizers/0"}]'
orderqueue.orders.example.com/audit patched
$ kubectl wait --for=delete oq/audit --timeout=30s
```

The object stayed, terminating, until the finalizer was removed. Once deletion has started, the API server refuses to **add** new finalizers (the second command), but removing them is allowed. Rules for finalizers:

- Use a name with your domain (`orders.example.com/drain-queue`). Built-in ones look like `kubernetes.io/pv-protection` or `foregroundDeletion`.
- The controller must add the finalizer **before** it creates anything that needs cleanup, otherwise a fast delete can skip the cleanup.
- Cleanup must be idempotent and must tolerate "nothing to clean up".
- If the controller is uninstalled, objects with its finalizer **hang forever** in `Terminating`, and so does their namespace. The emergency fix is to remove the finalizer by hand (the patch above), accepting that the cleanup did not happen. Uninstall operators only after their custom resources are deleted.
- Use the JSON patch `remove` with an index carefully: if several controllers edit the list concurrently, the index can point at someone else's finalizer. Controllers add a `test` operation before the `remove` (kube-rs does exactly that, as [section 14](#14-an-operator-in-rust-with-kube-rs) shows).

## 13. Status conditions and leader election

### Conditions

`status.conditions` is the standard way to report state. Each condition is an object with:

| Field | Meaning |
|---|---|
| `type` | CamelCase name of the aspect: `Ready`, `Available`, `Progressing`, `Degraded` |
| `status` | `"True"`, `"False"` or `"Unknown"` (strings, not booleans) |
| `reason` | CamelCase machine-readable cause: `AllReplicasReady`, `ImagePullFailed` |
| `message` | Human-readable detail |
| `lastTransitionTime` | When `status` last *changed* (not when it was last checked) |
| `observedGeneration` | The `metadata.generation` the condition was computed from |

Guidelines from the Kubernetes API conventions: prefer conditions to a single `phase` enum (phases cannot express "ready but degraded"); give conditions a consistent polarity (for `Ready`, `True` is good); keep the list as a map keyed by `type` (`x-kubernetes-list-type: map`, as in the CRD above) so server-side apply merges it per condition; update `lastTransitionTime` only on a real change. `kubectl wait` understands conditions on any resource, including yours:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl patch oq refunds --subresource=status --type=merge -p '{"status":{"phase":"Ready","observedGeneration":2,"conditions":[{"type":"Ready","status":"True","reason":"BrokerQueueCreated","message":"queue exists on the broker","lastTransitionTime":"2026-12-01T10:00:00Z","observedGeneration":2}]}}'
orderqueue.orders.example.com/refunds patched
$ kubectl wait --for=condition=Ready oq/refunds --timeout=10s
orderqueue.orders.example.com/refunds condition met
$ kubectl wait --for=jsonpath='{.status.phase}'=Ready oq/refunds --timeout=10s
orderqueue.orders.example.com/refunds condition met
```

### Leader election

For availability you run two or three replicas of a controller, but only **one** may act at a time, or they would fight over the same objects. Controllers elect a leader with a **Lease** object (`coordination.k8s.io/v1`): the replica that manages to write its identity into `spec.holderIdentity` is the leader, and it must renew `spec.renewTime` before `spec.leaseDurationSeconds` expire. If it stops renewing (crash, network partition), another replica takes over when the lease expires. The control plane itself works this way:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get lease -n kube-system kube-controller-manager kube-scheduler -o custom-columns=NAME:.metadata.name,HOLDER:.spec.holderIdentity,DURATION:.spec.leaseDurationSeconds
NAME                      HOLDER                                                   DURATION
kube-controller-manager   g09-control-plane_<any>
kube-scheduler            g09-control-plane_<any>
```

Properties to understand:

- Leader election **reduces** but does not eliminate overlap: a paused old leader can still write for a moment after losing the lease. Reconcile functions must therefore be idempotent and use optimistic concurrency (`resourceVersion`) or server-side apply, so the damage of a brief overlap is nil.
- A new leader starts with an empty cache and must list and watch everything first; failover takes the lease duration plus the cache sync time.
- client-go has `leaderelection`, controller-runtime has `LeaderElection: true`, and in Rust the `kube-lease-manager` crate (used in [section 14](#14-an-operator-in-rust-with-kube-rs)) or `kube-leader-election` provide it.
- Kubernetes 1.37 also has **coordinated leader election** (`CoordinatedLeaderElection`, beta and disabled by default), where the API server picks leaders for control-plane components during upgrades; it does not change how you write operators.

## 14. An operator in Rust with kube-rs

This section builds a real operator: **StaticSite**. A user declares a site (a title, some HTML, a replica count) and the operator runs it:

```text
StaticSite/storefront ──owns──► ConfigMap storefront-content  (index.html)
   (spec: title,        ──owns──► Deployment storefront        (nginx, mounts the ConfigMap)
    content, replicas,  ──owns──► Service storefront           (port 80)
    image)              ──registers in──► ConfigMap staticsite-directory (shared, not owned)
   status: replicas, readyReplicas, url, conditions[Ready], observedGeneration
```

It uses every idea from sections 11 to 13: a controller with a cache and a work queue, watches on owned objects (self-healing), server-side apply (idempotent writes), owner references (automatic cleanup of children), a finalizer (cleanup of the shared directory entry, which owner references cannot handle), status with a `Ready` condition and `observedGeneration`, Kubernetes events, and leader election.

**kube-rs** (the `kube` crate) is the Kubernetes client and controller runtime for Rust, a CNCF sandbox project. Its parts map one to one to the Go world:

| kube-rs | Go equivalent | Role |
|---|---|---|
| `kube::Client`, `kube::Api<K>` | client-go clientset | Typed REST calls: `get`, `list`, `create`, `patch`, `delete`, `watch` |
| `kube::runtime::watcher` | client-go reflector / ListWatch | A resilient stream of watch events with relists |
| `kube::runtime::reflector::Store` | informer cache / indexer | In-memory cache filled by a watcher |
| `kube::runtime::Controller` | controller-runtime `Controller` + work queue | Watches, deduplicated scheduling, concurrency, retries |
| `kube::runtime::finalizer` | controller-runtime finalizer helpers | Add/remove a finalizer around apply/cleanup |
| `kube::runtime::events::Recorder` | `record.EventRecorder` | Publishes `events.k8s.io/v1` events |
| `#[derive(CustomResource)]` | Kubebuilder markers + controller-gen | Generates the Rust type and the CRD from a struct |
| `k8s-openapi` | `k8s.io/api` | Rust types for every built-in kind, per Kubernetes version |

### The project

```toml
# file: staticsite-operator/Cargo.toml
[package]
name = "staticsite-operator"
version = "0.1.0"
edition = "2024"

[dependencies]
kube = { version = "=5.3.0", features = ["runtime", "derive"] }
k8s-openapi = { version = "=0.29.0", features = ["v1_37", "schemars"] }
kube-lease-manager = "=0.13.2"
schemars = "=1.2.3"
serde = { version = "=1.0.230", features = ["derive"] }
serde_json = "=1.0.157"
serde-saphyr = "=2.2.0"
tokio = { version = "=1.54.1", features = ["macros", "rt-multi-thread"] }
futures = "=0.3.34"
thiserror = "=2.0.21"
tracing = "=0.1.44"
tracing-subscriber = { version = "=0.3.23", features = ["env-filter"] }
```

- `kube` with `runtime` (controller, watcher, finalizer, events) and `derive` (the `CustomResource` and `KubeSchema` derives). Its default features add the HTTP client with rustls.
- `k8s-openapi` with exactly one version feature, `v1_37`, matching the cluster; `schemars` lets k8s-openapi types (like `Condition`) appear in our schema.
- `kube-lease-manager` for leader election, `serde-saphyr` to print the CRD as YAML, `tracing` for logs.
- kube and k8s-openapi must be upgraded together: kube 5.x requires k8s-openapi 0.29.

### The custom resource type

```rust
// file: staticsite-operator/src/crd.rs
use k8s_openapi::apimachinery::pkg::apis::meta::v1::Condition;
use kube::{CustomResource, KubeSchema};
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

/// A static website served by nginx. The operator creates a ConfigMap,
/// a Deployment and a Service for every StaticSite.
#[derive(CustomResource, KubeSchema, Serialize, Deserialize, Clone, Debug)]
#[kube(
    group = "guides.example.com",
    version = "v1",
    kind = "StaticSite",
    namespaced,
    doc = "A static website served by nginx",
    shortname = "site",
    category = "guides",
    status = "StaticSiteStatus",
    printcolumn(name = "Replicas", type_ = "integer", json_path = ".spec.replicas"),
    printcolumn(name = "Ready", type_ = "integer", json_path = ".status.readyReplicas"),
    printcolumn(name = "Status", type_ = "string", json_path = ".status.conditions[?(@.type==\"Ready\")].status"),
    printcolumn(name = "URL", type_ = "string", json_path = ".status.url"),
    printcolumn(name = "Age", type_ = "date", json_path = ".metadata.creationTimestamp"),
    scale(
        spec_replicas_path = ".spec.replicas",
        status_replicas_path = ".status.replicas",
        label_selector_path = ".status.selector"
    )
)]
#[serde(rename_all = "camelCase")]
pub struct StaticSiteSpec {
    /// The page title.
    #[x_kube(validation = Rule::new("size(self) <= 60").message("title must be at most 60 characters"))]
    pub title: String,
    /// The HTML body of index.html.
    pub content: String,
    /// Number of nginx Pods.
    #[serde(default = "default_replicas")]
    #[schemars(range(min = 0, max = 10))]
    pub replicas: i32,
    /// The nginx image to run.
    #[serde(default = "default_image")]
    pub image: String,
}

fn default_replicas() -> i32 {
    1
}

fn default_image() -> String {
    "nginx:1.30-alpine".to_string()
}

/// What the operator observed. Only the operator writes it.
#[derive(Serialize, Deserialize, Clone, Debug, Default, JsonSchema)]
#[serde(rename_all = "camelCase")]
pub struct StaticSiteStatus {
    /// Pods created by the Deployment (used by the scale subresource).
    pub replicas: i32,
    /// Pods that pass their readiness probe.
    pub ready_replicas: i32,
    /// Label selector of the Pods, as a string (used by the scale subresource).
    pub selector: String,
    /// In-cluster URL of the site.
    pub url: String,
    /// The .metadata.generation this status was computed from.
    pub observed_generation: i64,
    /// Standard Kubernetes conditions (Ready).
    #[serde(default)]
    pub conditions: Vec<Condition>,
}
```

What the derive does:

- `#[derive(CustomResource)]` on `StaticSiteSpec` generates a new struct **`StaticSite`** with `metadata`, `spec` and `status` fields, implements `kube::Resource` for it (so `Api<StaticSite>` works), and adds `StaticSite::crd()`, which builds the whole `CustomResourceDefinition`.
- `#[kube(...)]` sets the group, version, kind, scope, short name, category, printer columns and the `scale` subresource. `status = "StaticSiteStatus"` adds the `status` field and enables the status subresource.
- The OpenAPI schema comes from the Rust types through `schemars`: `String` → `type: string`, `i32` → `integer` with `format: int32`, doc comments → `description`, `#[serde(default = ...)]` → `default`, `#[schemars(range(...))]` → `minimum`/`maximum`, and `Vec<Condition>` reuses the official Condition schema.
- `KubeSchema` (instead of the usual `JsonSchema` derive) adds support for CEL rules: `#[x_kube(validation = Rule::new(...).message(...))]` becomes an `x-kubernetes-validations` entry.
- `#[serde(rename_all = "camelCase")]` makes the JSON names follow Kubernetes conventions (`readyReplicas`, not `ready_replicas`).

### The controller

```rust
// file: staticsite-operator/src/main.rs
mod crd;

use crate::crd::{StaticSite, StaticSiteStatus};
use futures::StreamExt;
use k8s_openapi::{
    api::{
        apps::v1::Deployment,
        core::v1::{ConfigMap, Service},
    },
    apimachinery::pkg::apis::meta::v1::{Condition, Time},
    jiff::Timestamp,
};
use kube::{
    Client, CustomResourceExt, Resource, ResourceExt,
    api::{Api, Patch, PatchParams},
    runtime::{
        controller::{Action, Controller},
        events::{Event as KEvent, EventType, Recorder, Reporter},
        finalizer::{Event as Finalizer, finalizer},
        watcher,
    },
};
use kube_lease_manager::LeaseManagerBuilder;
use serde_json::json;
use std::{
    collections::BTreeMap,
    hash::{DefaultHasher, Hash, Hasher},
    sync::Arc,
    time::Duration,
};
use tracing::{error, info, warn};

const MANAGER: &str = "staticsite-operator"; // field manager, event reporter, lease name
const FINALIZER: &str = "guides.example.com/directory-cleanup";
const DIRECTORY: &str = "staticsite-directory"; // a shared ConfigMap the sites register in

#[derive(Debug, thiserror::Error)]
enum Error {
    #[error("Kubernetes API error: {0}")]
    Kube(#[from] kube::Error),
    #[error("finalizer error: {0}")]
    Finalizer(#[source] Box<kube::runtime::finalizer::Error<Error>>),
    #[error("object has no namespace")]
    NoNamespace,
}

/// Shared state handed to every reconcile call.
struct Ctx {
    client: Client,
    recorder: Recorder,
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // `staticsite-operator crd` prints the CustomResourceDefinition as YAML.
    if std::env::args().nth(1).as_deref() == Some("crd") {
        print!("{}", serde_saphyr::to_string(&StaticSite::crd())?);
        return Ok(());
    }
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env().unwrap_or_else(|_| "info".into()),
        )
        .with_target(false)
        .with_ansi(false)
        .init();

    // Kubeconfig on a laptop, the ServiceAccount token inside a Pod.
    let client = Client::try_default().await?;

    // Leader election: only the replica holding the Lease runs the controller.
    let namespace = std::env::var("POD_NAMESPACE").unwrap_or_else(|_| "default".into());
    let identity = std::env::var("POD_NAME").unwrap_or_else(|_| "local".into());
    let lease = LeaseManagerBuilder::new(client.clone(), MANAGER)
        .with_namespace(&namespace)
        .with_identity(&identity)
        .with_duration(15)
        .with_grace(5)
        .build()
        .await?;
    let (mut leader, _lease_task) = lease.watch().await;
    info!(%identity, "waiting for leadership");
    while !*leader.borrow_and_update() {
        leader.changed().await?;
    }
    info!(%identity, "became leader, starting controller");

    let reporter = Reporter { controller: MANAGER.into(), instance: Some(identity.clone()) };
    let ctx = Arc::new(Ctx { client: client.clone(), recorder: Recorder::new(client.clone(), reporter) });

    let controller = Controller::new(Api::<StaticSite>::all(client.clone()), watcher::Config::default())
        .owns(Api::<Deployment>::all(client.clone()), watcher::Config::default())
        .owns(Api::<Service>::all(client.clone()), watcher::Config::default())
        .owns(Api::<ConfigMap>::all(client.clone()), watcher::Config::default())
        .shutdown_on_signal()
        .run(reconcile, error_policy, ctx)
        .for_each(|res| async move {
            match res {
                Ok((obj, _action)) => info!(site = %obj.name, ns = ?obj.namespace, "reconciled"),
                Err(e) => warn!("reconcile failed: {e}"),
            }
        });

    tokio::select! {
        _ = controller => info!("controller stopped"),
        _ = async { while leader.changed().await.is_ok() && *leader.borrow() {} } => {
            error!("lost leadership, exiting");
            std::process::exit(1);
        }
    }
    Ok(())
}

/// Called for every change of a StaticSite or of an object it owns,
/// and again after the requeue delay. It must be idempotent.
async fn reconcile(site: Arc<StaticSite>, ctx: Arc<Ctx>) -> Result<Action, Error> {
    let ns = site.namespace().ok_or(Error::NoNamespace)?;
    let sites: Api<StaticSite> = Api::namespaced(ctx.client.clone(), &ns);
    finalizer(&sites, FINALIZER, site, |event| async {
        match event {
            Finalizer::Apply(site) => apply(site, &ctx).await,
            Finalizer::Cleanup(site) => cleanup(site, &ctx).await,
        }
    })
    .await
    .map_err(|e| Error::Finalizer(Box::new(e)))
}

/// Called when reconcile returns an error: log it and retry later.
fn error_policy(site: Arc<StaticSite>, error: &Error, _ctx: Arc<Ctx>) -> Action {
    warn!(site = %site.name_any(), "reconcile error: {error}");
    Action::requeue(Duration::from_secs(5))
}

fn labels(site: &StaticSite) -> BTreeMap<String, String> {
    BTreeMap::from([
        ("app.kubernetes.io/name".to_string(), "staticsite".to_string()),
        ("app.kubernetes.io/instance".to_string(), site.name_any()),
        ("app.kubernetes.io/managed-by".to_string(), MANAGER.to_string()),
    ])
}

async fn apply(site: Arc<StaticSite>, ctx: &Ctx) -> Result<Action, Error> {
    let name = site.name_any();
    let ns = site.namespace().ok_or(Error::NoNamespace)?;
    let owner = site.controller_owner_ref(&()).unwrap(); // has name and uid: it came from the API
    let labels = labels(&site);
    let ssa = PatchParams::apply(MANAGER).force(); // server-side apply, we own these fields

    // 1. ConfigMap with the page.
    let html = format!(
        "<!doctype html>\n<html><head><title>{}</title></head>\n<body>{}</body></html>\n",
        site.spec.title, site.spec.content
    );
    let mut hasher = DefaultHasher::new();
    html.hash(&mut hasher);
    let content_hash = format!("{:016x}", hasher.finish());
    let cm = json!({
        "apiVersion": "v1", "kind": "ConfigMap",
        "metadata": { "name": format!("{name}-content"), "labels": labels, "ownerReferences": [owner] },
        "data": { "index.html": html },
    });
    let cms: Api<ConfigMap> = Api::namespaced(ctx.client.clone(), &ns);
    cms.patch(&format!("{name}-content"), &ssa, &Patch::Apply(&cm)).await?;

    // 2. Deployment running nginx with the ConfigMap mounted as the web root.
    let deployments: Api<Deployment> = Api::namespaced(ctx.client.clone(), &ns);
    let existed = deployments.get_opt(&name).await?.is_some();
    let deployment = json!({
        "apiVersion": "apps/v1", "kind": "Deployment",
        "metadata": { "name": name, "labels": labels, "ownerReferences": [owner] },
        "spec": {
            "replicas": site.spec.replicas,
            "selector": { "matchLabels": labels },
            "template": {
                "metadata": {
                    "labels": labels,
                    // a new hash changes the Pod template, so a content change rolls the Pods
                    "annotations": { "guides.example.com/content-hash": content_hash },
                },
                "spec": {
                    "containers": [{
                        "name": "nginx",
                        "image": site.spec.image,
                        "ports": [{ "containerPort": 80, "name": "http" }],
                        "readinessProbe": { "httpGet": { "path": "/", "port": "http" }, "periodSeconds": 2 },
                        "volumeMounts": [{ "name": "content", "mountPath": "/usr/share/nginx/html" }],
                    }],
                    "volumes": [{ "name": "content", "configMap": { "name": format!("{name}-content") } }],
                },
            },
        },
    });
    let deployment = deployments.patch(&name, &ssa, &Patch::Apply(&deployment)).await?;
    if !existed {
        publish(ctx, &site, EventType::Normal, "DeploymentCreated", format!("Created Deployment {name}")).await;
    }

    // 3. Service in front of the Pods.
    let service = json!({
        "apiVersion": "v1", "kind": "Service",
        "metadata": { "name": name, "labels": labels, "ownerReferences": [owner] },
        "spec": { "selector": labels, "ports": [{ "name": "http", "port": 80, "targetPort": "http" }] },
    });
    let services: Api<Service> = Api::namespaced(ctx.client.clone(), &ns);
    services.patch(&name, &ssa, &Patch::Apply(&service)).await?;

    // 4. Register the site in the shared directory (not owned: the finalizer cleans it up).
    let url = format!("http://{name}.{ns}.svc.cluster.local/");
    let entry = json!({
        "apiVersion": "v1", "kind": "ConfigMap",
        "metadata": { "name": DIRECTORY },
        "data": { name.clone(): url },
    });
    // one field manager per site, so each site owns only its own key
    let directory_ssa = PatchParams::apply(&format!("{MANAGER}-{name}")).force();
    cms.patch(DIRECTORY, &directory_ssa, &Patch::Apply(&entry)).await?;

    // 5. Status: what we observed, with a Ready condition.
    let dstatus = deployment.status.unwrap_or_default();
    let ready_replicas = dstatus.ready_replicas.unwrap_or(0);
    let ready = ready_replicas >= site.spec.replicas;
    let (status, reason, message) = if ready {
        ("True", "AllReplicasReady", format!("{ready_replicas}/{} replicas ready", site.spec.replicas))
    } else {
        ("False", "ReplicasNotReady", format!("{ready_replicas}/{} replicas ready", site.spec.replicas))
    };
    let old = site.status.clone().unwrap_or_default();
    let old_ready = old.conditions.iter().find(|c| c.type_ == "Ready");
    // lastTransitionTime changes only when the condition's status changes
    let transition = match old_ready {
        Some(c) if c.status == status => c.last_transition_time.clone(),
        _ => Time(Timestamp::now()),
    };
    let new_status = StaticSiteStatus {
        replicas: dstatus.replicas.unwrap_or(0),
        ready_replicas,
        selector: labels.iter().map(|(k, v)| format!("{k}={v}")).collect::<Vec<_>>().join(","),
        url: format!("http://{name}.{ns}.svc.cluster.local/"),
        observed_generation: site.metadata.generation.unwrap_or(0),
        conditions: vec![Condition {
            type_: "Ready".into(),
            status: status.into(),
            reason: reason.into(),
            message: message.clone(),
            last_transition_time: transition,
            observed_generation: site.metadata.generation,
        }],
    };
    if old_ready.map(|c| c.status.as_str()) != Some(status) && ready {
        publish(ctx, &site, EventType::Normal, "SiteReady", message).await;
    }
    let sites: Api<StaticSite> = Api::namespaced(ctx.client.clone(), &ns);
    sites
        .patch_status(&name, &PatchParams::default(), &Patch::Merge(json!({ "status": new_status })))
        .await?;

    // Level-triggered safety net: look again in 5 minutes even if nothing changes.
    Ok(Action::requeue(Duration::from_secs(300)))
}

/// Runs while the StaticSite is being deleted, before the finalizer is removed.
async fn cleanup(site: Arc<StaticSite>, ctx: &Ctx) -> Result<Action, Error> {
    let name = site.name_any();
    let ns = site.namespace().ok_or(Error::NoNamespace)?;
    let cms: Api<ConfigMap> = Api::namespaced(ctx.client.clone(), &ns);
    // Applying an empty object with the site's field manager releases (removes) its key.
    let empty = json!({ "apiVersion": "v1", "kind": "ConfigMap", "metadata": { "name": DIRECTORY } });
    let directory_ssa = PatchParams::apply(&format!("{MANAGER}-{name}")).force();
    match cms.patch(DIRECTORY, &directory_ssa, &Patch::Apply(&empty)).await {
        Ok(_) => {}
        Err(kube::Error::Api(e)) if e.code == 404 => {} // already gone: fine, cleanup is idempotent
        Err(e) => return Err(e.into()),
    }
    info!(site = %name, "removed from {DIRECTORY}");
    publish(ctx, &site, EventType::Normal, "DirectoryEntryRemoved", format!("Removed {name} from {DIRECTORY}")).await;
    // Deployment, Service and ConfigMap are deleted by the garbage collector (owner references).
    Ok(Action::await_change())
}

async fn publish(ctx: &Ctx, site: &StaticSite, type_: EventType, reason: &str, note: String) {
    let event = KEvent { type_, reason: reason.into(), note: Some(note), action: "Reconcile".into(), secondary: None };
    if let Err(e) = ctx.recorder.publish(&event, &site.object_ref(&())).await {
        warn!("failed to publish event: {e}");
    }
}
```

How it fits together:

- **`main`** creates a `Client` with `Client::try_default()`, which reads `KUBECONFIG`/`~/.kube/config` on a laptop and the mounted ServiceAccount token inside a Pod. It then waits to become leader, and builds a `Controller`:
  - `Controller::new(Api::<StaticSite>::all(...), watcher::Config::default())` watches all StaticSites in all namespaces and caches them;
  - each `.owns(Api::<Deployment>::all(...), ...)` adds a watch on a child type; an event on a child is mapped through its **controller owner reference** to the owning StaticSite, which is then reconciled. This is what makes the operator self-healing;
  - `.run(reconcile, error_policy, ctx)` starts the work queue. The stream it returns yields one result per reconcile; `for_each` logs them.
  - `.shutdown_on_signal()` stops cleanly on SIGTERM/Ctrl+C, finishing reconciles in progress.
- **`reconcile`** wraps the real work in `kube::runtime::finalizer::finalizer`. That helper adds the finalizer `guides.example.com/directory-cleanup` before the first `Apply`, calls `Event::Apply` while the object lives, calls `Event::Cleanup` when it has a `deletionTimestamp`, and removes the finalizer only if cleanup succeeded (using a JSON patch with a `test` operation, as recommended in [section 12](#12-owner-references-garbage-collection-and-finalizers-by-hand)).
- **`apply`** is idempotent because every write is a **server-side apply** (`Patch::Apply` with `PatchParams::apply(MANAGER).force()`): it sends the *complete desired* object, and the API server merges it, recording `staticsite-operator` as the owner of those fields. Running it twice changes nothing; a field changed by someone else (for example `spec.replicas` of the Deployment) is set back, because `force()` takes ownership back. The Deployment, Service and ConfigMap carry `ownerReferences` built by `controller_owner_ref`, so the garbage collector deletes them with the StaticSite.
- The **directory entry** shows why finalizers exist: `staticsite-directory` is shared by all sites and must not be deleted with any one of them, so no owner reference can clean it. Each site writes only its own key, with its own field manager (`staticsite-operator-<name>`); applying an object without that key in `cleanup` releases and removes exactly that key.
- The **status** is written through the status subresource (`patch_status`), with `observedGeneration` and a `Ready` condition whose `lastTransitionTime` changes only when the status flips.
- **Events** go through `Recorder::publish`, which creates `events.k8s.io/v1` Events (and aggregates repeats into a series), visible with `kubectl events` and `kubectl describe`.
- **`error_policy`** decides what to do when reconcile fails: here, log and retry in 5 seconds. A production operator usually uses exponential backoff per object.
- `Action::requeue(Duration::from_secs(300))` reconciles every site again after five minutes even without events, the level-triggered safety net. `Action::await_change()` waits for the next event only.

### Generating and installing the CRD

The CRD is generated from the Rust types, so the code and the schema cannot drift apart. The binary prints it when called with `crd`:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo build -q
$ cargo run -q -- crd > staticsite-crd.yaml
$ head -32 staticsite-crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: staticsites.guides.example.com
spec:
  group: guides.example.com
  names:
    categories:
    - guides
    kind: StaticSite
    plural: staticsites
    shortNames:
    - site
    singular: staticsite
  scope: Namespaced
  versions:
  - additionalPrinterColumns:
    - jsonPath: .spec.replicas
      name: Replicas
      type: integer
    - jsonPath: .status.readyReplicas
      name: Ready
      type: integer
    - jsonPath: .status.conditions[?(@.type=="Ready")].status
      name: Status
      type: string
    - jsonPath: .status.url
      name: URL
      type: string
    - jsonPath: .metadata.creationTimestamp
      name: Age
      type: date
$ grep -B2 -A12 "^      openAPIV3Schema" staticsite-crd.yaml | sed -n '1,4p'
    name: v1
    schema:
      openAPIV3Schema:
        description: A static website served by nginx
$ sed -n '/^    subresources:/,$p' staticsite-crd.yaml
    subresources:
      scale:
        labelSelectorPath: .status.selector
        specReplicasPath: .spec.replicas
        statusReplicasPath: .status.replicas
      status: {}
$ kubectl apply -f staticsite-crd.yaml
customresourcedefinition.apiextensions.k8s.io/staticsites.guides.example.com created
$ kubectl wait --for=condition=Established crd/staticsites.guides.example.com --timeout=60s
customresourcedefinition.apiextensions.k8s.io/staticsites.guides.example.com condition met
$ timeout 60 bash -c 'until kubectl get site >/dev/null 2>&1; do sleep 1; done'
```

In a real project, generate the YAML in CI (or a `build.rs`) and commit it, so it can be reviewed and installed by Helm or GitOps before the operator starts. Some operators apply their own CRD at startup instead; that needs RBAC on `customresourcedefinitions`, a cluster-wide power most platform teams prefer not to give to an application.

## 15. Running the operator from your laptop

During development the operator runs **outside** the cluster, as a normal process using your kubeconfig. There is no image to build and the logs are in your terminal. Everything it does goes through the API server, exactly as when it runs in a Pod.

A site to serve:

```yaml
# file: sites/storefront.yaml
apiVersion: guides.example.com/v1
kind: StaticSite
metadata:
  name: storefront
spec:
  title: Orders storefront
  content: "<h1>Welcome to the orders storefront</h1>"
  replicas: 2
```

In this guide each block starts the operator in the background with `cargo run -q ... &`, and it stops when the block ends. In your own terminal, start it once with `cargo run` in a second terminal and leave it running.

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ kubectl apply -f ../sites/storefront.yaml
staticsite.guides.example.com/storefront created
$ kubectl wait --for=condition=Ready staticsite/storefront --timeout=120s
staticsite.guides.example.com/storefront condition met
$ kubectl get staticsites
NAME         REPLICAS   READY   STATUS   URL                                            AGE
storefront   2          2       True     http://storefront.default.svc.cluster.local/   <any>
$ kubectl get deployment,service,configmap -l app.kubernetes.io/instance=storefront -o name
deployment.apps/storefront
service/storefront
configmap/storefront-content
$ kubectl get configmap staticsite-directory -o jsonpath='{.data}{"\n"}'
{"storefront":"http://storefront.default.svc.cluster.local/"}
$ kubectl get staticsite storefront -o jsonpath='{.metadata.finalizers}{"\n"}'
["guides.example.com/directory-cleanup"]
$ kubectl get deployment storefront -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name} controller={.metadata.ownerReferences[0].controller}{"\n"}'
StaticSite/storefront controller=true
$ kubectl port-forward service/storefront 54090:80 > /dev/null 2>&1 &
$ curl -s http://127.0.0.1:54090/
<!doctype html>
<html><head><title>Orders storefront</title></head>
<body><h1>Welcome to the orders storefront</h1></body></html>
$ grep -E "became leader|reconciled" operator.log | head -2
<any>  INFO became leader, starting controller identity=local
<any>  INFO reconciled site=storefront ns=Some("default")
```

The site is up, served by two nginx Pods behind a Service, and the StaticSite reports `Ready` with `2/2` ready replicas. The finalizer was added before anything else, and the Deployment has a controller owner reference to the StaticSite.

The status and the events tell the story of the reconciliation:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get staticsite storefront -o jsonpath='{.status}' | jq 'del(.conditions[0].lastTransitionTime)'
{
  "conditions": [
    {
      "message": "2/2 replicas ready",
      "observedGeneration": 1,
      "reason": "AllReplicasReady",
      "status": "True",
      "type": "Ready"
    }
  ],
  "observedGeneration": 1,
  "readyReplicas": 2,
  "replicas": 2,
  "selector": "app.kubernetes.io/instance=storefront,app.kubernetes.io/managed-by=staticsite-operator,app.kubernetes.io/name=staticsite",
  "url": "http://storefront.default.svc.cluster.local/"
}
$ kubectl get events.events.k8s.io --field-selector regarding.kind=StaticSite,regarding.name=storefront --sort-by=.metadata.creationTimestamp -o custom-columns=TYPE:.type,REASON:.reason,FROM:.reportingController,MESSAGE:.note
TYPE     REASON              FROM                  MESSAGE
Normal   DeploymentCreated   staticsite-operator   Created Deployment storefront
Normal   SiteReady           staticsite-operator   2/2 replicas ready
```

### Self-healing

The operator watches the objects it owns. Delete the Deployment, or scale it by hand, and the owner is reconciled again:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ OLD=$(kubectl get deployment storefront -o jsonpath='{.metadata.uid}'); kubectl delete deployment storefront; kubectl wait --for=create deployment/storefront --timeout=60s; NEW=$(kubectl get deployment storefront -o jsonpath='{.metadata.uid}'); [ "$OLD" != "$NEW" ] && echo "recreated with a new uid"
deployment.apps "storefront" deleted from default namespace
deployment.apps/storefront condition met
recreated with a new uid
$ kubectl rollout status deployment/storefront --timeout=120s | tail -1
deployment "storefront" successfully rolled out
$ kubectl scale deployment storefront --replicas=5
deployment.apps/storefront scaled
$ kubectl wait --for=jsonpath='{.spec.replicas}'=2 deployment/storefront --timeout=60s
deployment.apps/storefront condition met
```

The Deployment came back within a second of being deleted (a new object, with a new uid), and the manual scale to 5 was undone: the operator's server-side apply with `force()` took the `spec.replicas` field back. The same mechanism repairs a deleted Service or an edited ConfigMap.

### Changing the desired state

Edit the StaticSite and the operator rolls the change out. `kubectl scale` works on the StaticSite itself through the scale subresource, and the CEL rule from the Rust code protects the title:

```yaml
# file: sites/too-long-title.yaml
apiVersion: guides.example.com/v1
kind: StaticSite
metadata:
  name: too-long
spec:
  title: "This title is far too long for the rule that the Rust type declared on it"
  content: "<p>never served</p>"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ kubectl patch staticsite storefront --type=merge -p '{"spec":{"content":"<h1>Winter sale: free shipping on all orders</h1>"}}'
staticsite.guides.example.com/storefront patched
$ kubectl wait --for=jsonpath='{.status.observedGeneration}'=2 staticsite/storefront --timeout=60s
staticsite.guides.example.com/storefront condition met
$ kubectl rollout status deployment/storefront --timeout=120s | tail -1
deployment "storefront" successfully rolled out
$ kubectl port-forward service/storefront 54091:80 > /dev/null 2>&1 &
$ curl -s http://127.0.0.1:54091/
<!doctype html>
<html><head><title>Orders storefront</title></head>
<body><h1>Winter sale: free shipping on all orders</h1></body></html>
$ kubectl scale staticsite storefront --replicas=3
staticsite.guides.example.com/storefront scaled
$ kubectl wait --for=jsonpath='{.status.readyReplicas}'=3 staticsite/storefront --timeout=120s
staticsite.guides.example.com/storefront condition met
$ kubectl get staticsite storefront
NAME         REPLICAS   READY   STATUS   URL                                            AGE
storefront   3          3       True     http://storefront.default.svc.cluster.local/   <any>
$ kubectl apply -f ../sites/too-long-title.yaml
The StaticSite "too-long" is invalid: spec.title: Invalid value: "This title is far too long for the rule that the Rust type declared on it": title must be at most 60 characters
```

The content change produced a new content hash in the Pod template annotation, so the Deployment rolled out new Pods (nginx itself never notices ConfigMap updates). `observedGeneration` reached 2, which tells clients that the operator has processed the change.

### Deletion and the finalizer

Delete the StaticSite while the operator runs: the finalizer gives it a chance to remove the directory entry, then the garbage collector removes the children:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ kubectl apply -f ../sites/storefront.yaml
staticsite.guides.example.com/storefront configured
$ kubectl wait --for=condition=Ready staticsite/storefront --timeout=120s
staticsite.guides.example.com/storefront condition met
$ kubectl delete staticsite storefront --timeout=60s
staticsite.guides.example.com "storefront" deleted from default namespace
$ kubectl wait --for=delete deployment/storefront service/storefront configmap/storefront-content --timeout=60s > /dev/null
$ kubectl get deployment,service,configmap -l app.kubernetes.io/instance=storefront
No resources found in default namespace.
$ grep -m1 -o "removed from staticsite-directory" operator.log
removed from staticsite-directory
$ kubectl get configmap staticsite-directory -o jsonpath='{.data}{"\n"}'
```

Now the important failure mode: delete a StaticSite while the operator is **not** running. The delete cannot finish, because nobody removes the finalizer:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ kubectl apply -f ../sites/storefront.yaml
staticsite.guides.example.com/storefront created
$ kubectl wait --for=condition=Ready staticsite/storefront --timeout=120s
staticsite.guides.example.com/storefront condition met
```

The operator stopped at the end of that block. Now delete without waiting, look, then start the operator again:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl delete staticsite storefront --wait=false
staticsite.guides.example.com "storefront" deleted from default namespace
$ kubectl get staticsite storefront -o jsonpath='deleting since {.metadata.deletionTimestamp}, finalizers {.metadata.finalizers}{"\n"}'
deleting since <any>, finalizers ["guides.example.com/directory-cleanup"]
$ cd staticsite-operator
$ cargo run -q > operator.log 2>&1 &
$ kubectl wait --for=delete staticsite/storefront --timeout=60s
staticsite.guides.example.com/storefront condition met
```

The StaticSite stayed in `Terminating` until the operator came back, ran `cleanup` and removed the finalizer. This is the right behaviour (cleanup must not be skipped), but it is also why you must never uninstall an operator before its custom resources are gone.

## 16. Running the operator in the cluster

In production the operator is a Deployment in the cluster. It needs an image, a ServiceAccount with exactly the permissions it uses, and the environment variables for leader election.

### The image

A multi-stage Dockerfile compiles a static (musl) binary in the official Rust Alpine image and copies it into a distroless image that contains no shell and no package manager:

```dockerfile
# file: staticsite-operator/Dockerfile
FROM rust:1.100-alpine AS build
RUN apk add --no-cache musl-dev
WORKDIR /src
COPY Cargo.toml Cargo.lock ./
COPY src ./src
# BuildKit cache mounts keep the crates and the target directory between builds
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/src/target \
    cargo build --release --locked && cp target/release/staticsite-operator /staticsite-operator

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /staticsite-operator /staticsite-operator
USER 65532:65532
ENTRYPOINT ["/staticsite-operator"]
```

```text
# file: staticsite-operator/.dockerignore
operator.log
staticsite-crd.yaml
```

`USER 65532:65532` is the numeric form of the distroless `nonroot` user. It must be numeric: with `runAsNonRoot: true` in the Pod, the kubelet refuses a named user it cannot verify (`container has runAsNonRoot and image has non-numeric user (nonroot), cannot verify user is non-root`, and the Pod stays in `CreateContainerConfigError`).

kind nodes cannot pull images from your local Docker, so `kind load docker-image` copies the image into every node's containerd. The Deployment then uses `imagePullPolicy: IfNotPresent` and a fixed tag:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ docker build -q -t staticsite-operator:guide staticsite-operator
sha256:<any>
$ docker image ls staticsite-operator:guide --format '{{.Repository}}:{{.Tag}} {{.Size}}'
staticsite-operator:guide <any>
$ kind load docker-image staticsite-operator:guide --name g09 2>&1 | sort
Image: "staticsite-operator:guide" with ID "<any>" not yet present on node "g09-control-plane", loading...
Image: "staticsite-operator:guide" with ID "<any>" not yet present on node "g09-worker", loading...
```

The image is about 29 MB: one static binary on top of distroless. `kind load` reports each node it copied the image to.

### RBAC and the Deployment

The ClusterRole lists exactly the API calls the code makes: watch and patch StaticSites, write their status, update their finalizers; full control of the three child types (they are watched in all namespaces); create events; and a namespaced Role for the leader election Lease.

```yaml
# file: deploy/operator.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: staticsite-system
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: staticsite-operator
  namespace: staticsite-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: staticsite-operator
rules:
  - apiGroups: [guides.example.com]
    resources: [staticsites]
    verbs: [get, list, watch, patch, update]
  - apiGroups: [guides.example.com]
    resources: [staticsites/status]
    verbs: [get, patch, update]
  - apiGroups: [guides.example.com]
    resources: [staticsites/finalizers]       # needed to set owner references with blockOwnerDeletion
    verbs: [update]
  - apiGroups: [apps]
    resources: [deployments]
    verbs: [get, list, watch, create, patch, update, delete]
  - apiGroups: [""]
    resources: [services, configmaps]
    verbs: [get, list, watch, create, patch, update, delete]
  - apiGroups: [events.k8s.io]
    resources: [events]
    verbs: [create, patch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: staticsite-operator
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: staticsite-operator}
subjects:
  - {kind: ServiceAccount, name: staticsite-operator, namespace: staticsite-system}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: staticsite-operator-leader-election
  namespace: staticsite-system
rules:
  - apiGroups: [coordination.k8s.io]
    resources: [leases]
    verbs: [get, create, update, patch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: staticsite-operator-leader-election
  namespace: staticsite-system
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: staticsite-operator-leader-election}
subjects:
  - {kind: ServiceAccount, name: staticsite-operator, namespace: staticsite-system}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: staticsite-operator
  namespace: staticsite-system
  labels: {app.kubernetes.io/name: staticsite-operator}
spec:
  replicas: 2                                   # one leader, one hot standby
  selector:
    matchLabels: {app.kubernetes.io/name: staticsite-operator}
  template:
    metadata:
      labels: {app.kubernetes.io/name: staticsite-operator}
    spec:
      serviceAccountName: staticsite-operator
      securityContext:
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: operator
          image: staticsite-operator:guide
          imagePullPolicy: IfNotPresent
          env:
            - name: POD_NAME                    # leader election identity
              valueFrom: {fieldRef: {fieldPath: metadata.name}}
            - name: POD_NAMESPACE               # namespace of the Lease
              valueFrom: {fieldRef: {fieldPath: metadata.namespace}}
            - name: RUST_LOG
              value: info
          resources:
            requests: {cpu: 10m, memory: 32Mi}
            limits: {memory: 128Mi}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f deploy/operator.yaml
namespace/staticsite-system created
serviceaccount/staticsite-operator created
clusterrole.rbac.authorization.k8s.io/staticsite-operator created
clusterrolebinding.rbac.authorization.k8s.io/staticsite-operator created
role.rbac.authorization.k8s.io/staticsite-operator-leader-election created
rolebinding.rbac.authorization.k8s.io/staticsite-operator-leader-election created
deployment.apps/staticsite-operator created
$ kubectl -n staticsite-system rollout status deployment/staticsite-operator --timeout=120s | tail -1
deployment "staticsite-operator" successfully rolled out
$ kubectl apply -f sites/storefront.yaml
staticsite.guides.example.com/storefront created
$ kubectl wait --for=condition=Ready staticsite/storefront --timeout=120s
staticsite.guides.example.com/storefront condition met
$ kubectl get staticsite storefront
NAME         REPLICAS   READY   STATUS   URL                                            AGE
storefront   2          2       True     http://storefront.default.svc.cluster.local/   <any>
$ LEADER=$(kubectl -n staticsite-system get lease staticsite-operator -o jsonpath='{.spec.holderIdentity}'); echo "leader: $LEADER"; kubectl -n staticsite-system logs "$LEADER" | grep -m1 -o "reconciled site=storefront"
leader: staticsite-operator-<any>
reconciled site=storefront
$ kubectl -n staticsite-system get pods -o name | while read -r p; do kubectl -n staticsite-system logs "$p" | grep -oE "waiting for leadership|became leader" | tail -1; done | sort
became leader
waiting for leadership
```

Two replicas run; one holds the Lease and reconciles, the other waits. The ServiceAccount can do what the operator needs and nothing more:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl auth can-i patch staticsites/status --as=system:serviceaccount:staticsite-system:staticsite-operator
yes
$ kubectl auth can-i delete pods --as=system:serviceaccount:staticsite-system:staticsite-operator
no
$ kubectl auth can-i update leases -n default --as=system:serviceaccount:staticsite-system:staticsite-operator
no
```

### Failover

Delete the leader Pod. Its replacement starts, but the **other** existing replica takes the lease when it expires (15 seconds here) and starts reconciling:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ OLD=$(kubectl -n staticsite-system get lease staticsite-operator -o jsonpath='{.spec.holderIdentity}'); kubectl -n staticsite-system delete pod "$OLD" --wait=false >/dev/null; timeout 90 bash -c "until NEW=\$(kubectl -n staticsite-system get lease staticsite-operator -o jsonpath='{.spec.holderIdentity}') && [ -n \"\$NEW\" ] && [ \"\$NEW\" != \"$OLD\" ]; do sleep 1; done"; echo "new leader elected"
new leader elected
$ kubectl delete deployment storefront
deployment.apps "storefront" deleted from default namespace
$ kubectl wait --for=create deployment/storefront --timeout=60s
deployment.apps/storefront condition met
$ kubectl rollout status deployment/storefront --timeout=120s | tail -1
deployment "storefront" successfully rolled out
```

The new leader repaired the deleted Deployment. A failover takes at most the lease duration plus the time to fill the cache; reconciliation is paused during that window, but nothing is lost, because the next leader simply reconciles the current state (level-triggered).

## 17. Kubebuilder and the Operator SDK compared

Most operators in the ecosystem are written in Go with **controller-runtime**, usually scaffolded by **Kubebuilder** (current release 4.16.0) or the **Operator SDK** (1.42.3), which builds on Kubebuilder. They were not run for this guide (there is no Go toolchain on the test machine); the code below shows the same StaticSite operator in that style so you can compare.

Scaffolding (not run):

```bash
kubebuilder init --domain example.com --repo example.com/staticsite-operator
kubebuilder create api --group guides --version v1 --kind StaticSite --resource --controller
make manifests      # controller-gen: CRD YAML and RBAC from markers
make install        # apply the CRDs to the current cluster
make run            # run the controller locally with your kubeconfig
make docker-build docker-push deploy IMG=registry.example.com/staticsite-operator:v0.1.0
```

The API type: Go structs with **markers** (special comments) instead of Rust attributes. `controller-gen` reads them to generate the CRD:

```go
// api/v1/staticsite_types.go (not run)
type StaticSiteSpec struct {
	// The page title.
	// +kubebuilder:validation:XValidation:rule="size(self) <= 60",message="title must be at most 60 characters"
	Title string `json:"title"`
	// The HTML body of index.html.
	Content string `json:"content"`
	// +kubebuilder:default=1
	// +kubebuilder:validation:Minimum=0
	// +kubebuilder:validation:Maximum=10
	Replicas int32 `json:"replicas,omitempty"`
	// +kubebuilder:default="nginx:1.30-alpine"
	Image string `json:"image,omitempty"`
}

type StaticSiteStatus struct {
	Replicas           int32              `json:"replicas,omitempty"`
	ReadyReplicas      int32              `json:"readyReplicas,omitempty"`
	Selector           string             `json:"selector,omitempty"`
	URL                string             `json:"url,omitempty"`
	ObservedGeneration int64              `json:"observedGeneration,omitempty"`
	// +listType=map
	// +listMapKey=type
	Conditions []metav1.Condition `json:"conditions,omitempty"`
}

// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
// +kubebuilder:subresource:scale:specpath=.spec.replicas,statuspath=.status.replicas,selectorpath=.status.selector
// +kubebuilder:resource:shortName=site,categories=guides
// +kubebuilder:printcolumn:name="Ready",type=integer,JSONPath=`.status.readyReplicas`
// +kubebuilder:printcolumn:name="URL",type=string,JSONPath=`.status.url`
type StaticSite struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`
	Spec   StaticSiteSpec   `json:"spec,omitempty"`
	Status StaticSiteStatus `json:"status,omitempty"`
}
```

The reconciler: controller-runtime calls `Reconcile` with a `namespace/name` request; the client reads from the manager's shared cache:

```go
// internal/controller/staticsite_controller.go (not run)
const finalizer = "guides.example.com/directory-cleanup"

// +kubebuilder:rbac:groups=guides.example.com,resources=staticsites,verbs=get;list;watch;update;patch
// +kubebuilder:rbac:groups=guides.example.com,resources=staticsites/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=guides.example.com,resources=staticsites/finalizers,verbs=update
// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete
func (r *StaticSiteReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	var site guidesv1.StaticSite
	if err := r.Get(ctx, req.NamespacedName, &site); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err) // deleted: nothing to do
	}

	if !site.DeletionTimestamp.IsZero() { // being deleted
		if controllerutil.ContainsFinalizer(&site, finalizer) {
			if err := r.removeFromDirectory(ctx, &site); err != nil {
				return ctrl.Result{}, err // retried with backoff, finalizer kept
			}
			controllerutil.RemoveFinalizer(&site, finalizer)
			return ctrl.Result{}, r.Update(ctx, &site)
		}
		return ctrl.Result{}, nil
	}
	if controllerutil.AddFinalizer(&site, finalizer) {
		return ctrl.Result{}, r.Update(ctx, &site) // the update triggers the next reconcile
	}

	deploy := &appsv1.Deployment{ObjectMeta: metav1.ObjectMeta{Name: site.Name, Namespace: site.Namespace}}
	op, err := controllerutil.CreateOrUpdate(ctx, r.Client, deploy, func() error {
		deploy.Spec.Replicas = &site.Spec.Replicas
		// ... selector, template, volumes ...
		return controllerutil.SetControllerReference(&site, deploy, r.Scheme)
	})
	if err != nil {
		return ctrl.Result{}, err
	}
	if op == controllerutil.OperationResultCreated {
		r.Recorder.Event(&site, corev1.EventTypeNormal, "DeploymentCreated", "Created Deployment "+deploy.Name)
	}

	site.Status.ReadyReplicas = deploy.Status.ReadyReplicas
	site.Status.ObservedGeneration = site.Generation
	meta.SetStatusCondition(&site.Status.Conditions, metav1.Condition{
		Type: "Ready", Status: metav1.ConditionTrue, Reason: "AllReplicasReady",
		ObservedGeneration: site.Generation,
	}) // SetStatusCondition updates lastTransitionTime only on a status change
	return ctrl.Result{RequeueAfter: 5 * time.Minute}, r.Status().Update(ctx, &site)
}

func (r *StaticSiteReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&guidesv1.StaticSite{}).
		Owns(&appsv1.Deployment{}).
		Owns(&corev1.Service{}).
		Owns(&corev1.ConfigMap{}).
		Complete(r)
}
```

The manager in `cmd/main.go` adds leader election (`LeaderElection: true, LeaderElectionID: "staticsite-operator.guides.example.com"`), health and metrics endpoints, and optional webhooks (`kubebuilder create webhook` scaffolds defaulting, validating and conversion webhooks with cert-manager wiring).

Side by side:

| | kube-rs (this guide) | Kubebuilder / controller-runtime | Operator SDK |
|---|---|---|---|
| Language | Rust | Go | Go, plus Helm-based and Ansible-based operators |
| CRD from code | `#[derive(CustomResource)]`, `Foo::crd()` at run time or in CI | `controller-gen` from markers (`make manifests`) | same as Kubebuilder |
| RBAC | Written by hand | Generated from `+kubebuilder:rbac` markers | same |
| Cache / queue | `Controller` with reflectors, deduplicated scheduler | Manager with shared informers and a rate-limited work queue | same |
| Writes | Server-side apply is natural (`Patch::Apply`) | `CreateOrUpdate` (read-modify-write) or SSA with apply configurations | same |
| Finalizers | `runtime::finalizer` helper wraps Apply/Cleanup | `controllerutil.AddFinalizer`/`RemoveFinalizer` by hand | same |
| Leader election | External crate (`kube-lease-manager`, `kube-leader-election`) | Built in | Built in |
| Webhooks | `kube::core::admission` types + your HTTP server; no conversion helper | Scaffolded, with cert-manager | Scaffolded |
| Extras | Small static binaries, low memory | The largest ecosystem, envtest for integration tests | OLM bundles, `scorecard` tests, OperatorHub publishing |

Other frameworks worth knowing: **kopf** (Python, decorators like `@kopf.on.create`), the **Java Operator SDK** (with Quarkus or Spring Boot integration, see the [Java series](../java/README.md)), **KubeOps** (.NET, see the [.NET series](../dotnet/README.md)), and **Metacontroller**, which lets you write only a stateless webhook that returns the desired children while it runs the controller loop for you.

The Operator Framework also describes five **capability levels** that are a useful checklist for what an operator should eventually do: 1) basic install, 2) seamless upgrades, 3) full lifecycle (backup, failure recovery), 4) deep insights (metrics, alerts), 5) auto pilot (auto-scaling, auto-tuning).

## 18. Client libraries

Everything in this guide (kubectl, operators, webhooks) talks to the same REST API, and every language has a client. They all do the same things: load credentials (a kubeconfig file outside the cluster; the ServiceAccount token, CA and `KUBERNETES_SERVICE_HOST` environment variables inside a Pod), offer typed objects for built-in kinds, a generic or dynamic interface for custom resources, watch streams and usually informers.

| Language | Library | Notes |
|---|---|---|
| Go | `k8s.io/client-go` (v0.37.x for Kubernetes 1.37), `sigs.k8s.io/controller-runtime` (v0.25.x) | The reference implementation; kubectl and the control plane use it |
| Rust | `kube` 5.3 + `k8s-openapi` 0.29 | Community (CNCF sandbox); typed, dynamic, runtime |
| Python | `kubernetes` 37.0.3 (official, generated) | Version numbers follow Kubernetes minors (37 ↔ 1.37) |
| Java | `io.kubernetes:client-java` 28.0.0 (official), `io.fabric8:kubernetes-client` 7.3.1 | fabric8 has a fluent DSL, informers and a mock server; the [Java series](../java/README.md) |
| C# / .NET | `KubernetesClient` (official) | Used by KubeOps and .NET Aspire; the [.NET series](../dotnet/README.md) |
| JavaScript / TypeScript | `@kubernetes/client-node` 2.0.2 (official) | Promise-based API with informers |

Rules of thumb for all of them: match the client's major/minor to the cluster within the supported skew; prefer server-side apply for writes; for anything long-running, use informers/watchers with retries instead of polling `list`; set a meaningful **field manager** name and user agent; and handle `409 Conflict` (someone else changed the object) by re-reading and retrying.

### client-go (Go, not run)

```go
// not run: there is no Go toolchain on the test machine
config, _ := clientcmd.BuildConfigFromFlags("", clientcmd.RecommendedHomeFile) // or rest.InClusterConfig()
clientset := kubernetes.NewForConfigOrDie(config)
pods, _ := clientset.CoreV1().Pods("kube-system").List(ctx, metav1.ListOptions{LabelSelector: "component=kube-apiserver"})

// custom resources without generated types: the dynamic client
dyn := dynamic.NewForConfigOrDie(config)
gvr := schema.GroupVersionResource{Group: "orders.example.com", Version: "v1", Resource: "orderqueues"}
list, _ := dyn.Resource(gvr).Namespace("default").List(ctx, metav1.ListOptions{})

// informers: a shared cache with event handlers
factory := informers.NewSharedInformerFactory(clientset, 10*time.Minute)
factory.Apps().V1().Deployments().Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
	UpdateFunc: func(oldObj, newObj any) { /* enqueue the key */ },
})
factory.Start(ctx.Done())
```

### kube-rs as a plain client

The operator used `kube` as a controller runtime; it is also a general client. This small program uses the typed API, the **dynamic** API (no Rust type, the kind is found through discovery), server-side apply and a watcher:

```toml
# file: client-demo/Cargo.toml
[package]
name = "client-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
kube = { version = "=5.3.0", features = ["runtime", "derive"] }
k8s-openapi = { version = "=0.29.0", features = ["v1_37"] }
tokio = { version = "=1.54.1", features = ["macros", "rt-multi-thread"] }
futures = "=0.3.34"
serde_json = "=1.0.157"
anyhow = "=1.0.105"
```

```rust
// file: client-demo/src/main.rs
use futures::{StreamExt, TryStreamExt};
use k8s_openapi::api::core::v1::{ConfigMap, Pod};
use kube::{
    Client, ResourceExt,
    api::{Api, DynamicObject, ListParams, Patch, PatchParams},
    discovery::{self, Scope},
    runtime::{WatchStreamExt, watcher},
};
use serde_json::json;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let client = Client::try_default().await?;

    // 1. Typed API: list Pods with a label selector.
    let pods: Api<Pod> = Api::namespaced(client.clone(), "kube-system");
    let lp = ListParams::default().labels("component=kube-apiserver");
    for p in pods.list(&lp).await? {
        println!("typed: pod {} phase {:?}", p.name_any(), p.status.and_then(|s| s.phase));
    }

    // 2. Dynamic API: no Rust type, the kind is found through discovery at run time.
    let group = discovery::group(&client, "orders.example.com").await?;
    let (resource, caps) = group.recommended_kind("OrderQueue").expect("OrderQueue is served");
    let queues: Api<DynamicObject> = Api::dynamic(client.clone(), &resource, &caps.scope).constrain_default();
    println!("dynamic: {} is {}", resource.kind, if caps.scope == Scope::Namespaced { "namespaced" } else { "cluster-scoped" });
    for q in queues.list(&ListParams::default()).await? {
        println!("dynamic: orderqueue {} maxLength={}", q.name_any(), q.data["spec"]["maxLength"]);
    }

    // 3. Server-side apply: declare the whole object, the API server merges it.
    let cms: Api<ConfigMap> = Api::default_namespaced(client.clone());
    let cm = json!({
        "apiVersion": "v1", "kind": "ConfigMap",
        "metadata": { "name": "client-demo" },
        "data": { "written-by": "kube-rs" },
    });
    let pp = PatchParams::apply("client-demo");
    let applied = cms.patch("client-demo", &pp, &Patch::Apply(&cm)).await?;
    println!("apply: configmap {} resourceVersion is set: {}", applied.name_any(), applied.resource_version().is_some());

    // 4. Watch: a resilient stream (relists and retries on errors); stop after the first object.
    let names: Vec<String> = watcher(cms, watcher::Config::default().fields("metadata.name=client-demo"))
        .default_backoff()
        .applied_objects()
        .take(1)
        .map_ok(|cm| cm.name_any())
        .try_collect()
        .await?;
    println!("watch: first object seen: {names:?}");
    Ok(())
}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd client-demo
$ cargo run -q
typed: pod kube-apiserver-g09-control-plane phase Some("Running")
dynamic: OrderQueue is namespaced
dynamic: orderqueue legacy maxLength=5000
dynamic: orderqueue nulls maxLength=1000
dynamic: orderqueue refunds maxLength=80000
apply: configmap client-demo resourceVersion is set: true
watch: first object seen: ["client-demo"]
```

`Api::dynamic(...).constrain_default()` (new in kube 5) builds the right `Api` for the resource's scope and the kubeconfig's default namespace. `DynamicObject` keeps unknown content in `data` (a `serde_json::Value`), which is how tools like `kubectl` work with any kind.

### Python

The official Python client is generated from the OpenAPI spec. Built-in kinds have typed classes (`CoreV1Api`, `AppsV1Api`); custom resources go through `CustomObjectsApi` as plain dictionaries. This script creates a StaticSite and waits, with a watch, until the operator running in the cluster ([section 16](#16-running-the-operator-in-the-cluster)) reports it ready:

```python
# file: python-client/sites.py
"""List nodes, create a StaticSite and wait until the operator reports it Ready."""
from kubernetes import client, config, watch
from kubernetes.client.rest import ApiException

config.load_kube_config(context="kind-g09")   # in a Pod: config.load_incluster_config()

# Typed API for built-in kinds
core = client.CoreV1Api()
for node in core.list_node().items:
    print(f"node {node.metadata.name}: kubelet {node.status.node_info.kubelet_version}")

# Custom resources go through the generic CustomObjectsApi (plain dicts)
group, version, plural, ns = "guides.example.com", "v1", "staticsites", "default"
custom = client.CustomObjectsApi()
site = {
    "apiVersion": f"{group}/{version}",
    "kind": "StaticSite",
    "metadata": {"name": "python-site"},
    "spec": {"title": "Made in Python", "content": "<p>created by the Python client</p>"},
}
try:
    custom.create_namespaced_custom_object(group, version, ns, plural, site)
    print("created staticsite/python-site")
except ApiException as e:
    if e.status != 409:              # 409 Conflict: it already exists
        raise
    print("staticsite/python-site already exists")

# Watch until the Ready condition is True (the operator in the cluster does the work)
w = watch.Watch()
for event in w.stream(custom.list_namespaced_custom_object, group, version, ns, plural,
                      field_selector="metadata.name=python-site", timeout_seconds=120):
    obj = event["object"]
    conditions = obj.get("status", {}).get("conditions", [])
    ready = next((c for c in conditions if c["type"] == "Ready"), None)
    if ready and ready["status"] == "True":
        print(f"ready: {ready['message']}, url {obj['status']['url']}")
        w.stop()

custom.delete_namespaced_custom_object(group, version, ns, plural, "python-site")
print("deleted staticsite/python-site")
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ python3 -m venv .venv
$ .venv/bin/pip install -q --disable-pip-version-check kubernetes==37.0.3
$ .venv/bin/python python-client/sites.py
node g09-control-plane: kubelet v1.37.0
node g09-worker: kubelet v1.37.0
created staticsite/python-site
ready: 1/1 replicas ready, url http://python-site.default.svc.cluster.local/
deleted staticsite/python-site
```

The watch uses a field selector so only this object's events arrive, and `timeout_seconds` makes the server close the watch after two minutes even if the site never gets ready. For controllers in Python, use **kopf** rather than raw watches: it adds the queueing, retries, finalizers and status handling of [section 11](#11-the-controller-pattern).

### Java and .NET (not run)

```java
// fabric8 kubernetes-client (not run here; see the Java series)
try (KubernetesClient client = new KubernetesClientBuilder().build()) {
    client.pods().inNamespace("kube-system").withLabel("component", "kube-apiserver").list()
          .getItems().forEach(p -> System.out.println(p.getMetadata().getName()));
    GenericKubernetesResource site = client.genericKubernetesResources("guides.example.com/v1", "StaticSite")
          .inNamespace("default").withName("storefront").get();
}
```

```csharp
// KubernetesClient for .NET (not run here; see the .NET series)
var client = new Kubernetes(KubernetesClientConfiguration.BuildDefaultConfig());
var pods = await client.CoreV1.ListNamespacedPodAsync("kube-system", labelSelector: "component=kube-apiserver");
var site = await client.CustomObjects.GetNamespacedCustomObjectAsync(
    "guides.example.com", "v1", "default", "staticsites", "storefront");
```

## 19. Admission webhooks

**Admission** is the step between "the request is authenticated and authorized" and "the object is stored". Admission controllers can **mutate** a request (set defaults, inject sidecars) or **validate** it (reject what breaks a rule). Kubernetes has many built-in ones (`NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `PodSecurity`, `ResourceQuota`, ...) and two that call out to **your** HTTPS server:

- `MutatingAdmissionWebhook`, configured by `MutatingWebhookConfiguration` objects;
- `ValidatingAdmissionWebhook`, configured by `ValidatingWebhookConfiguration` objects.

```text
request ─► authn ─► authz ─► mutating admission ─► object schema ─► validating admission ─► etcd
                             (built-in, MAP,         validation      (built-in, VAP,
                              mutating webhooks;                      validating webhooks,
                              may be re-invoked)                      run in parallel)
```

Mutating webhooks run first, one after another, and each sees the changes of the previous ones. Then the object is validated against its schema, and then all validating webhooks run **in parallel** on the final object. A single rejection fails the request.

### The AdmissionReview protocol

The API server sends a `POST` with an `AdmissionReview` (`admission.k8s.io/v1`) whose `request` holds: `uid`, `kind`, `resource`, `subResource`, `namespace`, `name`, `operation` (`CREATE`, `UPDATE`, `DELETE`, `CONNECT`), `userInfo`, `object`, `oldObject`, `dryRun` and `options`. Your server answers with the same `AdmissionReview` and a `response`:

```json
{
  "apiVersion": "admission.k8s.io/v1",
  "kind": "AdmissionReview",
  "response": {
    "uid": "<the request uid>",
    "allowed": true,
    "patchType": "JSONPatch",
    "patch": "<base64 of a JSON Patch, mutating webhooks only>",
    "warnings": ["shown by kubectl as Warning: ..."],
    "status": {"code": 403, "message": "why the request was rejected (when allowed is false)"}
  }
}
```

The webhook configuration decides **which requests** are sent, and **what happens when the webhook fails**:

| Field | Meaning |
|---|---|
| `rules` | API groups, versions, resources (and subresources like `pods/exec`) and operations to intercept |
| `namespaceSelector`, `objectSelector` | Label selectors on the namespace and on the object |
| `matchConditions` | Up to 64 CEL expressions on `object`, `oldObject`, `request`, `authorizer`; the webhook is called only if all are true |
| `clientConfig` | `service` (namespace, name, path, port) inside the cluster, or a `url`; plus `caBundle`, the CA that signed the server certificate |
| `failurePolicy` | `Fail` (reject the request if the webhook cannot be reached; the default) or `Ignore` |
| `timeoutSeconds` | 1–30, default 10. Keep it short: it adds to every matching request |
| `sideEffects` | `None` or `NoneOnDryRun`: required, and it decides whether `--dry-run=server` requests are sent to you |
| `admissionReviewVersions` | Versions your server understands: `["v1"]` |
| `reinvocationPolicy` | Mutating only: `IfNeeded` calls you again if a later mutating webhook changed the object |
| `matchPolicy` | `Equivalent` (default) also sends requests made through other versions of the same resource |

### A webhook server in Python

The server below handles three paths: `/mutate` adds a `team: unassigned` label to Deployments that have none; `/validate` rejects containers whose image has no tag or uses `latest`, and **warns** about Deployments with one replica; `/convert` is the CRD conversion webhook of [section 20](#20-a-conversion-webhook). It uses only the Python standard library.

```python
# file: webhook/server.py
"""Admission and conversion webhooks for the orders platform, using only the Python standard library.

POST /mutate    MutatingAdmissionWebhook for Deployments: adds the label team=unassigned if missing
POST /validate  ValidatingAdmissionWebhook for Deployments: rejects untagged or :latest images,
                warns about single-replica Deployments
POST /convert   CRD conversion webhook for OrderQueue: orders.example.com/v1 <-> v2
"""
import base64, json, logging, ssl
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
log = logging.getLogger("webhook")


def mutate(req):
    """Return an AdmissionResponse that adds a default label with a JSONPatch."""
    obj = req["object"]
    labels = obj["metadata"].get("labels") or {}
    patch = []
    if "team" not in labels:
        if not obj["metadata"].get("labels"):
            patch.append({"op": "add", "path": "/metadata/labels", "value": {}})
        patch.append({"op": "add", "path": "/metadata/labels/team", "value": "unassigned"})
    resp = {"uid": req["uid"], "allowed": True}
    if patch:
        resp["patchType"] = "JSONPatch"
        resp["patch"] = base64.b64encode(json.dumps(patch).encode()).decode()
    return resp


def validate(req):
    """Reject images without a pinned tag; warn about a single replica."""
    obj = req["object"]
    problems, warnings = [], []
    for c in obj["spec"]["template"]["spec"].get("containers", []):
        image = c["image"]
        name_part = image.rsplit("/", 1)[-1]
        if "@" not in image and (":" not in name_part or name_part.endswith(":latest")):
            problems.append(f"container {c['name']!r} uses image {image!r}: pin a tag other than latest")
    if obj["spec"].get("replicas", 1) == 1:
        warnings.append("this Deployment has a single replica: no redundancy during node maintenance")
    resp = {"uid": req["uid"], "allowed": not problems}
    if problems:
        resp["status"] = {"code": 403, "reason": "Forbidden", "message": "; ".join(problems)}
    if warnings:
        resp["warnings"] = warnings
    return resp


def convert_queue(obj, desired):
    """Convert one OrderQueue between v1 (flat maxLength/retention) and v2 (spec.limits)."""
    current = obj["apiVersion"].split("/")[1]
    spec = obj.get("spec", {})
    if current == "v1" and desired == "v2":
        limits = {}
        if "maxLength" in spec:
            limits["maxMessages"] = spec.pop("maxLength")
        if "retention" in spec:
            limits["retention"] = spec.pop("retention")
        spec["limits"] = limits
    elif current == "v2" and desired == "v1":
        limits = spec.pop("limits", {})
        if "maxMessages" in limits:
            spec["maxLength"] = limits["maxMessages"]
        if "retention" in limits:
            spec["retention"] = limits["retention"]
    obj["apiVersion"] = f"orders.example.com/{desired}"
    return obj


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        body = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        path = self.path.split("?")[0]   # the API server appends ?timeout=5s
        if path == "/convert":
            req = body["request"]
            desired = req["desiredAPIVersion"].split("/")[1]
            converted = [convert_queue(o, desired) for o in req["objects"]]
            log.info("convert %d object(s) to %s", len(converted), desired)
            body["response"] = {"uid": req["uid"], "result": {"status": "Success"},
                                "convertedObjects": converted}
        else:
            req = body["request"]
            handler = {"/mutate": mutate, "/validate": validate}.get(path)
            if handler is None:
                self.send_error(404)
                return
            resp = handler(req)
            log.info("%s %s %s/%s allowed=%s", path, req["operation"], req["namespace"],
                     req["object"]["metadata"].get("name"), resp["allowed"])
            body = {"apiVersion": "admission.k8s.io/v1", "kind": "AdmissionReview", "response": resp}
        data = json.dumps(body).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def log_message(self, *args):  # silence the default access log
        pass


if __name__ == "__main__":
    server = ThreadingHTTPServer(("0.0.0.0", 8443), Handler)
    ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    ctx.load_cert_chain("/tls/tls.crt", "/tls/tls.key")
    server.socket = ctx.wrap_socket(server.socket, server_side=True)
    log.info("listening on :8443")
    server.serve_forever()
```

```dockerfile
# file: webhook/Dockerfile
FROM python:3.13-alpine
COPY server.py /app/server.py
USER 65534:65534
CMD ["python", "-u", "/app/server.py"]
```

### Certificates

The API server only calls webhooks over **HTTPS**, and it verifies the server certificate against the `caBundle` in the configuration. The certificate must be valid for the DNS name the API server uses: `<service>.<namespace>.svc`. This script creates a private CA and a server certificate signed by it:

```bash
# file: webhook/make-certs.sh
#!/bin/sh
# A private CA, and a server certificate for orders-webhook.webhook-system.svc signed by it.
set -e
SVC=orders-webhook.webhook-system.svc
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=orders-webhook-ca" \
  -keyout ca.key -out ca.crt 2>/dev/null
openssl req -newkey rsa:2048 -nodes -subj "/CN=$SVC" -keyout tls.key -out tls.csr 2>/dev/null
printf "subjectAltName=DNS:%s\nextendedKeyUsage=serverAuth\n" "$SVC" > ext.cnf
openssl x509 -req -in tls.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 \
  -extfile ext.cnf -out tls.crt 2>/dev/null
echo "issued $(openssl x509 -in tls.crt -noout -subject) for $(openssl x509 -in tls.crt -noout -ext subjectAltName | tail -1 | tr -d ' ')"
```

In production, let **cert-manager** do this: a `Certificate` resource issues and renews the server certificate into a Secret, and the annotation `cert-manager.io/inject-ca-from: <namespace>/<certificate>` on the webhook configuration makes cert-manager's CA injector fill in `caBundle` automatically. Kubebuilder scaffolds exactly that. Hand-made certificates expire silently, and an expired webhook certificate with `failurePolicy: Fail` blocks every matching request.

### Deploying the webhook

```yaml
# file: webhook/deploy.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: webhook-system
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-webhook
  namespace: webhook-system
spec:
  replicas: 1
  selector:
    matchLabels: {app: orders-webhook}
  template:
    metadata:
      labels: {app: orders-webhook}
    spec:
      containers:
        - name: webhook
          image: orders-webhook:guide
          imagePullPolicy: IfNotPresent
          ports: [{containerPort: 8443, name: https}]
          readinessProbe:
            tcpSocket: {port: https}
            periodSeconds: 2
          volumeMounts: [{name: tls, mountPath: /tls, readOnly: true}]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            capabilities: {drop: [ALL]}
      volumes:
        - name: tls
          secret: {secretName: orders-webhook-tls}
---
apiVersion: v1
kind: Service
metadata:
  name: orders-webhook
  namespace: webhook-system
spec:
  selector: {app: orders-webhook}
  ports: [{port: 443, targetPort: https}]
```

```yaml
# file: webhook/webhooks.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: orders-webhook
webhooks:
  - name: mutate.orders-webhook.example.com
    rules:
      - apiGroups: [apps]
        apiVersions: [v1]
        resources: [deployments]
        operations: [CREATE, UPDATE]
    namespaceSelector:
      matchLabels: {webhooks.example.com/enabled: "true"}
    matchConditions:
      - name: not-kube-system-controllers
        expression: "!request.userInfo.username.startsWith('system:serviceaccount:kube-system:')"
    clientConfig:
      service: {namespace: webhook-system, name: orders-webhook, path: /mutate}
      caBundle: CA_BUNDLE
    admissionReviewVersions: [v1]
    sideEffects: None
    failurePolicy: Fail
    timeoutSeconds: 5
    reinvocationPolicy: IfNeeded
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: orders-webhook
webhooks:
  - name: validate.orders-webhook.example.com
    rules:
      - apiGroups: [apps]
        apiVersions: [v1]
        resources: [deployments]
        operations: [CREATE, UPDATE]
    namespaceSelector:
      matchLabels: {webhooks.example.com/enabled: "true"}
    clientConfig:
      service: {namespace: webhook-system, name: orders-webhook, path: /validate}
      caBundle: CA_BUNDLE
    admissionReviewVersions: [v1]
    sideEffects: None
    failurePolicy: Fail
    timeoutSeconds: 5
```

The `namespaceSelector` limits the webhooks to namespaces that opt in. This is a safety measure, not just a filter: a webhook that intercepts everything, including its own namespace and `kube-system`, can lock the cluster when it is down (its own Pod cannot be recreated because creating it needs the webhook).

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ cd webhook
$ sh make-certs.sh
issued subject=CN=orders-webhook.webhook-system.svc for DNS:orders-webhook.webhook-system.svc
$ docker build -q -t orders-webhook:guide . > /dev/null
$ kind load docker-image orders-webhook:guide --name g09 > /dev/null 2>&1
$ kubectl apply -f deploy.yaml
namespace/webhook-system created
deployment.apps/orders-webhook created
service/orders-webhook created
$ kubectl -n webhook-system create secret tls orders-webhook-tls --cert=tls.crt --key=tls.key
secret/orders-webhook-tls created
$ kubectl -n webhook-system rollout status deployment/orders-webhook --timeout=120s | tail -1
deployment "orders-webhook" successfully rolled out
$ sed "s/CA_BUNDLE/$(base64 -w0 ca.crt)/" webhooks.yaml | kubectl apply -f -
mutatingwebhookconfiguration.admissionregistration.k8s.io/orders-webhook created
validatingwebhookconfiguration.admissionregistration.k8s.io/orders-webhook created
```

### Trying it

```yaml
# file: shop/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    webhooks.example.com/enabled: "true"
```

```yaml
# file: shop/latest.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog
spec:
  replicas: 2
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
        - {name: web, image: nginx:latest}
        - {name: sidecar, image: busybox}
```

```yaml
# file: shop/pinned.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog
spec:
  replicas: 1
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
        - {name: web, image: "nginx:1.30-alpine"}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f shop/namespace.yaml
namespace/shop created
$ kubectl apply -n shop -f shop/latest.yaml
Error from server (Forbidden): error when creating "shop/latest.yaml": admission webhook "validate.orders-webhook.example.com" denied the request: container 'web' uses image 'nginx:latest': pin a tag other than latest; container 'sidecar' uses image 'busybox': pin a tag other than latest
$ kubectl apply -n shop -f shop/pinned.yaml
Warning: this Deployment has a single replica: no redundancy during node maintenance
deployment.apps/catalog created
$ kubectl get deployment catalog -n shop -o custom-columns=NAME:.metadata.name,TEAM:.metadata.labels.team
NAME      TEAM
catalog   unassigned
$ kubectl apply -n default -f shop/latest.yaml --dry-run=server
deployment.apps/catalog created (server dry run)
$ kubectl -n webhook-system logs deployment/orders-webhook
INFO listening on :8443
INFO /mutate CREATE shop/catalog allowed=True
INFO /validate CREATE shop/catalog allowed=False
INFO /mutate CREATE shop/catalog allowed=True
INFO /validate CREATE shop/catalog allowed=True
```

- The `latest` Deployment was rejected with the webhook's message, listing both containers. Nothing was stored.
- The pinned Deployment was accepted, with the validating webhook's **warning** printed by `kubectl`, and it got the `team: unassigned` label from the mutating webhook (the `TEAM` column).
- In `default`, which has no opt-in label, the same `latest` Deployment passes (a server-side dry run, so nothing is created).
- The logs show the order: mutate first, then validate.

### When the webhook is down

`failurePolicy: Fail` means "if you cannot ask the webhook, refuse". Scale the webhook to zero and try again:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl -n webhook-system scale deployment orders-webhook --replicas=0
deployment.apps/orders-webhook scaled
$ kubectl -n webhook-system wait --for=delete pod -l app=orders-webhook --timeout=60s
pod/orders-webhook-<any> condition met
$ kubectl -n shop scale deployment catalog --replicas=2
deployment.apps/catalog scaled
$ kubectl -n shop set image deployment/catalog web=nginx:1.31-alpine
error: failed to patch image update to pod template: Internal error occurred: failed calling webhook "mutate.orders-webhook.example.com": failed to call webhook: Post "https://orders-webhook.webhook-system.svc:443/mutate?timeout=5s": dial tcp <any>:443: connect: connection refused
$ kubectl -n webhook-system scale deployment orders-webhook --replicas=1
deployment.apps/orders-webhook scaled
$ kubectl -n webhook-system rollout status deployment/orders-webhook --timeout=120s | tail -1
deployment "orders-webhook" successfully rolled out
```

The `scale` worked: it goes through the `deployments/scale` subresource, which the rules do not include. `set image` updates the Deployment itself and failed, because the API server could not reach the webhook. Production webhooks therefore run at least two replicas with a PodDisruptionBudget, answer fast, exclude system namespaces, and are monitored (the API server exports `apiserver_admission_webhook_*` metrics). Use `failurePolicy: Ignore` only for webhooks whose decision is optional (for example adding a cosmetic label), never for security checks.

Rules of thumb for webhooks:

- Be **fast and deterministic**: no slow calls to other systems on the request path; the API server waits for you.
- Be **idempotent** in mutating webhooks: the same patch applied twice must give the same result (the API server may call you again with `reinvocationPolicy: IfNeeded`).
- Do not rely on seeing every change: a webhook does not see objects written while it was down with `Ignore`, nor objects that existed before it was installed. Controllers (level-triggered) are the place for guarantees about existing state.
- Prefer **CEL policies** ([section 21](#21-admission-policies-without-webhooks)) when the rule only needs the object itself.
- Handle `dryRun`: with `sideEffects: None` you must not change anything outside the response.

## 20. A conversion webhook

Version `v2` of `OrderQueue` groups the limits of the queue under `spec.limits`, and renames `maxLength` to `maxMessages`:

```yaml
# v1                              # v2
spec:                             spec:
  queueName: refunds                queueName: refunds
  maxLength: 80000                  limits:
  retention: 24h                      maxMessages: 80000
                                      retention: 24h
```

With `strategy: None` the API server would copy `maxLength` into a v2 object, where the schema does not know it, and pruning would silently delete it. A **conversion webhook** translates between the versions instead. The `/convert` handler of the Python server above receives a `ConversionReview` with `desiredAPIVersion` and a list of objects, and returns the converted objects. Conversion rules:

- convert **every** field, in **both** directions, without loss (round trips must give back the original object), or keep the extra data in an annotation;
- change nothing in `metadata` except labels and annotations; never change `name`, `uid` or `namespace`;
- be fast and always available: with a webhook strategy, **every** read and write of the resource in a non-storage version, and every watch, goes through it.

```yaml
# file: crds/orderqueue-v2.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: orderqueues.orders.example.com
spec:
  group: orders.example.com
  scope: Namespaced
  names:
    kind: OrderQueue
    singular: orderqueue
    plural: orderqueues
    listKind: OrderQueueList
    shortNames: [oq]
    categories: [orders]
  conversion:
    strategy: Webhook
    webhook:
      conversionReviewVersions: [v1]
      clientConfig:
        service: {namespace: webhook-system, name: orders-webhook, path: /convert}
        caBundle: CA_BUNDLE
  versions:
    - name: v1
      served: true
      storage: true
      subresources: &subresources
        status: {}
        scale: {specReplicasPath: .spec.consumers, statusReplicasPath: .status.consumers, labelSelectorPath: .status.selector}
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [queueName]
              properties:
                queueName: {type: string, minLength: 3, maxLength: 40}
                tier: {type: string, enum: [standard, premium], default: standard}
                maxLength: {type: integer, format: int32, minimum: 1, maximum: 1000000, default: 1000}
                retention: {x-kubernetes-int-or-string: true, default: "24h"}
                consumers: {type: integer, format: int32, minimum: 0, default: 1}
                deadLetter: &deadLetter
                  type: object
                  default: {}
                  properties:
                    enabled: {type: boolean, default: false}
                    maxDeliveries: {type: integer, minimum: 1, default: 5}
                    targetQueue: {type: string}
                description: {type: string, nullable: true}
                routingKeys: &routingKeys
                  type: array
                  maxItems: 16
                  x-kubernetes-list-type: set
                  items: {type: string, maxLength: 64}
                brokerConfig: {type: object, x-kubernetes-preserve-unknown-fields: true}
            status: &status
              type: object
              x-kubernetes-preserve-unknown-fields: true
    - name: v2
      served: true
      storage: false
      subresources: *subresources
      additionalPrinterColumns:
        - {name: Queue, type: string, jsonPath: .spec.queueName}
        - {name: Max, type: integer, jsonPath: .spec.limits.maxMessages}
        - {name: Retention, type: string, jsonPath: .spec.limits.retention}
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [queueName]
              properties:
                queueName: {type: string, minLength: 3, maxLength: 40}
                tier: {type: string, enum: [standard, premium], default: standard}
                limits:
                  type: object
                  default: {}
                  properties:
                    maxMessages: {type: integer, format: int32, minimum: 1, maximum: 1000000, default: 1000}
                    retention: {x-kubernetes-int-or-string: true, default: "24h"}
                consumers: {type: integer, format: int32, minimum: 0, default: 1}
                deadLetter: *deadLetter
                description: {type: string, nullable: true}
                routingKeys: *routingKeys
                brokerConfig: {type: object, x-kubernetes-preserve-unknown-fields: true}
            status: *status
```

(To keep the listing short this version drops the descriptions, printer columns of v1 and CEL rules; a real CRD keeps them.)

```yaml
# file: queues/invoices-v2.yaml
apiVersion: orders.example.com/v2
kind: OrderQueue
metadata:
  name: invoices
spec:
  queueName: invoices
  limits:
    maxMessages: 2500
    retention: 72h
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ sed "s/CA_BUNDLE/$(base64 -w0 webhook/ca.crt)/" crds/orderqueue-v2.yaml | kubectl apply -f -
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
$ timeout 60 bash -c 'until kubectl get orderqueues.v2.orders.example.com refunds >/dev/null 2>&1; do sleep 1; done'
$ kubectl get orderqueues.v2.orders.example.com refunds -o jsonpath='{.apiVersion} {.spec.limits}{"\n"}'
orders.example.com/v2 {"maxMessages":80000,"retention":"24h"}
$ kubectl apply -f queues/invoices-v2.yaml
orderqueue.orders.example.com/invoices created
$ kubectl get orderqueues.v1.orders.example.com invoices -o jsonpath='{.apiVersion} maxLength={.spec.maxLength} retention={.spec.retention}{"\n"}'
orders.example.com/v1 maxLength=2500 retention=72h
$ kubectl get oq
NAME       QUEUE      MAX     RETENTION
invoices   invoices   2500    72h
legacy     legacy     5000    24h
nulls      nulls      1000    3600
refunds    refunds    80000   24h
$ kubectl -n webhook-system logs deployment/orders-webhook | grep -o 'convert .* to v[12]' | sed 's/[0-9]* object(s)/N object(s)/' | sort -u
convert N object(s) to v1
convert N object(s) to v2
```

- `refunds`, stored as v1, was read as v2 with `spec.limits.maxMessages`.
- `invoices` was written as v2, converted to v1 for storage (v1 is still the storage version), and reads back as v1 with `maxLength`.
- Plain `kubectl get oq` now uses **v2**, the highest served version, so it shows v2's printer columns. Every read in v2 called the webhook.

### Moving the storage version and migrating

To make v2 the storage version and eventually drop v1: switch `storage`, then rewrite every stored object so etcd holds it as v2. Kubernetes 1.37 does the rewrite with a **StorageVersionMigration** (`storagemigration.k8s.io/v1`, stable in 1.37), handled by kube-controller-manager:

```yaml
# file: crds/migrate-orderqueues.yaml
apiVersion: storagemigration.k8s.io/v1
kind: StorageVersionMigration
metadata:
  name: orderqueues-to-v2
spec:
  resource:
    group: orders.example.com
    resource: orderqueues
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ sed -e "s/CA_BUNDLE/$(base64 -w0 webhook/ca.crt)/" -e '/- name: v1$/,/- name: v2$/s/storage: true/storage: false/' -e '/- name: v2$/,$s/storage: false/storage: true/' crds/orderqueue-v2.yaml | kubectl apply -f -
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com configured
$ kubectl get crd orderqueues.orders.example.com -o jsonpath='{.status.storedVersions}{"\n"}'
["v1","v2"]
$ kubectl apply -f crds/migrate-orderqueues.yaml
storageversionmigration.storagemigration.k8s.io/orderqueues-to-v2 created
$ kubectl wait --for=condition=Succeeded storageversionmigration/orderqueues-to-v2 --timeout=120s
storageversionmigration.storagemigration.k8s.io/orderqueues-to-v2 condition met
$ kubectl get crd orderqueues.orders.example.com -o jsonpath='{.status.storedVersions}{"\n"}'
["v2"]
$ kubectl patch crd orderqueues.orders.example.com --subresource=status --type=merge -p '{"status":{"storedVersions":["v2"]}}'
customresourcedefinition.apiextensions.k8s.io/orderqueues.orders.example.com patched (no change)
$ kubectl get crd orderqueues.orders.example.com -o jsonpath='{.status.storedVersions}{"\n"}'
["v2"]
```

The `sed` flips `storage` between the versions (in a real repository you would edit the file). After the switch `storedVersions` lists both versions, because objects in etcd are still v1. The migration rewrote every object (a no-op update stores it in the new storage version). Look at `storedVersions` right after it: the migration controller has already removed `v1`, so the manual status patch that follows reports `(no change)`. The patch is still worth knowing: it is the step you do yourself after a manual migration (`kubectl get ... -o json | kubectl replace -f -`), and it must never be done before every object has been rewritten. From here, `v1` can be set to `served: false` and later deleted from the CRD, and the conversion webhook can be retired once no version needs it.

## 21. Admission policies without webhooks

Many webhooks only look at the object and apply a rule. Kubernetes can run such rules **inside the API server** in CEL, with no server, certificate or network hop:

- **ValidatingAdmissionPolicy** (stable since 1.30) rejects, warns or audits;
- **MutatingAdmissionPolicy** (`admissionregistration.k8s.io/v1`, served by this 1.37 cluster) changes objects with an apply configuration or a JSON patch.

Each policy is activated by a **binding**, which chooses the scope and, for validation, the actions (`Deny`, `Warn`, `Audit`). [Guide 06](06-security.md) covers them in depth with security examples; here they protect our own custom resource. The first policy limits StaticSites to five replicas:

```yaml
# file: policies/staticsite-replicas.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: staticsite-max-replicas
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [guides.example.com]
        apiVersions: [v1]
        resources: [staticsites]
        operations: [CREATE, UPDATE]
  validations:
    - expression: "object.spec.replicas <= 5"
      messageExpression: "'a StaticSite may have at most 5 replicas, got %d'.format([object.spec.replicas])"
      reason: Forbidden
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: staticsite-max-replicas
spec:
  policyName: staticsite-max-replicas
  validationActions: [Deny]
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f policies/staticsite-replicas.yaml
validatingadmissionpolicy.admissionregistration.k8s.io/staticsite-max-replicas created
validatingadmissionpolicybinding.admissionregistration.k8s.io/staticsite-max-replicas created
$ timeout 30 bash -c 'until kubectl patch staticsite storefront --type=merge -p "{\"spec\":{\"replicas\":6}}" --dry-run=server 2>&1 | grep -q "at most 5"; do sleep 1; done'
$ kubectl patch staticsite storefront --type=merge -p '{"spec":{"replicas":6}}'
Error from server (Forbidden): staticsites.guides.example.com "storefront" is forbidden: ValidatingAdmissionPolicy 'staticsite-max-replicas' with binding 'staticsite-max-replicas' denied request: a StaticSite may have at most 5 replicas, got 6
$ kubectl scale staticsite storefront --replicas=6
staticsite.guides.example.com/storefront scaled
$ kubectl get staticsite storefront -o jsonpath='{.spec.replicas}{"\n"}'
6
```

(The `until` loop waits for the new policy to be loaded by the API server, which takes a second or two.) The patch was denied, but **`kubectl scale` got through**: it writes the `staticsites/scale` subresource, and the policy matched only `staticsites`. The same hole exists for webhooks. Add the subresource; the `Scale` object also has `spec.replicas`, so the expression works unchanged:

```yaml
# file: policies/staticsite-replicas.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: staticsite-max-replicas
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [guides.example.com]
        apiVersions: [v1]
        resources: [staticsites, staticsites/scale]
        operations: [CREATE, UPDATE]
  validations:
    - expression: "object.spec.replicas <= 5"
      messageExpression: "'a StaticSite may have at most 5 replicas, got %d'.format([object.spec.replicas])"
      reason: Forbidden
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: staticsite-max-replicas
spec:
  policyName: staticsite-max-replicas
  validationActions: [Deny]
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl scale staticsite storefront --replicas=2
staticsite.guides.example.com/storefront scaled
$ kubectl apply -f policies/staticsite-replicas.yaml
validatingadmissionpolicy.admissionregistration.k8s.io/staticsite-max-replicas configured
validatingadmissionpolicybinding.admissionregistration.k8s.io/staticsite-max-replicas unchanged
$ timeout 30 bash -c 'until kubectl scale staticsite storefront --replicas=7 --dry-run=server 2>&1 | grep -q "at most 5"; do sleep 1; done'
$ kubectl scale staticsite storefront --replicas=7
Error from server (Forbidden): staticsites.guides.example.com "storefront" is forbidden: ValidatingAdmissionPolicy 'staticsite-max-replicas' with binding 'staticsite-max-replicas' denied request: a StaticSite may have at most 5 replicas, got 7
```

A **MutatingAdmissionPolicy** sets a default label on StaticSites that do not have one. `matchConditions` keeps it from overwriting an existing value, and the `ApplyConfiguration` expression is merged into the object like a server-side apply:

```yaml
# file: policies/staticsite-team.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingAdmissionPolicy
metadata:
  name: staticsite-default-team
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: [guides.example.com]
        apiVersions: [v1]
        resources: [staticsites]
        operations: [CREATE]
  matchConditions:
    - name: no-team-label
      expression: "!has(object.metadata.labels) || !('team' in object.metadata.labels)"
  failurePolicy: Fail
  reinvocationPolicy: IfNeeded
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >
          Object{metadata: Object.metadata{labels: {"team": "web"}}}
---
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingAdmissionPolicyBinding
metadata:
  name: staticsite-default-team
spec:
  policyName: staticsite-default-team
```

```yaml
# file: sites/blog.yaml
apiVersion: guides.example.com/v1
kind: StaticSite
metadata:
  name: blog
spec:
  title: Orders blog
  content: "<p>news</p>"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f policies/staticsite-team.yaml
mutatingadmissionpolicy.admissionregistration.k8s.io/staticsite-default-team created
mutatingadmissionpolicybinding.admissionregistration.k8s.io/staticsite-default-team created
$ timeout 30 bash -c 'until kubectl apply -f sites/blog.yaml --dry-run=server -o jsonpath="{.metadata.labels.team}" | grep -q web; do sleep 1; done'
$ kubectl apply -f sites/blog.yaml
staticsite.guides.example.com/blog created
$ kubectl get staticsite blog -L team
NAME   REPLICAS   READY   STATUS   URL   AGE   TEAM
blog   1                                 <any>
$ kubectl delete -f sites/blog.yaml -f policies/staticsite-team.yaml -f policies/staticsite-replicas.yaml
staticsite.guides.example.com "blog" deleted from default namespace
mutatingadmissionpolicy.admissionregistration.k8s.io "staticsite-default-team" deleted
mutatingadmissionpolicybinding.admissionregistration.k8s.io "staticsite-default-team" deleted
validatingadmissionpolicy.admissionregistration.k8s.io "staticsite-max-replicas" deleted
validatingadmissionpolicybinding.admissionregistration.k8s.io "staticsite-max-replicas" deleted
```

When to choose what:

| Need | Use |
|---|---|
| Rule on the object's own fields, for your CRD only | CEL `x-kubernetes-validations` in the CRD ([section 6](#6-validation-rules-with-cel)) |
| Rule or default across many kinds, chosen by the cluster admin | ValidatingAdmissionPolicy / MutatingAdmissionPolicy |
| Rule needing other objects, external data, or heavy logic | Admission webhook (or a policy engine like Kyverno or Gatekeeper, [guide 06](06-security.md)) |
| Guarantee about existing objects, not only new requests | A controller |

## 22. kubectl plugins

A **kubectl plugin** is any executable on your `PATH` whose name starts with `kubectl-`. `kubectl foo bar` runs `kubectl-foo-bar` (or `kubectl-foo` with the argument `bar`); an underscore in the file name stands for a dash in the command (`kubectl-whats_up` is `kubectl whats-up`). The plugin inherits the environment, including `KUBECONFIG`, so it can simply call `kubectl` itself. Plugins cannot override built-in commands.

This plugin walks the owner references of an object up to its root, which makes the controller chain of this guide visible:

```bash
# file: plugins/kubectl-whoowns
#!/usr/bin/env bash
# kubectl whoowns KIND/NAME [-n NAMESPACE]: print the chain of controller owners of an object.
set -euo pipefail
if [ $# -lt 1 ]; then
  echo "usage: kubectl whoowns KIND/NAME [-n NAMESPACE]" >&2
  exit 1
fi
ref=$1; shift
indent=""
while :; do
  echo "${indent}${ref}"
  # apiVersion and kind of the controller owner, and its name
  owner=$(kubectl get "$ref" "$@" -o jsonpath='{range .metadata.ownerReferences[?(@.controller==true)]}{.kind}.{.apiVersion}/{.name}{end}')
  [ -z "$owner" ] && break
  kind=${owner%%.*}; rest=${owner#*.}; apiver=${rest%/*}; name=${rest##*/}
  group=${apiver%/*}; [ "$group" = "$apiver" ] && group=""   # core group has no slash
  ref="${kind,,}${group:+.$group}/$name"
  indent="$indent  "
done
```

```bash
# file: plugins/kubectl-sites
#!/usr/bin/env bash
# kubectl sites: the StaticSites of all namespaces with their URL and readiness.
exec kubectl get staticsites --all-namespaces \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,URL:.status.url' "$@"
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ mkdir -p bin; for f in plugins/kubectl-*; do sed 1d "$f" > "bin/${f#plugins/}"; chmod +x "bin/${f#plugins/}"; done
$ PATH=$PWD/bin:/usr/bin:/bin kubectl plugin list | sed "s|$PWD|.|"
The following compatible plugins are available:

./bin/kubectl-sites
./bin/kubectl-whoowns
$ POD=$(kubectl get pod -l app.kubernetes.io/instance=storefront -o name | head -1); PATH=$PWD/bin:$PATH kubectl whoowns "$POD" | sed -E 's/-[a-z0-9]{8,10}(-[a-z0-9]{5})?$/-<hash>/'
pod/storefront-<hash>
  replicaset.apps/storefront-<hash>
    deployment.apps/storefront
      staticsite.guides.example.com/storefront
$ PATH=$PWD/bin:$PATH kubectl sites
NAMESPACE   NAME         READY   URL
default     storefront   True    http://storefront.default.svc.cluster.local/
```

The first command copies the scripts to `bin/` without their first line: in this guide every file starts with a `# file:` marker, and a plugin must start with its `#!` line, or `kubectl` fails with `exec format error` (the kernel cannot tell how to run the file; Bash is more forgiving when you run a script with `./`, which is why the problem shows up only with `kubectl`). In your own repository the shebang is simply the first line. (The last `sed` only hides the random suffixes of the ReplicaSet and Pod names.) The chain `Pod → ReplicaSet → Deployment → StaticSite` is the work of three controllers: the operator created the Deployment, the Deployment controller the ReplicaSet, the ReplicaSet controller the Pod.

Plugins can be written in any language; Go plugins often use `k8s.io/cli-runtime` to get the standard flags (`-n`, `--context`, `-o`). **Krew** (`kubectl krew`, 0.5.0) is the plugin manager with a public index of a few hundred plugins (`kubectl krew install tree neat ctx ns`); it was not installed for this guide.

## 23. API aggregation

An **aggregated API server** is your own HTTP server that serves a whole API group. The main API server (kube-apiserver, acting as the **aggregator**) proxies every request under `/apis/<group>/<version>` to it, according to an `APIService` object. Unlike a CRD, the extension server decides how data is stored (or computed) and can offer any verbs and subresources.

The best-known example is **metrics-server**, which serves `metrics.k8s.io`: CPU and memory usage computed from the kubelets, never stored in etcd. Install it (version 0.9.1) and look at its `APIService`. On kind the kubelets use self-signed certificates, so metrics-server needs `--kubelet-insecure-tls` (never do that in production):

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.1/components.yaml > /dev/null
$ kubectl -n kube-system patch deployment metrics-server --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
deployment.apps/metrics-server patched
$ kubectl -n kube-system rollout status deployment/metrics-server --timeout=180s | tail -1
deployment "metrics-server" successfully rolled out
$ kubectl wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=180s
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io condition met
$ kubectl get apiservice v1beta1.metrics.k8s.io -o jsonpath='{.spec.service.namespace}/{.spec.service.name} group={.spec.group} version={.spec.version} priority={.spec.groupPriorityMinimum}/{.spec.versionPriority}{"\n"}'
kube-system/metrics-server group=metrics.k8s.io version=v1beta1 priority=100/100
$ timeout 120 bash -c 'until kubectl top nodes >/dev/null 2>&1; do sleep 2; done'
$ kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes | jq -r '.items[] | .metadata.name + " " + (.usage | keys | join(","))'
g09-control-plane cpu,memory
g09-worker cpu,memory
```

How the pieces fit:

- The `APIService` `v1beta1.metrics.k8s.io` points to the Service `kube-system/metrics-server`. `groupPriorityMinimum` and `versionPriority` order groups and versions in discovery. `caBundle` (or `insecureSkipTLSVerify`, which the metrics-server manifest uses) says how to trust the extension server.
- The aggregator **authenticates** the user, then forwards the request with the user's identity in headers (`X-Remote-User`, `X-Remote-Group`), over a TLS connection that uses the **front-proxy client certificate**. The extension server trusts those headers only from a client certificate signed by the `requestheader-client-ca` (published in the ConfigMap `kube-system/extension-apiserver-authentication`), and usually asks the main API server to **authorize** the request (`SubjectAccessReview`).
- Built-in groups also have `APIService` objects, with `SERVICE` shown as `Local`.

An unavailable aggregated API breaks everything that uses it. Stop metrics-server and see what still works:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl -n kube-system scale deployment metrics-server --replicas=0
deployment.apps/metrics-server scaled
$ kubectl wait --for=condition=Available=False apiservice/v1beta1.metrics.k8s.io --timeout=120s
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io condition met
$ kubectl get apiservice v1beta1.metrics.k8s.io -o jsonpath='{.status.conditions[0].reason}{"\n"}'
MissingEndpoints
$ kubectl get --raw /apis/metrics.k8s.io/v1beta1
Error from server (ServiceUnavailable): the server is currently unable to handle the request
$ kubectl top nodes > /dev/null 2>&1 || echo "kubectl top failed"
kubectl top failed
$ kubectl api-resources > /dev/null && echo "discovery still works"
discovery still works
$ kubectl -n kube-system scale deployment metrics-server --replicas=1
deployment.apps/metrics-server scaled
$ kubectl wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=180s
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io condition met
```

Requests to the group fail with `503 ServiceUnavailable`, so `kubectl top` and every HorizontalPodAutoscaler that uses CPU or memory metrics stop working. Discovery of the rest of the cluster survives: with **aggregated discovery** (the API server serves all groups in one document, stable since Kubernetes 1.30) the unavailable group is simply marked stale. Older clusters and clients failed with `unable to retrieve the complete list of server APIs`, and namespace deletion could get stuck with a `NamespaceDeletionDiscoveryFailure` condition; you will still meet those messages in older clusters. Delete `APIService` objects of software you uninstall.

CRD or aggregation?

| | CRD | Aggregated API server |
|---|---|---|
| Effort | A YAML file | A full API server (Go, `k8s.io/apiserver`, see `sample-apiserver`) |
| Storage | etcd, through the main API server | Anything: own etcd, a database, computed on the fly |
| Validation | OpenAPI + CEL + webhooks | Any code |
| Subresources | `status`, `scale` | Any (`exec`, `log`, custom verbs) |
| Protocols | JSON/YAML (CBOR alpha) | Can add protobuf, custom encodings |
| Operations | Nothing to run | A highly available server that the whole cluster's discovery depends on |

Choose a CRD unless you need custom storage or semantics that CRDs cannot express. Examples of real aggregated APIs: `metrics.k8s.io`, `custom.metrics.k8s.io` and `external.metrics.k8s.io` (Prometheus Adapter, KEDA), and in the past the service catalog.

## 24. Scheduler, network, storage and runtime plug-ins

The remaining extension points change how the platform itself works. You rarely write them, but you install, configure and debug them, so you should know where they live. kind is a good place to look, because each node is a container you can `docker exec` into.

### The scheduler: profiles, plug-ins and a second scheduler

kube-scheduler is built on the **scheduling framework**: each scheduling cycle runs plug-ins at extension points (`PreEnqueue`, `QueueSort`, `PreFilter`, `Filter`, `PostFilter`, `PreScore`, `Score`, `Reserve`, `Permit`, `PreBind`, `Bind`, `PostBind`). Built-in plug-ins implement everything you know from [guide 05](05-scheduling-resources-autoscaling.md) (`NodeResourcesFit`, `NodeAffinity`, `TaintToleration`, `PodTopologySpread`, `InterPodAffinity`, ...). A `KubeSchedulerConfiguration` can enable, disable and weight them, and define several **profiles**, each with its own `schedulerName`. Custom plug-ins (for example from `kubernetes-sigs/scheduler-plugins`: coscheduling, capacity scheduling) must be compiled into a scheduler binary.

A Pod chooses its scheduler with `spec.schedulerName`. This example runs a **second scheduler** in the cluster, using the same kube-scheduler image as the control plane, with one profile named `packing-scheduler` that scores nodes by **most** allocated resources (bin packing) instead of least allocated:

```yaml
# file: scheduler/second-scheduler.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: packing-scheduler
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: packing-scheduler-as-kube-scheduler
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: "system:kube-scheduler"}
subjects: [{kind: ServiceAccount, name: packing-scheduler, namespace: kube-system}]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: packing-scheduler-as-volume-scheduler
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: "system:volume-scheduler"}
subjects: [{kind: ServiceAccount, name: packing-scheduler, namespace: kube-system}]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: packing-scheduler-extension-apiserver-authentication-reader
  namespace: kube-system
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: extension-apiserver-authentication-reader}
subjects: [{kind: ServiceAccount, name: packing-scheduler, namespace: kube-system}]
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: packing-scheduler-config
  namespace: kube-system
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    leaderElection:
      leaderElect: false
    profiles:
      - schedulerName: packing-scheduler
        pluginConfig:
          - name: NodeResourcesFit
            args:
              scoringStrategy:
                type: MostAllocated
                resources:
                  - {name: cpu, weight: 1}
                  - {name: memory, weight: 1}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: packing-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector: {matchLabels: {app: packing-scheduler}}
  template:
    metadata: {labels: {app: packing-scheduler}}
    spec:
      serviceAccountName: packing-scheduler
      nodeSelector: {node-role.kubernetes.io/control-plane: ""}
      tolerations: [{key: node-role.kubernetes.io/control-plane, effect: NoSchedule}]
      containers:
        - name: scheduler
          image: registry.k8s.io/kube-scheduler:v1.37.0     # already on the control-plane node
          imagePullPolicy: IfNotPresent
          command: [kube-scheduler, --config=/etc/packing/config.yaml, --v=2]
          volumeMounts: [{name: config, mountPath: /etc/packing}]
      volumes:
        - name: config
          configMap: {name: packing-scheduler-config}
```

```yaml
# file: scheduler/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: packed
spec:
  schedulerName: packing-scheduler
  containers:
    - name: app
      image: nginx:1.30-alpine
      resources:
        requests: {cpu: 50m, memory: 32Mi}
```

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl apply -f scheduler/second-scheduler.yaml
serviceaccount/packing-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/packing-scheduler-as-kube-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/packing-scheduler-as-volume-scheduler created
rolebinding.rbac.authorization.k8s.io/packing-scheduler-extension-apiserver-authentication-reader created
configmap/packing-scheduler-config created
deployment.apps/packing-scheduler created
$ kubectl -n kube-system rollout status deployment/packing-scheduler --timeout=120s | tail -1
deployment "packing-scheduler" successfully rolled out
$ kubectl apply -f scheduler/pod.yaml
pod/packed created
$ kubectl wait --for=condition=Ready pod/packed --timeout=120s 2>/dev/null
pod/packed condition met
$ kubectl get events.events.k8s.io --field-selector regarding.name=packed,reason=Scheduled -o custom-columns=REASON:.reason,FROM:.reportingController
REASON      FROM
Scheduled   packing-scheduler
$ kubectl delete -f scheduler/pod.yaml -f scheduler/second-scheduler.yaml
pod "packed" deleted from default namespace
serviceaccount "packing-scheduler" deleted from kube-system namespace
clusterrolebinding.rbac.authorization.k8s.io "packing-scheduler-as-kube-scheduler" deleted
clusterrolebinding.rbac.authorization.k8s.io "packing-scheduler-as-volume-scheduler" deleted
rolebinding.rbac.authorization.k8s.io "packing-scheduler-extension-apiserver-authentication-reader" deleted from kube-system namespace
configmap "packing-scheduler-config" deleted from kube-system namespace
deployment.apps "packing-scheduler" deleted from kube-system namespace
```

The `Scheduled` event comes from `packing-scheduler`, not from `default-scheduler`. A Pod whose `schedulerName` names a scheduler that does not run stays `Pending` forever, without any event: a classic puzzle.

### CNI: Pod networking

The kubelet does not create Pod networks itself. When a Pod sandbox starts, the container runtime calls the **CNI** plug-ins configured in `/etc/cni/net.d`, binaries in `/opt/cni/bin`, which create the network interface, assign the IP and set up routes. kind installs its own simple CNI, **kindnet** (as a DaemonSet that writes the config):

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ docker exec g09-worker ls /etc/cni/net.d
10-kindnet.conflist
$ docker exec g09-worker sh -c 'jq -c "{cniVersion, name, plugins: [.plugins[].type]}" /etc/cni/net.d/10-kindnet.conflist'
{"cniVersion":"0.3.1","name":"kindnet","plugins":["ptp","portmap"]}
$ docker exec g09-worker ls /opt/cni/bin
host-local
loopback
portmap
ptp
$ kubectl -n kube-system get daemonset kindnet -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
docker.io/kindest/kindnetd:v20260820-69b56db7
```

Production clusters use Calico, Cilium (eBPF), or the cloud's CNI (AWS VPC CNI, Azure CNI); NetworkPolicy enforcement is a property of the CNI ([guide 03](03-networking.md)).

### CRI: the container runtime

The kubelet talks to the runtime over the **CRI**, a gRPC API on a Unix socket. kind nodes run containerd; `crictl` is the CRI command-line client, useful for debugging on a node:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ docker exec g09-worker crictl version
Version:  0.1.0
RuntimeName:  containerd
RuntimeVersion:  v2.3.4
RuntimeApiVersion:  v1
$ docker exec g09-worker crictl info -o json | jq -r '.config.containerd.runtimes | keys[]'
runc
test-handler
$ kubectl get runtimeclass
No resources found
```

`RuntimeClass` objects let Pods choose another runtime handler configured in the CRI (gVisor `runsc`, Kata Containers) for stronger isolation; kind defines none.

### CSI: storage

Storage drivers are **CSI** drivers: a controller component (create, attach, snapshot volumes; usually a Deployment with sidecars like `external-provisioner`) and a node component (a DaemonSet that mounts volumes on each node), registered with a `CSIDriver` object. kind's default StorageClass uses the **local-path** provisioner, which is not a CSI driver, so there are no `CSIDriver` objects:

```console
$ kubectl config use-context kind-g09
Switched to context "kind-g09".
$ kubectl get storageclass -o custom-columns=NAME:.metadata.name,PROVISIONER:.provisioner,BINDING:.volumeBindingMode
NAME       PROVISIONER             BINDING
standard   rancher.io/local-path   WaitForFirstConsumer
$ kubectl get csidrivers
No resources found
```

### Devices, DRA and the rest

- **Device plug-ins** advertise hardware (`nvidia.com/gpu: 4`) to the kubelet over gRPC; Pods request it in `resources.limits`.
- **Dynamic Resource Allocation** (DRA, `resource.k8s.io/v1`, stable since 1.34) is the richer successor: drivers publish `ResourceSlice` objects describing devices, admins define `DeviceClass` objects, and Pods ask for devices with `ResourceClaim`s that can select by attributes in CEL. The API types are visible in `kubectl api-resources --api-group=resource.k8s.io`.
- **Cloud controller manager**: the cloud-specific controllers (nodes, routes, `LoadBalancer` Services) run in a separate binary per cloud provider. On kind, `cloud-provider-kind` plays that role for LoadBalancer Services ([guide 03](03-networking.md)).
- **Authentication and authorization webhooks**, OIDC providers and the structured `AuthenticationConfiguration`/`AuthorizationConfiguration` files are API server flags, covered in [guide 06](06-security.md).
- The **API server's own admission plug-ins** (`--enable-admission-plugins`) are compiled in; webhooks and CEL policies are how you extend that list without recompiling.

### Cleaning up

Delete the lab cluster and the images built in this guide:

```console
$ kind delete cluster --name g09
Deleting cluster "g09" ...
Deleted nodes: <any>
$ docker image rm -f staticsite-operator:guide orders-webhook:guide > /dev/null
```

## 25. Legacy you will still see

| You will see | What it is | Today |
|---|---|---|
| `apiextensions.k8s.io/v1beta1` CRDs | Old CRD API with `spec.validation`, `spec.version` (singular) and `preserveUnknownFields: true` by default | Removed in 1.22; use `v1`, where schemas are required and structural |
| `admissionregistration.k8s.io/v1beta1` webhooks | Old webhook API where `sideEffects` and `admissionReviewVersions` had defaults | Removed in 1.22; `v1` requires both fields |
| `AdmissionReview` `v1beta1` | Old request/response format | Answer in `admission.k8s.io/v1` |
| `x-kubernetes-preserve-unknown-fields` on the whole `spec` | Workaround from the time before structural schemas | Declare the fields; keep free-form only where needed |
| `kubectl.kubernetes.io/last-applied-configuration` annotation | Client-side apply's memory of the last applied manifest | Server-side apply (`--server-side`, `managedFields`) |
| core `v1` `Event` with `involvedObject`, `reason`, `message` | Old events API | `events.k8s.io/v1` with `regarding`, `note`, `reportingController`, series |
| Validation webhooks for simple field rules | Only option before CEL | CRD `x-kubernetes-validations`, ValidatingAdmissionPolicy |
| Mutating webhooks for simple defaults | Only option before MutatingAdmissionPolicy | MutatingAdmissionPolicy (`v1` in 1.37) |
| `kube` crate `0.x` versions (`kube = "0.98"`) and `kube-runtime` imported separately | kube-rs before 1.0 | `kube` 5.x with the `runtime` feature; the API stayed similar, imports moved under `kube::runtime` |
| `serde_yaml` in kube-rs examples | Deprecated YAML crate | `serde-saphyr` (what kube 5 uses) |
| Kubebuilder v2/v3 layouts (`main.go` at the root, `controllers/`) | Older scaffolds | Kubebuilder 4 layout (`cmd/main.go`, `internal/controller/`) |
| Operator SDK Ansible and Helm operators | Operators without Go | Still supported, much less common than Go operators |
| `metadata.selfLink` | Link to the object | Removed in 1.20 |
| Manual storage migration scripts (`kubectl get -o json \| kubectl replace -f -`) | Rewriting objects after a storage version change | `StorageVersionMigration` (`storagemigration.k8s.io/v1`) |

## 26. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Creating custom resources right after the CRD | `no matches for kind "X"` / `ensure CRDs are installed first` | `kubectl wait --for=condition=Established crd/<name>`; install CRDs in a separate step |
| Misspelled field with a non-strict client | The field silently disappears (pruning) | Keep `--validate=strict` (default in `kubectl apply`); test with `--dry-run=server` |
| Non-structural schema (types inside `anyOf`) | CRD rejected: `must be empty to be structural` | Describe the shape outside combinators; use `x-kubernetes-int-or-string` |
| Default on a nested field whose parent is missing | Default not applied | Give the parent object `default: {}` |
| Changing a default | Old objects show the new value on read | Treat defaults as part of the API contract |
| `null` with client-side `kubectl apply` | A nullable field is missing instead of `null` | Server-side apply or `kubectl create`; better, make missing and null mean the same |
| CEL rule over unbounded lists/strings | CRD rejected: `estimated rule cost exceeds budget` | Add `maxItems`, `maxLength`, `maxProperties` |
| `string()` in a `messageExpression` | Cost budget exceeded although values are small | Use `'... %d ...'.format([value])` |
| Transition rule on an optional field | Field can still be added or removed later | Default the field, or use `optionalOldSelf: true` |
| Writing `status` through the main endpoint | `patched (no change)`; status not stored | Use `--subresource=status` / `patch_status` |
| No `observedGeneration` in status | Clients cannot tell a stale status from a fresh one | Write `status.observedGeneration` and per-condition `observedGeneration` |
| `--output-watch-events` with normal custom columns | Every cell is `<none>` | Prefix paths with `.object` |
| Removing a CRD version still in `storedVersions` | Objects cannot be decoded | Migrate (StorageVersionMigration), then update `storedVersions`, then remove |
| `strategy: None` with differing schemas | Fields silently lost between versions | Conversion webhook, or keep identical schemas |
| Deleting a CRD | Every custom resource of that type is deleted | Protect CRDs with RBAC; keep them out of app releases; back up |
| Controller uninstalled while objects have its finalizer | Objects and namespaces stuck in `Terminating` | Delete custom resources first; in an emergency remove the finalizer by hand |
| Adding a finalizer after creating external resources | Cleanup skipped if deleted in between | Add the finalizer first (the kube-rs `finalizer` helper does) |
| Edge-triggered reconcile (acting on the event's diff) | Drift after restarts or missed events | Recompute from current state every time; requeue periodically |
| Read-modify-write without conflict handling | `409 Conflict` errors, lost updates | Server-side apply, or retry on conflict |
| Two controller replicas without leader election | Fighting writes, flapping objects | Lease-based leader election |
| Owner reference across namespaces | Child never garbage collected; `OwnerRefInvalidNamespace` event | Owners in the same namespace, or cluster-scoped owners |
| `USER nonroot` (a name) with `runAsNonRoot: true` | `CreateContainerConfigError`: `cannot verify user is non-root` | Use a numeric user (`USER 65532:65532`) |
| Webhook server routing on the exact path | `failed calling webhook ...: the server could not find the requested resource` (your server answered 404) | The API server calls `/path?timeout=5s`: ignore the query string |
| Webhook with `failurePolicy: Fail` and a single replica | Requests fail with `failed calling webhook` when it restarts | ≥2 replicas, PDB, namespace selector, fast handler |
| Webhook intercepting its own namespace or `kube-system` | Cluster lock-up when the webhook is down | `namespaceSelector`/`matchConditions` excluding them |
| Expired webhook certificate | All matching requests fail with x509 errors | cert-manager with CA injection; monitor expiry |
| Policy or webhook without the `scale` subresource | `kubectl scale` bypasses the rule | Add `<resource>/scale` to the rules |
| Unavailable `APIService` | `unable to retrieve the complete list of server APIs`; namespaces stuck terminating | Fix or delete the `APIService` |
| Pod with a `schedulerName` that does not run | Pod `Pending` forever, no events | Check the scheduler name; run the scheduler |

## 27. Cheat sheet

```bash
# CRDs
kubectl apply -f crd.yaml && kubectl wait --for=condition=Established crd/<plural>.<group>
kubectl api-resources --api-group=<group> -o wide
kubectl explain <kind>.spec --recursive
kubectl get <plural>.<version>.<group> <name>            # a specific version
kubectl get crd <name> -o jsonpath='{.status.storedVersions}'
kubectl apply --dry-run=server -f cr.yaml                  # full validation, nothing stored
kubectl get <kind> --field-selector spec.tier=premium     # needs selectableFields

# status and scale subresources
kubectl patch <kind> <name> --subresource=status --type=merge -p '{"status":{...}}'
kubectl scale <kind> <name> --replicas=3
kubectl get --raw /apis/<group>/<version>/namespaces/<ns>/<plural>/<name>/scale
kubectl wait --for=condition=Ready <kind>/<name>
kubectl wait --for=jsonpath='{.status.observedGeneration}'=2 <kind>/<name>

# finalizers and owners
kubectl delete <kind> <name> --wait=false
kubectl patch <kind> <name> --type=json -p '[{"op":"remove","path":"/metadata/finalizers/0"}]'
kubectl delete <owner> --cascade=orphan|background|foreground

# watching like a controller
kubectl get <kind> --watch --output-watch-events -o custom-columns=EVENT:.type,NAME:.object.metadata.name
kubectl get events.events.k8s.io --field-selector regarding.name=<name>

# leader election, admission, aggregation
kubectl get lease -A
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations
kubectl get validatingadmissionpolicies,mutatingadmissionpolicies
kubectl get apiservices | grep -v Local
kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa>

# kind and images
docker build -t op:tag . && kind load docker-image op:tag --name <cluster>
```

```rust
// kube-rs essentials
#[derive(CustomResource, KubeSchema, Serialize, Deserialize, Clone, Debug)]
#[kube(group = "g.example.com", version = "v1", kind = "Foo", namespaced, status = "FooStatus",
       shortname = "foo", printcolumn(name = "Ready", type_ = "string", json_path = ".status.ready"),
       scale(spec_replicas_path = ".spec.replicas", status_replicas_path = ".status.replicas"))]
struct FooSpec { #[x_kube(validation = Rule::new("self >= 0"))] replicas: i32 }

let client = Client::try_default().await?;                       // kubeconfig or in-cluster
let api: Api<Foo> = Api::namespaced(client.clone(), "default");
api.patch("x", &PatchParams::apply("my-manager").force(), &Patch::Apply(&obj)).await?;
api.patch_status("x", &PatchParams::default(), &Patch::Merge(json!({"status": s}))).await?;
Controller::new(api_all, watcher::Config::default())
    .owns(Api::<Deployment>::all(client.clone()), watcher::Config::default())
    .shutdown_on_signal()
    .run(reconcile, error_policy, ctx)
    .for_each(|r| async move { /* log */ }).await;
finalizer(&api, "g.example.com/cleanup", obj, |ev| async { match ev { Event::Apply(o) => .., Event::Cleanup(o) => .. } }).await
Ok(Action::requeue(Duration::from_secs(300)))   // or Action::await_change()
```

## 28. Official references

- Extending Kubernetes (overview): https://kubernetes.io/docs/concepts/extend-kubernetes/
- Custom resources: https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/
- Extend the API with CRDs (schemas, defaulting, CEL, subresources, printer columns, selectable fields): https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/
- CRD versioning and conversion webhooks: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/
- CEL in Kubernetes: https://kubernetes.io/docs/reference/using-api/cel/
- Storage version migration: https://kubernetes.io/docs/tasks/manage-kubernetes-objects/storage-version-migration/
- Controllers: https://kubernetes.io/docs/concepts/architecture/controller/ ; operator pattern: https://kubernetes.io/docs/concepts/extend-kubernetes/operator/
- Garbage collection and owner references: https://kubernetes.io/docs/concepts/architecture/garbage-collection/ ; finalizers: https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/
- API conventions (spec/status, conditions): https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md
- Leases and leader election: https://kubernetes.io/docs/concepts/architecture/leases/
- Server-side apply: https://kubernetes.io/docs/reference/using-api/server-side-apply/
- Dynamic admission control (webhooks): https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/
- ValidatingAdmissionPolicy: https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/ ; MutatingAdmissionPolicy: https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/
- API aggregation: https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/ ; configure the aggregation layer: https://kubernetes.io/docs/tasks/extend-kubernetes/configure-aggregation-layer/
- kubectl plugins: https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/ ; Krew: https://krew.sigs.k8s.io/
- Scheduling framework: https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/ ; multiple schedulers: https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/
- Network plugins (CNI): https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/ ; device plugins: https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/ ; DRA: https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/
- Client libraries: https://kubernetes.io/docs/reference/using-api/client-libraries/
- kube-rs: https://kube.rs/ and https://docs.rs/kube/5.3.0/kube/ ; examples: https://github.com/kube-rs/kube/tree/main/examples ; kube-lease-manager: https://docs.rs/kube-lease-manager/
- Kubebuilder book: https://book.kubebuilder.io/ ; Operator SDK: https://sdk.operatorframework.io/ ; controller-runtime: https://github.com/kubernetes-sigs/controller-runtime
- Python client: https://github.com/kubernetes-client/python ; kopf: https://kopf.readthedocs.io/
- metrics-server: https://github.com/kubernetes-sigs/metrics-server
- cert-manager CA injector: https://cert-manager.io/docs/concepts/ca-injector/
