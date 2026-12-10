# Part 5: Scheduling

The scheduler picks a node for every new Pod in two steps: it filters out nodes that cannot run the Pod (not enough CPU, wrong labels, taints), then it scores the rest and takes the best. You steer it with five tools.

| Tool | Meaning | Use it to |
| --- | --- | --- |
| `nodeName` | Skip the scheduler and run on exactly this node | Rare; debugging |
| `nodeSelector` | Node must have this label | Simple placement (`disk=ssd`) |
| Node affinity | Selector with `required` or `preferred` rules and operators | Flexible placement |
| Pod affinity / anti-affinity | Run near (or away from) other Pods | Spread replicas across nodes |
| Taints and tolerations | A taint repels Pods; a toleration lets a Pod ignore it | Reserve nodes (GPU, control plane) |

```bash
k label node lab-worker disk=ssd
k taint node lab-worker2 team=data:NoSchedule
k taint node lab-worker2 team=data:NoSchedule-     # trailing dash removes it
```

Taint effects: `NoSchedule` (new Pods stay away), `PreferNoSchedule` (try to stay away) and `NoExecute` (also evicts running Pods).

```yaml
spec:
  nodeSelector:
    disk: ssd
  tolerations:
  - key: team
    operator: Equal
    value: data
    effect: NoSchedule
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app: web }
        topologyKey: kubernetes.io/hostname
```

The anti-affinity above forces each `web` Pod onto a different node. A toleration allows a Pod onto a tainted node; it does not force it there. To force it, combine a toleration with a `nodeSelector`.

**Other things the scheduler respects**

- `topologySpreadConstraints` spread Pods evenly over zones or nodes.
- PriorityClasses let important Pods push out less important ones.
- Static Pods are YAML files in `/etc/kubernetes/manifests` on a node; the kubelet runs them without the API server. The control plane itself runs this way on kubeadm clusters.

**Scenarios**

1. **Selector.** Task: label one worker `disk=ssd` and run a Pod that only goes there. Check: `k get pod -o wide` shows that node.
2. **Impossible selector.** Task: ask for a label no node has and read the `Pending` reason. Check: `0/3 nodes are available: ... didn't match Pod's node affinity/selector`.
3. **Taint a node.** Task: taint a worker with `env=prod:NoSchedule`, create a Deployment of 4 Pods, and see which nodes get them. Then add a toleration to one Pod spec. Check: only the tolerating Pod can land on the tainted node.
4. **NoExecute.** Task: add a `NoExecute` taint to a node that already runs Pods and watch them leave. Check: Pods are rescheduled elsewhere.
5. **Spread replicas.** Task: create a Deployment with 2 replicas and required Pod anti-affinity on hostname. Scale to 3. Check: with 2 workers the third Pod stays `Pending`; explain why.
6. **Preferred affinity.** Task: change the rule to `preferredDuringScheduling...` and observe that the third Pod now schedules. Check: all 3 Pods are `Running`.
7. **Static Pod.** Task: put a Pod manifest in `/etc/kubernetes/manifests` on a worker node (use `docker exec` on the kind node) and see it appear. Delete the file and see it vanish. Check: `k get pods` shows a Pod named `NAME-nodename`.
8. **Cordon and drain.** Task: run `k cordon` on a worker, then `k drain --ignore-daemonsets --delete-emptydir-data` on it, and watch Pods move. Then `k uncordon`. Check: node shows `SchedulingDisabled`, then `Ready` again.
9. **Manual schedule.** Task: stop the scheduler by moving its manifest out of the manifests folder, create a Pod and see it stay `Pending`. Fix it by setting `nodeName` yourself, then restore the scheduler. Check: Pod runs without the scheduler.

---

[Previous](../04-configuration/README.md) | [Course index](../README.md) | [Next](../06-services-and-networking/README.md)
