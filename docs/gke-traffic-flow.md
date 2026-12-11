# timecheck on GKE: traffic flow from DNS to pod

This page traces one request to `http://timecheck.gtjnc.gcp.redhatworkshops.io/`. It starts at the DNS lookup, passes through the Google Cloud external Application Load Balancer, and ends at the `fastapi` container.
Every name and IP below was read from the live environment on 2026-12-09 with `gcloud` and `kubectl`:

- Project: `openenv-gtjnc`
- Cluster: `swongpai-std`, a GKE Standard zonal cluster in `asia-southeast1-a`
- Namespace: `swongpai`

## Diagram

```mermaid
flowchart TB
    client["Client browser or curl"]
    resolver["Recursive DNS resolver"]

    subgraph dns["Cloud DNS public zone dns-zone-gtjnc"]
        zone["gtjnc.gcp.redhatworkshops.io.<br/>NS ns-cloud-d1..d4.googledomains.com"]
        arec["A timecheck.gtjnc.gcp.redhatworkshops.io.<br/>34.54.232.238 TTL 300"]
    end

    subgraph edge["Google edge - classic external Application LB, scheme EXTERNAL, Premium tier"]
        gfe["GFE at nearest Google PoP<br/>anycast global IP 34.54.232.238<br/>static address timecheck-ip"]
        fr["Forwarding rule<br/>k8s2-fr-29p28k9m-swongpai-timecheck-txeq3w6u<br/>TCP 80"]
        tp["Target HTTP proxy<br/>k8s2-tp-29p28k9m-swongpai-timecheck-txeq3w6u"]
        um["URL map k8s2-um-29p28k9m-swongpai-timecheck-txeq3w6u<br/>host timecheck.gtjnc... path /* plus default"]
        bs["Backend service k8s1-90cd4db7-swongpai-timecheck-8000-5bc2d790<br/>HTTP, RATE mode, timeout 30s, no CDN, no Cloud Armor"]
    end

    hc["Health check k8s1-90cd4db7-...-8000-5bc2d790<br/>HTTP GET / on serving port 8000<br/>every 15s, timeout 15s"]

    subgraph vpc["VPC swongpai-vpc, subnet sw-priv-net 10.0.0.0/16, asia-southeast1"]
        fw["Firewall k8s-fw-l7--90cd4db7e5a91849<br/>allow tcp 8000 from 130.211.0.0/22 and 35.191.0.0/16<br/>to tag gke-swongpai-std-abb19887-node"]
        neg["Zonal NEG k8s1-90cd4db7-swongpai-timecheck-8000-5bc2d790<br/>GCE_VM_IP_PORT, asia-southeast1-a, 1 endpoint"]
        subgraph node["Node gke-swongpai-std-default-pool-6256f4aa-6vxm, 10.0.0.7"]
            pod["Pod timecheck-7b684997d9-6svc6<br/>10.186.130.5:8000<br/>alias IP from pod range 10.186.128.0/17"]
            app["Container fastapi, uvicorn on 8000"]
        end
    end

    svc["Service swongpai/timecheck<br/>ClusterIP 34.118.226.226:8000<br/>NOT in this data path"]

    client -- "1 resolve hostname" --> resolver
    resolver -- "2 query authoritative NS" --> zone
    zone --- arec
    arec -- "3 A 34.54.232.238" --> resolver
    resolver -- "4 answer" --> client
    client -- "5 HTTP GET to 34.54.232.238:80" --> gfe
    gfe --> fr --> tp --> um --> bs
    bs -- "6 pick endpoint" --> neg
    neg -- "7 GFE to 10.186.130.5:8000 direct" --> pod
    pod --> app

    hc -. "probe source 35.191.0.0/16 and 130.211.0.0/22" .-> pod
    bs -. "uses" .-> hc
    fw -. "permits GFE and probe traffic" .-> pod
    svc -. "bypassed: no kube-proxy, NodePort, or ClusterIP hop" .-x pod
```

## Hops and resources

