[← Back to Messaging & Event-Driven](README.md) | [Main index](../README.md)

# SNS (Simple Notification Service)

## What & Why

SNS is a fully managed pub/sub messaging service: a publisher sends a message to a topic once, and SNS delivers a copy to every current subscriber (SQS queues, Lambda functions, HTTP/S endpoints, email, SMS, mobile push) — decoupling "one event happened" from "N different systems need to react to it."

**Real-world usage:**
- Fan-out to multiple independent microservices (each with its own SQS queue) reacting to the same business event (e.g. "order placed" triggers inventory, billing, and notification services independently).
- Application alerting/notifications — sending SMS/email/push notifications to end users or ops alerts to on-call engineers.
- Mobile push notification fan-out to iOS/Android devices via platform application endpoints.
- Combined with CloudWatch Alarms as the standard mechanism for routing operational alerts to Slack/PagerDuty/email.

## Key Concepts

- **Topic**: the named channel publishers send to and subscribers subscribe to.
- **Subscription types**: SQS, Lambda, HTTP/S, email, email-JSON, SMS, mobile push (APNs/FCM) — SNS can fan out to a heterogeneous mix of consumer types from one publish call.
- **Fan-out pattern (SNS + SQS)**: the standard "durable fan-out" pattern — SNS handles the 1-to-many distribution, each subscribing SQS queue provides durability/buffering/retry for its own consumer, which plain SNS-to-Lambda subscriptions don't offer as robustly (Lambda subscriptions retry but don't have the same queue-based backpressure/DLQ semantics without additional configuration).
- **Message filtering**: subscribers can specify a filter policy so they only receive messages matching specific message attributes, rather than every message published to the topic — avoids needing separate topics per consumer-specific concern.
- **FIFO topics**: like SQS FIFO, guarantees ordering and exactly-once delivery within a message group, at lower throughput than standard topics, and can only fan out to FIFO SQS queues (not Lambda/HTTP directly).
- **At-least-once delivery**: same idempotency requirement as SQS — subscribers may receive a message more than once.
- **Delivery retry policies**: configurable retry behavior (backoff, max retries) per subscription before AWS gives up (or routes to a DLQ configured on the subscription itself).

## Go Integration (AWS SDK for Go v2)

Publishing an event:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/sns"
	"github.com/aws/aws-sdk-go-v2/service/sns/types"
)

func publishOrderPlaced(ctx context.Context, topicARN, orderID, region string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := sns.NewFromConfig(cfg)

	_, err = client.Publish(ctx, &sns.PublishInput{
		TopicArn: aws.String(topicARN),
		Message:  aws.String(`{"orderId":"` + orderID + `","event":"OrderPlaced"}`),
		MessageAttributes: map[string]types.MessageAttributeValue{
			"region": {DataType: aws.String("String"), StringValue: aws.String(region)},
		},
	})
	return err
}
```

Subscribing an SQS queue with a filter policy (typically done via IaC, shown here via SDK):

```go
_, err = client.Subscribe(ctx, &sns.SubscribeInput{
	TopicArn: aws.String(topicARN),
	Protocol: aws.String("sqs"),
	Endpoint: aws.String(queueARN),
	Attributes: map[string]string{
		"FilterPolicy": `{"region": ["us-east-1"]}`,
	},
})
```

A Lambda handler processing an SNS-delivered event directly:

```go
func handler(ctx context.Context, snsEvent events.SNSEvent) error {
	for _, record := range snsEvent.Records {
		var event OrderEvent
		json.Unmarshal([]byte(record.SNS.Message), &event)
		// process; if this panics/errors repeatedly, configure an on-failure
		// destination (SQS/EventBridge) on the Lambda's SNS subscription
	}
	return nil
}
```

## Implementation Patterns

- **Fan-out pattern (SNS + SQS)**: publish once to SNS, subscribe one SQS queue per independent consuming service — the canonical AWS decoupled-microservices pattern, giving each consumer its own durable buffer/DLQ/retry semantics.
- **Message filtering to avoid topic sprawl**: instead of creating a separate topic per consumer-specific concern, publish all related events to one topic with descriptive message attributes, and let each subscriber's filter policy select only the messages it cares about.
- **Ops alerting pipeline**: CloudWatch Alarm -> SNS topic -> multiple subscriptions (PagerDuty/Slack webhook via Lambda, email for less urgent alerts) — a single alarm can notify multiple channels differently.
- **Mobile push fan-out**: one publish call reaches a topic subscribed by platform endpoints for both iOS and Android, avoiding platform-specific fan-out logic in application code.

## Pros & Cons

**Pros**
- True pub/sub fan-out to a heterogeneous set of subscriber types from a single publish call.
- Message filtering avoids topic proliferation while still letting each subscriber see only relevant messages.
- Simple, fully managed, scales automatically with no capacity planning.

**Cons**
- Direct Lambda/HTTP subscriptions (without an SQS queue in between) have weaker durability/backpressure guarantees than SQS — a struggling Lambda/HTTP consumer can face message loss or requires careful DLQ/retry configuration on the subscription itself.
- At-least-once delivery means subscribers must handle duplicates, same as SQS.
- No message replay — once delivered (or after retries are exhausted), a message is gone; unlike Kinesis, there's no way for a new consumer to "catch up" on message history.
- FIFO topics limit fan-out targets to FIFO SQS queues only, constraining architecture choices when strict ordering is required across a fan-out.

## How It Wires With Other Services

```mermaid
flowchart LR
    Publisher["Go App / CloudWatch Alarm"] --> SNS[SNS Topic]
    SNS --> SQS1[(SQS - Service A)]
    SNS --> SQS2[(SQS - Service B)]
    SNS --> LambdaSub[Lambda subscriber]
    SNS --> Email[Email/SMS]
    S3[S3 event notification] --> SNS
