[← Main index](../README.md)

# Pattern: Saga / Orchestration with Step Functions

## The Pattern

Coordinating a distributed transaction across multiple microservices — where a traditional single-database ACID transaction isn't possible — using the saga pattern: a sequence of local transactions, each with a defined compensating action to undo it if a later step fails. Step Functions provides the orchestration layer (as opposed to the choreography approach in the [event-driven microservices pattern](02-event-driven-microservices.md)).

```mermaid
flowchart TD
    APIGW[API Gateway] --> StepFn[Step Functions State Machine]
    StepFn --> ReserveInv["Task: Reserve Inventory (Lambda)"]
    ReserveInv -- success --> ChargePay["Task: Charge Payment (Lambda)"]
    ChargePay -- success --> ShipOrder["Task: Ship Order (Lambda)"]
    ShipOrder -- success --> Confirm["Task: Send Confirmation (SNS)"]
    ChargePay -- failure --> CompReleaseInv["Compensate: Release Inventory (Lambda)"]
    ShipOrder -- failure --> CompRefund["Compensate: Refund Payment (Lambda)"]
    CompReleaseInv --> Failed[Fail State]
    CompRefund --> CompReleaseInv2["Compensate: Release Inventory"]
    CompReleaseInv2 --> Failed
```

## Why This Combination (Orchestration vs Choreography)

- **Orchestration (Step Functions)** centralizes the business process's sequencing and error-handling logic in one visible, auditable state machine — easier to reason about "what's the current state of this order" and easier to onboard new engineers to the overall flow.
- **Choreography (EventBridge/SNS, as in the [event-driven microservices pattern](02-event-driven-microservices.md))** keeps services more independent (no central coordinator to couple to) but makes the end-to-end business process harder to see in one place.
- **When to choose orchestration**: complex, business-critical processes with many steps, conditional branching, and compensation logic (order fulfillment, financial transactions, multi-step approval workflows) benefit from Step Functions' visual execution history and declarative retry/catch semantics — a principal-level judgment call, not a purely technical one.
- **Declarative Retry/Catch replaces custom error-handling code**: each Task state's retry policy (backoff, max attempts) and Catch clause (route to compensating state) are configuration, not code scattered across multiple Lambda functions.

## Workflow Walkthrough

1. An API request (or an EventBridge rule reacting to an upstream event) starts a Step Functions execution with the order details as input.
2. **Reserve Inventory** Task calls a Lambda that performs a local transaction against the Inventory service's own database; on success, the state machine proceeds.
3. **Charge Payment** Task calls a Lambda hitting a payment processor; if this fails (e.g. card declined), the Catch clause routes to **Release Inventory** (the compensating action for step 2), then to a Fail state — the order never partially completes.
4. If Charge Payment succeeds but a later step (**Ship Order**) fails, the compensation chain runs in reverse order: refund the payment, then release the inventory — each compensating action undoing its corresponding forward action.
5. On full success, a final Task publishes an SNS notification confirming the order — the entire multi-service transaction is now durably recorded as either fully completed or fully compensated, never left in an ambiguous partial state.

## Go Implementation Sketch (One Task's Lambda)

```go
package main

import (
	"context"
	"errors"
)

var ErrPaymentDeclined = errors.New("payment declined")

type ChargePaymentInput struct {
	OrderID string  `json:"orderId"`
	Total   float64 `json:"total"`
}

type ChargePaymentOutput struct {
	OrderID  string `json:"orderId"`
	Approved bool   `json:"approved"`
}

func handler(ctx context.Context, input ChargePaymentInput) (ChargePaymentOutput, error) {
	if err := chargeCard(ctx, input.OrderID, input.Total); err != nil {
		if errors.Is(err, ErrPaymentDeclined) {
			// A business decline is expected control flow, not an infrastructure
			// failure. Return structured data for a Choice state.
			return ChargePaymentOutput{OrderID: input.OrderID, Approved: false}, nil
		}
		return ChargePaymentOutput{}, err // technical failure: Retry/Catch handles it
	}
	return ChargePaymentOutput{OrderID: input.OrderID, Approved: true}, nil
}
```

The corresponding state machine separates business outcomes from technical failures. Do not assume `errors.New("PaymentDeclined")` automatically becomes a custom Step Functions error name:

```json
"ChargePayment": {
  "Type": "Task",
  "Resource": "arn:aws:lambda:us-east-1:123456789012:function:ChargePayment",
  "ResultPath": "$.payment",
  "Retry": [{
    "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
    "IntervalSeconds": 1,
    "MaxAttempts": 3,
    "BackoffRate": 2.0
  }],
  "Catch": [{ "ErrorEquals": ["States.TaskFailed"], "Next": "ReleaseInventory" }],
  "Next": "PaymentApproved?"
},
"PaymentApproved?": {
  "Type": "Choice",
  "Choices": [{
    "Variable": "$.payment.approved",
    "BooleanEquals": true,
    "Next": "ShipOrder"
  }],
  "Default": "ReleaseInventory"
}
```

## Trade-offs to Discuss in an Interview

- **Compensation isn't automatic rollback**: unlike a database transaction's `ROLLBACK`, compensating actions are business logic you must explicitly write and test (e.g. "refund payment" isn't the exact inverse of "charge payment" — it has its own edge cases, like partial refunds or already-shipped orders).
- **Idempotency at every step**: because Step Functions can retry a Task (per its Retry policy) or because an execution could theoretically be replayed, each Task's Lambda must be idempotent, exactly like SQS/SNS/Kinesis consumers elsewhere in this guide.
- **Vendor lock-in trade-off**: this pattern centralizes business process logic in AWS-specific state machine configuration — a valid trade-off for the operational/auditability benefits, but worth acknowledging explicitly if asked about portability.
- **Choreography's alternative cost**: the event-driven/choreographed alternative avoids this centralization but pushes the "what's the current state of this saga" question onto each service maintaining its own partial view — there's no free lunch, only a different place to put the complexity.

## Related Services

[Step Functions](../06-messaging-event-driven/05-step-functions.md) · [Lambda](../01-compute-serverless/02-lambda.md) · [SNS](../06-messaging-event-driven/02-sns.md) · [DynamoDB](../04-database/01-dynamodb.md) · [EventBridge](../06-messaging-event-driven/03-eventbridge.md)
