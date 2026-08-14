[← Back to Containers](README.md) | [Main index](../README.md)

# ECS (Elastic Container Service)

## What & Why

ECS is AWS's own container orchestrator — schedules containers ("tasks") onto compute (EC2 or Fargate), handles service-level desired-count/health/replacement, and integrates natively with ALB, IAM, CloudWatch, and Service Discovery without needing a separate control plane to operate. It's the most common way mid-size companies run containerized Go services on AWS without adopting Kubernetes.

**Real-world usage:**
- Running a fleet of Go microservices behind an ALB with rolling deployments and auto-scaling.
- Background worker services (SQS consumers) that need to run continuously as containers rather than as Lambda functions (longer execution time, heavier dependencies).
- Scheduled/one-off tasks (`RunTask`) for cron-like jobs or CI-triggered batch work, without paying for standing capacity.

## Key Concepts

- **Task definition**: JSON blueprint for one or more containers (image, CPU/memory, env vars, IAM roles, logging config, port mappings) — analogous to a Kubernetes pod spec.
- **Task**: a running instance of a task definition.
- **Service**: maintains a desired count of tasks, integrates with ALB target groups, handles rolling deployments and unhealthy task replacement.
- **Cluster**: a logical grouping of tasks/services and (if EC2 launch type) the underlying EC2 instances.
- **Launch types**: EC2 (you manage capacity, cheaper at scale, more control) vs Fargate (serverless, no instance management, higher per-unit cost).
- **Task role vs execution role**: task role = permissions the *application code* uses (e.g. S3 access); execution role = permissions ECS agent needs to pull the image and write logs. A very common interview trip-up.
- **Capacity providers**: strategy for how a cluster mixes EC2 On-Demand/Spot/Fargate/Fargate Spot to fulfill task placement.
- **Service auto scaling**: Application Auto Scaling on ECS service desired count, driven by CPU/memory/custom CloudWatch metrics or ALB request count per target.

## Go Integration (AWS SDK for Go v2)

The Go service itself is just a containerized HTTP server (identical to the App Runner example) reading config from environment variables injected by the task definition. Programmatically managing ECS (e.g. a deploy tool triggering a new deployment):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/ecs"
)

func deployNewRevision(ctx context.Context, cluster, service, taskDefArn string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := ecs.NewFromConfig(cfg)

	_, err = client.UpdateService(ctx, &ecs.UpdateServiceInput{
		Cluster:        aws.String(cluster),
		Service:        aws.String(service),
		TaskDefinition: aws.String(taskDefArn),
		ForceNewDeployment: aws.Bool(true),
	})
	return err
}
```

Running a one-off task (e.g. a DB migration job) from Go, common in CI pipelines:

```go
_, err := client.RunTask(ctx, &ecs.RunTaskInput{
	Cluster:        aws.String("prod-cluster"),
	TaskDefinition: aws.String("db-migrate:12"),
	LaunchType:     types.LaunchTypeFargate,
	NetworkConfiguration: &types.NetworkConfiguration{
		AwsvpcConfiguration: &types.AwsVpcConfiguration{
			Subnets:        []string{"subnet-abc123"},
			AssignPublicIp: types.AssignPublicIpDisabled,
		},
	},
})
```

## Implementation Patterns

- **Rolling deployment with min/max healthy percent**: ECS replaces tasks gradually (e.g. min 100%/max 200% spins up new tasks before killing old ones) — zero downtime as long as health checks are correctly configured.
- **Sidecar containers in one task**: e.g. the ECS Service Connect managed proxy, an OpenTelemetry collector, or a log-shipping agent alongside the main Go container.
- **One-off task pattern for migrations/batch jobs**: `RunTask` from CI instead of standing up a persistent service for infrequent work.
- **Blue/green via CodeDeploy**: ECS integrates with CodeDeploy for traffic-shifting blue/green deployments with automatic rollback on CloudWatch alarm breach.

## Pros & Cons

**Pros**
- Simpler mental model and lower operational overhead than Kubernetes/EKS — no control plane to reason about, tight native AWS integration (IAM roles per task, ALB target groups, CloudWatch Logs built in).
- Fargate launch type removes EC2 management entirely if desired.
- Cheaper and faster to adopt for teams already deep in the AWS ecosystem without cross-cloud portability needs.

**Cons**
- AWS-proprietary — no portability to other clouds/on-prem, unlike Kubernetes.
- Smaller ecosystem than Kubernetes: fewer third-party operators/tools, less community tooling for complex deployment strategies (canary, progressive delivery) without extra glue.
- Task definition JSON/Terraform can get verbose for teams managing many services; less mature GitOps tooling than the k8s ecosystem (ArgoCD, Flux).

## How It Wires With Other Services

```mermaid
flowchart LR
    ALB --> ECSService[ECS Service]
    ECSService --> ECR[(ECR image)]
    ECSService -- task role --> RDS[(RDS)]
    ECSService -- task role --> S3[(S3)]
    ECSService --> CWLogs[CloudWatch Logs]
    CloudMap[Cloud Map service discovery] --- ECSService
    ServiceConnect[ECS Service Connect] --- ECSService