| # | Hop | Real resource name | Key settings |
|---|-----|--------------------|--------------|
| 1 | DNS zone | `dns-zone-gtjnc` | Public zone `gtjnc.gcp.redhatworkshops.io.`, NS `ns-cloud-d1..d4.googledomains.com.` |
| 2 | DNS record | `timecheck.gtjnc.gcp.redhatworkshops.io.` | Type A, value `34.54.232.238`, TTL 300 |
| 3 | Global IP | `timecheck-ip` | `34.54.232.238`, EXTERNAL, IPv4, Premium tier, status IN_USE, used by the forwarding rule below |
| 4 | Forwarding rule | `k8s2-fr-29p28k9m-swongpai-timecheck-txeq3w6u` | Global, TCP, port range `80-80`, `loadBalancingScheme: EXTERNAL` (classic ALB, not `EXTERNAL_MANAGED`) |
| 5 | Target HTTP proxy | `k8s2-tp-29p28k9m-swongpai-timecheck-txeq3w6u` | HTTP only. The project has no target HTTPS proxy and no SSL certificate. |
| 6 | URL map | `k8s2-um-29p28k9m-swongpai-timecheck-txeq3w6u` | Host rule `timecheck.gtjnc.gcp.redhatworkshops.io` with path `/*`. The default service is the same backend service. |
| 7 | Backend service | `k8s1-90cd4db7-swongpai-timecheck-8000-5bc2d790` | Protocol HTTP, balancing mode RATE (`maxRatePerEndpoint: 1`), `timeoutSec: 30`, draining 0s, session affinity NONE, CDN off, no Cloud Armor policy, no IAP, logging on at 100% sample rate |
| 8 | Health check | `k8s1-90cd4db7-swongpai-timecheck-8000-5bc2d790` | Type HTTP, `requestPath: /`, `USE_SERVING_PORT` (8000 from the NEG endpoint), interval 15s, timeout 15s, healthy 1, unhealthy 2. Current state: HEALTHY. |
| 9 | Firewall | `k8s-fw-l7--90cd4db7e5a91849` | INGRESS, priority 1000, `130.211.0.0/22` and `35.191.0.0/16` to `tcp:8000`, target tag `gke-swongpai-std-abb19887-node` |
| 10 | NEG | `k8s1-90cd4db7-swongpai-timecheck-8000-5bc2d790` | Zonal `asia-southeast1-a`, `GCE_VM_IP_PORT`, size 1. Endpoint: `10.186.130.5:8000` on instance `gke-swongpai-std-default-pool-6256f4aa-6vxm` |
| 11 | Network | `swongpai-vpc` / `sw-priv-net` | Node range `10.0.0.0/16`, pod secondary range `gke-swongpai-std-pods-abb19887` `10.186.128.0/17`, services range `34.118.224.0/20` |
| 12 | Node | `gke-swongpai-std-default-pool-6256f4aa-6vxm` | Internal IP `10.0.0.7`, external IP `34.87.34.17`. The pod IP is an alias IP on this NIC. |
| 13 | Pod | `timecheck-7b684997d9-6svc6` | `10.186.130.5`, container `fastapi` on 8000 (`http`), image `quay.io/rh_ee_swongpai/fast-localtime-check:d52838e...`. Readiness and liveness probes are TCP on `http`. |
| - | Ingress | `swongpai/timecheck` | Class `gce`, `global-static-ip-name: timecheck-ip`, host rule and default backend both point to `timecheck:http` |
| - | Service | `swongpai/timecheck` | ClusterIP `34.118.226.226:8000` to `targetPort: http`, `cloud.google.com/neg: {"ingress":true}`. Not in the LB data path. |

A live `curl` returns `HTTP/1.1 200 OK` with `server: uvicorn` and `Via: 1.1 google`. HTTPS to the same host fails because nothing listens on 443.

## Notes

### Control plane and data plane

- **Control plane.** GKE runs the Ingress controller (`ingress-gce`) on the managed control plane, so it does not show up as a pod. The controller reads Ingress `swongpai/timecheck` and builds the load balancer: the forwarding rule on `timecheck-ip`, the target HTTP proxy, the URL map, the backend service, the health check, and the L7 firewall rule.
  The NEG controller watches the `timecheck` EndpointSlice. It syncs ready pod IP:port pairs into NEG `k8s1-90cd4db7-...-8000-5bc2d790`, and the `ServiceNetworkEndpointGroup` CR records the sync status (`NegSyncSuccessful`). When a pod is rescheduled, its new IP replaces the old one in the NEG. No LB resource is rebuilt.
- **Data plane.** The client connects to the anycast IP `34.54.232.238` at the nearest Google PoP. A GFE ends the TCP and HTTP session there. It runs the URL map and backend service logic, then opens a new connection across Google's network into `swongpai-vpc` to the endpoint `10.186.130.5:8000`.
  The pod sees a source address in `35.191.0.0/16` or `130.211.0.0/22`. The real client IP is in `X-Forwarded-For`. Health check probes come from the same ranges, so firewall rule `k8s-fw-l7--90cd4db7e5a91849` must allow them on `tcp:8000`.

### Why the ClusterIP is bypassed

The Service has `cloud.google.com/neg: {"ingress":true}`, so the backend is a container-native `GCE_VM_IP_PORT` NEG. Its endpoints are pod IPs, not node instance groups. The GFE addresses packets straight to `10.186.130.5:8000`.
VPC-native alias IP routing delivers each packet to node `10.0.0.7`, and the node hands it to the pod. The packet never passes through:

- a NodePort, because the Service is `type: ClusterIP` and has no NodePort
- the ClusterIP `34.118.226.226`
- kube-proxy. This cluster uses Dataplane V2 (`ADVANCED_DATAPATH`, Cilium `anetd`), and the `kube-proxy` DaemonSet has 0 desired pods.

The ClusterIP still serves in-cluster clients through Cilium eBPF. For the LB, the Service only acts as the selector that the NEG controller reads. This also means the LB does its own load balancing across pods and health-checks each pod directly.

### What changes with HTTPS and a ManagedCertificate

To add HTTPS, create a `ManagedCertificate` for `timecheck.gtjnc.gcp.redhatworkshops.io` and add the annotation `networking.gke.io/managed-certificates` to the Ingress. The controller then adds:

- a Google-managed SSL certificate (`mcrt-...`)
- a target HTTPS proxy (`k8s2-ts-...`)
- a second global forwarding rule on the same IP `34.54.232.238` for TCP 443 (`k8s2-fs-...`)

The URL map, backend service, NEG, and firewall rule stay the same. TLS ends at the GFE. The hop from the GFE to the pod stays plain HTTP on 8000 unless the Service sets `cloud.google.com/app-protocols` to HTTPS and the app serves TLS.

Provisioning needs the A record to keep pointing at `34.54.232.238`, and it already does. Two optional changes:

- To make port 80 redirect to HTTPS, add a `FrontendConfig` with `redirectToHttps`. The controller then points the HTTP proxy at a redirect URL map.
- To drop port 80 entirely, set `kubernetes.io/ingress.allow-http: "false"`.
