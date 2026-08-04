[← Back to Database](README.md) | [Main index](../README.md)

# DocumentDB

## What & Why

DocumentDB is a managed document database that implements the MongoDB wire protocol/API (specific compatible version, not a full MongoDB fork) — teams already using MongoDB's driver/query model can move to AWS-managed infrastructure (storage decoupled from compute like Aurora, automated backups/patching) without rewriting their data access layer.

**Real-world usage:**
- Migrating an existing MongoDB-based application to AWS without a full data-model rewrite.
- Content management systems, catalogs, or user-profile stores with naturally nested/variable-shape documents (JSON-like) that don't fit cleanly into a rigid relational schema but still benefit from richer querying than DynamoDB offers.
- Teams whose engineers already know MongoDB's query language/aggregation framework and want to keep that mental model while gaining AWS-managed operations.

## Key Concepts

- **MongoDB API compatibility, not identical MongoDB**: DocumentDB supports a defined compatible API version (e.g. 5.0, 4.0 compatibility) — not every MongoDB feature/version is supported, and there are documented differences (e.g. some aggregation pipeline stages, multi-document transaction semantics) that matter for migration planning.
- **Decoupled storage architecture**: like Aurora, storage is separated from compute and replicated across AZs automatically, giving fast failover and simplified read replica creation (replicas share the same storage volume).
- **Read replicas**: up to 15 read replicas sharing the same underlying storage (near-zero replication lag since they read the same storage volume, unlike traditional async replication) — a notable architectural difference from RDS read replicas.
- **Document model**: schema-less JSON-like (BSON) documents — flexible for evolving/nested data shapes, at the cost of less enforced structure than a relational schema.
- **Indexes**: supports single-field, compound, and (with the appropriate compatibility version) some specialized indexes — but not the full breadth of native MongoDB's index types.
- **TTL indexes**: automatic document expiration, similar in purpose to DynamoDB's TTL.

## Go Integration (mongo-go-driver)

Like RDS and ElastiCache, application code uses the standard MongoDB driver (not the AWS SDK) to talk to DocumentDB, since it speaks the MongoDB wire protocol:

```go
package main

import (
	"context"
	"time"

	"go.mongodb.org/mongo-driver/bson"
	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"
)

type Product struct {
	ID       string   `bson:"_id"`
	Name     string   `bson:"name"`
	Tags     []string `bson:"tags"`
	Price    float64  `bson:"price"`
}

func connect(ctx context.Context) (*mongo.Client, error) {
	// DocumentDB requires TLS by default; the CA bundle is downloaded from AWS
	opts := options.Client().
		ApplyURI("mongodb://appuser:password@docdb-cluster.cluster-abc123.us-east-1.docdb.amazonaws.com:27017/?tls=true&replicaSet=rs0&readPreference=secondaryPreferred").
		SetTLSConfig(loadDocDBTLSConfig())
	return mongo.Connect(ctx, opts)
}

func findProductsByTag(ctx context.Context, client *mongo.Client, tag string) ([]Product, error) {
	coll := client.Database("catalog").Collection("products")
	cursor, err := coll.Find(ctx, bson.M{"tags": tag})
	if err != nil {
		return nil, err
	}
	defer cursor.Close(ctx)

	var products []Product
	err = cursor.All(ctx, &products)
	return products, err
}
```

`readPreference=secondaryPreferred` routes reads to replicas when available, taking advantage of DocumentDB's near-zero-lag shared-storage replicas for read scaling without impacting the primary.

## Implementation Patterns

- **Read replica offloading with near-zero lag**: unlike RDS's async replicas, DocumentDB replicas share the same storage volume as the primary, so routing reads to replicas via `readPreference` gives read scaling with much less staleness risk than traditional replication.
- **Schema versioning within documents**: since there's no enforced schema, applications typically embed a `schemaVersion` field per document and handle multiple versions in application code during gradual migrations, rather than requiring a hard cutover migration.
- **Change streams for event-driven reactions**: similar in spirit to DynamoDB Streams — react to document inserts/updates/deletes to trigger downstream processing (search index updates, cache invalidation) without polling.
- **TTL indexes for ephemeral documents**: automatic expiration for session-like or cache-like documents stored in DocumentDB rather than a separate cache layer.

