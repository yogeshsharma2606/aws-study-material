[← Back to Networking & API](README.md) | [Main index](../README.md)

# CloudFront

## What & Why

CloudFront is AWS's global CDN: it caches content at edge locations physically close to users, terminates TLS at the edge, and can front S3 (static assets), an ALB/API Gateway (dynamic APIs), or any custom HTTP origin — reducing latency and offloading load from your origin infrastructure.

**Real-world usage:**
- Serving a static single-page app (React/Vue frontend) from S3, globally, with low latency and HTTPS.
- Caching API responses (or specific cacheable endpoints) in front of API Gateway/ALB to reduce origin load and improve global latency.
- Video/media streaming and large file distribution, taking advantage of edge caching and range-request support.
- DDoS mitigation and a first line of defense (paired with AWS Shield and WAF) before traffic reaches origin infrastructure.

## Key Concepts

- **Distribution**: the CloudFront configuration tying together one or more origins, cache behaviors, and a domain — the core resource you create.
- **Origin**: where CloudFront fetches content from when not cached — S3, ALB, API Gateway, or any custom HTTP(S) endpoint.
- **Cache behaviors**: path-pattern-based rules controlling caching policy (TTL, cache key components like query strings/headers/cookies) per route — e.g. cache `/static/*` aggressively, don't cache `/api/*` at all.
- **Origin Access Control (OAC)**: restricts an S3 origin so only CloudFront can read it, keeping the bucket itself private — the modern replacement for the older Origin Access Identity (OAI).
- **Cache invalidation**: explicitly purging cached objects (by path) when content changes before the TTL naturally expires — has a cost and isn't instantaneous globally, so versioned file names (cache-busting) are often preferred for static assets.
- **Signed URLs / signed cookies**: time-limited, cryptographically signed access to private content (e.g. paid video content), similar in spirit to S3 pre-signed URLs but for CloudFront-fronted content.
- **Lambda@Edge / CloudFront Functions**: run lightweight code at edge locations to modify requests/responses (e.g. URL rewrites, header manipulation, A/B testing) without a round trip to the origin — CloudFront Functions are cheaper/faster/simpler (JS only, sub-millisecond), Lambda@Edge is more powerful (full Lambda runtime including Go via custom runtimes, higher latency/cost) for heavier edge logic.

## Go Integration (AWS SDK for Go v2)

CloudFront mostly sits transparently in front of your Go backend (API Gateway/ALB) — no application code changes needed for basic caching. Common Go integration points are managing distributions/invalidations from tooling, and reading forwarded headers for origin-side logic:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/cloudfront"
	"github.com/aws/aws-sdk-go-v2/service/cloudfront/types"
)

func invalidateCache(ctx context.Context, distributionID string, paths []string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := cloudfront.NewFromConfig(cfg)

	_, err = client.CreateInvalidation(ctx, &cloudfront.CreateInvalidationInput{
		DistributionId: aws.String(distributionID),
		InvalidationBatch: &types.InvalidationBatch{
			CallerReference: aws.String("deploy-" + time.Now().Format(time.RFC3339)),
			Paths: &types.Paths{
				Items:    []string{"/index.html", "/static/app.js"},
				Quantity: aws.Int32(2),
			},
		},
	})
	return err
}
```

Generating a signed URL for private content (analogous to S3 pre-signed URLs but using CloudFront's key-pair-based signing):

```go
import "github.com/aws/aws-sdk-go-v2/service/cloudfront/sign"

