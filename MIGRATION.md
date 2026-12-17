# Migrating from Kubernetes to OpenShift

This guide explains what changes when a Kubernetes workload moves to OpenShift, and how to make it run **without changing the container image**. Every result marked *tested* was run on ROSA cluster `rsaijp3` on 2026-12-08.

## 1. Same app, two platforms

Deployments and Services are portable. Two things change: how the pod's security settings are admitted, and how traffic gets in.

```mermaid
flowchart LR
    subgraph K8S["Kubernetes (k8s/)"]
        direction TB
        KI["Ingress<br/>ingressClassName: nginx"] --> KS["Service :8000"]
        KS --> KD["Deployment<br/>runAsUser: 65532<br/>fsGroup pinned"]
    end
    subgraph OCP["OpenShift (helm + values-openshift.yaml)"]
        direction TB
        OR["Route<br/>edge TLS, host generated"] --> OS["Service :8000"]
        OS --> OD["Deployment<br/>no runAsUser / fsGroup<br/>seccomp RuntimeDefault, drop ALL"]
    end
    KI -. "replace" .-> OR
    KS -. "unchanged" .-> OS
    KD -. "unpin UID, harden" .-> OD
```

## 2. How OpenShift admits a pod

On Kubernetes, the API server accepts almost any `securityContext`. On OpenShift, every pod passes **Security Context Constraints (SCC)** admission first. The pod's service account determines which SCCs it may use. By default that is only `restricted-v2`.

```mermaid
flowchart TD
    A["Deployment applied"] --> B["ReplicaSet creates Pod"]
    B --> C{"SCCs usable by the<br/>pod's service account"}
    C -->|"default SA"| D["restricted-v2 only"]
    C -->|"SA granted extra SCC"| E["restricted-v2 + nonroot-v2 / anyuid ..."]
    D --> F{"Does the pod's securityContext<br/>fit an allowed SCC?"}
    E --> F
    F -->|"no securityContext"| G["SCC fills it in:<br/>UID from namespace range,<br/>fsGroup, SELinux, seccomp, drop ALL"]
    F -->|"fits"| H["Admitted as written"]
    F -->|"pinned UID outside range"| X["Rejected<br/>ReplicaSet event: FailedCreate"]
    G --> R{"Container starts"}
    H --> R
    R -->|"image works as any UID"| OK["Running"]
    R -->|"image needs root, port below 1024,<br/>or root-owned dirs"| CL["CrashLoopBackOff<br/>Permission denied"]
```

Two different failures, at two different times:

| When | Symptom | Where to look | Tested example |
|---|---|---|---|
| Admission | No pods; ReplicaSet `FailedCreate` | `oc get events` | `k8s/`: `runAsUser: Invalid value: 65532: must be in the ranges: [1001070000, 1001079999]` |
| Runtime | Pod in `CrashLoopBackOff` | `oc logs` | stock nginx: `mkdir() "/var/cache/nginx/client_temp" failed (13: Permission denied)` |

## 3. What restricted-v2 does to a pod with no securityContext

*Tested* with `plain/deployment.yaml`, which sets no `securityContext`. OpenShift injected:

```mermaid
flowchart LR
    IN["Pod spec as written<br/>(no securityContext)"] --> SCC["restricted-v2<br/>admission"]
    SCC --> OUT["Pod as admitted"]
    OUT --- P["pod:<br/>fsGroup: 1001100000<br/>seLinuxOptions: s0:c33,c22<br/>seccompProfile: RuntimeDefault"]
    OUT --- C["container:<br/>runAsUser: 1001100000<br/>runAsNonRoot: true<br/>allowPrivilegeEscalation: false<br/>capabilities.drop: ALL"]
```

The process runs as a random UID with **group 0** and no `/etc/passwd` entry. Images that make their files group-0 writable, such as UBI images, run fine. Images that expect root do not.

## 4. Choosing a fix without changing the image

```mermaid
flowchart TD
    S["Deploy to a test namespace<br/>under restricted-v2"] --> Q1{"Pod Running?"}
    Q1 -->|"yes"| DONE["Done. No change needed.<br/>Example: timecheck"]
    Q1 -->|"FailedCreate:<br/>pinned non-root UID"| N["Grant nonroot-v2<br/>examples/nonroot-v2"]
    Q1 -->|"CrashLoop:<br/>Permission denied"| Q2{"Can the manifest fix it?<br/>Known write paths,<br/>port set by config"}
    Q2 -->|"yes"| M["emptyDir + ConfigMap<br/>keep restricted-v2<br/>examples/restricted-emptydir"]
    Q2 -->|"no"| U["Grant anyuid to a dedicated SA<br/>container runs as root<br/>examples/anyuid"]
    Q1 -->|"needs hostPath,<br/>hostNetwork, privileged"| P["privileged SCC<br/>security exception, needs review"]

    style DONE fill:#d4edda,stroke:#28a745
    style M fill:#d4edda,stroke:#28a745
    style N fill:#fff3cd,stroke:#ffc107
    style U fill:#f8d7da,stroke:#dc3545
    style P fill:#f8d7da,stroke:#dc3545
```

