[← Back to Networking & API](README.md) | [Main index](../README.md)

# ELB (Elastic Load Balancing) — ALB & NLB

## What & Why

Elastic Load Balancing distributes incoming traffic across multiple targets (EC2 instances, ECS tasks, IP addresses, Lambda functions) for availability and scale. AWS offers three types: **Application Load Balancer (ALB)** for Layer 7 (HTTP/HTTPS/WebSocket) with content-based routing, **Network Load Balancer (NLB)** for Layer 4 (TCP/UDP) at extreme performance/low latency, and the legacy **Classic Load Balancer** (rarely used/asked about today).

**Real-world usage:**
- ALB in front of an ECS/EC2 fleet of Go HTTP services, doing path-based routing (`/api/orders` -> orders service, `/api/users` -> users service) to multiple target groups from one load balancer.
- NLB for extreme-throughput, low-latency TCP workloads (gRPC services, custom binary protocols, or when you need a static IP per AZ) where ALB's HTTP-layer processing overhead isn't wanted or a non-HTTP protocol is in play.
- NLB as the entry point for AWS PrivateLink endpoint services, exposing a service privately to other VPCs/accounts.

## Key Concepts

- **Target groups**: a named set of targets (instances, IPs, Lambda functions) an ALB/NLB routes to, each with its own health check configuration.
- **Listener rules (ALB)**: match on host header, path, HTTP method, query string, or headers to route to different target groups — the mechanism behind host/path-based routing and blue/green weighted routing.
- **Health checks**: periodic requests to targets; unhealthy targets are automatically removed from rotation — a critical interaction point with your Go service's own `/health` endpoint design (shallow "process is up" vs deep "dependencies are reachable" checks).
- **Sticky sessions**: ALB can bind a client to a specific target via a cookie — often needed for stateful legacy apps, generally avoided in favor of stateless design (session state in Redis/DynamoDB) for scalability.
- **Cross-zone load balancing**: distributes traffic evenly across targets regardless of which AZ they're in (default enabled for ALB, configurable for NLB) — affects load distribution fairness when AZs have uneven target counts.
- **NLB preserves client source IP** by default (Layer 4, no proxy protocol needed in most cases); ALB requires `X-Forwarded-For` header inspection to get the original client IP since it terminates and re-establishes the connection.
- **Connection draining (deregistration delay)**: gives in-flight requests time to complete before a target is fully removed during scale-in or deployment — critical for zero-downtime deploys.

## Go Integration (AWS SDK for Go v2)

Application code interacts with ELB indirectly — your Go service just needs a correct health check endpoint and graceful shutdown handling. Managing target group registration/health programmatically (e.g. custom deployment tooling):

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
	mux.HandleFunc("/health", healthCheckHandler)
	mux.HandleFunc("/", appHandler)

	srv := &http.Server{Addr: ":8080", Handler: mux}

	go func() {
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			panic(err)
		}
	}()

	// graceful shutdown: stop accepting new connections, let in-flight
	// requests finish, cooperating with ALB's deregistration delay
	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGTERM, syscall.SIGINT)
	<-stop

	ctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
	defer cancel()
	srv.Shutdown(ctx)
}

