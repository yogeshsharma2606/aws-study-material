[← Main index](../README.md)

# Quick-Fire Q&A by Category

A rapid review pass — short question, short answer, organized by category. Use this for a final skim before an interview, not as your first learning pass (go through the full category files for that). If any answer doesn't immediately make sense, go back to the linked category file for the full explanation.

## [Compute & Serverless](../01-compute-serverless/README.md)

- **EC2 vs Lambda for a Go service?** EC2 for predictable steady load, long-lived connections, no cold starts; Lambda for spiky/event-driven, pay-per-use, zero idle cost.
- **Why is Go good for Lambda specifically?** Compiled static binary, no VM/interpreter warm-up, minimal cold start relative to JVM/Node runtimes.
- **What's the Lambda + RDS connection problem?** Lambda concurrency can exceed RDS `max_connections`; fix with RDS Proxy.
- **ECS EC2 launch type vs Fargate?** EC2 cheaper at high steady utilization with bin-packing/Spot; Fargate removes all instance management at a cost premium.
- **When would you use AWS Batch over Fargate directly?** When you need queuing, prioritization, and dependency-aware scheduling across many jobs, not just running a few long-lived services.

## [Containers](../02-containers/README.md)

- **ECS vs EKS?** ECS = simpler, AWS-native, lower ops overhead; EKS = full Kubernetes ecosystem, portability, higher complexity.
- **Task role vs execution role (ECS)?** Execution role = ECS agent pulls image/writes logs; task role = your app's own AWS permissions.
- **How do EKS pods get AWS permissions?** IRSA — ServiceAccount annotated with an IAM role ARN, exchanged via OIDC/STS.
- **Why does every Fargate task get its own ENI?** `awsvpc` networking mode gives per-task network isolation, same security-group model as an EC2 instance.
- **Service Connect vs VPC Lattice?** Service Connect is the simpler ECS-native choice for discovery/connectivity/metrics; VPC Lattice is a broader service network across VPCs/accounts and mixed compute. App Mesh is migration-only because support ends September 30, 2026.

## [Storage](../03-storage/README.md)

- **Is S3 eventually or strongly consistent?** Strongly consistent (since Dec 2020) for all operations.
- **EBS vs EFS?** EBS = single-attach block storage, AZ-bound; EFS = multi-attach shared NFS, multi-AZ.
- **What's the risk with Glacier lifecycle policies?** Early-deletion charges if data is removed/transitioned before the minimum duration commitment; retrieval isn't instant or free.
- **When would you use FSx over EFS?** Windows/SMB/AD requirements, NetApp ONTAP feature parity, or Lustre-class HPC throughput EFS can't provide.

## [Database](../04-database/README.md)

- **Why doesn't DynamoDB have RDS's connection-exhaustion problem?** It's accessed over stateless HTTPS requests, not persistent TCP connections with a fixed per-instance ceiling.
- **RDS Multi-AZ vs read replicas?** Multi-AZ = availability (sync standby, auto-failover, not readable in standard mode); read replicas = read scaling (async, must route manually).
- **Cache-aside pattern in one sentence?** Check cache first; on miss, read from DB, populate cache with TTL, return.
- **DynamoDB vs DocumentDB for document-shaped data?** DynamoDB for serverless scale and access-pattern-driven design; DocumentDB when you specifically need MongoDB query/aggregation compatibility.
- **Why can't you run heavy analytics directly against your OLTP database?** Resource/lock contention with transactional traffic; use Redshift (columnar, MPP) instead.

## [Networking & API](../05-networking-api/README.md)

- **Public vs private subnet — what actually makes the difference?** The route table: public has a route to an Internet Gateway, private doesn't.
- **Security Group vs NACL?** SG = stateful, resource-level, allow-only; NACL = stateless, subnet-level, allow+deny.
- **HTTP API vs REST API (API Gateway)?** HTTP API = cheaper/simpler/faster, covers most cases; REST API = more features (VTL, API keys, private APIs).
- **ALB vs NLB?** ALB = L7, content-based routing, HTTP/WebSocket; NLB = L4, extreme throughput/low latency, static IP, any TCP/UDP protocol.
- **Why is DNS-based failover slower than a load balancer's?** Bound by client/resolver TTL caching, not just detection time.

## [Messaging & Event-Driven](../06-messaging-event-driven/README.md)

- **SQS vs SNS?** SQS = point-to-point queue (one consumer group); SNS = pub/sub fan-out (many subscribers).
- **SNS vs EventBridge?** SNS = subscription-based to a fixed topic; EventBridge = content-based routing across many producers/consumers, plus archive/replay.
- **Why must SQS/SNS consumers be idempotent?** At-least-once delivery — duplicates are possible.
- **Kinesis vs SQS?** Kinesis = ordered, replayable log, multiple independent consumers; SQS = consume-once queue.
- **Standard vs Express Step Functions workflows?** Standard = exactly-once, long-running, full audit history; Express = high-volume, short-duration, at-least-once, cheaper at scale.

## [Security & Identity](../07-security-identity/README.md)

- **IAM role vs IAM user?** Role = temporary STS-issued credentials, recommended for workloads; user = long-lived credentials, discouraged for services.
- **What is envelope encryption?** Generate a data key via KMS, encrypt data locally with it, store only the KMS-encrypted data key.
- **Secrets Manager vs Parameter Store?** Secrets Manager = automatic rotation + resource policies, costs more; Parameter Store = cheaper, simpler, no built-in rotation.
- **Cognito User Pool vs Identity Pool?** User Pool = authentication (issues JWTs); Identity Pool = exchanges identity for temporary AWS IAM credentials.
- **Is WAF a substitute for secure coding?** No — defense-in-depth layer, not a replacement for parameterized queries/input validation.

## [Observability & DevOps/IaC](../08-observability-devops-iac/README.md)

- **Why structured (JSON) logs?** Enables CloudWatch Logs Insights queries and metric filters without brittle regex parsing.
- **What does X-Ray give you that CloudWatch metrics don't?** Per-request, cross-service trace showing exactly where time/errors occur in a multi-hop chain.
- **CloudTrail vs CloudWatch?** CloudTrail = who did what AWS API call, when (audit); CloudWatch = what is my application doing (logs/metrics/alarms).
- **CloudFormation/CDK vs Terraform?** CFN/CDK = AWS-native, built-in rollback/drift detection, no separate state file; Terraform = multi-cloud, larger module ecosystem.
- **What does CodeDeploy's automatic rollback rely on?** A CloudWatch alarm breaching during/after a canary/blue-green traffic shift.
