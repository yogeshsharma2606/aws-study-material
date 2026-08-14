[← Main index](../README.md)

# Pattern: Data Pipeline — Batch vs Stream

## The Pattern

Two complementary shapes for moving data from operational systems into an analytical/data-lake destination: **batch** (periodic, large chunks, higher latency, simpler) and **stream** (continuous, low-latency, more operational complexity). Most mature data platforms run both simultaneously for different use cases.

```mermaid
flowchart TD
    subgraph Batch [Batch Pipeline]
        RDS1[(RDS)] -- nightly export --> S3Raw[(S3 - raw zone)]
        S3Raw -->|"Glue / Batch job"| S3Curated[(S3 - curated zone)]
        S3Curated --> Athena
        S3Curated --> Redshift[(Redshift)]
    end
    subgraph Stream [Stream Pipeline]
        App[Go App] -- events --> Kinesis[Kinesis Data Stream]
        Kinesis --> LambdaEnrich[Lambda - enrich/transform]
        LambdaEnrich --> Firehose[Kinesis Data Firehose]
        Firehose --> S3Raw
        Kinesis --> RealtimeDashboard[Real-time dashboard consumer]
    end
```

## Why This Combination

- **Batch for large, non-time-sensitive transforms**: nightly database exports and heavy ETL transforms don't need real-time processing infrastructure — S3 + a scheduled Batch/Glue job is simpler and cheaper than a stream for this shape of work.
- **Stream for anything needing near-real-time visibility**: dashboards, fraud detection, or any use case where "find out about it tomorrow" isn't acceptable needs Kinesis, not a nightly batch job.
- **S3 as the universal landing zone**: both pipelines converge on S3 as the durable, cheap, query-able-in-place data lake — Athena/Redshift Spectrum can query it directly regardless of which pipeline produced it.
- **Firehose bridges stream to storage**: rather than writing custom batching/buffering code to get Kinesis records into S3 efficiently, Firehose handles this automatically (with configurable buffer size/interval trade-offs between latency and file size efficiency).

## Data Flow Walkthrough

**Batch path**: A scheduled job (EventBridge Scheduler-triggered Batch job or Lambda) exports RDS data nightly into S3's raw zone, then a transform step (AWS Glue, or a custom Go-based Batch job) produces a curated, query-optimized (e.g. Parquet, partitioned) version for Athena/Redshift to consume — appropriate for reporting/BI where next-day freshness is fine.

**Stream path**: The Go application publishes events directly to Kinesis as they happen (clickstream, order events). A Lambda consumer enriches/transforms records in near-real-time for a live dashboard, while Firehose independently buffers and batches the same (or a parallel) stream into S3 for durable storage and later batch-style analysis — giving both real-time and durable-archive value from one event stream.

**Convergence**: Both pipelines ultimately land data in S3, letting Athena/Redshift Spectrum query across batch-derived and stream-derived data uniformly, and letting Redshift's native `COPY` bulk-load either source for heavier analytical workloads.

## Go Implementation Sketch (Stream Producer + Enrichment Consumer)

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/service/kinesis"
)

func publishClickEvent(ctx context.Context, client *kinesis.Client, userID string, payload []byte) error {
	_, err := client.PutRecord(ctx, &kinesis.PutRecordInput{
		StreamName:   aws.String("clickstream"),
		Data:         payload,
		PartitionKey: aws.String(userID),
	})
	return err
}
```

```go
// Lambda enrichment consumer, reading from Kinesis via event source mapping
func handler(ctx context.Context, kinesisEvent events.KinesisEvent) error {
	for _, record := range kinesisEvent.Records {
		enriched := enrichWithGeoAndUserData(record.Kinesis.Data)
		publishToFirehose(ctx, enriched) // Firehose then batches this into S3
	}
	return nil
}
```

## Trade-offs to Discuss in an Interview

- **Latency vs operational complexity**: batch is simpler to build/debug/reason about; stream gives near-real-time value but requires understanding shard management, checkpointing, and partition key design. Don't reach for streaming infrastructure if next-day batch freshness genuinely satisfies the business requirement.
- **Cost model differences**: batch jobs run on a schedule and cost only during execution; streaming infrastructure (Kinesis shards, always-on Lambda consumers) has a more continuous cost profile — worth explicitly comparing for a given data volume/freshness requirement.
- **Schema evolution across the pipeline**: both batch exports and stream event schemas need versioning discipline since downstream consumers (Athena queries, dashboards) depend on a stable shape — a schema registry (EventBridge's, or a standalone one) helps enforce this for the stream side.
- **Exactly-once vs at-least-once processing**: Kinesis/Lambda consumers should be idempotent (at-least-once delivery), while batch jobs re-running due to failure need idempotent write patterns too (e.g. overwrite-by-partition rather than append-only, to avoid duplicate data on job retry).

## Related Services

[S3](../03-storage/01-s3.md) · [Kinesis](../06-messaging-event-driven/04-kinesis.md) · [Redshift](../04-database/05-redshift.md) · [RDS/Aurora](../04-database/02-rds-aurora.md) · [Lambda](../01-compute-serverless/02-lambda.md) · [AWS Batch](../01-compute-serverless/03-aws-batch.md) · [EventBridge](../06-messaging-event-driven/03-eventbridge.md)
