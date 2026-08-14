[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# Distributed Tracing with OpenTelemetry and X-Ray

> **Current-service note (verified August 2026):** the X-Ray service remains supported, but the AWS X-Ray SDKs and daemon entered maintenance mode on February 25, 2026 and reach end of support on February 25, 2027. For new Go instrumentation, prefer OpenTelemetry/ADOT and export traces to X-Ray or CloudWatch.

## What & Why

X-Ray provides distributed tracing: it follows a single request as it flows across multiple services (API Gateway -> Lambda -> DynamoDB -> another Lambda -> SNS) and visualizes the full call graph with per-segment timing, letting you see exactly where latency or errors originate in a chain of hops that CloudWatch's per-service metrics can't show you in isolation.

**Real-world usage:**
- Diagnosing "why is this request slow" in a microservices/serverless architecture where the answer could be any of a dozen services in the call chain.
- Identifying which downstream dependency (a specific DynamoDB table, a third-party API, another internal service) is the actual bottleneck or error source for a given endpoint.
- Service map visualization for understanding actual runtime dependencies in a complex system — often revealing unexpected or undocumented coupling between services.

## Key Concepts

- **Trace**: the end-to-end record of a single request's journey across all instrumented services, composed of segments.
- **Segment & Subsegment**: a segment represents work done by one service (e.g. your Lambda function); subsegments break that down further (e.g. "time spent in the DynamoDB call" vs "time spent in business logic") within the same service.
- **Context propagation**: trace/span context must cross every boundary. OpenTelemetry commonly uses W3C `traceparent`; AWS-managed integrations may also use the X-Ray trace header. Standardize propagators and instrument custom HTTP/message hops or traces become fragmented.
- **Sampling**: tracing every request adds overhead and cost. Configure sampling deliberately in the OpenTelemetry SDK/Collector or AWS sampling rules; do not assume one default applies to every runtime and ingestion path.
- **Service map**: an automatically generated visual graph of your architecture's actual observed call relationships, with aggregated latency/error-rate per edge — genuinely useful for understanding real dependencies versus documented ones.
- **Annotations vs Metadata**: annotations are indexed key-value pairs on a segment (searchable/filterable in the X-Ray console); metadata is non-indexed additional context (useful for debugging but not for filtering traces).
- **OpenTelemetry / ADOT**: use the OpenTelemetry Go SDK plus instrumentations (HTTP, AWS SDK, database clients) and export through an ADOT/OpenTelemetry Collector or CloudWatch agent to AWS observability backends.

## Go Integration (OpenTelemetry)

Create spans around business operations and always pass the returned context to downstream calls. In production, initialize an OTLP exporter and tracer provider once at process startup (or outside a Lambda handler), set the service/resource attributes, and shut the provider down gracefully:

```go
package main

import (
	"context"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
)

func processOrder(ctx context.Context, orderID string) error {
	ctx, span := otel.Tracer("orders").Start(ctx, "process-order")
	defer span.End()
	span.SetAttributes(attribute.String("order.id", orderID))
	return persistOrder(ctx, orderID) // pass ctx so the child span is connected
}
```

Instrument outgoing HTTP with `otelhttp`, which injects trace context:

```go
client := &http.Client{
	Transport: otelhttp.NewTransport(http.DefaultTransport),
	Timeout:   5 * time.Second,
}
req, _ := http.NewRequestWithContext(ctx, "GET", "https://internal-service/api/data", nil)
resp, err := client.Do(req)
```

Use the AWS Distro for OpenTelemetry (ADOT) Collector, an OpenTelemetry Collector, or the CloudWatch agent to receive OTLP telemetry and export it to X-Ray/CloudWatch. Instrument AWS SDK for Go v2 calls with the supported OpenTelemetry AWS SDK instrumentation rather than adding new dependencies on the legacy X-Ray SDK.

## Implementation Patterns

- **Trace context across service boundaries**: instrument inbound and outbound HTTP plus messaging producers/consumers; document the chosen propagators and verify that asynchronous links preserve correlation.
- **Annotations for filterable business context**: add annotations for values you'll want to search/filter traces by later (customer ID, order ID, error type) — metadata is for context you'll only look at once you've already found the relevant trace.
- **Sampling rate tuning per environment**: lower sampling rates in high-volume production paths to control cost, while using 100% sampling in staging/lower environments where volume is naturally lower and full visibility during testing is valuable.
- **Combining X-Ray with structured CloudWatch Logs**: include the trace ID in your structured log lines so you can pivot from "found an interesting trace" to "read the detailed logs for that specific request" and vice versa.

## Pros & Cons

**Pros**
- Distributed traces show the full cross-service request path and per-hop timing—something aggregate CloudWatch metrics alone cannot provide. X-Ray, CloudWatch Application Signals/Transaction Search, and other APM backends can consume OpenTelemetry data for this analysis.
- Automatically generated service map reveals real architectural dependencies, useful for onboarding and impact analysis before making changes.
- OpenTelemetry provides vendor-neutral instrumentation while X-Ray/CloudWatch remain AWS-native analysis backends.

**Cons**
- Sampling means you won't see every request traced by default — for rare/intermittent issues, the specific failing request might not have been sampled (mitigated by forcing 100% sampling temporarily, or by sampling rules targeting error responses).
- Requires deliberate instrumentation at every service boundary; gaps in context propagation break the end-to-end trace into disconnected fragments.
- Collector/exporter configuration is another operational component, but it avoids locking application instrumentation to the X-Ray SDK lifecycle.
- Cost scales with trace volume, requiring the same sampling/retention discipline as CloudWatch Logs.

## How It Wires With Other Services

```mermaid
flowchart LR
    APIGW[API Gateway] -->|"trace context"| Lambda1[Lambda A]
    Lambda1 -->|"trace context via HTTP"| Lambda2[Lambda B]
    Lambda1 --> DDB[(DynamoDB)]
    Lambda2 --> SQS[(SQS)]
    Lambda1 --> Collector["ADOT / OTel Collector"]
    Lambda2 --> Collector
    DDB -. "client span" .-> Collector
    Collector --> XRay[X-Ray Trace]
    XRay --> ServiceMap[Service Map visualization]
```

- Sits alongside every hop in a request's journey — API Gateway, Lambda, ECS, and AWS SDK calls can all be auto-instrumented, stitching together one trace from otherwise independent service invocations.
- Complements (doesn't replace) CloudWatch Logs/Metrics — traces show you *where* in a distributed call chain a problem occurred, then you pivot to CloudWatch Logs for the detailed context of that specific hop.

## Interview Q&A

**Q: Why can't you diagnose "why is this specific request slow" using CloudWatch metrics alone in a microservices architecture?**
A: CloudWatch metrics are aggregated per-service (e.g. average/p99 latency for a specific Lambda function across all its invocations) — they show you that a service is slow *in general*, but not which specific downstream call, for which specific request, caused the slowness in a multi-hop chain. X-Ray traces a single request end-to-end across every service it touches, showing exactly which segment/subsegment consumed the time for that particular request, which is what you actually need to diagnose a specific slow or failing request rather than a general trend.

**Q: You've instrumented your services, but traces appear disconnected across calls — what's the likely cause?**
A: Trace context was not extracted/injected at a custom boundary, or services use incompatible propagators. Check inbound middleware, outgoing HTTP instrumentation, and message attributes for asynchronous hops; verify that the same trace ID reaches both sides. With OpenTelemetry, standardize W3C propagation unless an AWS integration requires an additional propagator.

**Q: What is sampling in X-Ray, and why does it matter for both cost and debugging?**
A: X-Ray doesn't trace every single request by default — it uses a sampling rule (e.g. always trace the first request per second, plus a percentage of additional requests) to control the volume of trace data collected, which directly controls cost at high request volumes. The trade-off is that a specific rare/intermittent failing request might not have been sampled and traced, which matters when debugging an issue that doesn't reproduce reliably — you can mitigate this with sampling rules that prioritize tracing error responses, or temporarily increase the sampling rate while actively investigating an issue.

**Q: How would you use X-Ray's service map feature in a system design or architecture review context?**
A: The service map is generated from *actual observed* traffic between services, not documentation — it's useful for validating that a system's real dependencies match what's documented/expected, spotting unexpected coupling (a service calling something it "shouldn't" need to), and understanding blast radius before making a change to a shared dependency (which services would be affected if this database/service has an outage, based on real traffic patterns rather than assumptions).

**Q: How would you add custom business context to a trace so you can find "all slow requests for customer X" later?**
A: Add an **annotation** (not metadata) with the customer ID on the relevant segment/subsegment — annotations are indexed and searchable/filterable in the X-Ray console and API, so you can query for traces matching `annotation.customerId = "X"` combined with a latency filter. Metadata is also useful for attaching additional debugging context to a trace once found, but it isn't indexed for search, so it's the wrong choice for something you need to filter traces by.

**Q: Is X-Ray deprecated?**
A: No. The X-Ray service remains supported. The AWS X-Ray SDKs and daemon are the components being retired; AWS recommends OpenTelemetry-based instrumentation. That distinction matters in a migration plan: replace instrumentation and collection while retaining X-Ray as an export/analysis destination if it still meets the team's needs.

**Official references:** [X-Ray SDK/Daemon support timeline](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-daemon-timeline.html) · [AWS migration guidance to OpenTelemetry](https://aws.amazon.com/blogs/mt/aws-x-ray-sdks-daemon-migration-to-opentelemetry/)
