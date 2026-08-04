[← Back to Messaging & Event-Driven](README.md) | [Main index](../README.md)

# SQS (Simple Queue Service)

## What & Why

SQS is a fully managed, durable message queue: producers send messages, consumers poll and process them, and SQS guarantees at-least-once delivery without you running any broker infrastructure. It's the foundational decoupling primitive for point-to-point (one logical consumer group processes each message) asynchronous work in AWS architectures.

**Real-world usage:**
- Decoupling a web API from slow background processing (e.g. "accept the order request instantly, process fulfillment asynchronously via a queue").
- Absorbing traffic spikes/load leveling — a burst of 10,000 requests queues up and is processed at a sustainable rate rather than overwhelming downstream systems.
- Buffering between microservices so a downstream service outage doesn't cause upstream request failures — messages just wait in the queue until the consumer recovers.
- Fan-out consumption alongside SNS (SNS publishes once, multiple SQS queues each get their own copy for independent processing).

## Key Concepts

- **Standard vs FIFO queues**: Standard offers at-least-once delivery, best-effort ordering, and virtually unlimited throughput; FIFO guarantees exactly-once processing and strict ordering (within a message group) at lower throughput (up to 3,000 msg/sec with batching) — choosing wrong is a classic interview trap ("why did my messages get processed out of order/duplicated?").
- **Visibility timeout**: when a consumer receives a message, it becomes invisible to other consumers for a configured duration; if the consumer doesn't delete it (acknowledge) within that window, it becomes visible again for redelivery — this is how SQS handles consumer crashes without message loss, and a too-short timeout relative to actual processing time causes duplicate processing.
- **Dead Letter Queue (DLQ) + redrive policy**: after `maxReceiveCount` failed processing attempts, a message is automatically moved to a DLQ instead of retrying forever, preventing one poison message from blocking/exhausting a queue.
- **Long polling vs short polling**: long polling (`WaitTimeSeconds` > 0) holds the connection open until a message arrives or the timeout elapses, reducing empty-response API calls and cost compared to short polling.
- **Message group ID / deduplication ID (FIFO only)**: message group ID controls ordering scope (messages in the same group are strictly ordered; different groups can be processed in parallel); deduplication ID (or content-based dedup) prevents duplicate message ingestion within a 5-minute window.
- **At-least-once delivery**: even Standard queues can occasionally deliver a message more than once — consumers must be idempotent, a critical and frequently tested interview concept.
- **Batching**: `SendMessageBatch`/`ReceiveMessage` with multiple messages per API call reduces cost and improves throughput.

## Go Integration (AWS SDK for Go v2)

Producer:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/sqs"
)

func sendOrderMessage(ctx context.Context, queueURL, orderID string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := sqs.NewFromConfig(cfg)

	_, err = client.SendMessage(ctx, &sqs.SendMessageInput{
		QueueUrl:    aws.String(queueURL),
		MessageBody: aws.String(`{"orderId":"` + orderID + `"}`),
	})
	return err
}
```

Consumer (long-polling loop — a common pattern for an ECS/Fargate-based Go worker, as opposed to Lambda's built-in event source mapping):

```go
func consumeLoop(ctx context.Context, client *sqs.Client, queueURL string) {
	for {
		out, err := client.ReceiveMessage(ctx, &sqs.ReceiveMessageInput{
			QueueUrl:            aws.String(queueURL),
			MaxNumberOfMessages: 10,
			WaitTimeSeconds:     20, // long polling
			VisibilityTimeout:   30,
		})
		if err != nil {
			continue
		}

		for _, msg := range out.Messages {
			if err := processMessage(ctx, msg); err != nil {
				continue // leave it; it'll reappear after visibility timeout, eventually hitting the DLQ
			}
			client.DeleteMessage(ctx, &sqs.DeleteMessageInput{
				QueueUrl:      aws.String(queueURL),
				ReceiptHandle: msg.ReceiptHandle,
			})
		}
	}
}
```

Idempotent processing (critical given at-least-once delivery):

```go
func processMessage(ctx context.Context, msg types.Message) error {
	orderID := extractOrderID(msg)
	// use a conditional write (e.g. DynamoDB ConditionExpression) keyed on
	// orderID so reprocessing the same message is a safe no-op
	return markOrderProcessedIfNotAlready(ctx, orderID)
}
```

## Implementation Patterns

- **Load leveling / buffer between producer and consumer**: absorb bursty producer traffic so the consumer processes at a sustainable, predictable rate rather than needing to scale to peak instantaneously.
- **Fan-out via SNS + SQS**: SNS publishes once, multiple independent SQS queues (one per consuming service) each receive their own copy — each service processes at its own pace without affecting others.
- **DLQ + alerting for poison messages**: route repeatedly-failing messages to a DLQ, with a CloudWatch alarm on DLQ depth so failures are surfaced rather than silently retried forever.
- **Idempotency keys for at-least-once delivery**: use a deterministic ID (order ID, message ID) with a conditional write to make reprocessing safe, rather than assuming exactly-once semantics.
- **FIFO for ordered, per-entity processing**: use a message group ID equal to the entity ID (e.g. `orderID`) when strict per-order sequencing matters, while still getting parallelism across different orders/groups.

## Pros & Cons

**Pros**
- Extremely simple, durable, and cheap decoupling mechanism with virtually no operational burden.
- Standard queues scale to very high throughput with no pre-provisioning.
- DLQ + visibility timeout give built-in failure isolation and retry semantics without custom infrastructure.

**Cons**
- Standard queues don't guarantee ordering or exactly-once delivery — application code must be designed for idempotency and must not assume order.
- FIFO queues trade throughput for ordering/dedup guarantees — not a drop-in replacement for Standard when very high throughput is also needed.
- Not a pub/sub mechanism on its own (one message, one logical consumer group) — needs SNS in front for true fan-out to multiple independent consumers.
- No built-in message content routing (that's EventBridge's job) — SQS is intentionally "dumb," which is a feature for simplicity but a limitation for complex routing needs.

## How It Wires With Other Services

```mermaid
flowchart LR
    Producer["Go App / Lambda"] --> SQS[(SQS Queue)]
    SQS --> ConsumerLambda[Lambda - event source mapping]
    SQS --> ConsumerECS[ECS Worker - long polling]
    SQS -- maxReceiveCount exceeded --> DLQ[(Dead Letter Queue)]
    SNS[SNS Topic] --> SQS
    DLQ --> CWAlarm[CloudWatch Alarm]
