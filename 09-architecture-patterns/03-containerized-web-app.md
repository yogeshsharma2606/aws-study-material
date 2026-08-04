[← Main index](../README.md)

# Pattern: Containerized Web App

## The Pattern

A traditional (but modernized) three-tier web application: a containerized Go API fleet behind a load balancer, backed by a relational database and a cache, deployed via CI/CD with blue/green releases. This is the dominant pattern for mid-to-large Go services with steady, predictable traffic and a relational data model.

```mermaid
flowchart TD
    Client --> R53[Route 53]
    R53 --> CF[CloudFront]
    CF --> WAF
    WAF --> ALB
    ALB --> ECS["ECS/Fargate Service - Go API"]
    ECS --> Cache[(ElastiCache Redis)]
    Cache -- cache miss --> RDS[(RDS/Aurora)]
    ECS --> SecretsManager
    ECS --> S3[(S3 - user uploads)]
    ECS --> CWLogs[CloudWatch Logs]
    CICD[CI/CD Pipeline] --> ECR[(ECR)]
    ECR --> ECS
```

## Why This Combination

- **ECS/Fargate over Lambda**: steady, predictable traffic with long-lived connections (DB pools, WebSocket support) and no 15-minute execution ceiling fits containers better than functions here — this is the classic "steady vs spiky" traffic decision point discussed throughout this guide.
- **ALB in front, not API Gateway**: for a container-native architecture without the need for API Gateway's Lambda-specific integrations (throttling/auth are handled at WAF/ALB/application level instead), ALB is simpler and cheaper.
- **RDS/Aurora, not DynamoDB**: relational data with joins, multi-table transactions, and evolving query patterns — the workload this pattern is built for.
- **ElastiCache in front of RDS**: absorbs read-heavy traffic and reduces database load/latency, critical since RDS's connection/throughput ceiling is a harder constraint than DynamoDB's.
- **WAF + CloudFront at the edge**: filters malicious traffic and caches static/cacheable content before it ever reaches the ECS fleet, reducing both attack surface and origin load.

## Request Flow Walkthrough

1. Client resolves the domain via Route 53, hits CloudFront (edge caching + TLS termination), passes through WAF (L7 filtering) before reaching the ALB.
2. ALB routes to the ECS service's target group using path/host-based rules, load balancing across running Fargate tasks.
3. The Go application checks ElastiCache first for cacheable reads; on a cache miss, queries RDS/Aurora and populates the cache.
4. Database credentials are never hardcoded — pulled from Secrets Manager at task start (native ECS secret injection), with automatic rotation configured.
5. User-uploaded files go directly to S3 (often via a pre-signed URL pattern) rather than through the application server's own disk.
6. CI/CD builds a new image on every merge to main, pushes to ECR, and CodeDeploy performs a blue/green deployment to ECS with automatic rollback on CloudWatch alarm breach.

## Go Implementation Sketch (Cache-Aside + Graceful Shutdown)

```go
package main

import (
	"context"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/health", healthHandler)
	mux.HandleFunc("/api/products/", getProductHandler) // uses cache-aside against ElastiCache + RDS

	srv := &http.Server{Addr: ":8080", Handler: mux}
	go srv.ListenAndServe()

	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGTERM)
	<-stop

	ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second) // < ALB deregistration delay
	defer cancel()
	srv.Shutdown(ctx)
}
```

## Trade-offs to Discuss in an Interview

- **Connection pool sizing**: with a fixed, known ECS task count (unlike Lambda's unpredictable concurrency), `db.SetMaxOpenConns` can be tuned deliberately against RDS's `max_connections`, and RDS Proxy becomes optional rather than mandatory — a key contrast with the serverless pattern.
- **Steady-state cost efficiency**: at high, predictable utilization, this pattern (especially with Reserved/Savings Plans or EC2-backed ECS) is typically cheaper than the equivalent Lambda-based serverless pattern — the crossover point is a common interview discussion.
- **Deployment risk management**: blue/green via CodeDeploy + CloudWatch alarm-based auto-rollback is essential here since a bad deploy affects all traffic to a long-running fleet, unlike Lambda's natural per-invocation isolation.
- **Cache invalidation complexity**: introducing ElastiCache adds a real consistency/staleness trade-off that the serverless+DynamoDB pattern mostly avoids (single-digit-ms DynamoDB reads often don't need a cache layer at all).

## Related Services

[ECS](../02-containers/01-ecs.md) · [Fargate](../02-containers/03-fargate.md) · [ALB](../05-networking-api/02-elb-alb-nlb.md) · [RDS/Aurora](../04-database/02-rds-aurora.md) · [ElastiCache](../04-database/03-elasticache.md) · [Secrets Manager](../07-security-identity/03-secrets-manager.md) · [WAF](../07-security-identity/05-waf.md) · [CI/CD](../08-observability-devops-iac/05-cicd-codepipeline.md)
