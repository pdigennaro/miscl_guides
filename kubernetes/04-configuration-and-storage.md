# Configuration and storage

An application needs two things from its environment besides CPU and memory: **configuration** (settings, credentials, certificates) and **data that outlives a container**. Kubernetes provides both through objects and volumes. This guide covers ConfigMaps and Secrets (how to create them, every way to consume them, what happens when they change, and what Secrets do *not* protect), the downward API, environment variable expansion, config reloading patterns, volumes of every kind, PersistentVolumes and claims, StorageClasses and dynamic provisioning, volume expansion and snapshots with a CSI driver, external secret managers (Sealed Secrets, External Secrets Operator, Vault), and ends with the orders system's PostgreSQL running on a persistent volume, wired to its configuration and password.

Pods, Deployments and StatefulSets themselves are in [Workloads](02-workloads.md). Encrypting Secrets at rest in etcd, RBAC for Secrets and ServiceAccount tokens in depth are in [Security](06-security.md). Kustomize's ConfigMap generators and Helm's checksum annotations are in [Packaging and delivery](07-packaging-and-delivery.md). Backing up volumes with Velero is in [Production operations](10-production-operations.md).

> **Every example was run.** Each manifest and script starts with a `# file:` comment. The `console` blocks show the real commands and their real output, captured on a local kind cluster (Kubernetes 1.37.0, kind 0.33.0, Docker 29, Linux x86-64). A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (Pod name suffixes, generated volume names, ages). Each block begins with `kubectl config use-context kind-g04` so that you always know which cluster it talks to; with only one cluster that line is harmless.

Versions used (December 2026): kind's bundled local-path-provisioner (`kindest/local-path-provisioner:v20260820`), CSI hostpath driver 1.19.0, external-snapshotter 8.7.1, Sealed Secrets 0.41.2 (Helm chart and `kubeseal`), External Secrets Operator 2.15.0, Stakater Reloader (Helm chart 2.2.21), images `busybox:1.38`, `postgres:18.7-alpine`, `registry:3`.

## Table of Contents

