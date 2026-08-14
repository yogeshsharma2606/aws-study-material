[← Back to Compute & Serverless](README.md) | [Main index](../README.md)

# Lambda

## What & Why

Lambda runs your code in response to events without you provisioning or managing servers. You pay per invocation and per ms of execution (plus memory allocated). It's the backbone of most modern "serverless" AWS architectures and one of the most frequently asked-about services in senior Go interviews because it forces you to reason about statelessness, cold starts, and concurrency limits.

**Real-world usage:**
- API backends behind API Gateway/ALB for low-to-moderate, spiky traffic.
- Event processors reacting to S3 uploads, DynamoDB Streams, SQS messages, EventBridge rules.
- Glue code / fan-out workers in data pipelines (resize an image, transform a record, send a notification).
- Scheduled jobs (via EventBridge Scheduler) replacing cron servers.

## Key Concepts

- **Execution model**: each concurrent invocation gets its own isolated execution environment (microVM via Firecracker). Environments are reused ("warm") across sequential invocations of the same environment, but a new one is created ("cold start") when concurrency increases.
- **Cold start**: Go has one of the *fastest* cold starts among Lambda runtimes (compiled binary, no VM/interpreter warm-up like JVM/Node) — a real selling point of Go for Lambda in interviews.
- **Concurrency limits**: account-level and function-level (reserved/provisioned concurrency) caps; unthrottled Lambda can overwhelm downstream systems like RDS.
- **Provisioned Concurrency**: pre-warms N execution environments to eliminate cold starts for latency-sensitive paths, at a fixed hourly cost.
- **Handler signature & the `aws-lambda-go` runtime API**.
- **Event sources**: sync (API Gateway, ALB, Function URLs) return a response directly; async (S3, SNS) retry on failure and can route to a DLQ; poll-based (SQS, DynamoDB Streams, Kinesis) use event source mappings with batching.
- **Timeouts, payloads & ephemeral storage**: max 15 minutes execution; synchronous/asynchronous payload limits vary by invocation path; `/tmp` is configurable from 512 MB to 10,240 MB. Put large payloads in S3 and pass references rather than designing around invocation payload ceilings.
- **Layers**: shared code/dependencies packaged separately from the function deployment.

## Go Integration (AWS SDK for Go v2)

A Lambda handler processing SQS messages (a very common pattern):

```go
package main

import (
	"context"
	"fmt"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
)

func handler(ctx context.Context, sqsEvent events.SQSEvent) (events.SQSBatchResponse, error) {
	failures := make([]events.SQSBatchItemFailure, 0)
	for _, record := range sqsEvent.Records {
		fmt.Printf("processing message %s: %s\n", record.MessageId, record.Body)
		if err := processMessage(ctx, record.Body); err != nil {
			failures = append(failures, events.SQSBatchItemFailure{
				ItemIdentifier: record.MessageId,
			})
		}
	}
	return events.SQSBatchResponse{BatchItemFailures: failures}, nil
}

func main() {
	lambda.Start(handler)
}
```

Enable `ReportBatchItemFailures` on the event source mapping. Otherwise one failed record can cause the entire batch—including successful records—to be delivered again. Idempotency remains mandatory because the function can still fail after a side effect.

Calling another AWS service from within the handler (e.g. writing to DynamoDB) — initialize SDK clients **outside** `handler`/`main`'s hot path (at package/global scope) so they're reused across warm invocations:

```go
var ddbClient *dynamodb.Client

func init() {
	cfg, err := config.LoadDefaultConfig(context.Background())
	if err != nil {
		panic(fmt.Errorf("load AWS config: %w", err))
	}
	ddbClient = dynamodb.NewFromConfig(cfg)
}
```

## Implementation Patterns

- **Fan-out via SNS/EventBridge**: one event triggers multiple independent Lambdas for parallel side effects (send email + update search index + audit log).
- **Fan-in / aggregation**: SQS batches multiple events into a single invocation (`BatchSize`) to amortize invocation overhead.
- **Saga step / Step Functions task**: Lambda as a single unit of business logic orchestrated by Step Functions rather than chaining Lambdas directly.
- **Strangler fig migration**: route specific API Gateway paths to Lambda while the rest still hits a legacy monolith on EC2, migrating incrementally.
- **Provisioned Concurrency + Application Auto Scaling**: for latency-critical, moderately predictable traffic, scale provisioned concurrency on a schedule/target tracking.

