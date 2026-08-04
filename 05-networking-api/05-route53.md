[← Back to Networking & API](README.md) | [Main index](../README.md)

# Route 53

## What & Why

Route 53 is AWS's DNS service (the name is a nod to port 53, DNS's standard port) — it resolves domain names to IP addresses/endpoints, but its more interesting interview-relevant features are health-check-driven failover and traffic routing policies that let DNS itself participate in availability and performance decisions, not just name resolution.

**Real-world usage:**
- Resolving a custom domain (`api.example.com`) to an ALB, CloudFront distribution, or API Gateway via an **alias record**.
- Multi-region active-active or active-passive architectures where Route 53 health checks detect a region failure and automatically stop routing traffic to it.
- Latency-based or geolocation-based routing to direct users to the nearest/most appropriate regional deployment.
- Domain registration and management (Route 53 is also a domain registrar, separate from its DNS-hosting function).

## Key Concepts

- **Hosted zone**: a container for DNS records for a domain (public hosted zones for internet-facing domains, private hosted zones scoped to specific VPCs for internal DNS).
- **Alias records**: Route 53-specific extension of DNS that lets you point a record (even the zone apex/root domain, which standard `CNAME` records can't do) directly at AWS resources (ALB, CloudFront, S3 website endpoint, API Gateway) with automatic updates if the target's IP changes, at no additional query cost.
- **Routing policies**: Simple (one record, no logic), Weighted (percentage-based traffic split, useful for canary/blue-green at the DNS level), Latency-based (route to the region with lowest latency for the requester), Failover (active-passive with health checks), Geolocation/Geoproximity (route based on user location), Multivalue Answer (return multiple healthy IPs for basic client-side load balancing/redundancy).
- **Health checks**: Route 53 can monitor an endpoint's health (HTTP/HTTPS/TCP, or a CloudWatch alarm) and automatically exclude unhealthy targets from DNS responses — the mechanism behind Failover and DNS-level multi-region resilience.
- **TTL (Time To Live)**: how long resolvers cache a DNS answer — lower TTL means faster failover/propagation of changes but more DNS query volume/cost; a classic trade-off to discuss when planning a failover strategy or a migration cutover.
- **Private hosted zones**: DNS resolution scoped to one or more VPCs, useful for internal service naming that shouldn't be publicly resolvable.

## Go Integration (AWS SDK for Go v2)

Application code rarely calls Route 53 directly at runtime — Go integration is almost always infrastructure automation (registering new service endpoints, automating failover, dynamic DNS updates):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/route53"
	"github.com/aws/aws-sdk-go-v2/service/route53/types"
)

func upsertAliasRecord(ctx context.Context, hostedZoneID, recordName, albDNSName, albHostedZoneID string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := route53.NewFromConfig(cfg)

	_, err = client.ChangeResourceRecordSets(ctx, &route53.ChangeResourceRecordSetsInput{
		HostedZoneId: aws.String(hostedZoneID),
		ChangeBatch: &types.ChangeBatch{
			Changes: []types.Change{{
				Action: types.ChangeActionUpsert,
				ResourceRecordSet: &types.ResourceRecordSet{
					Name: aws.String(recordName),
					Type: types.RRTypeA,
					AliasTarget: &types.AliasTarget{
						DNSName:              aws.String(albDNSName),
						HostedZoneId:         aws.String(albHostedZoneID),
						EvaluateTargetHealth: true,
					},
				},
			}},
		},
	})
	return err
}
```

A Go-based tool for automated failover testing (checking health check status before/after a simulated regional outage):

```go
out, err := client.GetHealthCheckStatus(ctx, &route53.GetHealthCheckStatusInput{
	HealthCheckId: aws.String(healthCheckID),
})
```

## Implementation Patterns

- **Active-passive multi-region failover**: primary region record with `EvaluateTargetHealth`/a Route 53 health check, secondary region record configured as the failover target — traffic automatically shifts to the secondary region if the primary's health check fails, without any application-level intervention.
- **Latency-based routing for global user bases**: multiple regional deployments, each with its own record; Route 53 answers based on measured latency between the user's resolver and each region, directing users to the fastest available region.
- **Weighted routing for gradual migration/canary at the infrastructure level**: split traffic by percentage between an old and new environment's endpoints during a large-scale migration, independent of any application-level canary logic.
- **Low TTL before planned cutovers**: temporarily lower a record's TTL well before a planned migration/cutover so that when the record is changed, clients pick up the new value quickly rather than being stuck on a stale cached answer for the old (longer) TTL duration.

## Pros & Cons

**Pros**
- Alias records provide zone-apex support and automatic target tracking at no extra query cost — a meaningful advantage over plain CNAME-based DNS providers.
- Health-check-driven failover/routing policies let you build real multi-region resilience without custom application logic.
- Deep integration with other AWS resources (ALB, CloudFront, S3, API Gateway) simplifies typical AWS-hosted architectures.

**Cons**
- DNS-based failover is inherently slower than a load balancer's health-check-driven target removal — bound by TTL and resolver caching behavior (some resolvers/clients ignore TTLs or cache longer than instructed), so it's not a substitute for in-region high availability, only a complement for cross-region scenarios.
- Routing policy complexity (weighted + latency + failover combinations) can become hard to reason about and debug — "why is this user hitting the wrong region" is a real class of production investigation.
- Not a substitute for application-level retry/circuit-breaking logic — DNS changes don't affect already-established connections or clients with cached resolutions.

## How It Wires With Other Services

```mermaid
flowchart LR
    Client --> R53[Route 53]
    R53 -- alias, healthy --> ALBRegion1[ALB - Region 1]
    R53 -.failover if unhealthy.-> ALBRegion2[ALB - Region 2]
    R53 --> CF[CloudFront]
    R53 --> APIGW[API Gateway custom domain]
    HealthCheck[Route 53 Health Check] -.monitors.-> ALBRegion1
    CloudWatchAlarm[CloudWatch Alarm] -.can drive.-> HealthCheck
