# Part 0: How this course works and your free lab

You will learn Kubernetes in 12 parts, from "what is a container" to cluster repair, and every part ends with scenarios you type out yourself. Plan about 8–10 hours a week; the whole course takes 8–10 weeks, and it follows the CKA exam topics.

**The learning loop for every part**

1. Read the lesson (20–30 minutes).
2. Type every command yourself. Do not copy and paste, because the exam rewards fast typing.
3. Do the scenarios without looking at the hints. Look at a hint only after 5 minutes of being stuck.
4. Break something on purpose, then fix it. Troubleshooting is 30% of the CKA.

**Free lab setup (30 minutes)**

You need a laptop or VM with 8 GB RAM and Docker. We use [kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker), which runs a real multi-node cluster as containers.

1. Install Docker, `kubectl` and `kind` (Linux, macOS and Windows with WSL2 all work).
2. Save this as `kind-3node.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

3. Create the cluster and check it:

```bash
kind create cluster --name lab --config kind-3node.yaml
kubectl get nodes
```

You should see three nodes with status `Ready`. If you break the cluster, delete it with `kind delete cluster --name lab` and create it again in about a minute.

**Shell setup (the same as exam day)**

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"
```

Add these lines to `~/.bashrc`. With them, `k run web --image=nginx $do > web.yaml` writes a YAML file for you instead of typing it from memory. Also set vim for YAML: create `~/.vimrc` with `set expandtab tabstop=2 shiftwidth=2`.

**Free tools that go with this course**

- [Killercoda](https://killercoda.com/) for extra CKA scenarios in the browser.
- [kubernetes.io/docs](https://kubernetes.io/docs/) is the only website allowed in the exam. Practise searching it, for example for "pod probes" or "network policy".
- `kubectl explain pod.spec.containers` shows fields without leaving the terminal.

**Scenario format**

Each scenario has a task and a check. Some also have a hint. The check is a command whose output tells you if you succeeded. There are no answer keys to copy from; if you are stuck for over 10 minutes, read the matching lesson again.

---

[Course index](../README.md) | [Next](../01-core-concepts/README.md)
