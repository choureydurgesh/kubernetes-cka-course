# Part 8: Security and RBAC

Every request to the API server passes three gates in order: authentication (who are you), authorization (may you do this) and admission (is the request valid and allowed by policy). RBAC (role-based access control) is the standard authorization method.

**RBAC objects**

| Object | Scope | Meaning |
| --- | --- | --- |
| Role | One namespace | A list of allowed verbs on resources |
| ClusterRole | Whole cluster | Same, plus non-namespaced resources (nodes) |
| RoleBinding | One namespace | Gives a Role or ClusterRole to a user, group or ServiceAccount |
| ClusterRoleBinding | Whole cluster | Same, cluster-wide |

```bash
k create role pod-reader --verb=get,list,watch --resource=pods -n dev
k create rolebinding read-pods --role=pod-reader --user=jane -n dev
k auth can-i list pods -n dev --as jane      # test it
k auth can-i delete pods -n dev --as jane    # expect: no
```

RBAC is additive: there are no deny rules. If no rule allows it, the answer is no.

**ServiceAccounts**

A user is a person outside the cluster; a ServiceAccount is the identity of a Pod inside it. Every namespace has a `default` ServiceAccount. Give an app its own ServiceAccount with only the permissions it needs, and do not mount a token if the app never calls the API (`automountServiceAccountToken: false`).

**Pod security**

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
  containers:
  - name: app
    image: nginxinc/nginx-unprivileged:1.27
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: { drop: ["ALL"] }
```

Pod Security Admission enforces three profiles per namespace through labels: `privileged`, `baseline` and `restricted`. Example: `k label ns prod pod-security.kubernetes.io/enforce=restricted`.

**Other basics worth knowing now**

- Image supply chain: use pinned image tags or digests, scan images with Trivy, and pull from a private registry using an `imagePullSecret`.
- Secrets: restrict who can read them, and use encryption at rest and an external secret manager in production.
- Certificates: the API server, kubelet and etcd all use TLS certificates; `kubeadm certs check-expiration` shows their expiry.
- kubeconfig: `~/.kube/config` holds clusters, users and contexts. `k config get-contexts` and `k config use-context` switch between clusters.

**Scenarios**

1. **Read-only user.** Task: let user `jane` list and get Pods in namespace `dev` only. Check: `k auth can-i list pods -n dev --as jane` says yes; in `prod` it says no.
2. **ServiceAccount for an app.** Task: create ServiceAccount `reader`, bind it to a Role that lists Services, run a Pod using it, and call the API from inside with `curl` and the mounted token. Check: the call returns Services; deleting a Pod returns `Forbidden`.
3. **ClusterRole.** Task: allow `jane` to list nodes cluster-wide. Check: `can-i list nodes --as jane` is yes. Explain why a Role cannot do this.
4. **Find who can.** Task: find which subjects can delete Deployments in `dev`. Hint: `k get rolebindings,clusterrolebindings -A -o wide` and `k describe`. Check: you name each binding.
5. **Root vs non-root.** Task: run a Pod as user 1000 with a read-only root filesystem and try to write to `/`. Check: the write fails, but writing to a mounted `emptyDir` works.
6. **Pod Security.** Task: label a namespace `restricted` and try to run a privileged Pod. Check: it is rejected with a message naming the violated rules. Fix the Pod until it is admitted.
7. **Private image pull.** Task: create a `docker-registry` Secret and use it as `imagePullSecrets`. Check: the Secret is referenced in the Pod spec (a failed pull of a real private image shows `ErrImagePull` first).
8. **Certificate expiry.** Task: on the kind control-plane node (`docker exec -it lab-control-plane bash`), run `kubeadm certs check-expiration`. Check: you can read the expiry date of each certificate.
9. **New kubeconfig user.** Task: create a client certificate for `jane` (private key, CSR, approve via a `CertificateSigningRequest`), then add her to your kubeconfig. Check: `k --user=jane get pods -n dev` works. This is a classic exam task.

---

[Previous](../07-storage/README.md) | [Course index](../README.md) | [Next](../09-cluster-admin/README.md)
