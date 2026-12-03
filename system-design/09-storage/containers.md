# System Design: Containers

> Part of the [System Design](../index.md) series.

---

## What a Container Is

A container packages an application with everything it needs to run: code, runtime, libraries, config. It runs as an isolated process on the host OS — not a full virtual machine. Multiple containers share the host kernel but are isolated from each other via Linux namespaces and cgroups.

**VM vs Container:**

| | Virtual Machine | Container |
|---|---|---|
| Isolation | Full OS, hypervisor | Process-level (namespaces) |
| Startup | Minutes | Milliseconds |
| Size | GBs (full OS image) | MBs (layered image) |
| Overhead | Significant (CPU + memory per VM) | Near-zero |
| Use case | Strong isolation, different kernels | Microservices, fast scaling |

Containers are not VMs, but they're also not insecure. Namespaces isolate process trees, filesystems, networking, and users. Cgroups limit CPU and memory. The main isolation gap vs VMs is kernel-sharing — a kernel exploit could escape a container.

---

## Docker Images and Layers

A Docker image is built from a Dockerfile as a series of immutable layers. Each instruction (`RUN`, `COPY`, `ADD`) creates a new layer.

```dockerfile
FROM python:3.12-slim          # base layer (pulled from registry)
WORKDIR /app
COPY requirements.txt .        # new layer
RUN pip install -r requirements.txt  # new layer (most expensive)
COPY . .                       # new layer
CMD ["python", "main.py"]
```

**Layer caching:** Docker reuses unchanged layers from previous builds. Put instructions that change often (application code) last. Put instructions that change rarely (dependency installs) early. This makes builds fast.

**Layer sharing:** multiple images that share the same base layer store it once on disk and in the registry. A fleet of Python microservices all using `python:3.12-slim` don't each download the base image.

**Image registry:** images are stored in a registry (Docker Hub, AWS ECR, GCP Artifact Registry). Images are tagged with version identifiers. Never use `latest` in production — tags are mutable; a digest (`sha256:abc123`) is immutable.

---

## Container Runtime

**Docker:** the most common runtime. Used for local development. Builds images, runs containers, manages volumes and networks.

**containerd:** the runtime that Kubernetes uses under the hood. Docker itself uses containerd. Lower-level than Docker.

**OCI (Open Container Initiative):** the standard spec for container images and runtimes. Any OCI-compliant runtime can run any OCI-compliant image — Docker, containerd, podman, etc.

---

## Networking

Each container gets its own network namespace (its own IP). Containers on the same Docker network can reach each other by container name (DNS-based service discovery). Ports must be explicitly published to be reachable from outside the host (`-p 8080:8080`).

---

## Stateless Containers

Containers should be stateless. Any data written to the container's filesystem is lost when the container is replaced. Persistent data belongs in:
- **Volumes:** Docker-managed directories on the host, mounted into the container
- **Bind mounts:** a specific host path mounted into the container
- **External storage:** a database, object store (S3), or file store

The 12-Factor App principle: treat the filesystem as ephemeral. Store state externally. This enables horizontal scaling (many identical containers) and rolling deploys (replace containers without data loss).

---

## Why Containers for Microservices

- **Consistency:** the container image packages the exact runtime. "Works on my machine" becomes "works everywhere the image runs."
- **Fast startup:** a new container instance starts in milliseconds — much faster than a VM. Enables quick scale-out.
- **Density:** many containers on one host, each using only the CPU and memory it needs.
- **Isolation:** a dependency version mismatch in service A doesn't affect service B.
- **Immutable deploys:** a new deploy = a new image. Roll back = run the old image. No "partially upgraded" state.

---

## The Orchestration Need

Running one container on one machine is easy. At scale — dozens of services, hundreds of instances, across multiple machines — you need:
- Scheduling: which machine runs which container?
- Health checks: restart containers that crash
- Scaling: add/remove instances based on load
- Networking: route traffic to the right containers
- Rolling deploys: replace old containers with new ones without downtime
- Secret management: inject credentials without baking them into images

This is what Kubernetes does. See [kubernetes.md](kubernetes.md).
