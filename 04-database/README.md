[← Back to main index](../README.md)

# Category 04: Database

Database questions are where "senior/principal" is really tested: not "what is DynamoDB" but "why DynamoDB over RDS here, what does that cost you, and how do you model access patterns for it." This category covers the relational/NoSQL/cache/analytics spectrum you're expected to navigate fluently.

## Why This Matters for a Principal/Senior Golang Role

Go services are the primary consumer of every database in this category. You need working knowledge of `database/sql` + drivers for RDS, the AWS SDK's DynamoDB client and single-table design, `go-redis` for ElastiCache, and — just as importantly — the judgment to know which one fits a given access pattern, consistency requirement, and scale.

## The Database Spectrum

```mermaid
flowchart TD
    RDS["RDS/Aurora\n(relational, SQL, ACID)"]
    DDB["DynamoDB\n(key-value/wide-column, massive scale)"]
    Cache["ElastiCache\n(in-memory, Redis/Memcached)"]
    DocDB["DocumentDB\n(MongoDB-compatible document store)"]
    Redshift["Redshift\n(columnar, analytics/OLAP)"]
    RDS -.OLTP.-> Redshift
```

- **RDS/Aurora**: relational, SQL, strong consistency, transactions — the default when you need joins/ACID guarantees.
- **DynamoDB**: serverless key-value/wide-column store, near-infinite horizontal scale, single-digit-ms latency, but requires access-pattern-first schema design.
- **ElastiCache**: in-memory cache/data store (Redis or Memcached) in front of a slower primary database, or as a primary store for ephemeral data (sessions, rate limits, leaderboards).
- **DocumentDB**: MongoDB-API-compatible managed document database, for teams standardized on MongoDB's document model/drivers.
- **Redshift**: columnar data warehouse for OLAP/analytics queries across large historical datasets — not a transactional database.

## Services in This Category

| Service | One-line role |
|---|---|
| [DynamoDB](01-dynamodb.md) | Serverless NoSQL key-value/wide-column store at massive scale |
| [RDS / Aurora](02-rds-aurora.md) | Managed relational databases (Postgres/MySQL/etc.) with ACID transactions |
| [ElastiCache](03-elasticache.md) | Managed in-memory Redis/Memcached for caching and low-latency data |
| [DocumentDB](04-documentdb.md) | Managed MongoDB-compatible document database |
| [Redshift](05-redshift.md) | Columnar data warehouse for analytics/BI at scale |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    App["Go App - ECS/Lambda"] --> Cache[(ElastiCache)]
    Cache -- cache miss --> RDS[(RDS/Aurora)]
    App --> DDB[(DynamoDB)]
    DDB -- Streams --> Lambda
    RDS -->|"CDC / ETL"| Redshift[(Redshift)]
    S3[(S3 data lake)] --> Redshift
```

Database choice cascades directly into your [architecture patterns](../09-architecture-patterns/) — a serverless API almost always pairs Lambda with DynamoDB (no connection pool problem), while a containerized web app typically pairs ECS with RDS + ElastiCache (connection pools are manageable with a stable task count).

Continue to: [DynamoDB →](01-dynamodb.md)
