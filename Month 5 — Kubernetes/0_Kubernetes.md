# Month 5 — Kubernetes (Production-Level Foundations)

Main goal:

Students should learn how to **deploy, scale, troubleshoot, and operate containerized workloads** in Kubernetes.

Key ecosystem tools they’ll touch:

- entity["software","Kubernetes"]  
- entity["software","Helm"]  
- entity["software","Prometheus"]  
- entity["software","Grafana"]  
- entity["software","Docker"]  

---

# Days 1–5 — Kubernetes Architecture

Students must understand **how Kubernetes works internally**.

## Topics

Core components

Control plane:

- API Server
- Scheduler
- Controller Manager
- etcd

Worker node:

- kubelet
- container runtime
- kube-proxy

---

## Commands to practice

Check cluster

```
kubectl cluster-info
```

Check nodes

```
kubectl get nodes
```

Check system pods

```
kubectl get pods -n kube-system
```

Describe node

```
kubectl describe node
```

---

## Practical exercise

Students must:

1. Install **entity["software","Minikube"]**
2. Start cluster
3. Inspect cluster components
4. Identify control-plane services

---

# Days 6–10 — Pods, Labels, and Selectors

Pods alone are useless without labels.

Labels allow Kubernetes to **organize workloads**.

---

## Pod Example

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: web
spec:
  containers:
  - name: nginx
    image: nginx
```

---

## Useful commands

Get pods

```
kubectl get pods
```

Filter by label

```
kubectl get pods -l app=web
```

Describe pod

```
kubectl describe pod nginx-pod
```

Logs

```
kubectl logs nginx-pod
```

Exec into container

```
kubectl exec -it nginx-pod -- /bin/bash
```

---

## Exercise

Students must:

- deploy nginx pod  
- inspect logs  
- exec into container  

If they cannot debug containers, they **cannot operate Kubernetes**.

---

# Days 11–15 — Deployments and ReplicaSets

Pods die.

Deployments ensure **containers stay alive**.

---

## Deployment Example

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
      - name: nginx
        image: nginx
```

---

## Key commands

Check deployments

```
kubectl get deployments
```

Check replicasets

```
kubectl get rs
```

Scale application

```
kubectl scale deployment web-deployment --replicas=5
```

---

## Exercise

Students must:

- deploy app
- scale replicas
- verify pods increase

---

# Days 16–20 — Services and Networking

Pods are ephemeral.

Services provide **stable networking**.

Service types:

| Type | Purpose |
|-----|-----|
| ClusterIP | internal communication |
| NodePort | external access |
| LoadBalancer | cloud load balancer |

---

## Example Service

```
apiVersion: v1
kind: Service
metadata:
  name: web-service

spec:
  type: NodePort

  selector:
    app: web

  ports:
  - port: 80
    targetPort: 80
```

---

## Commands

Check services

```
kubectl get svc
```

Describe service

```
kubectl describe svc web-service
```

---

## Exercise

Students must:

1. deploy nginx
2. create service
3. access app in browser

---

# Days 21–25 — ConfigMaps and Secrets

Applications require configuration.

Never hardcode configuration inside containers.

---

## ConfigMap Example

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config

data:
  APP_ENV: production
```

---

## Secret Example

```
apiVersion: v1
kind: Secret
metadata:
  name: db-secret

type: Opaque

data:
  password: YWRtaW4=
```

(Base64 encoded)

---

## Commands

Create configmap

```
kubectl create configmap app-config --from-literal=env=prod
```

View secrets

```
kubectl get secrets
```

---

## Exercise

Students must:

- create configmap
- inject into container
- access via environment variable

---

# Days 26–28 — Helm (Kubernetes Package Manager)

Managing large Kubernetes apps manually is painful.

That’s why we use **entity["software","Helm"]**.

Helm = package manager for Kubernetes.

---

## Install Helm

```
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

## Add repo

```
helm repo add bitnami https://charts.bitnami.com/bitnami
```

---

## Install application

Example:

```
helm install my-nginx bitnami/nginx
```

Check release

```
helm list
```

---

# Day 29 — Rolling Updates and Rollbacks

Production systems must update **without downtime**.

Kubernetes supports **rolling deployments**.

---

Update image

```
kubectl set image deployment/web-deployment nginx=nginx:1.25
```

Check rollout

```
kubectl rollout status deployment/web-deployment
```

Rollback

```
kubectl rollout undo deployment/web-deployment
```

---

# Day 30 — Kubernetes Debugging

Most DevOps work is **debugging broken systems**.

Students must know these commands.

---

Check events

```
kubectl get events
```

Describe pod

```
kubectl describe pod
```

Check logs

```
kubectl logs pod-name
```

Exec inside container

```
kubectl exec -it pod-name -- sh
```

---

# End of Month 5 — Students Should Be Able To

They must be capable of:

- deploying containerized apps
- scaling workloads
- exposing services
- managing configuration
- performing rollbacks
- debugging failures

If they cannot **debug a broken pod**, they **do not actually understand Kubernetes**.

---

# End-of-Month Project

Students must deploy this system:

```
Docker App
   ↓
Kubernetes Deployment
   ↓
Service (NodePort)
   ↓
ConfigMap for configuration
   ↓
Helm chart for deployment
```

This simulates a **real microservice deployment**.

---

