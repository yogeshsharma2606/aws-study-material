[← Back to Storage](README.md) | [Main index](../README.md)

# FSx

## What & Why

FSx is a family of fully managed *third-party/specialized* file systems: FSx for Windows File Server (SMB, AD-integrated), FSx for Lustre (high-performance parallel filesystem for HPC/ML), FSx for NetApp ONTAP (enterprise NAS features — snapshots, cloning, multi-protocol), and FSx for OpenZFS. It exists because EFS (NFS-only, AWS-proprietary implementation) doesn't cover every filesystem requirement, especially in enterprises with existing Windows/NetApp investments or teams needing extreme parallel I/O throughput.

**Real-world usage:**
- Windows-based applications needing native SMB file shares with Active Directory integration (a common enterprise .NET/Windows shop requirement, but also relevant for Go services that need to interoperate with Windows-based infrastructure).
- Machine learning training pipelines needing extremely high aggregate throughput/IOPS to feed GPU clusters (FSx for Lustre, often linked directly to an S3 data repository).
- Enterprises migrating existing NetApp ONTAP-based storage workflows to AWS without rearchitecting around EFS/S3 (FSx for NetApp ONTAP supports NFS, SMB, and iSCSI from one system).

## Key Concepts

- **FSx for Windows File Server**: native Windows NTFS semantics, SMB protocol, AD/DFS integration — for workloads that specifically need Windows file semantics (e.g. permissions, VSS shadow copies) that Linux-based NFS can't replicate.
- **FSx for Lustre**: purpose-built for high-performance computing — sub-millisecond latencies, hundreds of GB/s throughput, millions of IOPS; can transparently link to an S3 bucket as its data repository, lazily loading objects as files and optionally exporting results back to S3.
- **FSx for NetApp ONTAP**: brings NetApp's enterprise features (instant cloning, efficient snapshots, deduplication, multi-protocol NFS/SMB/iSCSI access to the same data) to AWS for organizations standardized on ONTAP elsewhere.
- **FSx for OpenZFS**: high-performance NFS with ZFS features (snapshots, cloning, compression) for Linux-based workloads wanting more control/performance than EFS.
- **Deployment types**: single-AZ (cheaper, no automatic failover) vs multi-AZ (automatic failover, higher availability) — a direct availability/cost trade-off decision per workload criticality.

## Go Integration (AWS SDK for Go v2)

Like EFS, application code interacts with FSx as a mounted filesystem via standard `os`/`io` calls once mounted — no FSx-specific SDK calls needed at runtime. Infrastructure/tooling code manages the file system lifecycle:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/fsx"
	"github.com/aws/aws-sdk-go-v2/service/fsx/types"
)