```

- Sits at the very top of the request path — the first hop for any client resolving your domain, before CloudFront/ALB/API Gateway are even contacted.
- Health checks can be driven directly by endpoint probes or by a CloudWatch alarm, letting application-level metrics (e.g. elevated error rate) trigger DNS-level failover, not just infrastructure-level health.
- Alias records to CloudFront/ALB/API Gateway automatically track the target's underlying IP changes, which is necessary since those services' IPs aren't static.

## Interview Q&A

**Q: How would you design a multi-region active-passive failover using Route 53?**
A: Create a Route 53 health check monitoring the primary region's endpoint (e.g. an ALB or CloudFront distribution), and configure a Failover routing policy with a "primary" record (health-checked) and a "secondary" record pointing at the standby region. When the primary's health check fails, Route 53 automatically stops returning it in DNS responses and starts returning the secondary, shifting new connections to the standby region — existing connections aren't affected, only new DNS resolutions.

**Q: Why is DNS-based failover slower than load-balancer-based failover, and what does that mean for RTO (recovery time objective)?**
A: DNS answers are cached by resolvers and clients according to the record's TTL, so even after Route 53 stops returning the failed endpoint, clients holding a cached (now-stale) answer keep trying the dead endpoint until their local cache expires — meaning actual failover time is bounded by TTL plus resolver behavior (some resolvers over-cache), not just Route 53's own health check detection time. For a tight RTO, use a low TTL on records involved in failover, and complement DNS failover with in-region load balancer health checks for the fast, sub-second failover within a region.

**Q: What's an alias record, and why would you use one instead of a CNAME?**
A: An alias record is a Route 53-specific record type that can point at AWS resources (ALB, CloudFront, S3 website endpoints, other Route 53 records) and automatically resolves to the target's current IP address(es) without an extra DNS lookup — critically, it can be used at the zone apex/root domain (`example.com`), where the DNS standard prohibits `CNAME` records. It's also free of the additional query charge that resolving a `CNAME` would otherwise incur.

**Q: How would you route users to the AWS region with the lowest latency to them, without hardcoding region choice in the application?**
A: Use Route 53's latency-based routing policy — create a record for each regional endpoint, and Route 53 uses continuously measured latency data between AWS regions and the resolver's location to answer each query with the lowest-latency healthy region, transparently to both the client and the application.

**Q: A team lowers a record's TTL right before a big migration cutover, then changes the record — why do that instead of just changing it directly?**
A: DNS resolvers and clients cache answers for the duration of the current TTL; if the TTL was previously long (e.g. 24 hours) and you change the record's target, clients that already cached the old answer won't see the change until their cache naturally expires, potentially hours later. By lowering the TTL well in advance of the cutover (giving old cached entries time to expire under the old TTL), then making the actual record change, new lookups pick up the change quickly since the shorter TTL is now in effect everywhere.
