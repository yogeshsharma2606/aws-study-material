[← Main index](../README.md)

# Pattern: Event-Driven Microservices

## The Pattern

Independent Go microservices communicate exclusively through events rather than direct synchronous API calls — a publisher emits "something happened," and any number of subscribers react independently, without the publisher knowing or caring who's listening.

```mermaid
flowchart TD
    OrdersService["Orders Service - Go"] -->|OrderPlaced| Bus[EventBridge Bus]
    Bus -->|rule| InventorySQS[(SQS - Inventory)]
    Bus -->|rule| BillingSQS[(SQS - Billing)]
    Bus -->|"rule: high value"| FraudLambda[Lambda - Fraud Review]
    InventorySQS --> InventoryService["Inventory Service - Go"]
    BillingSQS --> BillingService["Billing Service - Go"]
    InventoryService -->|InventoryReserved| Bus
    BillingService -->|PaymentCharged| Bus
    Bus -->|rule| NotificationSNS[SNS] --> Notifications["Email / SMS"]
    KinesisStream[Kinesis Stream] --> Analytics
    Bus -. "also feeds" .-> KinesisStream
```

## Why This Combination

- **EventBridge as the central bus**: content-based routing lets each service subscribe to exactly the events it cares about without the publisher maintaining a subscriber list — critical as the number of services grows past what SNS's topic-subscription model comfortably handles.
- **SQS behind each consumer**: gives each service its own durable buffer, independent scaling, and DLQ — a slow/failing Billing service doesn't back-pressure Inventory or vice versa.
- **Kinesis for the analytics side-channel**: the same events also feed a stream for real-time dashboards/analytics without adding load to the transactional event bus's consumers.
- **Each service owns its own data store**: no shared database between services — this is what makes them genuinely independent microservices rather than a distributed monolith. Each service reacts to events and updates its own store (Inventory's DynamoDB table, Billing's RDS instance), then emits its own follow-up event.

## Request Flow Walkthrough

1. Orders Service accepts an order (e.g. via the [serverless API pattern](01-serverless-api-pattern.md)) and, after persisting it in its own data store, publishes an `OrderPlaced` event to EventBridge — it has zero knowledge of Inventory, Billing, or Fraud services.
2. EventBridge rules independently route the event to the Inventory and Billing SQS queues (both interested in all orders) and to a Fraud Review Lambda (only interested in high-value orders, via a content-based rule).
3. Inventory and Billing services process independently and at their own pace, each publishing their own follow-up event (`InventoryReserved`, `PaymentCharged`) back to the bus when done.
4. A Notification service (or a simple SNS-subscribed rule) reacts to relevant downstream events to notify the customer, without Orders/Inventory/Billing needing any notification-specific logic.
5. If a step fails (e.g. payment declined), the responsible service publishes a compensating event (`PaymentFailed`), and Orders (or a dedicated saga orchestrator — see [saga pattern](05-saga-orchestration.md)) reacts to roll back the order state.

## Go Implementation Sketch (Inventory Service Consumer)

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
)

type OrderPlacedDetail struct {
	OrderID string       `json:"orderId"`
	Items   []OrderItem  `json:"items"`
}

func handler(ctx context.Context, sqsEvent events.SQSEvent) error {
	for _, record := range sqsEvent.Records {
		var detail OrderPlacedDetail
		json.Unmarshal([]byte(record.Body), &detail)

		if err := reserveInventory(ctx, detail); err != nil {
			return err // message becomes visible again for retry, eventually hits DLQ
		}

		publishInventoryReserved(ctx, detail.OrderID) // own event, own EventBridge PutEvents call
	}
	return nil
}

func main() { lambda.Start(handler) }
```

## Trade-offs to Discuss in an Interview

- **Eventual consistency is the norm**: a client checking order status immediately after placing it may see "pending" for a brief window until Inventory/Billing catch up — the UX must be designed around this, not against it.
- **Debugging complexity**: tracing a single business transaction across many independently-deployed services requires disciplined use of X-Ray/correlation IDs and structured logging — this is a genuine operational cost of the pattern.
- **Choreography vs orchestration**: this pattern uses *choreography* (each service reacts independently, no central coordinator) which scales well organizationally (teams don't need to coordinate) but can make the overall business process hard to see end-to-end; the [saga/orchestration pattern](05-saga-orchestration.md) trades some of that team independence for centralized visibility/control via Step Functions.
- **Schema evolution**: event payloads are a contract between services that don't share a deploy cycle — changes must be backward-compatible (additive fields, versioned event types) or coordinated carefully, since you can't force every consumer to deploy simultaneously.

## Related Services

[EventBridge](../06-messaging-event-driven/03-eventbridge.md) · [SQS](../06-messaging-event-driven/01-sqs.md) · [SNS](../06-messaging-event-driven/02-sns.md) · [Kinesis](../06-messaging-event-driven/04-kinesis.md) · [DynamoDB](../04-database/01-dynamodb.md) · [X-Ray](../08-observability-devops-iac/02-xray.md)
