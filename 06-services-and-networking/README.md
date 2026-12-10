# Part 6: Services, Ingress, DNS and NetworkPolicy

Every Pod gets its own IP, but Pods come and go, so their IPs change. A Service gives a group of Pods one stable IP and DNS name. The Service finds its Pods by label selector.

**Rules of Kubernetes networking**

- Every Pod can reach every other Pod by IP, without NAT, on any node. The CNI plugin (kindnet, Calico, Cilium) provides this.
- A Service has a virtual IP that `kube-proxy` turns into rules sending traffic to ready Pods.
- CoreDNS gives names like `web.prod.svc.cluster.local`. Inside the same namespace `web` is enough; across namespaces use `web.prod`.

**Service types**

| Type | Reachable from | Notes |
| --- | --- | --- |
| `ClusterIP` (default) | Inside the cluster only | Use for internal services |
| `NodePort` | Any node IP on a port 30000–32767 | Quick external access in a lab |
| `LoadBalancer` | A cloud load balancer IP | On AWS, creates an ELB; in kind needs an add-on |
| `ExternalName` | Inside the cluster | A DNS alias to an outside name |
| Headless (`clusterIP: None`) | Inside | DNS returns Pod IPs directly; used with StatefulSets |

```bash
k expose deployment web --port=80 --target-port=80 --name=web-svc
k get endpoints web-svc        # the Pod IPs behind the Service
```

If `endpoints` is empty, the selector matches no ready Pods. This is the number one Service bug.

**Ingress and Gateway API**

An Ingress routes HTTP requests from outside to Services by host and path. It needs an ingress controller (for example ingress-nginx) running in the cluster; the Ingress object alone does nothing. The newer Gateway API (`GatewayClass`, `Gateway`, `HTTPRoute`) does the same job with a cleaner role split, and it is part of the current CKA.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  rules:
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port: { number: 80 }
```

**NetworkPolicy**

By default every Pod can talk to every other Pod. A NetworkPolicy restricts that, but only if your CNI enforces it (Calico and Cilium do; kind's default kindnet may need a different CNI for this lab). Once any policy selects a Pod, everything not allowed is blocked.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api
spec:
  podSelector:
    matchLabels: { app: db }
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels: { app: api }
    ports:
    - port: 5432
```

**Scenarios**

1. **ClusterIP.** Task: expose a 3-replica Deployment, then run a temporary Pod (`k run t --rm -it --image=busybox -- sh`) and fetch the Service by name. Check: `wget -qO- web-svc` returns HTML.
2. **Endpoints.** Task: break the Service on purpose by changing its selector to a wrong label, find why it has no endpoints, and fix it. Check: `k get endpoints` lists 3 IPs again.
3. **NodePort.** Task: expose the Deployment with NodePort 30080 and reach it through a node IP. Hint: `docker inspect` shows the kind node IP; in kind you may need `extraPortMappings`. Check: `curl NODEIP:30080` works.
4. **DNS.** Task: from a temporary Pod, resolve a Service in another namespace by its short name and its full name. Check: `nslookup web.prod.svc.cluster.local` returns the Service IP. Find where CoreDNS config lives (`k -n kube-system get cm coredns -o yaml`).
5. **Readiness and endpoints.** Task: add a failing readiness probe to one Pod of a Service and confirm that Pod leaves the endpoints list. Check: endpoints shrink by one while the Pod keeps running.
6. **Ingress.** Task: install ingress-nginx in kind (see its kind guide), create two Services and one Ingress that routes `/a` to the first and `/b` to the second. Check: `curl localhost/a` and `/b` give different answers.
7. **Default deny.** Task: in namespace `shop`, apply a policy that denies all ingress to every Pod, then add a policy that lets only `app=api` reach `app=db` on port 5432. Check: a test Pod labelled `app=api` connects, one without that label times out.
8. **Egress.** Task: write a policy that blocks all outgoing traffic from a namespace except DNS (port 53 UDP and TCP). Check: DNS works, `wget example.com` fails.
9. **Headless.** Task: create a headless Service for a StatefulSet and resolve `db-0.db`. Check: DNS answers with that Pod's IP.

---

[Previous](../05-scheduling/README.md) | [Course index](../README.md) | [Next](../07-storage/README.md)
