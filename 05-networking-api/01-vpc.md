[← Back to Networking & API](README.md) | [Main index](../README.md)

# VPC (Virtual Private Cloud)

## What & Why

A VPC is your own logically isolated network within AWS — you define the IP address range, subnets, routing, and security boundaries everything else (EC2, RDS, ECS, Lambda-in-VPC) operates within. Nearly every other service in this study guide either lives inside a VPC or needs to be explicitly connected to/from one, which makes VPC fundamentals a prerequisite for reasoning about almost any AWS architecture question.

**Real-world usage:**
- Isolating production workloads from the public internet by placing databases/internal services in private subnets with no direct inbound route.
- Multi-tier architectures: public subnets for load balancers, private subnets for application servers, isolated/private subnets for databases.
- Connecting on-prem data centers to AWS (VPN/Direct Connect) or peering multiple VPCs/accounts together for shared services.

## Key Concepts

- **CIDR block**: the IP address range for the VPC (e.g. `10.0.0.0/16`); subnets carve out smaller ranges from it (e.g. `10.0.1.0/24`).
- **Public vs private subnet**: a subnet is "public" only because its route table sends `0.0.0.0/0` traffic to an **Internet Gateway (IGW)** — it's a routing property, not an inherent subnet attribute, a very common interview clarification point.
- **NAT Gateway**: lives in a public subnet, lets resources in a private subnet initiate outbound internet connections (e.g. pulling a package, calling an external API) without being directly reachable from the internet inbound.
- **Security Groups vs Network ACLs (NACLs)**: Security Groups are stateful (return traffic automatically allowed) and attached to resources (ENIs); NACLs are stateless (must explicitly allow both directions) and attached to subnets — a classic "what's the difference" interview question.
- **Route tables**: control where traffic from a subnet is directed (to an IGW, NAT Gateway, VPC peering connection, Transit Gateway, VPN, etc.).
- **VPC Endpoints (Gateway and Interface)**: private connectivity to AWS services (S3, DynamoDB via Gateway endpoints; most other services via Interface/PrivateLink endpoints) without traffic leaving the AWS network or needing a NAT Gateway/IGW — reduces cost and improves security posture.
- **VPC Peering / Transit Gateway**: peering connects two VPCs directly (non-transitive); Transit Gateway acts as a central hub connecting many VPCs/VPNs (transitive, scales better for complex multi-VPC topologies).
- **Lambda in a VPC**: Lambda functions needing to reach VPC-only resources (RDS, ElastiCache) must be attached to the VPC via an ENI, which historically added cold-start latency (Hyperplane ENIs have largely mitigated this).

## Go Integration (AWS SDK for Go v2)

VPC is infrastructure your application runs *within*, not something application code calls directly — but Go tooling frequently manages VPC resources (automation, custom provisioning, network audits):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/ec2"
)

func createPrivateSubnet(ctx context.Context, vpcID, az, cidr string) (*ec2.CreateSubnetOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := ec2.NewFromConfig(cfg)

	return client.CreateSubnet(ctx, &ec2.CreateSubnetInput{
		VpcId:            aws.String(vpcID),
		CidrBlock:        aws.String(cidr),
		AvailabilityZone: aws.String(az),
	})
}
```

A more common real-world Go+VPC integration is a Go application reaching S3 through a Gateway VPC Endpoint. Application code is unchanged; the subnet route table sends traffic for the AWS-managed S3 prefix list to the endpoint. This is different from an Interface Endpoint, which places ENIs in subnets and commonly uses Private DNS:

```go
// No code change needed. The SDK uses the standard regional S3 endpoint;
// the route table's S3 prefix-list route sends matching traffic through
// the Gateway VPC Endpoint instead of the NAT Gateway/IGW.
s3Client := s3.NewFromConfig(cfg)
```

## Implementation Patterns

- **Three-tier subnet layout**: public subnets (ALB/NAT Gateway only), private application subnets (ECS/EC2/Lambda), isolated data subnets (RDS/ElastiCache with no route to the internet at all) — defense in depth via network segmentation.
- **VPC Endpoints for cost and security**: use Gateway endpoints for S3/DynamoDB (free) and Interface endpoints for other services accessed frequently from private subnets, avoiding NAT Gateway data processing charges and keeping traffic off the public internet entirely.
- **Multi-AZ subnet redundancy**: always create matching public/private subnets in at least 2 (ideally 3) AZs so load balancers and ASGs can spread across AZs for availability.
- **Transit Gateway for multi-VPC/multi-account topologies**: centralizes routing for organizations with many VPCs (per-team, per-environment) needing to communicate, avoiding the N² complexity of full-mesh VPC peering.

## Pros & Cons

**Pros**
- Fine-grained control over network topology and security boundaries — foundational for defense-in-depth architecture.
- VPC Endpoints eliminate a whole class of "does this need to traverse the public internet" security/cost questions.
- Multi-AZ subnet design directly enables the high-availability patterns every other service in this guide depends on.

**Cons**
- Real complexity and a real source of outages/misconfigurations (wrong route table, missing NAT Gateway, overly restrictive security group) — a huge fraction of "why can't my service reach X" production incidents trace back to VPC/networking misconfiguration.
- NAT Gateway has both an hourly cost and a per-GB data processing cost that can become significant for high-throughput private-subnet-to-internet traffic — a common surprise line item on AWS bills.
- IP address exhaustion is a real constraint at scale (especially with EKS's VPC CNI assigning real IPs per pod) — CIDR planning matters far more than it seems at first.

## How It Wires With Other Services

```mermaid
flowchart TD
    IGW[Internet Gateway] --> PublicSubnet[Public Subnet - ALB/NAT Gateway]
    PublicSubnet --> PrivateSubnet[Private Subnet - ECS/EC2/Lambda]
    PrivateSubnet -- via NAT Gateway --> Internet[Public internet]
    PrivateSubnet -- via VPC Endpoint --> S3[(S3)]
    PrivateSubnet --> DataSubnet[Isolated Data Subnet - RDS/ElastiCache]
    SecurityGroup[Security Groups] -.attached to ENIs.-> PrivateSubnet
