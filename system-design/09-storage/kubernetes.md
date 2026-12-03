# System Design: Kubernetes Basics

> Part of the [System Design](../index.md) series.

---

## What Kubernetes Does

Kubernetes (K8s) is a container orchestrator. It runs your containers across a cluster of machines, keeping the desired number of instances running, routing traffic, and replacing failed containers — automatically.

**Without Kubernetes:** you SSH into servers, run Docker commands, manually track which containers are on which machines, write custom scripts to restart crashed processes.

**With Kubernetes:** you declare what you want (3 replicas of service A, behind a load balancer, with 512MB memory limit). Kubernetes makes it so and keeps it that way.

---

## Core Concepts

### Pod

The smallest deployable unit. A Pod wraps one or more containers that share a network namespace (same IP) and storage volumes. Usually one container per Pod.

Pods are ephemeral — when a Pod dies, Kubernetes creates a new one with a new IP. Never reference a Pod's IP directly; use a Service instead.

### Deployment

Manages a set of identical Pods (a ReplicaSet). Declares the desired number of replicas and the container image. Kubernetes keeps that many running at all times.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
      - name: api
        image: my-registry/api:v1.2.3
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

**Rolling updates:** `kubectl set image deployment/api-server api=my-registry/api:v1.2.4` triggers a rolling update — new Pods come up, old ones go down, one at a time, with no downtime.

### Service

A stable network endpoint for a set of Pods. Pods come and go; the Service IP is stable. Kubernetes DNS resolves `service-name` to the Service's ClusterIP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-server
spec:
  selector:
    app: api-server
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP  # or LoadBalancer for external access
```

**Service types:**
- `ClusterIP` — internal only, reachable within the cluster
- `NodePort` — exposes on each node's IP at a static port (not production-grade)
- `LoadBalancer` — provisions a cloud load balancer (AWS ALB/NLB, GCP LB). External traffic in.

### ConfigMap and Secret

Decouple configuration from container images.

**ConfigMap:** non-sensitive config (environment names, feature flags, connection strings without credentials). Injected as env vars or files.

**Secret:** sensitive data (API keys, database passwords). Base64-encoded in etcd (not encrypted by default — enable encryption at rest). Injected as env vars or mounted as files. In production, use a secrets manager (AWS Secrets Manager, Vault) and sync secrets into K8s via an operator rather than storing sensitive values in etcd.

### Ingress

Routes external HTTP/S traffic to Services based on host and path rules. One Ingress controller (nginx, AWS ALB Ingress Controller) handles all routing — you don't need a LoadBalancer Service per microservice.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 80
      - path: /v1/orders
        pathType: Prefix
        backend:
          service:
            name: order-service
            port:
              number: 80
```

---

## Health Checks

Kubernetes uses probes to know if a container is healthy:

**Liveness probe:** "is this container alive?" If it fails, kill and restart the container. Use for detecting deadlocks or stuck processes.

**Readiness probe:** "is this container ready to receive traffic?" If it fails, the Pod is removed from Service endpoints — traffic stops routing to it, but the container is not restarted. Use for slow startup or temporary unavailability.

**Startup probe:** delays liveness checks until the application has had time to start. Prevents premature kills during slow initialization.

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
```

---

## Scaling

**Horizontal Pod Autoscaler (HPA):** scales the number of Pods based on CPU, memory, or custom metrics. Configured with min/max replica bounds.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Cluster Autoscaler:** adds/removes nodes from the cluster based on pending Pod scheduling. HPA adds Pods; Cluster Autoscaler adds nodes to fit them.

---

## Namespace

A logical partition within a cluster. Isolates resources by environment (dev/staging/prod) or team. RBAC policies can be scoped to a namespace. Network policies can restrict cross-namespace traffic.

---

## Managed Kubernetes

Running your own control plane is operationally heavy. Cloud providers offer managed control planes:

- **AWS EKS** — managed K8s control plane, worker nodes are EC2 (or Fargate for serverless pods)
- **GCP GKE** — Google's managed K8s; autopilot mode manages nodes automatically
- **Azure AKS** — Azure's managed K8s

The control plane (etcd, API server, scheduler, controller manager) is managed for you. You manage (or the provider manages) the worker nodes.

For pure serverless container workloads without needing Kubernetes primitives, **AWS ECS + Fargate** is simpler. No nodes to manage, no Kubernetes API surface. ECS is a good choice if you don't need K8s-specific features (custom controllers, Helm ecosystem, complex scheduling).
