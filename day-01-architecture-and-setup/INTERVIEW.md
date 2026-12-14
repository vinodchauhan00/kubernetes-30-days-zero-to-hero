# Day 01 Interview Questions (Senior Level)

## Q1. Walk me through what happens after `kubectl create deployment`.

**Answer:**
1. `kubectl` sends the request to the **API Server**, which authenticates and validates it.
2. The API Server saves the desired state (for example, 3 replicas) in **etcd**.
3. The **Controller Manager** notices that the desired state differs from the actual state and creates the Pod objects.
4. The **Scheduler** decides which node each Pod should run on.
5. The **Kubelet** on that node starts the container through the container runtime (containerd).
6. The Controller Manager keeps comparing desired state vs actual state and fixes any gap.

**Key point:** the Controller Manager never starts containers. It only creates objects and watches. The Kubelet does the actual work on the node.

## Q2. A container keeps crashing, and separately a node goes down. Who handles each?

**Short answer:** Container crash: the Kubelet restarts it on the same node. Node failure: the Controller Manager creates replacement Pods and the Scheduler places them on healthy nodes.

**Follow-up:** Does Kubernetes replace Pods immediately when a node dies?
No. It waits (about 5 minutes by default) before evicting Pods, in case the node comes back.

**Real example:** `CrashLoopBackOff` is the Kubelet repeatedly restarting a crashing container.

## Q3. What is desired state vs actual state?

**Short answer:** Desired state is what I declare in YAML (for example 3 replicas). Actual state is what is running now. Controllers continuously compare the two and fix any gap. That is why Kubernetes is self-healing.

## Q4. Why is etcd the most critical component? How do you protect it?

**Short answer:** etcd stores all cluster state. If it is lost, the cluster loses its memory.

**Protection:** regular snapshots (`etcdctl snapshot save`), 3 or 5 etcd members for high availability, restricted access, encryption at rest for Secrets.

## Q5. `kubectl get pods` returns "connection refused". How do you diagnose it?

**Answer:**
1. Check which cluster kubectl is using: `kubectl config current-context`
2. Check whether that cluster is running: `kubectl cluster-info`, or `docker ps` for Docker-based clusters
3. If it is the wrong cluster, switch to the correct one: `kubectl config use-context <name>`

**Reasoning:** "Connection refused" means the request never reached the API Server. The Scheduler and Controller Manager are not involved at all. The usual causes are the wrong context, a stopped cluster, or a wrong port in the kubeconfig.

## Real incident from my lab

kubectl was pointing to a stopped Minikube cluster, while my running cluster was `docker-desktop`. Every command failed with `connection refused 127.0.0.1:63097`. I found it with `kubectl config get-contexts`, deleted the old cluster with `minikube delete --all`, and switched with `kubectl config use-context docker-desktop`.