# AWS + Golang Interview Study Material

A structured, self-contained study repo for **Principal Engineer / Senior Golang Developer** interviews where AWS knowledge is expected. It covers 8 AWS service categories (5 services each, 40 services total), each with real-world usage, Go (AWS SDK for Go v2) integration examples, implementation patterns, pros/cons, and diagrams of how services wire together — plus dedicated architecture-pattern and interview-prep sections.

This is not an exhaustive AWS reference. It is a *focused, interview-oriented* pass: what actually gets asked, why it's asked, and how to talk about it with the depth expected at a senior/principal level (trade-offs, failure modes, cost, and operational reality — not just API syntax).

## Who This Is For

- Senior/Staff/Principal Golang engineers interviewing for roles where they'll design or operate systems on AWS.
- Engineers who know Go well but need to refresh AWS breadth + the specific vocabulary interviewers expect.
- Anyone who wants a single git-publishable set of Markdown notes to review end-to-end before an interview loop.

## How Each Service File Is Structured

Every service `.md` file (40 of them) follows the same template so you can skim consistently:

1. **What & Why** — the problem the service solves, plus 2-3 real-world usage scenarios.
2. **Key Concepts** — the vocabulary/features an interviewer expects you to know cold.
3. **Go Integration (AWS SDK for Go v2)** — a minimal, realistic code snippet showing client setup + one core operation.
4. **Implementation Patterns** — named patterns you can reference in a design discussion.
5. **Pros & Cons** — including cost and operational trade-offs, not just feature lists.
6. **How It Wires With Other Services** — a small diagram + explanation of the most common integrations.
7. **Interview Q&A** — the questions that actually come up, answered at the depth a senior/principal candidate should give (trade-offs, not definitions).

Category `README.md` files give the category's "big picture" and link to its 5 services. The last two sections (`09-architecture-patterns`, `10-interview-prep`) are cross-cutting and tie everything together.

## Suggested Study Order & Timeline

A ~3-week pace assuming ~1-1.5 hrs/day. Compress as needed — the order matters more than the calendar.

| Week | Days | Focus |
|---|---|---|
| 1 | 1-2 | [Compute & Serverless](01-compute-serverless/README.md), [Containers](02-containers/README.md) |
| 1 | 3-4 | [Storage](03-storage/README.md), [Database](04-database/README.md) |
| 1 | 5-7 | [Networking & API](05-networking-api/README.md), [Messaging & Event-Driven](06-messaging-event-driven/README.md) |
| 2 | 1-2 | [Security & Identity](07-security-identity/README.md), [Observability & DevOps/IaC](08-observability-devops-iac/README.md) |
| 2 | 3-5 | [Architecture Patterns](09-architecture-patterns/) — this is where isolated services click into systems |
| 2 | 6-7 | Re-read weak categories; start [Interview Prep](10-interview-prep/) quick-fire Q&A |
| 3 | 1-3 | [System design scenarios](10-interview-prep/02-system-design-scenarios.md) — practice out loud |
| 3 | 4 | [Principal-engineer trade-offs](10-interview-prep/03-principal-engineer-tradeoffs.md) |
| 3 | 5 | [Troubleshooting drills](10-interview-prep/05-troubleshooting-drills.md) + [behavioral/leadership stories](10-interview-prep/06-behavioral-leadership.md) |
| 3 | 6-7 | [Final checklist](10-interview-prep/04-final-checklist.md), two timed mocks, rest |

**Rule of thumb for the interview itself:** for any service, be ready to answer "why this and not X", "what breaks at 10x scale", and "what does this cost". That's the senior/principal bar — knowing the API is table stakes.

## Full Table of Contents

### 01 — [Compute & Serverless](01-compute-serverless/README.md)
- [EC2](01-compute-serverless/01-ec2.md)
- [Lambda](01-compute-serverless/02-lambda.md)
- [AWS Batch](01-compute-serverless/03-aws-batch.md)
- [Elastic Beanstalk](01-compute-serverless/04-elastic-beanstalk.md)
- [App Runner](01-compute-serverless/05-app-runner.md)

### 02 — [Containers](02-containers/README.md)
- [ECS](02-containers/01-ecs.md)
- [EKS](02-containers/02-eks.md)
- [Fargate](02-containers/03-fargate.md)
- [ECR](02-containers/04-ecr.md)
- [ECS Service Connect / VPC Lattice (and App Mesh migration)](02-containers/05-app-mesh.md)