```

- Lambda can consume SQS directly via an event source mapping (poll-based, batches messages into invocations) — no manual polling loop code needed, unlike an ECS-based consumer.
- SNS commonly fans out to multiple SQS queues for independent per-service processing of the same event.
- DLQs are themselves just SQS queues, typically monitored via a CloudWatch alarm on `ApproximateNumberOfMessagesVisible`.

## Interview Q&A

**Q: Why must SQS consumers be idempotent, and what pattern do you use to achieve that?**
A: SQS Standard queues guarantee at-least-once delivery — under certain conditions (network issues, a consumer crashing after processing but before deleting the message, or simply due to the distributed nature of the service) a message can be delivered and processed more than once. Consumers should use a deterministic idempotency key (e.g. the business entity ID or a message-derived hash) with a conditional write (e.g. DynamoDB `ConditionExpression`, or a unique constraint in a relational database) so reprocessing the same message is a safe no-op rather than double-charging a customer or double-sending a notification.

**Q: What's the difference between Standard and FIFO SQS queues, and when would you choose FIFO despite its lower throughput?**
A: Standard queues offer best-effort ordering (messages can arrive out of order) and at-least-once delivery (possible duplicates) at very high throughput. FIFO queues guarantee strict ordering within a message group and exactly-once processing (deduplicated within a 5-minute window), at a lower throughput ceiling. Choose FIFO when the business logic genuinely breaks if messages are processed out of order or duplicated (e.g. sequential state transitions on the same entity, financial transaction ordering) — otherwise Standard's higher throughput and simplicity is usually preferable, with idempotency handling the duplicate-delivery risk instead.

**Q: A message is being processed for 5 minutes but the queue's visibility timeout is set to 30 seconds — what happens, and how do you fix it?**
A: After 30 seconds, the message becomes visible again to other consumers even though the original consumer is still processing it, causing duplicate/concurrent processing of the same message. Fix by setting the visibility timeout comfortably longer than the expected (worst-case) processing time, or by extending it dynamically mid-processing via `ChangeMessageVisibility` for variable-duration work, so a still-processing message isn't prematurely redelivered.

**Q: How would you prevent a single malformed/poison message from blocking an entire SQS-based pipeline?**
A: Configure a redrive policy with a `maxReceiveCount` (e.g. 3) pointing to a Dead Letter Queue — after that many failed processing attempts (message received but never deleted, implying failure), SQS automatically moves the message to the DLQ instead of continuing to retry indefinitely, unblocking normal processing of subsequent messages. Add a CloudWatch alarm on the DLQ's message count so failures are surfaced for investigation rather than silently accumulating.

**Q: How would you achieve fan-out — the same event processed independently by three different Go microservices?**
A: SQS alone doesn't support fan-out (one message is consumed by one logical consumer group); publish the event to an SNS topic instead, and subscribe three separate SQS queues (one per microservice) to that topic. SNS delivers a copy of each published message to every subscribed queue, and each service consumes and processes independently at its own pace without affecting the others.
