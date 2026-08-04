[← Back to main index](../README.md)

# Category 06: Messaging & Event-Driven Integration

This category is the heart of "how do AWS services wire together" questions. Messaging services decouple producers from consumers, absorb load spikes, and enable event-driven architectures — and picking the wrong one (SQS vs SNS vs EventBridge vs Kinesis) is one of the most common senior-level AWS interview discriminators.

## Why This Matters for a Principal/Senior Golang Role

Go's goroutines/channels give you an intuitive mental model for producer/consumer patterns, which makes it natural to reason about SQS polling loops, SNS fan-out, and Kinesis shard consumers. Interviewers expect you to distinguish queue (point-to-point) vs pub/sub (fan-out) vs event bus (routing) vs stream (ordered, replayable log) semantics fluently, and to know how each affects delivery guarantees, ordering, and failure handling.

## The Messaging Spectrum

```mermaid
flowchart TD
    SQS["SQS - queue\n(point-to-point, one consumer per message)"]
    SNS["SNS - pub/sub\n(fan-out to many subscribers)"]
    EventBridge["EventBridge - event bus\n(content-based routing, many sources/targets)"]
    Kinesis["Kinesis - stream\n(ordered, replayable, multiple independent readers)"]
    StepFunctions["Step Functions - orchestration\n(stateful workflow across steps/services)"]
    SNS --> SQS
    EventBridge --> SQS
    EventBridge --> Kinesis
```

- **SQS**: a durable queue — one message is processed by (typically) one consumer; decouples producer speed from consumer speed.
- **SNS**: pub/sub — one message published once, delivered to every subscriber (which can include multiple SQS queues, Lambda functions, HTTP endpoints).
- **EventBridge**: an event bus with content-based routing rules — many producers, many consumers, filtered/routed by event content rather than a fixed topic subscription list.
- **Kinesis**: an ordered, replayable log — multiple independent consumers can read the same stream at their own pace, and replay from an earlier point, unlike SQS's consume-once model.
- **Step Functions**: not a message broker but a stateful orchestrator — coordinates multi-step workflows across other services (often including the messaging services above) with built-in retry/error handling.

## Services in This Category

| Service | One-line role |
|---|---|
| [SQS](01-sqs.md) | Durable point-to-point message queue |
| [SNS](02-sns.md) | Pub/sub fan-out messaging |
| [EventBridge](03-eventbridge.md) | Content-based event routing bus |
| [Kinesis](04-kinesis.md) | Ordered, replayable data streaming |
| [Step Functions](05-step-functions.md) | Stateful workflow orchestration |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    S3[(S3 event)] --> SNS
    SNS --> SQS1[SQS - Service A]
    SNS --> SQS2[SQS - Service B]
    SQS1 --> Lambda1[Lambda]
    App[Go App] --> EventBridge
    EventBridge -- rule --> StepFunctions[Step Functions]
    StepFunctions --> Lambda2[Lambda]
    StepFunctions --> Batch
    KinesisStream[Kinesis Stream] --> Firehose --> S3Analytics[(S3 data lake)]
```

This category is the backbone of the [event-driven microservices pattern](../09-architecture-patterns/02-event-driven-microservices.md) and the [saga/orchestration pattern](../09-architecture-patterns/05-saga-orchestration.md) — expect interviewers to probe how you'd choose between these services for a given decoupling problem.

Continue to: [SQS →](01-sqs.md)
