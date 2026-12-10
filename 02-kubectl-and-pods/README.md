# Part 2: kubectl and Pods

You will spend most of your Kubernetes life in `kubectl`, so learn its few verbs well. Two styles exist: imperative (a command that does one thing) and declarative (a YAML file you apply). The exam rewards imperative commands for speed; real work uses declarative files in Git.

**The verbs you will use daily**

| Command | What it does |
| --- | --- |
| `k get pods -o wide` | List objects; `-o wide` adds node and IP; `-o yaml` shows everything |
| `k describe pod web` | Human-readable details plus the Events at the bottom (read these first when something fails) |
| `k run web --image=nginx` | Create one Pod |
| `k create deployment ...` / `k expose ...` | Create common objects without YAML |
| `k apply -f file.yaml` | Create or update from a file |
| `k delete pod web` | Delete an object |
| `k logs web` / `k logs web -c side --previous` | Container output; `--previous` shows the last crashed run |
| `k exec -it web -- sh` | Open a shell inside a container |
| `k port-forward pod/web 8080:80` | Reach a Pod from your laptop |
| `k edit pod web` / `k label ...` / `k annotate ...` | Change an object in place |
| `k get pods -A` / `-n lab1` | All namespaces / one namespace |
| `k config set-context --current --namespace=lab1` | Change your default namespace |

**Generate YAML instead of typing it**

```bash
k run web --image=nginx:1.27 --port=80 --dry-run=client -o yaml > web.yaml
```

Edit the file, then `k apply -f web.yaml`. This is the most useful exam habit.

**Pod lifecycle**

A Pod moves through phases: `Pending` (accepted, waiting for a node or for images), `Running`, `Succeeded` or `Failed` (for Pods that finish), and `Unknown`. A container inside can be `Waiting`, `Running` or `Terminated`. Common status words and their usual causes:

| Status | Usual cause |
| --- | --- |
| `Pending` | No node fits (resources, taints, node selector) or a volume is not ready |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag, or a private registry without credentials |
| `CrashLoopBackOff` | The container starts and exits again and again; read `k logs --previous` |
| `CreateContainerConfigError` | A referenced ConfigMap or Secret does not exist |
| `Completed` | The container finished successfully (normal for Jobs) |

**A fuller Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  labels:
    app: app
spec:
  restartPolicy: Always          # Always, OnFailure or Never
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo hello; sleep 3600"]
    env:
    - name: GREETING
      value: "hi"
  - name: sidecar
    image: busybox:1.36
    command: ["sh", "-c", "sleep 3600"]
```

Both containers share the Pod's IP address and can reach each other on `localhost`. An init container (under `initContainers`) runs to completion before the main containers start; use it for setup work.

**Scenarios**

1. **First Pod.** Task: run an nginx Pod named `web` with the label `tier=front`. Check: `k get pods -l tier=front` lists it as `Running`.
2. **Generate and edit.** Task: generate YAML for a Pod running `busybox` with the command `sleep 3600`, save it as `sleeper.yaml`, add the environment variable `MODE=test`, then apply it. Check: `k exec sleeper -- env | grep MODE` prints the value.
3. **Read the logs.** Task: create a Pod that prints "ready" every 5 seconds, then show only its last 3 log lines. Hint: look at `k logs --help`. Check: you see exactly 3 lines.
4. **Reach it.** Task: forward local port 8080 to the `web` Pod's port 80 and fetch the page with `curl`. Check: you get the nginx welcome page.
5. **Fix a broken image.** Task: create a Pod with the image `nginx:9.99.99` and find out why it is not running, using only `describe`. Fix it without deleting the Pod. Hint: `k set image` or `k edit`. Check: Pod is `Running`.
6. **Two containers.** Task: build one Pod with an `nginx` container and a `busybox` sidecar that writes the date to a file every 10 seconds into a shared `emptyDir` volume. Check: reading the file from the nginx container shows dates.
7. **Init container.** Task: add an init container that waits 15 seconds before the main container starts. Check: the Pod shows `Init:0/1` first, then `Running`.
8. **Namespaces.** Task: create namespaces `dev` and `prod`, run one Pod in each with the same name, and list all Pods in all namespaces. Check: both appear, and `k get pods -n dev` shows only one.
9. **Delete fast.** Task: delete a Pod immediately without the 30-second grace period. Hint: look at `--grace-period` and `--force`. Check: the Pod disappears at once.

---

[Previous](../01-core-concepts/README.md) | [Course index](../README.md) | [Next](../03-workloads/README.md)
