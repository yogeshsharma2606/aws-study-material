[← Back to main index](../README.md)

# Category 02: Containers

Containers sit between "raw EC2" and "fully serverless" — you get portability and consistent runtime environments (build once, run anywhere) plus AWS-managed orchestration for scheduling, scaling, and networking. This is the dominant deployment model for Go microservices at mid-to-large companies.

## Why This Matters for a Principal/Senior Golang Role

Go's static binaries and small footprint make it an ideal container citizen (tiny images, fast startup — great for `FROM scratch`/distroless builds). Interviewers expect you to know the ECS-vs-EKS decision cold, understand Fargate's trade-offs vs EC2-backed clusters, and be able to describe how service discovery, load balancing, and CI/CD wire together for a containerized Go fleet.

## The Landscape

```mermaid
flowchart TD
    ECR["ECR - image registry"] --> ECS["ECS - AWS-native orchestrator"]
    ECR --> EKS["EKS - managed Kubernetes"]
    ECS --> Launch1{"Launch type"}
    EKS --> Launch2{"Launch type"}
    Launch1 --> EC2LT["EC2-backed"]
    Launch1 --> FargateECS["Fargate"]
    Launch2 --> EC2LT2["EC2-backed node groups"]
    Launch2 --> FargateEKS["Fargate"]
    ECS --> AppMesh["App Mesh - service mesh"]
    EKS --> AppMesh
```

- **ECS**: AWS-proprietary orchestrator, simpler mental model, tightly integrated with IAM/ALB/CloudWatch out of the box.
- **EKS**: managed control plane for standard Kubernetes — you get the full k8s ecosystem (Helm, operators, CRDs) at the cost of more complexity.
- **Fargate**: the serverless *launch type* available to both ECS and EKS — no EC2 instances to manage, you just specify vCPU/memory per task/pod.
- **ECR**: private Docker registry, the source of truth for images both ECS and EKS pull from.
- **App Mesh**: service mesh for service-to-service traffic management (retries, circuit breaking, mTLS) across ECS/EKS/EC2.

## Services in This Category

| Service | One-line role |
|---|---|
| [ECS](01-ecs.md) | AWS-native container orchestrator |
| [EKS](02-eks.md) | Managed Kubernetes control plane |
| [Fargate](03-fargate.md) | Serverless compute layer for ECS/EKS tasks and pods |
| [ECR](04-ecr.md) | Private container image registry |
| [App Mesh](05-app-mesh.md) | Service mesh for traffic control and observability |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    CodePipeline --> ECR
    ECR --> ECSService["ECS/EKS Service"]
    R53["Route 53"] --> ALB
    ALB --> ECSService
    ECSService --> RDS[(RDS)]
    ECSService --> ElastiCache[(ElastiCache)]
    ECSService --> SecretsManager
    ECSService --> CW["CloudWatch / X-Ray"]
```

The container platform is almost always the "compute" layer in a larger [containerized web app pattern](../09-architecture-patterns/03-containerized-web-app.md) — CI builds and pushes to ECR, the orchestrator pulls and runs it behind an ALB, and the service talks to RDS/ElastiCache using credentials from Secrets Manager and an IAM task role.

Continue to: [ECS →](01-ecs.md)
