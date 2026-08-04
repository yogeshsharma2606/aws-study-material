[← Back to Containers](README.md) | [Main index](../README.md)

# App Mesh

## What & Why

App Mesh is AWS's managed service mesh: it deploys Envoy proxy sidecars alongside your containers (ECS, EKS, EC2) and lets you control service-to-service traffic (routing, retries, timeouts, circuit breaking, mTLS, weighted traffic shifting) without changing application code. It's less universally used than the other services in this category, but it's a strong signal question for senior/principal roles because it tests whether you understand the difference between infrastructure-level and application-level resilience.

**Real-world usage:**
- Canary/weighted traffic shifting between two versions of a Go service without building that logic into the application or the ALB.
- Enforcing mTLS between internal microservices for zero-trust networking without each Go service implementing TLS handshake/cert rotation itself.
- Centralizing retry/timeout/circuit-breaking policy so it's consistent across dozens of services instead of re-implementing it (inconsistently) in every service's HTTP client.
- Getting uniform service-to-service observability (request success rate, latency, retries) at the proxy layer regardless of what language each service is written in.

## Key Concepts

- **Virtual node**: represents one of your actual services/task groups (its listener, health check, and backends it's allowed to call).
- **Virtual service / virtual router**: an abstraction other services call *by name*; the router directs to one or more virtual nodes based on routes (can weight traffic across node versions for canary releases).
- **Envoy sidecar**: the actual proxy container injected into each task/pod that intercepts inbound/outbound traffic — App Mesh's control plane just configures Envoy, it doesn't proxy traffic itself.
- **mTLS**: App Mesh can automatically issue and rotate certificates (via ACM Private CA or its own CA) so proxy-to-proxy traffic is encrypted and mutually authenticated, transparent to the application.
- **Retry policy / outlier detection**: configured declaratively on the mesh rather than per-service application code — e.g. "retry idempotent GETs 3x with exponential backoff" applies uniformly.

## Go Integration (AWS SDK for Go v2)

The key insight for App Mesh: **your Go application code typically doesn't change at all.** It just makes a normal HTTP/gRPC call to `http://orders.internal:8080`; the Envoy sidecar intercepts it transparently and applies routing/retry/mTLS policy. This is the main interview talking point — mesh benefits are infrastructure-level, not code-level.

Where Go *does* interact with App Mesh directly is typically in platform/automation tooling that manages mesh configuration:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/appmesh"
	"github.com/aws/aws-sdk-go-v2/service/appmesh/types"
)

func shiftCanaryTraffic(ctx context.Context, meshName, routerName string, canaryWeight int32) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := appmesh.NewFromConfig(cfg)

	_, err = client.UpdateRoute(ctx, &appmesh.UpdateRouteInput{
		MeshName:        aws.String(meshName),
		VirtualRouterName: aws.String(routerName),
		RouteName:       aws.String("orders-route"),
		Spec: &types.RouteSpec{
			HttpRoute: &types.HttpRoute{
				Action: &types.HttpRouteAction{
					WeightedTargets: []types.WeightedTarget{
						{VirtualNode: aws.String("orders-v1"), Weight: aws.Int32(100 - canaryWeight)},
						{VirtualNode: aws.String("orders-v2"), Weight: aws.Int32(canaryWeight)},
					},
				},
			},
		},
	})
	return err
}
```

Application code still benefits from being written with graceful shutdown and context-aware timeouts, since the mesh's retry/timeout behavior compounds with (rather than replaces) sane application-level timeouts.

## Implementation Patterns

- **Canary/weighted release**: shift a small percentage of traffic to a new virtual node version, monitor error rate/latency via the mesh's built-in metrics, ramp up or roll back without redeploying.
- **Circuit breaking / outlier detection**: automatically eject an unhealthy backend instance from the load-balancing pool based on consecutive failures, preventing cascading failures.
- **Uniform mTLS zero-trust networking**: every service-to-service call is encrypted and mutually authenticated at the proxy layer, independent of what each service's application code does.
- **Consistent retry/timeout policy across a polyglot fleet**: define once at the mesh level instead of re-implementing per-language HTTP client configuration (valuable when not every service is Go).

## Pros & Cons

**Pros**
- Decouples resilience/traffic-management policy from application code — consistent behavior across services regardless of language.
- Fine-grained canary/traffic-shifting without redeploying or adding logic to services.
- Uniform L7 observability (success rate, latency, retries) across the whole mesh at the proxy layer.

**Cons**
- Meaningful operational and cognitive overhead: another control plane, sidecar resource consumption (extra CPU/memory per task), and a new class of "why is my request failing" debugging (proxy config vs application bug).
- Added latency per hop (usually small, but nonzero) from the extra proxy layer.
- Smaller adoption/ecosystem than Istio/Linkerd in the broader Kubernetes world — AWS itself has signaled reduced investment in App Mesh relative to other meshes, so many new EKS-based projects choose Istio or Linkerd instead. Worth knowing this nuance if asked "would you actually pick App Mesh today?"

## How It Wires With Other Services

```mermaid
flowchart LR
    ClientSvc[Go Service A + Envoy sidecar] -- mesh-routed call --> Router[Virtual Router]
    Router --> NodeV1[Virtual Node - Service B v1]
    Router --> NodeV2[Virtual Node - Service B v2 - canary]
    ClientSvc --> CW[CloudWatch/X-Ray via Envoy metrics]
    ECS[ECS/EKS Task] -.sidecar injected into.-> ClientSvc
```

- Runs as a sidecar inside ECS tasks or EKS pods — App Mesh itself doesn't require a separate compute layer.
- Emits metrics/traces compatible with CloudWatch and X-Ray, giving service-to-service observability without instrumenting each Go service individually.
- Often paired with Cloud Map for service discovery (the mesh routes to Cloud Map-registered endpoints).

## Interview Q&A

**Q: What problem does a service mesh solve that an ALB alone doesn't?**
A: An ALB handles north-south traffic (external clients into the cluster/service). A service mesh handles east-west traffic (service-to-service calls *within* the system) with fine-grained per-call routing, retries, circuit breaking, and mTLS — capabilities an ALB isn't designed to apply between internal services calling each other directly or via service discovery.

**Q: How would you do a canary release of a new Go service version using App Mesh, without changing application code?**
A: Deploy the new version as a separate virtual node (e.g. `orders-v2`), update the virtual router's route to send a small weighted percentage of traffic to it alongside the existing `orders-v1` node, monitor mesh-level success rate/latency metrics, and progressively shift the weight to 100% (or roll back to 0%) — all via mesh configuration, no application redeploy needed for the traffic-shifting itself.

**Q: What's the operational cost of adopting a service mesh, and when would you decide it's not worth it?**
A: Every task/pod runs an extra Envoy sidecar consuming CPU/memory, there's a new control plane to operate and a new failure mode (proxy misconfiguration) to debug, and it adds latency per hop. For a small number of services with simple, stable communication patterns, this overhead often isn't justified — a mesh pays off once you have enough services that inconsistent per-service retry/timeout/mTLS logic becomes a real reliability and audit problem.

**Q: How does App Mesh achieve mTLS between services without each Go service implementing TLS itself?**
A: The Envoy sidecar terminates and originates TLS on behalf of the application — App Mesh issues certificates (via its own CA or ACM Private CA) to each virtual node and configures Envoy to mutually authenticate with peer proxies. The application's own traffic to/from its local sidecar remains plain HTTP on localhost, so no application code changes for TLS.
