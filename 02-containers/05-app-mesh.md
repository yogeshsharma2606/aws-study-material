[← Back to Containers](README.md) | [Main index](../README.md)

# ECS Service Connect, VPC Lattice & App Mesh Migration

> **Current-service note (verified August 2026):** AWS App Mesh reaches end of support on **September 30, 2026**. Do not propose App Mesh for a greenfield design. Know it as a migration topic; use ECS Service Connect, VPC Lattice, or an EKS-native mesh such as Istio according to the requirements.

## What & Why

Modern AWS service networking solves how services discover, reach, observe, and protect one another without every team building bespoke networking logic.

- **ECS Service Connect** is the default starting point for service-to-service connectivity inside ECS. ECS manages discovery names and a proxy data plane, and provides traffic health, retries, outlier detection, and CloudWatch metrics.
- **VPC Lattice** connects services across VPCs and accounts with service networks, auth policies, and managed application-layer routing. It is broader than one ECS cluster.
- **Istio/other Kubernetes meshes** remain relevant on EKS when teams need Kubernetes portability or advanced mesh features.
- **App Mesh** is now a migration concern only. Existing workloads must move before its end-of-support date.

**Real-world usage:**
- Giving ECS services stable short names such as `http://orders:8080` while tasks scale and change IPs.
- Connecting services owned by different accounts/VPCs through a governed VPC Lattice service network.
- Adding retries, outlier detection, and traffic metrics without implementing them inconsistently in every Go client.
- Migrating an App Mesh fleet using parallel services and gradual traffic shifting rather than an in-place conversion.

## Key Concepts

- **Service Connect namespace**: a logical discovery namespace shared by ECS services. Client aliases provide the DNS name and port applications use.
- **Managed proxy**: Service Connect adds an AWS-managed proxy to each configured task. Account for its CPU/memory overhead in task sizing.
- **Service network (VPC Lattice)**: a boundary that associates services and VPCs across accounts; clients reach services through the network rather than direct peering between every VPC.
- **Auth policy**: VPC Lattice can use AWS IAM auth policies for service-to-service access. Network reachability and application authorization remain separate concerns.
- **Retries and timeouts**: infrastructure retries can amplify traffic and compound application deadlines. Keep Go request contexts/timeouts and retry budgets coherent with the platform.
- **North-south vs east-west**: ALB/API Gateway commonly handle ingress; Service Connect or VPC Lattice handle internal service connectivity.
- **Migration choice**: Service Connect is ECS-focused and simple; VPC Lattice is useful for cross-VPC/account service networking; Istio fits advanced EKS/Kubernetes requirements.

## Go Integration

Service Connect and VPC Lattice are configured on the platform; application code normally calls a stable service name with an ordinary, context-aware HTTP client:

```go
package orders

import (
	"context"
	"fmt"
	"net/http"
	"time"
)

var inventoryClient = &http.Client{Timeout: 2 * time.Second}

func reserveInventory(ctx context.Context, orderID string) error {
	req, err := http.NewRequestWithContext(
		ctx,
		http.MethodPost,
		"http://inventory:8080/reservations/"+orderID,
		nil,
	)
	if err != nil {
		return err
	}

	resp, err := inventoryClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusCreated {
		return fmt.Errorf("inventory returned %s", resp.Status)
	}
	return nil
}
```

The short name `inventory` is a Service Connect client alias. The same application-level disciplines still apply: deadlines, idempotency, bounded retries, structured logs, and graceful shutdown.

## Implementation Patterns

- **ECS-native service connectivity**: enable Service Connect for services in a namespace; use stable aliases rather than task IPs or custom discovery code.
- **Cross-account service network**: publish selected services into VPC Lattice and use auth policies to restrict which principals/service networks may invoke them.
- **Defense against retry storms**: give each request one end-to-end deadline and a bounded retry budget; do not independently configure aggressive retries in Go, the proxy, and the caller's load balancer.
- **Blue/green App Mesh migration**: create replacement ECS services with Service Connect or VPC Lattice, validate them in parallel, shift traffic with ALB/Route 53, then remove App Mesh resources.
- **EKS portability**: choose Istio or another Kubernetes-native mesh only when its feature depth/portability justifies the control-plane and sidecar complexity.

