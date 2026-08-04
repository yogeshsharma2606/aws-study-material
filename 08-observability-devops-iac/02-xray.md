[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# X-Ray

## What & Why

X-Ray provides distributed tracing: it follows a single request as it flows across multiple services (API Gateway -> Lambda -> DynamoDB -> another Lambda -> SNS) and visualizes the full call graph with per-segment timing, letting you see exactly where latency or errors originate in a chain of hops that CloudWatch's per-service metrics can't show you in isolation.

**Real-world usage:**
- Diagnosing "why is this request slow" in a microservices/serverless architecture where the answer could be any of a dozen services in the call chain.
- Identifying which downstream dependency (a specific DynamoDB table, a third-party API, another internal service) is the actual bottleneck or error source for a given endpoint.
- Service map visualization for understanding actual runtime dependencies in a complex system — often revealing unexpected or undocumented coupling between services.

## Key Concepts

- **Trace**: the end-to-end record of a single request's journey across all instrumented services, composed of segments.
- **Segment & Subsegment**: a segment represents work done by one service (e.g. your Lambda function); subsegments break that down further (e.g. "time spent in the DynamoDB call" vs "time spent in business logic") within the same service.
- **Trace ID propagation**: the trace ID must be passed along via headers (`X-Amzn-Trace-Id`) as a request moves between services — this is the mechanism that stitches independent segments from different services into one coherent trace, and a very common source of "why don't I see a connected trace" issues when propagation is missed at a custom hop.
- **Sampling**: tracing every single request adds overhead and cost at high volume, so X-Ray uses a sampling strategy (default: first request per second, plus 5% of additional requests) — configurable per service, a relevant cost/visibility trade-off to discuss.
- **Service map**: an automatically generated visual graph of your architecture's actual observed call relationships, with aggregated latency/error-rate per edge — genuinely useful for understanding real dependencies versus documented ones.
- **Annotations vs Metadata**: annotations are indexed key-value pairs on a segment (searchable/filterable in the X-Ray console); metadata is non-indexed additional context (useful for debugging but not for filtering traces).
- **X-Ray SDK auto-instrumentation**: the Go X-Ray SDK can automatically instrument outgoing AWS SDK calls and HTTP clients with minimal manual code, capturing subsegments for each downstream call.

## Go Integration (aws-xray-sdk-go)

Instrumenting a Lambda handler and its downstream AWS SDK calls:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/aws/aws-xray-sdk-go/v2/instrumentation/awsv2"
	"github.com/aws/aws-xray-sdk-go/v2/xray"
	"github.com/aws/aws-lambda-go/lambda"
)

var ddbClient *dynamodb.Client

func init() {
	cfg, _ := config.LoadDefaultConfig(context.TODO())
	awsv2.AWSV2Instrumentor(&cfg.APIOptions) // auto-instruments all AWS SDK calls made with this config
	ddbClient = dynamodb.NewFromConfig(cfg)
}

func handler(ctx context.Context, event MyEvent) error {
	// this DynamoDB call is automatically captured as a subsegment
	_, err := ddbClient.GetItem(ctx, &dynamodb.GetItemInput{ /* ... */ })
	return err
}

