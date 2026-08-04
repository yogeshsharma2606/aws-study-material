[← Back to Compute & Serverless](README.md) | [Main index](../README.md)

# AWS Batch

## What & Why

AWS Batch is a managed job scheduler: you submit jobs (containerized units of work), define compute environments (EC2, Spot, or Fargate), and Batch figures out when/where to run them, handling queuing, retries, and scaling the underlying compute up/down. It's not a compute service itself so much as an orchestrator sitting on top of ECS/EC2/Fargate.

**Real-world usage:**
- Nightly/periodic large-scale data processing (ETL, report generation, ML batch inference) where thousands of jobs need to run with dependency ordering and retry semantics.
- Genomics/scientific/HPC-style workloads with highly variable resource needs per job.
- Bulk file processing (e.g. re-encode millions of S3 objects) where you want cost-optimized Spot capacity and don't care about a specific completion deadline.

## Key Concepts

- **Job definition**: the container image, vCPU/memory, retry strategy, and IAM role for a unit of work — analogous to an ECS task definition.
- **Job queue**: an ordered queue of submitted jobs mapped to one or more compute environments by priority.
- **Compute environment**: managed (Batch scales EC2/Spot/Fargate for you within min/max vCPU bounds) or unmanaged (you manage your own ECS cluster).
- **Array jobs**: submit one job definition that fans out into N independent child jobs (e.g. process 10,000 files as 10,000 array children) — cheaper and simpler than submitting 10,000 separate jobs.
- **Job dependencies**: jobs can depend on the completion of other jobs, enabling simple DAG-style pipelines without a separate orchestrator.
- **Fargate vs EC2 compute environments**: Fargate for simpler ops (no instance management) at somewhat higher per-unit cost; EC2/Spot for cost-optimized large-scale or GPU workloads.

## Go Integration (AWS SDK for Go v2)

Submitting a batch job from a Go service (e.g. an internal API that kicks off a report generation job):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/batch"
	"github.com/aws/aws-sdk-go-v2/service/batch/types"
)

func submitReportJob(ctx context.Context, reportID string) (*batch.SubmitJobOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := batch.NewFromConfig(cfg)

	return client.SubmitJob(ctx, &batch.SubmitJobInput{
		JobName:       aws.String("generate-report-" + reportID),
		JobDefinition: aws.String("report-generator:3"),
		JobQueue:      aws.String("reports-queue"),
		ContainerOverrides: &types.ContainerOverrides{
			Environment: []types.KeyValuePair{
				{Name: aws.String("REPORT_ID"), Value: aws.String(reportID)},
			},
		},
	})
}
```

The container image itself is typically a Go binary that reads its input from env vars/S3, does the work, and writes results back to S3/a database — Batch just handles scheduling it.

## Implementation Patterns

- **Array jobs for embarrassingly parallel work**: one submission fans into thousands of independent, cheaply-priced child jobs.
- **DAG pipelines via job dependencies**: chain extract -> transform -> load jobs without standing up a separate workflow engine for simple linear/branching cases (for anything non-trivial, prefer Step Functions).
- **Spot-first compute environment with an On-Demand fallback** for cost-sensitive, interruption-tolerant batch workloads.
- **Priority queues**: separate job queues mapped to the same compute environment with different priorities for urgent vs. background work.

## Pros & Cons

**Pros**
- Removes the "write your own job scheduler on top of EC2" problem — retries, queuing, and scaling are handled.
- Scales compute to exactly what's queued; scales down to zero when idle.
- Works with plain container images — no Batch-specific SDK required inside the job itself.

**Cons**
- Not a general workflow engine — complex branching/conditional logic is awkward compared to Step Functions.
- Cold-start-to-first-job latency can be minutes when scaling a compute environment up from zero (EC2-backed), worse than Lambda/Fargate-only pipelines for time-sensitive work.
- Another moving part to operate/monitor (compute environments, queues, job definitions) versus just calling ECS/Fargate `RunTask` directly for simple cases.

## How It Wires With Other Services

```mermaid
flowchart LR
    EBRule[EventBridge schedule/rule] --> BatchQueue[Batch Job Queue]
    API[Internal Go API] --> BatchQueue
    BatchQueue --> ComputeEnv[Compute Environment - EC2/Spot/Fargate]
    ComputeEnv --> S3[(S3 input/output)]
    ComputeEnv --> CW[CloudWatch Logs]
    BatchQueue -.on completion.-> EBEvent[EventBridge event] --> Lambda
```

- Jobs are commonly triggered by an EventBridge scheduled rule (replacing cron) or submitted programmatically from an application.
- Job containers read/write from S3 for input/output data, and log to CloudWatch like any other container.
- Batch emits job state-change events to EventBridge, which a Lambda or Step Functions workflow can react to for downstream processing/notifications.

## Interview Q&A

**Q: When would you use AWS Batch instead of just running containers on ECS/Fargate directly?**
A: When you need queuing, prioritization, retries, and dependency-aware scheduling across many jobs rather than a small number of long-running services. Batch is built for "run N jobs when capacity allows, in priority order, with automatic scaling of the underlying compute" — ECS `RunTask` alone doesn't give you queuing or scheduling logic.

**Q: How do array jobs help with cost and simplicity?**
A: Instead of submitting (and paying the overhead of tracking) thousands of individual jobs, you submit one job definition with an array size; Batch manages it as a single logical job with N indexed children, each reading its own partition of work (often via `AWS_BATCH_JOB_ARRAY_INDEX`). Simplifies monitoring and reduces API call overhead.

**Q: How would you make a large Batch workload cost-efficient?**
A: Use a Spot-backed compute environment (up to ~90% cheaper) with a retry strategy to handle Spot interruptions, cap max vCPUs to control blast radius, and use array jobs to avoid per-job overhead. Reserve On-Demand only as a fallback allocation strategy or for latency-sensitive priority queues.

**Q: What are the limits of Batch compared to Step Functions for orchestration?**
A: Batch's job dependency graph is simple (job A depends on job B); it has no native support for conditional branching, human-in-the-loop steps, waiting on external events, or complex error-handling policies per step. Step Functions is the better choice once the workflow has real branching/compensation logic — Batch is often just *one task type* invoked from within a Step Functions state machine.
