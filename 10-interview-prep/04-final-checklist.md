[← Main index](../README.md)

# Final Review Checklist

A one-page pass for the day before (or morning of) your interview. If you can confidently talk through every line here for 30-60 seconds without notes, you're in good shape.

## Per-Category "Can I Explain This Out Loud" Check

- [ ] [Compute & Serverless](../01-compute-serverless/README.md): EC2 vs Lambda vs Fargate vs App Runner — when each wins, and why Go's runtime characteristics matter for Lambda specifically.
- [ ] [Containers](../02-containers/README.md): ECS vs EKS decision criteria; task role vs execution role; IRSA in one sentence.
- [ ] [Storage](../03-storage/README.md): S3 consistency model (strong, not eventual); EBS vs EFS access model difference; the Glacier retrieval-latency trap.
- [ ] [Database](../04-database/README.md): why DynamoDB doesn't have RDS's connection problem; RDS Multi-AZ vs read replicas; when Redshift, not RDS, is the right analytics answer.
- [ ] [Networking & API](../05-networking-api/README.md): what makes a subnet "public"; Security Group vs NACL; ALB vs NLB; HTTP API vs REST API.
- [ ] [Messaging & Event-Driven](../06-messaging-event-driven/README.md): SQS vs SNS vs EventBridge vs Kinesis, all four, crisply distinguished; why at-least-once delivery demands idempotent consumers.
- [ ] [Security & Identity](../07-security-identity/README.md): IAM role vs user; envelope encryption in your own words; Cognito User Pool vs Identity Pool.
- [ ] [Observability & DevOps/IaC](../08-observability-devops-iac/README.md): OpenTelemetry instrumentation vs X-Ray/CloudWatch backends; what traces show that aggregate metrics cannot; CloudTrail vs CloudWatch; what triggers deployment rollback.

## Cross-Cutting Themes to Have Ready

- [ ] **A go-to serverless architecture**: API Gateway -> Lambda -> DynamoDB -> SQS, and why each piece is there (see [serverless API pattern](../09-architecture-patterns/01-serverless-api-pattern.md)).
- [ ] **A go-to containerized architecture**: ALB -> ECS/Fargate -> RDS + ElastiCache, and why each piece is there (see [containerized web app pattern](../09-architecture-patterns/03-containerized-web-app.md)).
- [ ] **Least privilege in practice**: be ready to describe a specific IAM policy you'd write (scoped to a resource ARN, not a wildcard) rather than just saying "least privilege" as a buzzword.
- [ ] **Idempotency**: be ready to sketch the conditional-write pattern from memory for at least one data store (DynamoDB `ConditionExpression`, or a unique constraint in Postgres).
- [ ] **One saga/compensation example**: be able to narrate the order-fulfillment saga end-to-end, including what happens when step 3 of 4 fails (see [saga pattern](../09-architecture-patterns/05-saga-orchestration.md)).
- [ ] **One multi-region trade-off**: be ready to push back on "let's just go multi-region active-active" with the real costs (replication consistency, cost, testing burden) — see [principal-engineer trade-offs](03-principal-engineer-tradeoffs.md).

## Go-Specific AWS Integration Points

- [ ] `config.LoadDefaultConfig` and the default credential provider chain — explain how it picks up the right credentials on EC2/ECS/Lambda/EKS without code changes.
- [ ] Reusing SDK clients across Lambda warm invocations (`init()` / package-level vars, not creating a new client per invocation).
- [ ] Graceful shutdown pattern (`SIGTERM` handling + `http.Server.Shutdown`) coordinated with ALB/ECS deregistration delay.
- [ ] Idiomatic error handling for AWS SDK v2 calls (checking for specific error types via `errors.As` against service-specific error types, e.g. `*types.ConditionalCheckFailedException`).
- [ ] Structured logging (`log/slog` with a JSON handler) so CloudWatch Logs Insights can query your logs effectively.

## Questions to Ask the Interviewer (Shows Principal-Level Thinking)

- [ ] "What does your current AWS architecture look like, and what's the biggest pain point in it today?"
- [ ] "Is the team's Go usage mostly greenfield services, or maintaining/migrating existing systems?"
- [ ] "What's the team's approach to infrastructure-as-code — CDK, Terraform, or something else?"
- [ ] "How does the team currently handle [a relevant topic that came up in the interview, e.g. multi-region, observability, cost management]?"

## Troubleshooting and Behavioral Readiness

- [ ] Complete at least three [troubleshooting drills](05-troubleshooting-drills.md) aloud using impact → stabilize → evidence → recover → prevent; score 15+/20.
- [ ] Prepare 6–8 real stories using the [behavioral/leadership story bank](06-behavioral-leadership.md), including an incident, disagreement, migration, failure, and cross-team initiative.
- [ ] Every story has concrete scale, your personal decision/actions, a measured result, and a specific reflection—not only “we delivered.”
- [ ] Practice two adversarial follow-ups per technical answer: “what evidence would disprove that?” and “what changes at 10x scale or during a dependency failure?”
- [ ] For current-service questions, state that App Mesh is end-of-support in September 2026 and that new tracing instrumentation should use OpenTelemetry rather than the retiring X-Ray SDKs.

## Day-Of Reminders

- Narrate trade-offs out loud even when not explicitly asked — "I'd use X here, though Y would be a reasonable alternative if [condition]" is a stronger answer than a flat "use X."
- When unsure of an exact service limit/number, say so honestly and reason about the *shape* of the constraint instead of guessing a specific number confidently and being wrong.
- For system design questions, state assumptions explicitly before diving into the architecture (traffic volume, consistency requirements, latency budget) — this is expected at the senior/principal level and shows structured thinking.
- It's fine (and often better) to say "it depends on X" and then explain both branches, rather than forcing a single confident answer to a genuinely context-dependent question.
