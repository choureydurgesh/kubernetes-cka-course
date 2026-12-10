# Part 4: Configuration, probes and resources

Apps need settings, passwords and health checks. Kubernetes keeps these outside the image so the same image runs in dev and prod.

**ConfigMaps and Secrets**

A ConfigMap holds non-secret settings; a Secret holds passwords and tokens. Secrets are only base64-encoded, not encrypted, unless you turn on encryption at rest, and anyone who can read the Secret can decode it. Treat them as sensitive and restrict access with RBAC (Part 8).

```bash
k create configmap app-config --from-literal=MODE=prod --from-file=app.properties
k create secret generic db-pass --from-literal=password='S3cret!'
```

There are two ways to use them in a Pod:

```yaml
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","sleep 3600"]
    env:
    - name: MODE
      valueFrom:
        configMapKeyRef: { name: app-config, key: MODE }
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef: { name: db-pass, key: password }
    volumeMounts:
    - name: cfg
      mountPath: /etc/app
  volumes:
  - name: cfg
    configMap:
      name: app-config
```

Environment variables are read once at start. Files mounted from a ConfigMap update in the running Pod after a short delay.

**Resource requests and limits**

```yaml
    resources:
      requests: { cpu: 100m, memory: 128Mi }   # what the scheduler reserves
      limits:   { cpu: 500m, memory: 256Mi }   # the hard ceiling
```

The scheduler uses `requests` to choose a node. A container that uses more memory than its limit is killed (`OOMKilled`); one that uses more CPU than its limit is slowed down. `100m` means 0.1 of a CPU core. A LimitRange sets defaults per namespace, and a ResourceQuota caps the namespace total.

**Probes**

| Probe | Question | If it fails |
| --- | --- | --- |
| `startupProbe` | Has the app finished starting? | Container restarted; other probes wait |
| `livenessProbe` | Is it stuck? | Container restarted |
| `readinessProbe` | Can it take traffic? | Pod removed from Service endpoints, not restarted |

```yaml
    readinessProbe:
      httpGet: { path: /, port: 80 }
      initialDelaySeconds: 3
      periodSeconds: 5
    livenessProbe:
      tcpSocket: { port: 80 }
      periodSeconds: 10
```

**Scenarios**

1. **ConfigMap as variables.** Task: create a ConfigMap with `COLOR=blue` and inject it as an environment variable into a Pod. Check: `k exec POD -- env | grep COLOR`.
2. **ConfigMap as a file.** Task: create a ConfigMap from a local file `app.conf` and mount it at `/etc/app/app.conf`. Check: `k exec POD -- cat /etc/app/app.conf`. Then change the ConfigMap and see how long the file takes to update.
3. **Secret.** Task: create a Secret with a password, mount it read-only at `/secrets`, and decode the stored value with `base64 -d`. Check: you see the original text. Say why this is not encryption.
4. **Missing reference.** Task: create a Pod that references a Secret that does not exist. Find the exact status and the Event message. Check: `CreateContainerConfigError`. Fix by creating the Secret.
5. **OOM.** Task: run a container with a 20 Mi memory limit that allocates more (for example the `polinux/stress` image with `--vm-bytes 50M`). Find `OOMKilled` in `describe`. Check: `Last State: Terminated, Reason: OOMKilled`.
6. **Unschedulable request.** Task: create a Pod that requests 100 CPUs. Explain the `Pending` reason from the Events. Check: `0/3 nodes are available: Insufficient cpu`.
7. **Readiness.** Task: add a readiness probe to a Pod that checks for a file `/tmp/ready`, start it without the file, and confirm it is `0/1 Ready`. Then create the file with `exec`. Check: `1/1 Ready` without a restart.
8. **Liveness restart.** Task: make a liveness probe that fails after 30 seconds and watch the restart counter climb. Check: `RESTARTS` increases and `describe` shows `Liveness probe failed`.
9. **Quota.** Task: create namespace `capped` with a ResourceQuota of 2 Pods, then try to create 3. Check: the third is rejected with `exceeded quota`.

---

[Previous](../03-workloads/README.md) | [Course index](../README.md) | [Next](../05-scheduling/README.md)
