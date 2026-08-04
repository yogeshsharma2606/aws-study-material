[← Back to Security & Identity](README.md) | [Main index](../README.md)

# WAF (Web Application Firewall)

## What & Why

AWS WAF filters HTTP(S) requests at Layer 7 before they reach CloudFront, ALB, API Gateway, or AppSync — blocking common web exploits (SQL injection, XSS), enforcing rate limits, and applying custom rules based on request attributes (IP, headers, geography, request body) without any changes to your application code.

**Real-world usage:**
- Blocking common OWASP Top 10 attack patterns (SQL injection, XSS) at the edge, before they reach your Go application — a defense-in-depth layer even if your application code already validates/sanitizes input correctly.
- Rate-based rules to mitigate application-layer DDoS or credential-stuffing/brute-force login attempts, without building custom rate-limiting into every service.
- Geographic/IP-based blocking (e.g. blocking traffic from regions your business doesn't operate in, or allowlisting only known partner IP ranges for a B2B API).
- Bot control — distinguishing legitimate crawlers from scraping/credential-stuffing bots using AWS's managed bot control rule group.

## Key Concepts

- **Web ACL (Access Control List)**: the top-level resource associating a set of rules with one or more resources (CloudFront distribution, ALB, API Gateway, AppSync API, Cognito User Pool).
- **Rules and Rule Groups**: individual conditions (e.g. "block if body matches SQL injection pattern") grouped into reusable Rule Groups — AWS Managed Rule Groups (Core Rule Set, SQL injection, known bad inputs, bot control, account takeover prevention) provide pre-built protection maintained by AWS, versus custom rules you write for application-specific logic.
- **Rate-based rules**: automatically block/rate-limit an IP (or a custom aggregation key) that exceeds a request threshold within a rolling time window — the standard mechanism for basic DDoS/brute-force mitigation at the WAF layer.
- **Actions**: Allow, Block, Count (log/monitor without blocking — essential for safely testing a new rule before enforcing it), and CAPTCHA/Challenge (for bot mitigation without outright blocking).
- **Scope**: `CLOUDFRONT` (global, associated at the CloudFront layer) vs `REGIONAL` (ALB, API Gateway, AppSync, Cognito — must match the resource's region) — a WAF Web ACL's scope determines which resource types it can attach to.
- **Web ACL capacity units (WCUs)**: each rule consumes a capacity budget; complex custom rules (especially regex-heavy ones) consume more, and there's a per-Web-ACL WCU ceiling to be aware of when designing many custom rules.
- **Logging**: WAF can log every inspected request (matched or not) to S3/Kinesis Data Firehose/CloudWatch Logs for analysis and tuning false positive/negative rates.

## Go Integration (AWS SDK for Go v2)

WAF operates transparently in front of your Go application — no application code changes are needed for basic protection. Go integration is typically infrastructure automation (managing rules) or reading WAF-added request context:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/wafv2"
	"github.com/aws/aws-sdk-go-v2/service/wafv2/types"
)

func addIPBlockRule(ctx context.Context, webACLID, webACLName, ipSetARN string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := wafv2.NewFromConfig(cfg)

	// typically done via IaC (Terraform/CloudFormation); shown here for completeness
	_, err = client.UpdateWebACL(ctx, &wafv2.UpdateWebACLInput{
		Id:    aws.String(webACLID),
		Name:  aws.String(webACLName),
		Scope: types.ScopeRegional,
		// ... existing rules + new rule referencing the IP set
	})
	return err
}
```

A Go service can also programmatically manage IP sets — e.g. automatically blocking IPs identified as abusive by application-level anomaly detection:

```go
_, err = client.UpdateIPSet(ctx, &wafv2.UpdateIPSetInput{
	Id:    aws.String(ipSetID),
	Name:  aws.String("abusive-ips"),
	Scope: types.ScopeRegional,
	Addresses: append(existingAddresses, "203.0.113.42/32"),
	LockToken: aws.String(currentLockToken),
})
```

This pattern — application-level detection feeding back into WAF's IP set — is a common way to close the loop between "my Go service noticed abuse" and "block it at the edge before it even reaches the application again."

## Implementation Patterns

- **Count-then-Block rollout**: deploy new custom rules in `Count` mode first, analyze logs for false positives against real production traffic, then switch to `Block` mode — avoids accidentally blocking legitimate traffic with an under-tested rule.
- **Layered managed rule groups**: combine AWS Managed Rule Groups (Core Rule Set for baseline OWASP protection, SQL injection, known bad inputs) with custom rules specific to your application's known attack surface or business logic (e.g. blocking requests to admin paths from outside a corporate IP range).
- **Rate-based rules for login/auth endpoints**: apply a stricter rate-based rule scoped specifically to `/login` or `/api/auth/*` paths to mitigate credential stuffing, separate from a more generous general-traffic rate limit.
- **Feedback loop from application-level detection**: a Go service that detects abusive behavior (e.g. scraping patterns, repeated failed auth) can programmatically update a WAF IP set to block that IP at the edge going forward, closing the loop between application-level intelligence and edge-level enforcement.

## Pros & Cons

**Pros**
- Blocks common attack patterns before they consume any application/database resources, and before your Go code even runs — genuine defense-in-depth, not a replacement for secure coding practices but a strong complement.
- Managed rule groups (maintained by AWS/Marketplace vendors) provide continuously updated protection against known attack patterns without your team tracking every new CVE/exploit pattern.
- Fully managed, scales automatically, and integrates directly at the CloudFront/ALB/API Gateway layer with no application-side implementation.

**Cons**
- False positives from managed rule groups can block legitimate traffic if deployed directly to `Block` mode without a `Count`-mode testing/tuning phase — a real production risk if rushed.
- Not a substitute for secure application coding (input validation, parameterized queries) — it's a defense-in-depth layer, and treating it as the *only* line of defense against injection attacks is a common and risky misconception.
- Custom regex-heavy rules can be hard to get right and consume meaningful WCU budget; complex rule logic is harder to test/debug than equivalent application-level validation code.
- Adds a small amount of latency per request (generally negligible, but worth acknowledging it's not literally free).

## How It Wires With Other Services

```mermaid
flowchart LR
    Client --> WAF[AWS WAF]
    WAF --> CloudFront
    WAF --> ALB
    WAF --> APIGW[API Gateway]
    WAF -- logs --> Firehose[Kinesis Firehose] --> S3[(S3 - WAF logs)]
    WAF -.rate-based rule.-> CloudWatchMetrics[CloudWatch Metrics]
    App["Go App"] -.feedback loop.-> IPSet[WAF IP Set]
```

- Attaches directly to CloudFront (global scope), ALB/API Gateway/AppSync (regional scope) — the outermost defensive layer before requests reach any compute.
- WAF logs (matched/blocked requests) commonly stream to S3 via Kinesis Data Firehose for analysis, or directly to CloudWatch Logs for simpler setups.
- Can be driven by application-level signals: a Go service detecting abuse can update a WAF IP set programmatically, creating a feedback loop between application intelligence and edge enforcement.

## Interview Q&A

**Q: Is AWS WAF a replacement for secure coding practices like parameterized SQL queries and input validation?**
A: No — WAF is a defense-in-depth layer that blocks *known* attack patterns before they reach your application, but it can have false negatives (novel attack patterns it doesn't recognize) and isn't a substitute for the application itself being secure. The correct mental model is layered security: WAF reduces the volume/variety of malicious traffic that reaches your Go application, while the application still must use parameterized queries, proper input validation/sanitization, and secure authentication regardless of WAF's presence.

**Q: How would you safely roll out a new custom WAF rule without risking blocking legitimate production traffic?**
A: Deploy the rule in `Count` mode first (logs matches without blocking), monitor the logs/metrics over a representative period of real traffic to check for false positives against legitimate requests, refine the rule if needed, and only switch it to `Block` mode once confident it's not catching legitimate traffic — the same "shadow mode before enforcement" principle used for many other production safety-critical rollouts.

**Q: How would you mitigate a credential-stuffing attack against your login endpoint using WAF?**
A: Apply a rate-based rule scoped specifically to the login/auth path (e.g. `/api/auth/login`) that blocks or challenges (CAPTCHA) an IP exceeding a threshold of requests within a rolling time window — tighter than your general API rate limit, since legitimate users rarely need many rapid login attempts. Combine this with AWS Managed Rule Groups for account takeover prevention if available, and application-level measures like account lockout/backoff after repeated failures for defense in depth.

**Q: What's the difference between attaching a WAF Web ACL to CloudFront versus directly to an ALB or API Gateway?**
A: WAF Web ACLs have a scope — `CLOUDFRONT` scoped Web ACLs are global and only attach to CloudFront distributions, while `REGIONAL` scoped Web ACLs attach to resources in a specific region (ALB, API Gateway, AppSync, Cognito User Pools) and must be created in that same region. If your architecture has CloudFront in front of an ALB/API Gateway, you'd typically attach WAF at the CloudFront layer to filter traffic as early/globally as possible, though you could also (or instead) attach a regional Web ACL directly to the ALB/API Gateway if there's no CloudFront in the path, or for defense in depth at both layers.

**Q: A Go service detects a specific IP scraping your API aggressively — how could you use WAF to respond to this programmatically rather than manually updating a rule?**
A: Have the Go service call the WAF API (`UpdateIPSet`) to add the offending IP to a WAF-managed IP set already referenced by a Block rule in your Web ACL — this creates an automated feedback loop where application-level abuse detection directly and immediately updates edge-level enforcement, without waiting for a human to notice and manually update a rule, and without that traffic continuing to consume application/database resources while a manual fix is pending.
