[← Back to main index](../README.md)

# Category 03: Storage

Storage questions test whether you know that "storage" isn't one thing on AWS — object, block, and file storage have fundamentally different access patterns, durability models, and cost structures, and picking the wrong one is a classic architecture mistake interviewers probe for.

## Why This Matters for a Principal/Senior Golang Role

Go services almost always touch S3 directly (via SDK), and often need to reason about EBS/EFS/FSx as the underlying storage for compute they operate (containers, EC2 fleets). You should be able to explain durability (11 nines vs AZ-bound), consistency, and cost trade-offs, and how storage choice cascades into architecture decisions (e.g. "can multiple containers share this volume concurrently?").

## The Storage Spectrum

```mermaid
flowchart TD
    S3["S3 - object storage\n(HTTP API, unlimited scale)"]
    EBS["EBS - block storage\n(attached to one EC2 at a time)"]
    EFS["EFS - file storage\n(NFS, shared across many instances)"]
    FSx["FSx - managed file systems\n(Windows/Lustre/NetApp/OpenZFS)"]
    Glacier["S3 Glacier - archival\n(cold, cheap, slow retrieval)"]
    S3 --> Glacier
```

- **S3**: object storage accessed over HTTP(S) — the default choice for anything that isn't a mounted filesystem (files, backups, static assets, data lake).
- **EBS**: network-attached block storage, behaves like a raw disk, attached to exactly one EC2 instance at a time (with exceptions like Multi-Attach).
- **EFS**: managed NFS — mountable by many EC2/Fargate/Lambda instances concurrently, for shared file access.
- **FSx**: managed versions of specific third-party/specialized file systems (Windows File Server, Lustre for HPC, NetApp ONTAP, OpenZFS).
- **S3 Glacier**: not a separate service so much as S3 storage classes for long-term, infrequently accessed, cost-optimized archival.

## Services in This Category

| Service | One-line role |
|---|---|
| [S3](01-s3.md) | Object storage — the default for files, backups, static assets, data lakes |
| [EBS](02-ebs.md) | Block storage attached to a single EC2 instance |
| [EFS](03-efs.md) | Shared, elastic NFS file storage across many compute instances |
| [S3 Glacier](04-s3-glacier.md) | Cold/archival storage tiers for cost-optimized long-term retention |
| [FSx](05-fsx.md) | Managed specialized file systems (Windows, Lustre, NetApp, OpenZFS) |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    App["Go App - ECS/Lambda/EC2"] --> S3[(S3)]
    S3 -- event notification --> Lambda
    App --> EBS[(EBS volume)]
    App --> EFS[(EFS mount)]
    S3 -- lifecycle rule --> Glacier[(S3 Glacier)]
    Athena --> S3
    Redshift --> S3
```

S3 is the connective tissue of nearly every AWS data architecture: it's a Lambda trigger source, a data lake for Athena/Redshift Spectrum, a static site host behind CloudFront, and the durable landing zone in almost every [data pipeline pattern](../09-architecture-patterns/04-data-pipeline-batch-stream.md).

Continue to: [S3 →](01-s3.md)
