# simple-fastapi-deployment

FastAPI local-time checker (`quay.io/rh_ee_swongpai/fast-localtime-check`), packaged four ways to demo migrating an app from vanilla Kubernetes to OpenShift, plus a GKE path behind an external Application Load Balancer.

See [MIGRATION.md](MIGRATION.md) for diagrams of what changes and how to migrate images you cannot modify, and [docs/gke-traffic-flow.md](docs/gke-traffic-flow.md) for how a request reaches the pod on GKE.

Image: lightweight (lw) variant, tag `lw-a23cdfe8…`, image user `65532`. All layouts deploy this one variant; resources are named `timecheck-*-lw` (Helm names them after the release).

## Layout

```
k8s/          Source platform: plain manifests, Ingress, pinned runAsUser
openshift/    Target platform: plain manifests, Route, SCC-friendly securityContext
kustomize/    Portable base + overlays/k8s (Ingress), overlays/openshift (Route),
              overlays/openshift-ingress (Ingress that OpenShift turns into the same Route)
helm/         One chart; values-openshift.yaml switches Ingress -> Route and unpins UID,
              values-gke.yaml targets GKE Ingress with a static IP
examples/     Run images unchanged on OpenShift: nonroot-v2, anyuid, restricted-emptydir
docs/         GKE traffic-flow diagram
plain/        Original manifests (no securityContext): route.yaml for OpenShift, ingress-gke.yaml for GKE
argocd/       ArgoCD Applications for plain/ and the Helm chart (OpenShift GitOps, plus plain/ on GKE)
```

## What changes from Kubernetes to OpenShift

| Concern | Kubernetes (`k8s/`) | OpenShift (`openshift/`) | Why |
|---|---|---|---|
| Pod UID | `runAsUser: 65532`, `fsGroup` | Not set | `restricted-v2` SCC assigns a UID from the namespace range and rejects pods that pin a UID outside it. |
| Hardening | `runAsNonRoot` only | Adds `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `drop: ALL` | Matches what `restricted-v2` enforces, so pods admit without warnings. |
| Exposure | `Ingress` (`ingressClassName: nginx`, explicit host) | `Route` (edge TLS, host generated) | Routes are OpenShift's native ingress; the router terminates TLS with the cluster wildcard cert. |
| Deployment, Service | Same | Same | Portable APIs need no change. |
| ServiceAccount | `timecheck-sa-lw` | `timecheck-sa-lw` | Same on both. A dedicated SA keeps SCC grants (see `examples/nonroot-v2`) off the namespace `default` SA. |

Compare directly:

```bash
diff k8s/deployment-lw.yaml openshift/deployment-lw.yaml
```

## Service account

Every layout creates its own ServiceAccount and sets `serviceAccountName` on the pod, so nothing runs as the namespace `default` SA:

| Layout | ServiceAccount |
|---|---|
| `k8s/`, `openshift/`, `kustomize/` | `timecheck-sa-lw` (`serviceaccount.yaml`) |
| `plain/` | `timecheck-sa-lw-gitops` (`serviceaccount.yaml`); all `plain/` names and the `app` label end in `-gitops` |
| `helm/` | Release name. Set `serviceAccount.name` to override, `serviceAccount.create=false` to reuse an existing SA, `serviceAccount.annotations` for e.g. GKE Workload Identity (`iam.gke.io/gcp-service-account`). |
| `examples/anyuid`, `examples/restricted-emptydir` | `nginx` |

The app never calls the Kubernetes API, so `automountServiceAccountToken: false` keeps the token out of the pod. Set `serviceAccount.automount=true` in Helm if you add a feature that needs it.

## Deploy

### Plain manifests

```bash
kubectl apply -f k8s/                     # Kubernetes
oc apply -f openshift/                    # OpenShift
```

Edit the host in `k8s/ingress.yaml` before applying.

### Kustomize

```bash
kubectl apply -k kustomize/overlays/k8s
oc apply -k kustomize/overlays/openshift
oc apply -k kustomize/overlays/openshift-ingress   # Ingress instead of Route
```

The base uses the OpenShift-compatible securityContext, which also runs on Kubernetes. Overlays differ only in exposure.

`overlays/openshift-ingress` is for teams that keep `Ingress` objects. OpenShift's ingress-to-route controller creates an edge Route on the router's wildcard cert from it. Compared with `openshift/route.yaml`:

- The Ingress needs an explicit host (set for cluster `ais-ocp`; change it for other clusters).
- `ingressClassName: openshift-default` and the `route.openshift.io/termination: edge` annotation are required. Leave `spec.tls` out: a TLS entry without `secretName` is rejected with `Invalid or missing TLS secret for rule host`.
- The generated Route redirects HTTP to HTTPS (`insecureEdgeTerminationPolicy: Redirect`). `openshift/route.yaml` does not serve HTTP.

Tested 2026-12-15 on `ais-ocp`: HTTPS 200 with the `*.apps` wildcard cert, HTTP 302 to HTTPS.

### Helm

```bash
# Kubernetes
helm install timecheck helm/timecheck

