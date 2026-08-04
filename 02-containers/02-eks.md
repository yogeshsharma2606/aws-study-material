[← Back to Containers](README.md) | [Main index](../README.md)

# EKS (Elastic Kubernetes Service)

## What & Why

EKS is AWS's managed Kubernetes control plane — AWS runs and patches the k8s API server/etcd for you, while you manage (or delegate to Fargate/managed node groups) the worker nodes. You get the full standard Kubernetes API and ecosystem, wired into AWS-specific integrations (IAM for service accounts, VPC CNI, ALB ingress controller).

**Real-world usage:**
- Organizations standardizing on Kubernetes across multiple clouds/on-prem for portability, or already running k8s elsewhere and extending to AWS.
- Platform teams that need the k8s ecosystem's depth: Helm charts, custom operators/CRDs, GitOps (ArgoCD/Flux), service meshes (Istio/Linkerd), advanced scheduling (node affinity, taints/tolerations, bin-packing).
- Large Go microservice fleets where the extra operational complexity of k8s is justified by scale and the need for a consistent multi-team deployment platform.

## Key Concepts

- **Control plane vs data plane**: AWS manages/scales/patches the control plane (API server, etcd, scheduler); you manage the data plane (worker nodes) unless using Fargate.
- **Node groups**: Managed Node Groups (AWS handles provisioning/lifecycle of EC2 workers) vs self-managed nodes vs Fargate profiles (serverless pods, no nodes at all).
- **IRSA (IAM Roles for Service Accounts)**: maps a Kubernetes ServiceAccount to an IAM role via OIDC federation, so pods get fine-grained AWS permissions without node-wide IAM roles or static credentials — the standard way Go pods authenticate to AWS services.
- **VPC CNI**: the networking plugin that assigns each pod a real VPC IP address (unlike overlay networks in some other k8s distros) — has practical implications for IP address exhaustion at scale.
- **AWS Load Balancer Controller**: watches Kubernetes `Ingress`/`Service` objects and provisions real ALBs/NLBs.
- **Cluster Autoscaler / Karpenter**: scale node capacity based on unschedulable pods; Karpenter (AWS's newer autoscaler) provisions right-sized nodes just-in-time rather than from fixed ASGs.

## Go Integration (AWS SDK for Go v2)

The Go application inside a pod is a normal containerized server; AWS access uses IRSA so the SDK picks up credentials automatically via the mounted service account token — **no code change needed**, the SDK's default credential chain handles it:

```go
package main

import (
	"context"
	"log"
	"net/http"

	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/s3"
)

func main() {
	cfg, err := config.LoadDefaultConfig(context.TODO()) // picks up IRSA creds automatically
	if err != nil {
		log.Fatal(err)
	}
	s3Client := s3.NewFromConfig(cfg)
	_ = s3Client

	http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) { w.WriteHeader(200) })
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

The matching Kubernetes ServiceAccount annotation that enables IRSA:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: go-api-sa
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/go-api-s3-access
```

Interacting with the EKS control plane itself from Go (rare in application code, more common in platform tooling) uses the `eks` SDK package to describe clusters, or `client-go` to interact with the Kubernetes API directly.

## Implementation Patterns

- **IRSA over node IAM roles**: always scope AWS permissions per-workload via IRSA rather than granting broad permissions to the node's instance role, which every pod on that node could otherwise access.
- **Fargate profiles for lightweight/no-ops workloads**: skip node management entirely for namespaces that don't need daemonsets or specialized node requirements.
- **GitOps deployment**: ArgoCD/Flux reconciling cluster state from a Git repo, giving audit history and drift detection for Go service manifests.
- **Horizontal Pod Autoscaler (HPA) + Karpenter**: HPA scales pod replica count on CPU/custom metrics; Karpenter reactively provisions right-sized nodes to fit newly unschedulable pods.

## Pros & Cons

**Pros**
- Full standard Kubernetes API — maximum ecosystem leverage (Helm, operators, service meshes, multi-cloud portability).
- Fine-grained scheduling control (affinity, taints/tolerations, resource quotas) beyond what ECS offers.
- IRSA gives clean, auditable per-workload AWS permissions.

**Cons**
- Significantly higher operational complexity than ECS — you (or a platform team) own upgrades, add-on management (CNI, CoreDNS, ALB controller versions), and debugging a much larger surface area.
- Control plane has an hourly cost regardless of workload size; overkill for a small number of simple services.
- Steeper learning curve for teams without existing Kubernetes expertise — YAML sprawl, CRDs, RBAC all add cognitive overhead versus ECS's simpler model.

## How It Wires With Other Services

```mermaid
flowchart LR
    ALBController[AWS Load Balancer Controller] --> ALB
    ALB --> Pod[Go Pod]
    Pod -- IRSA --> S3[(S3)]
    Pod -- IRSA --> DDB[(DynamoDB)]
    Karpenter --> EC2Nodes[EC2 worker nodes / Fargate]
    Pod --> CW[CloudWatch Container Insights]
    ECR[(ECR)] --> Pod
```

- The AWS Load Balancer Controller translates Kubernetes `Ingress`/`Service` (type LoadBalancer) objects into real ALB/NLB resources.
- Pods authenticate to AWS via IRSA rather than node-level roles.
- Node capacity is provisioned by Managed Node Groups, Fargate profiles, or Karpenter, all ultimately backed by EC2/Fargate.

## Interview Q&A

**Q: Why would a team choose EKS over ECS given EKS's added complexity?**
A: Multi-cloud/on-prem portability requirements, existing organizational Kubernetes investment/expertise, or a need for the deeper k8s ecosystem (custom operators, service meshes, advanced scheduling, GitOps tooling) that ECS doesn't provide. If the team is AWS-only and doesn't need that ecosystem depth, ECS is usually the lower-total-cost choice.

**Q: How do Go pods running in EKS securely access AWS services like S3 or DynamoDB?**
A: Via IRSA (IAM Roles for Service Accounts) — the pod's Kubernetes ServiceAccount is annotated with an IAM role ARN, EKS's OIDC provider issues a projected service account token, and the AWS SDK's default credential chain exchanges that token for temporary IAM credentials scoped to exactly that role. This avoids both static credentials and over-broad node-level IAM roles.

**Q: What's the practical difference between the Cluster Autoscaler and Karpenter?**
A: Cluster Autoscaler scales predefined Auto Scaling Groups up/down based on unschedulable pods, constrained to whatever instance types/sizes those ASGs were configured with. Karpenter directly provisions right-sized EC2 instances just-in-time based on the actual aggregate resource requirements of pending pods, without needing pre-defined ASGs per instance type — generally faster scaling and better bin-packing/cost efficiency.

**Q: What's a common pitfall when running many Go pods in EKS with the VPC CNI?**
A: IP address exhaustion — the VPC CNI assigns each pod a real VPC-routable IP from the subnet's available range, so dense clusters with many small pods can exhaust subnet IPs faster than expected. Mitigations include using larger CIDR ranges, IPv6, prefix delegation mode, or a secondary CIDR for pod IPs.

**Q: How would you debug a Go service in EKS that's crash-looping?**
A: `kubectl describe pod` for events (image pull errors, resource limit OOMKills, failed readiness/liveness probes), `kubectl logs --previous` for the crashed container's last output, check resource requests/limits against actual usage (Container Insights/Prometheus), and verify IRSA role/service account wiring if the crash is AWS-permission related.
