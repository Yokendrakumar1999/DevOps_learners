The focus here is **cluster understanding + kubectl mastery** in **Kubernetes**.

---

# Month 5 — Kubernetes

# Days 1–5 — Kubernetes Architecture + kubectl

Goal:

Students must clearly understand:

* how a Kubernetes cluster works
* what the control plane does
* what worker nodes do
* how to interact with clusters using **kubectl**

Tools used:

* Kubernetes
* kubectl
* Minikube

---

# Day 1 — Kubernetes Fundamentals

Before touching commands, students must understand **why Kubernetes exists**.

### Problem with containers alone

Using **Docker**:

```
docker run container1
docker run container2
docker run container3
```

Problems:

* containers crash
* manual scaling
* networking complexity
* deployments difficult

When you have **100+ containers**, manual management becomes impossible.

---

### Kubernetes solution

Kubernetes manages containers automatically.

Example desired state:

```
Application: nginx
Replicas: 3
```

Kubernetes ensures **3 containers always run**.

If one container crashes:

```
Kubernetes automatically creates a new one
```

This concept is called **desired state management**.

---

# Day 2 — Kubernetes Architecture

A Kubernetes cluster has **two main parts**.

```
Control Plane (Master)
       |
       |
Worker Nodes
```

---

## Control Plane Components

### API Server

Main entry point for the cluster.

All commands go through:

```
kubectl → API Server → Cluster
```

---

### Scheduler

Decides **which node runs a container**.

Example:

```
Pod request → Scheduler chooses best node
```

---

### Controller Manager

Ensures desired state.

Example:

```
replicas: 3
```

If only 2 pods running → controller creates another.

---

### etcd

Cluster database.

Stores:

* cluster state
* configuration
* resource information

---

# Day 3 — Install Local Kubernetes Cluster

Students should run Kubernetes locally using **Minikube**.

---

## Install kubectl

Download:

```
curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.28.0/bin/linux/amd64/kubectl
```

Install:

```
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

Check version:

```
kubectl version --client
```

---

## Install Minikube

Download:

```
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

Install:

```
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

Start cluster:

```
minikube start
```

---

## Verify cluster

Check nodes:

```
kubectl get nodes
```

Expected output:

```
NAME       STATUS   ROLES
minikube   Ready    control-plane
```

Cluster is ready.

---

# Day 4 — Basic kubectl Commands

`kubectl` is the **primary Kubernetes command-line tool**.

Students must become comfortable with it.

---

## Check cluster info

```
kubectl cluster-info
```

---

## View nodes

```
kubectl get nodes
```

---

## View pods

```
kubectl get pods
```

---

## View all resources

```
kubectl get all
```

---

## Describe resource

```
kubectl describe node minikube
```

This shows:

* node capacity
* pods running
* system details

---

# Day 5 — Understanding Kubernetes System Pods

Kubernetes itself runs inside containers.

Check system pods.

```
kubectl get pods -n kube-system
```

Example output:

```
coredns
kube-apiserver
kube-controller-manager
kube-scheduler
```

---

### Important System Components

**CoreDNS**

Handles DNS inside cluster.

Pods use it to communicate.

---

**kube-proxy**

Handles networking rules between pods.

---

**kube-scheduler**

Schedules workloads.

---

## Inspect System Pods

Example:

```
kubectl describe pod kube-apiserver-minikube -n kube-system
```

Students should observe:

* container image
* restart count
* logs
* events

---

# Practical Lab (Days 1–5)

Students must complete these tasks.

### Task 1

Start cluster.

```
minikube start
```

---

### Task 2

List nodes.

```
kubectl get nodes
```

---

### Task 3

List system pods.

```
kubectl get pods -n kube-system
```

---

### Task 4

Describe node.

```
kubectl describe node minikube
```

---

### Task 5

Stop cluster.

```
minikube stop
```

---

# End of Day 5 — Students Must Be Able To Explain

They should clearly answer:

1. What problem Kubernetes solves
2. What the control plane does
3. What worker nodes do
4. What etcd stores
5. What kubectl is used for

If a student cannot explain these fundamentals, they **don’t understand Kubernetes yet**.

---
