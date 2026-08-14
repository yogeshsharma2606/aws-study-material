[← Back to Networking & API](README.md) | [Main index](../README.md)

# API Gateway

## What & Why

API Gateway is a fully managed API front door: it handles TLS termination, request/response transformation, authentication/authorization, throttling, and request validation before traffic ever reaches your Lambda function (or HTTP/VPC-linked backend) — offloading a huge amount of cross-cutting API plumbing that you'd otherwise write into every Go service by hand.

**Real-world usage:**
- Public REST/HTTP APIs backed by Lambda in a serverless architecture — the default "front door" for [serverless REST API patterns](../09-architecture-patterns/01-serverless-api-pattern.md).
- WebSocket APIs for real-time bidirectional communication (chat, live notifications) backed by Lambda.
- API facades in front of internal services (via VPC Link to a private ALB/NLB) so internal microservices gain the same throttling/auth/observability without each one implementing it.

## Key Concepts

- **REST API vs HTTP API**: HTTP API is the newer, simpler, cheaper (up to ~70% lower cost), lower-latency option covering most common use cases; REST API has a larger feature set (request/response transformation via VTL mapping templates, API keys/usage plans, private APIs via VPC endpoints, WAF integration) needed for more complex enterprise use cases. A common interview question is knowing this trade-off exists.
- **WebSocket API**: a separate API type for persistent bidirectional connections, routing messages to different Lambda integrations based on a route key extracted from the message body.
- **Authorizers**: Lambda authorizers (custom auth logic, e.g. validating a JWT and returning an IAM policy) or built-in JWT/Cognito authorizers for HTTP APIs — centralizes auth logic rather than re-implementing it in every backend Lambda/service.
- **Throttling & usage plans**: per-client rate limiting (requests/sec, burst) and API keys for partner/tiered API access control.
- **Stages & deployments**: separate environments (`dev`, `staging`, `prod`) with independent configuration/throttling, each with a distinct invoke URL (or mapped to a custom domain).
- **Request validation & mapping templates**: reject malformed requests before invoking the backend (REST API's JSON schema validation), or transform request/response shapes without backend code changes.
- **VPC Link**: lets API Gateway route to private resources (an internal ALB/NLB) inside a VPC, so you can expose an internally-hosted Go service through the same managed API front door as your Lambda-backed endpoints.

## Go Integration (AWS SDK for Go v2 + aws-lambda-go)

The Go side is the Lambda handler receiving the API Gateway proxy integration event:

```go
package main

import (
	"context"
	"encoding/json"
	"net/http"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
)

type OrderRequest struct {
	CustomerID string  `json:"customerId"`
	Total      float64 `json:"total"`
}

func handler(ctx context.Context, req events.APIGatewayV2HTTPRequest) (events.APIGatewayV2HTTPResponse, error) {
	var order OrderRequest
	if err := json.Unmarshal([]byte(req.Body), &order); err != nil {
		return events.APIGatewayV2HTTPResponse{
			StatusCode: http.StatusBadRequest,
			Body:       `{"error":"invalid request body"}`,
		}, nil
	}

	// business logic, e.g. write to DynamoDB

	body, _ := json.Marshal(map[string]string{"status": "created"})
	return events.APIGatewayV2HTTPResponse{
		StatusCode: http.StatusCreated,
		Headers:    map[string]string{"Content-Type": "application/json"},
		Body:       string(body),
	}, nil
}

func main() {
	lambda.Start(handler)
}
```

A custom Lambda authorizer validating a JWT and returning an IAM policy (for REST APIs) or a simple allow/deny (for HTTP APIs):

```go
func authorizerHandler(ctx context.Context, event events.APIGatewayV2CustomAuthorizerV2Request) (events.APIGatewayV2CustomAuthorizerSimpleResponse, error) {
	token := event.Headers["authorization"]
	claims, err := validateJWT(token)
	if err != nil {
		return events.APIGatewayV2CustomAuthorizerSimpleResponse{IsAuthorized: false}, nil
	}
	return events.APIGatewayV2CustomAuthorizerSimpleResponse{
		IsAuthorized: true,
		Context:      map[string]interface{}{"userId": claims.UserID},
	}, nil
}
```

## Implementation Patterns

- **Lambda proxy integration**: pass the full request through to Lambda and let application code handle routing/parsing (common with Go frameworks like `chi`/`gorilla/mux` adapted via `aws-lambda-go-api-proxy`) — simpler mental model than mapping templates, at the cost of doing more in application code.
- **Centralized JWT/Cognito authorizer**: validate tokens once at the API Gateway layer, passing verified claims (user ID, roles) to backend Lambdas via the request context, so backend code never re-implements auth logic.
- **VPC Link fronting an internal ALB**: expose a containerized Go service through API Gateway's managed throttling/auth/custom-domain features without moving the service to Lambda.
- **Usage plans + API keys for partner APIs**: issue distinct API keys per external partner, each bound to a usage plan with its own rate limits, without building custom rate-limiting logic into the Go backend.

## Pros & Cons

**Pros**
- Removes a large amount of cross-cutting API concerns (TLS, auth, throttling, request validation, CORS) from application code.
- Scales automatically with the traffic pattern, pay-per-request pricing fits well with Lambda's serverless model.
- HTTP API's lower cost/latency makes "API Gateway + Lambda" a very cost-effective default for small-to-medium APIs.

**Cons**
- Adds a network hop and its own latency (typically single-digit to low double-digit ms) compared to a client hitting an ALB/service directly.
- REST API's mapping template (VTL) system has a real learning curve and is often considered painful to debug compared to plain application code.
- Cost can exceed a simple ALB-fronted container/EC2 fleet at very high, sustained request volumes — needs the same "spiky vs steady traffic" cost analysis as Lambda itself.
- Default timeout (29 seconds) and payload size limits (10MB) constrain what kinds of backend operations can be exposed synchronously through it.

## How It Wires With Other Services

```mermaid
flowchart LR
    Client --> APIGW[API Gateway]
    APIGW -- Lambda proxy integration --> Lambda
    APIGW -->|"Cognito / JWT authorizer"| Cognito[Cognito User Pool]
    APIGW -- VPC Link --> ALB[Internal ALB] --> ECS[ECS Service]
    Lambda --> DDB[(DynamoDB)]
    CF[CloudFront] --> APIGW
    WAF -.attached to.-> APIGW
```

- Almost always the front door in [serverless architectures](../09-architecture-patterns/01-serverless-api-pattern.md), invoking Lambda via proxy integration.
- Cognito or a custom Lambda authorizer handles authentication centrally, before requests reach backend logic.
- CloudFront can front API Gateway for additional edge caching (for cacheable GET endpoints) and to combine API and static asset delivery under one custom domain.
- WAF can be attached directly to REST APIs (and via CloudFront for HTTP APIs) for L7 threat protection (SQL injection, rate-based rules) before requests reach Lambda.

## Interview Q&A

**Q: HTTP API vs REST API — how do you decide which to use for a new Go/Lambda service?**
A: Default to HTTP API for new projects — it's cheaper (up to ~70% lower cost), lower latency, and covers JWT/Cognito authorizers, CORS, and Lambda proxy integration, which is what most services need. Choose REST API when you specifically need features it doesn't have: request/response transformation via VTL mapping templates, API keys and usage plans for partner rate limiting, resource policies for private APIs via VPC endpoints, or direct AWS WAF integration without CloudFront in front.

**Q: How would you centralize authentication for a set of Lambda-backed APIs instead of re-implementing JWT validation in every function?**
A: Attach a JWT authorizer (built-in for Cognito-issued tokens) or a custom Lambda authorizer to the API Gateway route(s). API Gateway validates the token before invoking the backend Lambda and passes verified claims through the request context/authorizer context, so backend functions trust the context data rather than re-validating tokens themselves.

**Q: A synchronous Lambda-backed API endpoint occasionally needs more than 29 seconds to complete — how do you handle this given API Gateway's timeout limit?**
A: Redesign to an asynchronous pattern: the API Gateway endpoint kicks off the long-running work (e.g. starts a Step Functions execution or publishes to SQS/SNS) and immediately returns a 202 Accepted with a job ID, while the client polls a separate status endpoint (or receives a webhook/WebSocket notification) for completion — synchronous request/response isn't the right shape for work that can exceed API Gateway's hard timeout ceiling.

**Q: What's the benefit of using API Gateway with a VPC Link in front of an internal ALB, instead of just exposing the ALB directly to the internet?**
A: API Gateway adds a consistent, managed layer of throttling, authentication/authorization, request validation, custom domain management, and (for REST APIs) WAF integration in front of the internal service — giving containerized/EC2-backed services the same API-management capabilities as Lambda-backed ones, and letting you present a unified API surface (custom domain, consistent auth) across both Lambda and container-backed backends.

**Q: How do you prevent a single client from overwhelming your API with excessive requests?**
A: Configure throttling at the API Gateway stage or route level (steady-state rate and burst limits), and for partner/external API consumers, issue API keys bound to usage plans with per-key rate limits and quotas — this happens before the request ever reaches your Lambda/backend, protecting downstream resources without custom rate-limiting code in every service.
