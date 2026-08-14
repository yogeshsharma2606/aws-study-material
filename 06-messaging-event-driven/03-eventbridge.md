[← Back to Messaging & Event-Driven](README.md) | [Main index](../README.md)

# EventBridge

## What & Why

EventBridge is a serverless event bus that routes events based on their *content* (via rules matching event patterns) to one or more targets, from a wide range of sources — your own applications, 100+ AWS services natively, and SaaS partners. Where SNS fan-out requires subscribers to be explicitly attached to a specific topic, EventBridge's rule-based routing lets many independent teams/services react to relevant events without the publisher needing to know who's listening.

**Real-world usage:**
- Decoupled microservices architectures where dozens of services publish domain events to a shared bus, and any service can subscribe to the specific event types it cares about without coordinating with the publisher.
- Scheduled tasks (replacing cron) via EventBridge Scheduler, triggering Lambda/Batch/Step Functions on a schedule.
- Reacting to AWS operational events natively (e.g. an EC2 instance state change, a CodePipeline stage completion, an ECS task state change) without polling any API.
- SaaS integration — receiving events directly from third-party SaaS partners (e.g. Zendesk, PagerDuty) that publish to EventBridge partner event buses.

## Key Concepts

- **Event bus**: the default bus (AWS service events + your own `PutEvents` calls), custom buses (for your own application domain events, isolating them from the noisy default bus), and partner buses (SaaS integrations).
- **Event pattern / rule**: a JSON pattern matched against incoming events' structure/content; a rule routes matching events to one or more targets (Lambda, SQS, SNS, Step Functions, Kinesis, another event bus, and more).
- **Schema Registry**: EventBridge can infer and store schemas for events flowing through a bus, and generate strongly-typed code bindings (helpful for keeping Go event producer/consumer structs in sync with actual event shapes).
- **Archive & Replay**: EventBridge can archive events matching a pattern and replay them later — useful for reprocessing after a bug fix or backfilling a new consumer, something SNS/SQS don't offer natively.
- **Content-based routing vs subscription-based routing**: this is the core conceptual difference from SNS — EventBridge rules match on the *content* of the event (e.g. "route all events where `detail.orderTotal > 1000` to a fraud-review Lambda"), not just "who subscribed to this topic."
- **Cross-account/cross-region event bus**: events can be routed to event buses in other AWS accounts/regions, useful for centralized event architectures across an organization.
- **Dead-letter queues per rule/target**: like SQS/SNS, failed target invocations can be routed to a DLQ for investigation.

## Go Integration (AWS SDK for Go v2)

Publishing a custom application event:

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/eventbridge"
	"github.com/aws/aws-sdk-go-v2/service/eventbridge/types"
)

type OrderPlacedDetail struct {
	OrderID string  `json:"orderId"`
	Total   float64 `json:"total"`
}

func publishOrderPlaced(ctx context.Context, busName string, detail OrderPlacedDetail) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := eventbridge.NewFromConfig(cfg)

	detailJSON, _ := json.Marshal(detail)
	_, err = client.PutEvents(ctx, &eventbridge.PutEventsInput{
		Entries: []types.PutEventsRequestEntry{{
			Source:       aws.String("orders.service"),
			DetailType:   aws.String("OrderPlaced"),
			Detail:       aws.String(string(detailJSON)),
			EventBusName: aws.String(busName),
		}},
	})
	return err
}
```

A Lambda handler consuming an EventBridge-routed event (the event pattern rule already filtered which events reach this function):

```go
type EventBridgeEvent struct {
	DetailType string             `json:"detail-type"`
	Source     string             `json:"source"`
	Detail     OrderPlacedDetail  `json:"detail"`
}

