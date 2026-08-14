[← Main index](../README.md)

# Principal-Engineer-Level Trade-off Discussions

At the principal level, interviewers care less about "do you know the service exists" and more about "can you reason about trade-offs and defend a decision under scrutiny." This file is a set of open-ended prompts, each with the key dimensions you should touch on — not a single "correct" answer, since these genuinely depend on context you should ask clarifying questions about in a real interview.

## Cost vs Latency vs Operational Complexity

**Prompt**: "We have a Go API with unpredictable, spiky traffic (0 to 10,000 req/s within minutes). Walk me through how you'd choose the compute platform."

Key dimensions to raise:
- Lambda's per-invocation pricing and instant scale-to-zero fits the spiky pattern well, avoiding paying for idle capacity — but cold starts and the 15-minute/payload limits matter if any endpoint has heavier requirements.
- ECS/Fargate with aggressive auto-scaling can work but reacts more slowly to sudden spikes than Lambda's near-instant concurrency scaling — there's a real window where under-provisioned capacity causes request queuing/latency before ASG/service auto-scaling catches up.
- The "steady-state cost crossover" — at high enough *sustained* average utilization, even spiky-at-times traffic might be cheaper on a right-sized, autoscaled Fargate/EC2 fleet than paying Lambda's per-ms rate for the cumulative volume; this requires actually modeling expected request volume, not guessing.
- Operational complexity: Lambda has less to operate day-to-day (no cluster/scaling config) but different debugging/observability patterns (OpenTelemetry/X-Ray traces, cold-start and concurrency monitoring) than a familiar container fleet.

```mermaid
flowchart TD
    Start[Compute choice] --> Duration{"Over 15 minutes or custom runtime/networking?"}
    Duration -->|Yes| Containers[ECS/Fargate or EC2]
    Duration -->|No| Traffic{"Spiky and event-driven?"}
    Traffic -->|Yes| Lambda[Lambda]
    Traffic -->|No| Utilization{"High sustained utilization?"}
    Utilization -->|Yes| Fleet[ECS on EC2/Fargate cost model]
    Utilization -->|No| Compare["Model Lambda vs Fargate and team operating cost"]
    Lambda --> Guardrail["Set concurrency and downstream guardrails"]
    Containers --> Guardrail
    Fleet --> Guardrail
    Compare --> Guardrail
```

## Consistency Models

**Prompt**: "A junior engineer wants to use DynamoDB's eventually consistent reads everywhere to save cost. When is that safe, and when is it dangerous?"

Key dimensions to raise:
- Eventually consistent reads are ~half the cost of strongly consistent reads and usually resolve within a very short window — safe for read-heavy, latency-tolerant use cases (product catalogs, most GET endpoints) where a few-hundred-millisecond staleness window is invisible to users.
- Dangerous for read-your-own-write scenarios (a user submits a form, then the confirmation page reads the just-written data — a stale read could show the pre-write state) and for any workflow making a decision based on the read that assumes correctness (e.g. checking a balance before a debit) — those need strongly consistent reads or a different consistency strategy (conditional writes, optimistic locking) entirely.
- GSIs are *always* eventually consistent regardless of the read request's consistency setting — a common gotcha if the junior engineer assumes GSI queries can be made strongly consistent like base-table queries.
- Broader point: this is a case-by-case decision per access pattern, not a global setting — a principal engineer should push back on blanket policies ("always use X") in favor of "it depends on this specific read's semantics."

## Multi-Region Architecture

**Prompt**: "The business wants active-active multi-region for disaster recovery and latency. What actually has to change in the architecture, and what's the real cost?"

Key dimensions to raise:
- DynamoDB Global Tables give multi-region active-active replication relatively "for free" at the data layer, but introduce eventual consistency across regions and last-writer-wins conflict resolution — the application must be designed to tolerate this (or use conflict-free data types/patterns) rather than assuming single-region-style strong consistency.
- RDS/Aurora is fundamentally harder to make multi-region active-active (Aurora Global Database supports one writer region with fast-but-not-synchronous replicas in other regions — not true multi-writer) — this alone can force a "which regions can write" architectural decision.
- Route 53 latency-based routing + health-check failover handles the DNS-level routing, but actual failover speed is bounded by TTL and doesn't help with in-flight requests/connections during a region failure — set expectations honestly about RTO/RPO, don't oversell "seamless" failover.
- Real cost: not just 2x infrastructure spend — cross-region data transfer costs, the engineering cost of testing failover regularly (untested DR is not DR), and the architectural discipline required to keep both regions' deployed code/schema in sync during rollout of changes.
- The honest principal-level answer often includes: "do we actually need active-active, or would active-passive (cheaper, simpler, slower failover) satisfy the actual business requirement?" — pushing back on scope is itself a signal of seniority.