```

- Every compute service in this guide (EC2, ECS, EKS, Lambda-in-VPC, RDS) is placed into specific subnets and governed by security groups — VPC design decisions directly constrain what every other service can reach and how.
- VPC Endpoints let private-subnet resources reach AWS services (S3, DynamoDB, Secrets Manager, etc.) without a NAT Gateway or public route, which is both cheaper and more secure.

## Interview Q&A

**Q: What makes a subnet "public" vs "private" in AWS?**
A: It's purely a routing property — a subnet is "public" only because its route table has a route sending `0.0.0.0/0` traffic to an Internet Gateway. A "private" subnet's route table has no such route (or routes internet-bound traffic to a NAT Gateway instead), so resources in it aren't directly reachable from, or able to directly reach, the public internet without going through something else.

**Q: What's the difference between a Security Group and a Network ACL, and when would you use both?**
A: Security Groups are stateful and attached at the resource (ENI) level — if you allow inbound traffic, the response is automatically allowed out, and you can only specify "allow" rules. NACLs are stateless and attached at the subnet level — you must explicitly allow both inbound and outbound traffic, and you can specify explicit "deny" rules. In practice, Security Groups handle most day-to-day access control (least-privilege between specific resources); NACLs are typically used as a coarser subnet-wide safety net (e.g. explicitly blocking a known-bad IP range) since misconfiguring stateless rules is easy and their statelessness makes them harder to reason about for typical bidirectional application traffic.

**Q: Why would you use a VPC Endpoint instead of routing S3 traffic through a NAT Gateway?**
A: A Gateway VPC Endpoint for S3 routes traffic to S3 privately over AWS's internal network, entirely avoiding the NAT Gateway (removing its per-GB data processing cost, which can be significant at scale) and never traversing the public internet at all (a real security/compliance benefit) — with no application code changes needed, since it works via route table entries and DNS resolution.

**Q: A Lambda function needs to connect to an RDS instance in a private subnet, but a Lambda function without VPC configuration can already call other AWS APIs — why does it need VPC configuration at all for RDS specifically?**
A: Lambda functions without explicit VPC configuration run in an AWS-managed network with direct internet/AWS-API access but no route into your VPC's private subnets — RDS instances (unless made publicly accessible, which is not recommended for production) only have private IPs inside your VPC. Attaching the Lambda function to your VPC (specific subnets/security groups) gives it an ENI with a route to reach the RDS instance's private IP, at the cost of losing default internet access unless a NAT Gateway is also configured for those subnets.

**Q: How would you design a multi-account AWS setup where a shared services VPC needs to be reachable from a dozen other application VPCs?**
A: Use a Transit Gateway as a central routing hub rather than full-mesh VPC peering — Transit Gateway scales to many attached VPCs with centralized route table management, whereas peering connections are non-transitive and require a separate connection (and route table entry) between every pair of VPCs that need to communicate, which becomes unmanageable (N² connections) as the number of VPCs grows.
