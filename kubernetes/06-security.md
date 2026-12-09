# Security

A Kubernetes cluster runs other people's code, holds credentials for databases and clouds, and exposes a powerful API. This guide is about locking it down: who may talk to the API (**authentication**), what they may do (**authorization** with RBAC), how workloads get their own identity (**ServiceAccounts** and bound tokens), what pods may do on a node (**Pod Security Standards** and **security contexts**), how to enforce rules on every object (**admission control**: ValidatingAdmissionPolicy, MutatingAdmissionPolicy, Kyverno, Gatekeeper), how to trust images (digests, signatures, scanning), and how to protect and observe the control plane itself (**encryption at rest** and **audit logs**). It ends with a checklist.

NetworkPolicies are covered in depth in [guide 03](03-networking.md); here they appear only as an isolation recipe. Secrets as an application feature are in [guide 04](04-configuration-and-storage.md). Writing your own admission webhooks is in [guide 09](09-extending-kubernetes.md), and multi-tenancy, managed-cluster identity (EKS, AKS, GKE) and upgrades are in [guide 10](10-production-operations.md).

> **Every example was run.** Each file starts with a `# file:` comment, and the `console` blocks show the real commands and their real output on a kind cluster. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (ages, random suffixes, keys, timestamps, IP addresses and ports). Every block starts with `kubectl config use-context kind-g06`, which is harmless when you have only one cluster. Examples that cannot work on kind are shown and labeled **not run**, with the reason.

Versions (December 2026): Kubernetes **1.37.0** (kind 0.33 node image), `kubectl` 1.37.3, Helm 4.3.2, Kyverno 1.20.0 (Helm chart 3.10.0), cosign 3.1.6, Trivy 0.77.0, OpenSSL 3.5. Images: `busybox:1.38`, `nginx:1.31-alpine`, `nginxinc/nginx-unprivileged:1.31-alpine`, `curlimages/curl:8.23.0`, `registry:3.1.3`.

## Table of Contents

