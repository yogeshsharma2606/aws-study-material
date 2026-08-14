[← Main index](../README.md)

# System Design Scenarios

Practice these out loud, not just by reading. For each, the goal is to narrate: entry point -> compute -> data store -> async/eventing -> observability/security, and to proactively raise 2-3 trade-offs before the interviewer asks. Each scenario links back to the relevant category/pattern files for deeper review.

## Scenario 1: URL Shortener

**Requirements**: Given a long URL, return a short code; given a short code, redirect to the original URL. High read:write ratio, needs low-latency redirects, needs to scale to millions of URLs.

**Proposed architecture**:

```mermaid
flowchart LR
    Client --> CF[CloudFront]
    CF --> APIGW[API Gateway]
    APIGW --> Lambda[Lambda - Go]
    Lambda --> Cache[(ElastiCache)]
    Cache -- miss --> DDB[(DynamoDB)]
    Lambda -- write path --> DDB
```

- **Data model**: DynamoDB, partition key = short code, single `GetItem` for redirect lookups — see [DynamoDB](../04-database/01-dynamodb.md).
- **Short code generation**: base62-encode an auto-incrementing counter (DynamoDB atomic counter, or a pre-allocated range per Lambda instance to reduce contention) or a hash of the URL with collision handling.
- **Read optimization**: ElastiCache in front of DynamoDB for hot URLs (a small fraction of URLs get most traffic — classic power-law distribution), or rely on DynamoDB's own single-digit-ms latency and skip the cache for simplicity, discussing the trade-off explicitly.
- **Talking points**: why DynamoDB over RDS here (simple key-based access pattern, need for massive read scale); why Lambda over ECS (spiky, unpredictable traffic; redirect logic is tiny and stateless); how you'd handle custom/vanity short codes (conditional write with `attribute_not_exists`); analytics on click-through (fire an event to Kinesis/EventBridge on redirect, don't block the redirect response on it).

## Scenario 2: Distributed Rate Limiter

**Requirements**: Limit each API client to N requests per time window, enforced consistently across a horizontally scaled fleet of Go service instances.

**Proposed architecture**:

```mermaid
flowchart LR
    Client --> ALB
    ALB --> ECS[ECS - Go API instances]
    ECS --> Redis[(ElastiCache Redis)]
```

- **Core mechanism**: atomic `INCR` + `EXPIRE` on a key scoped to `clientID:windowTimestamp` — see [ElastiCache](../04-database/03-elasticache.md) implementation pattern.
- **Fixed window vs sliding window**: fixed window (simple, but allows bursting at window boundaries) vs sliding window log/counter (Redis sorted sets, more accurate, more expensive) — a genuine trade-off to present.
- **Where to enforce it**: at the edge (WAF rate-based rules, coarse, IP-based) vs at the application layer (Redis-based, fine-grained, per-API-key) — layer both for defense in depth, referencing [WAF](../07-security-identity/05-waf.md).
- **Talking points**: why Redis and not DynamoDB for this (Redis's atomic `INCR` + microsecond latency fits a hot-path check better than DynamoDB's conditional writes for this specific access pattern); what happens if Redis is briefly unavailable (fail open vs fail closed is a genuine product decision, not just a technical one); how this changes in a multi-region deployment (per-region rate limiting vs a global counter requiring cross-region consistency, usually not worth the complexity — accept per-region limits instead).

## Scenario 3: Real-Time Notification System

**Requirements**: Send push/email/SMS notifications to users in response to events across the system (order shipped, comment reply, etc.), at scale, with retries and no notification storms.

**Proposed architecture**:

```mermaid
flowchart LR
    Services["Various Go Microservices"] --> EventBridge
    EventBridge -- rule per event type --> SNS[SNS Topic per channel type]
    SNS --> SQSPush[(SQS - Push)]
    SNS --> SQSEmail[(SQS - Email)]
    SQSPush --> LambdaPush[Lambda - Push via mobile platform endpoint]
    SQSEmail --> LambdaEmail[Lambda - Email via SES]
    LambdaPush --> DDB[(DynamoDB - notification preferences/dedup)]
```