func createLustreFileSystem(ctx context.Context, subnetID, s3ImportPath string) (*fsx.CreateFileSystemOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := fsx.NewFromConfig(cfg)

	return client.CreateFileSystem(ctx, &fsx.CreateFileSystemInput{
		FileSystemType:  types.FileSystemTypeLustre,
		StorageCapacity: aws.Int32(1200), // GB, minimum for scratch Lustre
		SubnetIds:       []string{subnetID},
		LustreConfiguration: &types.CreateFileSystemLustreConfiguration{
			ImportPath:      aws.String(s3ImportPath),
			DeploymentType:  types.LustreDeploymentTypeScratch2,
		},
	})
}
```

A Go training-orchestration tool for an ML pipeline might use this to spin up a scratch Lustre file system on demand for a training job, linked to an S3 bucket holding the training dataset, and tear it down after the job completes.

## Implementation Patterns

- **Lustre + S3 data repository association**: keep the durable copy of a dataset in S3, use Lustre as an ephemeral high-throughput compute cache for the duration of a training/HPC job, exporting results back to S3 afterward — avoids paying for expensive high-performance storage as a permanent store.
- **Windows file share for hybrid/AD environments**: FSx for Windows joined to an existing AWS Managed Microsoft AD or on-prem AD (via trust) for seamless permission/identity continuity during a lift-and-shift migration.
- **ONTAP for multi-protocol consolidation**: serve the same underlying data via NFS to Linux workloads and SMB to Windows workloads simultaneously, avoiding duplicate storage systems.
- **Scratch vs persistent Lustre deployment**: scratch (cheaper, no replication, for short-lived/reproducible-from-S3 jobs) vs persistent (replicated, for longer-lived HPC workloads needing durability).

## Pros & Cons

**Pros**
- Purpose-built performance/feature sets EFS can't match: Lustre's extreme throughput for HPC/ML, Windows' native SMB/AD semantics, ONTAP's enterprise snapshot/cloning/multi-protocol features.
- Deep integration with existing enterprise storage investments (AD, NetApp) eases migration without rearchitecting applications.
- Lustre's S3-linked architecture cleanly separates durable (S3) from high-performance ephemeral (Lustre) storage tiers.

**Cons**
- More expensive and more operationally specialized than EFS/S3 — a real niche tool, not a general-purpose default.
- Smaller community/ecosystem familiarity than EFS/S3 — fewer engineers have hands-on experience, more specialized knowledge required to operate well.
- Single-AZ deployments (chosen for cost) sacrifice the automatic failover multi-AZ gives, a trade-off that needs to be deliberate per workload criticality.

## How It Wires With Other Services

```mermaid
flowchart LR
    S3[(S3 - durable dataset)] <-- data repository association --> Lustre[(FSx for Lustre - scratch compute cache)]
    Lustre --> GPUCluster[EC2 GPU Cluster / ML training job]
    ADManaged[AWS Managed Microsoft AD] --- FSxWindows[FSx for Windows File Server]
    FSxWindows --> WindowsEC2[Windows EC2 instances]
    ONTAP[FSx for NetApp ONTAP] --> LinuxHosts[NFS clients]
    ONTAP --> WindowsHosts[SMB clients]
```

- FSx for Lustre's S3 data repository association means files appear lazily as S3 objects are accessed, and can be exported back to S3 on job completion — a direct architectural link between "durable object storage" and "high-performance compute storage."
- FSx for Windows integrates with AWS Managed Microsoft AD (or on-prem AD via VPN/Direct Connect) for identity/permissions continuity.

## Interview Q&A

**Q: Why would you choose FSx for Lustre over EFS for a machine learning training pipeline?**
A: EFS's NFS-based throughput/IOPS ceiling, even at Max I/O performance mode, is far below what GPU-heavy training workloads need to avoid I/O-starving expensive compute. FSx for Lustre is purpose-built for hundreds of GB/s and millions of IOPS, and its native S3 data repository association lets you keep the durable dataset in S3 while using Lustre purely as a high-throughput ephemeral cache for the training job's duration — avoiding the cost of permanently storing data on expensive high-performance storage.

**Q: An enterprise is migrating a Windows-based application to AWS and needs SMB file shares with Active Directory permissions preserved — what would you recommend, and why not EFS?**
A: FSx for Windows File Server, because EFS only speaks NFS and doesn't support native NTFS/SMB semantics or AD-integrated permissions — a Windows application expecting SMB shares and AD ACLs needs FSx for Windows (optionally joined to AWS Managed Microsoft AD or an existing on-prem AD via trust) to preserve identity and permission continuity without rearchitecting the application.

**Q: What's the trade-off between single-AZ and multi-AZ FSx deployments?**
A: Single-AZ is cheaper and simpler but has no automatic failover — an AZ outage or underlying hardware failure means downtime until manual recovery from backup. Multi-AZ deployments replicate synchronously to a standby in another AZ with automatic failover, at roughly double the cost, appropriate for production workloads where downtime has real business impact versus dev/test or genuinely ephemeral (Lustre scratch) use cases.

**Q: When would FSx be the wrong choice, and what would you use instead?**
A: For general-purpose shared Linux file access without a specific enterprise/HPC requirement, EFS is simpler, more AWS-native, and usually cheaper to operate. For pure object storage needs (no real filesystem semantics required), S3 is the right default. FSx earns its complexity only when a workload specifically needs Windows/SMB/AD semantics, NetApp ONTAP feature parity, or Lustre-class HPC throughput that EFS genuinely cannot provide.
