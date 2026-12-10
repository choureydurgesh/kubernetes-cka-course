# Part 9: Cluster administration with kubeadm, etcd and upgrades

Cloud services such as EKS and AKS hide the control plane. The CKA exam does not: you must build, back up, upgrade and repair a cluster yourself. For this part use 2–3 virtual machines (for example Multipass, Vagrant or free cloud credits), because kind cannot practise upgrades. Give each VM 2 CPUs and 2 GB RAM, running Ubuntu.

**Building a cluster with kubeadm**

1. On every node: disable swap, load the `overlay` and `br_netfilter` kernel modules, set `net.ipv4.ip_forward=1`, and install containerd (with the systemd cgroup driver), `kubeadm`, `kubelet` and `kubectl`.
2. On the control-plane node: `sudo kubeadm init --pod-network-cidr=10.244.0.0/16`. Copy the printed `kubeadm join ...` line.
3. Copy `/etc/kubernetes/admin.conf` to `~/.kube/config` so `kubectl` works.
4. Install a CNI plugin (Calico, Flannel or Cilium). Until you do, nodes stay `NotReady` and CoreDNS stays `Pending`.
5. Run the join command on each worker. If you lost it: `kubeadm token create --print-join-command`.

Follow the [official kubeadm guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/), because exact package steps change with each release; you are allowed to open it in the exam.

**Where things live on a control-plane node**

| Path | Content |
| --- | --- |
| `/etc/kubernetes/manifests/` | Static Pod files for the API server, etcd, scheduler and controller-manager |
| `/etc/kubernetes/pki/` | Certificates and keys |
| `/etc/kubernetes/admin.conf` | Admin kubeconfig |
| `/var/lib/kubelet/config.yaml` | Kubelet settings |
| `/var/lib/etcd` | etcd data |

**etcd backup and restore**

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save /opt/backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

sudo etcdutl snapshot restore /opt/backup.db --data-dir=/var/lib/etcd-restored
# then edit /etc/kubernetes/manifests/etcd.yaml: change the hostPath for etcd-data to /var/lib/etcd-restored
```

The certificate paths are in the etcd manifest (`grep -E 'cert|key|cacert' /etc/kubernetes/manifests/etcd.yaml`); read them from there instead of memorising them. After you edit the manifest the kubelet restarts etcd on its own.

**Upgrading a cluster**

You upgrade one minor version at a time (1.34 to 1.35, never 1.34 to 1.36), control plane first, then workers.

1. Control plane: update the `kubeadm` package, run `kubeadm upgrade plan`, then `kubeadm upgrade apply v1.X.Y`.
2. For each node, one at a time: `k drain NODE --ignore-daemonsets`, upgrade `kubelet` and `kubectl` packages, `sudo systemctl daemon-reload && sudo systemctl restart kubelet`, then `k uncordon NODE`.
3. On workers, run `kubeadm upgrade node` before upgrading the kubelet.

Also know: `kubeadm certs renew all` renews certificates, and `journalctl -u kubelet` shows kubelet logs when a node is `NotReady`.

**Scenarios**

1. **Build it.** Task: build a 1 control-plane, 2 worker cluster from bare VMs using only the official docs. Check: `k get nodes` shows 3 `Ready` nodes and `k get pods -A` is healthy.
2. **Join later.** Task: add a third worker an hour after `init` using a fresh join token. Check: new node appears `Ready`.
3. **Backup.** Task: take an etcd snapshot, create a namespace `after-backup`, then restore the snapshot. Check: after the restore, `after-backup` is gone.
4. **Verify a snapshot.** Task: inspect your snapshot with `etcdutl snapshot status /opt/backup.db -w table`. Check: you see a revision and total key count.
5. **Upgrade.** Task: install one minor version below the latest, then upgrade the whole cluster to the next one with the steps above. Check: `k get nodes` shows the new version on all nodes and your workloads kept running.
6. **Static Pod.** Task: add a static Pod manifest on the control plane and then remove it. Check: it appears and disappears without using `kubectl`.
7. **Certificates.** Task: run `kubeadm certs check-expiration`, renew all certificates, and restart the control-plane static Pods. Check: new expiry dates, `kubectl` still works.
8. **Node maintenance.** Task: drain a worker, reboot it, and uncordon it while a 3-replica Deployment keeps serving. Check: no Deployment downtime.
9. **Remove a node.** Task: drain and delete a worker with `k delete node`, then run `kubeadm reset` on it. Check: it no longer appears in `k get nodes`.

---

[Previous](../08-security-and-rbac/README.md) | [Course index](../README.md) | [Next](../10-troubleshooting/README.md)