```

- ALB target groups route HTTP traffic to tasks; ECS registers/deregisters task IPs automatically as it scales.
- Each task assumes a **task role** (least-privilege IAM) for its own AWS API calls, separate from the **execution role** used just to pull the image/write logs — mixing these up is a classic misconfiguration.
- For ECS-native service-to-service calls, prefer **ECS Service Connect** for managed discovery, traffic health, retries, and metrics. Use **VPC Lattice** when the service-network boundary spans VPCs/accounts. App Mesh reaches end of support on September 30, 2026.

## Interview Q&A

**Q: What's the difference between an ECS task role and an execution role, and why does it matter?**
A: The execution role is used by the ECS agent itself — to pull the container image from ECR and push logs to CloudWatch — before your application code even starts. The task role is assumed by your running application to call other AWS services (S3, DynamoDB, etc.). Granting application permissions to the execution role instead of the task role is a common security misconfiguration that over-privileges the ECS agent.

**Q: How do you achieve zero-downtime deployments on ECS?**
A: Configure enough temporary capacity (a common rolling setting is `minimumHealthyPercent=100`, `maximumPercent=200`; the valid maximum for `minimumHealthyPercent` is 100), ensure ALB health checks reflect readiness rather than merely process liveness, and let ECS start and register healthy replacement tasks before draining old ones. Also configure a deployment circuit breaker or CloudWatch-alarm rollback. For stronger isolation and explicit traffic shifting, use ECS blue/green deployments. The exact percentages must fit the service's desired count and available cluster/Fargate capacity.

**Q: ECS with EC2 launch type vs Fargate — how do you decide?**
A: EC2 launch type is cheaper at high, steady utilization (especially with Spot/Reserved) and gives more control (custom AMIs, instance types, bin-packing multiple tasks per instance for density). Fargate removes all instance management (patching, capacity planning) at a cost premium per vCPU/memory-hour, and is preferable for variable workloads, smaller teams, or when the ops overhead of managing a cluster isn't worth the savings.

**Q: How would you let two ECS services (in Go) discover and call each other?**
A: For a greenfield ECS design, start with ECS Service Connect: configure both services in a namespace, assign the target a client alias such as `orders:8080`, and let ECS manage discovery plus the proxy configuration and traffic metrics. Plain Cloud Map discovery remains appropriate when direct DNS discovery is sufficient. Use VPC Lattice when clients/services span VPCs or accounts. I would not propose App Mesh for new work because AWS ends its support on September 30, 2026.

**Q: A task keeps failing health checks and cycling — how do you debug it in ECS?**
A: Check the service's "stopped tasks" reason codes (often `OutOfMemoryError`, `CannotPullContainerError`, or a non-zero exit code), inspect CloudWatch Logs for the container's stdout/stderr, verify the health check command/path actually matches what the app exposes and that the grace period is long enough for the app to start, and confirm the task/execution role has the permissions the app needs (missing IAM permissions is a very common silent-crash cause).
