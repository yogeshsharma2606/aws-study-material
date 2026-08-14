[← Main index](../README.md) | [Final checklist](04-final-checklist.md)

# AWS Troubleshooting Interview Drills

These are not trivia questions. Practice narrating a safe investigation: protect users first, narrow the fault domain with evidence, mitigate without destroying evidence, then prevent recurrence.

## The 6-Step Answer Shape

1. **Clarify impact and timeline** — affected users/regions/operations, start time, deploy/config changes, and whether the issue is ongoing.
2. **Stabilize** — stop a rollout, shed load, fail over, reduce concurrency, or disable a noncritical feature. State the risk of the mitigation.
3. **Follow the request/data path** — edge → compute → dependency → asynchronous work. Avoid listing random AWS consoles.
4. **Test ranked hypotheses with signals** — metrics, logs, traces, CloudTrail/config history, and service-specific events.
5. **Recover and verify** — define the metric proving recovery; drain backlogs carefully and watch downstream saturation.
6. **Prevent recurrence** — alarm, limit, test, runbook, safer deployment, capacity model, or design change.

**Principal-level signal:** coordinate owners and communications, name decision thresholds, protect the data plane, and distinguish immediate mitigation from durable correction.

## Drill 1: ECS Release Causes 5xx Errors

**Prompt:** Five minutes after an ECS deployment, ALB 5xx rises from 0.1% to 15%. CPU is normal.

**Strong answer should cover:**
- Pause/roll back using the deployment circuit breaker or prior task definition; compare old/new target groups or task revisions.
- Split ALB `HTTPCode_ELB_5XX` from `HTTPCode_Target_5XX`; inspect target health reasons and ECS stopped-task events.
- Correlate request IDs/traces with new-task logs; check readiness path, environment/secrets, port mapping, security groups, and downstream schema compatibility.
- Verify recovery through healthy target count, error rate, latency, and saturation—not “deployment succeeded.”
- Prevent with canary/blue-green traffic shifting, alarm-driven rollback, readiness tests, and expand/contract schema changes.

**Follow-up:** What if only one Availability Zone is failing?

## Drill 2: Lambda → RDS “Too Many Connections”

**Prompt:** Traffic spikes, Lambda concurrency grows, and RDS rejects connections.

**Strong answer should cover:**
- Cap reserved concurrency or buffer work with SQS to stop connection growth; protect essential database traffic.
- Compare Lambda concurrency/init duration with RDS connections, CPU, memory, lock waits, and connection acquisition latency.
- Confirm client reuse and connection lifetime; add RDS Proxy where transaction/session semantics permit pooling.
- Model the connection budget: database limit minus operational headroom divided by connections per execution environment.
- Avoid claiming RDS Proxy removes every database bottleneck; query/lock/IO capacity still matters.

**Follow-up:** When can transaction pinning reduce RDS Proxy multiplexing?

## Drill 3: SQS Backlog and Duplicate Side Effects

**Prompt:** Queue age climbs and some customers receive duplicate emails.

**Strong answer should cover:**
- Inspect age of oldest message, visible/not-visible counts, Lambda concurrency/throttles, duration, errors, DLQ depth, and downstream quotas.
- Compare processing time with visibility timeout; identify poison messages and whole-batch retries.
- Enable `ReportBatchItemFailures`; use deterministic idempotency keys at the email/business side effect.
- Scale consumers only after checking the downstream service can absorb the increased rate.
- Redrive DLQ messages in a controlled batch after fixing the cause.

**Follow-up:** How does the answer change for FIFO message groups?

## Drill 4: IAM AccessDenied After a Policy Change

**Prompt:** An ECS task can list an S3 bucket but cannot read one object prefix.

**Strong answer should cover:**
- Capture the exact action, principal ARN, object ARN, account, encryption key, and request context.
- Use CloudTrail/authorization details and IAM Policy Simulator where applicable.
- Check identity policy resource shape (`bucket` vs `bucket/*`), explicit bucket-policy deny, endpoint policy, SCP, permissions boundary/session policy, object ownership, and KMS key policy/grant for SSE-KMS.
- Do not “fix” it by adding `Action: "*", Resource: "*"`.
- Add a least-privilege regression test and policy-as-code validation.

**Follow-up:** Explain how same-account and cross-account evaluation differ.

## Drill 5: Private Workload Cannot Reach an AWS API

**Prompt:** A task in a private subnet times out calling Secrets Manager.

```mermaid
flowchart TD
    Timeout["Timeout calling AWS API"] --> DNS{"DNS resolves?"}
    DNS -->|No| DNSConfig["Check VPC DNS settings and resolver"]
    DNS -->|Yes| Route{"Valid route?"}
    Route -->|"Interface endpoint"| VPCE["Check endpoint ENIs, Private DNS, SG, policy"]
    Route -->|"NAT path"| NAT["Check NAT route, NAT health, NACLs"]
    VPCE --> Auth{"TCP works but AccessDenied?"}
    NAT --> Auth
    Auth --> IAM["Check IAM, endpoint policy, resource policy"]
```

**Strong answer should cover:** DNS resolution, route tables, endpoint type, endpoint security group, NACL ephemeral ports, NAT path, VPC Flow Logs/Reachability Analyzer, endpoint policy, and IAM. Distinguish timeout from `AccessDenied`.

## Drill 6: DynamoDB Throttling with Spare Table Capacity

**Prompt:** Requests throttle although aggregate consumed capacity is below the table limit.

**Strong answer should cover:** identify hot partition keys via Contributor Insights and access-pattern metrics; distinguish provisioned/on-demand and GSI throttling; apply jittered retries; redesign/shard skewed keys; verify that a GSI—not the base table—is the constrained resource; avoid blindly raising table capacity.

## Drill 7: Multi-Region Failover Does Not Meet RTO

**Prompt:** Route 53 health checks fail over, but users still hit the failed region for several minutes.

**Strong answer should cover:** DNS TTL and resolver/client caching, health-check interval/threshold, stale connections, data-plane readiness in the target region, replication lag/RPO, and dependency failover. Propose a measured game day and define RTO from user-observed recovery, not DNS record change.

## Drill 8: Cost Spike Without Traffic Growth

**Prompt:** AWS spend rises 40% week-over-week while request volume is flat.

**Strong answer should cover:** Cost Explorer/CUR by service, usage type, account, region, and tag; recent architecture/config changes via CloudTrail; NAT data processing, cross-AZ/cross-region transfer, CloudWatch log ingestion/retention, idle load balancers/endpoints, on-demand database/queue changes, and runaway retries. Mitigate safely, then add budgets/anomaly alerts and cost allocation ownership.

## Scoring Rubric (0–4 Per Dimension)

| Dimension | 0–1 | 2 | 3–4 |
|---|---|---|---|
| Structure | Random service list | Some ordering | Impact → mitigate → evidence → verify → prevent |
| Evidence | Guesses | Names generic logs/metrics | Names discriminating signals and expected observations |
| Safety | Risky changes | Mentions rollback | Protects users/data, preserves evidence, states mitigation risk |
| AWS depth | Incorrect/generic | Correct core service facts | Connects limits, policies, failure modes, and dependencies |
| Leadership | Individual debugging only | Mentions communication | Coordinates owners, decisions, updates, and follow-through |

**Target:** 15+/20 with no safety score below 3. After each answer, force two follow-ups: “What evidence disproves your first hypothesis?” and “What do you do in the first five minutes?”
