# Part 3: Workloads

You almost never create bare Pods. A bare Pod that dies stays dead. A workload object wraps Pods and keeps the right number running.

| Object | Use it for | Key behaviour |
| --- | --- | --- |
| Deployment | Stateless apps (web, APIs) | Manages ReplicaSets; rolling updates and rollbacks |
| ReplicaSet | Rarely directly | Keeps N identical Pods alive |
| StatefulSet | Databases, queues | Stable names (`db-0`, `db-1`), stable storage, ordered start |
| DaemonSet | One Pod per node (log agents, CNI) | New node gets a Pod automatically |
| Job | Run to completion once | Retries on failure |
| CronJob | Run a Job on a schedule | Standard cron syntax |

**Deployments in detail**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web          # must match the template labels
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # extra Pods allowed during update
      maxUnavailable: 0  # Pods that may be down during update
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.26
```

The `selector` must match the Pod template labels, or the Deployment is rejected. When you change the template (for example the image), the Deployment creates a new ReplicaSet and moves Pods over a few at a time. Old ReplicaSets stay (scaled to 0) so you can roll back.

```bash
k scale deployment web --replicas=5
k set image deployment/web web=nginx:1.27
k rollout status deployment/web
k rollout history deployment/web
k rollout undo deployment/web            # back one version
k rollout undo deployment/web --to-revision=1
k rollout restart deployment/web
```

**Jobs and CronJobs**

```bash
k create job once --image=busybox -- sh -c 'echo done'
k create cronjob tick --image=busybox --schedule='*/1 * * * *' -- date
```

Important Job fields: `completions` (how many successful Pods), `parallelism` (how many at once), `backoffLimit` (retries before failure) and `ttlSecondsAfterFinished` (auto clean-up).

**StatefulSets and DaemonSets**

A StatefulSet needs a headless Service (`clusterIP: None`) so each Pod gets its own DNS name like `db-0.db`. Its `volumeClaimTemplates` give each Pod its own disk. A DaemonSet is a Deployment-like YAML with `kind: DaemonSet` and no `replicas`; you can generate one by creating a Deployment with `$do` and editing the kind.

**Scenarios**

1. **Deploy and scale.** Task: create a Deployment `web` with image `nginx:1.26` and 3 replicas, then scale to 5. Check: `k get deploy web` shows `5/5`.
2. **Rolling update.** Task: update to `nginx:1.27` and watch the rollout. Check: `k rollout history deployment/web` shows 2 revisions and all Pods use the new image.
3. **Bad update and rollback.** Task: update the image to `nginx:nope`, observe that old Pods keep serving, then roll back. Check: all Pods `Running` on the old image.
4. **Zero-downtime settings.** Task: set `maxUnavailable: 0` and `maxSurge: 2`, then update the image and confirm the number of ready Pods never drops below the replica count. Hint: `k get pods -w` in a second terminal.
5. **Self-healing.** Task: delete 2 Pods of the Deployment at once and measure how long until all replicas are ready again. Check: you can explain which controller made the new Pods.
6. **Job with retries.** Task: create a Job that runs `sh -c 'exit 1'` with `backoffLimit: 2` and watch it fail. Then create one that needs 3 completions with parallelism 2. Check: `k get job` shows `3/3`.
7. **CronJob.** Task: create a CronJob that prints the date every minute, keeps only 2 finished Jobs, and then suspend it. Hint: `successfulJobsHistoryLimit`, `spec.suspend`. Check: no new Jobs appear after suspending.
8. **DaemonSet.** Task: run a DaemonSet of `busybox sleep 3600` and confirm it has one Pod per worker node (and why it may not run on the control plane). Check: `k get ds` shows `DESIRED` equal to `READY`. Hint: control-plane nodes are tainted.
9. **StatefulSet.** Task: create a StatefulSet `db` with 3 replicas of `nginx`, a headless Service and 1 Gi PVC per Pod. Delete `db-1` and confirm it returns with the same name and the same volume. Check: `k get pvc` shows 3 claims, bound.

---

[Previous](../02-kubectl-and-pods/README.md) | [Course index](../README.md) | [Next](../04-configuration/README.md)
