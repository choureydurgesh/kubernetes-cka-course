# Part 11: Advanced topics and what comes next

The current CKA curriculum includes Helm, Kustomize, CRDs with operators, and the Gateway API, and real jobs add autoscaling, GitOps and observability. Check the [official CKA curriculum](https://github.com/cncf/curriculum) before your exam, because it is updated with Kubernetes releases.

**Helm: packages for Kubernetes**

A chart is a template of YAML files plus default values. A release is one installed copy.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-web bitnami/nginx --set replicaCount=2 -n web --create-namespace
helm list -A
helm upgrade my-web bitnami/nginx --set replicaCount=3 -n web
helm rollback my-web 1 -n web
helm uninstall my-web -n web
```

**Kustomize: change YAML without templates**

A `kustomization.yaml` points at base files and applies patches, name prefixes, labels and image changes. It is built into `kubectl`.

```yaml
resources:
- deployment.yaml
- service.yaml
namePrefix: staging-
images:
- name: nginx
  newTag: "1.27"
```

Preview with `k kustomize .` and apply with `k apply -k .`. Use overlays folders (`base/`, `overlays/prod/`) for one app in several environments.

**CRDs and operators**

A CustomResourceDefinition teaches the API server a new object type, for example `Certificate` (cert-manager) or `Cluster` (a database operator). An operator is a controller that watches those objects and does the work. It is the same reconciliation loop from Part 1 applied to your own object. Learn to read CRDs (`k get crd`, `k explain`) and to write a simple one; later write an operator in Go with Kubebuilder, which links to your open-source plan.

**Gateway API**

The successor to Ingress. A cluster operator provides a `GatewayClass` and a `Gateway`; app teams attach `HTTPRoute` objects that route paths and hosts to Services.

**Autoscaling**

- HorizontalPodAutoscaler (HPA): adds or removes Pods by CPU, memory or custom metrics. Needs metrics-server.
- VerticalPodAutoscaler: adjusts requests and limits.
- Cluster autoscaler or Karpenter: adds nodes when Pods cannot be scheduled.

**GitOps, observability and platform tools (where your career goal lives)**

| Area | Tools | First step |
| --- | --- | --- |
| GitOps | Argo CD, Flux | Install Argo CD in kind and deploy an app from a Git repo |
| Metrics and alerts | Prometheus, Grafana | Install kube-prometheus-stack with Helm |
| Logs and traces | Loki, OpenTelemetry | Send app logs and traces to Grafana |
| Policy | Kyverno, OPA Gatekeeper | Block `latest` image tags with a policy |
| Security scanning | Trivy, Falco | Scan your images and cluster |
| Infrastructure | Terraform, Crossplane | Create an EKS or AKS cluster from code |

**Scenarios**

1. **Helm install and upgrade.** Task: install an nginx chart with 2 replicas, upgrade to 3 with `--set`, roll back, and read `helm history`. Check: the replica count follows each step.
2. **Write a chart.** Task: run `helm create mychart`, change the image and replicas via `values.yaml`, then `helm template` it and install it. Check: `helm list` shows your release.
3. **Kustomize overlay.** Task: build `base/` with a Deployment and a Service and `overlays/dev` and `overlays/prod` with different replicas and names. Check: `k kustomize overlays/prod` shows the prod differences.
4. **A CRD by hand.** Task: write a CRD for a `Backup` object with fields `schedule` and `target`, create two Backup objects, and list them with `k get backups`. Check: both appear. Explain what a controller would add.
5. **Install an operator.** Task: install cert-manager with Helm or its manifests and create a self-signed `Issuer` and `Certificate`. Check: a TLS Secret appears.
6. **Gateway API.** Task: install a Gateway API controller (for example the Envoy or NGINX implementation), create a Gateway and an `HTTPRoute` for two Services. Check: path-based routing works with `curl`.
7. **HPA.** Task: install metrics-server (in kind you need `--kubelet-insecure-tls`), create a Deployment with a CPU request, an HPA at 50% CPU, and generate load with a busybox loop. Check: replicas rise and fall.
8. **GitOps.** Task: install Argo CD, point it at a Git repo of your own with a Deployment YAML, and change the replica count by committing to Git. Check: the cluster follows Git without `kubectl apply`. Revert the change by hand and watch Argo CD fix it (self-heal).
9. **Policy.** Task: install Kyverno and add a rule that rejects Pods with image tag `latest`. Check: `k run x --image=nginx:latest` is denied with your message.
10. **Observability.** Task: install kube-prometheus-stack, open Grafana with port-forward, find the dashboard of one node, and create an alert for Pod restarts. Check: the alert fires when you run a crashing Pod.

**Capstone project (2 weekends)**

Build a small app in three tiers (web, API, database) on kind or a cloud cluster. Use a Deployment for web and API, a StatefulSet for the database, a Service for each, an Ingress or Gateway, NetworkPolicies between tiers, RBAC for a dedicated ServiceAccount, resource limits and probes everywhere, a Helm chart or Kustomize overlays, and Argo CD to deploy it from Git. Write a short README with a diagram. This becomes your portfolio piece and the evidence for every CKA topic.

**After this course**

1. Spend 2 weeks only on timed exam-style drills (Parts 9 and 10 especially), then book the CKA and use your two killer.sh sessions.
2. Then continue with the plan: Terraform Associate, AWS Solutions Architect Associate and the rest.
3. Start contributing to one open-source project such as Kubernetes docs, kind or Argo CD. Documentation fixes and good-first-issue tasks are a low-risk start.

---

[Previous](../10-troubleshooting/README.md) | [Course index](../README.md)
