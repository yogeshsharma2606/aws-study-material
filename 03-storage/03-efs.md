[← Back to Storage](README.md) | [Main index](../README.md)

# EFS (Elastic File System)

## What & Why

EFS is a managed, elastic NFS (v4) file system that can be mounted concurrently by many EC2 instances, ECS/Fargate tasks, EKS pods, and even Lambda functions — across multiple AZs simultaneously. It fills the gap S3 (not a real filesystem) and EBS (single-attach, AZ-bound) leave for workloads that need genuine shared file access.

**Real-world usage:**
- Shared configuration/content across a fleet of Go application instances (e.g. a CMS's uploaded media directory accessed by every web server).
- Lambda functions needing access to large ML models, shared libraries, or datasets too big for the deployment package/layers limit.
- Home directories / shared workspace for build agents, CI runners, or data science notebooks.
- Legacy applications migrated to AWS that were written assuming a shared POSIX filesystem (NFS) and can't easily be rewritten to use S3's object API.

## Key Concepts

- **Elastic, pay-per-use storage**: no pre-provisioning of capacity — grows/shrinks automatically, billed per GB stored (plus throughput mode charges).
- **Multi-AZ by design**: unlike EBS, an EFS file system spans multiple AZs via mount targets in each subnet/AZ, giving built-in AZ resilience.
- **Performance modes**: General Purpose (lowest latency, default) vs Max I/O (higher aggregate throughput/IOPS at slightly higher per-operation latency, for highly parallel workloads).
- **Throughput modes**: Bursting (scales with storage size), Provisioned (fixed throughput independent of size), Elastic (automatically scales throughput with workload demand — the modern default for unpredictable access patterns).
- **Storage classes**: Standard vs Infrequent Access (EFS-IA), with lifecycle management to auto-transition rarely-accessed files, similar in spirit to S3 storage classes.
- **Mount targets**: one per AZ/subnet you want to mount from; instances mount via NFS client pointing at the mount target's IP/DNS.
- **Lambda + EFS**: Lambda can mount an EFS access point directly, letting functions share/persist file state beyond the ephemeral `/tmp` limit.

## Go Integration (AWS SDK for Go v2)

Go applications interact with EFS **as a normal mounted filesystem** using the standard library `os`/`io` packages — no special SDK needed for reading/writing files once mounted:

```go
package main

import (
	"os"
)

func writeSharedFile(path string, data []byte) error {
	// path is something like /mnt/efs/shared/report.csv
	return os.WriteFile(path, data, 0644)
}
```

Provisioning/managing the file system itself uses the `efs` SDK package, typically from infrastructure tooling:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/efs"
)

func createAccessPoint(ctx context.Context, fileSystemID string) (*efs.CreateAccessPointOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := efs.NewFromConfig(cfg)

	return client.CreateAccessPoint(ctx, &efs.CreateAccessPointInput{
		FileSystemId: aws.String(fileSystemID),
		PosixUser: &efs.types.PosixUser{Uid: aws.Int64(1000), Gid: aws.Int64(1000)},
		RootDirectory: &efs.types.RootDirectory{Path: aws.String("/app-data")},
	})
}
```

In an ECS task definition, EFS is referenced as a volume, and the container just sees it mounted at a normal path — application code doesn't know or care it's EFS versus a local disk.

## Implementation Patterns

- **Shared upload/processing directory across a fleet**: multiple ECS tasks or EC2 instances read/write the same directory (e.g. a media processing pipeline) without needing a distributed lock beyond normal file-level POSIX semantics.
- **Lambda + EFS for large dependencies/models**: mount an ML model or large reference dataset via an EFS access point instead of hitting Lambda's deployment package size limits or re-downloading from S3 on every cold start.
- **Access points for per-application isolation**: use IAM + POSIX-permission-scoped access points so different applications/tenants sharing one file system can't see each other's directories.
- **Lifecycle management to EFS-IA**: automatically move infrequently accessed files to the cheaper IA storage class after N days without changing application paths.

## Pros & Cons

**Pros**
- True concurrent multi-writer shared access across AZs — solves a real gap EBS/S3 can't cover.
- Elastic capacity/throughput with no pre-provisioning, and built-in multi-AZ durability/availability.
- POSIX filesystem semantics make it a drop-in for legacy apps expecting a real shared filesystem.

**Cons**
- Higher per-GB cost than S3 for the same data, and generally higher latency per operation than local/EBS block storage — not a fit for latency-sensitive database storage.
- NFS protocol overhead means small-file-heavy, highly concurrent random-access workloads can bottleneck compared to purpose-built object/block storage.
- Easy to reach for EFS as a "just make it shared" default when the workload would actually be better served by S3 (if it doesn't need real file semantics) or a proper database (if it needs structured concurrent access with transactions).

## How It Wires With Other Services

```mermaid
flowchart LR
    ECSTask[ECS/Fargate Task] --> EFS[(EFS File System)]
    Lambda --> EFS
    EC2Instance[EC2 Instance] --> EFS
    EFS -- lifecycle --> EFSIA[(EFS-IA storage class)]
    KMS -.encrypts.-> EFS
    VPC[Mount targets per-AZ subnet] --- EFS
```

- Mount targets live in specific subnets/AZs within your VPC; instances/tasks mount via the mount target in their own AZ for lowest latency.
- Security groups on the mount targets control which instances/tasks can even attempt to mount the file system — a common source of "mount timeout" debugging when misconfigured.
- Lambda mounts EFS via an access point specified in the function configuration, extending Lambda's normally ephemeral, isolated storage model.

## Interview Q&A

**Q: When would you choose EFS over S3 for a Go application's shared data?**
A: When the application genuinely needs POSIX filesystem semantics — concurrent random-access reads/writes to the same files from multiple instances, directory structures, file locking, or a legacy codebase written assuming a real filesystem. If the access pattern is "write once, read via HTTP-style GET/PUT of whole objects," S3 is simpler, cheaper, and scales better — reaching for EFS by default when S3 would do is a common overengineering mistake.

**Q: How does EFS achieve multi-AZ availability, and what does that mean for mounting it from different AZs?**
A: EFS creates a mount target (an ENI with an IP) in each subnet/AZ you configure; instances mount via the mount target in their own AZ for lowest latency, and the underlying storage is replicated across AZs by the service. If one AZ's mount target/instances go down, instances in other AZs with their own mount targets remain unaffected.

**Q: What's the benefit of mounting EFS in Lambda instead of just downloading files from S3 on cold start?**
A: EFS gives persistent, low-startup-latency access to large files (ML models, big reference datasets) that would otherwise need to be re-downloaded from S3 on every cold start (adding latency) or wouldn't fit within Lambda's deployment package/layer size limits or ephemeral `/tmp` storage cap. It also allows multiple concurrent Lambda executions to share and even write to the same files, which S3-per-invocation downloads can't do transactionally.

**Q: You have multiple ECS tasks writing to the same EFS directory and seeing occasional file corruption — what's likely happening and how do you fix it?**
A: Concurrent writers using EFS's standard POSIX semantics don't automatically get application-level write coordination — if multiple processes write to the same file without coordinating (no locking, no atomic rename pattern), interleaved writes can corrupt data. Fix by using atomic write patterns (write to a temp file, then rename, which is atomic on the same filesystem), or add explicit file locking/coordination (or move to a proper database if the access pattern needs transactional guarantees).