1. [The lab cluster](#1-the-lab-cluster)
2. [The 4Cs and the life of an API request](#2-the-4cs-and-the-life-of-an-api-request)
3. [Authentication](#3-authentication)
4. [Authorization with RBAC](#4-authorization-with-rbac)
5. [ServiceAccounts and tokens](#5-serviceaccounts-and-tokens)
6. [Pod Security Standards and Pod Security Admission](#6-pod-security-standards-and-pod-security-admission)
7. [Security contexts in depth](#7-security-contexts-in-depth)
8. [NetworkPolicies for isolation](#8-networkpolicies-for-isolation)
9. [Admission control: ValidatingAdmissionPolicy and MutatingAdmissionPolicy](#9-admission-control-validatingadmissionpolicy-and-mutatingadmissionpolicy)
10. [Policy engines: Kyverno and Gatekeeper](#10-policy-engines-kyverno-and-gatekeeper)
11. [Image security: digests, pull policies and registries](#11-image-security-digests-pull-policies-and-registries)
12. [Signing and scanning images](#12-signing-and-scanning-images)
13. [Protecting Secrets](#13-protecting-secrets)
14. [Exposing the API server safely](#14-exposing-the-api-server-safely)
15. [Encryption of Secrets at rest](#15-encryption-of-secrets-at-rest)
16. [Audit logging](#16-audit-logging)
17. [Node security and sandboxed runtimes](#17-node-security-and-sandboxed-runtimes)
18. [Multi-tenancy](#18-multi-tenancy)
19. [A security checklist](#19-a-security-checklist)
20. [Legacy you will still see](#20-legacy-you-will-still-see)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet](#22-cheat-sheet)
23. [Official references](#23-official-references)

---

## 1. The lab cluster

Two control-plane features in this guide must be switched on when the API server starts: **encryption of Secrets at rest** (section 15) and **audit logging** (section 16). kind lets us pass extra flags to the API server with `kubeadmConfigPatches` (kind uses kubeadm internally) and make files from the host visible inside the node container with `extraMounts`. The API server runs as a static pod, so the files must also be mounted into **its** container, with `extraVolumes`.

First the two configuration files. They are explained in detail in their sections; for now, note that the encryption key is a fixed demo value: **never** reuse it, and generate real keys with `head -c 32 /dev/urandom | base64`.

```yaml
# file: security/encryption.yaml
# Encrypt Secrets at rest with secretbox (XSalsa20 + Poly1305).
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: [secrets]
  providers:
  - secretbox:                     # the first provider is used to WRITE
      keys:
      - name: key1
        secret: dGhpcyBpcyBhIGRlbW8ga2V5LCBuZXZlciB1c2UgaXQ=   # "this is a demo key, never use it"
  - identity: {}                   # still able to READ old unencrypted data
```

```yaml
# file: security/audit-policy.yaml
# Which API requests to record, and how much of each. The first matching rule wins.
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]       # log each request once, when the response is complete
rules:
# Noise: health checks, leader election, events, and the control plane's own reads.
- level: None
  nonResourceURLs: ["/healthz*", "/readyz*", "/livez*", "/version", "/openapi*", "/api*"]
- level: None
  resources:
  - {group: "", resources: [events]}
  - {group: coordination.k8s.io, resources: [leases]}
- level: None
  users: [system:kube-scheduler, system:kube-controller-manager, system:apiserver, system:kube-proxy]
  verbs: [get, list, watch]
- level: None
  userGroups: [system:nodes]
  verbs: [get, list, watch]
# Never log the content of Secrets, ConfigMaps or tokens: metadata only.
- level: Metadata
  resources:
  - {group: "", resources: [secrets, configmaps, serviceaccounts/token]}
  - {group: authentication.k8s.io, resources: [tokenreviews]}
# Full request and response for RBAC changes.
- level: RequestResponse
  resources:
  - {group: rbac.authorization.k8s.io}
# Request bodies for every other change.
- level: Request
  verbs: [create, update, patch, delete, deletecollection]
# Everything else (reads): who, what, when.
- level: Metadata
```

Now the cluster: one control plane with the two features, and one worker.

```yaml
# file: kind-g06.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: g06
nodes:
- role: control-plane
  extraMounts:                          # host directory -> node container
  - hostPath: ./security                # relative to where you run "kind create"
    containerPath: /etc/kubernetes/security
    readOnly: true
  kubeadmConfigPatches:
  - |
    kind: ClusterConfiguration
    apiServer:
      extraArgs:                        # extra kube-apiserver flags
        encryption-provider-config: /etc/kubernetes/security/encryption.yaml
        audit-policy-file: /etc/kubernetes/security/audit-policy.yaml
        audit-log-path: /var/log/kubernetes/audit/audit.log
        audit-log-maxsize: "200"        # MB before rotation
        audit-log-maxbackup: "3"
      extraVolumes:                     # node directory -> kube-apiserver container
      - name: security
        hostPath: /etc/kubernetes/security
        mountPath: /etc/kubernetes/security
        readOnly: true
        pathType: Directory
      - name: audit-logs
        hostPath: /var/log/kubernetes/audit
        mountPath: /var/log/kubernetes/audit
        readOnly: false
        pathType: DirectoryOrCreate
- role: worker
```

```console
$ kind create cluster --config kind-g06.yaml --quiet
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl wait --for=condition=Ready nodes --all --timeout=180s
node/g06-control-plane condition met
node/g06-worker condition met
$ kubectl wait --for=condition=Ready pods --all -n kube-system --timeout=180s >/dev/null && echo system pods ready
system pods ready
$ docker exec g06-control-plane grep -E 'encryption-provider|audit-policy|authorization-mode|admission-plugins' /etc/kubernetes/manifests/kube-apiserver.yaml
    - --authorization-mode=Node,RBAC
    - --enable-admission-plugins=NodeRestriction
    - --audit-policy-file=/etc/kubernetes/security/audit-policy.yaml
    - --encryption-provider-config=/etc/kubernetes/security/encryption.yaml
```

The last command shows the flags the API server really runs with, from its static pod manifest on the control-plane node. Besides our two flags you can see two defaults that this guide explains: the **Node** and **RBAC** authorizers (section 4) and the **NodeRestriction** admission plugin (section 17).

As in the other guides, we copy the images used here into the nodes once. This is optional; without it the nodes pull them from Docker Hub.

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ for i in busybox:1.38 nginx:1.31-alpine nginxinc/nginx-unprivileged:1.31-alpine curlimages/curl:8.23.0; do docker pull -q $i; done
docker.io/library/busybox:1.38
docker.io/library/nginx:1.31-alpine
docker.io/nginxinc/nginx-unprivileged:1.31-alpine
docker.io/curlimages/curl:8.23.0
$ docker save --platform linux/amd64 -o images.tar busybox:1.38 nginx:1.31-alpine nginxinc/nginx-unprivileged:1.31-alpine curlimages/curl:8.23.0
$ kind load image-archive images.tar --name g06 && rm images.tar && echo loaded
loaded
```

(Use `linux/arm64` on an ARM machine. [Guide 05](05-scheduling-resources-autoscaling.md) explains why `docker save` plus `kind load image-archive` is more reliable than `kind load docker-image` with Docker's containerd image store.)

## 2. The 4Cs and the life of an API request

The Kubernetes documentation describes cloud-native security as four nested layers, the **4Cs**. Each layer can only be as secure as the one around it:

| Layer | What you protect | Examples |
|---|---|---|
| **Cloud** (or data centre) | the machines and networks the cluster runs on | cloud IAM, private networks, firewalled API endpoint, encrypted disks |
| **Cluster** | the Kubernetes API and its components | authentication, RBAC, admission policies, audit logs, encryption at rest, node hardening |
| **Container** | what a container can do on its node | non-root users, dropped capabilities, seccomp, read-only file systems, sandboxed runtimes, trusted images |
| **Code** | the application itself | dependency scanning, TLS between services, secrets handling, input validation |

This guide is about the **Cluster** and **Container** layers. Most of it follows the path of a single request to the API server:

```
kubectl / a pod / a controller
   │  TLS
   ▼
1. Authentication     who are you?          client certificate, bearer token, OIDC, ...  → 401 if nobody recognises you
2. Authorization      may you do this?      Node, RBAC, Webhook authorizers              → 403 Forbidden
3. Mutating admission change the object     built-in plugins, MutatingAdmissionPolicy, mutating webhooks (Kyverno)
4. Schema validation
5. Validating admission accept or reject    PodSecurity, ResourceQuota, ValidatingAdmissionPolicy, webhooks
6. Persist to etcd    (encrypted at rest, section 15)
   … and every step is recorded by the audit log (section 16)
```

Admission (steps 3–5) only runs for requests that **change** something (create, update, delete, connect such as `exec`); reads are decided by authorization alone.

## 3. Authentication

Kubernetes has **no user database**. There is no `User` object and no `kubectl create user`. A "user" is just a name (and groups) that an **authenticator** extracts from a request. Two kinds of identities exist:

- **Normal users**: humans and external tools. Their identity comes from something outside the cluster: a client certificate signed by the cluster CA, an OIDC token from an identity provider, a token checked by a webhook, a cloud IAM identity.
- **ServiceAccounts**: identities for workloads, stored as real objects in a namespace, with tokens issued by the API server (section 5). Their user name is `system:serviceaccount:<namespace>:<name>`.

The API server runs several authenticators in turn; the first that recognises the request wins. Requests nobody recognises are **anonymous** (`system:anonymous`, group `system:unauthenticated`) if anonymous auth is on, and get `401 Unauthorized` otherwise.

| Method | How the client proves who it is | Typical use |
|---|---|---|
| **X.509 client certificate** | TLS client certificate signed by a CA the API server trusts; `CN` = user name, `O` = groups | cluster admins, components (kubelet, scheduler), break-glass access |
| **ServiceAccount token** | a JWT signed by the API server (`Authorization: Bearer ...`) | pods and CI systems |
| **OIDC / JWT** | a JWT from an external identity provider (Entra ID, Okta, Keycloak, Dex, Google...) | humans in real organisations |
| **Webhook token** | the API server asks an external service to validate an opaque token | cloud IAM integrations (EKS, GKE) |
| **Bootstrap token** | short token from a Secret in `kube-system` | joining new nodes (`kubeadm join`) |
| **Authenticating proxy** | a front proxy sets `X-Remote-User` headers, trusted by its client certificate | API aggregation, special setups |
| ~~Static token file~~ | a CSV file on the control plane | legacy; avoid |

### Who am I?

`kubectl auth whoami` asks the API server how it authenticated you (a `SelfSubjectReview`):

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl auth whoami
ATTRIBUTE                                           VALUE
Username                                            kubernetes-admin
Groups                                              [kubeadm:cluster-admins system:authenticated]
Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<any>]
$ kubectl config view --minify --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -issuer
subject=O=kubeadm:cluster-admins, CN=kubernetes-admin
issuer=CN=kubernetes
```

The kind kubeconfig holds a client certificate with `CN=kubernetes-admin` and `O=kubeadm:cluster-admins`. kubeadm binds the group `kubeadm:cluster-admins` to the `cluster-admin` ClusterRole, so this certificate can do anything until it expires (one year). A certificate **cannot be revoked**: Kubernetes does not check revocation lists. That is the main reason not to hand out long-lived client certificates to people.

### Creating a user with a client certificate

The `certificates.k8s.io` API lets the cluster CA sign certificates, so you never need to touch the CA key. The workflow for a new developer, Jane, who belongs to the group `orders-devs`:

1. Jane creates a private key and a certificate signing request (CSR). The key never leaves her machine.
2. An admin wraps the CSR in a `CertificateSigningRequest` object with the signer `kubernetes.io/kube-apiserver-client`.
3. An admin approves it; the controller manager signs it.
4. Jane downloads the certificate and builds a kubeconfig.

The admin's part, wrapping a CSR into a Kubernetes object, is a small script. `expirationSeconds` asks for a short-lived certificate (the signer may shorten it further; the default maximum is one year):

```sh
# file: jane/make-csr.sh
# Wraps jane.csr into a CertificateSigningRequest manifest.
cat <<EOF
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: $(base64 -w0 < jane.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400        # 24 hours
  usages: [client auth]
EOF
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd jane
$ openssl genpkey -algorithm ed25519 -out jane.key
$ openssl req -new -key jane.key -subj "/CN=jane/O=orders-devs" -out jane.csr
$ openssl req -in jane.csr -noout -subject
subject=CN=jane, O=orders-devs
```

Now the admin turns the CSR into a `CertificateSigningRequest` with the script, approves it, and fetches the signed certificate:


```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd jane
$ sh make-csr.sh | kubectl apply -f -
certificatesigningrequest.certificates.k8s.io/jane created
$ kubectl get csr jane
NAME   AGE   SIGNERNAME                            REQUESTOR          REQUESTEDDURATION   CONDITION
jane   <any>   kubernetes.io/kube-apiserver-client   kubernetes-admin   24h                 Pending
$ kubectl certificate approve jane
certificatesigningrequest.certificates.k8s.io/jane approved
$ kubectl wait --for=jsonpath='{.status.certificate}' csr/jane --timeout=60s >/dev/null && kubectl get csr jane -o jsonpath='{.status.conditions[0].type}{"\n"}'
Approved
$ kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
$ openssl x509 -in jane.crt -noout -subject -issuer
subject=O=orders-devs, CN=jane
issuer=CN=kubernetes
```

Now a kubeconfig for Jane, in its own file so we do not touch the admin's. It needs the API server address and CA (copied from the admin kubeconfig) plus Jane's certificate and key:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd jane
$ kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > ca.crt
$ KUBECONFIG=jane.kubeconfig kubectl config set-cluster g06 --server=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}') --certificate-authority=ca.crt --embed-certs
Cluster "g06" set.
$ KUBECONFIG=jane.kubeconfig kubectl config set-credentials jane --client-certificate=jane.crt --client-key=jane.key --embed-certs
User "jane" set.
$ KUBECONFIG=jane.kubeconfig kubectl config set-context jane@g06 --cluster=g06 --user=jane --namespace=orders
Context "jane@g06" created.
$ KUBECONFIG=jane.kubeconfig kubectl config use-context jane@g06
Switched to context "jane@g06".
$ KUBECONFIG=jane.kubeconfig kubectl auth whoami
ATTRIBUTE                                           VALUE
Username                                            jane
Groups                                              [orders-devs system:authenticated]
Extra: authentication.kubernetes.io/credential-id   [X509SHA256=<any>]
$ KUBECONFIG=jane.kubeconfig kubectl get pods
Error from server (Forbidden): pods is forbidden: User "jane" cannot list resource "pods" in API group "" in the namespace "orders"
```

Jane is **authenticated** (the API server knows who she is) but not **authorized** to do anything: `403 Forbidden`, not `401 Unauthorized`. Section 4 gives her permissions. Every authenticated user is also in the group `system:authenticated`, which by default may only do discovery and self-reviews.

Things to know about client certificates:

- Ed25519 keys are fine (as here); RSA 2048+ and ECDSA P-256 work too.
- The groups are baked into the certificate. Moving Jane to another team means a new certificate.
- There is no revocation. Keep certificates short-lived (`expirationSeconds`), or rotate the cluster CA if one leaks. On managed clusters, prefer the provider's IAM integration.
- Certificates with `O=system:masters` bypass RBAC entirely (the group is hard-wired to "allow everything") and cannot be restricted. The API server refuses to even accept a CSR for that group, as the next example shows, but anyone who holds the CA key (`/etc/kubernetes/pki/ca.key` on control-plane nodes) can still make one. Protect that key like the cluster itself.

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd jane
$ openssl genpkey -algorithm ed25519 -out evil.key
$ openssl req -new -key evil.key -subj "/CN=evil/O=system:masters" -out evil.csr
$ sed 's/jane/evil/g' make-csr.sh | sh | kubectl apply -f -
Error from server (Forbidden): error when creating "STDIN": certificatesigningrequests.certificates.k8s.io "evil" is forbidden: use of kubernetes.io/kube-apiserver-client signer with system:masters group is not allowed
```

### Bearer tokens

Every other method sends a token in the `Authorization: Bearer <token>` header. The most common, ServiceAccount tokens, are covered in section 5. For any bearer token you can check what the API server makes of it with a `TokenReview`, the same API that webhook authenticators and other services (for example the kubelet, or a service mesh) use:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create token default --duration=10m > token.txt
$ printf '{"apiVersion":"authentication.k8s.io/v1","kind":"TokenReview","spec":{"token":"%s"}}' "$(cat token.txt)" | kubectl create -f - -o jsonpath='{.status.authenticated} {.status.user.username} {.status.user.groups}{"\n"}'
true system:serviceaccount:default:default ["system:serviceaccounts","system:serviceaccounts:default","system:authenticated"]
$ printf '{"apiVersion":"authentication.k8s.io/v1","kind":"TokenReview","spec":{"token":"not-a-token"}}' | kubectl create -f - -o jsonpath='{.status.error}{"\n"}'
invalid bearer token
```

### OIDC for humans (not run)

For people, the recommended setup is **OIDC**: users log in to an identity provider, get a short-lived ID token (a JWT), and kubectl sends it. The API server validates the token's signature against the provider's public keys, then maps claims to a user name and groups. No certificates to distribute, central offboarding, MFA in the identity provider.

Since Kubernetes 1.34 (GA) the API server can be configured with a **structured authentication configuration** file (`--authentication-config`). It is the modern alternative to the old `--oidc-*` flags (you cannot use both), reloads without a restart, supports several providers at once, and maps claims with CEL. It was not run here because it needs a real identity provider reachable from the API server:

```yaml
# Not run: needs an OIDC identity provider.
apiVersion: apiserver.config.k8s.io/v1
kind: AuthenticationConfiguration
jwt:
- issuer:
    url: https://login.example.com/realms/acme      # must serve /.well-known/openid-configuration
    audiences: [kubernetes]
  claimValidationRules:
  - expression: 'claims.email_verified == true'
    message: email must be verified
  claimMappings:
    username:
      expression: '"oidc:" + claims.email'          # prefix to avoid clashes with other users
    groups:
      expression: 'claims.groups.map(g, "oidc:" + g)'
  userValidationRules:
  - expression: "!user.username.startsWith('system:')"
    message: username cannot use the reserved system: prefix
```

On the client side, the `kubelogin` plugin (`kubectl oidc-login`) opens the browser, runs the OIDC flow and caches tokens; it plugs into kubeconfig as an **exec credential plugin**. The cloud CLIs (`aws eks get-token`, `kubelogin` for Azure, `gke-gcloud-auth-plugin`) are exec plugins too:

```yaml
# Not run: kubeconfig user entry with an exec credential plugin.
users:
- name: jane-oidc
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1
      command: kubectl
      args: [oidc-login, get-token, --oidc-issuer-url=https://login.example.com/realms/acme, --oidc-client-id=kubernetes]
      interactiveMode: IfAvailable
```

### Impersonation

A user with the `impersonate` verb can act as someone else by sending `Impersonate-User` / `Impersonate-Group` headers; `kubectl --as=jane --as-group=orders-devs` does exactly that. Admins use it constantly to test permissions (section 4). It is also a powerful privilege: anyone who may impersonate `system:masters` members is an admin. Kubernetes 1.37 also has **constrained impersonation** (beta, `ConstrainedImpersonation`), which limits an impersonator to specific actions instead of "everything the impersonated user can do".

## 4. Authorization with RBAC

After authentication, every request is described by **attributes**: user, groups, verb, API group, resource, subresource, namespace, name (and for non-resource requests, a path). The API server asks its **authorizers** in order (`--authorization-mode=Node,RBAC` on kind); the first that says *allow* or *deny* decides, and if none allows, the answer is 403.

- **Node** authorizes kubelets (`system:node:<name>` in group `system:nodes`) to read only what their own pods need: their Secrets, ConfigMaps, PVCs.
- **RBAC** (role-based access control) handles everyone else. RBAC rules **only add** permissions: there are no "deny" rules, and everything not granted is forbidden.
- **Webhook** asks an external service (used by some managed clusters for cloud IAM). Kubernetes 1.32+ also supports a structured `AuthorizationConfiguration` file with several webhooks and CEL match conditions.

### The four RBAC objects

| Object | Scope | Contains |
|---|---|---|
| **Role** | one namespace | rules: which verbs on which resources, in that namespace |
| **ClusterRole** | cluster | rules for cluster-scoped resources (nodes, namespaces, PVs), non-resource URLs (`/healthz`), or a reusable set of namespaced rules |
| **RoleBinding** | one namespace | grants a Role **or a ClusterRole** to subjects, **only in that namespace** |
| **ClusterRoleBinding** | cluster | grants a ClusterRole to subjects **in every namespace** and for cluster-scoped resources |

Subjects are `User`, `Group` or `ServiceAccount`. A rule lists `apiGroups` (`""` is the core group: pods, services, secrets...), `resources` (with subresources written `pods/log`, `pods/exec`, `deployments/scale`), optional `resourceNames`, and `verbs`: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`, plus special verbs `use`, `bind`, `escalate`, `impersonate`, `approve`, `sign`.

### A least-privilege role for the orders developers

Jane's team should be able to deploy and debug the orders application in its namespace, but not read Secrets, not change RBAC, and not exec into pods.

```yaml
# file: rbac/orders-developer.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: orders-developer
  namespace: orders
rules:
- apiGroups: [""]
  resources: [pods, services, configmaps, events, persistentvolumeclaims]
  verbs: [get, list, watch]
- apiGroups: [""]
  resources: [pods/log]                     # logs are a subresource: separate permission
  verbs: [get]
- apiGroups: [apps]
  resources: [deployments, statefulsets, replicasets]
  verbs: [get, list, watch, create, update, patch, delete]
- apiGroups: [apps]
  resources: [deployments/scale]
  verbs: [update, patch]
- apiGroups: [""]
  resources: [configmaps]
  resourceNames: [orders-config]            # may change this one ConfigMap only
  verbs: [update, patch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: orders-developers
  namespace: orders
subjects:
- kind: Group
  name: orders-devs                         # from the O= field of Jane's certificate
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: orders-developer
  apiGroup: rbac.authorization.k8s.io
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f rbac/orders-developer.yaml
namespace/orders created
role.rbac.authorization.k8s.io/orders-developer created
rolebinding.rbac.authorization.k8s.io/orders-developers created
$ kubectl create configmap orders-config -n orders --from-literal=currency=EUR
configmap/orders-config created
$ kubectl create secret generic orders-db -n orders --from-literal=password=s3cr3t
secret/orders-db created
```

Now as Jane, with her own kubeconfig (`--kubeconfig` selects the file for one command):

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd jane
$ kubectl --kubeconfig=jane.kubeconfig create deployment web --image=nginx:1.31-alpine
deployment.apps/web created
$ kubectl --kubeconfig=jane.kubeconfig rollout status deployment/web --timeout=120s | tail -1
deployment "web" successfully rolled out
$ kubectl --kubeconfig=jane.kubeconfig get pods -o name | sed 's/-[a-z0-9]*-[a-z0-9]*$/-.../'
pod/web-...
$ kubectl --kubeconfig=jane.kubeconfig get secrets
Error from server (Forbidden): secrets is forbidden: User "jane" cannot list resource "secrets" in API group "" in the namespace "orders"
$ kubectl --kubeconfig=jane.kubeconfig exec deploy/web -- id
error: unable to upgrade connection: pods "web-<any>" is forbidden: User "jane" cannot create resource "pods/exec" in API group "" in the namespace "orders"
$ kubectl --kubeconfig=jane.kubeconfig patch configmap orders-config -p '{"data":{"currency":"CHF"}}'
configmap/orders-config patched
$ kubectl --kubeconfig=jane.kubeconfig create configmap other
error: failed to create configmap: configmaps is forbidden: User "jane" cannot create resource "configmaps" in API group "" in the namespace "orders"
$ kubectl --kubeconfig=jane.kubeconfig get pods -n default
Error from server (Forbidden): pods is forbidden: User "jane" cannot list resource "pods" in API group "" in the namespace "default"
```

Note how precise the errors are: user, verb, resource, API group, namespace. `exec` is the `create` verb on the `pods/exec` subresource; `resourceNames` allowed exactly one ConfigMap (it cannot restrict `create` or `list`, because the name is not known or not single).

### Checking permissions with `kubectl auth can-i`

Admins rarely switch kubeconfigs; they **impersonate** (section 3) with `--as` and `--as-group`:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl auth can-i list pods -n orders --as=jane --as-group=orders-devs
yes
$ kubectl auth can-i get secrets -n orders --as=jane --as-group=orders-devs
no
$ kubectl auth can-i list pods -n orders --as=jane
no
$ kubectl auth can-i update configmaps/orders-config -n orders --as=jane --as-group=orders-devs
yes
$ kubectl auth can-i update configmaps/other -n orders --as=jane --as-group=orders-devs
no
$ kubectl auth can-i --list -n orders --as=jane --as-group=orders-devs | grep -E 'pods|deployments|configmaps' | sort
configmaps                                      []                  []                [get list watch]
configmaps                                      []                  [orders-config]   [update patch]
deployments.apps                                []                  []                [get list watch create update patch delete]
deployments.apps/scale                          []                  []                [update patch]
pods                                            []                  []                [get list watch]
pods/log                                        []                  []                [get]
```

The third command is a classic mistake: `--as=jane` alone impersonates a user with **no groups**, and Jane's permissions come from her group. Real requests carry the groups from the certificate; impersonation does not know them unless you pass `--as-group`. In scripts, `kubectl auth can-i` exits with status 0 for yes and 1 for no.

Under the hood these are `SubjectAccessReview` (for others) and `SelfSubjectAccessReview` (for yourself) API calls, which you can also send from programs.

### ClusterRoles: reusable roles

A RoleBinding may reference a **ClusterRole**; the permissions then apply only in the binding's namespace. That is how the four **user-facing default ClusterRoles** are meant to be used:

| ClusterRole | Allows |
|---|---|
| `view` | read most objects in a namespace, **except Secrets** and RBAC objects |
| `edit` | `view` + create/change most objects, including Secrets and `pods/exec`; not RBAC |
| `admin` | `edit` + manage Roles and RoleBindings in the namespace (a namespace owner) |
| `cluster-admin` | everything, everywhere (with a ClusterRoleBinding); everything in one namespace (with a RoleBinding) |

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create namespace orders-staging
namespace/orders-staging created
$ kubectl create rolebinding jane-view -n orders-staging --clusterrole=view --user=jane
rolebinding.rbac.authorization.k8s.io/jane-view created
$ kubectl auth can-i list deployments -n orders-staging --as=jane
yes
$ kubectl auth can-i list secrets -n orders-staging --as=jane
no
$ kubectl auth can-i list deployments -n kube-system --as=jane
no
```

`edit` is more powerful than it looks: it allows reading Secrets and `exec` into pods, and anyone who can create pods can run them as any ServiceAccount in the namespace (next section). Treat `edit` as "can act as any workload in this namespace".

### Aggregated ClusterRoles

A ClusterRole with an `aggregationRule` has no rules of its own; a controller fills them in from every ClusterRole that matches a label selector. The built-in `view`, `edit` and `admin` are aggregated: when you install a CRD, you add a small ClusterRole labelled `rbac.authorization.k8s.io/aggregate-to-view: "true"` and every namespace "viewer" can read the new type. The same mechanism works for your own roles:

```yaml
# file: rbac/aggregated.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: orders-auditor
aggregationRule:
  clusterRoleSelectors:
  - matchLabels:
      orders.example.com/aggregate-to-auditor: "true"
rules: []                                 # filled in by the controller
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: orders-auditor-workloads
  labels:
    orders.example.com/aggregate-to-auditor: "true"
rules:
- apiGroups: [apps]
  resources: [deployments]
  verbs: [get, list]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: orders-auditor-rbac
  labels:
    orders.example.com/aggregate-to-auditor: "true"
rules:
- apiGroups: [rbac.authorization.k8s.io]
  resources: [roles, rolebindings]
  verbs: [get, list]
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f rbac/aggregated.yaml
clusterrole.rbac.authorization.k8s.io/orders-auditor created
clusterrole.rbac.authorization.k8s.io/orders-auditor-workloads created
clusterrole.rbac.authorization.k8s.io/orders-auditor-rbac created
$ until kubectl get clusterrole orders-auditor -o jsonpath='{.rules[1].verbs[0]}' 2>/dev/null | grep -q get; do sleep 1; done
$ kubectl get clusterrole orders-auditor -o jsonpath='{range .rules[*]}{.apiGroups} {.resources} {.verbs}{"\n"}{end}' | sort
["apps"] ["deployments"] ["get","list"]
["rbac.authorization.k8s.io"] ["roles","rolebindings"] ["get","list"]
$ kubectl get clusterrole view -o jsonpath='{.aggregationRule.clusterRoleSelectors}{"\n"}'
[{"matchLabels":{"rbac.authorization.k8s.io/aggregate-to-view":"true"}}]
$ kubectl delete -f rbac/aggregated.yaml
clusterrole.rbac.authorization.k8s.io "orders-auditor" deleted
clusterrole.rbac.authorization.k8s.io "orders-auditor-workloads" deleted
clusterrole.rbac.authorization.k8s.io "orders-auditor-rbac" deleted
```

### Escalation prevention: you cannot grant what you do not have

RBAC protects itself. To create or update a Role or ClusterRole you must **already hold every permission** in it (or have the special `escalate` verb on roles). To create a binding you must hold the permissions of the referenced role (or have the `bind` verb on it). So a "team admin" who manages RBAC in a namespace cannot hand out more than they own.

Give Jane's group the right to manage Roles and RoleBindings in `orders`, and nothing else new:

```yaml
# file: rbac/rbac-manager.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: rbac-manager
  namespace: orders
rules:
- apiGroups: [rbac.authorization.k8s.io]
  resources: [roles, rolebindings]
  verbs: [get, list, create, update, patch, delete]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: orders-devs-rbac-manager
  namespace: orders
subjects:
- {kind: Group, name: orders-devs, apiGroup: rbac.authorization.k8s.io}
roleRef: {kind: Role, name: rbac-manager, apiGroup: rbac.authorization.k8s.io}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f rbac/rbac-manager.yaml
role.rbac.authorization.k8s.io/rbac-manager created
rolebinding.rbac.authorization.k8s.io/orders-devs-rbac-manager created
$ cd jane
$ kubectl --kubeconfig=jane.kubeconfig create role log-reader --verb=get --resource=pods/log
role.rbac.authorization.k8s.io/log-reader created
$ kubectl --kubeconfig=jane.kubeconfig create role secret-reader --verb=get --resource=secrets
Error from server (Forbidden): roles.rbac.authorization.k8s.io "secret-reader" is forbidden: user "jane" (groups=["orders-devs" "system:authenticated"]) is attempting to grant RBAC permissions not currently held:
{APIGroups:[""], Resources:["secrets"], Verbs:["get"]}
$ kubectl --kubeconfig=jane.kubeconfig create rolebinding jane-is-admin --clusterrole=admin --user=jane
error: failed to create rolebinding: rolebindings.rbac.authorization.k8s.io "jane-is-admin" is forbidden: user "jane" (groups=["orders-devs" "system:authenticated"]) is attempting to grant RBAC permissions not currently held:
...
```

Creating `log-reader` worked because Jane already has `get pods/log`. A role with `get secrets`, or a binding to `admin`, was refused, with a list of exactly the missing permissions.

### Escalation paths RBAC does not stop

RBAC prevents direct escalation, but several ordinary-looking permissions are equivalent to much more. Review any role that contains:

| Permission | Why it is dangerous |
|---|---|
| `create pods` (or Deployments, Jobs, DaemonSets...) in a namespace | the pod can mount **any ServiceAccount** of the namespace, any Secret as a volume or env var, and (without Pod Security) `hostPath: /` or `privileged: true`, which means root on the node |
| `get` / `list` / `watch` **secrets** | Secrets include ServiceAccount tokens and credentials; `list` returns the content of all of them, not just names |
| `create pods/exec`, `pods/attach`, `pods/portforward` | run commands inside, or reach, any pod in the namespace with its identity and secrets |
| `escalate`, `bind` on roles | bypass the escalation checks above |
| `impersonate` on users, groups or service accounts | become someone else, including admins |
| `create serviceaccounts/token` | mint tokens for any ServiceAccount in the namespace |
| `update nodes`, `nodes/proxy` | reach the kubelet API: exec into any pod on the node |
| `approve` + `sign` on CSRs | mint client certificates (for example `system:node:*` identities) |
| `create`/`update` webhook configurations, `mutatingadmissionpolicies` | intercept or rewrite every object in the cluster |
| `*` verbs or resources | includes all of the above, and future resources too |
| any binding to `system:authenticated` or `system:unauthenticated` | grants to everyone who can reach the API (in a cloud: possibly anyone with an account at that provider) |

Practical rules: bind roles to **groups**, not individual users; keep `cluster-admin` for a break-glass identity; prefer namespaced RoleBindings; review with `kubectl auth can-i --list --as=...`; keep RBAC in Git and apply it with `kubectl auth reconcile -f` (which also removes extra permissions when you use `--remove-extra-permissions`); and enforce Pod Security (section 6) so that "can create pods" does not mean "is root on the node".

## 5. ServiceAccounts and tokens

A **ServiceAccount** (SA) is the identity of a workload. Every namespace has one called `default`, and every pod runs as some ServiceAccount (`spec.serviceAccountName`, default `default`). Permissions are granted to ServiceAccounts with RBAC, exactly like users: the subject is `kind: ServiceAccount` with a name and namespace, or the groups `system:serviceaccounts` (all SAs) and `system:serviceaccounts:<namespace>`.

### The token in every pod

Unless told otherwise, the kubelet mounts a **projected volume** named `kube-api-access-<random>` at `/var/run/secrets/kubernetes.io/serviceaccount` with three files: a `token`, the cluster CA `ca.crt` and the `namespace`. Client libraries find them there automatically ("in-cluster config").

```yaml
# file: sa/orders-api-sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders-api
  namespace: orders
---
apiVersion: v1
kind: Pod
metadata:
  name: api-client
  namespace: orders
spec:
  serviceAccountName: orders-api
  containers:
  - name: curl
    image: curlimages/curl:8.23.0
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sa/orders-api-sa.yaml
serviceaccount/orders-api created
pod/api-client created
$ kubectl wait --for=condition=Ready pod/api-client -n orders --timeout=120s
pod/api-client condition met
$ kubectl get pod api-client -n orders -o json | python3 -c 'import json,sys; v=json.load(sys.stdin)["spec"]["volumes"][0]; print(v["name"].rsplit("-",1)[0], [list(x)[0] for x in v["projected"]["sources"]])'
kube-api-access ['serviceAccountToken', 'configMap', 'downwardAPI']
$ kubectl exec api-client -n orders -- ls /var/run/secrets/kubernetes.io/serviceaccount
ca.crt
namespace
token
```

The token is a **JWT** (JSON Web Token): three base64url parts, header.payload.signature. The payload is readable by anyone who has the token; only the signature is secret-protected. A small Python helper decodes it:

```python
# file: sa/jwt-claims.py
# Prints the claims of a JWT read from stdin (no signature check: for inspection only).
import base64, json, sys
payload = sys.stdin.read().strip().split(".")[1]
payload += "=" * (-len(payload) % 4)
claims = json.loads(base64.urlsafe_b64decode(payload))
k8s = claims.get("kubernetes.io", {})
print("sub:      ", claims["sub"])
print("aud:      ", claims["aud"])
print("lifetime: ", claims["exp"] - claims["iat"], "seconds")
if "warnafter" in k8s:
    print("warnafter:", k8s["warnafter"] - claims["iat"], "seconds")
print("bound to: ", "pod" if "pod" in k8s else "-", k8s.get("pod", {}).get("name", ""),
      "on node" if "node" in k8s else "", k8s.get("node", {}).get("name", ""))
print("has jti:  ", "jti" in claims)
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl exec api-client -n orders -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | python3 sa/jwt-claims.py
sub:       system:serviceaccount:orders:orders-api
aud:       ['https://kubernetes.default.svc.cluster.local']
lifetime:  31536000 seconds
warnafter: 3607 seconds
bound to:  pod api-client on node g06-worker
has jti:   True
```

What this tells you:

- **sub**: the identity. **aud** (audience): the token is meant for this API server; other services should reject it.
- **Bound**: the token names the pod (and the node). It becomes invalid as soon as the pod is deleted, even if it has not expired. These **bound service account tokens** replaced the old never-expiring Secret-based tokens in Kubernetes 1.24.
- **Lifetime**: the pod asked for 3607 seconds (an hour), but got **a year**, with a `warnafter` claim at one hour. That is the API server's `--service-account-extend-token-expiration` (on by default) protecting old client libraries that never re-read the file. The kubelet still refreshes the file every hour or so (at 80% of the requested lifetime), and the API server logs and counts the use of "stale" tokens, so you can find old clients before turning the extension off.
- **jti**: a unique token ID that appears in audit logs (section 16) to trace what a given token did.

### Using the token against the API with curl

Inside the pod, the API server is `https://kubernetes.default.svc`. Send the token as a bearer token and verify the server with the mounted CA:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl exec api-client -n orders -- sh -c 'D=/var/run/secrets/kubernetes.io/serviceaccount; curl -s --cacert $D/ca.crt -H "Authorization: Bearer $(cat $D/token)" https://kubernetes.default.svc/api/v1/namespaces/orders/pods' | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["code"], d["reason"]); print(d["message"])'
403 Forbidden
pods is forbidden: User "system:serviceaccount:orders:orders-api" cannot list resource "pods" in API group "" in the namespace "orders"
```

Authenticated, not authorized. Grant the ServiceAccount read access to pods in its namespace and try again:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create role pod-reader -n orders --verb=get,list,watch --resource=pods
role.rbac.authorization.k8s.io/pod-reader created
$ kubectl create rolebinding orders-api-pod-reader -n orders --role=pod-reader --serviceaccount=orders:orders-api
rolebinding.rbac.authorization.k8s.io/orders-api-pod-reader created
$ kubectl exec api-client -n orders -- sh -c 'D=/var/run/secrets/kubernetes.io/serviceaccount; curl -s --cacert $D/ca.crt -H "Authorization: Bearer $(cat $D/token)" https://kubernetes.default.svc/api/v1/namespaces/orders/pods' | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["kind"], sorted(p["metadata"]["name"].split("-")[0] for p in d["items"]))'
PodList ['api', 'web']
$ kubectl auth can-i list pods -n orders --as=system:serviceaccount:orders:orders-api
yes
$ kubectl auth can-i list pods -n default --as=system:serviceaccount:orders:orders-api
no
```

### Requesting tokens: the TokenRequest API

`kubectl create token` calls the **TokenRequest** API (`serviceaccounts/token` subresource) and prints a fresh token. You choose the lifetime, the audience, and optionally an object to bind it to. This is how CI systems and external tools should get tokens: short-lived and specific. We use it from **outside** the cluster, against the API server address in the kubeconfig:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create token orders-api -n orders --duration=10m > sa/token.txt
$ python3 sa/jwt-claims.py < sa/token.txt
sub:       system:serviceaccount:orders:orders-api
aud:       ['https://kubernetes.default.svc.cluster.local']
lifetime:  600 seconds
bound to:  - 
has jti:   True
$ kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > sa/ca.crt
$ curl -s --cacert sa/ca.crt -H "Authorization: Bearer $(cat sa/token.txt)" "$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')/api/v1/namespaces/orders/pods?limit=1" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["kind"], len(d["items"]), "item")'
PodList 1 item
```

A token bound to a pod dies with the pod. Here we bind one to the `api-client` pod, check it with a TokenReview, delete the pod and check again:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create token orders-api -n orders --duration=1h --bound-object-kind=Pod --bound-object-name=api-client > sa/bound.txt
$ python3 sa/jwt-claims.py < sa/bound.txt | grep bound
bound to:  pod api-client on node g06-worker
$ printf '{"apiVersion":"authentication.k8s.io/v1","kind":"TokenReview","spec":{"token":"%s"}}' "$(cat sa/bound.txt)" | kubectl create -f - -o jsonpath='{.status.authenticated} {.status.user.username}{"\n"}'
true system:serviceaccount:orders:orders-api
$ kubectl delete pod api-client -n orders --now --wait
pod "api-client" deleted from orders namespace
$ until printf '{"apiVersion":"authentication.k8s.io/v1","kind":"TokenReview","spec":{"token":"%s"}}' "$(cat sa/bound.txt)" | kubectl create -f - -o jsonpath='{.status.error}' | grep .; do sleep 2; done
[invalid bearer token, service account token has been invalidated]
```

The loop is there because the API server **caches** successful token checks for a few seconds; for a short moment after the pod is gone, the token still works. You can also bind to a Secret or a Node (`--bound-object-kind=Secret|Node`), and request a custom **audience** (`--audience=vault`) for tokens meant for another system: Vault, a cloud's workload identity federation, or your own services, which validate them through the cluster's OIDC discovery endpoint (`/.well-known/openid-configuration` and `/openid/v1/jwks`). That is how EKS Pod Identity / IRSA, GKE and AKS Workload Identity give pods cloud credentials without static keys.

### Turning the token off

Most pods never call the Kubernetes API, yet a stolen token from any of them can be used against it. Turn auto-mounting off on the ServiceAccount (or per pod; the pod setting wins):

```yaml
# file: sa/no-token.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: shipping
  namespace: orders
automountServiceAccountToken: false
---
apiVersion: v1
kind: Pod
metadata:
  name: shipping
  namespace: orders
spec:
  serviceAccountName: shipping
  containers:
  - name: worker
    image: busybox:1.38
    command: ["sleep", "infinity"]
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sa/no-token.yaml
serviceaccount/shipping created
pod/shipping created
$ kubectl wait --for=condition=Ready pod/shipping -n orders --timeout=120s
pod/shipping condition met
$ kubectl exec shipping -n orders -- ls /var/run/secrets/kubernetes.io/serviceaccount
ls: /var/run/secrets/kubernetes.io/serviceaccount: No such file or directory
command terminated with exit code 1
$ kubectl delete pod shipping -n orders --now
pod "shipping" deleted from orders namespace
```

A pod that **does** need a token for another audience can mount one explicitly with a `serviceAccountToken` projected volume (`audience`, `expirationSeconds`, `path`) even when auto-mounting is off.

### ServiceAccount best practices

- **One ServiceAccount per workload**, not `default`. Permissions then follow the workload and show up clearly in audit logs.
- `automountServiceAccountToken: false` on the `default` ServiceAccount of every namespace, and on any workload that does not talk to the API.
- Grant with namespaced RoleBindings; a ServiceAccount with cluster-wide `list secrets` is a cluster-wide credential dump.
- Do not create long-lived token Secrets (`type: kubernetes.io/service-account-token`) unless a legacy tool absolutely needs one; the token controller still fills them, and they **never expire**. The `LegacyServiceAccountTokenCleanUp` controller labels and later deletes auto-generated ones that are unused.
- Anyone who can create pods in a namespace can run a pod as **any** ServiceAccount there and read its token. Namespaces are the security boundary for ServiceAccounts: do not put a powerful SA in a namespace where untrusted users can create pods.
- ServiceAccounts can carry `imagePullSecrets`, which are added to every pod that uses them.

## 6. Pod Security Standards and Pod Security Admission

RBAC decides **who** may create a pod; it says nothing about **what** the pod may do on its node. A pod with `privileged: true`, `hostPID: true` or a `hostPath: /` volume is root on the node, and from there can read every Secret of every pod on that node and often the node's own credentials. Something must stop ordinary users from creating such pods.

The **Pod Security Standards** (PSS) define three levels:

| Level | Meaning | Forbids, among others |
|---|---|---|
| **privileged** | no restrictions | nothing; for system components (CNI, storage drivers, node agents) |
| **baseline** | blocks known privilege escalations, still runs most images unchanged | `privileged`, host namespaces (`hostNetwork`, `hostPID`, `hostIPC`), `hostPath` volumes, host ports, adding capabilities beyond a safe default set, unsafe sysctls, `Unconfined` seccomp/AppArmor, custom SELinux users/roles, `procMount: Unmasked` |
| **restricted** | current hardening best practice | everything baseline forbids, **plus**: must run as non-root (`runAsNonRoot: true`, no `runAsUser: 0`), must set `allowPrivilegeEscalation: false`, must drop `ALL` capabilities (may add back only `NET_BIND_SERVICE`), must set seccomp `RuntimeDefault` or `Localhost`, only safe volume types (no hostPath) |

**Pod Security Admission** (PSA) is the built-in admission controller (GA since 1.25, the replacement for the removed PodSecurityPolicy) that enforces those levels **per namespace**, configured with namespace labels:

```
pod-security.kubernetes.io/<MODE>: <LEVEL>
pod-security.kubernetes.io/<MODE>-version: <VERSION>     # e.g. v1.37, or latest (default)
```

| Mode | Effect on a violating pod |
|---|---|
| `enforce` | rejected |
| `warn` | accepted, the client gets a warning |
| `audit` | accepted, an annotation is added to the audit event (section 16) |

`warn` and `audit` also check **workload templates** (Deployments, Jobs, ...), so you see problems when you apply the Deployment rather than only when its pods fail. `enforce` checks only pods. Pinning `-version` protects you from a future Kubernetes release tightening a level under your feet.

### Trying a level before enforcing it

A server-side dry run of the label tells you which existing pods would violate the level, without changing anything:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl create namespace shop
namespace/shop created
$ kubectl run legacy-nginx -n shop --image=nginx:1.31-alpine
pod/legacy-nginx created
$ kubectl label --dry-run=server --overwrite namespace shop pod-security.kubernetes.io/enforce=restricted
Warning: existing pods in namespace "shop" violate the new PodSecurity enforce level "restricted:latest"
Warning: legacy-nginx: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/shop labeled (server dry run)
```

The stock `nginx` image fails four restricted checks. A common migration path is: **enforce baseline, warn and audit restricted**, fix the warnings, then enforce restricted.

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl label namespace shop pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/enforce-version=v1.37 pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/audit=restricted
namespace/shop labeled
$ kubectl run nginx2 -n shop --image=nginx:1.31-alpine
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "nginx2" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "nginx2" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "nginx2" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "nginx2" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
pod/nginx2 created
$ kubectl run privileged -n shop --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"privileged","image":"busybox:1.38","command":["sleep","3600"],"securityContext":{"privileged":true}}]}}'
Error from server (Forbidden): pods "privileged" is forbidden: violates PodSecurity "baseline:v1.37": privileged (container "privileged" must not set securityContext.privileged=true)
$ kubectl run host-fs -n shop --image=busybox:1.38 --overrides='{"spec":{"volumes":[{"name":"host","hostPath":{"path":"/"}}],"containers":[{"name":"host-fs","image":"busybox:1.38","command":["sleep","3600"],"volumeMounts":[{"name":"host","mountPath":"/host"}]}]}}'
Error from server (Forbidden): pods "host-fs" is forbidden: violates PodSecurity "baseline:v1.37": hostPath volumes (volume "host")
```

The messages say exactly which field to change. `nginx2` was admitted (baseline allows it) with a warning about the restricted level.

### Why baseline matters: what a hostPath pod can do

In a namespace **without** Pod Security, the same `host-fs` pod is accepted, and it can read the node's files, including the kubelet's credentials:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl run host-fs --image=busybox:1.38 --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"g06-worker"},"volumes":[{"name":"host","hostPath":{"path":"/"}}],"containers":[{"name":"host-fs","image":"busybox:1.38","command":["sleep","3600"],"volumeMounts":[{"name":"host","mountPath":"/host"}]}]}}'
pod/host-fs created
$ kubectl wait --for=condition=Ready pod/host-fs --timeout=120s
pod/host-fs condition met
$ kubectl exec host-fs -- ls /host/etc/kubernetes /host/var/lib/kubelet/pki
/host/etc/kubernetes:
kubelet.conf
manifests
pki

/host/var/lib/kubelet/pki:
kubelet-client-<any>.pem
kubelet-client-current.pem
kubelet.crt
kubelet.key
$ kubectl delete pod host-fs --now
pod "host-fs" deleted from default namespace
```

With the kubelet's client certificate, an attacker can act as the node: read the Secrets of every pod scheduled there (the Node authorizer allows exactly that). The `default` namespace has no Pod Security labels, which is why this worked.

### Enforcing restricted, and the Deployment trap

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl label namespace shop pod-security.kubernetes.io/enforce=restricted --overwrite
Warning: existing pods in namespace "shop" violate the new PodSecurity enforce level "restricted:v1.37"
Warning: legacy-nginx (and 1 other pod): allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/shop labeled
$ kubectl create deployment web -n shop --image=nginx:1.31-alpine
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "nginx" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "nginx" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "nginx" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "nginx" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
deployment.apps/web created
$ kubectl wait --for=condition=ReplicaFailure deployment/web -n shop --timeout=60s
deployment.apps/web condition met
$ kubectl get deployment web -n shop
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    0/1     0            0           <any>
$ kubectl get deployment web -n shop -o jsonpath='{.status.conditions[?(@.type=="ReplicaFailure")].message}{"\n"}' | grep -o 'violates PodSecurity "[^"]*": [a-zA-Z]* != false'
violates PodSecurity "restricted:v1.37": allowPrivilegeEscalation != false
```

Three things to notice:

1. Labelling a namespace **never** evicts running pods; you only get a warning about them. `legacy-nginx` and `nginx2` keep running until they are deleted.
2. The **Deployment** was created (only a warning, from the `warn` mode); its **pods** are rejected by `enforce`, and the Deployment silently sits at `0/1` with a `ReplicaFailure` condition. Always look there when a Deployment has no pods.
3. The warning says `restricted:latest` (the `warn` label has no version) while the rejection says `restricted:v1.37` (we pinned `enforce-version`).

A pod that passes `restricted`, using an image built to run as non-root:

```yaml
# file: psa/restricted-web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      automountServiceAccountToken: false
      securityContext:                       # pod level: applies to all containers
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: nginx
        image: nginxinc/nginx-unprivileged:1.31-alpine   # listens on 8080 as user 101
        ports:
        - containerPort: 8080
        securityContext:                     # container level
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: [ALL]
        volumeMounts:
        - {name: tmp, mountPath: /tmp}       # nginx needs a writable /tmp
      volumes:
      - name: tmp
        emptyDir: {}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl delete deployment web -n shop
deployment.apps "web" deleted from shop namespace
$ kubectl apply -f psa/restricted-web.yaml
deployment.apps/web created
$ kubectl rollout status deployment/web -n shop --timeout=120s | tail -1
deployment "web" successfully rolled out
$ kubectl delete pod legacy-nginx nginx2 -n shop --now
pod "legacy-nginx" deleted from shop namespace
pod "nginx2" deleted from shop namespace
```

No warning this time. This pod template is a good default for any stateless service.

### Exemptions and cluster-wide defaults

The PodSecurity admission plugin can also be configured with an `AdmissionConfiguration` file on the API server (`--admission-control-config-file`): cluster-wide **defaults** for namespaces without labels, and **exemptions** by user name, RuntimeClass or namespace (for example `kube-system`). Not run here, because it needs another API server flag; the shape is:

```yaml
# Not run: passed to kube-apiserver with --admission-control-config-file.
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: PodSecurity
  configuration:
    apiVersion: pod-security.admission.config.k8s.io/v1
    kind: PodSecurityConfiguration
    defaults:
      enforce: baseline
      enforce-version: latest
      audit: restricted
      warn: restricted
    exemptions:
      usernames: []
      runtimeClasses: []
      namespaces: [kube-system]
```

Managed clusters often set such defaults for you. Remember that namespace labels can be changed by anyone with `patch namespaces`; restrict that permission, or enforce the labels with a policy (section 10). PSA is deliberately simple: three fixed levels, no custom rules, no mutation. For "images must come from our registry" or "every Deployment needs a team label" you need the policy engines of sections 9 and 10.

## 7. Security contexts in depth

The `securityContext` fields decide with which Linux identity and which kernel restrictions a container runs. Some can be set for the whole pod (`spec.securityContext`), some only per container (`spec.containers[].securityContext`); where both exist, the container value wins.

| Field | Level | What it does |
|---|---|---|
| `runAsUser`, `runAsGroup` | pod, container | numeric UID/GID of the main process (overrides the image's `USER`) |
| `runAsNonRoot` | pod, container | the kubelet refuses to start the container if it would run as UID 0 |
| `fsGroup`, `fsGroupChangePolicy` | pod | group that owns (and may write) supported volumes; added to the process's groups |
| `supplementalGroups`, `supplementalGroupsPolicy` | pod | extra groups; policy `Strict` ignores groups from the image's `/etc/group` |
| `allowPrivilegeEscalation` | container | `false` sets the kernel's `no_new_privs`: setuid binaries and file capabilities cannot grant more privileges |
| `privileged` | container | almost all of the node: all capabilities, all devices, no seccomp/AppArmor |
| `capabilities.add` / `.drop` | container | Linux capabilities: pieces of root's power (`CHOWN`, `NET_RAW`, `SYS_ADMIN`...) |
| `readOnlyRootFilesystem` | container | the image file system is read-only; write only to volumes |
| `seccompProfile` | pod, container | system-call filter: `RuntimeDefault`, `Localhost` (a file on the node), `Unconfined` |
| `appArmorProfile` | pod, container | AppArmor profile (`RuntimeDefault`, `Localhost`, `Unconfined`) on nodes with AppArmor |
| `seLinuxOptions`, `seLinuxChangePolicy` | pod, container | SELinux label, on nodes with SELinux |
| `procMount` | container | `Unmasked` exposes the full `/proc` (only with user namespaces) |
| `sysctls` | pod | namespaced kernel parameters; "safe" ones are always allowed, others must be allowed on the kubelet |
| `hostUsers` (in `spec`, not `securityContext`) | pod | `false` runs the pod in its own **user namespace** |

### runAsNonRoot is a check, not a change

`runAsNonRoot: true` does not change the user. It makes the kubelet **verify** that the container will not run as UID 0 and refuse to start it otherwise. The stock `nginx` image runs as root:

```yaml
# file: sc/nonroot.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nonroot-check
spec:
  securityContext:
    runAsNonRoot: true
  containers:
  - name: nginx
    image: nginx:1.31-alpine
---
apiVersion: v1
kind: Pod
metadata:
  name: nonroot-fixed
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000                # a numeric UID: the check can now pass
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "sleep infinity"]
    volumeMounts:
    - {name: data, mountPath: /data}
  volumes:
  - name: data
    emptyDir: {}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sc/nonroot.yaml
pod/nonroot-check created
pod/nonroot-fixed created
$ kubectl wait --for=condition=Ready pod/nonroot-fixed --timeout=120s
pod/nonroot-fixed condition met
$ kubectl wait --for=jsonpath='{.status.containerStatuses[0].state.waiting.reason}'=CreateContainerConfigError pod/nonroot-check --timeout=60s
pod/nonroot-check condition met
$ kubectl get pod nonroot-check -o jsonpath='{.status.containerStatuses[0].state.waiting.message}{"\n"}'
container has runAsNonRoot and image will run as root (pod: "nonroot-check_default(<any>)", container: nginx)
$ kubectl exec nonroot-fixed -- id
uid=1000 gid=3000 groups=2000,3000
$ kubectl exec nonroot-fixed -- sh -c 'stat -c "%A %u %g %n" /data; touch /data/ok && stat -c "%A %u %g %n" /data/ok; touch /ok'
drwxrwsrwx 0 2000 /data
-rw-r--r-- 1000 2000 /data/ok
touch: /ok: Permission denied
command terminated with exit code 1
$ kubectl delete -f sc/nonroot.yaml --now
pod "nonroot-check" deleted from default namespace
pod "nonroot-fixed" deleted from default namespace
```

- The kubelet can only verify a **numeric** user. If an image says `USER nginx` (a name), it cannot know the UID and also refuses; give a numeric `runAsUser`, or build images with `USER 101`.
- `fsGroup: 2000` made the `emptyDir` group-owned by 2000 with the setgid bit (`s`), so files created there belong to group 2000 and every container of the pod can share them. For big volumes, recursive ownership changes at mount time are slow; `fsGroupChangePolicy: OnRootMismatch` skips them when the top directory is already right.
- UID 1000 cannot write to `/`, which belongs to root: running as non-root already makes most of the image read-only in practice.

### Capabilities: what root really is

Linux splits root's power into about 40 **capabilities**. Container runtimes give containers a default set of 14 (including `CHOWN`, `DAC_OVERRIDE`, `NET_RAW`, `SETUID`), not the full set. Dropping all of them makes even UID 0 fairly harmless:

```yaml
# file: sc/caps.yaml
apiVersion: v1
kind: Pod
metadata:
  name: caps
spec:
  containers:
  - name: default-caps              # root with the runtime's default capabilities
    image: busybox:1.38
    command: ["sleep", "infinity"]
  - name: no-caps                   # root with no capabilities at all
    image: busybox:1.38
    command: ["sleep", "infinity"]
    securityContext:
      capabilities:
        drop: [ALL]
  - name: nonroot-add               # non-root, asking for a capability
    image: busybox:1.38
    command: ["sleep", "infinity"]
    securityContext:
      runAsUser: 1000
      capabilities:
        add: [CHOWN]
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sc/caps.yaml
pod/caps created
$ kubectl wait --for=condition=Ready pod/caps --timeout=120s
pod/caps condition met
$ for c in default-caps no-caps nonroot-add; do echo "$c: $(kubectl exec caps -c $c -- sh -c 'grep CapEff /proc/self/status | cut -f2; touch /tmp/f; chown 2000 /tmp/f 2>&1 && echo chown ok; ping -c1 -W1 127.0.0.1 >/dev/null 2>&1 && echo ping ok || echo ping denied' | tr '\n' ' ')"; done
default-caps: 00000000a80425fb chown ok ping ok
no-caps: 0000000000000000 chown: /tmp/f: Operation not permitted ping denied
nonroot-add: 0000000000000000 chown: /tmp/f: Operation not permitted ping denied
$ kubectl delete pod caps --now
pod "caps" deleted from default namespace
```

The third container shows a classic surprise: a **non-root** process does not get capabilities listed in `add`. Kubernetes puts them in the container's bounding set, but the kernel only gives a non-root process capabilities through **file capabilities** on the executable (`setcap cap_chown+ep /usr/bin/x`) or ambient capabilities, which the runtime does not set. For the most common case, binding a port below 1024, you need nothing at all on current runtimes: containerd 2 sets the sysctl `net.ipv4.ip_unprivileged_port_start=0` in every pod, so any user may bind port 80 inside its own network namespace.

### seccomp: the default is "unconfined"

**seccomp** filters system calls. The container runtime's `RuntimeDefault` profile blocks about 50 rarely needed and historically dangerous ones (`mount`, `unshare`, `keyctl`, `bpf`, `ptrace` of other processes...). But unless the kubelet is configured with `seccompDefault: true`, a pod that does not ask for a profile runs **Unconfined**:

```yaml
# file: sc/seccomp.yaml
apiVersion: v1
kind: Pod
metadata:
  name: seccomp-demo
spec:
  containers:
  - name: unconfined                # no profile requested
    image: busybox:1.38
    command: ["sleep", "infinity"]
  - name: runtime-default
    image: busybox:1.38
    command: ["sleep", "infinity"]
    securityContext:
      seccompProfile:
        type: RuntimeDefault
      allowPrivilegeEscalation: false
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sc/seccomp.yaml
pod/seccomp-demo created
$ kubectl wait --for=condition=Ready pod/seccomp-demo --timeout=120s
pod/seccomp-demo condition met
$ for c in unconfined runtime-default; do echo "== $c"; kubectl exec seccomp-demo -c $c -- grep -E '^(NoNewPrivs|Seccomp):' /proc/self/status; kubectl exec seccomp-demo -c $c -- unshare -r true 2>&1 && echo "unshare allowed"; done
== unconfined
NoNewPrivs:	0
Seccomp:	0
unshare allowed
== runtime-default
NoNewPrivs:	1
Seccomp:	2
unshare: unshare(0x10000000): Operation not permitted
command terminated with exit code 1
$ kubectl delete pod seccomp-demo --now
pod "seccomp-demo" deleted from default namespace
```

`Seccomp: 2` means "filter mode". With the default profile, creating a new user namespace (`unshare -r`), a step in many container-escape exploits, is refused. `NoNewPrivs: 1` comes from `allowPrivilegeEscalation: false`. Set `seccompProfile: RuntimeDefault` at pod level everywhere (the restricted level requires it), or set `seccompDefault: true` in the kubelet configuration of every node so that pods get it even when they forget.

### readOnlyRootFilesystem

With a read-only root file system, an attacker who gets code execution cannot drop tools into the image or modify the application. The application must then write only to volumes: `emptyDir` for `/tmp` and caches, PVCs for data. The hardened `web` pod from section 6 runs like this:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl exec -n shop deploy/web -- sh -c 'id; grep -E "^(CapEff|NoNewPrivs|Seccomp):" /proc/1/status; touch /etc/evil; touch /tmp/fine && echo /tmp is writable'
uid=101(nginx) gid=101(nginx) groups=101(nginx)
CapEff:	0000000000000000
NoNewPrivs:	1
Seccomp:	2
touch: /etc/evil: Read-only file system
/tmp is writable
```

Every layer at once: non-root user, no capabilities, `no_new_privs`, seccomp filter, read-only image.

### privileged: true

A privileged container gets every capability, every device of the node, and no seccomp or AppArmor. It is how CNI plugins, CSI node drivers and some monitoring agents work, and nothing else should use it:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl run priv --image=busybox:1.38 --overrides='{"spec":{"containers":[{"name":"priv","image":"busybox:1.38","command":["sleep","infinity"],"securityContext":{"privileged":true}}]}}'
pod/priv created
$ kubectl wait --for=condition=Ready pod/priv --timeout=120s
pod/priv condition met
$ kubectl exec priv -- sh -c 'grep CapEff /proc/self/status; ls /dev | wc -l | xargs echo devices:; mkdir -p /m && mount -t tmpfs none /m && echo mount allowed'
CapEff:	000001ffffffffff
devices: <any>
mount allowed
$ kubectl delete pod priv --now
pod "priv" deleted from default namespace
```

### User namespaces (`hostUsers: false`)

Even with every setting above, UID 0 in a container is UID 0 on the node: if a kernel bug lets the process escape, it is root there. **User namespaces** map the container's UIDs to an unprivileged range on the node: root inside is, for example, UID 1,000,000+ outside. Escapes then land as nobody special, and capabilities like `CAP_SYS_ADMIN` inside the pod mean nothing on the node.

Support is **GA since Kubernetes 1.36** (`UserNamespacesSupport`, on by default). It needs Linux 6.3 or newer (for idmapped mounts on tmpfs and the volume types used), a runtime with support (containerd 2.0+, CRI-O 1.25+) and `runc` 1.2+ or `crun` 1.9+. You enable it per pod:

```yaml
# file: sc/userns.yaml
apiVersion: v1
kind: Pod
metadata:
  name: userns
spec:
  hostUsers: false                  # run in a new user namespace
  containers:
  - name: app
    image: busybox:1.38
    command: ["sh", "-c", "id; cat /proc/self/uid_map; sleep infinity"]
```

On a real node, `id` prints `uid=0(root)` while `/proc/self/uid_map` shows something like `0 1879048192 65536` (container UID 0 is node UID 1879048192). **On kind it does not work**, and it is instructive to see why:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sc/userns.yaml
pod/userns created
$ until kubectl get events --field-selector involvedObject.name=userns,reason=FailedCreatePodSandBox -o name | grep -q .; do sleep 2; done
$ kubectl get events --field-selector involvedObject.name=userns,reason=FailedCreatePodSandBox -o jsonpath='{.items[0].message}{"\n"}' | grep -o 'error mounting "sysfs".*'
error mounting "sysfs" to rootfs at "/sys": mount src=sysfs, dst=/sys, dstFd=<any>, flags=MS_RDONLY|MS_NOSUID|MS_NODEV|MS_NOEXEC: operation not permitted
$ kubectl delete pod userns --now
pod "userns" deleted from default namespace
```

A kind "node" is itself a container, and the kernel does not allow a new user namespace nested there to mount a fresh `sysfs`. The feature is fine; the lab is not. Test user namespaces on a VM or a real node.

### AppArmor and SELinux

These are **mandatory access control** systems of the node's Linux distribution; which one you have depends on the OS (Ubuntu and Debian use AppArmor, RHEL/Fedora/openSUSE use SELinux).

- **AppArmor**: since Kubernetes 1.30 a real field, `securityContext.appArmorProfile: {type: RuntimeDefault | Localhost | Unconfined, localhostProfile: ...}`, replacing the old `container.apparmor.security.beta.kubernetes.io/*` annotations. On AppArmor nodes the runtime applies its default profile anyway. Not demonstrated here: the machine used for this guide runs SELinux, not AppArmor.
- **SELinux**: `seLinuxOptions` (user, role, type, level) sets the process and volume labels; container runtimes on SELinux hosts give each container a unique MCS level so containers cannot read each other's files. `seLinuxChangePolicy: MountOption` (the `SELinuxMount` feature, GA as of 1.37) mounts volumes with the right label instead of relabelling every file, which makes pods with large volumes start much faster.

Custom AppArmor and seccomp profiles must exist on every node; the [Security Profiles Operator](https://github.com/kubernetes-sigs/security-profiles-operator) distributes them as CRDs and can record profiles from running workloads.

### A hardened pod template to copy

```yaml
# file: sc/hardened-template.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels: {app: orders-api}
  template:
    metadata:
      labels: {app: orders-api}
    spec:
      serviceAccountName: default
      automountServiceAccountToken: false      # unless the app calls the Kubernetes API
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile: {type: RuntimeDefault}
      containers:
      - name: api
        image: busybox:1.38                    # pin by digest in production (section 11)
        command: ["sh", "-c", "echo orders-api ok > /tmp/index.html && httpd -f -p 8080 -h /tmp"]
        ports:
        - containerPort: 8080
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: {drop: [ALL]}
        resources:
          requests: {cpu: 50m, memory: 32Mi}
          limits: {memory: 64Mi}
        volumeMounts:
        - {name: tmp, mountPath: /tmp}
      volumes:
      - name: tmp
        emptyDir: {sizeLimit: 16Mi}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f sc/hardened-template.yaml
deployment.apps/orders-api created
$ kubectl rollout status deployment/orders-api -n shop --timeout=120s | tail -1
deployment "orders-api" successfully rolled out
$ kubectl exec -n shop deploy/orders-api -- wget -qO- http://127.0.0.1:8080/
orders-api ok
```

It passes the `restricted` level enforced in `shop` without a single warning.

## 8. NetworkPolicies for isolation

By default every pod can talk to every other pod in the cluster, in every namespace. A compromised front-end pod can then reach the database, the monitoring stack and the API server. **NetworkPolicies** are the firewall rules of Kubernetes; [guide 03](03-networking.md) covers them in depth (selectors, namespaces, ports, egress, CIDRs, how CNIs implement them). From a security point of view one recipe matters most: **default deny per namespace, then allow what is needed**.

NetworkPolicies are enforced by the CNI plugin. kind's default CNI, `kindnet`, enforces them (it embeds the `kube-network-policies` controller), so the demo below runs as-is. On a cluster whose CNI ignores them (for example plain flannel), the objects are accepted and silently do nothing.

```yaml
# file: netpol/default-deny.yaml
# 1. Deny all ingress and egress for every pod in the namespace.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {}                 # all pods in the namespace
  policyTypes: [Ingress, Egress]  # no rules listed: nothing allowed
---
# 2. Allow DNS lookups to CoreDNS (otherwise nothing resolves).
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: shop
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
# 3. Allow the front end (app=web) to call the orders API on 8080.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-to-orders-api
  namespace: shop
spec:
  podSelector:
    matchLabels: {app: orders-api}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: web}
    ports:
    - {port: 8080, protocol: TCP}
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-egress-to-orders-api
  namespace: shop
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector:
        matchLabels: {app: orders-api}
    ports:
    - {port: 8080, protocol: TCP}
```

The `orders-api` Deployment from section 7 and the `web` Deployment from section 6 run in `shop`. A Service makes the API reachable by name, and a test pod without the `app=web` label plays the attacker:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl expose deployment orders-api -n shop --port=8080
service/orders-api exposed
$ kubectl run intruder -n shop --image=busybox:1.38 --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":1000,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"intruder","image":"busybox:1.38","command":["sleep","infinity"],"securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
pod/intruder created
$ kubectl wait --for=condition=Ready pod/intruder -n shop --timeout=120s
pod/intruder condition met
$ kubectl exec -n shop intruder -- wget -qO- -T 3 http://orders-api:8080/
orders-api ok
$ kubectl exec -n shop deploy/web -- wget -qO- -T 3 http://orders-api:8080/
orders-api ok
```

Before any policy, both can reach the API. Apply the four policies:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f netpol/default-deny.yaml
networkpolicy.networking.k8s.io/default-deny-all created
networkpolicy.networking.k8s.io/allow-dns created
networkpolicy.networking.k8s.io/web-to-orders-api created
networkpolicy.networking.k8s.io/web-egress-to-orders-api created
$ until ! kubectl exec -n shop intruder -- wget -qO- -T 2 http://orders-api:8080/ >/dev/null 2>&1; do sleep 2; done
$ kubectl exec -n shop intruder -- wget -qO- -T 3 http://orders-api:8080/
wget: download timed out
command terminated with exit code 1
$ kubectl exec -n shop deploy/web -- wget -qO- -T 3 http://orders-api:8080/
orders-api ok
$ kubectl exec -n shop deploy/web -- wget -qO- -T 3 http://example.com/
wget: download timed out
command terminated with exit code 1
$ kubectl delete pod intruder -n shop --now
pod "intruder" deleted from shop namespace
```

The intruder can still resolve the name (DNS is allowed) but its connection times out; `web` reaches the API on port 8080 and nothing else, not even the internet. Policies are additive: each pod's allowed traffic is the union of all policies that select it. Notice that the `intruder` pod also had to satisfy the `restricted` Pod Security level of `shop`; that is why its `--overrides` carries a full security context.

What NetworkPolicies do **not** cover: traffic from the node itself (kubelet probes are always allowed), host-network pods, layer 7 (HTTP paths, methods), identity-based rules, or encryption. For those, see CNI-specific policies (Cilium, Calico) and service meshes with mTLS in [guide 03](03-networking.md). A policy engine (section 10) can **generate** a default-deny policy in every new namespace, so nobody forgets.

## 9. Admission control: ValidatingAdmissionPolicy and MutatingAdmissionPolicy

**Admission controllers** see every create, update, delete and connect request after authorization and before the object is stored. Mutating ones may change the object, validating ones may only accept or reject it. Three kinds exist:

| Kind | Examples | Configured by |
|---|---|---|
| **Compiled-in plugins** | `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `DefaultTolerationSeconds`, `PodSecurity`, `ResourceQuota`, `NodeRestriction`, `Priority`, `RuntimeClass`... (most enabled by default) | API server flags |
| **CEL admission policies** | `ValidatingAdmissionPolicy` (GA since 1.30), `MutatingAdmissionPolicy` (GA in 1.37) | Kubernetes objects; run **inside** the API server |
| **Admission webhooks** | Kyverno, Gatekeeper, cert-manager, service mesh injectors, your own ([guide 09](09-extending-kubernetes.md)) | `ValidatingWebhookConfiguration`, `MutatingWebhookConfiguration`; run as **external** HTTPS services |

The CEL policies are the newest and simplest option: no extra deployment, no TLS certificates, no network hop, no risk that a crashed webhook blocks the cluster. They are written in **CEL** (Common Expression Language), the same language as CRD validation rules.

### ValidatingAdmissionPolicy

A **ValidatingAdmissionPolicy** (VAP) holds the logic; a **ValidatingAdmissionPolicyBinding** says where it applies and what happens on failure. A binding can also point to a **parameter** object, so one policy can have different limits per namespace.

Rules for Deployments in the orders namespaces: a `team` label is required, replicas are limited by a per-namespace ConfigMap, and images need an explicit tag that is not `latest`:

```yaml
# file: vap/deployment-rules.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deployment-rules
spec:
  failurePolicy: Fail                # if the policy itself errors: reject
  paramKind:                         # parameters come from a ConfigMap
    apiVersion: v1
    kind: ConfigMap
  matchConstraints:
    resourceRules:
    - apiGroups: [apps]
      apiVersions: [v1]
      operations: [CREATE, UPDATE]
      resources: [deployments]
  variables:
  - name: containers
    expression: "object.spec.template.spec.containers"
  validations:
  - expression: "has(object.metadata.labels) && 'team' in object.metadata.labels"
    message: "every Deployment needs a 'team' label"
  - expression: "object.spec.replicas <= int(params.data.maxReplicas)"
    messageExpression: "'replicas must be <= ' + params.data.maxReplicas + ', got ' + string(object.spec.replicas)"
    reason: Invalid                  # HTTP 422 instead of the default 403
  - expression: "variables.containers.all(c, c.image.contains(':') && !c.image.endsWith(':latest'))"
    message: "images must have an explicit tag other than latest"
  auditAnnotations:                  # added to the audit event (section 16)
  - key: replicas
    valueExpression: "'requested ' + string(object.spec.replicas)"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deployment-rules
spec:
  policyName: deployment-rules
  validationActions: [Deny, Audit]   # reject, and record in the audit log
  paramRef:
    name: deployment-limits          # a ConfigMap with this name...
    parameterNotFoundAction: Deny    # ...must exist in the object's namespace
  matchResources:
    namespaceSelector:
      matchLabels:
        policy.example.com/deployment-rules: enforce
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f vap/deployment-rules.yaml
validatingadmissionpolicy.admissionregistration.k8s.io/deployment-rules created
validatingadmissionpolicybinding.admissionregistration.k8s.io/deployment-rules created
$ kubectl create namespace orders-prod
namespace/orders-prod created
$ kubectl label namespace orders-prod policy.example.com/deployment-rules=enforce
namespace/orders-prod labeled
$ until kubectl create deployment probe -n orders-prod --image=nginx:1.31-alpine --dry-run=server 2>&1 | grep -q ValidatingAdmissionPolicy; do sleep 1; done
$ kubectl create deployment api -n orders-prod --image=nginx:1.31-alpine
error: failed to create deployment: deployments.apps "api" is forbidden: ValidatingAdmissionPolicy 'deployment-rules' with binding 'deployment-rules' denied request: failed to configure binding: no params found for policy binding with `Deny` parameterNotFoundAction
$ kubectl create configmap deployment-limits -n orders-prod --from-literal=maxReplicas=3
configmap/deployment-limits created
$ kubectl create deployment api -n orders-prod --image=nginx:1.31-alpine
error: failed to create deployment: deployments.apps "api" is forbidden: ValidatingAdmissionPolicy 'deployment-rules' with binding 'deployment-rules' denied request: every Deployment needs a 'team' label
```

Policies apply to what is **sent**, so an imperative `kubectl create deployment` (which cannot set labels) is now useless here; that is fine, production namespaces should be fed from manifests. Three manifests, two of them broken:

```yaml
# file: vap/api-bad-replicas.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: orders-prod
  labels: {team: orders}
spec:
  replicas: 5
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      containers:
      - {name: api, image: "nginx:1.31-alpine"}
```

```yaml
# file: vap/api-bad-image.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: orders-prod
  labels: {team: orders}
spec:
  replicas: 2
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      containers:
      - {name: api, image: "nginx:latest"}
      - {name: sidecar, image: "busybox"}
```

```yaml
# file: vap/api-good.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: orders-prod
  labels: {team: orders}
spec:
  replicas: 2
  selector: {matchLabels: {app: api}}
  template:
    metadata: {labels: {app: api}}
    spec:
      containers:
      - {name: api, image: "nginx:1.31-alpine"}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f vap/api-bad-replicas.yaml
The deployments "api" is invalid: : ValidatingAdmissionPolicy 'deployment-rules' with binding 'deployment-rules' denied request: replicas must be <= 3, got 5
$ kubectl apply -f vap/api-bad-image.yaml
The deployments "api" is invalid: : ValidatingAdmissionPolicy 'deployment-rules' with binding 'deployment-rules' denied request: images must have an explicit tag other than latest
$ kubectl apply -f vap/api-good.yaml
deployment.apps/api created
$ kubectl patch configmap deployment-limits -n orders-prod -p '{"data":{"maxReplicas":"1"}}'
configmap/deployment-limits patched
$ kubectl scale deployment api -n orders-prod --replicas=3
deployment.apps/api scaled
```

The last command is not a mistake in this guide: `kubectl scale` goes through the `deployments/scale` **subresource**, and our policy matches only `deployments`. Subresources are separate in admission just as in RBAC (section 4). To cover scaling too, add `deployments/scale` to `resources` and write expressions that work for a `Scale` object as well. The error formats differ, too: the earlier "needs a 'team' label" rejection was a **403 Forbidden** ("is forbidden"), while the replica and image rejections came back as **422 Unprocessable Entity** ("is invalid"). That is the `reason: Invalid` field; without it, a policy denial is a 403. Clients and CI tools that treat 403 as "permission problem" will then report the right kind of error.

**Validation actions.** `validationActions` takes any combination of `Deny`, `Warn` (accept, send a warning to the client, like PSA's `warn`) and `Audit` (accept or deny, and record the failure in the audit event). Roll out a new policy with `[Warn, Audit]`, look at what it would break, and switch to `[Deny]` later. Other useful fields: `matchConditions` (CEL pre-filters, for example "skip objects created by `system:` users"), `namespaceObject` and `authorizer` in expressions (check the namespace's labels or whether the user may do something else), and `oldObject` on updates (forbid changing a field).

### MutatingAdmissionPolicy

**MutatingAdmissionPolicy** (MAP) is the mutating counterpart: CEL computes a change, written either as an **apply configuration** (a partial object, merged like server-side apply) or as a **JSON Patch**. It is GA in Kubernetes 1.37 (API `admissionregistration.k8s.io/v1`), after alpha in 1.32 and beta releases. A useful default: give every pod the `RuntimeDefault` seccomp profile unless it chose one.

```yaml
# file: vap/default-seccomp.yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingAdmissionPolicy
metadata:
  name: default-seccomp
spec:
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: [v1]
      operations: [CREATE]
      resources: [pods]
  matchConditions:                   # only pods that did not choose a profile
  - name: no-pod-seccomp-profile
    expression: "!has(object.spec.securityContext) || !has(object.spec.securityContext.seccompProfile)"
  failurePolicy: Fail
  reinvocationPolicy: IfNeeded       # run again if a later mutation changes the pod
  mutations:
  - patchType: ApplyConfiguration
    applyConfiguration:
      expression: >
        Object{
          spec: Object.spec{
            securityContext: Object.spec.securityContext{
              seccompProfile: Object.spec.securityContext.seccompProfile{
                type: "RuntimeDefault"
              }
            }
          }
        }
---
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingAdmissionPolicyBinding
metadata:
  name: default-seccomp
spec:
  policyName: default-seccomp
  matchResources:
    namespaceSelector:
      matchExpressions:
      - {key: kubernetes.io/metadata.name, operator: NotIn, values: [kube-system]}
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f vap/default-seccomp.yaml
mutatingadmissionpolicy.admissionregistration.k8s.io/default-seccomp created
mutatingadmissionpolicybinding.admissionregistration.k8s.io/default-seccomp created
$ until kubectl run probe --image=busybox:1.38 --dry-run=server -o jsonpath='{.spec.securityContext.seccompProfile.type}' | grep -q RuntimeDefault; do sleep 1; done
$ kubectl run mutated --image=busybox:1.38 -- sleep infinity
pod/mutated created
$ kubectl get pod mutated -o jsonpath='{.spec.securityContext}{"\n"}'
{"seccompProfile":{"type":"RuntimeDefault"}}
$ kubectl wait --for=condition=Ready pod/mutated --timeout=120s
pod/mutated condition met
$ kubectl exec mutated -- grep Seccomp: /proc/self/status
Seccomp:	2
$ kubectl delete pod mutated --now
pod "mutated" deleted from default namespace
```

The pod asked for nothing and runs with the seccomp filter. (The `until` loops after creating each policy wait until the API server has loaded it: policies are picked up through a watch, a second or so after creation. `--dry-run=server` runs admission without storing anything, which makes it a handy probe.) Mutation happens **before** validation, so a MAP can also make pods pass PSA or a VAP. Mutations are invisible in your manifests, though: keep them for safe defaults, and prefer validation (with a clear message) for anything a developer should consciously fix.

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl delete -f vap/default-seccomp.yaml -f vap/deployment-rules.yaml
mutatingadmissionpolicy.admissionregistration.k8s.io "default-seccomp" deleted
mutatingadmissionpolicybinding.admissionregistration.k8s.io "default-seccomp" deleted
validatingadmissionpolicy.admissionregistration.k8s.io "deployment-rules" deleted
validatingadmissionpolicybinding.admissionregistration.k8s.io "deployment-rules" deleted
```

## 10. Policy engines: Kyverno and Gatekeeper

The built-in CEL policies cover "accept, reject, or patch this one object". Policy engines add what they lack: **reports** on existing resources (not only new ones), **generating** objects (a NetworkPolicy in every new namespace), **image signature verification**, exceptions as objects, automatic rules for every workload kind, a policy library, and a CLI to test policies in CI. The two big ones are **Kyverno** and **OPA Gatekeeper**; both run as admission webhooks plus background controllers.

### Installing Kyverno 1.20

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ helm install kyverno kyverno --repo https://kyverno.github.io/kyverno/ --version 3.10.0 --namespace kyverno --create-namespace --wait --timeout 10m >/dev/null && echo installed
installed
$ kubectl get deployments -n kyverno
NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
kyverno-admission-controller    1/1     1            1           <any>
kyverno-background-controller   1/1     1            1           <any>
kyverno-cleanup-controller      1/1     1            1           <any>
kyverno-reports-controller      1/1     1            1           <any>
$ kubectl api-resources --api-group=policies.kyverno.io -o name | sort
deletingpolicies.policies.kyverno.io
generatingpolicies.policies.kyverno.io
imagevalidatingpolicies.policies.kyverno.io
mutatingpolicies.policies.kyverno.io
namespaceddeletingpolicies.policies.kyverno.io
namespacedgeneratingpolicies.policies.kyverno.io
namespacedimagevalidatingpolicies.policies.kyverno.io
namespacedmutatingpolicies.policies.kyverno.io
namespacedvalidatingpolicies.policies.kyverno.io
policyexceptions.policies.kyverno.io
validatingpolicies.policies.kyverno.io
```

The four controllers: **admission** (the webhooks), **background** (generation and mutation of existing objects), **cleanup** (deleting policies), **reports** (PolicyReports). For production run at least 3 admission replicas; one is enough for a lab.

An important change in recent Kyverno versions: policies are now written in **CEL** with the `policies.kyverno.io/v1` types (`ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`, `DeletingPolicy`), deliberately shaped like Kubernetes' own ValidatingAdmissionPolicy. The older `kyverno.io/v1` `ClusterPolicy` with its YAML pattern language still works, and you will find thousands of examples of it, but the 1.20 Helm chart prints a deprecation warning for it and points to a migration guide. New policies should use the CEL types.

### Four policies for tenant namespaces

All four apply only to namespaces labelled `orders.example.com/tenant: "true"`:

```yaml
# file: kyverno/tenant-policies.yaml
# 1. Validate: only images from approved registries. Enforced (Deny).
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: allowed-registries
spec:
  validationActions: [Deny]
  autogen:                        # also check the pod templates of these controllers
    podControllers:
      controllers: [deployments, statefulsets, daemonsets, jobs, cronjobs]
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: [v1]
      operations: [CREATE, UPDATE]
      resources: [pods]
    namespaceSelector:
      matchLabels: {orders.example.com/tenant: "true"}
  variables:
  - name: images
    expression: "object.spec.containers.map(c, c.image) + object.spec.?initContainers.orValue([]).map(c, c.image)"
  validations:
  - expression: "variables.images.all(i, i.startsWith('registry.k8s.io/') || i.startsWith('nginxinc/') || !i.contains('/'))"
    messageExpression: "'images must come from Docker Hub official images, nginxinc/ or registry.k8s.io, got: ' + variables.images.join(', ')"
---
# 2. Validate: memory requests. Audit only: report, never block.
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: require-memory-requests
spec:
  validationActions: [Audit]
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: [v1]
      operations: [CREATE, UPDATE]
      resources: [pods]
    namespaceSelector:
      matchLabels: {orders.example.com/tenant: "true"}
  validations:
  - expression: "object.spec.containers.all(c, has(c.resources.requests) && 'memory' in c.resources.requests)"
    message: "every container should request memory"
---
# 3. Mutate: a Deployment without a team label gets the namespace name as team.
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: default-team-label
spec:
  matchConstraints:
    resourceRules:
    - apiGroups: [apps]
      apiVersions: [v1]
      operations: [CREATE]
      resources: [deployments]
    namespaceSelector:
      matchLabels: {orders.example.com/tenant: "true"}
  matchConditions:
  - name: no-team-label
    expression: "!has(object.metadata.labels) || !('team' in object.metadata.labels)"
  mutations:
  - patchType: ApplyConfiguration
    applyConfiguration:
      expression: >
        Object{
          metadata: Object.metadata{
            labels: {"team": namespaceObject.metadata.name}
          }
        }
---
# 4. Generate: every new tenant namespace gets a default-deny ingress NetworkPolicy.
apiVersion: policies.kyverno.io/v1
kind: GeneratingPolicy
metadata:
  name: tenant-default-deny
spec:
  evaluation:
    synchronize:
      enabled: true               # recreate it if someone deletes it
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: [v1]
      operations: [CREATE]
      resources: [namespaces]
  matchConditions:
  - name: is-tenant
    expression: "object.metadata.?labels[?'orders.example.com/tenant'].orValue('') == 'true'"
  variables:
  - name: nsName
    expression: "object.metadata.name"
  - name: downstream
    expression: >-
      [
        {
          "kind": dyn("NetworkPolicy"),
          "apiVersion": dyn("networking.k8s.io/v1"),
          "metadata": dyn({"name": "default-deny-ingress", "namespace": string(variables.nsName)}),
          "spec": dyn({"podSelector": dyn({}), "policyTypes": dyn(["Ingress"])})
        }
      ]
  generate:
  - expression: generator.Apply(variables.nsName, variables.downstream)
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f kyverno/tenant-policies.yaml
validatingpolicy.policies.kyverno.io/allowed-registries created
validatingpolicy.policies.kyverno.io/require-memory-requests created
mutatingpolicy.policies.kyverno.io/default-team-label created
generatingpolicy.policies.kyverno.io/tenant-default-deny created
$ kubectl wait --for=jsonpath='{.status.conditionStatus.ready}'=true vpol/allowed-registries vpol/require-memory-requests mpol/default-team-label gpol/tenant-default-deny --timeout=180s
validatingpolicy.policies.kyverno.io/allowed-registries condition met
validatingpolicy.policies.kyverno.io/require-memory-requests condition met
mutatingpolicy.policies.kyverno.io/default-team-label condition met
generatingpolicy.policies.kyverno.io/tenant-default-deny condition met
```

A new tenant namespace, created with the label (the generating policy reacts to the namespace's **creation**):

```yaml
# file: kyverno/team-ship.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-ship
  labels:
    orders.example.com/tenant: "true"
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl apply -f kyverno/team-ship.yaml
namespace/team-ship created
$ kubectl wait --for=create networkpolicy/default-deny-ingress -n team-ship --timeout=120s
networkpolicy.networking.k8s.io/default-deny-ingress condition met
$ kubectl create deployment api -n team-ship --image=nginx:1.31-alpine
deployment.apps/api created
$ kubectl get deployment api -n team-ship -o jsonpath='{.metadata.labels}{"\n"}'
{"app":"api","team":"team-ship"}
$ kubectl create deployment miner -n team-ship --image=evil.example.com/miner:1.0
error: failed to create deployment: admission webhook "vpol.validate.kyverno.svc-fail" denied the request: Policy allowed-registries failed: images must come from Docker Hub official images, nginxinc/ or registry.k8s.io, got: evil.example.com/miner:1.0
$ kubectl run tool -n team-ship --image=ghcr.io/example/tool:1.0
Error from server: admission webhook "vpol.validate.kyverno.svc-fail" denied the request: Policy allowed-registries failed: images must come from Docker Hub official images, nginxinc/ or registry.k8s.io, got: ghcr.io/example/tool:1.0
```

- The NetworkPolicy appeared on its own: generation runs **asynchronously** in the background controller, hence `kubectl wait --for=create`.
- The Deployment got `team: team-ship` from the mutating policy.
- The bad image was rejected **at the Deployment**, thanks to `autogen`. A plain ValidatingAdmissionPolicy on pods would have accepted the Deployment and rejected its pods later, the same trap as with Pod Security in section 6.

### Policy reports

The `Audit` policy blocked nothing. Its results go into **PolicyReports**, one per resource, produced by the reports controller (from admission events and from periodic background scans of existing resources, so they also cover objects created **before** the policy). They take a little while to appear:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ until kubectl get policyreport -n team-ship -o jsonpath='{.items[*].scope.kind}' | grep -q Pod; do sleep 5; done
$ kubectl get policyreport -n team-ship -o jsonpath='{range .items[*]}{.scope.kind}/{.scope.name}: {range .results[*]}{.policy}={.result} {end}{"\n"}{end}' | grep '^Pod/' | sed 's/api-[a-z0-9]*-[a-z0-9]*/api-.../'
Pod/api-...: allowed-registries=pass require-memory-requests=fail
$ kubectl get policyreport -n team-ship -o json | python3 -c 'import json,sys; print(sorted({r["message"] for i in json.load(sys.stdin)["items"] for r in i.get("results", []) if r["result"] == "fail"}))'
['every container should request memory']
```

In practice you read reports with `kubectl get policyreport -A` (columns PASS, FAIL, WARN, ERROR, SKIP per resource), with the Policy Reporter UI, or by scraping Kyverno's Prometheus metrics. Reports make `Audit` mode useful: roll a policy out in Audit, fix the reported resources, then switch to `Deny`.

### Testing policies before they reach the cluster

The `kyverno` CLI (a separate binary, also available as a container image) runs the same policies against manifests in CI: `kyverno apply policy.yaml --resource deployment.yaml`, or `kyverno test` with expected results. Policies are code; give them tests like any other code. It was not run here because the CLI is not installed on this machine.

### OPA Gatekeeper (overview, not run)

**Gatekeeper** integrates the **Open Policy Agent** (OPA) as an admission webhook. Policies are written in **Rego**, a general-purpose policy language, wrapped in a `ConstraintTemplate` (which creates a new CRD) and instantiated by **constraints** of that kind:

```yaml
# Not run: requires Gatekeeper (current release 3.23).
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names: {kind: K8sRequiredLabels}
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels: {type: array, items: {type: string}}
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8srequiredlabels
      violation[{"msg": msg}] {
        required := {l | l := input.parameters.labels[_]}
        provided := {l | input.review.object.metadata.labels[l]}
        missing := required - provided
        count(missing) > 0
        msg := sprintf("missing required labels: %v", [missing])
      }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: deployments-need-team
spec:
  enforcementAction: deny          # or dryrun / warn
  match:
    kinds: [{apiGroups: [apps], kinds: [Deployment]}]
  parameters:
    labels: [team]
```

Gatekeeper also has an **audit** controller that reports violations of existing resources in each constraint's status, mutation CRDs (`Assign`, `AssignMetadata`, `ModifySet`), external data providers, and can generate ValidatingAdmissionPolicies from templates that use CEL instead of Rego.

### Which one?

| | ValidatingAdmissionPolicy / MAP | Kyverno | Gatekeeper |
|---|---|---|---|
| Runs | inside the API server | webhook + controllers | webhook + audit controller |
| Language | CEL | CEL (new types), YAML patterns (legacy) | Rego (CEL optional) |
| Validate / mutate | yes / yes | yes / yes | yes / yes |
| Generate objects, clean up | no | yes | no |
| Reports on existing objects | no (Audit annotations only) | PolicyReports | constraint status |
| Image signature checks | no | yes (`ImageValidatingPolicy`) | via external data (e.g. Ratify) |
| Extra failure mode | none | webhook down → depends on `failurePolicy` | same |

A reasonable default in 2026: write simple rules as **ValidatingAdmissionPolicies** (no moving parts), and add Kyverno (or Gatekeeper, if your organisation already uses OPA/Rego elsewhere) when you need generation, reports, image verification or a policy library. Whatever you choose, exclude `kube-system` and the policy engine's own namespace from blocking rules, and think about `failurePolicy`: `Fail` is secure but makes the webhook a single point of failure for every write to the cluster.

## 11. Image security: digests, pull policies and registries

Every container starts from an image somebody else built. Three questions: **is it the image I think it is** (identity), **who built it** (provenance, section 12), and **what is inside** (vulnerabilities, section 12).

### Tags move, digests do not

A tag like `busybox:1.38` is a mutable pointer: the publisher can push a new image under the same tag (security rebuilds do exactly that), and so can an attacker who gets push access to the registry. A **digest** (`@sha256:...`) is the hash of the image manifest: the same digest is always the same bytes. The kubelet records the digest it actually ran in `imageID`:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ kubectl run by-tag --image=busybox:1.38 -- sleep infinity
pod/by-tag created
$ kubectl wait --for=condition=Ready pod/by-tag --timeout=120s
pod/by-tag condition met
$ kubectl get pod by-tag -o jsonpath='{.spec.containers[0].image} -> {.status.containerStatuses[0].imageID}{"\n"}'
busybox:1.38 -> <any>@sha256:<any>
$ docker buildx imagetools inspect busybox:1.38 --format '{{.Manifest.Digest}}' > busybox.digest; grep -c '^sha256:' busybox.digest
1
$ kubectl run by-digest --image=busybox@$(cat busybox.digest) -- sleep infinity
pod/by-digest created
$ kubectl wait --for=condition=Ready pod/by-digest --timeout=120s
pod/by-digest condition met
$ kubectl get pod by-digest -o jsonpath='{.spec.containers[0].image}{"\n"}' | sed 's/sha256:.*/sha256:.../'
busybox@sha256:...
$ kubectl delete pod by-tag by-digest --now
pod "by-tag" deleted from default namespace
pod "by-digest" deleted from default namespace
```

On kind the `imageID` describes the copy we loaded with `kind load` (section 1), so we asked the registry for the digest that the tag points to right now (`docker buildx imagetools inspect`; `crane digest` and `skopeo inspect` do the same). That digest belongs to the multi-platform **index**, so the same reference works on amd64 and arm64 nodes. In production manifests, write both for readability and safety: `busybox:1.38@sha256:<digest>` (when both are given, the digest wins and the tag is only a comment). Tools like Renovate or Dependabot keep the digests up to date, and Kyverno or a VAP can require them (`c.image.contains('@sha256:')`).

### Pull policies and private images

- `imagePullPolicy: IfNotPresent` (the default for tagged images) uses a cached image if the node has one; `Always` (the default for `:latest` or no tag) asks the registry every time (cheap: only the manifest is fetched when nothing changed); `Never` uses only local images.
- Private registries need credentials: a `kubernetes.io/dockerconfigjson` Secret referenced in `imagePullSecrets` (pod or ServiceAccount), or a **kubelet credential provider** that gets short-lived tokens from the cloud (ECR, ACR, Artifact Registry). Credential providers can now also use the pod's ServiceAccount token, so pulls can be authorized per workload instead of per node (`KubeletServiceAccountTokenForCredentialProviders`, alpha in 1.33, beta in 1.37).
- A long-standing hole: once a private image was pulled onto a node by one pod, another pod on that node **without** credentials could use it with `IfNotPresent`. The kubelet now re-checks credentials for cached images (`KubeletEnsureSecretPulledImages`, beta and on by default in 1.37). Before that, the `AlwaysPullImages` admission plugin was the only fix.
- Run your own registry or a pull-through cache, and allow only it (section 10's `allowed-registries` policy). That protects against registry outages, rate limits and typo-squatted public images.

## 12. Signing and scanning images

### Signing with cosign

**Sigstore** is the de-facto standard for signing container images; **cosign** is its CLI. A signature is stored next to the image in the same registry (as an OCI artifact that refers to the image's digest), so no extra infrastructure is needed. Two modes:

- **Key-based**: you generate a key pair, sign with the private key, verify with the public key. Shown here.
- **Keyless**: in CI, cosign gets a short-lived certificate from Sigstore's CA (Fulcio) for the workflow's OIDC identity (for example a GitHub Actions workflow), and records the signature in a public transparency log (Rekor). Verification then checks "signed by this repository's release workflow" instead of a key. This is what most open-source projects use; it needs internet access to the public Sigstore services.

We run a local registry and cosign 3.1.6 as containers. The registry listens on a random port of `127.0.0.1`, saved in `registry.port`. On a host with SELinux, the `:z` suffix on the volume lets the container use the directory.

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ mkdir -p signing
$ docker run -d --name g06-registry -p 127.0.0.1::5000 registry:3.1.3 >/dev/null && docker port g06-registry 5000 | cut -d: -f2 > signing/registry.port && echo registry started
registry started
$ docker tag busybox:1.38 127.0.0.1:$(cat signing/registry.port)/orders/worker:1.0
$ docker push -q 127.0.0.1:$(cat signing/registry.port)/orders/worker:1.0 >/dev/null 2>&1 && echo pushed
pushed
$ docker buildx imagetools inspect 127.0.0.1:$(cat signing/registry.port)/orders/worker:1.0 --format '{{.Manifest.Digest}}' > signing/worker.digest; grep -c '^sha256:[0-9a-f]\{64\}$' signing/worker.digest
1
```

A small wrapper keeps the long `docker run` line out of every command:

```sh
# file: signing/cosign.sh
# Runs cosign 3.1.6 in a container, with the current directory mounted at /w.
exec docker run --rm --network host --user "$(id -u):$(id -g)" \
  -v "$PWD:/w:z" -w /w -e COSIGN_PASSWORD="${COSIGN_PASSWORD:-}" \
  ghcr.io/sigstore/cosign/cosign:v3.1.6 "$@"
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd signing
$ COSIGN_PASSWORD=demo sh cosign.sh generate-key-pair 2>&1 | grep written
Private key written to cosign.key
Public key written to cosign.pub
$ COSIGN_PASSWORD=demo sh cosign.sh sign --key cosign.key --use-signing-config=false --tlog-upload=false --allow-http-registry --yes 127.0.0.1:$(cat registry.port)/orders/worker@$(cat worker.digest) 2>&1 | grep -v deprecated
Signing artifact...
Pushing signature to: 127.0.0.1:<any>/orders/worker
$ sh cosign.sh verify --key cosign.pub --insecure-ignore-tlog --allow-http-registry 127.0.0.1:$(cat registry.port)/orders/worker:1.0 2>&1 | grep -E '^  -|Error'
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The signatures were verified against the specified public key
```

Notes on the flags: we sign the **digest**, never a tag (cosign warns otherwise); `--tlog-upload=false` (with `--use-signing-config=false`) skips the public transparency log, which a private key-based setup does not need, and `--insecure-ignore-tlog` tells `verify` not to expect a log entry. cosign 3 marks both flags as deprecated in favour of a "signing config" file; they still work in 3.1.6. `--allow-http-registry` is only for this plain-HTTP lab registry.

Now an attacker with push access replaces the image behind the tag:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ cd signing
$ docker tag nginx:1.31-alpine 127.0.0.1:$(cat registry.port)/orders/worker:1.0
$ docker push -q 127.0.0.1:$(cat registry.port)/orders/worker:1.0 >/dev/null 2>&1 && echo tag overwritten
tag overwritten
$ sh cosign.sh verify --key cosign.pub --insecure-ignore-tlog --allow-http-registry 127.0.0.1:$(cat registry.port)/orders/worker:1.0 2>&1 | grep -E '^Error'
Error: no signatures found
$ sh cosign.sh verify --key cosign.pub --insecure-ignore-tlog --allow-http-registry 127.0.0.1:$(cat registry.port)/orders/worker@$(cat worker.digest) 2>&1 | grep -c 'verified against the specified public key'
1
$ docker rm -f g06-registry >/dev/null && echo registry removed
registry removed
```

The tag now points to an unsigned image and verification fails; the original digest still verifies. Pinning digests and checking signatures protect against different attacks, and you want both.

### Enforcing signatures at admission (not run)

Signing only helps if the cluster **refuses** unsigned images. Options:

- **Kyverno `ImageValidatingPolicy`** (section 10): verifies cosign signatures (key-based or keyless) and attestations (SBOMs, vulnerability scans, SLSA provenance), and can rewrite tags to the verified digest.
- **Sigstore policy-controller**: a dedicated admission webhook with `ClusterImagePolicy` objects.
- **Gatekeeper + Ratify**, or **Connaisseur**.

The kind nodes here cannot reach a registry on the host's `127.0.0.1`, so the admission part was not run. A key-based Kyverno policy looks like this:

```yaml
# Not run: needs a registry reachable from the cluster and the image signed with cosign.key.
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: orders-images-signed
spec:
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: [v1]
      operations: [CREATE, UPDATE]
      resources: [pods]
  matchImageReferences:
  - glob: "registry.example.com/orders/*"
  attestors:
  - name: orderskey
    cosign:
      key:
        data: |
          -----BEGIN PUBLIC KEY-----
          ...contents of cosign.pub...
          -----END PUBLIC KEY-----
  validations:
  - expression: "images.containers.map(image, verifyImageSignatures(image, [attestors.orderskey])).all(e, e > 0)"
    message: "images from registry.example.com/orders must be signed by the orders release key"
```

### Scanning images for vulnerabilities

Scanners compare the packages in an image (OS packages and language dependencies) with vulnerability databases. **Trivy** (Aqua Security) is the most common open-source one, and it runs fine as a container. The first run downloads its vulnerability database (about 1.8 GB unpacked) into the cache directory:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ mkdir -p trivy-cache
$ docker pull -q aquasec/trivy:0.77.0
docker.io/aquasec/trivy:0.77.0
$ docker run --rm --user "$(id -u):$(id -g)" -e TRIVY_CACHE_DIR=/cache -v "$PWD/trivy-cache:/cache:z" aquasec/trivy:0.77.0 image --quiet --scanners vuln --severity HIGH,CRITICAL --format json nginx:1.31-alpine > nginx-scan.json && echo scanned
scanned
$ python3 -c 'import json; d=json.load(open("nginx-scan.json")); [print(r["Target"], "->", len(r.get("Vulnerabilities") or []), "HIGH/CRITICAL in", sorted({v["PkgName"] for v in r.get("Vulnerabilities") or []})) for r in d["Results"]]'
nginx:1.31-alpine (alpine <any>) -> <any> HIGH/CRITICAL in [<any>]
$ docker run --rm --user "$(id -u):$(id -g)" -e TRIVY_CACHE_DIR=/cache -v "$PWD/trivy-cache:/cache:z" aquasec/trivy:0.77.0 image --quiet --scanners vuln --severity CRITICAL --exit-code 1 busybox:1.38 >/dev/null; echo "exit code for busybox: $?"
exit code for busybox: <any>
$ rm -rf trivy-cache nginx-scan.json
```

The numbers change daily: new vulnerabilities are published and images are rebuilt, which is exactly why scanning must be continuous. On the day this guide was tested, the current `nginx:1.31-alpine` had 13 HIGH or CRITICAL findings, all in OS packages (`busybox`, `libcrypto3`, `libssl3`, `libxml2`...). `--exit-code 1` makes Trivy fail a CI step when it finds something at the given severity.

Where to scan:

| When | How |
|---|---|
| Build (CI) | `trivy image --exit-code 1 --severity CRITICAL` on the freshly built image; also `trivy fs` / `trivy config` on the repository (Dockerfiles, manifests, Helm charts) |
| Registry | scan on push (Harbor, ECR, ACR, Artifact Registry have built-in scanners); rescan stored images daily |
| Cluster | `trivy k8s` or the **Trivy Operator**, which writes `VulnerabilityReport` objects for every running workload |
| Admission | require a recent, clean scan **attestation** (signed with cosign) via Kyverno |

Reduce what there is to find: small base images (distroless, Chainguard/Wolfi, `scratch` for static binaries), multi-stage builds, no shells or package managers in production images, frequent rebuilds. Generate an **SBOM** (software bill of materials, `trivy image --format cyclonedx` or `syft`) and attach it to the image as a signed attestation, so you can answer "where do we run library X?" in minutes.

## 13. Protecting Secrets

A Kubernetes **Secret** is only "secret" in three limited ways: it is a separate resource type that RBAC can protect separately from ConfigMaps, the kubelet keeps it in memory (tmpfs) on the node, and it can be encrypted in etcd (section 15). Everything else is up to you ([guide 04](04-configuration-and-storage.md) covers Secrets as a configuration feature):

- **Base64 is not encryption.** Anyone who can `get` a Secret reads it; anyone who can `list` or `watch` Secrets in a namespace reads all of them.
- Anyone who can **create pods** in a namespace can mount any Secret of that namespace (section 4). Namespaces are the boundary: do not share a namespace between teams that should not see each other's Secrets.
- The kubelet can read only the Secrets of pods bound to its node (the Node authorizer plus the `NodeRestriction` admission plugin), so one compromised node does not expose the whole cluster.
- **Secrets in environment variables** leak into crash dumps, `/proc/<pid>/environ`, child processes and debugging output. Prefer mounting them as files.
- Keep Secrets **out of Git** in plain form: use Sealed Secrets or SOPS for GitOps, or better, an **external secret manager** (Vault, AWS Secrets Manager, Azure Key Vault, Google Secret Manager) through the External Secrets Operator or the Secrets Store CSI Driver ([guide 04](04-configuration-and-storage.md)).
- Mark Secrets and ConfigMaps that never change `immutable: true`: they cannot be modified by mistake, and the kubelet stops watching them.

The audit policy of section 1 records every Secret access at `Metadata` level (who, which Secret, when), never the content; section 16 shows how to query it.

## 14. Exposing the API server safely

The API server is the single entry point to the cluster. Hardening it is mostly about **who can reach it** and **what anonymous requests may do**:

- **Network**: do not expose it to the internet if you can avoid it. Managed clusters offer private endpoints or IP allow-lists; on-premises, put it behind a firewall or VPN. Every published Kubernetes CVE is less urgent when attackers cannot reach the endpoint.
- **Anonymous requests**: by default some endpoints answer unauthenticated requests (the health checks, `/version`, discovery via the `system:public-info-viewer` ClusterRole). kubeadm clusters keep that; you can restrict anonymous access to health endpoints only with the structured authentication configuration (`anonymous.conditions`), or turn it off with `--anonymous-auth=false` (then load-balancer health checks need credentials). Never bind roles to `system:anonymous` or `system:unauthenticated`.
- **The kubelet API** (port 10250 on every node) can run commands in pods. It must have `authentication.anonymous.enabled: false` and `authorization.mode: Webhook` (both are kubeadm and kind defaults, as section 1 showed), and only the API server and monitoring should reach it over the network.
- **etcd** holds everything, including all Secrets. It must only accept mutual-TLS connections from the API servers; nobody else should reach ports 2379/2380.
- Control-plane components and nodes should get certificates rotated automatically (kubeadm and managed services do), and keep the cluster up to date: patch releases fix security bugs, and only the three newest minor versions get them.

What an anonymous client sees on this cluster:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'); curl -sk $SERVER/version | python3 -c 'import json,sys; print("version:", json.load(sys.stdin)["gitVersion"])'
version: v1.37.0
$ SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'); curl -sk $SERVER/api/v1/namespaces | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["code"], d["message"])'
403 namespaces is forbidden: User "system:anonymous" cannot list resource "namespaces" in API group "" at the cluster scope
```

Anonymous requests are authenticated as `system:anonymous` and then denied by RBAC: the version is public, the data is not.

## 15. Encryption of Secrets at rest

By default the API server writes Secrets to etcd as plain protobuf. Anyone with a copy of the etcd data directory or an etcd backup has every password in the cluster. An **EncryptionConfiguration** (section 1) makes the API server encrypt chosen resources before writing them. Providers:

| Provider | Key held by | Notes |
|---|---|---|
| `identity` | nobody | no encryption (the default); listed last so old plain data stays readable |
| `secretbox` | the config file | XSalsa20-Poly1305; strong, fast. Used here |
| `aesgcm` | the config file | must rotate keys often (every 200,000 writes); avoid unless automated |
| `aescbc` | the config file | still supported but no longer recommended (weak against padding-oracle attacks) |
| **`kms` v2** | an external KMS (cloud KMS, Vault, HSM) through a plugin on the control plane | the recommended production option: envelope encryption, the root key never touches the node, rotation and audit in the KMS |

With a local key (`secretbox`, `aesgcm`, `aescbc`) the key sits in a file on the control-plane nodes, next to etcd. That still protects **backups and stolen disks of etcd** alone, which is the most common leak, but not a compromised control-plane node. Managed services offer KMS v2 with your cloud key ("envelope encryption of Secrets").

### Reading etcd directly

The etcd static pod contains `etcdctl`; we read raw keys with the etcd client certificate. A Secret and a ConfigMap with similar content, created in section 4:

```sh
# file: etcd-get.sh
# Usage: sh etcd-get.sh KEY   -> prints the raw value stored in etcd for KEY
kubectl -n kube-system exec etcd-g06-control-plane -- etcdctl \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key \
  get "$1" --print-value-only
```

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ sh etcd-get.sh /registry/configmaps/orders/orders-config | tr -c '[:print:]' '\n' | grep -x -E 'EUR|CHF'
CHF
$ sh etcd-get.sh /registry/secrets/orders/orders-db | head -c 26; echo
k8s:enc:secretbox:v1:key1:
$ sh etcd-get.sh /registry/secrets/orders/orders-db | grep -ac s3cr3t
0
$ kubectl get secret orders-db -n orders -o jsonpath='{.data.password}' | base64 -d; echo
s3cr3t
```

The ConfigMap value `CHF` (Jane changed it in section 4) is readable in etcd as plain text. The Secret starts with the header `k8s:enc:secretbox:v1:key1:` (provider, version, key name), followed by ciphertext: the password does not appear. Through the API, authorized clients still get the clear value: encryption at rest is transparent.

### Rotating the key

Rotation without downtime takes three steps: add the new key **second** (so every API server can read it) and restart; move it **first** (it is now used for writes) and restart; rewrite all Secrets; remove the old key. With a single API server, as here, the first two steps can be merged. The new configuration:

```yaml
# file: security/encryption.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: [secrets]
  providers:
  - secretbox:
      keys:
      - name: key2                 # new key: used for all writes
        secret: YW5vdGhlciBkZW1vIGtleSwgc3RpbGwgbm90IG9rISE=
      - name: key1                 # old key: still needed to read old data
        secret: dGhpcyBpcyBhIGRlbW8ga2V5LCBuZXZlciB1c2UgaXQ=
  - identity: {}
```

The directory is bind-mounted into the node, so the new file is already visible there. The API server reads the file at startup (unless `--encryption-provider-config-automatic-reload` is set), so we stop its container; the kubelet starts it again immediately:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane grep -c 'name: key2' /etc/kubernetes/security/encryption.yaml
1
$ docker exec g06-control-plane sh -c 'crictl stop -t 5 $(crictl ps -q --name kube-apiserver)' >/dev/null 2>&1; echo api server stopped
api server stopped
$ until kubectl get --raw /readyz >/dev/null 2>&1; do sleep 2; done; echo api server ready
api server ready
$ kubectl create secret generic orders-api-key -n orders --from-literal=key=abc123
secret/orders-api-key created
$ for s in orders-db orders-api-key; do echo "$s: $(sh etcd-get.sh /registry/secrets/orders/$s | head -c 26)"; done
orders-db: k8s:enc:secretbox:v1:key1:
orders-api-key: k8s:enc:secretbox:v1:key2:
$ kubectl get secrets -n orders -o json | kubectl replace -f - >/dev/null && echo all secrets rewritten
all secrets rewritten
$ for s in orders-db orders-api-key; do echo "$s: $(sh etcd-get.sh /registry/secrets/orders/$s | head -c 26)"; done
orders-db: k8s:enc:secretbox:v1:key2:
orders-api-key: k8s:enc:secretbox:v1:key2:
```

New Secrets use `key2`; old ones keep `key1` until they are written again. `kubectl replace` of every Secret (for all namespaces add `-A`) rewrites them with the new key; Kubernetes also has a `StorageVersionMigration` API (`storagemigration.k8s.io`) to do this server-side. Only after every Secret has been rewritten (and every backup made with key1 has expired, if you need to restore them) may you remove `key1` from the file and restart again. What happens if you get the order wrong? While testing this guide, the config was reset to `key1` only while some Secrets were already written with `key2`. The restarted API server could not decrypt them and never became ready: `/readyz` kept reporting `[-]informer-sync failed`, so every `kubectl` command failed. Putting `key2` back into the file (second position) and restarting fixed it. Keep old keys until you have proof that nothing uses them. The same procedure, starting from `identity` first, encrypts the Secrets of a cluster that ran without encryption: until they are rewritten, they stay in clear text.

## 16. Audit logging

The **audit log** records requests to the API server: who did what, to which object, when, from where, and whether it was allowed. It is your evidence after an incident and the source for security alerts. The API server evaluates the **audit policy** for every request; the first matching rule sets the **level**:

| Level | Records |
|---|---|
| `None` | nothing |
| `Metadata` | user, groups, verb, resource, namespace, name, source IP, user agent, response code, annotations (authorization decision, admission results) |
| `Request` | metadata + the request body |
| `RequestResponse` | metadata + request and response bodies |

Each request can produce events at several **stages** (`RequestReceived`, `ResponseStarted` for watches, `ResponseComplete`, `Panic`); our policy omits `RequestReceived` so most requests log one event. Backends: a **log file** (`--audit-log-path`, with size-based rotation, as configured in section 1) or a **webhook** (`--audit-webhook-config-file`) that ships events to a SIEM. Managed clusters send audit logs to the cloud's logging service, usually off by default because of the volume.

Our cluster has been logging since section 1. Each line is a JSON event; `jq` on the host makes them readable:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | wc -l | awk '{print ($1 > 1000) ? "more than 1000 events" : "few events"}'
more than 1000 events
$ docker exec g06-control-plane tail -1 /var/log/kubernetes/audit/audit.log | jq -r 'keys | join(" ")'
<any>
```

**Who was refused what?** Every denied request by Jane, from sections 3 and 4. Her one `kubectl exec` shows up twice, as `get` and `create` on `pods/exec`: kubectl first tries the newer WebSocket protocol (an HTTP GET) and, when that is refused, falls back to the older SPDY protocol (a POST):

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | jq -r 'select(.user.username == "jane" and .responseStatus.code == 403) | "\(.verb) \(.objectRef.resource)\(if .objectRef.subresource then "/" + .objectRef.subresource else "" end) in \(.objectRef.namespace)"' | sort -u
create configmaps in orders
create pods/exec in orders
create rolebindings in orders
create roles in orders
get pods/exec in orders
list pods in default
list pods in orders
list secrets in orders
```

**Who read the orders database password?** Secrets are logged at `Metadata` level by our policy, so the event says who and when, without the value:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | jq -r 'select(.objectRef.resource == "secrets" and .objectRef.name == "orders-db" and .verb == "get") | "\(.level) \(.user.username) \(.verb) \(.objectRef.namespace)/\(.objectRef.name) -> \(.responseStatus.code) body logged: \(.requestObject != null or .responseObject != null)"' | sort -u
Metadata kubernetes-admin get orders/orders-db -> 200 body logged: false
```

**What did policies flag?** Admission controllers add annotations to the audit event: Pod Security in `audit` mode, and ValidatingAdmissionPolicies with the `Audit` action:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | jq -r 'select(.objectRef.namespace == "shop" and .objectRef.name != null and .annotations["pod-security.kubernetes.io/audit-violations"]) | "\(.verb) \(.objectRef.resource)/\(.objectRef.name)"' | sed 's/web-[a-z0-9]*$/web-.../' | sort -u
create deployments/web
create pods/host-fs
create pods/nginx2
create pods/privileged
create replicasets/web-...
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | jq -r 'select(.annotations["validation.policy.admission.k8s.io/validation_failure"]) | .annotations["validation.policy.admission.k8s.io/validation_failure"] | fromjson | .[] | "\(.policy): \(.message)"' | sort -u
deployment-rules: every Deployment needs a 'team' label
deployment-rules: images must have an explicit tag other than latest
deployment-rules: replicas must be <= 3, got 5
```

Each line is a request that violated `restricted` while the namespace had `audit=restricted`: `legacy-nginx` is missing because it was created **before** the labels were set. Even the rejected `privileged` and `host-fs` pods (refused by `enforce=baseline`) are recorded. The Deployment and its ReplicaSet appear because `audit` mode also checks workload templates (pods created by the ReplicaSet have no name yet at admission time, which is why the filter skips `name == null`). The VAP failures are recorded because the binding had `validationActions: [Deny, Audit]`.

**What did a ServiceAccount token do?** Events for ServiceAccount requests carry the token's `jti` (section 5) in `user.extra`, so one stolen token can be traced precisely:

```console
$ kubectl config use-context kind-g06
Switched to context "kind-g06".
$ docker exec g06-control-plane sh -c 'cat /var/log/kubernetes/audit/audit*.log' | jq -r 'select(.user.username == "system:serviceaccount:orders:orders-api") | "\(.verb) \(.objectRef.resource) -> \(.responseStatus.code) credential=\(.user.extra["authentication.kubernetes.io/credential-id"][0] | split("=")[0])"' | sort -u
list pods -> 200 credential=JTI
list pods -> 403 credential=JTI
```

### Writing an audit policy

- Start from a **coarse** policy like the one in section 1: drop noise (health checks, leases, events, system components' reads), log Secrets, ConfigMaps and tokens at `Metadata` only, log changes at `Request`, RBAC changes at `RequestResponse`.
- **Never** log Secret bodies (`Request`/`RequestResponse` on `secrets`, or a catch-all `RequestResponse` rule): the audit log would become the easiest place to steal them.
- Rules are evaluated in order and the first match wins, so put `None` rules for noise first and the catch-all last.
- Watch the volume: a busy cluster produces gigabytes per day at `Request` level. Ship logs off the node quickly (the API server only rotates them), and alert on the interesting events: `exec`/`attach` into pods, new ClusterRoleBindings, access to Secrets in `kube-system`, requests from `system:anonymous`, failed authentications, use of `system:masters` credentials.

## 17. Node security and sandboxed runtimes

Containers share the node's kernel. Everything in section 7 reduces what a container may ask the kernel to do, but a kernel bug can still turn a container escape into root on the node. The node layer adds its own defences:

- **Kubelet credentials are per node.** Each kubelet has its own client certificate (`system:node:<name>`, group `system:nodes`). The **Node authorizer** lets it read only Secrets, ConfigMaps and volumes of pods scheduled to it, and the **NodeRestriction** admission plugin lets it modify only its own Node object and its own pods, and forbids setting labels with the `node-restriction.kubernetes.io/` prefix (so a compromised node cannot attract sensitive workloads by labelling itself). Both are on in kubeadm and kind (section 1).
- **Kubelet API**: anonymous auth off, webhook authorization on, port 10250 not reachable from pods of other tenants. **Read-only port** 10255 disabled (it is, by default).
- **Minimal OS**: container-optimized distributions (Bottlerocket, Flatcar, Talos, Container-Optimized OS) have read-only root file systems, no package manager and automatic updates.
- **Kernel and runtime patches**: most container escapes in recent years (runc's `/proc/self/fd` leak, Leaky Vessels in 2024, `nsenter`-style bugs) were fixed by updating `runc`/containerd and the kernel. Keep nodes recent and replace them often.
- **CIS Benchmark**: the Center for Internet Security publishes a Kubernetes benchmark; `kube-bench` (Aqua) runs its checks as a Job on each node and reports failures. Managed services publish their own adapted benchmarks.
- **Runtime detection**: Falco, Tetragon or the cloud's runtime threat detection watch system calls and alert on shells in containers, writes to `/etc`, unexpected network connections, reads of service account tokens.

### Sandboxed runtimes: gVisor and Kata Containers (not run)

For **untrusted code** (customer workloads, CI jobs running pull requests, plugins), sharing the kernel may not be acceptable. Two projects add a stronger boundary, selected per pod with a **RuntimeClass** ([guide 05](05-scheduling-resources-autoscaling.md) shows the mechanics):

| | gVisor (`runsc`) | Kata Containers |
|---|---|---|
| How | a user-space kernel (written in Go) intercepts the container's system calls; only a small set reaches the host kernel | each pod runs in a lightweight virtual machine with its own kernel (QEMU, Cloud Hypervisor or Firecracker) |
| Isolation | strong: host kernel attack surface greatly reduced | very strong: hardware virtualization boundary |
| Cost | CPU overhead on syscall-heavy workloads; some syscalls and `/proc` features missing | memory overhead per pod (tens of MB), slower start; needs nested virtualization or bare metal |
| Where | GKE Sandbox, many CI providers | Azure confidential containers / pod sandboxing, OpenShift sandboxed containers, bare-metal clusters |

```yaml
# Not run: kind nodes have no runsc or kata handler (guide 05 shows the failure).
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
overhead:
  podFixed: {cpu: 100m, memory: 64Mi}
scheduling:
  nodeSelector: {sandbox.example.com/gvisor: "true"}
---
apiVersion: v1
kind: Pod
metadata:
  name: untrusted-job
spec:
  runtimeClassName: gvisor
  containers:
  - name: job
    image: busybox:1.38
    command: ["sh", "-c", "dmesg | head -3"]   # in gVisor: shows gVisor's own kernel messages
```

User namespaces (section 7) are a cheaper middle ground: no extra runtime, and root in the container is unprivileged on the node. **Confidential containers** go further and encrypt the pod's memory with CPU features (AMD SEV-SNP, Intel TDX) so that even the node's administrator cannot read it.

## 18. Multi-tenancy

Everything in this guide comes together when several teams or customers share a cluster. The usual **soft multi-tenancy** setup (trusted teams of one company) gives each tenant one or more namespaces with:

- RBAC: the tenant's group bound to `admin` or a custom role **in its namespaces only** (section 4);
- Pod Security: `restricted` enforced (section 6);
- NetworkPolicies: default deny, generated automatically (sections 8 and 10);
- ResourceQuota and LimitRange ([guide 05](05-scheduling-resources-autoscaling.md));
- policies for allowed registries, required labels, no `LoadBalancer` or `NodePort` Services, no cluster-scoped objects (sections 9 and 10);
- its own ServiceAccounts and cloud identities, and Secrets that never leave its namespaces.

**Hard multi-tenancy** (untrusted tenants) needs more: sandboxed runtimes or dedicated nodes per tenant (taints and tolerations), separate clusters or virtual control planes (vCluster, Kamaji, Hosted Control Planes), and separate cloud accounts. [Guide 10](10-production-operations.md) builds a complete tenant setup and discusses when one cluster per team is the better answer.

## 19. A security checklist

**Access**
- [ ] Humans authenticate with OIDC or the cloud's IAM; no shared kubeconfigs; client certificates only for break-glass, short-lived.
- [ ] No one uses `system:masters` or `cluster-admin` day to day; admin access is audited and time-limited.
- [ ] RBAC bound to groups, namespaced where possible; no wildcards; `get/list/watch secrets`, `create pods/exec`, `escalate`, `bind`, `impersonate`, `nodes/proxy` reviewed (section 4).
- [ ] No bindings to `system:anonymous`, `system:unauthenticated`, or `system:authenticated` beyond the defaults.
- [ ] RBAC, policies and namespace setup live in Git and are reconciled automatically.

**Workloads**
- [ ] Each workload has its own ServiceAccount; `automountServiceAccountToken: false` unless needed; no long-lived token Secrets (section 5).
- [ ] Pod Security `restricted` enforced in every application namespace; `baseline` at least everywhere else; exceptions documented (section 6).
- [ ] Containers run as non-root with `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`, read-only root file system (section 7).
- [ ] Resource requests and limits set (a pod without limits can starve its node: availability is part of security).
- [ ] Default-deny NetworkPolicies in every namespace, with explicit allows (section 8).

**Supply chain**
- [ ] Images from approved registries only, pinned by digest, rebuilt regularly (section 11).
- [ ] Images signed in CI, signatures verified at admission (section 12).
- [ ] Images scanned in CI, in the registry and in the cluster; critical findings block releases (section 12).
- [ ] Admission policies (VAP, Kyverno or Gatekeeper) enforce the rules above, rolled out in audit mode first (sections 9 and 10).

**Control plane and nodes**
- [ ] API server not reachable from the internet, or behind an allow-list; anonymous access limited (section 14).
- [ ] Secrets encrypted at rest with KMS v2 (or at least a local key), keys rotated (section 15).
- [ ] Audit logging on, shipped off the cluster, with alerts on sensitive events (section 16).
- [ ] etcd reachable only by the API servers, its backups encrypted.
- [ ] Kubelet: anonymous auth off, webhook authorization, NodeRestriction on, no read-only port (section 17).
- [ ] Kubernetes, the container runtime, the kernel and the node OS are patched; the cluster version is supported.
- [ ] Untrusted workloads run in sandboxes or on dedicated nodes; runtime detection in place.

## 20. Legacy you will still see

| Old | Now | Notes |
|---|---|---|
| **PodSecurityPolicy** (`policy/v1beta1`) | Pod Security Admission (section 6), plus VAP or Kyverno for custom rules | PSP was deprecated in 1.21 and **removed in 1.25** |
| Secret-based ServiceAccount tokens created automatically for every SA | bound projected tokens and the TokenRequest API (section 5) | no longer auto-created since 1.24; unused legacy ones are cleaned up |
| `--oidc-issuer-url`, `--oidc-client-id`... flags | `--authentication-config` with `AuthenticationConfiguration` (section 3) | the flags still work, but not together with the file |
| `--token-auth-file` (static tokens), `--basic-auth-file` | OIDC, webhook or ServiceAccount tokens | basic auth was removed in 1.19 |
| ABAC authorizer (`--authorization-policy-file`) | RBAC | ABAC still exists but is unmaintained in practice |
| `container.apparmor.security.beta.kubernetes.io/<c>` annotation | `securityContext.appArmorProfile` | field GA since 1.30 |
| `seccomp.security.alpha.kubernetes.io/pod` annotation | `securityContext.seccompProfile` | annotations ignored since 1.27 |
| `admissionregistration.k8s.io/v1beta1` webhooks, `ValidatingAdmissionPolicy` v1beta1/v1alpha1 | `admissionregistration.k8s.io/v1` | VAP GA in 1.30, MAP GA in 1.37 |
| Kyverno `ClusterPolicy` / `Policy` (`kyverno.io/v1`) | `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy` (`policies.kyverno.io/v1`) | the legacy types are deprecated in Kyverno 1.20 |
| `PodSecurityContext.sysctls` with unsafe sysctls allowed everywhere | `--allowed-unsafe-sysctls` per kubelet, plus PSA baseline | |
| `aescbc` encryption provider, KMS v1 | `secretbox` / KMS v2 | KMS v1 is deprecated and off by default |
| Docker Content Trust / Notary v1 | Sigstore cosign, Notation (Notary v2) | |

## 21. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Testing permissions with `--as=user` but without `--as-group` | `can-i` says `no` although the real user can | Pass the user's groups with `--as-group` |
| Granting `edit` "just to deploy" | Team members read all Secrets, exec into pods, run pods as any SA | Custom least-privilege role (section 4) |
| `create pods` given without Pod Security | A user mounts `hostPath: /` and owns the node | Enforce `baseline`/`restricted` in every namespace |
| Long-lived client certificates for people | Cannot revoke access when someone leaves | OIDC; certificates only short-lived |
| `system:masters` certificate in circulation | Bypasses RBAC; cannot be revoked | Never issue; rotate the CA if one leaks |
| Pods keep the default SA token | Any compromised pod can call the API | `automountServiceAccountToken: false` |
| Tokens assumed to expire after an hour | Stolen projected tokens work for a year | Know `--service-account-extend-token-expiration`; bind tokens; turn the extension off when clients are fixed |
| PSA `enforce` set, Deployment "created" | Deployment at `0/N`, no pods, `ReplicaFailure` condition | Read the Deployment conditions; use `warn`/`audit` too |
| `runAsNonRoot: true` with an image whose `USER` is a name | `CreateContainerConfigError` | Use a numeric `USER` or set `runAsUser` |
| Capabilities added for a non-root user | The process still lacks them | File capabilities in the image, or run that part as root in an init container |
| Assuming seccomp is on by default | `Seccomp: 0` in `/proc/self/status` | `seccompProfile: RuntimeDefault`, or kubelet `seccompDefault: true` |
| Default-deny egress without a DNS rule | `bad address` for every name | Allow UDP/TCP 53 to CoreDNS |
| NetworkPolicies on a CNI that ignores them | Policies exist, traffic still flows | Check the CNI; test with a probe pod |
| Policy matches `pods` only | Bad Deployments accepted, pods rejected later | Kyverno `autogen`, or also match the controllers |
| Policy matches `deployments` but not `deployments/scale` | `kubectl scale` bypasses the rule | Add the subresource to the rules |
| Policy checked right after creation | First requests not yet affected | Wait until the policy is loaded (`--dry-run=server` probe) |
| Webhook-based policy engine down with `failurePolicy: Fail` | Every create/update in the cluster fails | Run it highly available, exclude `kube-system`, monitor it |
| Tags instead of digests | A pushed tag silently changes what runs | Pin `image@sha256:...`; verify signatures |
| Encryption config added, old Secrets not rewritten | Old Secrets still plain in etcd and backups | `kubectl get secrets -A -o json \| kubectl replace -f -` |
| Removing an old encryption key too early | Secrets unreadable: API errors, pods fail to start | Rewrite all Secrets first, then remove the key |
| Audit policy logs Secret bodies | Audit log becomes a credential store | `Metadata` level for `secrets`, `configmaps`, tokens |
| Audit log only on the node | Lost with the node; attacker can delete it | Webhook backend or log shipping |

## 22. Cheat sheet

```sh
# ---------- Identity ----------
kubectl auth whoami
openssl genpkey -algorithm ed25519 -out u.key && openssl req -new -key u.key -subj "/CN=jane/O=devs" -out u.csr
kubectl certificate approve NAME;  kubectl get csr NAME -o jsonpath='{.status.certificate}' | base64 -d > u.crt
kubectl create token SA -n NS --duration=10m [--audience=X] [--bound-object-kind=Pod --bound-object-name=P]

# ---------- RBAC ----------
kubectl create role R -n NS --verb=get,list,watch --resource=pods,pods/log
kubectl create rolebinding B -n NS --role=R --group=devs           # or --clusterrole=view, --serviceaccount=NS:SA
kubectl auth can-i VERB RESOURCE -n NS --as=USER --as-group=GROUP
kubectl auth can-i --list -n NS --as=system:serviceaccount:NS:SA
kubectl auth reconcile -f rbac.yaml --remove-extra-permissions

# ---------- Pod Security ----------
kubectl label --dry-run=server --overwrite ns NS pod-security.kubernetes.io/enforce=restricted
kubectl label ns NS pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/enforce-version=v1.37 \
  pod-security.kubernetes.io/warn=restricted pod-security.kubernetes.io/audit=restricted

# ---------- Restricted container ----------
securityContext:   # pod
  runAsNonRoot: true
  seccompProfile: {type: RuntimeDefault}
securityContext:   # container
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities: {drop: [ALL]}
kubectl exec P -- grep -E '^(Cap|NoNewPrivs|Seccomp)' /proc/1/status

# ---------- Policies ----------
kubectl get validatingadmissionpolicies,validatingadmissionpolicybindings,mutatingadmissionpolicies
kubectl apply -f x.yaml --dry-run=server        # runs admission without storing
kubectl get vpol,mpol,gpol; kubectl get policyreport -A

# ---------- Images ----------
kubectl get pod P -o jsonpath='{.status.containerStatuses[*].imageID}'
cosign sign --key cosign.key IMAGE@sha256:...;  cosign verify --key cosign.pub IMAGE
trivy image --severity HIGH,CRITICAL --exit-code 1 IMAGE

# ---------- Control plane ----------
etcdctl get /registry/secrets/NS/NAME --print-value-only | head -c 26     # k8s:enc:...
kubectl get secrets -A -o json | kubectl replace -f -                    # re-encrypt
jq 'select(.objectRef.resource=="secrets")' audit.log
```

## 23. Official references

- Security overview and the 4Cs: https://kubernetes.io/docs/concepts/security/overview/ ; security checklist: https://kubernetes.io/docs/concepts/security/security-checklist/
- Controlling access to the API: https://kubernetes.io/docs/concepts/security/controlling-access/
- Authentication: https://kubernetes.io/docs/reference/access-authn-authz/authentication/ ; structured authentication configuration: https://kubernetes.io/docs/reference/access-authn-authz/authentication/#using-authentication-configuration
- Certificates and CertificateSigningRequests: https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/
- Authorization overview: https://kubernetes.io/docs/reference/access-authn-authz/authorization/ ; RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/ ; RBAC good practices: https://kubernetes.io/docs/concepts/security/rbac-good-practices/
- Node authorization: https://kubernetes.io/docs/reference/access-authn-authz/node/
- Service accounts: https://kubernetes.io/docs/concepts/security/service-accounts/ ; managing them: https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/ ; configuring pods: https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/
- Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-standards/ ; Pod Security Admission: https://kubernetes.io/docs/concepts/security/pod-security-admission/
- Security context: https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ ; Linux kernel security constraints: https://kubernetes.io/docs/concepts/security/linux-kernel-security-constraints/ ; seccomp: https://kubernetes.io/docs/tutorials/security/seccomp/ ; AppArmor: https://kubernetes.io/docs/tutorials/security/apparmor/
- User namespaces: https://kubernetes.io/docs/concepts/workloads/pods/user-namespaces/
- Network policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Admission controllers: https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/ ; ValidatingAdmissionPolicy: https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/ ; MutatingAdmissionPolicy: https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/
- Kyverno: https://kyverno.io/docs/ ; Gatekeeper: https://open-policy-agent.github.io/gatekeeper/website/docs/
- Encrypting data at rest: https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/ ; KMS provider: https://kubernetes.io/docs/tasks/administer-cluster/kms-provider/
- Auditing: https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/
- Secrets good practices: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- Multi-tenancy: https://kubernetes.io/docs/concepts/security/multi-tenancy/
- Sigstore cosign: https://docs.sigstore.dev/cosign/ ; Trivy: https://trivy.dev/docs/
- gVisor: https://gvisor.dev/docs/ ; Kata Containers: https://katacontainers.io/docs/
- CIS Kubernetes Benchmark: https://www.cisecurity.org/benchmark/kubernetes ; kube-bench: https://github.com/aquasecurity/kube-bench

### Deleting the lab cluster

```console
$ kind delete cluster --name g06
Deleting cluster "g06" ...
Deleted nodes: [<any>]
```