- **Fan-in from many producers**: use [EventBridge](../06-messaging-event-driven/03-eventbridge.md) as the shared bus so any service can emit a "notify user" intent without coupling to the notification system's internals.
- **Fan-out by channel**: SNS + SQS per channel (push, email, SMS) gives each channel its own durable buffer/retry/DLQ, independent of the others — see [SNS](../06-messaging-event-driven/02-sns.md) fan-out pattern.
- **Deduplication/preference check**: before sending, check a DynamoDB table for user preferences (opted out of a channel?) and recent-send dedup (avoid double-notifying if an event is delivered twice, given at-least-once delivery).
- **Talking points**: how you avoid a "notification storm" from a bulk event (e.g. batch job touching 100k orders) — rate-limit sends per user or per time window, possibly via a token-bucket in Redis; why not call SES/SNS-push directly from the originating service (decoupling — the orders service shouldn't need to know about notification channel implementation details or handle their retry/failure logic itself).

## Scenario 4: Order Processing / Fulfillment Pipeline

**Requirements**: Process an order through inventory reservation, payment, and shipping, with correct compensation if any step fails, and full auditability of what happened.

**Proposed architecture**:

```mermaid
flowchart LR
    API[API Gateway] --> SF[Step Functions]
    SF --> Reserve[Reserve inventory]
    Reserve --> Charge[Charge payment]
    Charge --> Ship[Create shipment]
    Charge -->|declined| Release[Release inventory]
    Ship -->|failed| Refund[Refund payment]
    Refund --> Release
    SF --> Audit[(Execution history)]
```

See the full [saga/orchestration pattern](../09-architecture-patterns/05-saga-orchestration.md) for retries, technical errors, business-decline Choice states, and compensation details.

- **Talking points**: orchestration (Step Functions, centralized visibility) vs choreography (EventBridge, independent services) — be ready to argue both sides and state which you'd pick and why for *this specific* business-critical, compliance-sensitive process (orchestration, for the audit trail and explicit compensation logic); how you'd test the compensation paths (this is often skipped — emphasize you'd explicitly test failure injection at each step, not just the happy path); how you'd handle a step that's genuinely non-reversible (e.g. an email already sent) — some actions can't be perfectly compensated, only mitigated (send a follow-up "disregard previous email" notice).

## Scenario 5: Multi-Tenant SaaS Data Isolation

**Requirements**: A B2B SaaS platform where each customer's (tenant's) data must be strictly isolated from every other tenant's, at both the application and infrastructure level.

**Proposed architecture options** (present as a spectrum, not one answer):

```mermaid
flowchart TD
    Request[Authenticated request] --> TenantContext[Tenant context]
    TenantContext --> Choice{Isolation requirement}
    Choice -->|"highest isolation / highest cost"| Silo["Silo: account + data store + key per tenant"]
    Choice -->|"balanced isolation / operations"| Bridge["Bridge: shared compute + isolated data"]
    Choice -->|"highest density / strongest app controls"| Pool["Pool: shared compute + tenant-keyed rows/items"]
    Silo --> Audit[Central audit and policy controls]
    Bridge --> Audit
    Pool --> Audit
```

- **Silo model**: separate AWS account (or at minimum separate database/KMS key) per tenant — strongest isolation, highest operational overhead, justified for large enterprise customers with strict compliance requirements.
- **Pool model with logical isolation**: shared infrastructure, tenant ID as a partition key/row-level filter in every query (DynamoDB partition key prefix, or RDS row-level security), separate KMS keys per tenant for cryptographic isolation of at-rest data — see [KMS](../07-security-identity/02-kms.md) per-tenant key pattern for instant revocation.
- **Bridge model**: shared compute, isolated data stores (e.g. per-tenant DynamoDB table or RDS schema) for a middle ground between operational simplicity and isolation strength.
- **Talking points**: why per-tenant KMS keys enable "cryptographic shredding" (instant, provable data access revocation for an offboarded tenant without hunting down every row); how IAM roles/policies would need tenant-scoping (e.g. a Lambda authorizer injecting tenant context that downstream services trust, versus re-validating on every call); how you'd catch a bug that leaks one tenant's data to another in code review (automated tests asserting every query includes a tenant filter; a linter/static-analysis rule flagging queries without one) — this is exactly the kind of judgment-call question principal engineers are expected to reason through out loud, not just recite a memorized "right answer."