## Pros & Cons

**Pros**
- Familiar MongoDB query/aggregation model for teams with existing MongoDB expertise, easing migration from self-managed or Atlas-hosted MongoDB.
- Decoupled storage architecture gives fast failover and cheap, near-real-time read replicas compared to traditional replication.
- Fully managed patching/backups/scaling reduces the operational burden of self-hosting MongoDB.

**Cons**
- Not 100% MongoDB-compatible — specific aggregation stages, transaction semantics, and newer MongoDB features may be missing or behave differently, which can surprise teams expecting a drop-in replacement; requires careful compatibility testing before migration.
- Generally more expensive than self-hosted MongoDB or DynamoDB for equivalent workloads, and less "serverless" than DynamoDB (no pay-per-request pricing model in the same way).
- Smaller ecosystem/tooling maturity than either native MongoDB (Atlas) or DynamoDB — fewer AWS-native integrations (e.g. no direct Streams-to-Lambda equivalent as seamless as DynamoDB Streams, though change streams exist) and less community troubleshooting content.
- If you don't already have a MongoDB investment, DynamoDB or RDS are usually better default choices — DocumentDB's main justification is compatibility/migration, not being the best tool for a greenfield project.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App - ECS/EC2"] --> DocDBPrimary[(DocumentDB Primary)]
    DocDBPrimary -- shared storage --> DocDBReplica[(DocumentDB Read Replica)]
    App -- readPreference=secondaryPreferred --> DocDBReplica
    DocDBPrimary -- change stream --> LambdaConsumer[Lambda change stream consumer]
    LambdaConsumer --> OpenSearch
    SecretsManager -.credentials.-> App
```

- Runs inside a VPC (no public endpoint by default), typically accessed from ECS/EC2/Lambda within the same VPC or via VPC peering/Transit Gateway.
- Change streams can feed a Lambda consumer for search-index updates or event propagation, analogous to DynamoDB Streams but using MongoDB's change stream API.
- Credentials are typically managed via Secrets Manager with rotation, similar to RDS.

## Interview Q&A

**Q: When would you choose DocumentDB over DynamoDB for a document-shaped data model?**
A: When the team already has MongoDB expertise/tooling and wants to preserve the MongoDB query/aggregation model (rich ad hoc queries, aggregation pipelines) rather than redesigning around DynamoDB's access-pattern-first single-table approach, or when migrating an existing MongoDB application with minimal data-layer rewrite. For greenfield projects without existing MongoDB investment, DynamoDB is usually preferable for its serverless scaling model and deeper native AWS integration.

**Q: What's a common migration risk when moving from self-hosted MongoDB to DocumentDB?**
A: DocumentDB implements a specific MongoDB-compatible API version, not the full feature set of any given native MongoDB version — certain aggregation pipeline stages, transaction guarantees, or driver features may behave differently or be unsupported. Migration requires testing the actual query/aggregation workload against DocumentDB's compatibility documentation before cutover, not assuming full drop-in compatibility.

**Q: How does DocumentDB's read replica architecture differ from a typical RDS read replica, and why does it matter?**
A: DocumentDB (like Aurora) decouples storage from compute — replicas read from the same underlying storage volume as the primary rather than receiving asynchronously replicated data, so replication lag is typically much lower (often sub-second) than RDS's traditional async replication. This makes routing read traffic to replicas safer for use cases with tighter staleness tolerance.

**Q: Your team is deciding between DocumentDB, DynamoDB, and RDS for a new catalog service with variable, nested product attributes — how do you decide?**
A: If the team has no existing MongoDB investment, weigh DynamoDB (serverless scale, but requires access-pattern-first design and less flexible ad hoc querying of nested/varying attributes) against RDS with a JSON/JSONB column (relational core with flexible nested fields via Postgres JSONB, if most queries are still structured/relational). DocumentDB is the right choice mainly when the team specifically wants MongoDB's query/aggregation ergonomics for the variable/nested data without giving up managed infrastructure — not simply because the data happens to be document-shaped.