```mermaid
flowchart LR
    Users --> DNS["Route 53 / Global Accelerator"]
    DNS --> RegionA["Region A"]
    DNS --> RegionB["Region B"]
    RegionA --> DataA[(Primary or local replica)]
    RegionB --> DataB[(Standby or writable replica)]
    DataA <-->|"replication lag + conflict semantics"| DataB
    Health[External health checks] --> DNS
    GameDay["Failover game day"] -. validates .-> DNS
    GameDay -. measures .-> RTO["User-observed RTO/RPO"]
```

## Vendor Lock-In vs Managed Service Leverage

**Prompt**: "How do you think about the trade-off between using AWS-native services (DynamoDB, Step Functions, SQS) versus more portable alternatives (self-hosted Postgres, Kafka, a custom workflow engine)?"

Key dimensions to raise:
- AWS-native managed services trade portability for significantly reduced operational burden — running your own Kafka cluster well is a real, ongoing staffing cost that most teams underestimate versus using Kinesis/SQS/EventBridge.
- The "portability" argument is often more theoretical than practical for many teams — actual multi-cloud migrations are rare and expensive regardless of how "portable" your abstractions were, so optimizing heavily for hypothetical portability can be a net cost if it never materializes.
- Where lock-in genuinely matters: regulatory/contractual requirements for multi-cloud, an active/concrete near-term migration plan, or extremely high switching costs in a specific area (e.g. deeply nested Step Functions business logic that would need a full rewrite to move).
- A pragmatic middle ground: isolate AWS-specific integration code behind clean interfaces in your Go codebase (repository pattern for data access, an internal event-publishing interface wrapping SNS/EventBridge) so a future migration is a contained, scoped effort rather than a full rewrite — without paying the ongoing cost of avoiding AWS-native services altogether.

## Build vs Buy (Managed Service vs Self-Hosted/Custom)

**Prompt**: "Your team needs a caching layer. Why would you use ElastiCache instead of running Redis yourselves on EC2, and when would self-hosting actually make sense?"

Key dimensions to raise:
- ElastiCache removes patching, failover automation, and backup/restore tooling — genuinely significant ongoing toil for a self-hosted Redis cluster at any real scale.
- Self-hosting can make sense when you need Redis features/configurations ElastiCache doesn't support, need very specific version pinning for compatibility reasons, or are running at a scale/cost sensitivity where the ElastiCache premium over raw EC2 pricing is significant and you have the operational expertise to run it reliably.
- The generalizable framework: "buy" (managed service) by default; "build" only when there's a specific, articulable requirement the managed option can't meet, or a cost/scale threshold that clearly justifies the added operational investment — not because "we could" or a vague preference for control.

## Idempotency and Exactly-Once Semantics

**Prompt**: "A payment processing step needs to be 'exactly-once' — how do you actually achieve that given that almost every AWS messaging primitive is at-least-once?"

Key dimensions to raise:
- True exactly-once delivery is essentially unachievable in a distributed system in the general case (the classic "two generals" style problem) — what's actually achievable and sufficient is **idempotent processing under at-least-once delivery**, which produces the same practical outcome.
- Concretely: use a deterministic idempotency key (e.g. a client-supplied idempotency token, or the order ID) with a conditional write/unique constraint at the point of the actual side effect (charging a card) — even if the Lambda/handler is invoked twice for the same message, the second invocation's conditional write fails harmlessly (or short-circuits after checking prior state) instead of double-charging.
- FIFO SQS/SNS "exactly-once" features actually mean deduplication within a window (5 minutes) at the *queue* level, not a guarantee about your downstream side effects — the idempotency discipline at the application/business-logic layer is still required regardless of which AWS messaging primitive you use.
- This is a good moment to demonstrate you understand the difference between "the infrastructure guarantees it" (mostly a myth for exactly-once) and "the application is designed to be safe regardless" (the actually robust approach).
