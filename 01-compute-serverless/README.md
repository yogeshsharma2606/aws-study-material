[← Back to main index](../README.md)

# Category 01: Compute & Serverless

Compute is the "where does my code run" question. AWS gives you a spectrum from full control (EC2) to zero server management (Lambda), and interviewers use compute questions to see if you know **when to move along that spectrum** and why — not just which service exists.

## Why This Matters for a Principal/Senior Golang Role

Go is used across this entire spectrum: long-running services on EC2, event-driven functions on Lambda, batch jobs on AWS Batch, and PaaS deployments on Elastic Beanstalk/App Runner. You'll be expected to justify compute choices in terms of **cold start, concurrency model, cost at scale, and operational burden** — all areas where Go's characteristics (fast startup, small binaries, goroutines) directly affect the decision.

## The Compute Spectrum

```mermaid
flowchart LR
    EC2["EC2\n(full control, IaaS)"] --> EB["Elastic Beanstalk\n(managed EC2 fleet, PaaS)"]
    EB --> AR["App Runner\n(fully managed containers)"]
    AR --> Lambda["Lambda\n(FaaS, no server)"]
    Batch["AWS Batch\n(managed batch scheduling on EC2/Fargate)"]
```

- **EC2**: you manage the OS, scaling, patching. Maximum control, maximum ops burden.
- **Elastic Beanstalk**: AWS manages the EC2 fleet/ASG/load balancer for you; you just push code.
- **App Runner**: give it a container or source repo, it handles build, deploy, scaling, HTTPS.
- **Lambda**: pure function execution, billed per invocation/ms, scales to zero.
- **AWS Batch**: not really "always-on" compute — it's a scheduler that runs jobs on EC2 or Fargate for you.

## Services in This Category

| Service | One-line role |
|---|---|
| [EC2](01-ec2.md) | Raw virtual machines — the foundation everything else is built on |
| [Lambda](02-lambda.md) | Event-driven functions, the backbone of serverless architectures |
| [AWS Batch](03-aws-batch.md) | Managed scheduling for large-scale batch/HPC-style jobs |
| [Elastic Beanstalk](04-elastic-beanstalk.md) | PaaS wrapper around EC2 + ASG + ELB for quick deploys |
| [App Runner](05-app-runner.md) | Fully managed container/source-to-URL deployment |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart TD
    R53["Route 53"] --> CF["CloudFront"]
    CF --> ALB["ALB"]
    ALB --> EC2svc["EC2 / Elastic Beanstalk"]
    APIGW["API Gateway"] --> Lambda["Lambda"]
    Lambda --> DDB["DynamoDB"]
    EC2svc --> RDS["RDS"]
    S3["S3 event"] --> Lambda
    SQS["SQS"] --> Lambda
    EventBridge["EventBridge rule"] --> Batch["AWS Batch job"]
```

Compute services are rarely the interview's end goal — they're the glue between an entry point (API Gateway, ALB, an event source) and a data store. Expect follow-up questions like "your Lambda needs to call RDS — what's the connection pooling problem and how do you solve it?" (see [RDS Proxy discussion](../04-database/02-rds-aurora.md)).

Continue to: [EC2 →](01-ec2.md)