func main() {
	lambda.Start(handler)
}
```

Adding a custom subsegment for business logic timing, plus a searchable annotation:

```go
func processOrder(ctx context.Context, orderID string) error {
	ctx, seg := xray.BeginSubsegment(ctx, "process-order-business-logic")
	defer seg.Close(nil)

	seg.AddAnnotation("orderId", orderID) // indexed, filterable in X-Ray console

	// business logic here
	return nil
}
```

Instrumenting an outgoing HTTP client call to another internal service (propagating the trace ID automatically):

```go
client := xray.Client(&http.Client{Timeout: 5 * time.Second})
req, _ := http.NewRequestWithContext(ctx, "GET", "https://internal-service/api/data", nil)
resp, err := client.Do(req) // trace ID header is added automatically
```

## Implementation Patterns

- **Trace ID propagation across service boundaries**: ensure every hop (HTTP calls between your own Go services, not just AWS SDK calls) uses the X-Ray-instrumented HTTP client or manually propagates the `X-Amzn-Trace-Id` header, or you get disconnected trace fragments instead of one coherent end-to-end trace.
- **Annotations for filterable business context**: add annotations for values you'll want to search/filter traces by later (customer ID, order ID, error type) — metadata is for context you'll only look at once you've already found the relevant trace.
- **Sampling rate tuning per environment**: lower sampling rates in high-volume production paths to control cost, while using 100% sampling in staging/lower environments where volume is naturally lower and full visibility during testing is valuable.
- **Combining X-Ray with structured CloudWatch Logs**: include the trace ID in your structured log lines so you can pivot from "found an interesting trace" to "read the detailed logs for that specific request" and vice versa.

## Pros & Cons

**Pros**
- The only tool in the AWS-native stack that actually shows you the full cross-service request path and where time is spent at each hop — CloudWatch metrics alone can't answer "which of these 5 services is actually slow for this specific failing request."
- Automatically generated service map reveals real architectural dependencies, useful for onboarding and impact analysis before making changes.
- Native, low-friction integration with Lambda, API Gateway, ECS, and the AWS SDK.

**Cons**
- Sampling means you won't see every request traced by default — for rare/intermittent issues, the specific failing request might not have been sampled (mitigated by forcing 100% sampling temporarily, or by sampling rules targeting error responses).
- Requires deliberate instrumentation at every service boundary (especially non-AWS-SDK calls, like calls between your own Go services) — gaps in instrumentation break the end-to-end trace into disconnected fragments.
- Less feature-rich than dedicated APM/tracing platforms (Datadog APM, Honeycomb, Jaeger/Tempo with OpenTelemetry) for advanced trace analysis, though AWS SDK now also supports emitting standard OpenTelemetry traces to X-Ray as an alternative to the AWS-specific SDK.
- Cost scales with trace volume, requiring the same sampling/retention discipline as CloudWatch Logs.

## How It Wires With Other Services

```mermaid
flowchart LR
    APIGW[API Gateway] -- trace ID --> Lambda1[Lambda A]
    Lambda1 -- trace ID via HTTP --> Lambda2[Lambda B]
    Lambda1 --> DDB[(DynamoDB)]
    Lambda2 --> SQS[(SQS)]
    Lambda1 --> XRay[X-Ray Trace]
    Lambda2 --> XRay
    DDB -.subsegment.-> XRay
    XRay --> ServiceMap[Service Map visualization]
```

- Sits alongside every hop in a request's journey — API Gateway, Lambda, ECS, and AWS SDK calls can all be auto-instrumented, stitching together one trace from otherwise independent service invocations.
- Complements (doesn't replace) CloudWatch Logs/Metrics — traces show you *where* in a distributed call chain a problem occurred, then you pivot to CloudWatch Logs for the detailed context of that specific hop.

## Interview Q&A

**Q: Why can't you diagnose "why is this specific request slow" using CloudWatch metrics alone in a microservices architecture?**
A: CloudWatch metrics are aggregated per-service (e.g. average/p99 latency for a specific Lambda function across all its invocations) — they show you that a service is slow *in general*, but not which specific downstream call, for which specific request, caused the slowness in a multi-hop chain. X-Ray traces a single request end-to-end across every service it touches, showing exactly which segment/subsegment consumed the time for that particular request, which is what you actually need to diagnose a specific slow or failing request rather than a general trend.

**Q: You've instrumented X-Ray on your Lambda functions, but traces appear disconnected/fragmented across service calls — what's the likely cause?**
A: The trace ID (carried in the `X-Amzn-Trace-Id` header) isn't being propagated across a hop that isn't automatically instrumented — most commonly, an HTTP call between your own Go services (not through API Gateway, and not an AWS SDK call) that doesn't use the X-Ray-instrumented HTTP client or manually forward the header. Every hop in the chain needs to either use auto-instrumented AWS SDK/HTTP clients or explicitly propagate the trace header for the full trace to connect end-to-end.

**Q: What is sampling in X-Ray, and why does it matter for both cost and debugging?**
A: X-Ray doesn't trace every single request by default — it uses a sampling rule (e.g. always trace the first request per second, plus a percentage of additional requests) to control the volume of trace data collected, which directly controls cost at high request volumes. The trade-off is that a specific rare/intermittent failing request might not have been sampled and traced, which matters when debugging an issue that doesn't reproduce reliably — you can mitigate this with sampling rules that prioritize tracing error responses, or temporarily increase the sampling rate while actively investigating an issue.

**Q: How would you use X-Ray's service map feature in a system design or architecture review context?**
A: The service map is generated from *actual observed* traffic between services, not documentation — it's useful for validating that a system's real dependencies match what's documented/expected, spotting unexpected coupling (a service calling something it "shouldn't" need to), and understanding blast radius before making a change to a shared dependency (which services would be affected if this database/service has an outage, based on real traffic patterns rather than assumptions).

**Q: How would you add custom business context to a trace so you can find "all slow requests for customer X" later?**
A: Add an **annotation** (not metadata) with the customer ID on the relevant segment/subsegment — annotations are indexed and searchable/filterable in the X-Ray console and API, so you can query for traces matching `annotation.customerId = "X"` combined with a latency filter. Metadata is also useful for attaching additional debugging context to a trace once found, but it isn't indexed for search, so it's the wrong choice for something you need to filter traces by.
