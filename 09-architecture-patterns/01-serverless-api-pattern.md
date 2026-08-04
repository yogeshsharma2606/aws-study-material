[← Main index](../README.md)

# Pattern: Serverless REST API

## The Pattern

The most common "serverless" architecture for a Go-based API: API Gateway as the front door, Lambda functions running Go handlers for business logic, DynamoDB as the data store, with SQS/SNS for async side effects.

```mermaid
flowchart TD
    Client --> R53[Route 53]
    R53 --> CF[CloudFront - optional]
    CF --> APIGW[API Gateway]
    APIGW -- JWT authorizer --> Cognito
    APIGW --> Lambda[Lambda - Go handler]
    Lambda --> DDB[(DynamoDB)]
    Lambda --> SQS[(SQS - async side effects)]
    SQS --> WorkerLambda[Lambda - async worker]
    Lambda --> CWLogs[CloudWatch Logs]
    Lambda -.traces.-> XRay
```

## Why This Combination

- **API Gateway + Lambda**: no servers to manage, scales automatically with traffic, pay-per-request pricing fits well with unpredictable/spiky API traffic.
- **DynamoDB, not RDS**: Lambda's massive, unpredictable concurrency would exhaust an RDS connection pool without RDS Proxy; DynamoDB's HTTP-based access model has no such connection ceiling, making it the natural pairing.
- **SQS for async work**: keep the synchronous request/response path fast by offloading anything that doesn't need to block the client's response (sending a confirmation email, updating a search index) to a queue processed by a separate Lambda.
- **Cognito + JWT authorizer**: centralizes authentication at the API Gateway layer so business logic Lambdas never re-implement token validation.

## Request Flow Walkthrough

1. Client resolves the API's custom domain via Route 53, optionally hitting CloudFront first for edge caching of cacheable endpoints.
2. API Gateway validates the request's JWT via a Cognito authorizer before invoking the handler — unauthenticated/invalid requests never reach Lambda, saving cost and reducing attack surface.
3. The Go Lambda handler executes business logic, reading/writing DynamoDB directly (no connection pool concerns).
4. For anything that doesn't need to complete before responding to the client, the handler publishes to SQS/SNS and returns immediately — the async worker Lambda picks up that message independently.
5. Logs go to CloudWatch; if X-Ray is enabled, the full request trace (API Gateway -> Lambda -> DynamoDB -> SQS) is visible as one connected trace.

## Go Implementation Sketch

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/aws/aws-lambda-go/events"
	"github.com/aws/aws-lambda-go/lambda"
	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/dynamodb"
	"github.com/aws/aws-sdk-go-v2/service/sqs"
)

var (
	ddbClient *dynamodb.Client
	sqsClient *sqs.Client
)

func init() {
	cfg, _ := config.LoadDefaultConfig(context.TODO())
	ddbClient = dynamodb.NewFromConfig(cfg)
	sqsClient = sqs.NewFromConfig(cfg)
}

func handler(ctx context.Context, req events.APIGatewayV2HTTPRequest) (events.APIGatewayV2HTTPResponse, error) {
	var order Order
	json.Unmarshal([]byte(req.Body), &order)

	if err := saveOrder(ctx, ddbClient, order); err != nil {
		return events.APIGatewayV2HTTPResponse{StatusCode: 500}, nil
	}

	// fire-and-forget the async side effect; don't block the response on it
	_, _ = sqsClient.SendMessage(ctx, &sqs.SendMessageInput{
		QueueUrl:    aws.String(orderPlacedQueueURL),
		MessageBody: aws.String(order.ID),
	})

	body, _ := json.Marshal(map[string]string{"status": "created", "orderId": order.ID})
	return events.APIGatewayV2HTTPResponse{StatusCode: 201, Body: string(body)}, nil
}

func main() { lambda.Start(handler) }
```

## Trade-offs to Discuss in an Interview

- **Cold starts**: Go mitigates most of this, but Provisioned Concurrency is still an option for latency-critical endpoints.
- **DynamoDB access-pattern rigidity**: this pattern works best when access patterns are known upfront; if the domain needs heavy ad hoc querying/reporting, pair with a Redshift/Athena export path rather than trying to force it through DynamoDB.
- **29-second API Gateway timeout**: long-running operations must be made async (return 202 + poll, or use Step Functions) rather than trying to do them synchronously in the Lambda handler.
- **Cost crossover point**: at very high, steady request volume, this pattern can become more expensive than a containerized (ECS/Fargate) alternative — the "spiky vs steady" traffic shape is the key factor in this decision.

## Related Services

[API Gateway](../05-networking-api/03-api-gateway.md) · [Lambda](../01-compute-serverless/02-lambda.md) · [DynamoDB](../04-database/01-dynamodb.md) · [SQS](../06-messaging-event-driven/01-sqs.md) · [Cognito](../07-security-identity/04-cognito.md) · [X-Ray](../08-observability-devops-iac/02-xray.md)