Green keeps the default policy. Yellow relaxes it slightly; the pod stays non-root. Red runs as root or on the host, so record why.

| Example | Image (unchanged) | Change | SCC | Tested result |
|---|---|---|---|---|
| [`examples/nonroot-v2`](examples/nonroot-v2) | timecheck, `k8s/` as is | RoleBinding: `timecheck-sa-lw` SA to `nonroot-v2` | `nonroot-v2` | Running as UID 65532, HTTP 200 |
| [`examples/restricted-emptydir`](examples/restricted-emptydir) | `nginx:1.27` | Dedicated SA `nginx` (no extra SCC); `emptyDir` on `/var/cache/nginx`, `/var/run`; ConfigMap moves port 80 to 8080 | `restricted-v2` | Running as UID 1001130000, HTTP 200 |
| [`examples/anyuid`](examples/anyuid) | `nginx:1.27` | Dedicated SA `nginx` bound to `anyuid` | `anyuid` | Running as UID 0, HTTP 200 |

Run them:

```bash
oc apply -k examples/nonroot-v2 && oc apply -n timecheck-nonroot -f k8s/serviceaccount.yaml -f k8s/deployment-lw.yaml
oc apply -k examples/restricted-emptydir
oc apply -k examples/anyuid

oc get pods -A -l 'app in (timecheck-lw,nginx-root)' \
  -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,SCC:.metadata.annotations.openshift\.io/scc'
```

### Peeling the nginx failures one at a time

*Tested.* Each manifest fix exposed the next problem:

```mermaid
sequenceDiagram
    participant D as Manifest
    participant P as nginx pod (random UID)
    D->>P: stock deployment
    P-->>D: mkdir /var/cache/nginx/client_temp: Permission denied
    D->>P: + emptyDir /var/cache/nginx, /var/run
    P-->>D: bind 0.0.0.0:80: Permission denied
    D->>P: + ConfigMap default.conf, listen 8080
    P-->>D: Running, HTTP 200
```

## 5. Ingress to Route

```mermaid
flowchart LR
    U["Client"] --> LB["Cloud load balancer"]
    subgraph K8S["Kubernetes"]
        LB --> NG["NGINX Ingress controller<br/>reads Ingress + nginx annotations"]
        NG --> S1["Service"]
    end
    U2["Client"] --> LB2["Cloud load balancer"]
    subgraph OCP["OpenShift"]
        LB2 --> RT["HAProxy router<br/>reads Route + haproxy annotations<br/>wildcard cert *.apps.cluster"]
        RT --> S2["Service"]
    end
```

- An `Ingress` with `ingressClassName: nginx` is **ignored** unless an NGINX controller is installed. OpenShift converts an `Ingress` to a `Route` only when the class is unset or `openshift-default`.
- NGINX annotations (rewrite, auth, CORS) do not carry over. Use `haproxy.router.openshift.io/*` Route annotations.
- The router's default timeout is 30s. Long requests, streaming, and websockets need `haproxy.router.openshift.io/timeout`.
- A generated host is `<route>-<namespace>.apps.<domain>`. The first DNS label must be at most 63 characters, or the Route is not admitted.
- TLS modes: `edge` (router terminates, uses the wildcard cert), `passthrough`, `reencrypt`.

## 6. Other things to check

| Area | Check |
|---|---|
| Identity | App fails if it needs a passwd entry or `$HOME` (some Java, git, ssh). Set `HOME=/tmp`. |
| Helm charts | Upstream charts often pin `runAsUser`/`fsGroup`. Override in values, as `helm/timecheck/values-openshift.yaml` does. |
| Storage | StorageClass names differ (ROSA: `gp3-csi`). RWX is not default on ROSA. Set `fsGroupChangePolicy: OnRootMismatch` for large volumes. `hostPath` is forbidden under `restricted-v2`. |
| Namespaces | `openshift-*`, `kube-*`, `default` are reserved. Project templates may add quotas, LimitRanges, NetworkPolicies. |
| Operators | Install through OperatorHub (OLM). Do not install a second Prometheus operator; enable user workload monitoring and use `ServiceMonitor`. |
| Images | Docker Hub rate limits, pull secrets, CPU architecture. |
| Managed clusters | ROSA restricts some cluster-scoped changes (dedicated-admin, not full cluster-admin). |
| APIs | Use `Deployment`, not the deprecated `DeploymentConfig`. |
| Data | Move persistent data with OADP (Velero) backup and restore. |

## 7. Migration process

```mermaid
flowchart LR
    A["1. Inventory<br/>image USER, ports,<br/>write paths, volumes,<br/>host access"] --> B["2. Deploy to test ns<br/>under restricted-v2"]
    B --> C{"3. Running?"}
    C -->|"yes"| E["5. Swap Ingress for Route,<br/>check timeouts, TLS"]
    C -->|"no"| D["4. Apply narrowest fix<br/>section 4"]
    D --> B
    E --> F["6. Move data,<br/>cut over DNS"]
```
