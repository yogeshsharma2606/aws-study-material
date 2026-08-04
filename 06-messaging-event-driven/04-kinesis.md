[← Back to Messaging & Event-Driven](README.md) | [Main index](../README.md)

# Kinesis (Data Streams)

## What & Why

Kinesis Data Streams is a managed, ordered, replayable log for high-throughput streaming data — think "Kafka, but managed by AWS." Unlike SQS (message consumed once and gone) or SNS (delivered once per subscriber then gone), Kinesis retains data for a configurable window (default 24 hours, up to 365 days) so multiple independent consumers can read the stream at their own pace, and even replay from an earlier position.

**Real-world usage:**
- Real-time analytics pipelines: clickstream data, IoT telemetry, application logs/metrics ingested at high volume and processed/aggregated in near-real-time.
- Multiple independent consumer applications reading the same stream for different purposes (one computing real-time dashboards, another archiving to S3, another feeding a fraud-detection model) without interfering with each other.
- Change Data Capture (CDC) pipelines feeding data from operational databases into analytical stores (Redshift, OpenSearch) via Kinesis Data Firehose.
- Ordered event processing where sequence matters within a partition (e.g. all events for a given user/device must be processed in order).

## Key Concepts

- **Shards**: the unit of throughput and parallelism — each shard supports up to 1MB/sec (or 1,000 records/sec) writes and 2MB/sec reads; a stream's total capacity scales with shard count.
- **Partition key**: determines which shard a record goes to (via hashing) — records with the same partition key always land on the same shard, preserving order *within* that partition key, but not across the whole stream.
- **Sequence number**: a per-shard, monotonically increasing identifier for each record, used for ordering and resuming consumption from a specific point.
- **Consumer types**: standard (shared throughput) consumers polling via `GetRecords`, vs **Enhanced Fan-Out** consumers getting a dedicated 2MB/sec pipe per consumer (avoiding throughput contention when multiple consumer applications read the same stream).
- **Kinesis Client Library (KCL)**: handles shard discovery, checkpointing, and load balancing across a consumer application's workers — the standard way to build a robust Kinesis consumer without reimplementing this coordination logic (available for Go via `github.com/aws/amazon-kinesis-client` bindings or third-party libraries).
- **Checkpointing**: consumers track the last successfully processed sequence number per shard so they can resume from that point after a restart, rather than reprocessing from the beginning or losing their place.
- **On-demand vs Provisioned capacity mode**: On-demand auto-scales shard count based on throughput (simpler, newer default); Provisioned requires manually managing shard count/resharding for capacity planning.
- **Kinesis Data Firehose**: a fully managed *delivery* service (not the same as Data Streams) that reads from a stream (or receives data directly) and loads it into S3/Redshift/OpenSearch with automatic batching/buffering/format conversion — the standard "just get my stream data into a data lake" tool.

## Go Integration (AWS SDK for Go v2)

Producer:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/kinesis"
)

func putClickEvent(ctx context.Context, streamName, userID string, data []byte) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := kinesis.NewFromConfig(cfg)

	_, err = client.PutRecord(ctx, &kinesis.PutRecordInput{
		StreamName:   aws.String(streamName),
		Data:         data,
		PartitionKey: aws.String(userID), // ensures all of one user's events land on the same shard, preserving order
	})
	return err
}
```

A basic consumer loop (in production, use KCL for shard coordination/checkpointing rather than hand-rolling this):

```go
func consumeShard(ctx context.Context, client *kinesis.Client, streamName, shardID string) error {
	iterOut, err := client.GetShardIterator(ctx, &kinesis.GetShardIteratorInput{
		StreamName:        aws.String(streamName),
		ShardId:           aws.String(shardID),
		ShardIteratorType: types.ShardIteratorTypeTrimHorizon, // or LATEST, or AFTER_SEQUENCE_NUMBER for resuming
	})
	if err != nil {
		return err
	}

	shardIterator := iterOut.ShardIterator
	for shardIterator != nil {
		out, err := client.GetRecords(ctx, &kinesis.GetRecordsInput{ShardIterator: shardIterator})
		if err != nil {
			return err
		}
		for _, record := range out.Records {
			processRecord(record.Data)
			// checkpoint record.SequenceNumber somewhere durable (e.g. DynamoDB)
		}
		shardIterator = out.NextShardIterator
	}
	return nil
}
```

Lambda consuming Kinesis directly via an event source mapping (the most common pattern in practice, avoiding manual shard iteration entirely):

```go
func handler(ctx context.Context, kinesisEvent events.KinesisEvent) error {
	for _, record := range kinesisEvent.Records {
		processRecord(record.Kinesis.Data)
	}
	return nil // Lambda's event source mapping handles checkpointing automatically
}
```

## Implementation Patterns

- **Multiple independent consumers on one stream**: one stream feeds a real-time dashboard consumer, an S3 archival consumer (often via Firehose), and a fraud-detection consumer simultaneously, each at its own pace with its own checkpoint — impossible with SQS's consume-once model.
- **Partition key design for ordering + parallelism**: choose a partition key granular enough to distribute load across shards (avoiding hot shards) but coarse enough to preserve necessary ordering (e.g. partition by user ID or device ID, not a global constant or fully random value).
- **Kinesis + Firehose for data lake ingestion**: Data Streams for real-time processing needs, Firehose subscribed to the same stream (or as a direct ingestion target) for buffered, batched delivery into S3/Redshift without custom batching code.
- **Enhanced Fan-Out for multiple high-throughput consumers**: when several consumer applications need full-throughput dedicated read access to the same stream, use Enhanced Fan-Out to avoid them competing for the shared 2MB/sec-per-shard read throughput.
- **Replay for reprocessing**: resume a consumer from an earlier sequence number (or `TRIM_HORIZON`) to reprocess historical data after a bug fix, within the stream's retention window.

## Pros & Cons

**Pros**
- True multi-consumer, replayable stream semantics — the only service in this category giving independent consumers their own pace and replay capability.
- High, scalable throughput via sharding, suitable for very high-volume telemetry/clickstream/log ingestion.
- Ordering guaranteed within a partition key, useful for per-entity sequential processing requirements.

**Cons**
- Meaningfully more operational complexity than SQS/SNS: shard management (or on-demand mode to avoid it), checkpointing logic, and the KCL's coordination model all require more understanding than a simple queue.
- No ordering guarantee *across* the whole stream, only within a partition key — a common source of confusion for teams expecting global ordering.
- Cost model (shard-hours or on-demand throughput pricing) can be less intuitive than SQS/SNS's per-request pricing, and over-provisioned shards (in Provisioned mode) waste money.
- Retention window (even at max 365 days) means it's not a permanent store — data destined for long-term storage still needs to land in S3/a database eventually (typically via Firehose).

## How It Wires With Other Services

```mermaid
flowchart LR
    Producer["Go App / IoT devices"] --> Kinesis[Kinesis Data Stream]
    Kinesis --> Lambda[Lambda consumer]
    Kinesis --> Firehose[Kinesis Data Firehose]
    Firehose --> S3[(S3 data lake)]
    Firehose --> Redshift[(Redshift)]
    Kinesis --> KCLApp[Custom KCL consumer app]
    Kinesis --> Analytics[Kinesis Data Analytics / Managed Flink]
