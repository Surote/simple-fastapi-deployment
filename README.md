# simple-fastapi-deployment

FastAPI local-time checker (`quay.io/rh_ee_swongpai/fast-localtime-check`), packaged four ways to demo migrating an app from vanilla Kubernetes to OpenShift.

See [MIGRATION.md](MIGRATION.md) for diagrams of what changes and how to migrate images you cannot modify.

Two image variants:

| Variant | Tag | Image user |
|---|---|---|
| ubi | `d52838e1…` | `1001` |
| lw (lightweight) | `lw-a23cdfe8…` | `65532` |

## Layout

```
k8s/          Source platform: plain manifests, Ingress, pinned runAsUser
openshift/    Target platform: plain manifests, Route, SCC-friendly securityContext
kustomize/    Portable base + overlays/k8s (Ingress) and overlays/openshift (Route)
helm/         One chart; values-openshift.yaml switches Ingress -> Route and unpins UID
examples/     Run images unchanged on OpenShift: nonroot-v2, anyuid, restricted-emptydir
*.yaml (root) Original manifests. ArgoCD app `demo-app` and pipelines-demo apply this path.
```

## What changes from Kubernetes to OpenShift

| Concern | Kubernetes (`k8s/`) | OpenShift (`openshift/`) | Why |
|---|---|---|---|
| Pod UID | `runAsUser: 1001` / `65532`, `fsGroup` | Not set | `restricted-v2` SCC assigns a UID from the namespace range and rejects pods that pin a UID outside it. |
| Hardening | `runAsNonRoot` only | Adds `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `drop: ALL` | Matches what `restricted-v2` enforces, so pods admit without warnings. |
| Exposure | `Ingress` (`ingressClassName: nginx`, explicit host) | `Route` (edge TLS, host generated) | Routes are OpenShift's native ingress; the router terminates TLS with the cluster wildcard cert. |
| Deployment, Service | Same | Same | Portable APIs need no change. |

Compare directly:

```bash
diff k8s/deployment-ubi.yaml openshift/deployment-ubi.yaml
```

## Deploy

### Plain manifests

```bash
kubectl apply -f k8s/                     # Kubernetes
oc apply -f openshift/                    # OpenShift
```

Edit the hosts in `k8s/ingress.yaml` before applying.

### Kustomize

```bash
kubectl apply -k kustomize/overlays/k8s
oc apply -k kustomize/overlays/openshift
```

The base uses the OpenShift-compatible securityContext, which also runs on Kubernetes. Overlays differ only in exposure.

### Helm

One release per image variant.

```bash
# Kubernetes
helm install timecheck    helm/timecheck
helm install timecheck-lw helm/timecheck -f helm/timecheck/values-lw.yaml

# OpenShift (values-openshift.yaml must come last so its nulls unset runAsUser/fsGroup)
helm install timecheck    helm/timecheck -f helm/timecheck/values-openshift.yaml
helm install timecheck-lw helm/timecheck -f helm/timecheck/values-lw.yaml -f helm/timecheck/values-openshift.yaml
```

## Verify after deploy

```bash
oc get pods -o custom-columns=NAME:.metadata.name,SCC:.metadata.annotations.openshift\\.io/scc,UID:.spec.containers[0].securityContext.runAsUser
curl -s https://$(oc get route timecheck-route -o jsonpath='{.spec.host}')/
```

The SCC column should read `restricted-v2`.

## Tested

2026-12-08 on ROSA cluster `rsaijp3`, one namespace per method, default service account:

| Method | Result |
|---|---|
| `openshift/` | Both pods Running under `restricted-v2`, UID assigned from namespace range (e.g. `1001060000`); both Routes return 200 |
| `kustomize/overlays/openshift` | Same |
| `helm` + `values-openshift.yaml` | Same; HTTP redirects 302 to HTTPS |
| `k8s/` | Deployments created, pods rejected as expected (below) |

`k8s/` ReplicaSet event, showing why the pinned UID must go:

```
provider restricted-v2: .spec.securityContext.fsGroup: Invalid value: [65532]: 65532 is not an allowed group
provider restricted-v2: .containers[0].runAsUser: Invalid value: 65532: must be in the ranges: [1001070000, 1001079999]
```

`k8s/` also triggers Pod Security `restricted` warnings for missing `seccompProfile`, `allowPrivilegeEscalation` and `capabilities.drop`.
