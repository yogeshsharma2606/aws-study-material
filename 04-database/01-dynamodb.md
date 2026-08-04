[← Back to Database](README.md) | [Main index](../README.md)

# DynamoDB

## What & Why

DynamoDB is a fully managed, serverless NoSQL key-value/wide-column database offering single-digit-millisecond latency at virtually unlimited scale, with no servers, patching, or connection-pool management. It's the single most frequently asked-about database in AWS + Go interviews because it forces a genuinely different mental model from relational databases: you design your table around *access patterns*, not entities.

**Real-world usage:**
- High-scale, low-latency APIs (user profiles, session state, product catalogs, shopping carts) where access patterns are known upfront and horizontal scale matters more than ad hoc querying.
- Event-driven architectures: DynamoDB Streams triggering Lambda for real-time processing (audit logs, search index updates, cache invalidation).
- Serverless applications paired with Lambda — no connection pool exhaustion problem, unlike RDS.
- Gaming leaderboards, IoT device state, and other write-heavy, key-based access workloads.

## Key Concepts

- **Partition key (+ optional sort key)**: determines physical data distribution; a well-chosen key avoids "hot partitions." Composite keys (partition + sort) enable range queries within a partition.
- **Single-table design**: modeling multiple entity types in one table using generic `PK`/`SK` attributes and overloaded key patterns, to satisfy many access patterns with minimal queries — the signature DynamoDB interview topic.
- **Global Secondary Index (GSI) / Local Secondary Index (LSI)**: GSIs allow querying by a different key than the base table (eventually consistent, own throughput); LSIs share the base table's partition key with an alternate sort key (strongly consistent option available, but fixed at table creation).
- **Read/write capacity modes**: On-Demand (pay per request, scales automatically, simpler) vs Provisioned (set RCU/WCU, cheaper at predictable steady load, can autoscale within bounds).
- **Consistency**: eventually consistent reads (default, cheaper) vs strongly consistent reads (double the cost, not available on GSIs).
- **DynamoDB Streams**: a change-data-capture log of item-level modifications, consumable by Lambda for event-driven side effects.
- **Conditional writes / optimistic locking**: `ConditionExpression` prevents lost updates without needing distributed locks (e.g. `attribute_not_exists(PK)` for create-if-not-exists, or a version-number check).
- **TTL**: automatic item expiration (e.g. sessions, temporary locks) without manual cleanup jobs.
- **Transactions**: `TransactWriteItems`/`TransactGetItems` for ACID operations across multiple items/tables, at additional cost/throughput consumption.

## Go Integration (AWS SDK for Go v2)

Using the higher-level `attributevalue` marshaling for idiomatic Go structs:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb/types"
)

type Order struct {
	PK     string // "ORDER#123"
	SK     string // "METADATA"
	Status string
	Total  float64
}

func putOrder(ctx context.Context, client *dynamodb.Client, order Order) error {
	item, err := attributevalue.MarshalMap(order)
	if err != nil {
		return err
	}
	_, err = client.PutItem(ctx, &dynamodb.PutItemInput{
		TableName:           aws.String("orders"),
		Item:                item,
		ConditionExpression: aws.String("attribute_not_exists(PK)"), // optimistic create
	})
	return err
}

func getOrder(ctx context.Context, client *dynamodb.Client, orderID string) (*Order, error) {
	out, err := client.GetItem(ctx, &dynamodb.GetItemInput{
		TableName: aws.String("orders"),
		Key: map[string]types.AttributeValue{
			"PK": &types.AttributeValueMemberS{Value: "ORDER#" + orderID},
			"SK": &types.AttributeValueMemberS{Value: "METADATA"},
		},
	})
	if err != nil || out.Item == nil {
		return nil, err
	}
	var order Order
	err = attributevalue.UnmarshalMap(out.Item, &order)
	return &order, err
}
```

Querying a single-table design for "all items belonging to a customer" (customer metadata + all their orders in one query):

```go
out, err := client.Query(ctx, &dynamodb.QueryInput{
	TableName:              aws.String("app-table"),
	KeyConditionExpression: aws.String("PK = :pk"),
	ExpressionAttributeValues: map[string]types.AttributeValue{
		":pk": &types.AttributeValueMemberS{Value: "CUSTOMER#42"},
	},
})
```

## Implementation Patterns

- **Single-table design**: overload `PK`/`SK` to store multiple entity types (e.g. `CUSTOMER#42` / `METADATA` and `CUSTOMER#42` / `ORDER#123`) so a single `Query` retrieves a customer and all their orders in one round trip — trades query flexibility for read efficiency.
- **Adjacency list pattern**: model many-to-many relationships (e.g. users and groups) using GSIs to query "both directions" (all groups for a user, all users for a group) from the same table.
- **Write-sharding for hot partitions**: append a random/calculated suffix to a partition key that would otherwise receive disproportionate traffic (e.g. a popular "today's date" key), then fan-in reads across shards.
- **Event sourcing via Streams**: use DynamoDB Streams + Lambda to propagate changes to other systems (search index, cache invalidation, audit trail) without dual-writing from the application.
- **TTL-based expiry** for session tokens, idempotency keys, and temporary locks instead of manual cleanup batch jobs.

