[← Back to main index](../README.md)

# Category 05: Networking & API

Networking is the category interviewers use to check whether you actually understand how a request travels from a user's browser to your Go code and back — DNS resolution, edge caching, load balancing, and API routing/auth, plus the private networking (VPC) that makes any of it secure.

## Why This Matters for a Principal/Senior Golang Role

You'll be expected to reason about latency (where does each hop add time?), security boundaries (public subnet vs private subnet, security groups vs NACLs), and how to expose a Go service safely and performantly to the internet. This is also where "how does X call Y securely" system design questions live.

## The Request Path

```mermaid
flowchart LR
    User --> R53["Route 53 - DNS"]
    R53 --> CF["CloudFront - edge cache/CDN"]
    CF --> Origin{"Origin"}
    Origin --> ALB["ALB - Application Load Balancer"]
    Origin --> APIGW["API Gateway"]
    ALB --> ECS["ECS/EC2 - Go service"]
    APIGW --> Lambda["Lambda - Go handler"]
```

- **Route 53**: resolves your domain name to an IP/endpoint, with health-check-based failover and routing policies (latency, geolocation, weighted).
- **CloudFront**: caches and serves content from edge locations close to users, terminates TLS, can front either an ALB, API Gateway, or S3.
- **ALB**: Layer-7 load balancer for container/EC2-backed services — path/host-based routing, WebSocket support.
- **API Gateway**: managed API front door, typically paired with Lambda — handles auth, throttling, request/response transformation without you writing that plumbing.
- All of this sits inside a **VPC**, which defines the private network boundary (subnets, route tables, security groups) everything else operates within.

## Services in This Category

| Service | One-line role |
|---|---|
| [VPC](01-vpc.md) | Your private network boundary — subnets, routing, security groups |
| [ELB (ALB/NLB)](02-elb-alb-nlb.md) | Layer-7/Layer-4 load balancing across compute targets |
| [API Gateway](03-api-gateway.md) | Managed API front door for REST/HTTP/WebSocket APIs |
| [CloudFront](04-cloudfront.md) | Global CDN / edge caching and TLS termination |
| [Route 53](05-route53.md) | DNS resolution, health checks, traffic routing policies |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart TD
    R53[Route 53] --> CF[CloudFront]
    CF --> ALB[ALB]
    CF --> APIGW[API Gateway]
    ALB --> ECS[ECS/EC2 in private subnet]
    APIGW --> Lambda[Lambda]
    ECS --> RDS[(RDS in private subnet)]
    Lambda --> DDB[(DynamoDB)]
    VPCEndpoint[VPC Endpoint] --> S3[(S3)]
```

Networking is the connective tissue of both the [serverless API pattern](../09-architecture-patterns/01-serverless-api-pattern.md) and the [containerized web app pattern](../09-architecture-patterns/03-containerized-web-app.md) — same DNS/CDN front door, different compute/routing layer underneath.

Continue to: [VPC →](01-vpc.md)
