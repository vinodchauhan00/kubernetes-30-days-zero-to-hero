\# Day 01 Interview Questions (Senior Level)



\## Q1. Walk me through what happens after `kubectl create deployment`.

\*\*Answer:\*\* \_To be added after practice.\_



\## Q2. A container keeps crashing, and separately a node goes down. Who handles each?

\*\*Short answer:\*\* Container crash: Kubelet restarts it on the same node. Node failure: Controller Manager creates replacement Pods and the Scheduler places them on healthy nodes.



\*\*Follow-up:\*\* Does Kubernetes replace Pods immediately when a node dies?

No. It waits (about 5 minutes by default) before evicting Pods, in case the node comes back.



\*\*Real example:\*\* `CrashLoopBackOff` is the Kubelet repeatedly restarting a crashing container.



\## Q3. What is desired state vs actual state?

\*\*Short answer:\*\* Desired state is what I declare in YAML (for example 3 replicas). Actual state is what is running now. Controllers continuously compare the two and fix any gap. That is why Kubernetes is self-healing.



\## Q4. Why is etcd the most critical component? How do you protect it?

\*\*Short answer:\*\* etcd stores all cluster state. If it is lost, the cluster loses its memory.



\*\*Protection:\*\* regular snapshots (`etcdctl snapshot save`), 3 or 5 etcd members for high availability, restricted access, encryption at rest for Secrets.



\## Q5. `kubectl get pods` returns "connection refused". How do you diagnose it?

\*\*Answer:\*\* \_To be added after practice.\_



\## Real incident from my lab

kubectl pointed to a deleted Minikube context while my real cluster was `docker-desktop`. Fixed with `kubectl config get-contexts` and `kubectl config use-context`.

