# Part 1: Core concepts and architecture

Kubernetes is a system that keeps your containers running the way you described, even when machines fail. You write down the state you want ("run 3 copies of this app"), and Kubernetes keeps comparing that wish to reality and fixing any difference. Everything else in this course builds on that one idea.

**Containers in one minute**

A container is a process packaged with its files and libraries, so it runs the same on any machine. An image is the read-only template; a container is a running copy of it. Docker builds and runs them, and Kubernetes runs them across many machines.

**The cluster**

A cluster is a set of machines called nodes. There are two kinds:

| Part | Where | Job |
| --- | --- | --- |
| kube-apiserver | Control plane | The front door. Every command and every component talks through it. |
| etcd | Control plane | The database that stores the whole cluster state. Back it up. |
| kube-scheduler | Control plane | Picks a node for each new Pod. |
| kube-controller-manager | Control plane | Runs the loops that make reality match your wishes (Deployments, Nodes, Jobs). |
| kubelet | Every node | The agent that starts and watches the containers on its node. |
| container runtime (containerd) | Every node | Actually runs the containers. |
| kube-proxy | Every node | Sets up the network rules that make Services work. |

```mermaid
flowchart TB
  subgraph CP[Control plane]
    SCH[kube-scheduler]
    CM[controller-manager]
    API[kube-apiserver]
    ETCD[(etcd)]
  end
  subgraph W1[Worker node 1]
    K1[kubelet] --- R1[containerd] --- P1[kube-proxy]
    PODS1[Your Pods and containers]
  end
  subgraph W2[Worker node 2]
    K2[kubelet] --- R2[containerd] --- P2[kube-proxy]
    PODS2[Your Pods and containers]
  end
  SCH --> API
  CM --> API
  API <--> ETCD
  K1 --> API
  K2 --> API
```

The API server sits in the middle: the scheduler, the controllers, etcd and each node's kubelet all talk to it and never to each other directly.

**Objects and the desired state**

You create objects by sending YAML to the API server. Every object has the same top-level shape:

```yaml
apiVersion: v1          # which API group and version
kind: Pod               # what type of object
metadata:               # name, namespace, labels
  name: web
  labels:
    app: web
spec:                   # what you WANT
  containers:
  - name: web
    image: nginx:1.27
```

The cluster adds a `status` section with what is true now. Controllers watch the difference between `spec` and `status` and act on it. This is called the reconciliation loop.

**Words you must know**

- **Pod**: the smallest unit you run. One or more containers that share a network address and storage.
- **Namespace**: a folder inside the cluster that groups objects and separates names, permissions and quotas.
- **Label and selector**: key-value tags on objects, and the queries that find them. Services and Deployments find Pods only through labels.
- **Node**: one machine, virtual or physical, that runs Pods.

**What happens when you run `kubectl create deployment web --image=nginx`**

1. `kubectl` sends the request to the API server, which checks who you are and what you may do, then stores the Deployment in etcd.
2. The Deployment controller sees it and creates a ReplicaSet, which creates a Pod object.
3. The scheduler sees a Pod with no node and picks one.
4. The kubelet on that node sees the Pod assigned to it and tells containerd to start the container.
5. The kubelet reports the status back to the API server.

Notice that no component calls another directly. They all watch the API server. Remember this, because it explains most troubleshooting: if the API server is down you cannot do anything, and if the scheduler is down Pods stay `Pending`.

**Scenarios**

1. **Explore the cluster.** Task: list all nodes with their IP addresses and the Kubernetes version of each. Check: `kubectl get nodes -o wide` shows 3 nodes.
2. **Find the control plane.** Task: list the Pods in the `kube-system` namespace and name the ones that make up the control plane. Hint: in kind they are static Pods named after the node. Check: you can name the API server, etcd, scheduler and controller-manager Pods.
3. **Read the API.** Task: use `kubectl explain` to find what fields `pod.spec.containers.resources` has, without opening a browser. Check: you find `limits` and `requests`.
4. **Create and delete a namespace.** Task: create the namespace `lab1`, run an nginx Pod in it, then delete the namespace and confirm the Pod is gone too. Check: `kubectl get pods -n lab1` says the namespace is not found.
5. **Watch reconciliation.** Task: create a Deployment with 2 replicas, then delete one Pod and watch (`kubectl get pods -w`) while Kubernetes replaces it. Check: there are 2 running Pods again within seconds.

---

[Previous](../00-setup/README.md) | [Course index](../README.md) | [Next](../02-kubectl-and-pods/README.md)
