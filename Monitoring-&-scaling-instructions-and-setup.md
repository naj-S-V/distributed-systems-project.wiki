# 📊 Monitoring & Scaling — Instructions and Setup

This page describes how monitoring and scaling are implemented in the project’s Kubernetes infrastructure.  
The setup focuses on **observability**, **real-time system metrics**, and **resource scaling** in a local Minikube cluster.

---

## 1. Overview

Monitoring and scaling are essential components of any modern distributed system.  
They allow us to observe **application performance**, detect **resource bottlenecks**, and scale pods or services accordingly.

For this project, we use:

| Tool | Purpose |
|------|----------|
| **Minikube Dashboard** | Real-time visualization of cluster resources |
| **Metrics Server** | Collects CPU & memory usage from pods and nodes |
| **Kubernetes Commands (`kubectl top`, `kubectl scale`)** | Manual and scripted scaling |
| *(Optional)* Grafana / Lens | External visualization tools for extended metrics |

---

## 2. Metrics Server Setup

The **Metrics Server** is required to gather CPU and memory usage from each pod and node in the cluster.  
It is lightweight and fully compatible with Minikube.

### ✅ Installation
Run the following command once inside your Minikube cluster:

```bash
minikube addons enable metrics-server
```

Verify that it’s running:
```bash
kubectl get deployment metrics-server -n kube-system
```

You should see:
```
NAME              READY   UP-TO-DATE   AVAILABLE   AGE
metrics-server    1/1     1            1           1m
```

---

## 3. Launching the Monitoring Dashboard

Minikube provides a built-in **Kubernetes Dashboard** with integrated metrics (once the Metrics Server is enabled).

### ▶️ Start the Dashboard
```bash
minikube dashboard
```

A browser tab will open with the dashboard.  
You can visualize:

- CPU / memory load per **node**, **pod**, or **namespace**
- Deployment replicas, status, and restarts
- Logs for specific pods
- Resource requests and limits (if configured)

The dashboard automatically refreshes and connects to the local cluster.

---

## 4. Monitoring via CLI

You can also monitor your system directly through the terminal.

### View node utilization:
```bash
kubectl top nodes
```

Example:
```
NAME        CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
minikube    450m         12%    1980Mi          45%
```

### View pod utilization:
```bash
kubectl top pods -A
```

Example:
```
NAMESPACE   NAME                             CPU(cores)   MEMORY(bytes)
dev         scalable-app-dev-6c9d9f75cf9d8   30m          110Mi
test        mongos-84b9b7dbd8-bc5k2          120m         450Mi
prod        scalable-app-prod-7cc6f97d8f6g   50m          140Mi
```

These metrics come directly from the Metrics Server and are updated in real time.

---

## 5. Scaling the Application

### 🧩 Manual Scaling

To manually scale the number of pods for your deployment:

```bash
kubectl scale deployment scalable-app -n test --replicas=3
```

Check the result:
```bash
kubectl get pods -n test -l app=scalable-app
```

Expected output:
```
NAME                            READY   STATUS    RESTARTS   AGE
scalable-app-6b8b6b4c6f-5l8hk   1/1     Running   0          2m
scalable-app-6b8b6b4c6f-6p2f9   1/1     Running   0          2m
scalable-app-6b8b6b4c6f-7p8gr   1/1     Running   0          2m
```

### 🧠 Why This Matters
Scaling ensures:
- Load balancing across pods
- Redundancy and availability
- Zero downtime during deployment rollouts

---

## 6. (Optional) Autoscaling

You can enable **Horizontal Pod Autoscaling (HPA)** to dynamically adjust replicas based on CPU usage.

### Enable the HPA controller (if needed):
```bash
minikube addons enable metrics-server
```

### Create an autoscaler:
```bash
kubectl autoscale deployment scalable-app -n test --cpu-percent=50 --min=1 --max=5
```

Check autoscaler status:
```bash
kubectl get hpa -n test
```

Example output:
```
NAME             REFERENCE                       TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
scalable-app     Deployment/scalable-app         35%/50%   1         5         2          5m
```

If average CPU usage exceeds 50%, Kubernetes automatically increases the replica count up to the defined maximum.

---

## 7. Observing Scaling in Real Time

To watch scaling behavior:

```bash
watch kubectl get pods -n test
```

Then run a load test or repeatedly call an endpoint (e.g., `/api/shorten`) to simulate traffic.

You will see new pods being created automatically when CPU load increases.

---

## 8. Monitoring Database Resources

MongoDB components (Config Server, Shards, Mongos) are also monitored through the same dashboard.  
In the “test” namespace, you can view resource usage for:

- `mongodb-configsvr`
- `mongodb-shard1` / `mongodb-shard2`
- `mongos`

Example:
```
Namespace: test
Pod: mongodb-shard1-0
CPU: 100m | Memory: 180Mi
```

This ensures that the database cluster remains stable under load.

---

## 9. Troubleshooting Tips

| Issue | Cause | Fix |
|-------|--------|-----|
| Metrics not visible | Metrics Server not deployed | Run `minikube addons enable metrics-server` |
| Dashboard doesn’t open | Proxy conflict | Try `minikube dashboard --url` and open the link manually |
| CPU% always 0 | Virtualization lag or low load | Generate more requests to the app |
| HPA not reacting | No resource requests defined in Deployment | Add `resources.requests.cpu` and `.memory` |

---

## 10. Summary

| Feature | Description | Tool / Command |
|----------|--------------|----------------|
| **Live Monitoring** | Cluster view with metrics | `minikube dashboard` |
| **Metrics Server** | Collects CPU & RAM data | `minikube addons enable metrics-server` |
| **Manual Scaling** | Adjust replicas manually | `kubectl scale deployment ...` |
| **Auto Scaling** | Dynamic scaling by CPU usage | `kubectl autoscale deployment ...` |
| **CLI Metrics** | View usage in terminal | `kubectl top pods`, `kubectl top nodes` |