```

- Commonly the publish target for CloudWatch Alarms (routing ops alerts to multiple channels) and S3 event notifications (when fan-out to multiple consumers of the same bucket event is needed, since S3 can only target one SNS topic/SQS queue/Lambda per notification configuration rule, but that one target can itself fan out via SNS).
- The fan-out pattern (SNS -> multiple SQS queues) is the standard building block for [event-driven microservices](../09-architecture-patterns/02-event-driven-microservices.md).

## Interview Q&A

**Q: Why would you put an SQS queue between SNS and your actual consumer, instead of subscribing your Lambda/service directly to the SNS topic?**
A: Direct SNS-to-Lambda (or HTTP) subscriptions have weaker durability — if the consumer is down or erroring, SNS retries with backoff but eventually gives up (without a properly configured DLQ on the subscription), and there's no queue absorbing load if the consumer processes slower than events are published. Inserting an SQS queue gives each consumer its own durable buffer, independent scaling/backpressure, visibility-timeout-based redelivery, and a natural DLQ mechanism — the standard "fan-out" pattern for robust, decoupled microservices.

**Q: How do you avoid creating a separate SNS topic for every different type of consumer interest?**
A: Use a single topic with descriptive message attributes on each published message (e.g. `eventType`, `region`, `priority`), and configure each subscriber's **filter policy** to match only the attributes it cares about — SNS evaluates the filter policy server-side and only delivers matching messages to that subscription, avoiding topic sprawl while still giving each consumer a scoped view of the event stream.

**Q: What's the key architectural difference between SNS and SQS that determines when you'd use each?**
A: SQS is point-to-point — a message is intended to be processed once by one logical consumer group (even with multiple worker instances pulling from the same queue, each message is processed by exactly one of them). SNS is pub/sub — a message is delivered to every current subscriber independently. Use SQS to decouple a producer from a single consumer group's processing rate; use SNS when multiple independent consumers each need their own copy of the same event.

**Q: How would you route the same "order placed" event to inventory, billing, and notification services, each processing independently and durably?**
A: Publish "OrderPlaced" once to an SNS topic, and subscribe three separate SQS queues to it (one per service). SNS delivers a copy of the message to each queue; each service polls its own queue independently, with its own visibility timeout, retry behavior, and DLQ — a failure or slowdown in the notification service's processing has zero effect on inventory or billing's independent processing.

**Q: SNS guarantees at-least-once delivery — how does that affect a Lambda function subscribed directly to a topic?**
A: The Lambda function may be invoked more than once for the same logical message (due to retries on transient failures, or rare duplicate delivery), so the handler must be idempotent — using a deterministic key from the message content with a conditional write, exactly as you would for an SQS consumer, rather than assuming each invocation represents a unique, never-before-seen event.
