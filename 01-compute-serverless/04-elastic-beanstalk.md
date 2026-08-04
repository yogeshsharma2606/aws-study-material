[← Back to Compute & Serverless](README.md) | [Main index](../README.md)

# Elastic Beanstalk

## What & Why

Elastic Beanstalk (EB) is a PaaS layer over EC2/ASG/ELB/RDS: you upload an application bundle (or container image), and it provisions and wires together the underlying infrastructure — load balancer, Auto Scaling Group, security groups, health monitoring — while still giving you access to the underlying resources if you need to customize them ("no lock-in" is AWS's pitch).

**Real-world usage:**
- Small-to-mid teams that want EC2-level control/cost without hand-rolling ASG/ALB/deployment scripts.
- Lift-and-shift of a traditional Go web app that needs a quick, low-effort path to AWS without a full container/Kubernetes investment.
- Environments where you want fast iteration (`eb deploy`) for a monolith without building CI/CD pipelines from scratch.

## Key Concepts

- **Application** and **Environment**: an application can have multiple environments (e.g. `staging`, `production`), each with its own EC2/ASG/ELB stack.
- **Platform**: the managed runtime stack (Go, Docker, Node, etc.) that EB provisions on top of Amazon Linux.
- **Environment tiers**: *Web server tier* (fronted by an ALB, handles HTTP traffic) vs *Worker tier* (pulls from an SQS queue, no public endpoint) — the worker tier is a clean way to run background Go workers without hand-wiring SQS polling infrastructure.
- **`.ebextensions`**: YAML/config files bundled with your app to customize the underlying resources (instance type, environment variables, extra security group rules).
- **Deployment policies**: All at once, Rolling, Rolling with additional batch, Immutable, Blue/Green (via swap CNAME) — trade-off between deploy speed and zero-downtime safety.
- **Under the hood**: EB is a thin orchestration layer; you can always see and directly modify the CloudFormation stack, ASG, and ALB it creates.

## Go Integration (AWS SDK for Go v2)

Beanstalk mostly doesn't require the app to call an EB-specific API — your Go binary is just a normal HTTP server. EB expects it to listen on the port specified by the `PORT` environment variable (for the Go platform):

```go
package main

import (
	"log"
	"net/http"
	"os"
)

func main() {
	port := os.Getenv("PORT")
	if port == "" {
		port = "5000"
	}
	http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
	})
	log.Fatal(http.ListenAndServe(":"+port, nil))
}
```

Managing environments programmatically (e.g. from a deploy tool) uses the `elasticbeanstalk` SDK package:

```go
client := elasticbeanstalk.NewFromConfig(cfg)
_, err := client.UpdateEnvironment(ctx, &elasticbeanstalk.UpdateEnvironmentInput{
	EnvironmentName: aws.String("go-api-prod"),
	VersionLabel:    aws.String("v1.4.2"),
})
```

## Implementation Patterns

- **Worker tier for background jobs**: point an EB worker environment at an SQS queue; EB handles the polling/dispatch, your Go binary just implements an HTTP endpoint EB calls per message (internally EB uses a local daemon to pull SQS and POST to your app).
- **Immutable deployments** for zero-downtime, fully-tested-before-cutover releases: EB spins up a full parallel ASG with the new version, health-checks it, then swaps traffic — most expensive but safest deployment policy.
- **`.ebextensions` for infra-as-code-lite**: keep small customizations (instance type, extra IAM policy, cron via container commands) versioned alongside the app rather than manually clicking in the console.

## Pros & Cons

**Pros**
- Fastest path from "Go binary" to a production-grade, load-balanced, auto-scaled deployment without hand-building ASG/ALB/CloudWatch alarms.
- No lock-in: the underlying EC2/ALB/ASG resources are visible and directly editable/exportable to plain CloudFormation.
- Built-in health dashboard, log aggregation, and easy environment cloning (great for spinning up a matching staging env).

**Cons**
- Considered somewhat dated next to ECS/Fargate/Lambda for new greenfield architectures — less flexible for microservices/event-driven designs.
- Deploys are slower than container-native platforms (App Runner, Fargate) since it's still provisioning/updating EC2 instances underneath.
- Config drift risk: manual console changes to the underlying ASG/ALB can get silently reverted or conflict on the next `eb deploy`.
- Less fine-grained scaling/cost control than assembling ECS + ALB yourself, and less "serverless" simplicity than App Runner.

## How It Wires With Other Services

```mermaid
flowchart LR
    R53[Route 53] --> ALB[ALB - managed by EB]
    ALB --> ASG[EC2 ASG - managed by EB]
    ASG --> RDS[(RDS)]
    SQS[SQS Queue] --> Worker[EB Worker Tier]
    Worker --> RDS
    ASG --> CW[CloudWatch Logs/Health]
```

- Web tier environments are a managed ALB + ASG, same wiring as [EC2](01-ec2.md) but provisioned/updated for you.
- Worker tier environments consume an SQS queue directly — a good fit when you want background processing without adopting Lambda or hand-rolling a polling loop.
- Environment variables (DB connection strings, feature flags) are typically injected via the EB console/CLI or pulled from Secrets Manager/Parameter Store at boot.

## Interview Q&A

**Q: Why would a team choose Elastic Beanstalk over ECS/Fargate or Lambda in 2026?**
A: Mostly for simplicity and speed when the team doesn't want to invest in container orchestration or serverless event-driven design — a straightforward Go monolith/API that needs EC2-level control (long-lived connections, specific instance types) but doesn't want to hand-build ASG/ALB/CloudWatch wiring. It's less common for new greenfield architectures now that Fargate/App Runner cover the "don't manage servers" need with more flexibility.

**Q: How do you achieve zero-downtime deploys on Elastic Beanstalk?**
A: Choose "Immutable" or "Blue/Green" deployment policy — Immutable stands up a full new ASG behind the same ALB, health-checks it, then shifts traffic and terminates the old one only after success, so a bad deploy never touches production traffic. Rolling deployments are faster/cheaper but briefly run mixed versions and are riskier for breaking schema/API changes.

**Q: How would you run background Go workers in an EB-based application without adding a new service?**
A: Use an EB Worker Tier environment pointed at an SQS queue — EB's internal daemon polls SQS and delivers messages to your app via local HTTP POST, so your Go code just implements a handler; EB manages the polling/visibility timeout interplay.

**Q: What's a common failure mode teams hit with `.ebextensions` and how do you avoid it?**
A: Manual console changes to the underlying ASG/ALB/security groups get silently overwritten or conflict on the next deploy because EB reconciles based on its own config, not what's in the console. Fix by treating `.ebextensions` (or the exported CloudFormation template) as the single source of truth and avoiding manual console edits to managed resources.
