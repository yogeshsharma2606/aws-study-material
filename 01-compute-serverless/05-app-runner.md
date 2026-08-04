[← Back to Compute & Serverless](README.md) | [Main index](../README.md)

# App Runner

## What & Why

App Runner is AWS's "give me a container or a source repo and a URL" service — fully managed build, deploy, TLS, load balancing, and auto-scaling (including scale-to-zero-ish idle pricing) with none of the cluster/VPC configuration Fargate/ECS normally require. It's the closest AWS equivalent to Heroku/Google Cloud Run.

**Real-world usage:**
- Small-to-mid Go microservices/APIs that need HTTPS + auto-scaling with minimal setup — internal tools, MVPs, low-traffic public APIs.
- Teams that want container portability (same image runs locally, in CI, in App Runner) without adopting ECS/EKS's operational surface.
- Straightforward "container in, public URL out" services where VPC-level networking control isn't a hard requirement.

## Key Concepts

- **Source-based vs image-based deployment**: point App Runner at a GitHub repo (it builds using a buildpack/`apprunner.yaml`) or give it a pre-built image in ECR — the image-based path is what most Go teams use since Go build steps are simple to containerize themselves.
- **Auto scaling configuration**: concurrency-per-instance target, min/max instance count — App Runner scales instances based on concurrent request count.
- **VPC connector**: by default App Runner egress is public internet only; a VPC connector is required to privately reach an RDS instance or other resources inside a VPC.
- **Automatic deployments**: can trigger a new deployment automatically on every push to the connected branch/ECR image tag.
- **Health checks**: HTTP or TCP checks that gate instance rotation and rollback.

## Go Integration (AWS SDK for Go v2)

The Go application itself is a normal containerized HTTP server (App Runner just needs it to listen on the configured port, default 8080):

```go
package main

import (
	"log"
	"net/http"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
	})
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

```dockerfile
FROM golang:1.23 AS build
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o server .

FROM gcr.io/distroless/static
COPY --from=build /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

Creating/updating an App Runner service from a Go deploy tool:

```go
client := apprunner.NewFromConfig(cfg)
_, err := client.StartDeployment(ctx, &apprunner.StartDeploymentInput{
	ServiceArn: aws.String("arn:aws:apprunner:us-east-1:123456789012:service/go-api/abcdef"),
})
```

## Implementation Patterns

- **Image-based deploys from ECR + CI**: CI builds/pushes to ECR, then triggers `StartDeployment` (or relies on auto-deploy-on-push) — keeps build logic in your own CI rather than App Runner's buildpacks.
- **VPC connector for private RDS/ElastiCache access**: without it App Runner can only reach public endpoints; add a connector to reach resources inside your VPC's private subnets.
- **API Gateway/CloudFront in front of App Runner** when you need custom domains with advanced routing, WAF, or edge caching beyond what App Runner's default HTTPS endpoint provides.

## Pros & Cons

**Pros**
- Fastest path from container image to a public HTTPS URL with auto-scaling — no cluster, no ALB, no ASG to configure.
- Pay-per-use pricing with a low-traffic idle tier is cheaper than an always-on Fargate service for spiky/low-volume APIs.
- Built-in CI hook (auto-deploy on ECR push or repo push) removes a chunk of pipeline plumbing.

**Cons**
- Much less control than ECS/Fargate: no custom networking topology by default (needs a VPC connector bolt-on), fewer scaling knobs, no service mesh integration.
- Cold-start-like latency when scaling from zero/idle for low-traffic services — not ideal for latency-critical always-warm requirements without paying for a higher minimum instance count.
- Smaller feature surface (less mature than ECS/EKS ecosystem) — fewer available integrations, less community tooling.
- Regional availability and some AWS integrations lag behind ECS/Fargate.

## How It Wires With Other Services

```mermaid
flowchart LR
    User --> AppRunner[App Runner Service]
    ECR[(ECR image)] --> AppRunner
    AppRunner -- VPC Connector --> RDS[(RDS in private subnet)]
    AppRunner --> SecretsManager[Secrets Manager]
    CF[CloudFront] --> AppRunner
```

- Image source is typically ECR, populated by a CI pipeline.
- Private data access (RDS, ElastiCache) requires an explicit VPC connector — a frequent gotcha for engineers used to Fargate's native VPC placement.
- Secrets/config are pulled from Secrets Manager or Parameter Store via environment variable references configured on the service, avoiding baked-in secrets in the image.

## Interview Q&A

**Q: How does App Runner compare to Fargate for a Go microservice, and when would you pick one over the other?**
A: Both are serverless container platforms, but App Runner trades control for simplicity — no ALB/cluster/task-definition setup, automatic HTTPS and scaling, built-in CI hooks. Fargate (via ECS/EKS) gives you full VPC networking control, service mesh integration, and more scaling/placement knobs. Pick App Runner for simple, small-to-mid services where speed of setup matters more than networking control; pick Fargate when you need private VPC-native networking, multiple containers per task, or deeper ECS/EKS ecosystem integration.

**Q: Your App Runner service needs to reach an RDS instance in a private subnet — what's missing by default and how do you fix it?**
A: By default App Runner's outbound traffic goes over the public internet, not your VPC, so it can't reach a private RDS instance. You add a **VPC connector** (attached to specific subnets/security groups) to give the service private network egress into your VPC.

**Q: How would you avoid cold-start latency for a customer-facing App Runner service with unpredictable traffic?**
A: Set a minimum instance count greater than zero in the auto-scaling configuration so at least N instances stay warm, and tune the max-concurrency-per-instance target so scale-out triggers before request queuing causes latency spikes.

**Q: What are the limits of App Runner that would push you back toward ECS/Fargate?**
A: Needing multiple containers per task (sidecars), custom load balancer behavior (path-based routing, WebSockets nuances), service discovery/mesh (App Mesh, Cloud Map), fine-grained placement (specific AZs, capacity providers), or deep integration with an existing ECS-based platform — App Runner intentionally hides all of that complexity, which becomes a ceiling once you need it.