## Pros & Cons

**Pros**
- Zero idle cost, scales to zero and to very high concurrency automatically.
- No server/OS patching or capacity planning.
- Fine-grained, event-driven composition fits microservice/event-driven architectures well.
- Go's fast cold start and small binary size make it one of the best-fit languages for Lambda.

**Cons**
- 15-minute max execution and bounded invocation payloads — not for long-running work or passing large objects directly (use S3 references). Ephemeral `/tmp` can be configured up to 10 GB but remains temporary.
- Cold starts (though small for Go) and concurrency throttling can cause tail-latency spikes.
- Harder to load-test/debug locally exactly like production; distributed tracing via OpenTelemetry with X-Ray/CloudWatch or another backend becomes essential.
- Unbounded concurrency can overwhelm downstream relational databases — needs RDS Proxy or SQS buffering.
- At sustained high volume, cost can exceed an equivalently-sized always-on EC2/Fargate fleet.

## How It Wires With Other Services

```mermaid
flowchart LR
    APIGW[API Gateway] --> L[Lambda]
    S3[S3 event] --> L
    SQS[SQS] --> L
    EB[EventBridge rule] --> L
    L --> DDB[(DynamoDB)]
    L --> RDSProxy[RDS Proxy] --> RDS[(RDS)]
    L -.on failure.-> DLQ[SQS DLQ]
    L --> OTel["OpenTelemetry tracing"]
```

- Sync front doors: API Gateway, ALB, or a Lambda Function URL.
- Async/event front doors: S3 event notifications, EventBridge rules, SNS topics — these support DLQs/retry policies.
- Poll-based front doors: SQS and DynamoDB/Kinesis Streams use an event source mapping that itself polls the source and invokes Lambda in batches.
- For relational DB access, always go through **RDS Proxy** to avoid exhausting DB connections under concurrent Lambda invocations.

## Interview Q&A

**Q: How do you minimize cold start impact for a Go Lambda?**
A: Go already has minimal cold start relative to other runtimes since it's a static binary with no VM startup. Further reduce it by keeping the deployment package small, minimizing `init()` work, reusing SDK clients across invocations (global var initialized once), and using Provisioned Concurrency for latency-critical paths that can't tolerate any cold start.

**Q: Your Lambda function needs to write to RDS and you're seeing "too many connections" errors under load. Why, and how do you fix it?**
A: Each concurrent Lambda execution environment can open its own DB connection, and Lambda can scale to hundreds/thousands of concurrent executions — far more than a typical RDS instance's max_connections. Fix with RDS Proxy (connection pooling/multiplexing managed by AWS) or by capping Lambda's reserved concurrency, or moving to DynamoDB/other connection-less-friendly stores.

**Q: SQS-triggered Lambda — how do you prevent a single bad message from blocking the whole queue?**
A: Configure a `maxReceiveCount` redrive policy to a DLQ and enable `ReportBatchItemFailures` so the handler returns only failed record IDs rather than retrying every record in the batch. Keep each record idempotent. For FIFO, preserve message-group ordering by stopping after the first failed record in that group and returning subsequent unprocessed records too.

**Q: What's the difference between Lambda and Fargate, and how would you decide?**
A: Lambda is FaaS — you write handler code, AWS fully manages the runtime, scales per-invocation, hard 15-min limit. Fargate is serverless *containers* — you provide a full container image, it runs continuously or per-task, no execution time limit, more control over runtime/networking, but slower to scale from zero and billed as long as the task runs. Choose Lambda for short, event-driven, spiky work; Fargate for long-running services, larger payloads/dependencies, or workloads needing more than 15 minutes/10GB memory.

**Q: How would you test and observe a Lambda-heavy system in production?**
A: Use structured logs with request/business correlation IDs, OpenTelemetry traces exported to X-Ray/CloudWatch or another backend, and alarms on errors, duration, throttles, concurrency, iterator age/queue age, and DLQ depth. Exercise retries, partial batch failures, poison messages, downstream throttling, and reserved-concurrency limits in pre-production rather than testing only the happy path.
