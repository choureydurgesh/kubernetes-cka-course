# Part 10: Troubleshooting break-and-fix scenarios

Troubleshooting is 30% of the CKA, the largest share, and it is the skill employers pay for. Work from the outside in: user symptom, then Service, then Pod, then container, then node, then control plane.

**The method**

1. `k get pods -A` and `k get nodes`: what is not healthy?
2. `k describe` the broken object and read the **Events** at the bottom.
3. `k logs POD` and `k logs POD --previous` for crashes.
4. `k get events -A --sort-by=.lastTimestamp` for the cluster-wide story.
5. Node-level: `systemctl status kubelet`, `journalctl -u kubelet -n 50`, `crictl ps`.
6. Control plane: look at the static Pod manifests and the logs under `/var/log/pods` or `crictl logs`.

**Symptom to first check**

| Symptom | Look at first |
| --- | --- |
| Pod `Pending` | `describe pod` Events: resources, taints, selectors, PVC |
| `ImagePullBackOff` | Image name and tag, registry credentials |
| `CrashLoopBackOff` | `logs --previous`, command and args, missing config, probes |
| Service gives no response | `k get endpoints`, selector labels, port vs targetPort, readiness |
| Node `NotReady` | kubelet status and logs, container runtime, disk and memory, CNI |
| `kubectl` hangs or is refused | API server Pod, kubeconfig server address, certificates |
| New Pods never get scheduled | Is the scheduler running? Control-plane static Pods |
| Deployments do not create Pods | Is the controller-manager running? |

**How to practise**

The best practice is a cluster someone else broke. If you have a friend or a study partner, swap clusters. Alone, break your lab on purpose, then close your eyes to what you did and diagnose it as if you saw it the first time. Reset with `kind delete cluster` when needed. In kind, get a node shell with `docker exec -it lab-control-plane bash` (or `lab-worker`).

**Application scenarios (cheap to run, do all of them)**

1. **Wrong image tag.** Deploy `nginx:1.99.99`. Find the cause from the Events and fix it.
2. **Crash on start.** Run `busybox` with `command: ["sh","-c","exit 1"]`. Show it in `CrashLoopBackOff`, read the restart count, then fix the command.
3. **Wrong port.** Create a Service with `targetPort: 8080` for an nginx that listens on 80. Find why `curl` times out. Fix it.
4. **Label typo.** A Deployment has the label `app=web`, a Service selects `app=wbe`. Find why there are no endpoints. Fix it.
5. **Missing ConfigMap key.** Reference a key that is not in the ConfigMap. Read the exact error and fix it.
6. **Readiness never passes.** A probe checks `/health` but the app only has `/`. Find why the Pod stays `0/1`, fix the probe path.
7. **Quota block.** A namespace quota of 1 CPU and a Deployment requesting 3 CPUs: find why the ReplicaSet shows 0 ready. Hint: `k describe rs` shows `exceeded quota`.
8. **Taint with no toleration.** Taint all workers, deploy an app, find why it is `Pending`, and fix it without removing the taint.
9. **Network policy lock-out.** Apply a deny-all ingress policy and then restore access for one Pod with the smallest possible extra policy.
10. **PVC stuck.** A Pod mounts a PVC that requests a non-existent StorageClass. Find and fix it.

**Node and control plane scenarios (the exam favourites)**

11. **Stopped kubelet.** On a worker, run `systemctl stop kubelet`. The node turns `NotReady` after about 40 seconds. Diagnose from the control plane, then fix on the node with `systemctl start kubelet` and `enable`.
12. **Broken kubelet config.** Corrupt the path to the CA file in `/var/lib/kubelet/config.yaml`, restart the kubelet and use `journalctl -u kubelet` to find the line. Fix and restart.
13. **Wrong API server flag.** On a kubeadm cluster, change a flag in `/etc/kubernetes/manifests/kube-apiserver.yaml` (for example a bad etcd address). `kubectl` stops working. Use `crictl ps -a` and `crictl logs` to find the cause. Fix the manifest and wait for the Pod to return.
14. **Scheduler down.** Move `kube-scheduler.yaml` out of the manifests folder. New Pods stay `Pending` with no events. Find that the scheduler is missing. Put it back.
15. **Controller-manager down.** Move its manifest away and observe that a new Deployment creates a ReplicaSet and no Pods, or that scaling does nothing. Restore it.
16. **Wrong kubeconfig.** Change the server address in `~/.kube/config` to a wrong port, read the error, and fix it from `admin.conf`.
17. **etcd trouble.** Change the data directory in the etcd manifest to a wrong path. Find why the API server is unreachable (it cannot reach etcd) and restore it.
18. **CNI missing.** Create a cluster without a CNI plugin (kind has `disableDefaultCNI: true`). Observe `NotReady` nodes and `Pending` CoreDNS. Install a CNI and see everything recover.
19. **Disk pressure.** On a node, fill a temporary folder until the kubelet reports `DiskPressure` (use a small VM disk), then clean up and watch Pods get evicted and the taint disappear.
20. **Expired certificates.** On a VM cluster, set the date forward (or inspect with `kubeadm certs check-expiration`) and practise `kubeadm certs renew all`.

**Scoring yourself**

For each scenario, write down the time you needed. A strong CKA candidate fixes application issues in under 5 minutes and node issues in under 8. Repeat any scenario that took twice as long until it does not.

---

[Previous](../09-cluster-admin/README.md) | [Course index](../README.md) | [Next](../11-advanced/README.md)