1. [The lab cluster](#1-the-lab-cluster)
2. [Configuration in Kubernetes: the options](#2-configuration-in-kubernetes-the-options)
3. [ConfigMaps: creating them](#3-configmaps-creating-them)
4. [Consuming ConfigMaps: env, envFrom and volumes](#4-consuming-configmaps-env-envfrom-and-volumes)
5. [Updates: what changes and what does not](#5-updates-what-changes-and-what-does-not)
6. [Secrets](#6-secrets)
7. [Pulling private images: `imagePullSecrets`](#7-pulling-private-images-imagepullsecrets)
8. [The downward API](#8-the-downward-api)
9. [Environment variables in depth](#9-environment-variables-in-depth)
10. [Volumes in depth](#10-volumes-in-depth)
11. [Projected volumes](#11-projected-volumes)
12. [Config reloading patterns](#12-config-reloading-patterns)
13. [PersistentVolumes and PersistentVolumeClaims](#13-persistentvolumes-and-persistentvolumeclaims)
14. [StorageClasses and dynamic provisioning](#14-storageclasses-and-dynamic-provisioning)
15. [CSI drivers: volume expansion and snapshots](#15-csi-drivers-volume-expansion-and-snapshots)
16. [Stateful data patterns](#16-stateful-data-patterns)
17. [Secrets outside Git: the options](#17-secrets-outside-git-the-options)
18. [External secret managers](#18-external-secret-managers)
19. [The orders database: PostgreSQL on a persistent volume](#19-the-orders-database-postgresql-on-a-persistent-volume)
20. [Cleaning up](#20-cleaning-up)
21. [Legacy you will still see](#21-legacy-you-will-still-see)
22. [Common pitfalls](#22-common-pitfalls)
23. [Cheat sheet](#23-cheat-sheet)
24. [Official references](#24-official-references)

---

## 1. The lab cluster

One control-plane node and two workers. Two workers matter for storage: a local volume lives on *one* node, and we want to watch the scheduler deal with that.

```yaml
# file: kind-g04.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g04
nodes:
- role: control-plane
- role: worker
- role: worker
```

```console
$ kind create cluster --config kind-g04.yaml
Creating cluster "g04" ...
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
Set kubectl context to "kind-g04"
You can now use your cluster with:

kubectl cluster-info --context kind-g04

<any>
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g04-control-plane condition met
node/g04-worker condition met
node/g04-worker2 condition met
```

## 2. Configuration in Kubernetes: the options

The rule from the twelve-factor app applies: build **one image** and give it its configuration from the environment. Kubernetes offers these channels:

| Mechanism | Holds | Reaches the container as | Changes visible without restart? |
|---|---|---|---|
| `env` with literal values in the Pod spec | non-secret settings | environment variables | no (the Pod spec is the config; changing it replaces Pods) |
| **ConfigMap** | non-secret settings, whole config files | env vars, files in a volume, command arguments | as files: yes, after a delay; as env vars: no |
| **Secret** | passwords, tokens, keys, certificates | env vars or files (tmpfs) | as files: yes; as env vars: no |
| **downward API** | facts about the Pod itself (name, namespace, IP, labels, resource limits) | env vars or files | labels and annotations as files: yes |
| **projected volume** | several of the above in one directory, plus ServiceAccount tokens and cluster trust bundles | files | yes |
| external secret manager | secrets owned outside the cluster (Vault, AWS/Azure/GCP secret stores) | usually synced into Secrets, or mounted by a CSI driver | depends on the tool |

A **ConfigMap** and a **Secret** are both namespaced key/value objects of at most **1 MiB**. Pods can only use those in their **own namespace**. The difference is intent and handling: Secrets are kept off disk on nodes (tmpfs), can be encrypted in etcd, are hidden from `kubectl describe`, and are usually guarded by stricter RBAC. They are **not** encrypted by default ([section 6](#6-secrets)).

## 3. ConfigMaps: creating them

### From literals, files, directories and env files

```sh
# file: config/app.properties
greeting=hello
color=blue
```

```yaml
# file: config/logging.yaml
level: info
format: json
```

```sh
# file: config/app.env
# lines are KEY=VALUE; comments and blank lines are ignored
LOG_LEVEL=debug
FEATURE_X=true
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl create configmap from-literals --from-literal=LOG_LEVEL=info --from-literal=REPLICA_NAME=primary
configmap/from-literals created
$ kubectl create configmap from-files --from-file=config/app.properties --from-file=log.yaml=config/logging.yaml
configmap/from-files created
$ kubectl create configmap from-env-file --from-env-file=config/app.env
configmap/from-env-file created
$ kubectl create configmap from-dir --from-file=config/
configmap/from-dir created
$ kubectl get configmap
NAME               DATA   AGE
from-dir           3      <any>
from-env-file      2      <any>
from-files         2      <any>
from-literals      2      <any>
kube-root-ca.crt   1      <any>
```

`--from-file` stores **one key per file** (the key is the file name, or the name you give before `=`), and the value is the whole file, comments included (the `# file:` header lines of this guide's files end up in the values, which is harmless here). `--from-env-file` parses the file and stores **one key per line**. A directory becomes one key per regular file in it. Compare:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl get configmap from-files -o yaml
apiVersion: v1
data:
  app.properties: |
    # file: config/app.properties
    greeting=hello
    color=blue
  log.yaml: |
    # file: config/logging.yaml
    level: info
    format: json
kind: ConfigMap
metadata:
  creationTimestamp: "<any>"
  name: from-files
  namespace: default
  resourceVersion: "<any>"
  uid: <any>
$ kubectl get configmap from-env-file -o jsonpath='{.data}{"\n"}'
{"FEATURE_X":"true","LOG_LEVEL":"debug"}
```

`kube-root-ca.crt` in the list is created in every namespace by Kubernetes: the cluster's CA certificate, for clients that call the API server.

### Declaratively, in YAML

In a Git repository you write ConfigMaps as manifests. Multi-line values use YAML block scalars (`|` keeps newlines). Values are always **strings**: quote numbers and booleans, or the API server rejects the object.

```yaml
# file: config/cm-app.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "20"             # quoted: data values must be strings
  FEATURE_X: "true"
  app.properties: |
    greeting=hello
    color=blue
  nginx.conf: |
    server {
      listen 8080;
      location / { return 200 "configured\n"; }
    }
binaryData:
  logo.bin: AAEC/w==                # base64; for non-UTF-8 content
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f config/cm-app.yaml
configmap/app-config created
$ kubectl describe configmap app-config
Name:         app-config
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
FEATURE_X:
----
true

LOG_LEVEL:
----
info

MAX_CONNECTIONS:
----
20

app.properties:
----
greeting=hello
color=blue


nginx.conf:
----
server {
  listen 8080;
  location / { return 200 "configured\n"; }
}



BinaryData
====
logo.bin: 4 bytes

Events:  <none>
```

Generating the YAML from files is often easier than hand-writing it: `kubectl create configmap NAME --from-file=... --dry-run=client -o yaml > cm.yaml`. Kustomize's `configMapGenerator` does the same and adds a content hash to the name, which turns every change into a rollout ([guide 07](07-packaging-and-delivery.md)).

### Limits and naming

- **Size**: the whole object, keys and values, must fit in 1 MiB (an etcd limit). Large files belong in an image, a volume or an object store.
- **Keys**: letters, digits, `-`, `_` and `.`. Keys become file names in volumes and variable names with `envFrom`.

```yaml
# file: config/bad-cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bad-value
data:
  replicas: 3                      # not a string
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ head -c 1100000 /dev/zero | tr '\0' 'x' > big.txt
$ kubectl create configmap too-big --from-file=big.txt
error: failed to create configmap: ConfigMap "too-big" is invalid: []: Too long: may not be more than 1048576 bytes
$ kubectl apply -f config/bad-cm.yaml
Error from server (BadRequest): error when creating "config/bad-cm.yaml": ConfigMap in version "v1" cannot be handled as a ConfigMap: json: cannot unmarshal number into Go struct field ConfigMap.data of type string
```

## 4. Consuming ConfigMaps: env, envFrom and volumes

One Pod shows all the ways. `busybox` prints what it got and then sleeps:

```yaml
# file: config/consumer.yaml
apiVersion: v1
kind: Pod
metadata:
  name: consumer
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "echo \"level=$LOG_LEVEL max=$MAX_CONN arg=$1\"; sleep infinity", "--"]
    args: ["$(LOG_LEVEL)"]                 # $(VAR) in args is expanded by Kubernetes
    env:
    - name: LOG_LEVEL                      # one key, renamed or not
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL
    - name: MAX_CONN
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: MAX_CONNECTIONS
    - name: OPTIONAL_SETTING
      valueFrom:
        configMapKeyRef:
          name: does-not-exist
          key: anything
          optional: true                   # missing ConfigMap or key: variable not set, Pod still starts
    envFrom:
    - configMapRef:
        name: from-env-file                # every valid key becomes a variable
      prefix: CFG_                         # optional prefix
    - configMapRef:
        name: app-config                   # all keys, even app.properties (see below)
    volumeMounts:
    - name: config
      mountPath: /etc/app                  # every key becomes a file
      readOnly: true
    - name: nginx
      mountPath: /etc/nginx/conf.d/default.conf
      subPath: nginx.conf                  # one file into an existing directory (never updated!)
  volumes:
  - name: config
    configMap:
      name: app-config
      items:                               # optional: only these keys, with chosen paths
      - key: app.properties
        path: app.properties
      - key: LOG_LEVEL
        path: settings/log-level
        mode: 0400                         # per-file permission
      defaultMode: 0444
  - name: nginx
    configMap:
      name: app-config
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f config/consumer.yaml
pod/consumer created
$ kubectl wait --for=condition=Ready pod/consumer --timeout=120s
pod/consumer condition met
$ kubectl logs consumer
level=info max=20 arg=info
$ kubectl exec consumer -- sh -c 'env | grep -E "^(CFG_|LOG_|MAX|FEATURE|OPTIONAL|app|nginx)" | sort'
CFG_FEATURE_X=true
CFG_LOG_LEVEL=debug
FEATURE_X=true
LOG_LEVEL=info
MAX_CONN=20
MAX_CONNECTIONS=20
app.properties=greeting=hello
nginx.conf=server {
$ kubectl exec consumer -- ls -la /etc/app
total 12
drwxrwxrwx    1 root     root           <any> .
drwxr-xr-x    1 root     root            64 <any> ..
drwxr-xr-x    1 root     root            <any> ..<any>
lrwxrwxrwx    1 root     root            <any> ..data -> ..<any>
lrwxrwxrwx    1 root     root            21 <any> app.properties -> ..data/app.properties
lrwxrwxrwx    1 root     root            15 <any> settings -> ..data/settings
$ kubectl exec consumer -- cat /etc/app/app.properties
greeting=hello
color=blue
$ kubectl exec consumer -- cat /etc/nginx/conf.d/default.conf
server {
  listen 8080;
  location / { return 200 "configured\n"; }
}
```

What to notice:

- `env` with `configMapKeyRef` picks single keys and can rename them; `envFrom` imports **every** key, optionally prefixed. Surprise: that includes `app.properties` and `nginx.conf`, multi-line values and all. Since Kubernetes 1.34 (`RelaxedEnvironmentVariableValidation`, now GA) a variable name may be any printable ASCII except `=`; older clusters skipped such keys with an `InvalidEnvironmentVariableNames` event. Most shells cannot use such names (`$app.properties` does not work), but they are in the process environment. Keep file-like keys and variable-like keys in different ConfigMaps, or use `env` for the variables.
- If the same variable comes from `envFrom` and `env`, **`env` wins**; between two `envFrom` sources the last one wins. Here `LOG_LEVEL` is `info` from `env`, although `app-config` (via `envFrom`) also has it.
- `$(LOG_LEVEL)` in `args` was replaced by Kubernetes before the container started, so the shell received `info` as `$1`.
- A volume shows each key as a file. The files are **symlinks** through `..data` into a hidden timestamped directory: on update the kubelet writes a new timestamped directory and then switches the `..data` link in one atomic rename, so a reader never sees half the files updated. Applications that watch files with inotify must watch `..data` (or the directory), not the file.
- `items` chooses keys and paths; `defaultMode` and `mode` set permissions (octal in YAML: `0444`; JSON has no octal, write `292` there).
- A missing ConfigMap referenced **without** `optional: true` blocks the Pod in `CreateContainerConfigError` (for env) or `ContainerCreating` (for volumes) until it appears.

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl run missing-cm --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"missing-cm","image":"busybox:1.38","command":["sleep","infinity"],"envFrom":[{"configMapRef":{"name":"nope"}}]}]}}'
pod/missing-cm created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CreateContainerConfigError pod/missing-cm --timeout=60s
pod/missing-cm condition met
$ kubectl get pod missing-cm -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
configmap "nope" not found
$ kubectl create configmap nope --from-literal=A=1
configmap/nope created
$ kubectl wait --for=condition=Ready pod/missing-cm --timeout=60s
pod/missing-cm condition met
```

The kubelet retries, and the Pod started by itself once the ConfigMap existed. This is a common sight when manifests are applied in the wrong order.

## 5. Updates: what changes and what does not

Change a ConfigMap and look at the running Pod:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl patch configmap app-config --type merge -p '{"data":{"LOG_LEVEL":"debug","app.properties":"greeting=hi\ncolor=green\n","nginx.conf":"changed\n"}}'
configmap/app-config patched
$ kubectl exec consumer -- sh -c 'until grep -q green /etc/app/app.properties; do sleep 2; done; cat /etc/app/app.properties /etc/app/settings/log-level; echo'
greeting=hi
color=green
debug
$ kubectl exec consumer -- sh -c 'echo "env LOG_LEVEL=$LOG_LEVEL"'
env LOG_LEVEL=info
$ kubectl exec consumer -- cat /etc/nginx/conf.d/default.conf
server {
  listen 8080;
  location / { return 200 "configured\n"; }
}
```

| Consumed as | Updated in a running container? |
|---|---|
| volume (whole ConfigMap or `items`) | **yes**, eventually: the kubelet syncs it on its periodic sync (up to about a minute plus its cache TTL) |
| volume with **`subPath`** | **no**, never |
| environment variable (`env`, `envFrom`) | **no**: the environment of a process is fixed when it starts |
| `$(VAR)` in `command`/`args` | **no** |

So "update the ConfigMap" only reaches an application if it reads mounted files *and* re-reads them. Everything else needs new Pods. The usual way is a rollout:

```yaml
# file: config/deploy-env.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: env-app
spec:
  replicas: 1
  selector:
    matchLabels: {app: env-app}
  template:
    metadata:
      labels: {app: env-app}
    spec:
      containers:
      - name: app
        image: busybox:1.38
        command: ["sh", "-c", "trap 'exit 0' TERM; echo started with LOG_LEVEL=$LOG_LEVEL; sleep infinity & wait"]
        envFrom:
        - configMapRef: {name: app-config}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f config/deploy-env.yaml
deployment.apps/env-app created
$ kubectl rollout status deployment/env-app --timeout=120s
...
deployment "env-app" successfully rolled out
$ kubectl logs deployment/env-app
started with LOG_LEVEL=debug
$ kubectl patch configmap app-config --type merge -p '{"data":{"LOG_LEVEL":"warn"}}'
configmap/app-config patched
$ kubectl rollout restart deployment/env-app
deployment.apps/env-app restarted
$ kubectl rollout status deployment/env-app --timeout=120s
...
deployment "env-app" successfully rolled out
$ until [ "$(kubectl get pods -l app=env-app --no-headers | wc -l)" -eq 1 ]; do sleep 1; done
$ kubectl logs deployment/env-app
started with LOG_LEVEL=warn
```

The `trap` makes the shell exit on `SIGTERM` (a shell running as PID 1 ignores it otherwise, and the old Pod would hang around for the 30-second grace period, see [guide 02](02-workloads.md)). `kubectl rollout restart` sets an annotation (`kubectl.kubernetes.io/restartedAt`) on the Pod template, which changes the template and starts a normal rolling update. Tools automate this: a **hash of the config in the Pod template** (Helm's `checksum/config` annotation, Kustomize's hashed names) or a controller such as **Reloader** ([section 12](#12-config-reloading-patterns)).

### Immutable ConfigMaps

`immutable: true` freezes `data` and `binaryData`. The kubelet then stops watching the object, which removes load from the API server in clusters with many Pods, and nobody can change the config of running Pods by accident. To change it, create a new ConfigMap with a new name (e.g. `app-config-v2`) and point the Deployment to it, which is a rollout with a clean rollback path.

```yaml
# file: config/cm-immutable.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-v1
immutable: true
data:
  LOG_LEVEL: "info"
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f config/cm-immutable.yaml
configmap/app-config-v1 created
$ kubectl patch configmap app-config-v1 --type merge -p '{"data":{"LOG_LEVEL":"debug"}}'
The ConfigMap "app-config-v1" is invalid: data: Forbidden: field is immutable when `immutable` is set
```

The only way back is deleting and recreating the object (and Pods that mounted it keep the old content until they restart).

## 6. Secrets

A **Secret** looks like a ConfigMap whose values are base64-encoded. It has a **type** that documents (and for some types validates) its keys:

| Type | Required keys | Created with |
|---|---|---|
| `Opaque` (default) | any | `kubectl create secret generic` |
| `kubernetes.io/tls` | `tls.crt`, `tls.key` | `kubectl create secret tls` |
| `kubernetes.io/dockerconfigjson` | `.dockerconfigjson` | `kubectl create secret docker-registry` |
| `kubernetes.io/basic-auth` | `username` and/or `password` | YAML |
| `kubernetes.io/ssh-auth` | `ssh-privatekey` | YAML |
| `kubernetes.io/service-account-token` | filled in by Kubernetes | legacy long-lived tokens; prefer projected tokens ([section 11](#11-projected-volumes)) |
| `bootstrap.kubernetes.io/token` | token fields | node bootstrap (kubeadm) |

### Creating Secrets

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl create secret generic db-credentials --from-literal=username=orders --from-literal=password='S3cr3t!pass'
secret/db-credentials created
$ kubectl get secret db-credentials -o yaml
apiVersion: v1
data:
  password: UzNjcjN0IXBhc3M=
  username: b3JkZXJz
kind: Secret
metadata:
  creationTimestamp: "<any>"
  name: db-credentials
  namespace: default
  resourceVersion: "<any>"
  uid: <any>
type: Opaque
$ kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 -d; echo
S3cr3t!pass
$ kubectl describe secret db-credentials
Name:         db-credentials
Namespace:    default
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
password:  11 bytes
username:  6 bytes
```

**Base64 is an encoding, not encryption.** Anyone who can `get` the Secret can read it, as you just did. `describe` hides the values, which only protects against shoulder-surfing. Note the single quotes around the password on the command line: without them the shell would interpret `!`.

In YAML, `stringData` takes plain text and the API server encodes it into `data` on write. It is the convenient way to write a manifest, but a manifest with real secrets in it must not go to Git ([section 18](#18-external-secret-managers) shows the alternatives):

```yaml
# file: secrets/basic-auth.yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-basic-auth
type: kubernetes.io/basic-auth
stringData:                        # plain text in, base64 in storage
  username: admin
  password: "correct horse battery staple"
```

```yaml
# file: secrets/bad-tls.yaml
apiVersion: v1
kind: Secret
metadata:
  name: broken-tls
type: kubernetes.io/tls
stringData:
  tls.crt: "not really a certificate"   # tls.key is missing
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f secrets/basic-auth.yaml
secret/api-basic-auth created
$ kubectl get secret api-basic-auth -o jsonpath='{.data.password}{"\n"}'
Y29ycmVjdCBob3JzZSBiYXR0ZXJ5IHN0YXBsZQ==
$ kubectl apply -f secrets/bad-tls.yaml
The Secret "broken-tls" is invalid: data[tls.key]: Required value
$ openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj '/CN=orders.example.test' -keyout tls.key -out tls.crt 2>/dev/null
$ kubectl create secret tls orders-tls --cert=tls.crt --key=tls.key
secret/orders-tls created
$ kubectl get secrets
NAME             TYPE                       DATA   AGE
api-basic-auth   kubernetes.io/basic-auth   2      <any>
db-credentials   Opaque                     2      <any>
orders-tls       kubernetes.io/tls          2      <any>
```

Typed Secrets catch missing keys; they do not check the *content* (an invalid certificate in `tls.crt` is accepted).

### Consuming Secrets: files and environment variables

Exactly like ConfigMaps: `secretKeyRef` in `env`, `secretRef` in `envFrom`, or a `secret` volume.

```yaml
# file: secrets/consumer.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-consumer
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef: {name: db-credentials, key: username}
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef: {name: db-credentials, key: password}
    volumeMounts:
    - name: creds
      mountPath: /etc/creds
      readOnly: true
    - name: tls
      mountPath: /etc/tls
      readOnly: true
  volumes:
  - name: creds
    secret:
      secretName: db-credentials
      defaultMode: 0400            # owner read-only
  - name: tls
    secret:
      secretName: orders-tls
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f secrets/consumer.yaml
pod/secret-consumer created
$ kubectl wait --for=condition=Ready pod/secret-consumer --timeout=120s
pod/secret-consumer condition met
$ kubectl exec secret-consumer -- sh -c 'echo "$DB_USER / $DB_PASSWORD"'
orders / S3cr3t!pass
$ kubectl exec secret-consumer -- sh -c 'ls -lL /etc/creds; cat /etc/creds/password; echo'
total 8
-r--------    1 root     root            11 <any> password
-r--------    1 root     root             6 <any> username
S3cr3t!pass
$ kubectl exec secret-consumer -- sh -c 'mount | grep -E "/etc/(creds|tls)"'
tmpfs on /etc/creds type tmpfs (ro,seclabel,relatime,size=32774760k,inode64,noswap)
tmpfs on /etc/tls type tmpfs (ro,seclabel,relatime,size=32774760k,inode64,noswap)
$ kubectl exec secret-consumer -- ls /etc/tls
tls.crt
tls.key
$ kubectl describe pod secret-consumer | grep -A 2 'Environment:'
    Environment:
      DB_USER:      <set to the key 'username' in secret 'db-credentials'>  Optional: false
      DB_PASSWORD:  <set to the key 'password' in secret 'db-credentials'>  Optional: false
```

Secret volumes are **tmpfs** (in memory on the node, never written to the node's disk), and the kubelet only fetches a Secret for nodes that run a Pod using it. `describe` shows where an env var comes from, not its value.

### Files or environment variables?

Prefer **files** for secrets:

- Environment variables leak easily: they are inherited by every child process, printed by crash handlers and debug pages, visible in `/proc/PID/environ` to anyone who can read the process, and often logged by frameworks at startup.
- Files can be rotated without a restart (volume updates work for Secrets as for ConfigMaps, except with `subPath`), and permissions (`defaultMode`) restrict them.
- Many tools support a `*_FILE` convention (`POSTGRES_PASSWORD_FILE=/run/secrets/db-password`): the official PostgreSQL image is one of them ([section 19](#19-the-orders-database-postgresql-on-a-persistent-volume)).

### What a Secret does and does not protect

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl -n kube-system exec etcd-g04-control-plane -- etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt --key /etc/kubernetes/pki/etcd/server.key get /registry/secrets/default/db-credentials | grep -a -o 'S3cr3t!pass'
S3cr3t!pass
```

That is the password, read straight from **etcd**, in plain text: by default the API server stores Secrets unencrypted. Protecting Secrets is a stack of measures, all covered in [guide 06](06-security.md):

1. **Encryption at rest** in etcd (`EncryptionConfiguration`, ideally with a KMS v2 provider so the key is outside the cluster). Managed clusters usually encrypt etcd disks and offer envelope encryption with a cloud KMS.
2. **RBAC**: `get`, `list` and `watch` on Secrets are powerful. `list` returns all values of a namespace. Anyone who can create a Pod in a namespace can mount any Secret of that namespace, so "can create Pods" means "can read Secrets".
3. **Keep them out of Git and CI logs**: Sealed Secrets, External Secrets Operator, SOPS, or a CSI secrets driver ([section 18](#18-external-secret-managers)).
4. **Limit exposure in the Pod**: files rather than env vars, `readOnly`, tight `defaultMode`, `automountServiceAccountToken: false` where the API is not needed.

Like ConfigMaps, Secrets are limited to 1 MiB and can be made `immutable: true`.

## 7. Pulling private images: `imagePullSecrets`

The kubelet pulls images, and for a private registry it needs credentials: a `kubernetes.io/dockerconfigjson` Secret, referenced by the Pod's `imagePullSecrets` or by its ServiceAccount. Let's build a private registry with a password, next to the kind nodes. `registry:3` is the CNCF Distribution registry; `htpasswd` (from the `httpd` image) creates the bcrypt password file it wants.

```console
$ mkdir -p registry dockercfg
$ docker pull -q httpd:2.4-alpine > /dev/null
$ docker run --rm --entrypoint htpasswd httpd:2.4-alpine -Bbn puller 'pull-me-1' > registry/htpasswd
$ docker run -d --quiet --name g04-registry --network kind -p 127.0.0.1:54401:5000 -v "$PWD/registry:/auth:ro,z" -e REGISTRY_AUTH=htpasswd -e REGISTRY_AUTH_HTPASSWD_REALM=guide -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd registry:3 > /dev/null
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:54401/v2/
401
```

The registry answers `401`: it wants credentials. (The `z` mount option relabels the directory for SELinux, which hosts such as Fedora, RHEL and openSUSE enforce; without it the registry cannot read the password file. It is ignored elsewhere.) Next we push an image into it. `DOCKER_CONFIG` keeps the login out of your personal `~/.docker/config.json`:

```console
$ docker pull -q busybox:1.38 > /dev/null
$ docker tag busybox:1.38 localhost:54401/tools/busybox:1.38
$ echo 'pull-me-1' | DOCKER_CONFIG=$PWD/dockercfg docker login localhost:54401 -u puller --password-stdin 2>/dev/null | tail -n 1
Login Succeeded
$ DOCKER_CONFIG=$PWD/dockercfg docker push -q localhost:54401/tools/busybox:1.38 2>/dev/null | head -n 1
localhost:54401/tools/busybox:1.38
```

Inside the cluster, `localhost:54401` would mean the node itself. A `hosts.toml` file in each node's containerd configuration redirects that registry name to the registry container (this is kind's documented local-registry recipe; kind 0.27 and newer node images already enable `/etc/containerd/certs.d`). kind's recipe uses the container *name*; we use its IP because on this Docker setup the nodes' resolver did not always resolve container names:

```console
$ REG_IP=$(docker inspect -f '{{.NetworkSettings.Networks.kind.IPAddress}}' g04-registry); for n in g04-control-plane g04-worker g04-worker2; do docker exec $n mkdir -p /etc/containerd/certs.d/localhost:54401; printf '[host."http://%s:5000"]\n' "$REG_IP" | docker exec -i $n cp /dev/stdin /etc/containerd/certs.d/localhost:54401/hosts.toml; done
$ docker exec g04-worker cat /etc/containerd/certs.d/localhost:54401/hosts.toml
[host."http://172.18.0.<any>:5000"]
```

Now a Pod without credentials:

```yaml
# file: secrets/private-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-nocreds
spec:
  containers:
  - name: app
    image: localhost:54401/tools/busybox:1.38
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f secrets/private-pod.yaml
pod/private-nocreds created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=ErrImagePull pod/private-nocreds --timeout=120s
pod/private-nocreds condition met
$ kubectl get events --field-selector involvedObject.name=private-nocreds,reason=Failed -o jsonpath='{range .items[*]}{.message}{"\n"}{end}' | grep -o -m 1 'pull access denied.*'
pull access denied, repository does not exist or may require authorization: authorization failed: no basic auth credentials
```

Create the pull Secret and reference it:

```yaml
# file: secrets/private-pod-creds.yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-withcreds
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: localhost:54401/tools/busybox:1.38
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl create secret docker-registry regcred --docker-server=localhost:54401 --docker-username=puller --docker-password='pull-me-1'
secret/regcred created
$ kubectl get secret regcred -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | jq '.auths | keys'
[
  "localhost:54401"
]
$ kubectl apply -f secrets/private-pod-creds.yaml
pod/private-withcreds created
$ kubectl wait --for=condition=Ready pod/private-withcreds --timeout=120s
pod/private-withcreds condition met
$ kubectl get events --field-selector involvedObject.name=private-withcreds,reason=Pulled -o jsonpath='{.items[0].message}{"\n"}' | cut -d ' ' -f 1-4
Successfully pulled image "localhost:54401/tools/busybox:1.38"
```

Rather than adding `imagePullSecrets` to every Pod, attach the Secret to the namespace's **ServiceAccount**; every Pod that uses that ServiceAccount (all Pods using `default`, unless they name another) gets it automatically:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'
serviceaccount/default patched
$ kubectl delete pod private-nocreds --now
pod "private-nocreds" deleted from default namespace
$ kubectl apply -f secrets/private-pod.yaml
pod/private-nocreds created
$ kubectl wait --for=condition=Ready pod/private-nocreds --timeout=120s
pod/private-nocreds condition met
$ kubectl get pod private-nocreds -o jsonpath='{.spec.imagePullSecrets}{"\n"}'
[{"name":"regcred"}]
```

The ServiceAccount admission plugin copied the Secret reference into the Pod at creation time. Notes:

- Pull Secrets work per namespace; tools like the External Secrets Operator or Kyverno can copy them across namespaces.
- On managed clusters, nodes usually pull from the provider's registry with the **node's cloud identity** (ECR with an IAM role, ACR with a managed identity, Artifact Registry with a service account), without any Secret. The kubelet **credential provider** plugins implement that, and they can also receive the Pod's ServiceAccount token, for per-workload pull identity (`KubeletServiceAccountTokenForCredentialProviders`, beta and on by default in 1.37).
- Once an image is on a node, another Pod on that node may use it **without** credentials when `imagePullPolicy` is `IfNotPresent`. The `KubeletEnsureSecretPulledImages` feature (beta and on by default in 1.37) makes the kubelet re-verify credentials for cached images.

## 8. The downward API

The **downward API** gives a container facts about its own Pod without calling the Kubernetes API (and without needing RBAC permissions to do so). Two forms:

- **`fieldRef`**: Pod fields. As env vars: `metadata.name`, `metadata.namespace`, `metadata.uid`, `metadata.labels['KEY']`, `metadata.annotations['KEY']`, `spec.nodeName`, `spec.serviceAccountName`, `status.podIP`, `status.podIPs`, `status.hostIP`, `status.hostIPs`. As files: also *all* labels (`metadata.labels`) and annotations.
- **`resourceFieldRef`**: the container's `requests` and `limits` (CPU, memory, ephemeral storage), with a `divisor` for the unit.

```yaml
# file: downward/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: downward
  labels:
    app: orders-api
    track: stable
  annotations:
    build: "2026-12-08"
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
      limits: {cpu: 500m, memory: 128Mi}
    env:
    - name: POD_NAME
      valueFrom: {fieldRef: {fieldPath: metadata.name}}
    - name: POD_NAMESPACE
      valueFrom: {fieldRef: {fieldPath: metadata.namespace}}
    - name: POD_IP
      valueFrom: {fieldRef: {fieldPath: status.podIP}}
    - name: NODE_NAME
      valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
    - name: APP_LABEL
      valueFrom: {fieldRef: {fieldPath: "metadata.labels['app']"}}
    - name: CPU_LIMIT_MILLICORES
      valueFrom:
        resourceFieldRef: {containerName: app, resource: limits.cpu, divisor: 1m}
    - name: MEMORY_LIMIT_MIB
      valueFrom:
        resourceFieldRef: {containerName: app, resource: limits.memory, divisor: 1Mi}
    volumeMounts:
    - name: podinfo
      mountPath: /etc/podinfo
  volumes:
  - name: podinfo
    downwardAPI:
      items:
      - path: labels
        fieldRef: {fieldPath: metadata.labels}
      - path: annotations
        fieldRef: {fieldPath: metadata.annotations}
      - path: mem-request
        resourceFieldRef: {containerName: app, resource: requests.memory, divisor: 1Mi}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f downward/pod.yaml
pod/downward created
$ kubectl wait --for=condition=Ready pod/downward --timeout=120s
pod/downward condition met
$ kubectl exec downward -- sh -c 'env | grep -E "^(POD_|NODE_|APP_|CPU_|MEMORY_)" | sort'
APP_LABEL=orders-api
CPU_LIMIT_MILLICORES=500
MEMORY_LIMIT_MIB=128
NODE_NAME=g04-worker<any>
POD_IP=10.244.<any>
POD_NAME=downward
POD_NAMESPACE=default
$ kubectl exec downward -- sh -c 'cat /etc/podinfo/labels; echo; cat /etc/podinfo/mem-request; echo'
app="orders-api"
track="stable"
64
$ kubectl label pod downward track=canary --overwrite
pod/downward labeled
$ kubectl exec downward -- sh -c 'until grep -q canary /etc/podinfo/labels; do sleep 2; done; cat /etc/podinfo/labels; echo'
app="orders-api"
track="canary"
```

Typical uses: the Pod name as a unique instance id in logs and metrics, the namespace for building names, the node name for topology-aware behavior, and the CPU limit to size thread pools (runtimes such as the JVM and .NET read cgroup limits themselves, but many others do not; `GOMAXPROCS` in Go is the classic case). Label and annotation files are updated in place, like ConfigMap volumes; env vars are fixed at start.

## 9. Environment variables in depth

### Expansion with `$(VAR)`

In `command`, `args` and `env[].value`, Kubernetes replaces `$(NAME)` with the value of a variable **defined earlier in the same container's `env` list** (or by `envFrom`). Rules worth knowing:

- Order matters inside `env`: a variable can only use variables listed **before** it.
- An undefined reference is left as is, literally `$(NOPE)`.
- `$$(NAME)` escapes to a literal `$(NAME)`.
- Shell syntax `$NAME` or `${NAME}` is **not** touched by Kubernetes; it is expanded later by a shell, if your command runs one.

```yaml
# file: env/expansion.yaml
apiVersion: v1
kind: Pod
metadata:
  name: expansion
spec:
  restartPolicy: Never
  containers:
  - name: app
    image: busybox:1.38
    env:
    - name: DB_HOST
      value: postgres.orders.svc.cluster.local
    - name: DB_PORT
      value: "5432"
    - name: DATABASE_URL                                   # built from the two above
      value: "postgres://orders@$(DB_HOST):$(DB_PORT)/orders"
    - name: TOO_EARLY
      value: "$(LATER)"                                    # LATER is defined below: not expanded
    - name: LATER
      value: "late"
    - name: ESCAPED
      value: "$$(DB_HOST)"                                 # literal $(DB_HOST)
    command: ["sh", "-c"]
    args:
    - |
      echo "url=$DATABASE_URL"
      echo "too_early=$TOO_EARLY"
      echo "escaped=$ESCAPED"
      echo "k8s-expanded arg: $(DB_PORT)"
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f env/expansion.yaml
pod/expansion created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/expansion --timeout=120s
pod/expansion condition met
$ kubectl logs expansion
url=postgres://orders@postgres.orders.svc.cluster.local:5432/orders
too_early=$(LATER)
escaped=$(DB_HOST)
k8s-expanded arg: 5432
```

The last line shows two layers: Kubernetes turned `$(DB_PORT)` into `5432` inside the script text before the shell ever saw it.

### Variables from a file: `fileKeyRef`

A newer option (feature `EnvFiles`, beta and on by default since Kubernetes 1.35) reads a variable from a `KEY=VALUE` file that an **init container** wrote into an `emptyDir`. It lets a setup step compute configuration (fetch a token, render a value) and hand it to the main container as an environment variable, without a wrapper script:

```yaml
# file: env/envfile.yaml
apiVersion: v1
kind: Pod
metadata:
  name: envfile
spec:
  restartPolicy: Never
  initContainers:
  - name: setup
    image: busybox:1.38
    command: ["sh", "-c", "printf \"BUILD_ID='%s'\\nREGION='eu-south-1'\\n\" $((1000 + 42)) > /config/vars.env"]
    volumeMounts:
    - {name: config, mountPath: /config}
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "echo build=$BUILD_ID region=$REGION"]
    env:
    - name: BUILD_ID
      valueFrom:
        fileKeyRef:
          volumeName: config        # an emptyDir volume of this Pod
          path: vars.env
          key: BUILD_ID
    - name: REGION
      valueFrom:
        fileKeyRef: {volumeName: config, path: vars.env, key: REGION}
  volumes:
  - name: config
    emptyDir: {}
```

The file format is a strict subset of shell syntax: `KEY='value'` with **single quotes required**. `KEY=value` or double quotes are rejected and the container fails with `CreateContainerConfigError: couldn't parse env file` (we hit exactly that on the first try).

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f env/envfile.yaml
pod/envfile created
$ kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/envfile --timeout=120s
pod/envfile condition met
$ kubectl logs envfile -c app
build=1042 region=eu-south-1
```

## 10. Volumes in depth

A container's own filesystem is thrown away when the container restarts. A **volume** is a directory that belongs to the **Pod**: every container of the Pod can mount it, and it survives container restarts. Whether it survives the *Pod* depends on its type.

| Volume type | Lifetime | Typical use |
|---|---|---|
| `emptyDir` | the Pod | scratch space, caches, sharing files between containers |
| `emptyDir` with `medium: Memory` | the Pod (RAM, counts against memory) | fast scratch, secrets you must not write to disk |
| `configMap`, `secret`, `downwardAPI`, `projected` | the Pod (content from the API) | configuration |
| `persistentVolumeClaim` | independent of the Pod | databases, uploads, anything to keep |
| `ephemeral` (generic ephemeral volume) | the Pod, but provisioned like a PVC | large scratch space from a StorageClass |
| `image` | the Pod (read-only OCI image content) | models, static data shipped as images |
| `hostPath` | the node | node agents only; dangerous elsewhere |
| CSI inline (`csi`) | the Pod | special drivers (Secrets Store CSI) |

Volume types for cloud disks and network file systems (`awsElasticBlockStore`, `azureDisk`, `gcePersistentDisk`, `cephfs`, `rbd`, `glusterfs`, `portworxVolume`...) were removed or redirected to CSI drivers ("CSI migration"); in new manifests you reach them through PVCs and StorageClasses.

### `emptyDir`: sharing files between containers

```yaml
# file: volumes/emptydir.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  containers:
  - name: writer
    image: busybox:1.38
    command: ["sh", "-c", "i=0; while true; do if [ -f /data/crash ]; then rm /data/crash; exit 1; fi; i=$((i+1)); echo \"line $i\" >> /data/log.txt; sleep 1; done"]
    volumeMounts:
    - {name: scratch, mountPath: /data}
  - name: reader
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: scratch, mountPath: /input, readOnly: true}
  - name: ram
    image: busybox:1.38
    command: ["sleep", "infinity"]
    resources:
      limits: {memory: 64Mi}
    volumeMounts:
    - {name: fast, mountPath: /fast}
  volumes:
  - name: scratch
    emptyDir:
      sizeLimit: 100Mi             # the kubelet evicts the Pod if it grows beyond this
  - name: fast
    emptyDir:
      medium: Memory               # tmpfs
      sizeLimit: 32Mi
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f volumes/emptydir.yaml
pod/shared created
$ kubectl wait --for=condition=Ready pod/shared --timeout=120s
pod/shared condition met
$ kubectl exec shared -c reader -- sh -c 'until [ -s /input/log.txt ]; do sleep 1; done; head -n 1 /input/log.txt'
line 1
$ kubectl exec shared -c reader -- sh -c 'echo test > /input/x' ; echo "exit code $?"
sh: line 0: can't create /input/x: Read-only file system
command terminated with exit code 1
exit code 1
$ kubectl exec shared -c ram -- df -h /fast
Filesystem                Size      Used Available Use% Mounted on
tmpfs                    32.0M         0     32.0M   0% /fast
$ kubectl exec shared -c writer -- touch /data/crash
$ kubectl wait --for=jsonpath='{.status.containerStatuses[?(@.name=="writer")].restartCount}'=1 pod/shared --timeout=60s
pod/shared condition met
$ kubectl exec shared -c reader -- head -n 1 /input/log.txt
line 1
```

The writer exits with an error when it finds `/data/crash` (a simulated crash), the kubelet restarts it, and its file is still there: an `emptyDir` lives as long as the **Pod**. It is deleted when the Pod is deleted (or evicted, or rescheduled after a node failure). A `Memory` emptyDir is a tmpfs: fast, and what you write there counts toward the container's **memory** limit, so a big file can get the container OOM-killed. Without `sizeLimit`, a memory-backed volume can grow up to the Pod's memory limit.

### `hostPath`: the node's filesystem (handle with care)

`hostPath` mounts a file or directory of the **node** into the Pod. It is meant for system agents (log collectors reading `/var/log`, CNI and CSI plugins, monitoring agents), not applications:

- Data stays on one node: a rescheduled Pod lands elsewhere and sees a different (empty) directory.
- It is a security hole: write access to paths such as `/`, `/etc`, `/var/lib/kubelet` or the container runtime socket is equivalent to root on the node. The Pod Security Standards **Baseline** level forbids `hostPath` entirely ([guide 06](06-security.md)).
- `type` checks the path: `Directory`, `DirectoryOrCreate`, `File`, `FileOrCreate`, `Socket`, `CharDevice`, `BlockDevice`; empty means no check.

```yaml
# file: volumes/hostpath.yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-peek
spec:
  nodeName: g04-worker             # pinned, to make the point about node-local data
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: node-etc, mountPath: /host-etc, readOnly: true}
  volumes:
  - name: node-etc
    hostPath:
      path: /etc
      type: Directory
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f volumes/hostpath.yaml
pod/node-peek created
$ kubectl wait --for=condition=Ready pod/node-peek --timeout=120s
pod/node-peek condition met
$ kubectl exec node-peek -- cat /host-etc/hostname
g04-worker
$ kubectl exec node-peek -- sh -c 'ls /host-etc/kubernetes'
kubelet.conf
manifests
pki
```

A Pod read the node's hostname and saw its Kubernetes configuration directory. With write access and `/` instead of `/etc`, it could have replaced the kubelet's configuration. Use `readOnly: true`, the narrowest path, and admission policies that restrict `hostPath` to the namespaces of system agents.

### `subPath` and `subPathExpr`

`subPath` mounts a single file or subdirectory of a volume instead of its root. You saw it with a ConfigMap (and that `subPath` mounts never receive updates). It is also how several containers or Pods share one volume in separate directories. `subPathExpr` builds the path from environment variables, typically the Pod name:

```yaml
# file: volumes/subpathexpr.yaml
apiVersion: v1
kind: Pod
metadata:
  name: per-pod-dir
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "echo hello from $POD_NAME > /logs/hello.txt; sleep infinity"]
    env:
    - name: POD_NAME
      valueFrom: {fieldRef: {fieldPath: metadata.name}}
    volumeMounts:
    - name: logs
      mountPath: /logs
      subPathExpr: $(POD_NAME)     # each Pod writes into its own subdirectory
  - name: inspector
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: logs, mountPath: /all-logs}
  volumes:
  - name: logs
    emptyDir: {}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f volumes/subpathexpr.yaml
pod/per-pod-dir created
$ kubectl wait --for=condition=Ready pod/per-pod-dir --timeout=120s
pod/per-pod-dir condition met
$ kubectl exec per-pod-dir -c inspector -- sh -c 'until [ -f /all-logs/per-pod-dir/hello.txt ]; do sleep 1; done; find /all-logs -type f; cat /all-logs/per-pod-dir/hello.txt'
/all-logs/per-pod-dir/hello.txt
hello from per-pod-dir
```

### Generic ephemeral volumes

An `ephemeral` volume is a PVC created *for* the Pod from a template and deleted *with* it. It gives you scratch space with the features of a StorageClass (size, performance class, a real disk instead of the node's root filesystem), which matters for caches and big temporary files that would overflow `emptyDir`:

```yaml
# file: volumes/ephemeral.yaml
apiVersion: v1
kind: Pod
metadata:
  name: scratch-pvc
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "df -h /scratch | tail -n 1; sleep infinity"]
    volumeMounts:
    - {name: scratch, mountPath: /scratch}
  volumes:
  - name: scratch
    ephemeral:
      volumeClaimTemplate:
        spec:
          accessModes: [ReadWriteOnce]
          storageClassName: standard
          resources:
            requests: {storage: 1Gi}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f volumes/ephemeral.yaml
pod/scratch-pvc created
$ kubectl wait --for=condition=Ready pod/scratch-pvc --timeout=180s
pod/scratch-pvc condition met
$ kubectl get pvc scratch-pvc-scratch -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,OWNER-KIND:.metadata.ownerReferences[0].kind,OWNER:.metadata.ownerReferences[0].name
NAME                  STATUS   OWNER-KIND   OWNER
scratch-pvc-scratch   Bound    Pod          scratch-pvc
$ kubectl delete pod scratch-pvc
pod "scratch-pvc" deleted from default namespace
$ kubectl wait --for=delete pvc/scratch-pvc-scratch --timeout=60s > /dev/null
$ kubectl get pvc scratch-pvc-scratch
Error from server (NotFound): persistentvolumeclaims "scratch-pvc-scratch" not found
```

The PVC is named `POD-VOLUME` and owned by the Pod, so the garbage collector deleted it with the Pod.

### Image volumes

An `image` volume mounts the content of an OCI image (or artifact) read-only, without running it. It is stable in Kubernetes 1.37 and needs a container runtime that supports it (containerd 2.1+, CRI-O). It separates large data (a machine-learning model, a static website, plugins) from the application image, so each can be built and versioned on its own:

```yaml
# file: volumes/image.yaml
apiVersion: v1
kind: Pod
metadata:
  name: image-volume
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - name: site
      mountPath: /site
  volumes:
  - name: site
    image:
      reference: nginx:1.29-alpine   # any image; here we only want its files
      pullPolicy: IfNotPresent
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f volumes/image.yaml
pod/image-volume created
$ kubectl wait --for=condition=Ready pod/image-volume --timeout=180s
pod/image-volume condition met
$ kubectl exec image-volume -- ls /site/usr/share/nginx/html
50x.html
index.html
$ kubectl exec image-volume -- sh -c 'touch /site/x' ; echo "exit code $?"
touch: /site/x: Read-only file system
command terminated with exit code 1
exit code 1
```

## 11. Projected volumes

A `projected` volume merges several sources into **one directory**: `configMap`, `secret`, `downwardAPI`, `serviceAccountToken` and `clusterTrustBundle`. This is also how every Pod gets its API credentials: the automatically mounted `/var/run/secrets/kubernetes.io/serviceaccount` is a projected volume with a short-lived, audience-bound token, the cluster CA and the namespace.

```yaml
# file: projected/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: projected
  labels: {app: projected-demo}
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: all-in-one, mountPath: /etc/app, readOnly: true}
  volumes:
  - name: all-in-one
    projected:
      defaultMode: 0440
      sources:
      - configMap:
          name: app-config
          items: [{key: app.properties, path: app.properties}]
      - secret:
          name: db-credentials
          items: [{key: password, path: secrets/db-password}]
      - downwardAPI:
          items:
          - path: labels
            fieldRef: {fieldPath: metadata.labels}
      - serviceAccountToken:
          audience: vault                  # a token meant for another system, not the API server
          expirationSeconds: 3600
          path: tokens/vault-token
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f projected/pod.yaml
pod/projected created
$ kubectl wait --for=condition=Ready pod/projected --timeout=120s
pod/projected condition met
$ kubectl exec projected -- sh -c 'cd /etc/app && find -L . -name "..*" -prune -o -type f -print | sort'
./app.properties
./labels
./secrets/db-password
./tokens/vault-token
$ kubectl exec projected -- sh -c 'cut -d. -f2 /etc/app/tokens/vault-token' | base64 -d 2>/dev/null | jq -c '{aud, sub, exp_minus_iat: (.exp - .iat)}'
{"aud":["vault"],"sub":"system:serviceaccount:default:default","exp_minus_iat":3600}
$ kubectl exec projected -- ls /var/run/secrets/kubernetes.io/serviceaccount
ca.crt
namespace
token
```

The extra token's audience is `vault` and it is valid for one hour; the kubelet refreshes it before it expires. Systems such as Vault, cloud IAM (workload identity) and SPIFFE accept these tokens, which is why projected ServiceAccount tokens replaced the old long-lived token Secrets ([guide 06](06-security.md)).

## 12. Config reloading patterns

Since environment variables never change and mounted files change only eventually, you need a deliberate strategy:

| Pattern | How | Good for |
|---|---|---|
| **Restart on change** | a rollout when the config changes: `kubectl rollout restart`, a hash annotation in the Pod template (Helm `checksum/config`), hashed ConfigMap names (Kustomize), or a controller such as **Reloader** | most applications; safest, uses the normal rollout and rollback machinery |
| **Watch the files** | the app watches the mounted directory (inotify on `..data`) or polls, and reloads in place | apps with built-in reload (NGINX `-s reload`, Prometheus, Envoy, many frameworks) |
| **Sidecar reloader** | a sidecar watches the files and signals the app (`SIGHUP`, an HTTP `/-/reload` call); needs `shareProcessNamespace` for signals | apps that reload on signal but do not watch files |
| **Read config from the API** | the app watches ConfigMaps through the Kubernetes API (Spring Cloud Kubernetes, .NET config providers) | frameworks that support it; needs RBAC `get/watch` |
| **Immutable + new name** | `app-config-v2` and a Pod template change | strict change control, easy rollback |

### Reloader

**Stakater Reloader** is a small controller that watches ConfigMaps and Secrets and performs a rolling restart of the workloads that use them, when those workloads carry an annotation. We install it with Helm:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ helm install reloader reloader --repo https://stakater.github.io/stakater-charts --version 2.2.21 -n reloader --create-namespace > /dev/null
$ kubectl -n reloader rollout status deployment/reloader-reloader --timeout=180s
...
deployment "reloader-reloader" successfully rolled out
```

```yaml
# file: reload/app.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: greeter-config
data:
  GREETING: "hello"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: greeter
  annotations:
    reloader.stakater.com/auto: "true"   # restart when any referenced ConfigMap/Secret changes
spec:
  replicas: 1
  selector:
    matchLabels: {app: greeter}
  template:
    metadata:
      labels: {app: greeter}
    spec:
      containers:
      - name: app
        image: busybox:1.38
        command: ["sh", "-c", "trap 'exit 0' TERM; echo \"greeting is $GREETING\"; sleep infinity & wait"]
        envFrom:
        - configMapRef: {name: greeter-config}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f reload/app.yaml
configmap/greeter-config created
deployment.apps/greeter created
$ kubectl rollout status deployment/greeter --timeout=120s
...
deployment "greeter" successfully rolled out
$ kubectl logs deployment/greeter
greeting is hello
$ kubectl patch configmap greeter-config --type merge -p '{"data":{"GREETING":"ciao"}}'
configmap/greeter-config patched
$ kubectl wait deployment/greeter --for=jsonpath='{.metadata.generation}'=2 --timeout=120s
deployment.apps/greeter condition met
$ kubectl rollout status deployment/greeter --timeout=120s
...
deployment "greeter" successfully rolled out
$ until [ "$(kubectl get pods -l app=greeter --no-headers | wc -l)" -eq 1 ]; do sleep 1; done
$ kubectl logs deployment/greeter
greeting is ciao
```

Reloader noticed the change and modified the Deployment's Pod template (by default it adds an environment variable holding a hash of the config, `STAKATER_GREETER_CONFIG_CONFIGMAP`), which triggered an ordinary rolling update. The same pattern without any controller is a hash annotation computed at deploy time, shown in [guide 07](07-packaging-and-delivery.md).

## 13. PersistentVolumes and PersistentVolumeClaims

Durable storage in Kubernetes separates **what an application asks for** from **what the infrastructure provides**:

- A **PersistentVolume** (PV) is a piece of storage in the cluster: a cloud disk, an NFS export, a local disk, an iSCSI LUN. It is cluster-scoped, created by an administrator (static provisioning) or by a provisioner on demand (dynamic provisioning, [section 14](#14-storageclasses-and-dynamic-provisioning)).
- A **PersistentVolumeClaim** (PVC) is a namespaced request: "I need 1 GiB, mounted read-write by one node, of class `standard`". Pods reference claims, never PVs directly.
- **Binding** pairs one claim with one volume, exclusively. A PVC is bound to at most one PV and vice versa.

### Access modes

| Mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | read-write by Pods on **one node** at a time (several Pods on that node may share it) |
| `ReadOnlyMany` | ROX | read-only by many nodes |
| `ReadWriteMany` | RWX | read-write by many nodes (NFS, CephFS, cloud file services; *not* plain block disks) |
| `ReadWriteOncePod` | RWOP | read-write by exactly **one Pod** in the whole cluster (CSI volumes only) |

Access modes describe what the volume *can* do and what the claim *needs*; they are matched at binding time. They are not an access control mechanism: `ReadWriteOnce` does not stop two Pods on the same node from writing at the same time (use `ReadWriteOncePod` for that).

### Static provisioning: a PV by hand

We create two PVs by hand. `local` volumes point at a directory (or disk) on one specific node, so they *must* carry a `nodeAffinity`; the scheduler then places Pods that use them on that node. First the directories on the node:

```console
$ docker exec g04-worker mkdir -p /mnt/disks/vol1 /mnt/disks/vol2
```

```yaml
# file: pv/static-pvs.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-vol1
  labels: {tier: fast}
spec:
  capacity: {storage: 2Gi}
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain   # keep the data when the claim is deleted
  storageClassName: manual                # any name; claims must ask for the same one
  volumeMode: Filesystem                  # or Block (a raw device, no filesystem)
  local:
    path: /mnt/disks/vol1
  nodeAffinity:                           # required for local volumes
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - {key: kubernetes.io/hostname, operator: In, values: [g04-worker]}
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-vol2
  labels: {tier: slow}
spec:
  capacity: {storage: 5Gi}
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  local:
    path: /mnt/disks/vol2
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - {key: kubernetes.io/hostname, operator: In, values: [g04-worker]}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f pv/static-pvs.yaml
persistentvolume/local-vol1 created
persistentvolume/local-vol2 created
$ kubectl get pv
NAME         CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
local-vol1   2Gi        RWO            Retain           Available           manual         <unset>                          <any>
local-vol2   5Gi        RWO            Retain           Available           manual         <unset>                          <any>
```

Both are `Available`. A claim selects among compatible volumes: same `storageClassName`, compatible access modes and volume mode, **enough** capacity, and matching `selector` labels if given. Among the candidates, the smallest one that fits wins. We ask for 1 GiB of the `slow` tier:

```yaml
# file: pv/claim.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  storageClassName: manual
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
  selector:
    matchLabels: {tier: slow}
---
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "date -u +%Y > /data/created-year; echo 'order 1001' >> /data/orders.txt; sleep infinity"]
    volumeMounts:
    - {name: data, mountPath: /data}
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f pv/claim.yaml
persistentvolumeclaim/data created
pod/writer created
$ kubectl wait --for=condition=Ready pod/writer --timeout=120s
pod/writer condition met
$ kubectl get pvc data
NAME   STATUS   VOLUME       CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
data   Bound    local-vol2   5Gi        RWO            manual         <unset>                 <any>
$ kubectl get pv
NAME         CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM          STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
local-vol1   2Gi        RWO            Retain           Available                  manual         <unset>                          <any>
local-vol2   5Gi        RWO            Retain           Bound       default/data   manual         <unset>                          <any>
$ kubectl get pod writer -o jsonpath='{.spec.nodeName}{"\n"}'
g04-worker
$ kubectl exec writer -- cat /data/orders.txt
order 1001
```

Things to notice: the claim got the **5 GiB** volume although it asked for 1 GiB (the selector excluded the smaller one, and a claim gets the whole volume: `CAPACITY` shows 5Gi). The Pod was scheduled on `g04-worker` because of the PV's node affinity. And the data is a plain directory on that node:

```console
$ docker exec g04-worker cat /mnt/disks/vol2/orders.txt
order 1001
```

### Reclaim policies and the PV lifecycle

What happens to the PV when its claim is deleted depends on `persistentVolumeReclaimPolicy`:

| Policy | Effect |
|---|---|
| `Retain` | the PV becomes `Released` and keeps its data; an administrator must clean it up and make it available again by hand |
| `Delete` | the PV *and* the underlying storage are deleted (the default for dynamically provisioned volumes) |
| `Recycle` | deprecated: basic `rm -rf`; do not use |

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl delete pod writer --now
pod "writer" deleted from default namespace
$ kubectl delete pvc data
persistentvolumeclaim "data" deleted from default namespace
$ kubectl get pv local-vol2 -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,CLAIM:.spec.claimRef.name
NAME         STATUS     CLAIM
local-vol2   Released   data
$ docker exec g04-worker cat /mnt/disks/vol2/orders.txt
order 1001
```

The volume is `Released`: its data is intact, but it still remembers its old claim in `spec.claimRef`, so no new claim can bind it. That is deliberate: another team's claim must not silently receive your data. To reuse it, an administrator inspects or wipes the data and removes the `claimRef`:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl patch pv local-vol2 --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'
persistentvolume/local-vol2 patched
$ kubectl get pv local-vol2 -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME         STATUS
local-vol2   Available
```

A PV goes through the phases `Available` → `Bound` → `Released` (→ `Available` again by hand, or deleted), plus `Failed` when automatic reclamation fails. A PVC is `Pending` until bound, then `Bound`; `Lost` means its PV disappeared.

Protection finalizers stop accidents: a PVC in use by a Pod (`kubernetes.io/pvc-protection`) or a PV bound to a claim (`kubernetes.io/pv-protection`) is not removed until it is unused; `kubectl delete` then shows the object as `Terminating`.

### Block volumes

`volumeMode: Block` gives the container a raw device instead of a mounted filesystem (`volumeDevices` with a `devicePath` instead of `volumeMounts`). Databases that manage their own on-disk format and some storage software use it. The PV and PVC must both say `Block`, and the driver must support it (local-path does not; most cloud disk CSI drivers and the `local` volume type with a real disk do). Not run here.


## 14. StorageClasses and dynamic provisioning

Creating PVs by hand does not scale. A **StorageClass** describes a *kind* of storage ("fast SSD", "replicated", "cheap HDD") and names a **provisioner** that creates volumes on demand: when a claim asks for a class, the provisioner creates a matching PV and the claim binds to it.

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl get storageclass
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  <any>
$ kubectl get storageclass standard -o yaml | grep -E '^(provisioner|reclaimPolicy|volumeBindingMode)|is-default-class: "'
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: rancher.io/local-path
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

| Field | Meaning |
|---|---|
| `provisioner` | who creates volumes: a CSI driver name (`ebs.csi.aws.com`, `disk.csi.azure.com`, `pd.csi.storage.gke.io`, `rook-ceph.rbd.csi.ceph.com`...) or here `rancher.io/local-path` |
| `parameters` | driver-specific: disk type, IOPS, filesystem, replication, encryption key |
| `reclaimPolicy` | `Delete` (default) or `Retain`, copied into each new PV |
| `volumeBindingMode` | `Immediate` or `WaitForFirstConsumer` (see below) |
| `allowVolumeExpansion` | whether claims may grow later |
| `mountOptions` | passed to `mount` (for example NFS versions) |
| `allowedTopologies` | restrict where volumes may be created (zones) |
| annotation `storageclass.kubernetes.io/is-default-class: "true"` | the class used by claims that do not name one |

kind installs Rancher's **local-path-provisioner** as the default class `standard`: each volume is a directory under `/var/local-path-provisioner` on the node where the Pod runs. It is perfect for labs and single-node clusters and unsuitable for anything that must survive the loss of a node.

### `WaitForFirstConsumer`

With `Immediate` binding, the volume is created as soon as the claim exists, possibly in a zone (or on a node) where the Pod cannot run. **`WaitForFirstConsumer`** delays provisioning until a Pod using the claim is *scheduled*, so the volume is created where the Pod lands, respecting the Pod's node selectors, affinity and resources. For anything topology-bound (local disks, zonal cloud disks) it is the right choice.

```yaml
# file: dynamic/pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: orders-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
  # no storageClassName: the default class (standard) is used
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f dynamic/pvc.yaml
persistentvolumeclaim/orders-data created
$ kubectl wait --for=jsonpath='{.status.phase}'=Pending pvc/orders-data --timeout=30s
persistentvolumeclaim/orders-data condition met
$ kubectl get events --field-selector involvedObject.name=orders-data -o jsonpath='{.items[0].reason}: {.items[0].message}{"\n"}'
WaitForFirstConsumer: waiting for first consumer to be created before binding
```

The claim waits for a consumer. Now a Deployment that uses it:

```yaml
# file: dynamic/app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-store
spec:
  replicas: 1
  strategy:
    type: Recreate                 # RWO volume: never run old and new Pod at the same time
  selector:
    matchLabels: {app: orders-store}
  template:
    metadata:
      labels: {app: orders-store}
    spec:
      containers:
      - name: app
        image: busybox:1.38
        command: ["sh", "-c", "trap 'exit 0' TERM; echo \"started on $NODE\" >> /data/history.txt; sleep infinity & wait"]
        env:
        - name: NODE
          valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
        volumeMounts:
        - {name: data, mountPath: /data}
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: orders-data
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f dynamic/app.yaml
deployment.apps/orders-store created
$ kubectl rollout status deployment/orders-store --timeout=180s
...
deployment "orders-store" successfully rolled out
$ kubectl get pvc orders-data
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
orders-data   Bound    pvc-<any>   1Gi        RWO            standard       <unset>                 <any>
$ kubectl get pv $(kubectl get pvc orders-data -o jsonpath='{.spec.volumeName}') -o jsonpath='{.spec.local.path}{.spec.hostPath.path}{"\n"}{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0]}{"\n"}'
/var/local-path-provisioner/pvc-<any>_default_orders-data
g04-worker<any>
$ kubectl get pod -l app=orders-store -o jsonpath='{.items[0].spec.nodeName}{"\n"}'
g04-worker<any>
```

The PV (named `pvc-<uid of the claim>`) was created on the node where the scheduler put the Pod (`g04-worker` or `g04-worker2`, it varies), and it carries a node affinity for that node. From now on **the data pins the workload**: every future Pod using this claim must run on that node. Watch the history file across Pod restarts:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl delete pod -l app=orders-store
pod "orders-store-<any>" deleted from default namespace
$ kubectl wait --for=condition=Ready pod -l app=orders-store --timeout=180s
pod/orders-store-<any> condition met
$ kubectl exec deploy/orders-store -- sh -c 'cat /data/history.txt; [ "$(sort -u /data/history.txt | wc -l)" -eq 1 ] && echo "both starts on the same node"'
started on g04-worker<any>
started on g04-worker<any>
both starts on the same node
```

Two lines, the same node: the new Pod found the data because the scheduler respected the volume's node affinity. If that node dies, the Pod stays `Pending` until it returns: local storage trades availability for speed and simplicity. Network storage (cloud disks, Ceph, NFS) can be attached on another node instead, but a zonal cloud disk still pins the Pod to its **zone**.

`strategy: Recreate` matters here: with the default `RollingUpdate`, the new Pod would start before the old one stops, and with RWO storage on another node it could not attach the volume. Single-writer workloads with persistent data use `Recreate` or, better, a StatefulSet ([section 16](#16-stateful-data-patterns)).

### `Delete` really deletes

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ PV=$(kubectl get pvc orders-data -o jsonpath='{.spec.volumeName}'); echo "$PV" > pv-name.txt
$ kubectl delete deployment orders-store
deployment.apps "orders-store" deleted from default namespace
$ kubectl delete pvc orders-data
persistentvolumeclaim "orders-data" deleted from default namespace
$ kubectl wait --for=delete pv/$(cat pv-name.txt) --timeout=120s
persistentvolume/pvc-<any> condition met
```

With the `Delete` reclaim policy, deleting the claim deleted the PV and the directory on the node. In production, either set `reclaimPolicy: Retain` on classes for important data, or (better) make sure backups exist, because one `kubectl delete pvc` (or `kubectl delete namespace`) is all it takes.

### Default class, no class, and the empty string

| PVC `storageClassName` | Result |
|---|---|
| not set | the **default** StorageClass (set at creation time; if there is no default, a later default is applied retroactively) |
| `"standard"` | that class |
| `""` (empty string) | **no** dynamic provisioning: binds only to PVs without a class (static provisioning) |

Only one class should be the default; with several, the newest wins.

### Changing volumes after creation: `VolumeAttributesClass`

A `VolumeAttributesClass` (`storage.k8s.io/v1`, GA in Kubernetes 1.34) describes mutable performance parameters (IOPS, throughput) that a CSI driver can change on a *live* volume: you change `spec.volumeAttributesClassName` on the PVC and the driver modifies the disk, without migrating data. Support depends on the driver (AWS EBS, GCE PD and others implement it); local-path does not. Not run here.

## 15. CSI drivers: volume expansion and snapshots

The **Container Storage Interface** (CSI) is the plugin standard for storage, like CNI for networks. A CSI driver is a set of containers: a **controller** part (with sidecars from the Kubernetes project: `external-provisioner` creates volumes, `external-attacher` attaches them, `external-resizer` grows them, `external-snapshotter` snapshots them) and a **node** part (a DaemonSet that mounts volumes into Pods, registered with the kubelet by `node-driver-registrar`). Your cluster lists its drivers in `CSIDriver` objects and per-node capabilities in `CSINode` objects.

local-path is not a CSI driver and supports neither expansion nor snapshots. To demonstrate both for real we install the **CSI hostpath driver** (a test driver from the Kubernetes CSI project that stores volumes in a directory on one node; not for production) plus the **snapshot CRDs and controller** from `external-snapshotter`, which many managed clusters install for you.

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl kustomize 'https://github.com/kubernetes-csi/external-snapshotter/client/config/crd?ref=v8.7.1' | kubectl create -f - > /dev/null
$ kubectl kustomize 'https://github.com/kubernetes-csi/external-snapshotter/deploy/kubernetes/snapshot-controller?ref=v8.7.1' | kubectl -n kube-system create -f - > /dev/null
$ kubectl -n kube-system rollout status deployment/snapshot-controller --timeout=180s
...
deployment "snapshot-controller" successfully rolled out
$ curl -sL https://github.com/kubernetes-csi/csi-driver-host-path/archive/refs/tags/v1.19.0.tar.gz | tar xz
$ ./csi-driver-host-path-1.19.0/deploy/kubernetes-latest/deploy.sh > csi-deploy.log 2>&1; echo "exit code $?"
exit code 0
$ kubectl get csidriver hostpath.csi.k8s.io
NAME                  ATTACHREQUIRED   PODINFOONMOUNT   STORAGECAPACITY   TOKENREQUESTS   REQUIRESREPUBLISH   MODES                  AGE
hostpath.csi.k8s.io   true             true             false             <unset>         false               Persistent,Ephemeral   <any>
$ kubectl get pod csi-hostpathplugin-0 -o jsonpath='{range .spec.containers[*]}{.name}{"\n"}{end}'
hostpath
node-driver-registrar
liveness-probe
csi-attacher
csi-provisioner
csi-resizer
csi-snapshotter
```

The plugin Pod bundles the driver (`hostpath`) with the standard sidecars. A StorageClass for it, with expansion allowed.

Note the binding mode. Our first version used `WaitForFirstConsumer`, and the claim stayed `Pending` with `ProvisioningFailed: error generating accessibility requirements: no topology key found for node g04-worker2`: the scheduler had picked `g04-worker2` for the Pod, but this test driver runs on **one** node only (a single-replica StatefulSet), so it cannot create volumes elsewhere. Real drivers run their node plugin on every node; drivers that can only serve some nodes should publish **storage capacity** (`CSIStorageCapacity` objects) so the scheduler can avoid such nodes. For this driver `Immediate` is right: the volume is created on the driver's node first, and the Pod follows the volume's node affinity.

```yaml
# file: csi/storageclass.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-hostpath-sc
provisioner: hostpath.csi.k8s.io
reclaimPolicy: Delete
volumeBindingMode: Immediate       # see the note below
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: catalog
spec:
  storageClassName: csi-hostpath-sc
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
---
apiVersion: v1
kind: Pod
metadata:
  name: catalog-writer
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "echo 'product 1: keyboard' > /data/products.txt; sleep infinity"]
    volumeMounts:
    - {name: data, mountPath: /data}
  volumes:
  - name: data
    persistentVolumeClaim: {claimName: catalog}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f csi/storageclass.yaml
storageclass.storage.k8s.io/csi-hostpath-sc created
persistentvolumeclaim/catalog created
pod/catalog-writer created
$ kubectl wait --for=condition=Ready pod/catalog-writer --timeout=180s
pod/catalog-writer condition met
$ kubectl get pvc catalog
NAME      STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      VOLUMEATTRIBUTESCLASS   AGE
catalog   Bound    pvc-<any>   1Gi        RWO            csi-hostpath-sc   <unset>                 <any>
$ kubectl exec catalog-writer -- cat /data/products.txt
product 1: keyboard
```

### Expanding a volume

With `allowVolumeExpansion: true` you grow a claim by editing `spec.resources.requests.storage`. The resizer expands the volume in the storage backend, and the kubelet then grows the filesystem, **online** if the driver supports it (most do). Shrinking is not supported.

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl patch pvc catalog -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
persistentvolumeclaim/catalog patched
$ kubectl wait --for=jsonpath='{.status.capacity.storage}'=2Gi pvc/catalog --timeout=120s
persistentvolumeclaim/catalog condition met
$ kubectl get pvc catalog -o custom-columns=NAME:.metadata.name,REQUESTED:.spec.resources.requests.storage,CAPACITY:.status.capacity.storage
NAME      REQUESTED   CAPACITY
catalog   2Gi         2Gi
$ kubectl patch pvc catalog -p '{"spec":{"resources":{"requests":{"storage":"1Gi"}}}}'
The PersistentVolumeClaim "catalog" is invalid: spec.resources.requests.storage: Forbidden: field can not be less than status.capacity
```

On a class without `allowVolumeExpansion` the API server rejects the edit, as it does for shrinking. (An *unbound* claim cannot be resized at all; its spec is immutable until it is bound, which is why the example gives it a consumer first.)

```yaml
# file: csi/local-claim.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: not-expandable
spec:
  storageClassName: standard
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 1Gi}
---
apiVersion: v1
kind: Pod
metadata:
  name: not-expandable-user        # a consumer, so that the claim gets bound
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: data, mountPath: /data}
  volumes:
  - name: data
    persistentVolumeClaim: {claimName: not-expandable}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f csi/local-claim.yaml
persistentvolumeclaim/not-expandable created
pod/not-expandable-user created
$ kubectl wait --for=condition=Ready pod/not-expandable-user --timeout=120s
pod/not-expandable-user condition met
$ kubectl patch pvc not-expandable -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
Error from server (Forbidden): persistentvolumeclaims "not-expandable" is forbidden: only dynamically provisioned pvc can be resized and the storageclass that provisions the pvc must support resize
$ kubectl delete pod not-expandable-user --now
pod "not-expandable-user" deleted from default namespace
$ kubectl delete pvc not-expandable
persistentvolumeclaim "not-expandable" deleted from default namespace
```

If an expansion fails in the backend (quota exceeded), you can now lower the request back to a value above the old size and retry (`RecoverVolumeExpansionFailure`, GA in recent releases).

### Snapshots

A **VolumeSnapshot** (`snapshot.storage.k8s.io/v1`) asks the driver for a point-in-time copy of a PVC. The design mirrors PV/PVC: a `VolumeSnapshotClass` (driver and deletion policy, like a StorageClass), the namespaced `VolumeSnapshot` (like a PVC) and the cluster-scoped `VolumeSnapshotContent` (like a PV) that represents the real snapshot. You **restore** by creating a new PVC with the snapshot as its `dataSource`.

```yaml
# file: csi/snapshot.yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: catalog-snap-1
spec:
  volumeSnapshotClassName: csi-hostpath-snapclass   # created by the driver's deploy script
  source:
    persistentVolumeClaimName: catalog
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl get volumesnapshotclass
NAME                     DRIVER                DELETIONPOLICY   AGE
csi-hostpath-snapclass   hostpath.csi.k8s.io   Delete           <any>
$ kubectl apply -f csi/snapshot.yaml
volumesnapshot.snapshot.storage.k8s.io/catalog-snap-1 created
$ kubectl wait --for=jsonpath='{.status.readyToUse}'=true volumesnapshot/catalog-snap-1 --timeout=120s
volumesnapshot.snapshot.storage.k8s.io/catalog-snap-1 condition met
$ kubectl get volumesnapshot catalog-snap-1 -o custom-columns=NAME:.metadata.name,READY:.status.readyToUse,SOURCE:.spec.source.persistentVolumeClaimName,SIZE:.status.restoreSize
NAME             READY   SOURCE    SIZE
catalog-snap-1   true    catalog   2Gi
$ kubectl exec catalog-writer -- sh -c "echo 'product 2: mouse (added after the snapshot)' >> /data/products.txt"
```

Now restore the snapshot into a new claim, and, for comparison, **clone** the live claim (a PVC as `dataSource`):

```yaml
# file: csi/restore.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: catalog-restored
spec:
  storageClassName: csi-hostpath-sc
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 2Gi}               # at least the snapshot's restoreSize
  dataSource:
    apiGroup: snapshot.storage.k8s.io
    kind: VolumeSnapshot
    name: catalog-snap-1
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: catalog-clone
spec:
  storageClassName: csi-hostpath-sc
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 2Gi}
  dataSource:
    kind: PersistentVolumeClaim            # clone: same namespace, same class
    name: catalog
---
apiVersion: v1
kind: Pod
metadata:
  name: catalog-reader
spec:
  containers:
  - name: app
    image: busybox:1.38
    command: ["sleep", "infinity"]
    volumeMounts:
    - {name: restored, mountPath: /restored}
    - {name: clone, mountPath: /clone}
  volumes:
  - name: restored
    persistentVolumeClaim: {claimName: catalog-restored}
  - name: clone
    persistentVolumeClaim: {claimName: catalog-clone}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f csi/restore.yaml
persistentvolumeclaim/catalog-restored created
persistentvolumeclaim/catalog-clone created
pod/catalog-reader created
$ kubectl wait --for=condition=Ready pod/catalog-reader --timeout=180s
pod/catalog-reader condition met
$ kubectl exec catalog-reader -- sh -c 'echo "--- restored from snapshot:"; cat /restored/products.txt; echo "--- cloned from the live volume:"; cat /clone/products.txt'
--- restored from snapshot:
product 1: keyboard
--- cloned from the live volume:
product 1: keyboard
product 2: mouse (added after the snapshot)
```

The restored volume holds the data as it was at snapshot time (one product); the clone copied the current data (two products).

Points to remember:

- **A snapshot is not a backup.** Most drivers keep snapshots in the same storage system (often the same disk array or cloud region) as the volume. A backup must be stored elsewhere and must also capture the Kubernetes objects. Use snapshots for fast restore points (before a migration or an upgrade) and Velero or your storage's backup tooling for real backups ([guide 10](10-production-operations.md)).
- **Crash consistency.** A snapshot of a running database is like pulling the power cord: databases recover from it, but for application consistency freeze writes first (for example `pg_backup_start`/`pg_backup_stop`, or a pre-snapshot hook in Velero), or prefer the database's own backup tools.
- `deletionPolicy: Retain` on a VolumeSnapshotClass keeps the real snapshot when the `VolumeSnapshot` object is deleted. `VolumeGroupSnapshot` (beta) snapshots several PVCs at the same instant, for applications that spread data over several volumes.

## 16. Stateful data patterns

### StatefulSets: one volume per replica

A Deployment's Pods all share the *same* claim, which works only for RWX storage or a single replica. A **StatefulSet** instead creates one PVC per replica from `volumeClaimTemplates`, named `TEMPLATE-STATEFULSET-ORDINAL`, and gives replica *n* the same claim forever, whichever node it runs on. StatefulSets themselves (ordering, stable names, update strategies) are in [guide 02](02-workloads.md); here we look at the storage side.

```yaml
# file: stateful/kv.yaml
apiVersion: v1
kind: Service
metadata:
  name: kv
spec:
  clusterIP: None
  selector: {app: kv}
  ports: [{port: 80}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kv
spec:
  serviceName: kv
  replicas: 2
  selector:
    matchLabels: {app: kv}
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain            # keep the PVCs when the StatefulSet is deleted (default)
    whenScaled: Retain             # keep them when scaling down (default); Delete removes them
  template:
    metadata:
      labels: {app: kv}
    spec:
      terminationGracePeriodSeconds: 2
      containers:
      - name: app
        image: busybox:1.38
        command: ["sh", "-c", "trap 'exit 0' TERM; [ -f /data/id ] || echo \"created by $HOSTNAME\" > /data/id; sleep infinity & wait"]
        volumeMounts:
        - {name: data, mountPath: /data}
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      resources:
        requests: {storage: 1Gi}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f stateful/kv.yaml
service/kv created
statefulset.apps/kv created
$ kubectl rollout status statefulset/kv --timeout=180s
...
...
partitioned roll out complete: 2 new pods have been updated...
$ kubectl get pvc -l app=kv -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME        STATUS
data-kv-0   Bound
data-kv-1   Bound
$ for i in 0 1; do kubectl exec kv-$i -- cat /data/id; done
created by kv-0
created by kv-1
$ kubectl scale statefulset kv --replicas=1
statefulset.apps/kv scaled
$ kubectl wait --for=delete pod/kv-1 --timeout=60s
pod/kv-1 condition met
$ kubectl get pvc -l app=kv -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME        STATUS
data-kv-0   Bound
data-kv-1   Bound
$ kubectl scale statefulset kv --replicas=2
statefulset.apps/kv scaled
$ kubectl rollout status statefulset/kv --timeout=180s
...
partitioned roll out complete: 2 new pods have been updated...
$ kubectl exec kv-1 -- cat /data/id
created by kv-1
```

Scaling down kept `data-kv-1`; scaling up gave the same claim, with its data, back to the new `kv-1`. With `whenScaled: Delete` the claim would have been deleted on scale-down. Note that the `volumeClaimTemplates` of an existing StatefulSet cannot be changed (to grow the volumes, patch each PVC, if the class allows expansion).

### Choosing where data lives

| Need | Options | Notes |
|---|---|---|
| a database for one service | **managed database** (RDS, Cloud SQL, Azure Database) or an **operator** (CloudNativePG, Percona, Zalando for PostgreSQL; Strimzi for Kafka) on RWO block storage | operators handle replication, failover, backups and upgrades; a bare StatefulSet does none of that |
| shared files written by many Pods | RWX: NFS, CephFS, Azure Files, Amazon EFS, Google Filestore | slower, locking semantics differ; check the application tolerates it |
| large objects (uploads, media, backups) | object storage (S3, GCS, Azure Blob, MinIO) via the application's SDK | usually better than any volume: no capacity planning, no node affinity |
| caches, temp files | `emptyDir`, generic ephemeral volumes | lost on reschedule, by design |
| fast local NVMe | `local` PVs (static or with a local provisioner), local-path | the data is lost with the node; only for replicated systems |

### Backups

Snapshots are fast restore points, not backups ([section 15](#15-csi-drivers-volume-expansion-and-snapshots)). A backup strategy for stateful applications on Kubernetes combines the database's own tools (`pg_dump`, WAL archiving with point-in-time recovery, which operators such as CloudNativePG automate) with cluster-level backups of objects and volumes (Velero, Kasten, cloud backup services). [Guide 10](10-production-operations.md) runs Velero with MinIO and restores a namespace, including its volumes.

## 17. Secrets outside Git: the options

A Secret manifest with real values cannot go to Git, yet GitOps wants everything in Git ([guide 07](07-packaging-and-delivery.md)). The common solutions:

| Approach | Tool | Where the secret lives | How it reaches the Pod |
|---|---|---|---|
| **encrypt for the cluster** | **Sealed Secrets** | in Git, encrypted with the cluster's public key | the controller decrypts into a normal Secret |
| **encrypt for people/KMS** | **SOPS** (with age, PGP or a cloud KMS) + a Flux or Argo CD plugin | in Git, encrypted | the GitOps tool decrypts at apply time |
| **reference an external store** | **External Secrets Operator** (ESO) | Vault, AWS Secrets Manager / Parameter Store, Azure Key Vault, Google Secret Manager, 1Password, Bitwarden, ... | the operator syncs into a normal Secret and keeps it refreshed |
| **mount from an external store** | **Secrets Store CSI Driver** (+ provider) | the external store | a CSI volume, optionally also synced into a Secret |
| **inject at runtime** | **Vault Agent Injector** / Vault Secrets Operator | HashiCorp Vault (or OpenBao) | a sidecar writes files into a shared volume; or VSO syncs Secrets |

The first two keep the source of truth in Git; the others keep it in a secret manager with its own access control, audit log and rotation, and keep only *references* in Git. All but CSI and the injector end up as ordinary Kubernetes Secrets, so encryption at rest and RBAC on Secrets still matter.

## 18. External secret managers

### Sealed Secrets

**Sealed Secrets** (Bitnami, now maintained under the `bitnami/sealed-secrets` repository) has two parts: a controller in the cluster that owns a key pair, and the `kubeseal` CLI that encrypts a Secret with the controller's **public** key. The result, a `SealedSecret`, is safe to commit: only the controller can decrypt it, and only for the namespace and name it was sealed for (the default `strict` scope).

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ helm install sealed-secrets sealed-secrets --repo https://bitnami.github.io/sealed-secrets --version 2.22.0 -n kube-system --set fullnameOverride=sealed-secrets-controller > /dev/null
$ kubectl -n kube-system rollout status deployment/sealed-secrets-controller --timeout=180s
...
deployment "sealed-secrets-controller" successfully rolled out
$ mkdir -p bin && curl -sL https://github.com/bitnami/sealed-secrets/releases/download/v0.41.2/kubeseal-0.41.2-linux-amd64.tar.gz | tar xz -C bin kubeseal
$ bin/kubeseal --version
kubeseal version: 0.41.2
```

`helm install --repo` installs straight from a chart repository URL without `helm repo add`. `fullnameOverride` gives the controller the name `kubeseal` looks for by default. Now seal a Secret: build it with `--dry-run=client` (it never reaches the cluster), pipe it through `kubeseal`:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl create secret generic payment-api --from-literal=api-key='pk_live_example_123' --dry-run=client -o yaml | bin/kubeseal --format yaml > payment-api-sealed.yaml
$ grep -v -E 'creationTimestamp|^\s*$' payment-api-sealed.yaml | sed -E 's/(api-key: ).*/\1<encrypted, 700+ characters>/'
---
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: payment-api
  namespace: default
spec:
  encryptedData:
    api-key: <encrypted, 700+ characters>
  template:
    metadata:
      name: payment-api
      namespace: default
$ kubectl apply -f payment-api-sealed.yaml
sealedsecret.bitnami.com/payment-api created
$ kubectl wait --for=condition=Synced sealedsecret/payment-api --timeout=60s
sealedsecret.bitnami.com/payment-api condition met
$ kubectl get secret payment-api -o jsonpath='{.data.api-key}' | base64 -d; echo
pk_live_example_123
$ kubectl get secret payment-api -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
SealedSecret
```

The `SealedSecret` file is what goes to Git; the controller created the real `Secret` and owns it. A sealed secret is bound to its namespace and name: copying the file to another namespace fails:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl create namespace other
namespace/other created
$ sed 's/namespace: default/namespace: other/' payment-api-sealed.yaml | kubectl apply -f -
sealedsecret.bitnami.com/payment-api created
$ kubectl -n other wait --for=jsonpath='{.status.conditions[0].status}'=False sealedsecret/payment-api --timeout=60s
sealedsecret.bitnami.com/payment-api condition met
$ kubectl -n other get sealedsecret payment-api -o jsonpath='{.status.conditions[0].message}{"\n"}'
no key could decrypt secret (api-key)
```

Operational notes: **back up the controller's private key** (the Secret labeled `sealedsecrets.bitnami.com/sealed-secrets-key` in `kube-system`): without it, a new cluster cannot decrypt anything in Git. The controller rotates in a new key every 30 days by default and keeps old ones for decryption; re-seal periodically if you want old keys retired. Sealing does not rotate the secret itself.

### External Secrets Operator

**ESO** watches `ExternalSecret` objects, reads the values from a provider through a `SecretStore` (namespaced) or `ClusterSecretStore`, and writes ordinary Secrets, refreshing them on an interval. The store holds the connection and authentication (ideally workload identity, not a static key). We install ESO 2.15.0 and use its **fake** provider, which serves static data and exists exactly for tests like this; with Vault or a cloud store only the `ClusterSecretStore` changes.

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ helm install external-secrets external-secrets --repo https://charts.external-secrets.io --version 2.15.0 -n external-secrets --create-namespace > /dev/null
$ kubectl -n external-secrets rollout status deployment/external-secrets-webhook --timeout=300s
...
deployment "external-secrets-webhook" successfully rolled out
$ kubectl get crd -o name | grep -c external-secrets.io
25
```

```yaml
# file: eso/store.yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: fake-vault
spec:
  provider:
    fake:                          # test provider: static key/value data
      data:
      - key: /orders/prod/db
        value: '{"username":"orders","password":"from-the-vault-42"}'
      - key: /orders/prod/stripe-key
        value: sk_test_example_987
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: orders-db
spec:
  refreshInterval: 1h              # re-read the provider every hour
  secretStoreRef:
    kind: ClusterSecretStore
    name: fake-vault
  target:
    name: orders-db-from-vault     # the Secret ESO creates and owns
  data:
  - secretKey: password            # key in the Kubernetes Secret
    remoteRef:
      key: /orders/prod/db         # path in the external store
      property: password           # a field of a JSON value
  - secretKey: stripe-key
    remoteRef:
      key: /orders/prod/stripe-key
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f eso/store.yaml
Warning: store fake-vault isn't currently maintained. Please plan and prepare accordingly.
clustersecretstore.external-secrets.io/fake-vault created
externalsecret.external-secrets.io/orders-db created
$ kubectl wait --for=condition=Ready externalsecret/orders-db --timeout=120s
externalsecret.external-secrets.io/orders-db condition met
$ kubectl get externalsecret orders-db
NAME        STORETYPE            STORE        REFRESH INTERVAL   STATUS         READY   LAST SYNC
orders-db   ClusterSecretStore   fake-vault   1h                 SecretSynced   True    <any>
$ kubectl get secret orders-db-from-vault -o jsonpath='{.data.password}' | base64 -d; echo
from-the-vault-42
```

The warning is ESO's provider maintenance notice: each provider has a support status, and the test-only fake provider is flagged as unmaintained. In real use the `ClusterSecretStore` points at Vault, AWS Secrets Manager and so on, authenticated with the projected ServiceAccount tokens of [section 11](#11-projected-volumes) (Vault's Kubernetes auth, IRSA/EKS Pod Identity, Azure and GCP workload identity). ESO can also *push* Secrets to a store (`PushSecret`) and generate values (`Password` generators, short-lived registry tokens).

### HashiCorp Vault (overview, not run)

**Vault** (and its open-source fork **OpenBao**) is a dedicated secret manager: dynamic secrets (it creates a database user per application with a lease and revokes it later), encryption as a service, PKI, leases and detailed audit logs. Applications in Kubernetes authenticate with the **Kubernetes auth method**: they present their ServiceAccount token, Vault validates it against the API server and maps the ServiceAccount to Vault policies. Three ways to deliver secrets:

- **Vault Agent Injector**: a mutating webhook adds an init container and a sidecar that log in and render secrets into files in a shared in-memory volume (annotations such as `vault.hashicorp.com/agent-inject-secret-db: database/creds/orders`).
- **Vault Secrets Operator** (VSO): syncs Vault secrets into Kubernetes Secrets, like ESO.
- **Secrets Store CSI Driver** with the Vault provider: mounts secrets as a volume.

Running Vault well (unsealing, HA storage, backups, policies) is a project of its own, so this guide does not install it; ESO above shows the Kubernetes side of the pattern.


## 19. The orders database: PostgreSQL on a persistent volume

Time to put the pieces together for the running example: the orders system's **PostgreSQL**, with

- its non-secret settings and an initialization script in a **ConfigMap**,
- its password in a **Secret**, mounted as a file (`POSTGRES_PASSWORD_FILE`),
- its data on a **PersistentVolumeClaim** from a StatefulSet's `volumeClaimTemplates`,
- a client (a stand-in for `orders-api`) that gets its connection settings from the same ConfigMap and Secret,

and then prove that the data survives the Pod.

### A pitfall first: PostgreSQL 18 moved its data directory

Most tutorials mount the volume at `/var/lib/postgresql/data`. Since PostgreSQL 18 the official image keeps its data in a version-specific directory, `PGDATA=/var/lib/postgresql/18/docker`, and expects the volume at **`/var/lib/postgresql`**. With the old mount path, the database would write *outside* the volume and lose everything on restart; the image detects that and refuses to start:

```yaml
# file: orders-db/wrong-mount.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pg-wrong-mount
spec:
  containers:
  - name: postgres
    image: postgres:18.7-alpine
    env:
    - {name: POSTGRES_PASSWORD, value: demo-only}
    volumeMounts:
    - {name: data, mountPath: /var/lib/postgresql/data}   # the pre-18 convention
  volumes:
  - name: data
    emptyDir: {}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f orders-db/wrong-mount.yaml
pod/pg-wrong-mount created
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'=1 pod/pg-wrong-mount --timeout=180s
pod/pg-wrong-mount condition met
$ kubectl logs pg-wrong-mount | head -n 3
Error: in 18+, these Docker images are configured to store database data in a
       format which is compatible with "pg_ctlcluster" (specifically, using
       major-version-specific directory names).  This better reflects how
$ kubectl delete pod pg-wrong-mount --now
pod "pg-wrong-mount" deleted from default namespace
```

The right mount path is `/var/lib/postgresql`. (For PostgreSQL 17 and older images, `/var/lib/postgresql/data` was right. Always check the image documentation for its `VOLUME` and data directory.)

### Configuration and secret

```yaml
# file: orders-db/config.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-db-config
  namespace: orders
data:
  POSTGRES_DB: orders
  POSTGRES_USER: orders
  DB_HOST: postgres-0.postgres.orders.svc.cluster.local   # used by clients
  DB_PORT: "5432"
  01-schema.sql: |
    -- runs once, on the first start with an empty data directory
    CREATE TABLE orders (
      id         bigserial PRIMARY KEY,
      customer   text        NOT NULL,
      total      numeric(10,2) NOT NULL,
      created_at timestamptz NOT NULL DEFAULT now()
    );
    INSERT INTO orders (customer, total) VALUES ('ada', 42.50), ('linus', 19.99);
```

The password is generated, not written in a file; in a real setup it would come from Sealed Secrets or ESO ([section 18](#18-external-secret-managers)):

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f orders-db/config.yaml
namespace/orders created
configmap/orders-db-config created
$ kubectl -n orders create secret generic orders-db-secret --from-literal=password="$(openssl rand -base64 24)"
secret/orders-db-secret created
```

### The StatefulSet

```yaml
# file: orders-db/postgres.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: orders
spec:
  clusterIP: None                  # headless: stable DNS name postgres-0.postgres
  selector: {app: postgres}
  ports:
  - {name: postgres, port: 5432}
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: orders
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels: {app: postgres}
  template:
    metadata:
      labels: {app: postgres}
    spec:
      terminationGracePeriodSeconds: 60     # let PostgreSQL shut down cleanly
      securityContext:
        fsGroup: 70                          # the postgres group in the Alpine image owns the volume
      containers:
      - name: postgres
        image: postgres:18.7-alpine
        ports: [{name: postgres, containerPort: 5432}]
        env:
        - name: POSTGRES_DB
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: POSTGRES_DB}}
        - name: POSTGRES_USER
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: POSTGRES_USER}}
        - name: POSTGRES_PASSWORD_FILE                    # read the password from a file
          value: /run/secrets/db/password
        readinessProbe:
          exec: {command: ["sh", "-c", "pg_isready -h 127.0.0.1 -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]}   # TCP, see below
          periodSeconds: 3
        resources:
          requests: {cpu: 100m, memory: 256Mi}
          limits: {memory: 512Mi}
        volumeMounts:
        - {name: data, mountPath: /var/lib/postgresql}    # PostgreSQL 18+: the parent directory
        - {name: secret, mountPath: /run/secrets/db, readOnly: true}
        - {name: init, mountPath: /docker-entrypoint-initdb.d, readOnly: true}
      volumes:
      - name: secret
        secret:
          secretName: orders-db-secret
          defaultMode: 0440
      - name: init
        configMap:
          name: orders-db-config
          items: [{key: 01-schema.sql, path: 01-schema.sql}]
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: standard
      resources:
        requests: {storage: 1Gi}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f orders-db/postgres.yaml
service/postgres created
statefulset.apps/postgres created
$ kubectl -n orders rollout status statefulset/postgres --timeout=300s
...
...
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n orders get pvc
NAME              STATUS   VOLUME<any> CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
data-postgres-0   Bound    pvc-<any> 1Gi        RWO            standard       <unset>                 <any>
$ kubectl -n orders logs postgres-0 | grep 'running /docker-entrypoint-initdb.d'
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/01-schema.sql
```

Why `-h 127.0.0.1` in the readiness probe? While it runs the init scripts, the image starts a *temporary* server that listens only on the Unix socket. A probe over the socket reports "ready" during that phase, the Pod becomes Ready, and clients connecting over TCP get `Connection refused` (that is exactly what happened to our client Job on one test run). Probing over TCP only succeeds once the real server listens.

### A client wired to the same ConfigMap and Secret

The real `orders-api` arrives in [guide 10](10-production-operations.md); here a Job with `psql` plays its part. It takes the host, port, database and user from the ConfigMap and the password from the Secret, through the standard libpq variables `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and `PGPASSWORD`, and inserts an order:

```yaml
# file: orders-db/client-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: place-order
  namespace: orders
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: client
        image: postgres:18.7-alpine
        command: ["psql", "-v", "ON_ERROR_STOP=1", "-c", "INSERT INTO orders (customer, total) VALUES ('grace', 120.00) RETURNING id, customer, total;"]
        env:
        - name: PGHOST
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: DB_HOST}}
        - name: PGPORT
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: DB_PORT}}
        - name: PGDATABASE
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: POSTGRES_DB}}
        - name: PGUSER
          valueFrom: {configMapKeyRef: {name: orders-db-config, key: POSTGRES_USER}}
        - name: PGPASSWORD
          valueFrom: {secretKeyRef: {name: orders-db-secret, key: password}}
```

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl apply -f orders-db/client-job.yaml
job.batch/place-order created
$ kubectl -n orders wait --for=condition=Complete job/place-order --timeout=180s
job.batch/place-order condition met
$ kubectl -n orders logs job/place-order
 id | customer | total
----+----------+--------
  3 | grace    | 120.00
(1 row)

INSERT 0 1
$ kubectl -n orders exec postgres-0 -- psql -U orders -d orders -c 'SELECT id, customer, total FROM orders ORDER BY id;'
 id | customer | total
----+----------+--------
  1 | ada      |  42.50
  2 | linus    |  19.99
  3 | grace    | 120.00
(3 rows)
```

Two rows from the init script and one from the client. (`psql` inside the server Pod connects over the local Unix socket, where the image trusts local connections; the Job had to use the password over TCP.)

### The data survives the Pod

Delete the Pod. The StatefulSet creates a new `postgres-0`, which mounts the same claim:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl -n orders get pod postgres-0 -o jsonpath='{.metadata.uid}{"\n"}' > old-uid.txt
$ kubectl -n orders delete pod postgres-0
pod "postgres-0" deleted from orders namespace
$ kubectl -n orders wait --for=condition=Ready pod/postgres-0 --timeout=180s
pod/postgres-0 condition met
$ [ "$(kubectl -n orders get pod postgres-0 -o jsonpath='{.metadata.uid}')" != "$(cat old-uid.txt)" ] && echo "a new Pod"
a new Pod
$ kubectl -n orders exec postgres-0 -- psql -U orders -d orders -tAc 'SELECT count(*) FROM orders;'
3
$ kubectl -n orders logs postgres-0 | grep -c 'running /docker-entrypoint-initdb.d' || true
0
```

A new Pod (a different UID), the same three orders, and the init script did **not** run again: the entrypoint only initializes an *empty* data directory. That also means changing `01-schema.sql` later has no effect on an existing database; schema changes belong in migrations run by the application or a Job.

Even deleting the whole StatefulSet keeps the data, because the PVC is retained by default:

```console
$ kubectl config use-context kind-g04
Switched to context "kind-g04".
$ kubectl -n orders delete statefulset postgres
statefulset.apps "postgres" deleted from orders namespace
$ kubectl -n orders get pvc -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
NAME              STATUS
data-postgres-0   Bound
$ kubectl apply -f orders-db/postgres.yaml
service/postgres unchanged
statefulset.apps/postgres created
$ kubectl -n orders rollout status statefulset/postgres --timeout=300s
...
partitioned roll out complete: 1 new pods have been updated...
$ kubectl -n orders exec postgres-0 -- psql -U orders -d orders -tAc "SELECT string_agg(customer, ',' ORDER BY id) FROM orders;"
ada,linus,grace
```

### What this setup does not do

This is a correct single-instance database, and it is also where many teams stop and get hurt. Missing for production: replication and failover (one node failure = downtime; with local storage, possibly data loss), backups and point-in-time recovery, connection pooling, major-version upgrades (`pg_upgrade`), monitoring. Use a managed PostgreSQL or an operator such as **CloudNativePG**, which provides all of those with a `Cluster` custom resource, and keep this pattern for development and tests.

## 20. Cleaning up

```console
$ docker rm -f g04-registry > /dev/null
$ kind delete cluster --name g04 > /dev/null 2>&1 || kind delete cluster --name g04 > /dev/null 2>&1
$ kind get clusters 2>&1 | grep -c '^g04$'
0
```

The second `kind delete` is a safety net: on one test run Docker failed to stop the node containers on the first attempt ("did not receive an exit event"), and repeating the command finished the job.

## 21. Legacy you will still see

| Old | Status | Use instead |
|---|---|---|
| in-tree volume plugins (`awsElasticBlockStore`, `azureDisk`, `azureFile`, `gcePersistentDisk`, `cinder`, `vsphereVolume`) | migrated to CSI; most removed from the API | CSI drivers via StorageClasses and PVCs |
| `cephfs`, `rbd`, `glusterfs`, `portworxVolume`, `flocker`, `quobyte`, `storageos`, `scaleIO` volume types | removed or deprecated | the corresponding CSI drivers (Rook for Ceph) |
| `gitRepo` volume | disabled by default in 1.33 and gone from the kubelet since 1.36 (the docs name 1.35 as the last release that could use it); it ran `git` on the node | an init container that clones into an `emptyDir` |
| annotation `volume.beta.kubernetes.io/storage-class` | deprecated | `spec.storageClassName` |
| annotation `storageclass.beta.kubernetes.io/is-default-class` | deprecated | `storageclass.kubernetes.io/is-default-class` |
| `persistentVolumeReclaimPolicy: Recycle` | deprecated | dynamic provisioning with `Delete` |
| `kubernetes.io/service-account-token` Secrets (long-lived tokens) | no longer created automatically since 1.24; legacy ones are cleaned up | projected ServiceAccount tokens, `kubectl create token` |
| `snapshot.storage.k8s.io/v1beta1` | removed | `snapshot.storage.k8s.io/v1` |
| Docker image `postgres` data at `/var/lib/postgresql/data` | changed in PostgreSQL 18 images | mount at `/var/lib/postgresql` |
| `kubectl create secret ... --dry-run` (without `=client`) | removed flag form | `--dry-run=client` |
| Helm 2 `helm repo add` + `helm install --name` habits | outdated | `helm install NAME CHART --repo URL` or OCI references |

## 22. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Expecting env vars to change when the ConfigMap changes | the app keeps old values | roll out (`kubectl rollout restart`, hash annotations, Reloader) or read config from mounted files |
| `subPath` mount of a ConfigMap/Secret | the file never updates | mount the whole volume into a directory, or restart on change |
| Unquoted numbers/booleans in ConfigMap `data` | `cannot unmarshal number into Go struct field ConfigMap.data of type string` | quote every value |
| Missing ConfigMap/Secret | Pod stuck in `CreateContainerConfigError` or `ContainerCreating` | create it first, or mark the reference `optional: true` |
| `envFrom` of a ConfigMap that also holds whole files | odd variables like `nginx.conf=...` in the environment | separate file-like and variable-like ConfigMaps |
| Believing base64 is protection | secrets readable by anyone with `get secrets`; plain text in etcd | RBAC, encryption at rest, external secret managers |
| Secrets in env vars | secrets in crash dumps, debug output, child processes | mount as files; use `*_FILE` settings |
| Secret manifests committed to Git | leaked credentials | Sealed Secrets, SOPS, External Secrets Operator |
| `imagePullSecrets` in another namespace | `ErrImagePull`, `no basic auth credentials` | create the pull Secret in the Pod's namespace; attach it to the ServiceAccount |
| Env file for `fileKeyRef` without single quotes | `couldn't parse env file` | write `KEY='value'` |
| `emptyDir` with `medium: Memory` and big files | container OOM-killed | `sizeLimit`, and account for it in the memory limit |
| `hostPath` for application data | data "disappears" after rescheduling; security findings | PVCs; restrict `hostPath` with Pod Security |
| `Delete` reclaim policy on important data | data gone after `kubectl delete pvc` or namespace deletion | `Retain` for critical classes, backups, deletion protection |
| `Released` PV not reused | new claims stay `Pending` | clean the data, remove `spec.claimRef` |
| `Immediate` binding with zonal or local storage | Pod `Pending`: volume node affinity conflict | `volumeBindingMode: WaitForFirstConsumer` |
| `RollingUpdate` Deployment with an RWO volume | new Pod stuck `ContainerCreating` (`Multi-Attach error`) | `strategy: Recreate`, or a StatefulSet |
| Expanding a PVC of a class without `allowVolumeExpansion` | `Forbidden: only dynamically provisioned pvc can be resized` | use an expandable class (migrate data) |
| Treating snapshots as backups | data lost with the storage system | off-site backups (Velero, database tools) |
| PostgreSQL 18+ volume at `/var/lib/postgresql/data` | the container exits with the "in 18+, these Docker images..." error | mount at `/var/lib/postgresql` |
| Changing an init SQL script for an existing database | nothing happens | migrations; init scripts run only on an empty data directory |
| Losing the Sealed Secrets private key | sealed files in Git cannot be decrypted | back up the key Secret in `kube-system` |

## 23. Cheat sheet

```sh
# ConfigMaps
kubectl create configmap NAME --from-literal=K=V --from-file=[KEY=]path --from-env-file=file.env
kubectl create configmap NAME --from-file=dir/ --dry-run=client -o yaml > cm.yaml
kubectl get configmap NAME -o jsonpath='{.data.KEY}'
kubectl patch configmap NAME --type merge -p '{"data":{"K":"V"}}'

# Secrets
kubectl create secret generic NAME --from-literal=password='...'
kubectl create secret tls NAME --cert=tls.crt --key=tls.key
kubectl create secret docker-registry NAME --docker-server=REG --docker-username=U --docker-password=P
kubectl get secret NAME -o jsonpath='{.data.password}' | base64 -d
kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'

# Consuming (Pod spec)
#   env[].valueFrom.configMapKeyRef / secretKeyRef / fieldRef / resourceFieldRef / fileKeyRef
#   envFrom[].configMapRef / secretRef  (+ prefix)
#   volumes[].configMap / secret / downwardAPI / projected / emptyDir / persistentVolumeClaim / ephemeral / image
#   volumeMounts[].subPath (no updates!) / subPathExpr / readOnly

# Rollouts after config changes
kubectl rollout restart deployment/NAME
#   reloader.stakater.com/auto: "true"   (annotation, with Reloader installed)

# Storage
kubectl get storageclass; kubectl get pv; kubectl get pvc -A
kubectl describe pvc NAME                     # events: binding, provisioning errors
kubectl patch pvc NAME -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'   # expand
kubectl patch pv NAME --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'   # reuse a Released PV
kubectl get volumesnapshotclass,volumesnapshot,volumesnapshotcontent
#   restore: PVC spec.dataSource: {apiGroup: snapshot.storage.k8s.io, kind: VolumeSnapshot, name: SNAP}
#   clone:   PVC spec.dataSource: {kind: PersistentVolumeClaim, name: SRC}

# Sealed Secrets / ESO
kubectl create secret generic NAME --from-literal=k=v --dry-run=client -o yaml | kubeseal --format yaml > sealed.yaml
kubectl get externalsecret,secretstore,clustersecretstore -A
```

## 24. Official references

- ConfigMaps: https://kubernetes.io/docs/concepts/configuration/configmap/ ; configure a Pod to use a ConfigMap: https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/
- Secrets: https://kubernetes.io/docs/concepts/configuration/secret/ ; good practices: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- Encrypting Secret data at rest: https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/
- Pull an image from a private registry: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/
- Downward API: https://kubernetes.io/docs/concepts/workloads/pods/downward-api/
- Define dependent environment variables: https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/ ; environment variables from a file: https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-via-file/
- Volumes: https://kubernetes.io/docs/concepts/storage/volumes/ ; projected volumes: https://kubernetes.io/docs/concepts/storage/projected-volumes/ ; ephemeral volumes: https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/ ; image volumes: https://kubernetes.io/docs/tasks/configure-pod-container/image-volumes/
- Persistent Volumes: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- Storage Classes: https://kubernetes.io/docs/concepts/storage/storage-classes/ ; dynamic provisioning: https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/ ; volume attributes classes: https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/
- Volume snapshots: https://kubernetes.io/docs/concepts/storage/volume-snapshots/ ; snapshot classes: https://kubernetes.io/docs/concepts/storage/volume-snapshot-classes/ ; cloning: https://kubernetes.io/docs/concepts/storage/volume-pvc-datasource/
- Kubernetes CSI documentation: https://kubernetes-csi.github.io/docs/ ; CSI hostpath driver: https://github.com/kubernetes-csi/csi-driver-host-path ; external-snapshotter: https://github.com/kubernetes-csi/external-snapshotter
- local-path-provisioner: https://github.com/rancher/local-path-provisioner
- StatefulSet PVC retention: https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#persistentvolumeclaim-retention
- Sealed Secrets: https://github.com/bitnami/sealed-secrets
- External Secrets Operator: https://external-secrets.io/latest/ ; fake provider: https://external-secrets.io/latest/provider/fake/
- Secrets Store CSI Driver: https://secrets-store-csi-driver.sigs.k8s.io/
- HashiCorp Vault on Kubernetes: https://developer.hashicorp.com/vault/docs/platform/k8s
- Stakater Reloader: https://github.com/stakater/Reloader
- PostgreSQL Docker image (PGDATA change in 18): https://hub.docker.com/_/postgres ; https://github.com/docker-library/postgres/pull/1259
- CloudNativePG: https://cloudnative-pg.io/
