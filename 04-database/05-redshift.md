[← Back to Database](README.md) | [Main index](../README.md)

# Redshift

## What & Why

Redshift is a managed, columnar data warehouse built for analytical (OLAP) queries across large historical datasets — aggregations, joins across billions of rows, BI dashboards — as opposed to the transactional (OLTP), row-oriented workloads RDS/DynamoDB handle. It exists because running heavy analytical queries directly against a production OLTP database would degrade the very transactions the business depends on.

**Real-world usage:**
- Business intelligence/reporting dashboards aggregating data across the whole business (sales, usage, financials) that would be far too slow and disruptive to run against a live OLTP database.
- Data warehousing: consolidating data from multiple operational databases (RDS, DynamoDB exports), event streams (Kinesis), and third-party sources into one queryable analytical store.
- Ad hoc analytics for data science/analyst teams needing SQL access to large historical datasets without touching production systems.

## Key Concepts

- **Columnar storage**: data is stored column-by-column rather than row-by-row, so aggregate queries over a subset of columns across millions/billions of rows only read the relevant columns — dramatically faster than row-oriented storage for analytical patterns, but comparatively poor for single-row lookups/updates (the opposite trade-off from OLTP databases).
- **Massively Parallel Processing (MPP)**: queries are distributed across multiple compute nodes, each processing a slice of the data in parallel — scaling query performance by adding nodes.
- **Redshift Spectrum**: query data directly in S3 (as an external table, e.g. Parquet/ORC) without loading it into Redshift first — blurs the line between "data lake" and "data warehouse."
- **Distribution styles & sort keys**: how data is physically distributed across nodes (`KEY`, `ALL`, `EVEN`) and sorted within each node — critical for query performance, a very common Redshift-specific tuning topic.
- **Redshift Serverless**: pay-per-use compute (RPUs) that scales automatically, removing the need to manage a fixed cluster size — the modern default for variable/unpredictable analytical workloads.
- **COPY command**: the standard, highly parallel way to bulk-load data from S3 into Redshift tables — far more efficient than row-by-row `INSERT`.
- **Workload Management (WLM) / query queues**: prioritizes and isolates resource allocation between different query workloads (e.g. ETL jobs vs interactive BI queries) so one doesn't starve the other.

## Go Integration (AWS SDK for Go v2 + database/sql)

Like RDS, you can connect with a standard PostgreSQL-wire-protocol driver (Redshift's query interface is Postgres-compatible) for ad hoc/application-triggered queries:

```go
package main

import (
	"context"
	"database/sql"

	_ "github.com/lib/pq"
)

func queryDailyRevenue(ctx context.Context, db *sql.DB) (float64, error) {
	var total float64
	err := db.QueryRowContext(ctx,
		`SELECT SUM(amount) FROM sales WHERE sale_date = CURRENT_DATE`,
	).Scan(&total)
	return total, err
}
```

For programmatic, credential-less query execution (common in Lambda-triggered reporting jobs), the **Redshift Data API** avoids managing persistent DB connections/VPC networking from the caller entirely:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/redshiftdata"
)