func handler(ctx context.Context, event EventBridgeEvent) error {
	if event.Detail.Total > 1000 {
		return flagForFraudReview(ctx, event.Detail.OrderID)
	}
	return nil
}
```

## Implementation Patterns

- **Domain event bus per business context**: use a custom event bus per bounded context (or one shared bus with well-namespaced `source`/`detail-type` conventions), letting any service subscribe to relevant events without the publisher tracking subscribers — a cleaner decoupling model than SNS for many-producer, many-consumer architectures.
- **Content-based routing to specialized handlers**: a single event type routed to different targets based on its payload (e.g. high-value orders go to a fraud-review Lambda, all orders go to an analytics pipeline) via separate rules matching different content patterns on the same event.
- **Scheduled jobs via EventBridge Scheduler**: replace cron servers/EC2-based scheduling with serverless scheduled rules invoking Lambda, Step Functions, or ECS tasks directly.
- **Cross-account centralized event architecture**: services in different AWS accounts publish to a central organization-wide event bus, letting a platform/security team build cross-cutting consumers (audit logging, compliance monitoring) without direct access to each account.
- **Replay for backfill/bug recovery**: archive events on a bus, and replay a time range after fixing a consumer bug to reprocess events that were previously mishandled — not possible with plain SNS/SQS.

## Pros & Cons

**Pros**
- Content-based routing decouples publishers from needing any knowledge of consumers — a more scalable "many producers, many consumers" model than SNS's topic-subscription model as the number of services grows.
- Native integration with 100+ AWS services and SaaS partners without custom polling/webhook code.
- Archive & replay is a genuinely unique capability among AWS messaging services, valuable for debugging and backfill scenarios.

**Cons**
- Slightly higher latency and different cost model than SNS/SQS for simple point-to-point or fan-out needs — can be overkill for a simple two-service producer/consumer relationship where SNS+SQS is simpler and cheaper.
- Rule/pattern matching logic (JSON pattern syntax) has a learning curve and can be tricky to test/debug compared to explicit code-based routing.
- No strict ordering guarantees (similar to SNS/SQS Standard) — not appropriate when strict sequential processing is required.
- Managing a large number of rules across a growing event catalog needs discipline (naming conventions, schema registry usage) or it becomes hard to reason about which events go where.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App"] --> EB[EventBridge Bus]
    AWSService[AWS Service events - S3, ECS, CodePipeline] --> EB
    EB -->|"rule: high value orders"| FraudLambda[Lambda]
    EB -->|"rule: all orders"| SQS[(SQS - analytics)]
    EB -- scheduled rule --> StepFunctions
    EB -.archive.-> Archive[(Event Archive)]
    Archive -.replay.-> EB
```

- Frequently the "front door" event router feeding Step Functions workflows, Lambda functions, and SQS queues based on content rather than fixed subscriptions.
- Natively receives AWS service state-change events (ECS task stopped, CodePipeline stage failed, S3 object created) without any polling code.
- Often used alongside SNS/SQS in the same architecture: EventBridge for cross-service domain event routing, SNS+SQS for a specific durable fan-out relationship between two tightly coupled services.

## Interview Q&A

**Q: What's the fundamental difference between EventBridge and SNS, and when would you choose one over the other?**
A: SNS is subscription-based — a subscriber explicitly subscribes to a specific topic and receives everything published there (optionally filtered by message attributes). EventBridge is pattern/content-based — rules match on the actual structure/content of events from potentially many different sources onto a shared bus, so a publisher doesn't need any awareness of who consumes its events, and a consumer can express fine-grained interest ("route only orders over $1000") without the publisher needing to structure separate topics for that. Choose EventBridge for many-producer/many-consumer domain event architectures or when you need native AWS service event integration or replay; choose SNS+SQS for simpler, well-defined point-to-point fan-out relationships where its simplicity and lower latency are preferable.

**Q: How would you replace a fleet of cron jobs running on EC2 with a serverless equivalent?**
A: Use EventBridge Scheduler (or the older EventBridge scheduled rules) to define cron/rate expressions that directly invoke Lambda, Step Functions, ECS `RunTask`, or other targets on schedule — removing the need for any always-on EC2 instance just to trigger periodic work, and gaining built-in retry/DLQ handling for failed invocations.

**Q: A bug in a Lambda consumer caused it to silently drop events for 2 hours before being fixed — how would EventBridge help you recover from this, that SNS/SQS wouldn't?**
A: If the event bus has an **archive** configured matching the relevant event pattern, you can use **Replay** to resend all archived events from that 2-hour window back through the bus to the now-fixed consumer, reprocessing exactly what was missed. SNS and SQS have no equivalent built-in replay mechanism — once a message is delivered (or expires/exceeds retention), it's gone.

**Q: How do you avoid every team's services needing to know about every other team's Lambda functions/queues in a large microservices event architecture?**
A: Publish domain events to a shared EventBridge bus using a consistent `source`/`detail-type` naming convention, without the publisher specifying any particular consumer. Each consuming team independently creates their own rule matching the event patterns they care about and routes to their own target (their own Lambda/SQS) — publishers and consumers are fully decoupled, and new consumers can be added later without any change to the publisher.

**Q: When would EventBridge be the wrong choice for a producer/consumer relationship?**
A: When you have a simple, well-known, tightly-coupled producer-to-consumer relationship (one service, one or two known consumers) where SNS+SQS's simplicity, lower cost, and lower latency are preferable, or when you need strict message ordering (neither EventBridge nor SNS/SQS Standard guarantee it — Kinesis or FIFO queues/topics would be more appropriate), or extremely high-throughput streaming ingestion where Kinesis's stream-based model and multiple independent-consumer replay semantics fit better than an event-bus model.