## Pros & Cons

**Pros**
- Virtually unlimited horizontal scale with consistent single-digit-ms latency, no capacity planning in On-Demand mode.
- No connection pooling problem — a perfect pairing with Lambda's massive, unpredictable concurrency.
- Built-in TTL, Streams, point-in-time recovery, and global tables (multi-region active-active) without extra infrastructure.

**Cons**
- No joins, no ad hoc querying — every access pattern must be designed upfront; adding a new query pattern later often requires a new GSI or a data model change/migration.
- Query flexibility trade-off is a real cost: analytics/reporting queries are painful (typically solved by streaming to Redshift/S3 + Athena instead).
- Costs can spike unpredictably under On-Demand for spiky/high-volume workloads without monitoring; Provisioned mode requires capacity planning to avoid throttling.
- Item size limit (400KB) and eventual consistency defaults (GSIs are always eventually consistent) require careful design for use cases needing strict consistency or large payloads.

## How It Wires With Other Services

```mermaid
flowchart LR
    APIGW[API Gateway] --> Lambda
    Lambda --> DDB[(DynamoDB)]
    DDB -- Streams --> LambdaStream[Lambda stream consumer]
    LambdaStream --> OpenSearch[OpenSearch index]
    LambdaStream --> SNS
    DDB -- export --> S3[(S3)]
    S3 --> Athena
```

- Most commonly paired with Lambda + API Gateway in the [serverless REST API pattern](../09-architecture-patterns/01-serverless-api-pattern.md) — no RDS Proxy needed since DynamoDB has no persistent connections to exhaust.
- DynamoDB Streams is the standard mechanism to react to changes (CDC-style) — feeding search indexes, caches, or downstream event buses without application code doing dual writes.
- For analytics, export to S3 (native export feature or Streams + Firehose) and query via Athena/Redshift Spectrum rather than trying to run analytical queries directly against DynamoDB.

## Interview Q&A

**Q: Walk me through how you'd design a DynamoDB table for an e-commerce system with customers, orders, and order items.**
A: Use single-table design with a generic `PK`/`SK`: customer metadata at `PK=CUSTOMER#<id>, SK=METADATA`, orders at `PK=CUSTOMER#<id>, SK=ORDER#<orderId>`, and order items either denormalized into the order item or as `PK=ORDER#<orderId>, SK=ITEM#<itemId>` depending on whether you need to query items independently of their parent order. A `Query` on `PK=CUSTOMER#<id>` retrieves the customer and all their orders in one request. Add a GSI (e.g. `GSI1PK=ORDER_STATUS#<status>`) if you need to query orders by status across all customers.

**Q: Why doesn't DynamoDB have the connection-pool exhaustion problem that RDS has with Lambda?**
A: DynamoDB is accessed over HTTPS via the AWS SDK, not a persistent stateful TCP connection with server-side connection state like a relational database — each request is an independent, stateless HTTP call handled by DynamoDB's request-routing layer, which scales horizontally without a fixed "max connections" ceiling the way a single RDS instance does.

**Q: What causes a "hot partition" in DynamoDB, and how do you fix it?**
A: A hot partition occurs when a disproportionate share of read/write traffic targets the same partition key value (e.g. all writes going to `DATE#2026-08-04` on a high-traffic day), because DynamoDB's throughput is distributed per-partition, not just per-table. Fix by adding a random or calculated suffix to shard the key (e.g. `DATE#2026-08-04#3`) and fanning out reads across shards, or by redesigning the access pattern to distribute load more evenly across partition key values.

**Q: When would you NOT use DynamoDB, even in a serverless architecture?**
A: When you need complex ad hoc queries/joins across entities, strong relational integrity (foreign keys, multi-table transactions beyond DynamoDB's limited `TransactWriteItems` scope), or your access patterns are still evolving/unknown (DynamoDB punishes late-discovered query patterns much more than a relational schema does). In those cases RDS/Aurora (or Aurora Serverless for a "still mostly serverless" compromise) is a better fit.

**Q: How do you handle a "read-modify-write" update safely in DynamoDB without a distributed lock?**
A: Use a `ConditionExpression` for optimistic concurrency control — read the item (including a version number or the field being checked), then write with a condition like `version = :expectedVersion`, incrementing the version on success. If the condition fails (someone else wrote in between), DynamoDB rejects the write and the application retries the read-modify-write cycle.