### 03 — [Storage](03-storage/README.md)
- [S3](03-storage/01-s3.md)
- [EBS](03-storage/02-ebs.md)
- [EFS](03-storage/03-efs.md)
- [S3 Glacier](03-storage/04-s3-glacier.md)
- [FSx](03-storage/05-fsx.md)

### 04 — [Database](04-database/README.md)
- [DynamoDB](04-database/01-dynamodb.md)
- [RDS / Aurora](04-database/02-rds-aurora.md)
- [ElastiCache](04-database/03-elasticache.md)
- [DocumentDB](04-database/04-documentdb.md)
- [Redshift](04-database/05-redshift.md)

### 05 — [Networking & API](05-networking-api/README.md)
- [VPC](05-networking-api/01-vpc.md)
- [ELB (ALB/NLB)](05-networking-api/02-elb-alb-nlb.md)
- [API Gateway](05-networking-api/03-api-gateway.md)
- [CloudFront](05-networking-api/04-cloudfront.md)
- [Route 53](05-networking-api/05-route53.md)

### 06 — [Messaging & Event-Driven](06-messaging-event-driven/README.md)
- [SQS](06-messaging-event-driven/01-sqs.md)
- [SNS](06-messaging-event-driven/02-sns.md)
- [EventBridge](06-messaging-event-driven/03-eventbridge.md)
- [Kinesis](06-messaging-event-driven/04-kinesis.md)
- [Step Functions](06-messaging-event-driven/05-step-functions.md)

### 07 — [Security & Identity](07-security-identity/README.md)
- [IAM](07-security-identity/01-iam.md)
- [KMS](07-security-identity/02-kms.md)
- [Secrets Manager](07-security-identity/03-secrets-manager.md)
- [Cognito](07-security-identity/04-cognito.md)
- [WAF](07-security-identity/05-waf.md)

### 08 — [Observability & DevOps/IaC](08-observability-devops-iac/README.md)
- [CloudWatch](08-observability-devops-iac/01-cloudwatch.md)
- [X-Ray](08-observability-devops-iac/02-xray.md)
- [CloudTrail](08-observability-devops-iac/03-cloudtrail.md)
- [CloudFormation / CDK](08-observability-devops-iac/04-cloudformation-cdk.md)
- [CI/CD (CodePipeline/CodeBuild/CodeDeploy)](08-observability-devops-iac/05-cicd-codepipeline.md)

### 09 — [Architecture Patterns](09-architecture-patterns/)
- [Serverless REST API pattern](09-architecture-patterns/01-serverless-api-pattern.md)
- [Event-driven microservices](09-architecture-patterns/02-event-driven-microservices.md)
- [Containerized web app](09-architecture-patterns/03-containerized-web-app.md)
- [Data pipeline: batch vs stream](09-architecture-patterns/04-data-pipeline-batch-stream.md)
- [Saga / orchestration with Step Functions](09-architecture-patterns/05-saga-orchestration.md)
- [Security wiring (cross-cutting)](09-architecture-patterns/06-security-wiring-cross-cutting.md)

### 10 — [Interview Prep](10-interview-prep/)
- [Quick-fire Q&A by category](10-interview-prep/01-quickfire-qa-by-category.md)
- [System design scenarios](10-interview-prep/02-system-design-scenarios.md)
- [Principal-engineer trade-offs](10-interview-prep/03-principal-engineer-tradeoffs.md)
- [Final checklist](10-interview-prep/04-final-checklist.md)
- [Troubleshooting drills](10-interview-prep/05-troubleshooting-drills.md)
- [Behavioral and leadership interview bank](10-interview-prep/06-behavioral-leadership.md)

## Conventions Used Throughout

- All Go examples use **AWS SDK for Go v2** (`github.com/aws/aws-sdk-go-v2/...`), the current standard — not the deprecated v1.
- Diagrams are Mermaid, renderable directly on GitHub.
- "Pros & Cons" sections are written for someone who has to defend an architecture decision in an interview, not marketing copy.
- Code snippets are intentionally minimal (happy-path, no full error handling) to keep focus on the AWS integration shape — add retries/logging/context timeouts in real code.
- Time-sensitive service guidance should include a **verified date** and an official AWS source. Treat remembered quotas as defaults, not timeless constants.
