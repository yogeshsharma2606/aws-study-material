[← Back to Database](README.md) | [Main index](../README.md)

# RDS / Aurora

## What & Why

RDS is managed relational databases (PostgreSQL, MySQL, MariaDB, SQL Server, Oracle) — AWS handles patching, backups, and failover, but the engine underneath is a standard relational database you interact with over the wire protocol you already know. Aurora is AWS's own MySQL/PostgreSQL-compatible engine, re-architected for cloud-native storage (decoupled compute/storage, faster replication, faster failover) at a price premium over vanilla RDS.

**Real-world usage:**
- Any workload needing ACID transactions, joins, and relational integrity — order management, financial ledgers, inventory systems.
- Existing applications with an established relational schema/ORM being lifted into AWS.
- Aurora specifically for workloads needing higher availability/performance than standard RDS, or Aurora Serverless v2 for variable/spiky relational workloads that don't justify a fixed instance size.

## Key Concepts

- **Multi-AZ deployment**: a synchronous standby replica in another AZ; RDS automatically fails over to it (typically 60-120s) on primary failure — this is availability, not a read scaling mechanism (the standby isn't readable in standard RDS Multi-AZ, though Aurora and the newer RDS Multi-AZ cluster deployment do support readable standbys).
- **Read replicas**: asynchronous, eventually consistent replicas for scaling read traffic horizontally, across regions if needed — application must route read-only queries to them explicitly (no automatic query routing).
- **Aurora's storage architecture**: storage is decoupled from compute and replicated 6-ways across 3 AZs automatically; failover is much faster (sub-30s typically) because a new compute node just attaches to the same distributed storage volume rather than needing full data replication.
- **Aurora Serverless v2**: scales compute capacity (ACUs) up/down automatically based on load, billed per ACU-second — good for variable/unpredictable relational workloads without manual instance-size management.
- **Connection limits**: a hard ceiling based on instance size (`max_connections`) — the single most common production incident source when paired with highly concurrent compute (Lambda, large K8s fleets).
- **RDS Proxy**: a managed connection pooler sitting between application compute and the database, multiplexing many application-side connections onto fewer actual database connections — the standard fix for Lambda/high-concurrency-to-RDS connection exhaustion.
- **Backups & point-in-time recovery**: automated snapshots + transaction logs enable restoring to any point within the retention window.

## Go Integration (AWS SDK for Go v2 + database/sql)

Note: talking to the *database itself* uses the standard Go `database/sql` interface plus a driver (e.g. `pgx`, `go-sql-driver/mysql`) — not the AWS SDK. The AWS SDK is used for managing the RDS resource (creating instances, generating IAM auth tokens), not for queries.

Connecting with a database driver, using RDS Proxy as the endpoint:

```go
package main

import (
	"context"
	"database/sql"
	"fmt"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func openDB(ctx context.Context) (*sql.DB, error) {
	dsn := "postgres://app_user:password@my-rds-proxy.proxy-abc123.us-east-1.rds.amazonaws.com:5432/appdb"
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return nil, err
	}
	db.SetMaxOpenConns(10) // even with RDS Proxy, keep per-instance limits sane
	db.SetMaxIdleConns(5)
	return db, db.PingContext(ctx)
}
```

Generating a short-lived IAM authentication token instead of a static password (recommended for least-privilege, credential-rotation-free access):

```go
import "github.com/aws/aws-sdk-go-v2/feature/rds/auth"

func generateAuthToken(ctx context.Context, endpoint, region, dbUser string, cfg aws.Config) (string, error) {
	return auth.BuildAuthToken(ctx, endpoint, region, dbUser, cfg.Credentials)
}
```

Managing the RDS resource itself (infrastructure tooling, not app runtime code):

```go
rdsClient := rds.NewFromConfig(cfg)
_, err := rdsClient.CreateDBInstance(ctx, &rds.CreateDBInstanceInput{
	DBInstanceIdentifier: aws.String("orders-db"),
	Engine:               aws.String("postgres"),
	DBInstanceClass:      aws.String("db.r6g.large"),
	MultiAZ:              aws.Bool(true),
	AllocatedStorage:     aws.Int32(100),
})
```

## Implementation Patterns

- **RDS Proxy in front of Lambda/high-concurrency compute**: decouples the number of application-side connections from the actual database connection count, preventing connection exhaustion under bursty concurrency.
- **Read replica offloading**: route read-heavy/reporting queries to a replica, keep writes (and read-your-own-write-sensitive reads) on the primary — requires explicit application-level routing logic (or a proxy that does statement-based routing).
- **CQRS-lite with Aurora + Redshift**: keep OLTP traffic on Aurora, periodically (or via CDC/Data Migration Service) replicate to Redshift for analytical/reporting workloads so heavy analytics queries don't compete with transactional load.
- **IAM database authentication**: use short-lived IAM-generated tokens instead of static passwords for application database users, removing password rotation as an operational burden.
- **Blue/green deployments for schema changes**: Aurora Blue/Green Deployments let you test a schema/engine-version change on a full replica of production before switching over, minimizing migration risk.

## Pros & Cons

**Pros**
- Full relational semantics: joins, multi-table transactions, mature tooling/ORMs, strong consistency by default.
- Aurora's storage architecture gives faster failover and higher baseline durability/performance than standard RDS at a moderate cost premium.
- Aurora Serverless v2 and read replica autoscaling reduce (but don't eliminate) the capacity-planning burden relative to self-managed databases.

**Cons**
- Fixed connection ceiling per instance size is a hard constraint that doesn't scale the way DynamoDB/serverless data stores do — requires RDS Proxy or careful pool sizing under high concurrency.
- Vertical scaling (bigger instance) has a ceiling; horizontal write scaling isn't native (Aurora doesn't do multi-writer sharding out of the box; read replicas only help reads).
- Multi-AZ failover, while automatic, still causes a brief connection interruption (application must handle reconnect/retry logic) — not seamless like DynamoDB's request-level fault tolerance.
- Higher operational awareness required: schema migrations, index management, query performance tuning are all still your responsibility, unlike a managed NoSQL store.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App - ECS/Lambda"] --> Proxy[RDS Proxy]
    Proxy --> Primary[(Aurora/RDS Primary)]
    Primary -- sync replication --> Standby[(Multi-AZ Standby)]
    Primary -- async replication --> ReadReplica[(Read Replica)]
    App --> ReadReplica
    Primary -->|"CDC / DMS"| Redshift[(Redshift)]
    SecretsManager -.rotates creds.-> Proxy
```

- RDS Proxy sits between compute (especially Lambda) and the database, solving connection exhaustion and enabling faster failover handling for the application.
- Secrets Manager can automatically rotate database credentials on a schedule, with RDS Proxy transparently picking up the new credentials without application changes.
- Change Data Capture (via DMS or Aurora's native integration) feeds Redshift or other analytical systems without burdening the OLTP database with analytical query load.

## Interview Q&A

**Q: Your Lambda functions are hitting "too many connections" errors against RDS under load. Diagnose and fix.**
A: Each concurrent Lambda execution can open its own DB connection, and Lambda concurrency can scale far beyond the database's `max_connections` limit for its instance size. Fix with **RDS Proxy**, which pools/multiplexes many application-side connections onto a much smaller set of actual database connections, and consider capping Lambda's reserved concurrency as a secondary safeguard.

**Q: What's the real difference between RDS Multi-AZ and read replicas, and why do people confuse them?**
A: Multi-AZ is for **availability** — a synchronous standby that RDS automatically fails over to if the primary fails; in standard (non-Aurora, non-cluster) Multi-AZ the standby is not readable and doesn't help with read scaling. Read replicas are for **read scalability** — asynchronous, eventually consistent copies you explicitly route read traffic to; they don't automatically take over on primary failure (you'd have to manually/programmatically promote one). People confuse them because both involve "another copy of the database," but they solve different problems and can be combined.

**Q: Why would you choose Aurora over standard RDS for a new PostgreSQL-based service?**
A: Aurora's storage layer is decoupled from compute and replicated 6 ways across 3 AZs automatically, giving faster failover (seconds, not minutes) and higher baseline durability/performance (especially for read-heavy or replica-heavy workloads, since Aurora replicas share the same underlying storage rather than needing full data copies) — at a moderate cost premium over vanilla RDS Postgres. Choose it when availability/performance headroom matters enough to justify the cost delta; for smaller, cost-sensitive workloads standard RDS is often sufficient.

**Q: How would you handle a zero-downtime schema migration on a production RDS/Aurora database used by a Go service?**
A: Use expand-contract migration: add new columns/tables without removing old ones, deploy application code that writes to both old and new schema (or reads from new with fallback), backfill existing data, cut over reads to the new schema, then remove the old schema in a later deploy — never a single big-bang migration that requires simultaneous schema and code changes. For larger changes, Aurora Blue/Green Deployments let you validate the full migration on a production-data replica before cutover.

**Q: When would DynamoDB be a better choice than RDS/Aurora for a new Go service, and vice versa?**
A: Choose DynamoDB when access patterns are well-understood and key-based, scale/latency requirements are extreme, and you want to avoid connection pooling and capacity planning entirely (especially paired with Lambda). Choose RDS/Aurora when you need ad hoc queries, joins across entities, multi-row/multi-table ACID transactions, or the access patterns are still evolving and a rigid NoSQL schema would be too costly to redesign later.