func runAsyncQuery(ctx context.Context, clusterID, database, sql string) (*redshiftdata.ExecuteStatementOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := redshiftdata.NewFromConfig(cfg)

	return client.ExecuteStatement(ctx, &redshiftdata.ExecuteStatementInput{
		ClusterIdentifier: aws.String(clusterID),
		Database:          aws.String(database),
		Sql:               aws.String(sql),
	})
	// poll DescribeStatement / GetStatementResult for results
}
```

Bulk-loading from S3 (typically issued as SQL from a Go orchestration tool, not a per-row SDK call):

```go
_, err = db.ExecContext(ctx, `
	COPY sales FROM 's3://my-data-lake/sales/2026-08-04/'
	IAM_ROLE 'arn:aws:iam::123456789012:role/redshift-s3-read'
	FORMAT AS PARQUET;
`)
```

## Implementation Patterns

- **ELT over ETL**: land raw data in S3 first, then use `COPY`/Spectrum to load or query it directly in Redshift, transforming with SQL after loading rather than a separate transform step beforehand — leverages Redshift's parallel compute for the transform itself.
- **Redshift Spectrum for cold/rarely-queried data**: keep hot, frequently-queried data in Redshift's native storage, and query colder historical data directly from S3 via Spectrum, balancing cost against query latency.
- **Separate WLM queues for ETL vs BI**: prevent a heavy nightly ETL load from starving interactive dashboard queries by isolating them into different workload management queues with their own resource allocations.
- **CDC pipeline from OLTP to Redshift**: use DMS (Database Migration Service) or a Kinesis/Firehose-based pipeline to continuously replicate changes from RDS/Aurora into Redshift for near-real-time analytics without querying the OLTP system directly.

## Pros & Cons

**Pros**
- Purpose-built for exactly the aggregation/join-heavy analytical query patterns OLTP databases handle poorly — often orders of magnitude faster for BI/reporting workloads.
- Redshift Spectrum blurs the data lake/warehouse line, letting you query S3 data directly without a full load step.
- Redshift Serverless removes cluster-sizing decisions for variable workloads.

**Cons**
- Poor fit for OLTP-style single-row lookups/updates/high-frequency small transactions — using Redshift as a general-purpose application database is a common and costly mistake.
- Requires genuine tuning knowledge (distribution styles, sort keys, vacuum/analyze maintenance) to get good performance at scale — easy to misconfigure and get poor query performance despite the underlying MPP architecture.
- Cost can scale significantly with cluster size/serverless RPU usage for large, frequent analytical workloads — needs monitoring and right-sizing.
- Data freshness is typically batch/near-real-time (via ETL/CDC pipelines), not instantaneous like querying the OLTP source directly — an inherent latency trade-off of a separate analytical store.

## How It Wires With Other Services

```mermaid
flowchart LR
    RDS[(RDS/Aurora)] -->|"DMS / CDC"| Redshift[(Redshift)]
    S3[(S3 data lake)] -- COPY --> Redshift
    S3 -- Spectrum external table --> Redshift
    Kinesis --> Firehose --> S3
    Redshift --> QuickSight[QuickSight BI dashboards]
    Redshift --> DataAPI[Redshift Data API] --> Lambda
```

- Data typically arrives via S3 (batch loads via `COPY`, or streamed via Kinesis Data Firehose landing in S3 then loaded/queried via Spectrum) or via CDC replication from RDS/Aurora.
- BI tools (QuickSight, or third-party like Tableau/Looker) connect to Redshift for dashboards; the Redshift Data API allows serverless/Lambda-based query execution without managing persistent connections.
- Rarely a *source* of truth for application writes — almost always a downstream analytical consumer fed by other systems.

## Interview Q&A

**Q: Why can't you just run your analytical/reporting queries directly against your production RDS database?**
A: Analytical queries (large aggregations, full-table scans, complex joins across big historical ranges) compete for the same CPU/IO/lock resources as transactional traffic on a row-oriented OLTP database, risking latency spikes or lock contention for the production workload the business depends on. Redshift's columnar, MPP architecture is purpose-built for these query patterns and runs them in a physically separate system, isolating analytical load from transactional load entirely.

**Q: What's the difference between row-oriented and columnar storage, and why does it matter for analytics?**
A: Row-oriented storage (RDS/Aurora/DynamoDB) stores all columns of a row together, efficient for reading/writing whole records (typical OLTP access pattern). Columnar storage (Redshift) stores each column's values together across all rows, so a query that aggregates one or two columns across millions of rows only reads those columns' data blocks — far less I/O than reading full rows, making it much faster for analytical aggregation/scan-heavy queries, at the cost of being inefficient for single-row inserts/updates/lookups.

**Q: How would you keep a Redshift-based reporting system reasonably up to date with an OLTP RDS database, without querying RDS directly for reports?**
A: Set up a CDC pipeline — either AWS Database Migration Service (DMS) doing ongoing replication from RDS into Redshift, or an event-driven pipeline (RDS -> CDC/Debezium-style capture -> Kinesis/Firehose -> S3 -> Redshift COPY/Spectrum) — running on a schedule or near-real-time cadence appropriate to the reporting freshness requirement, decoupling analytical query load entirely from the production database.

**Q: What are distribution styles and sort keys, and why do they matter for Redshift performance?**
A: Distribution style controls how a table's rows are physically distributed across compute nodes (`KEY` co-locates rows with the same key value on the same node, ideal for tables frequently joined on that key; `ALL` replicates small dimension tables to every node to avoid network shuffling during joins; `EVEN` round-robins for tables without a clear join pattern). Sort keys determine the on-disk order within each node, which lets Redshift skip large blocks of irrelevant data (zone maps) for range-filtered queries. Poor choices here are the most common cause of "why is my Redshift query slow despite the MPP architecture" performance problems.

**Q: When would you use Redshift Spectrum instead of loading data into Redshift natively?**
A: When the data is large, infrequently queried, or still needed by other tools directly from S3 (avoiding data duplication), Spectrum lets you query it as an external table without an ETL load step or consuming Redshift's own storage — appropriate for historical/cold data or data lake integration, at some query performance cost compared to natively stored, sorted, distributed Redshift tables for frequently-hit hot data.
