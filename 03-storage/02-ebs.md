[← Back to Storage](README.md) | [Main index](../README.md)

# EBS (Elastic Block Store)

## What & Why

EBS provides network-attached block storage volumes that behave like a raw disk to an EC2 instance — the OS formats and mounts it just like a local drive. Unlike S3, it's not accessed via an HTTP API; it's addressed at the block level, which is what makes it suitable for databases, boot volumes, and any workload needing low-latency random read/write.

**Real-world usage:**
- Root/boot volumes for EC2 instances.
- Database data volumes (self-managed PostgreSQL/MySQL/MongoDB on EC2, or the underlying storage RDS itself uses).
- High-IOPS workloads (transactional databases, some search indexes) needing consistent low-latency block access that EFS/S3's network filesystem/object semantics can't match.

## Key Concepts

- **Volume types**: `gp3` (general purpose SSD, baseline 3,000 IOPS/125 MB/s independent of size, cost-efficient default), `io2`/`io2 Block Express` (provisioned IOPS, for the highest-performance/most demanding database workloads), `st1`/`sc1` (throughput-optimized/cold HDD, for large sequential-access workloads like big data/log processing).
- **AZ-bound**: an EBS volume lives in exactly one Availability Zone and can only attach to instances in that same AZ — a very common interview gotcha ("why can't I attach my volume to that instance in another AZ?").
- **Snapshots**: point-in-time, incremental backups stored in S3 (transparently) — used for backup/restore and for creating new volumes/AMIs.
- **Multi-Attach**: `io2` volumes can attach to multiple instances simultaneously (with a cluster-aware filesystem, e.g. for certain clustered database configurations) — the exception to "one instance at a time."
- **Encryption at rest**: EBS encryption (via KMS) is essentially free to enable and should be default-on; can be enforced account-wide.
- **IOPS vs throughput vs size**: for `gp3`/`io2` these are independently configurable, so you can provision high IOPS without needing a huge (and expensive) volume just to get performance — a cost-optimization detail worth knowing.

## Go Integration (AWS SDK for Go v2)

Applications rarely call the EBS API directly at runtime (the OS just sees a block device) — Go code interacting with EBS is typically infrastructure/tooling: provisioning, snapshotting, or resizing volumes.

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/ec2"
	"github.com/aws/aws-sdk-go-v2/service/ec2/types"
)

func createSnapshot(ctx context.Context, volumeID string) (*ec2.CreateSnapshotOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := ec2.NewFromConfig(cfg)

	return client.CreateSnapshot(ctx, &ec2.CreateSnapshotInput{
		VolumeId:    aws.String(volumeID),
		Description: aws.String("nightly backup"),
		TagSpecifications: []types.TagSpecification{{
			ResourceType: types.ResourceTypeSnapshot,
			Tags:         []types.Tag{{Key: aws.String("Retention"), Value: aws.String("30d")}},
		}},
	})
}
```

A Go-based operations tool that automates nightly snapshots and prunes old ones based on tags is a realistic use case — combined with EventBridge Scheduler to trigger it and Lambda to run it.

## Implementation Patterns

- **gp3 as the default**: for most general-purpose workloads, `gp3` gives predictable baseline performance decoupled from volume size at a lower cost than `gp2` — a modern best-practice default over the older `gp2`.
- **Snapshot lifecycle automation**: use Data Lifecycle Manager (DLM) or a custom Lambda/EventBridge Scheduler pipeline to automate snapshot creation/retention rather than manual/ad hoc backups.
- **RAID 0 striping across multiple volumes** for throughput beyond a single volume's max (rare now that `gp3`/`io2` support high per-volume throughput directly, but still relevant for extreme cases).
- **Encrypted-by-default via account setting**: enable "Always encrypt new EBS volumes" account-wide so encryption isn't a per-volume decision developers can forget.

## Pros & Cons

**Pros**
- Low, consistent latency and high IOPS — the right choice for anything database-like or latency-sensitive.
- Independently tunable IOPS/throughput/size (on `gp3`/`io2`) avoids over-provisioning size just for performance.
- Snapshots provide simple, incremental, S3-backed backup/restore and AMI creation.

**Cons**
- AZ-bound: doesn't survive an AZ failure and can't be directly shared across instances in different AZs — needs snapshot + restore, or a different storage type (EFS/S3), for cross-AZ resilience/access.
- Single-attach by default (except `io2` Multi-Attach with real constraints) — not a fit for workloads needing genuine concurrent shared writes from many instances (use EFS instead).
- Cost and complexity of right-sizing volume type/IOPS/throughput for the workload — easy to over- or under-provision without profiling actual I/O patterns.

## How It Wires With Other Services

```mermaid
flowchart LR
    EC2Instance[EC2 Instance] --> EBSVol[(EBS Volume)]
    EBSVol -- snapshot --> S3[(S3, transparently)]
    DLM[Data Lifecycle Manager] --> EBSVol
    KMS -.encrypts.-> EBSVol
    RDS[(RDS)] -.uses EBS-like storage internally.-> EBSVol
```

- Snapshots are stored (transparently, not user-manageable as objects) in S3, which is why cross-region snapshot copy is possible and relatively cheap.
- RDS uses EBS-backed storage under the hood for many engine/storage configurations, which is why RDS IOPS/throughput provisioning options mirror EBS's `gp3`/`io2` model.
- KMS encrypts volumes and their snapshots transparently to the application.

## Interview Q&A

**Q: Why can't you attach an EBS volume to an instance in a different Availability Zone, and how do you work around it?**
A: EBS volumes are physically replicated within a single AZ for low latency and aren't directly attachable cross-AZ. To move data across AZs (or regions), you take a snapshot (stored in S3, which is region-durable) and create a new volume from that snapshot in the target AZ — this is also the mechanism behind AMI creation and DR strategies.

**Q: When would you choose `io2` over `gp3` for a Go application's database volume?**
A: When the workload needs IOPS beyond `gp3`'s max (currently up to 16,000 IOPS per volume) or requires the higher durability (99.999%) and consistency guarantees of `io2`/`io2 Block Express` — typically large, IOPS-intensive relational databases or latency-sensitive OLTP workloads where `gp3`'s ceiling isn't enough. For most general-purpose services, `gp3` is sufficient and considerably cheaper.

**Q: How would you achieve high availability for data on EBS given it's AZ-bound?**
A: EBS itself isn't multi-AZ, so HA comes from the application/database layer: run a multi-AZ database deployment (e.g. RDS Multi-AZ, or a self-managed replicated database) where each replica has its own EBS volume in its own AZ, with automated failover. For DR, automate cross-region snapshot copies.

**Q: What's the practical difference between EBS and EFS for a containerized Go service that needs persistent storage?**
A: EBS attaches to a single instance/task at a time and offers low-latency block access — a good fit for a database's own storage. EFS is a shared NFS filesystem mountable concurrently by many instances/tasks — the right choice when multiple containers need to read/write the *same* files concurrently (e.g. shared config, shared upload processing directory). Using EBS when you actually need concurrent shared access is a common design mistake.