## Pros & Cons

**Pros**
- Stable service discovery and health-aware connectivity without custom registries.
- Service Connect has low operational overhead for ECS-native workloads.
- VPC Lattice reduces cross-VPC/account networking and authorization complexity.
- Consistent traffic metrics and resilience controls across polyglot services.

**Cons**
- Proxies consume task resources and create another layer to debug.
- Platform retries can worsen overload unless budgets and idempotency are designed deliberately.
- VPC Lattice adds request-processing/data charges and AWS coupling.
- Advanced mesh requirements on EKS may still require a more operationally complex Kubernetes mesh.

## How It Wires With Other Services

```mermaid
flowchart LR
    Client["ECS service: orders"] -->|"short name + standard port"| SC["ECS Service Connect"]
    SC --> Inventory["ECS service: inventory"]
    SC --> CW["CloudWatch metrics"]
    CrossAccount["Client in another VPC/account"] --> Lattice["VPC Lattice service network"]
    Lattice --> Inventory
    IAM["IAM auth policy"] -. authorizes .-> Lattice
    Old["Existing App Mesh service"] -. "blue/green migration" .-> SC
```

- Use Service Connect when the communicating services are primarily ECS workloads and the desired scope is ECS-managed discovery/connectivity.
- Use VPC Lattice when the boundary spans clusters, VPCs, accounts, or mixed compute targets.
- Keep ALB/API Gateway for public or centralized ingress; these options complement rather than automatically replace ingress.

## Interview Q&A

**Q: Would you choose App Mesh for a new system in 2026?**
A: No. AWS ends App Mesh support on September 30, 2026. I would first clarify the workload boundary: ECS-only service connectivity points to Service Connect; cross-VPC/account service networking points to VPC Lattice; advanced EKS portability/features may justify Istio. For an existing App Mesh estate, I would plan a tested blue/green migration rather than extending the dependency.

**Q: Service Connect vs VPC Lattice — how do you decide?**
A: Service Connect is the simpler ECS-native choice for discovery, connectivity, traffic health, and metrics between ECS services. VPC Lattice operates at a broader service-network boundary and is valuable when clients and services span VPCs/accounts or mixed compute. I would compare scope, authorization needs, required routing features, migration effort, and per-request/data cost.

**Q: What can go wrong when both the Go client and the proxy retry?**
A: Retries multiply across layers and can turn a small failure into a retry storm. Use an end-to-end context deadline, retry only transient/idempotent operations, cap attempts with jittered backoff, and assign one layer clear ownership of most retries. Monitor attempt counts and downstream saturation, not just final success rate.

**Q: What problem does internal service networking solve that an ALB alone does not?**
A: An ALB primarily handles ingress and centralized routing. Internal service networking gives changing service instances stable names plus east-west health, observability, authorization, and resilience controls. An internal ALB can connect services, but creating one per service can add cost and operational overhead and does not provide the same service-network abstraction.

**Q: How would you migrate from App Mesh without downtime?**
A: Inventory mesh features first because Service Connect and VPC Lattice are not one-for-one replacements. Create parallel replacement services, validate discovery/auth/telemetry and failure behavior, shift traffic gradually through ALB or Route 53, watch error/latency/retry metrics, keep rollback available, then decommission App Mesh before September 30, 2026.

**Official references:** [App Mesh end-of-support notice](https://docs.aws.amazon.com/app-mesh/latest/userguide/what-is-app-mesh.html) · [AWS migration to ECS Service Connect](https://aws.amazon.com/blogs/containers/migrating-from-aws-app-mesh-to-amazon-ecs-service-connect/) · [ECS service interconnection guidance](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/interconnecting-services.html)