# OpenShift (values-openshift.yaml unsets runAsUser/fsGroup)
helm install timecheck helm/timecheck -f helm/timecheck/values-openshift.yaml
```

### ArgoCD (OpenShift GitOps)

`argocd/` holds two Applications in the `openshift-gitops` namespace. Both track `main`, sync automatically with prune and self-heal, and create their own namespace:

| Application | Source | Namespace |
|---|---|---|
| `timecheck-plain` | `plain/` minus `ingress-gke.yaml` | `timecheck-plain` |
| `timecheck-helm` | `helm/timecheck` + `values-openshift.yaml`, release `timecheck` | `timecheck-helm` |

```bash
oc apply -k argocd/                        # both
oc apply -f argocd/timecheck-helm.yaml     # one
```

The namespaces get the `argocd.argoproj.io/managed-by: openshift-gitops` label so the default instance can manage them. Deleting an Application deletes its resources (finalizer). The root manifests moved to `plain/`; repoint any older app such as `demo-app` or pipelines-demo that applied the repo root.

For GKE, `argocd/timecheck-plain-gke.yaml` deploys `plain/` minus `route.yaml` from upstream Argo CD in the `argocd` namespace. It is not in `argocd/kustomization.yaml`. The plain Ingress uses its own static IP and host so it can run next to the Helm release:

```bash
gcloud compute addresses create timecheck-plain-ip --global --project $PROJECT
IP=$(gcloud compute addresses describe timecheck-plain-ip --global --project $PROJECT --format='value(address)')
gcloud dns record-sets create timecheck-plain-ip.gtjnc.gcp.redhatworkshops.io. --zone $ZONE --type A --ttl 300 --rrdatas $IP --project $PROJECT
kubectl apply -f argocd/timecheck-plain-gke.yaml
```

### GKE

`values-gke.yaml` creates a GKE Ingress (`kubernetes.io/ingress.class: gce`), which provisions a classic external Application Load Balancer. Traffic goes straight from Google's front ends to the pod IP through a container-native NEG. See [docs/gke-traffic-flow.md](docs/gke-traffic-flow.md).

Prerequisites: a VPC-native cluster with HTTP load balancing enabled (the default), and a public Cloud DNS zone for the hostname.

```bash
PROJECT=openenv-gtjnc
ZONE=dns-zone-gtjnc
HOST=timecheck.gtjnc.gcp.redhatworkshops.io   # must match ingress.host in values-gke.yaml

# 1. Reserve the global static IP named in values-gke.yaml
gcloud compute addresses create timecheck-ip --global --project $PROJECT
IP=$(gcloud compute addresses describe timecheck-ip --global --project $PROJECT --format='value(address)')

# 2. Point DNS at it
gcloud dns record-sets create $HOST. --zone $ZONE --type A --ttl 300 --rrdatas $IP --project $PROJECT

# 3. Deploy
helm upgrade --install timecheck helm/timecheck -n swongpai --create-namespace -f helm/timecheck/values-gke.yaml

# 4. Wait for the load balancer (3-8 minutes; 502/404 while health checks warm up)
kubectl -n swongpai get ingress timecheck -w
curl -s http://$HOST/
```

`values-gke.yaml` sets `defaultBackend` on the Ingress. Without it, GKE routes unmatched requests to `kube-system/default-http-backend`. When that service's NEG is missing, the Ingress never gets an address and its events show `Error 404 ... networkEndpointGroups/...-kube-system-default-http-backend-80-... was not found`.

The setup is HTTP only. For HTTPS, add a `ManagedCertificate` for the host and reference it with the `networking.gke.io/managed-certificates` annotation.

## Verify after deploy

```bash
oc get pods -o custom-columns=NAME:.metadata.name,SCC:.metadata.annotations.openshift\\.io/scc,UID:.spec.containers[0].securityContext.runAsUser
curl -s https://$(oc get route timecheck-route-lw -o jsonpath='{.spec.host}')/
```

The SCC column should read `restricted-v2`.

## Tested

2026-12-08 on ROSA cluster `rsaijp3`, one namespace per method, default service account (before the dedicated `timecheck-sa-lw` was added). These runs deployed both the ubi and lw variants; lw behaved the same as ubi and is now the only variant.

| Method | Result |
|---|---|
| `openshift/` | Pod Running under `restricted-v2`, UID assigned from namespace range (e.g. `1001060000`); Route returns 200 |
| `kustomize/overlays/openshift` | Same |
| `helm` + `values-openshift.yaml` | Same; HTTP redirects 302 to HTTPS |
| `k8s/` | Deployment created, pod rejected as expected (below) |

2026-12-08 on GKE Standard cluster `swongpai-std` (asia-southeast1-a): `helm` + `values-gke.yaml` serves HTTP 200 at `http://timecheck.gtjnc.gcp.redhatworkshops.io/` (static IP `34.54.232.238`). This run used the ubi image; the lw image has not been deployed there yet.

`k8s/` ReplicaSet event, showing why the pinned UID must go:

```
provider restricted-v2: .spec.securityContext.fsGroup: Invalid value: [65532]: 65532 is not an allowed group
provider restricted-v2: .containers[0].runAsUser: Invalid value: 65532: must be in the ranges: [1001070000, 1001079999]
```

`k8s/` also triggers Pod Security `restricted` warnings for missing `seccompProfile`, `allowPrivilegeEscalation` and `capabilities.drop`.