func healthCheckHandler(w http.ResponseWriter, r *http.Request) {
	// deep check: verify DB/cache connectivity, not just "process is alive"
	if !dependenciesHealthy() {
		w.WriteHeader(http.StatusServiceUnavailable)
		return
	}
	w.WriteHeader(http.StatusOK)
}
```

Registering/deregistering targets programmatically via the SDK (rare in application code, common in custom orchestration tooling):

```go
elbv2Client := elasticloadbalancingv2.NewFromConfig(cfg)
_, err := elbv2Client.RegisterTargets(ctx, &elasticloadbalancingv2.RegisterTargetsInput{
	TargetGroupArn: aws.String(targetGroupArn),
	Targets:        []types.TargetDescription{{Id: aws.String(instanceID), Port: aws.Int32(8080)}},
})
```

## Implementation Patterns

- **Path/host-based routing to multiple services from one ALB**: reduces the number of load balancers needed for a microservices architecture, using listener rules instead of one ALB per service.
- **Weighted target groups for blue/green or canary**: an ALB listener rule can split traffic by weight across two target groups (old/new version), enabling gradual rollout without a service mesh.
- **Graceful shutdown coordinated with deregistration delay**: set the target group's deregistration delay to comfortably exceed your Go service's expected in-flight request duration, and implement `SIGTERM` handling that stops accepting new work but finishes existing requests before exiting.
- **NLB for static IP requirements**: when downstream clients need to allowlist a fixed IP (common with partner integrations), an NLB provides a static IP per AZ (via Elastic IP), which ALB does not.

## Pros & Cons

**ALB Pros**: content-based routing, native WebSocket/HTTP2 support, integrates with WAF, simplest option for typical HTTP microservices.
**ALB Cons**: adds HTTP-layer processing overhead/latency compared to NLB; not suitable for non-HTTP protocols.

**NLB Pros**: ultra-low latency, handles millions of requests/sec, preserves client source IP, static IP support, works for any TCP/UDP protocol.
**NLB Cons**: no content-based routing (Layer 4 only — can't route based on HTTP path/headers), less rich integration with WAF (works, but designed primarily for ALB/CloudFront).

**General Cons of load balancers overall**: another layer to misconfigure health checks/timeouts on; a load balancer with too-aggressive health check intervals/thresholds can cause unnecessary target flapping under transient load spikes.

## How It Wires With Other Services

```mermaid
flowchart LR
    R53[Route 53] --> ALB
    CF[CloudFront] --> ALB
    ALB -->|"path / host rules"| TG1["Target Group: Orders Service"]
    ALB -->|"path / host rules"| TG2["Target Group: Users Service"]
    TG1 --> ECS1[ECS Tasks]
    TG2 --> ECS2[ECS Tasks]
    NLB --> TG3[Target Group: gRPC Service]
    WAF -.attached to.-> ALB
```

- ALB is the standard front door for containerized/EC2-backed HTTP services, often itself fronted by CloudFront for edge caching/TLS, and protected by WAF for L7 threat filtering.
- NLB is commonly used for non-HTTP protocols, extreme scale, or as the entry point behind AWS PrivateLink for exposing a service to other accounts/VPCs privately.
- Both integrate with Auto Scaling Groups/ECS services for automatic target registration as capacity scales.

## Interview Q&A

**Q: When would you choose NLB over ALB for a Go service?**
A: When you need raw TCP/UDP support for a non-HTTP protocol (custom binary protocol, gRPC where you want L4 rather than L7 routing, though ALB does support gRPC too), need to preserve the original client IP without relying on `X-Forwarded-For`, need a static IP per AZ for partner IP allowlisting, or need the absolute lowest latency/highest throughput ALB's HTTP-layer processing doesn't provide.

**Q: How do you achieve zero-downtime deployments with an ALB in front of your Go service?**
A: Configure health checks that accurately reflect application readiness (not just process liveness), set an appropriate deregistration delay so in-flight requests can complete when a target is removed, and implement graceful shutdown in the Go service (catch `SIGTERM`, stop accepting new connections via `http.Server.Shutdown`, let in-flight requests finish within the deregistration delay window) so the rolling deployment (ECS service update or ASG instance refresh) never drops active requests.

**Q: What's the difference between a shallow and a deep health check, and what's the risk of getting it wrong?**
A: A shallow health check just confirms the process/HTTP server is responding (e.g. returns 200 unconditionally); a deep health check verifies the service's actual dependencies (database connectivity, downstream service reachability) are healthy. Too shallow, and the load balancer keeps routing traffic to instances that are "up" but functionally broken (can't reach their database). Too deep/strict (e.g. failing health checks on a transient downstream blip), and you risk cascading failures where all instances get marked unhealthy simultaneously and traffic has nowhere to go — deep checks need careful thresholds/timeouts to avoid this.

**Q: How does an ALB know the real client IP if it terminates the TCP connection?**
A: ALB operates as a reverse proxy — it terminates the client's connection and opens a new one to the target, inserting the original client IP into the `X-Forwarded-For` HTTP header (and `X-Forwarded-Proto`/`X-Forwarded-Port`). The Go application must read this header (via middleware) rather than the raw socket's remote address to get the true client IP — a common bug source when developers use `r.RemoteAddr` directly behind an ALB and always see the load balancer's IP instead.

**Q: How would you route traffic to different microservices (Go binaries) from a single ALB?**
A: Configure listener rules based on host header (e.g. `orders.api.example.com` vs `users.api.example.com`) or path prefix (e.g. `/orders/*` vs `/users/*`), each rule forwarding to a different target group backing a different ECS service/EC2 fleet — consolidating routing into one ALB instead of provisioning one load balancer per microservice, which reduces cost and operational overhead.
