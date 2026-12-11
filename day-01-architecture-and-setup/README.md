\# Day 01: Kubernetes Architecture and Local Setup



\## What is Kubernetes?

A container orchestrator. It handles self-healing, scaling and rolling updates automatically.



\## Architecture

```

&#x20;kubectl --> API Server <--> etcd

&#x20;                |

&#x20;       Scheduler + Controller Manager      (Control Plane)

&#x20;                |

&#x20;  Worker Node: kubelet + kube-proxy + container runtime + Pods

```



| Component | Role |

|---|---|

| API Server | Entry point for every request |

| etcd | Cluster state database |

| Scheduler | Decides which node runs a new Pod |

| Controller Manager | Reconciles desired state vs actual state |

| Kubelet | Node agent, restarts crashed containers |

| Kube-proxy | Service networking rules |

| Container Runtime | Runs containers (containerd) |



\## Key learning

\- Container crash: Kubelet restarts it on the same node.

\- Pod or Node lost: Controller Manager creates a replacement, Scheduler picks the node.

\- Desired State is the core idea of Kubernetes.



\## Practical done

\- Verified Windows 11, WSL2, Docker Desktop (`docker info`, `docker run hello-world`)

\- Cleaned old clusters: `minikube delete --all`, `kubectl delete deployment`, `kubectl config use-context`

\- Learned: `docker rm` on a Pod container is useless, Kubelet recreates it. Use `kubectl delete`.



\## Problem solved

`connection refused 127.0.0.1:63097`: kubectl pointed to a stopped Minikube context.

Fix: check `kubectl config get-contexts`, switch with `use-context`.



\## Commands practiced

`docker info`, `docker ps`, `kubectl get pods`, `kubectl get deployments`,

`kubectl delete`, `kubectl config current-context`, `kubectl config use-context`, `minikube delete --all`