func signedURL(rawURL string, privateKey *rsa.PrivateKey, keyID string) (string, error) {
	signer := sign.NewURLSigner(keyID, privateKey)
	return signer.Sign(rawURL, time.Now().Add(1*time.Hour))
}
```

## Implementation Patterns

- **Static site via S3 + CloudFront + OAC**: private S3 bucket, CloudFront distribution as the only public entry point, HTTPS-only viewer protocol policy — the standard modern static hosting pattern.
- **Cache-busting via versioned filenames**: build pipelines append content hashes to static asset filenames (`app.a1b2c3.js`) so new deployments are immediately served without needing cache invalidation, while `index.html` itself is set to no-cache/short-TTL to always fetch the latest reference to new asset hashes.
- **API acceleration with selective caching**: front API Gateway/ALB with CloudFront, but configure cache behaviors to bypass caching for mutating (`POST`/`PUT`/`DELETE`) or user-specific endpoints while caching genuinely cacheable `GET` responses (e.g. public catalog data) to reduce origin load.
- **Edge logic with CloudFront Functions/Lambda@Edge**: lightweight request/response manipulation (auth header injection, redirect logic, A/B test bucketing) at the edge instead of round-tripping to the origin for pure routing/header decisions.

## Pros & Cons

**Pros**
- Reduces latency globally by serving cached content from edge locations near users instead of a single-region origin.
- Offloads significant traffic/load from origin infrastructure (S3, ALB, API Gateway), often reducing origin costs too.
- Built-in DDoS protection (AWS Shield Standard included) and easy WAF integration at the edge, before traffic reaches your infrastructure.

**Cons**
- Cache invalidation isn't instantaneous and costs money past a free monthly allotment — over-reliance on invalidation instead of cache-busting naming can become an operational and cost burden.
- Debugging "why am I seeing stale content" issues requires understanding cache behaviors, TTLs, and cache key configuration — a real source of confusing production incidents if cache keys don't account for relevant request variations (e.g. forgetting to include a `Vary`-relevant header in the cache key).
- Adds a layer of indirection that can complicate request tracing/observability unless properly instrumented (CloudFront access logs, `X-Amz-Cf-Id` header correlation).

## How It Wires With Other Services

```mermaid
flowchart LR
    User[User] --> CF[CloudFront]
    Route53[Route 53] --> CF
    CF --> S3[Private S3 Bucket]
    CF --> ALB[Application Load Balancer]
    CF --> APIGW[API Gateway]
    WAF[AWS WAF] --> CF
    CF --> Edge[Lambda Edge]
```

- Sits at the very top of the request path, typically resolved to via a Route 53 alias record on a custom domain.
- Can front multiple origin types simultaneously in one distribution (e.g. `/api/*` -> API Gateway, everything else -> S3) using cache behaviors, unifying a frontend and backend under one domain.
- WAF attaches directly to a CloudFront distribution for L7 filtering (SQL injection, XSS, rate-based rules) before requests reach any origin.

## Interview Q&A

**Q: How do you serve a private S3-hosted static site through CloudFront without making the bucket public?**
A: Configure the S3 origin with Origin Access Control (OAC), and set a bucket policy that only allows the `s3:GetObject` action when the request comes from that specific CloudFront distribution (via a service principal condition). The bucket itself blocks all public access; CloudFront is the only entity permitted to read from it, and it serves the public HTTPS endpoint.

**Q: How would you deploy a new frontend build to a CloudFront-fronted S3 site without users seeing stale cached assets, and without doing an expensive full cache invalidation?**
A: Use content-hashed filenames for static assets (`app.<hash>.js`) so each build produces uniquely-named files that are inherently "new" to the cache (no invalidation needed, old cached versions simply become unreferenced), while setting `index.html` (which references the current asset hashes) to a short TTL or no-cache so clients always fetch the latest reference — this avoids relying on invalidation for routine deploys, reserving invalidation for genuine emergencies.

**Q: You put CloudFront in front of your API Gateway-backed API and started seeing users get each other's cached responses — what went wrong?**
A: The cache behavior's cache key configuration likely didn't include request components (headers like `Authorization`, cookies, or query strings) that make responses user-specific, so CloudFront treated different users' requests to the same path as cache-equivalent and served one user's cached response to another. Fix by configuring the cache policy to include the relevant differentiating headers/cookies in the cache key, or disabling caching entirely for user-specific/mutating endpoints.

**Q: When would you use Lambda@Edge instead of a CloudFront Function?**
A: CloudFront Functions are limited to lightweight JavaScript, sub-millisecond execution, and can only run at viewer request/response events — good for simple header manipulation, redirects, or URL rewrites. Lambda@Edge supports full Lambda runtimes (including compiled languages via custom runtimes), longer execution time, and can run at origin request/response events too — needed for heavier logic like calling another service, complex authentication/authorization, or larger response body manipulation at the edge.

**Q: What's the benefit of putting CloudFront in front of an API Gateway/ALB-backed API versus hitting it directly?**
A: Even without caching (for fully dynamic endpoints), CloudFront can improve latency by using AWS's optimized global network backbone and persistent connections to the origin (reducing TCP/TLS handshake overhead for geographically distant clients), provides an additional layer of DDoS protection (Shield Standard) and easy WAF attachment, and allows unifying static and dynamic content under a single custom domain/distribution.
