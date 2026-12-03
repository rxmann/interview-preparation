# System Design: Object vs Block vs File Storage

> Part of the [System Design](../index.md) series.

---

## Three Storage Abstractions

### Object Storage

Stores data as discrete objects in a flat namespace. Each object has an ID/key, the data (blob), and metadata. No directory hierarchy — just a bucket with keys (though keys can include `/` to simulate folders).

**Access:** HTTP/S API (`GET`, `PUT`, `DELETE`). No mounting. No random writes — objects are written or replaced atomically.

**Examples:** AWS S3, Google Cloud Storage, Azure Blob Storage, Cloudflare R2

**Key characteristics:**
- Unlimited, horizontal scale — petabytes without configuration
- Cheap (cents per GB-month)
- Global access via URL
- Eventual consistency for overwrites (S3 now offers strong consistency for new objects)
- Built-in versioning, lifecycle policies, replication
- Cannot be used as a database — no partial updates, no locking

**Use for:** user-uploaded files (images, videos, documents), backups, data lake raw storage, static website assets, ML training data, log archives.

---

### Block Storage

Presents raw storage blocks to the OS, which formats them as a filesystem. The OS sees a disk device (`/dev/xvda`). Random reads and writes to any block.

**Access:** mounted to a single instance (usually). Direct OS-level I/O. High IOPS, low latency.

**Examples:** AWS EBS (Elastic Block Store), GCP Persistent Disk, Azure Managed Disk

**Key characteristics:**
- Very fast random I/O (NVMe: 500,000+ IOPS)
- Mounted to one instance at a time (single-attach by default)
- Sized in advance — you pay for provisioned capacity, not used capacity
- Snapshots create point-in-time backups
- Lives in one AZ — EBS cannot span availability zones

**Use for:** OS disk for a VM, database data files (Postgres, MySQL running on EC2), anything that needs a traditional filesystem with POSIX semantics.

**EBS volume types:**
| Type | Use case | IOPS |
|---|---|---|
| gp3 | General purpose (default) | Up to 16,000 |
| io2 Block Express | Databases, high IOPS workloads | Up to 256,000 |
| st1 | Throughput-optimized HDD (sequential) | Lower IOPS, high MB/s |
| sc1 | Cold storage, infrequent access | Cheapest HDD |

---

### File Storage (NAS / Network File System)

A shared filesystem accessible to multiple instances simultaneously. Mounted via NFS or SMB. Multiple clients can read and write the same directory tree concurrently.

**Examples:** AWS EFS (Elastic File System), Azure Files, Google Filestore

**Key characteristics:**
- Shared access — many instances mount the same filesystem
- POSIX-compatible (file permissions, directories, symlinks)
- Scales automatically (EFS grows and shrinks with usage)
- Higher latency than block storage (network round-trip per I/O)
- More expensive per GB than object or block storage

**Use for:** shared configuration files, home directories in multi-instance workloads, content management systems where multiple app servers need to read/write the same files, ML model storage shared across training nodes.

---

## Comparison

| | Object | Block | File |
|---|---|---|---|
| Access | HTTP API | Mounted device (OS) | NFS/SMB mount |
| Latency | High (100ms+) | Very low (sub-ms) | Medium (NFS latency) |
| Concurrency | Many clients (via API) | One instance (usually) | Many instances |
| Random writes | No (replace whole object) | Yes | Yes |
| Scale | Unlimited, automatic | Fixed size, one AZ | Auto-scales |
| Cost | Cheapest | Medium | Most expensive |
| Use case | Blobs, media, backups | OS disk, database | Shared filesystem |

---

## Choosing Between Them

**Object storage is the default** for anything that doesn't need a filesystem. If you're storing user uploads, logs, backups, or data lake files — use S3. It's cheaper, more durable (11 nines), globally accessible, and infinitely scalable.

**Block storage** when you need a filesystem with POSIX semantics, random writes, or very low latency I/O. Databases (unless managed/serverless), VM boot disks.

**File storage** when multiple compute instances need to share a filesystem simultaneously. If only one instance needs the data, block storage is faster and cheaper.

**Common pattern:** app servers use block storage for the OS, write user uploads to S3, and reference S3 URLs in the database. No file storage needed unless you have a specific shared-filesystem requirement.
