[← Back to Containers](README.md) | [Main index](../README.md)

# Fargate

## What & Why

Fargate is the serverless *launch type* / compute engine underneath ECS and EKS: instead of provisioning and managing EC2 worker nodes, you declare the vCPU/memory a task or pod needs and AWS runs it on infrastructure you never see or patch. It's the "Lambda-like" experience applied to full containers instead of functions.

**Real-world usage:**
- Teams that want container portability (Docker images) without any node/cluster management overhead.
- Workloads with unpredictable or bursty scaling where pre-provisioned EC2 capacity would mean either over-paying for idle or under-provisioning during spikes.
- Multi-tenant platforms where strict per-task isolation (Fargate tasks run on dedicated, isolated kernel/VM boundaries) is a security requirement, versus EC2-backed tasks that can share a host.

## Key Concepts

- **Task-level resource allocation**: you specify total vCPU/memory per task (across all its containers) from a fixed set of valid combinations — no instance sizing decisions at all.
- **No SSH / no host access**: you can't access the underlying host, only the container's own filesystem/process namespace — a deliberate security/operational trade-off.
- **Fargate Spot**: discounted (up to ~70% off) interruptible capacity for fault-tolerant workloads, analogous to EC2 Spot but for Fargate tasks.
- **ENI per task (awsvpc networking mode)**: each Fargate task gets its own elastic network interface with a private IP in your VPC, giving it security-group-level isolation identical to an EC2 instance.
- **Billing granularity**: billed per-second for the vCPU/memory reserved for the task's lifetime, rounded to a minimum — cost scales directly with how tightly you right-size requests, unlike EC2 where you pay for the whole instance regardless of task packing efficiency.

## Go Integration (AWS SDK for Go v2)

Fargate requires no different Go code than any other containerized service — the earlier ECS `RunTask`/`UpdateService` examples apply directly, just with `LaunchType: types.LaunchTypeFargate` and an `awsvpc` network configuration:

```go
_, err := ecsClient.RegisterTaskDefinition(ctx, &ecs.RegisterTaskDefinitionInput{
	Family:                  aws.String("go-api"),
	RequiresCompatibilities: []types.Compatibility{types.CompatibilityFargate},
	NetworkMode:             types.NetworkModeAwsvpc,
	Cpu:                     aws.String("512"),  // 0.5 vCPU
	Memory:                  aws.String("1024"), // 1 GB
	ExecutionRoleArn:        aws.String("arn:aws:iam::123456789012:role/ecsTaskExecutionRole"),
	TaskRoleArn:             aws.String("arn:aws:iam::123456789012:role/go-api-task-role"),
	ContainerDefinitions: []types.ContainerDefinition{{
		Name:  aws.String("go-api"),
		Image: aws.String("123456789012.dkr.ecr.us-east-1.amazonaws.com/go-api:latest"),
		PortMappings: []types.PortMapping{{ContainerPort: aws.Int32(8080)}},
		LogConfiguration: &types.LogConfiguration{
			LogDriver: types.LogDriverAwslogs,
			Options: map[string]string{
				"awslogs-group":         "/ecs/go-api",
				"awslogs-region":        "us-east-1",
				"awslogs-stream-prefix": "go-api",
			},
		},
	}},
})
```

## Implementation Patterns

- **Right-sizing vCPU/memory per task**: because billing is per-task-reservation, profile actual Go process memory/CPU usage (Go's runtime metrics, `pprof`) and set task size close to real needs rather than defaulting to oversized templates.
- **Fargate Spot for stateless, retryable workers**: run SQS-consuming Go workers on Fargate Spot capacity providers mixed with a small On-Demand baseline for resilience.
- **One task, one responsibility**: since there's no shared host to bin-pack multiple unrelated services onto for efficiency (each task is billed independently), Fargate favors right-sized, single-purpose tasks over "pack everything onto one big box" EC2-style density optimization.

## Pros & Cons

**Pros**
- Zero host/OS management — no patching, no AMI pipeline, no capacity planning.
- Strong isolation boundary per task (separate micro-VM), useful for multi-tenant or compliance-sensitive workloads.
- Scales cleanly from zero to many tasks without pre-provisioned capacity headaches.

**Cons**
- Higher per-vCPU/memory cost than equivalent EC2 capacity, especially at high, steady utilization where EC2 + Reserved/Savings Plans wins on price.
- No bin-packing efficiency across unrelated tasks on shared hosts — you pay for exactly what each task reserves, which can be less efficient than a well bin-packed EC2 cluster running many small tasks.
- Slower task start time than a warm EC2 instance pool (still much faster than provisioning new EC2 instances from scratch, but slower than reusing already-running capacity).
- Fewer low-level customization options (no custom AMI, no host-level daemons/agents, no GPU support for most task sizes historically — though this has expanded over time).

## How It Wires With Other Services

```mermaid
flowchart LR
    ALB --> FargateTask[Fargate Task - ECS or EKS]
    FargateTask -- ENI in private subnet --> RDS[(RDS)]
    FargateTask --> SecretsManager
    FargateTask --> CWLogs[CloudWatch Logs]
    ECR[(ECR)] --> FargateTask
```

- Identical wiring to [ECS](01-ecs.md)/[EKS](02-eks.md) since Fargate is a compute backend for both, not a separate orchestrator — the difference is purely in *where* the container runs, not how it's addressed by ALB/service discovery/IAM.
- Each task's own ENI (awsvpc mode) means security groups apply per-task, giving the same network isolation model as EC2 instances.

## Interview Q&A

**Q: What's the fundamental cost trade-off between Fargate and EC2-backed ECS?**
A: Fargate bills per-task vCPU/memory-second with no bin-packing across tasks, so it's simpler and often cheaper at low-to-moderate, spiky utilization (no idle capacity cost, no ops overhead). EC2-backed ECS lets you bin-pack many tasks onto shared instances and buy Reserved/Savings Plan or Spot capacity, which wins on raw cost at high, steady, well-utilized scale — at the cost of managing the underlying instances.

**Q: Why does each Fargate task get its own ENI, and what does that mean operationally?**
A: Fargate uses `awsvpc` networking mode exclusively, giving every task a dedicated elastic network interface with its own private IP and security groups — the same isolation model as a full EC2 instance, rather than containers sharing a host's network namespace. Operationally this means security groups can be applied per-task/per-service granularly, but it also consumes VPC IP addresses per task, which can matter at very high task counts in a constrained subnet.

**Q: When would you NOT use Fargate for a Go workload?**
A: When you need GPU-heavy workloads with configurations Fargate doesn't support well, need host-level access/daemons (custom log/metrics agents installed at the OS level, kernel tuning), need maximum cost efficiency at very high sustained scale (EC2 + Spot/Reserved wins), or need extremely fast/frequent task cycling where even Fargate's faster-than-EC2-cold-boot startup is still too slow (favor Lambda instead).

**Q: How would you handle a Fargate Spot interruption for a long-running Go batch worker?**
A: Fargate Spot gives a 2-minute SIGTERM-style interruption notice (via the ECS agent) before reclaiming the task; the Go process should catch the signal, stop pulling new work, checkpoint/finish in-flight work if possible within the window, and exit cleanly so ECS can reschedule the remaining work on new capacity.