```

- Lambda's Kinesis event source mapping is the most common consumption pattern for moderate-throughput real-time processing, with AWS handling checkpointing/shard coordination transparently.
- Firehose is the standard bridge from a real-time stream to durable storage (S3) or an analytical store (Redshift, OpenSearch) without custom batching/delivery code.
- Feeds into the broader [data pipeline pattern](../09-architecture-patterns/04-data-pipeline-batch-stream.md) as the "stream" half of a batch-vs-stream architecture decision.

## Interview Q&A

**Q: What's the fundamental difference between Kinesis and SQS that determines when you'd use each?**
A: SQS is a queue — a message is removed (or becomes invisible then eventually deleted) once processed, designed for one logical consumer group. Kinesis is a retained, ordered log — the same data remains available for multiple independent consumers to read at their own pace within the retention window, and consumers can replay from an earlier point. Use SQS for task/work-item distribution to one processing group; use Kinesis when multiple independent systems need to consume the same ordered event stream, or when replay capability matters.

**Q: How does Kinesis guarantee ordering, and what's a common misunderstanding about this?**
A: Kinesis guarantees ordering only *within* a single shard, and records are routed to shards based on their partition key — so all records with the same partition key land on the same shard and are strictly ordered relative to each other, but there's no ordering guarantee across different partition keys/shards. A common misunderstanding is expecting global ordering across the entire stream, which Kinesis does not provide; if you need strict cross-record ordering, all those records need the same partition key, which limits how much you can parallelize across shards.

**Q: How would you choose a partition key for a Kinesis stream ingesting user activity events?**
A: Use something like the user ID as the partition key — this ensures all of a given user's events are processed in order (landing on the same shard) while still distributing load reasonably evenly across shards as long as no single user generates disproportionate traffic. Avoid a constant/low-cardinality partition key (creates a hot shard) and avoid a fully random key if any ordering guarantee is needed for related events.

**Q: What's the difference between Kinesis Data Streams and Kinesis Data Firehose?**
A: Data Streams is the core real-time, ordered, replayable ingestion/storage layer that you write custom consumer applications against (or use Lambda's event source mapping). Firehose is a fully managed *delivery* service — it doesn't require you to write consumer code at all; you point it at a destination (S3, Redshift, OpenSearch, a third-party HTTP endpoint) and it handles buffering, batching, format conversion, and retries automatically, either reading from a Data Stream or receiving records directly via its own PutRecord API.

**Q: A team wants multiple independent applications to process the same real-time event feed without them interfering with each other's processing rate — how would you architect this?**
A: Use Kinesis Data Streams as the shared ingestion point rather than SQS/SNS, since each consumer application can independently track its own checkpoint/sequence-number position and read the stream at its own pace within the retention window, unaffected by other consumers' processing speed or failures. If multiple consumer applications each need full-throughput dedicated reads (avoiding shared 2MB/sec-per-shard contention), enable Enhanced Fan-Out for each of them.
