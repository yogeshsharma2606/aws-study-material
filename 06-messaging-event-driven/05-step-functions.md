[← Back to Messaging & Event-Driven](README.md) | [Main index](../README.md)

# Step Functions

## What & Why

Step Functions is a serverless workflow orchestrator — you define a state machine (as JSON/YAML, or via a builder) describing steps, branching, parallelism, retries, and error handling across multiple services (Lambda, ECS, Batch, SNS, SQS, DynamoDB, and more), and AWS executes and tracks the entire workflow's state durably. It's the answer to "how do I coordinate a multi-step business process reliably without hand-rolling orchestration logic in application code."

**Real-world usage:**
- Order fulfillment workflows: reserve inventory -> charge payment -> ship order -> send confirmation, with compensating actions if any step fails (the classic saga pattern).
- ETL/data processing pipelines: fan out to process many files in parallel (Map state), then aggregate results.
- Long-running human-in-the-loop approval workflows (e.g. "wait for manager approval" via a callback token, potentially for days) that wouldn't fit within Lambda's 15-minute execution limit.
- Coordinating a sequence of Batch/ECS jobs with dependencies more expressively than Batch's own basic job-dependency model.

## Key Concepts

- **State machine**: the workflow definition — a sequence/graph of states (Task, Choice, Parallel, Map, Wait, Pass, Succeed, Fail) connected by transitions.
- **Standard vs Express workflows**: Standard is for long-running (up to 1 year), exactly-once, fully auditable (every state transition visible in the console/history) workflows, billed per state transition. Express is for high-volume, short-duration (up to 5 minutes), at-least-once workflows, billed per invocation/duration — a very common interview distinction ("which would you use for a high-throughput event-processing pipeline vs a business-critical order process").
- **Task state**: invokes a service integration (Lambda, ECS RunTask, SNS Publish, DynamoDB PutItem, and 200+ other direct AWS SDK integrations without needing a Lambda wrapper).
- **Choice state**: branches the workflow based on conditions evaluated against the current state's data — the mechanism for conditional logic without writing an orchestrating Lambda.
- **Parallel and Map states**: Parallel runs a fixed set of different branches concurrently; Map runs the same set of steps over each item in a dynamic collection (e.g. process every file in a batch) — Map has a "distributed" mode for very large-scale parallel processing (up to 10,000 concurrent executions).
- **Error handling — Retry and Catch**: declarative per-state retry policies (backoff, max attempts, specific error types) and Catch clauses to route to a compensating/cleanup state on failure, without custom retry loop code in every Lambda.
- **Callback pattern (`.waitForTaskToken`)**: a state can pause indefinitely, waiting for an external system (e.g. a human approval UI, or a long-running job outside Step Functions' direct control) to call back with a task token — enables human-in-the-loop and long-running external process integration.
- **Execution history & visual workflow**: every execution's state transitions are recorded and visualized, giving strong auditability/debuggability compared to logic scattered across chained Lambda invocations.

## Go Integration (AWS SDK for Go v2)

Starting a workflow execution from a Go service (e.g. an API handler kicking off order fulfillment):

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/sfn"
)

type OrderInput struct {
	OrderID string  `json:"orderId"`
	Total   float64 `json:"total"`
}

func startOrderWorkflow(ctx context.Context, stateMachineARN string, input OrderInput) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := sfn.NewFromConfig(cfg)

	inputJSON, _ := json.Marshal(input)
	_, err = client.StartExecution(ctx, &sfn.StartExecutionInput{
		StateMachineArn: aws.String(stateMachineARN),
		Input:           aws.String(string(inputJSON)),
		Name:            aws.String("order-" + input.OrderID), // idempotent execution naming
	})
	return err
}
```

A Lambda function acting as one Task state in the workflow (business logic per step, orchestration lives in the state machine definition, not in Go code):

```go
func chargePaymentHandler(ctx context.Context, input OrderInput) (map[string]interface{}, error) {
	if err := chargeCard(ctx, input.OrderID, input.Total); err != nil {
		return nil, err // Step Functions' Retry/Catch config on this Task state handles the failure
	}
	return map[string]interface{}{"orderId": input.OrderID, "status": "charged"}, nil
}
```

Reporting back via the callback pattern for a human-approval step:

```go
_, err = client.SendTaskSuccess(ctx, &sfn.SendTaskSuccessInput{
	TaskToken: aws.String(taskToken), // received from the workflow's Wait-for-callback state
	Output:    aws.String(`{"approved": true}`),
})
```

## Implementation Patterns

- **Saga orchestration for distributed transactions**: coordinate a multi-step business process across services, with Catch clauses triggering compensating actions (refund payment, release inventory) if a later step fails — see [saga/orchestration pattern](../09-architecture-patterns/05-saga-orchestration.md) for a full walkthrough.
- **Map state for parallel batch processing**: process thousands of items (files, records) concurrently with per-item error isolation (one item's failure doesn't necessarily fail the whole Map, depending on configured tolerance), often replacing a hand-rolled fan-out/fan-in Lambda pattern.
- **Human-in-the-loop approval via callback token**: pause a workflow for an arbitrary duration awaiting external input (a manager clicking "approve" in a UI that calls `SendTaskSuccess`), impossible to model cleanly with a chain of Lambda invocations alone.
- **Express workflows for high-volume event processing**: when a workflow needs to run millions of times per day for short-duration tasks (e.g. per-event enrichment/validation triggered from EventBridge), Express workflows' at-least-once, lower-overhead billing model fits better than Standard's per-transition cost and exactly-once overhead.

## Pros & Cons

**Pros**
- Declarative retry/error-handling/branching removes a large class of custom orchestration code and its associated bugs from application logic.
- Built-in execution history/visualization gives strong auditability for business-critical workflows (a real advantage for financial/compliance use cases).
- Direct service integrations (200+) mean many steps don't need a Lambda wrapper at all, reducing cost and latency for simple service calls.

**Cons**
- State machine definitions (Amazon States Language JSON) have a real learning curve and can become unwieldy for very complex workflows — testing/debugging a large state machine is harder than testing well-structured Go code.
- Standard workflow per-state-transition pricing can add up for very high-volume, many-step workflows (mitigated by Express workflows, which trade this for at-least-once semantics).
- Introduces a genuine architectural dependency — business logic sequencing lives in AWS-specific JSON configuration rather than portable application code, a vendor lock-in consideration worth acknowledging in a principal-level discussion.
- Not a message broker/event bus — it's an orchestrator; comparing it directly to SQS/SNS/EventBridge is a category error, though it's frequently used alongside them (triggered by EventBridge, calling out to SQS/SNS as part of its steps).

## How It Wires With Other Services

```mermaid
flowchart LR
    EventBridge --> StepFunctions[Step Functions State Machine]
    APIGW[API Gateway] --> StepFunctions
    StepFunctions --> Lambda1["Lambda: Reserve Inventory"]
    StepFunctions --> Lambda2["Lambda: Charge Payment"]
    StepFunctions -->|"Catch: compensate"| Lambda3["Lambda: Refund / Release"]
    StepFunctions --> SNS["SNS: Order Confirmed"]
    StepFunctions --> Batch[AWS Batch job]
    StepFunctions --> DDB[(DynamoDB - direct integration)]
```

- Commonly triggered by EventBridge rules or directly from an API Gateway-backed Lambda kicking off a workflow.
- Orchestrates calls to Lambda, ECS/Batch tasks, and can write directly to DynamoDB or publish to SNS/SQS via native service integrations without a Lambda wrapper for simple operations.
- The central orchestration layer in the [saga pattern](../09-architecture-patterns/05-saga-orchestration.md), coordinating compensating actions across services when a step fails.

## Interview Q&A

**Q: When would you use Step Functions instead of chaining Lambda functions directly (one Lambda invoking the next)?**
A: When the workflow has real branching logic, needs per-step retry/backoff policies, needs to run longer than a single Lambda's 15-minute limit (Step Functions Standard workflows run up to a year), needs parallel fan-out/fan-in (Map/Parallel states), or needs auditability (visual execution history) for a business-critical process. Chaining Lambdas directly works for very simple, linear, short flows, but scatters orchestration logic and error handling across multiple functions' code instead of centralizing it declaratively — harder to reason about and debug as complexity grows.

**Q: What's the difference between Standard and Express Step Functions workflows, and how do you decide?**
A: Standard workflows guarantee exactly-once execution, can run up to a year, and provide full execution history for auditing — billed per state transition, appropriate for business-critical, longer-running, lower-volume processes (order fulfillment, approval workflows). Express workflows are optimized for high-volume, short-duration (up to 5 minutes) processing with at-least-once semantics and different (often cheaper at high volume) pricing based on invocation count/duration rather than state transitions — appropriate for high-throughput event processing pipelines where occasional duplicate execution is acceptable (idempotent steps) and full execution history isn't required.

**Q: How would you implement a distributed transaction (saga) across microservices using Step Functions?**
A: Model each step (reserve inventory, charge payment, ship order) as a Task state, and configure a Catch clause on each state that routes to a corresponding compensating action (release inventory, refund payment) if a later step in the sequence fails — Step Functions' declarative error handling naturally maps to the saga pattern's "each forward action has a compensating action" structure, without custom compensation-tracking logic scattered across services.

**Q: How does Step Functions support a workflow that needs to pause for hours or days waiting on a human approval, when Lambda has a 15-minute execution limit?**
A: Use the callback pattern (`.waitForTaskToken`) — the state machine invokes a Task (e.g. a Lambda that sends a notification to a manager with an approval link) and then pauses indefinitely, holding a task token, without consuming any Lambda execution time while waiting. When the external system (a UI, another Lambda triggered by the manager's click) calls `SendTaskSuccess`/`SendTaskFailure` with that token, the workflow resumes exactly where it left off.

**Q: What's a valid criticism of using Step Functions heavily in a service's architecture?**
A: It introduces meaningful AWS-specific vendor lock-in — business process orchestration logic lives in Amazon States Language JSON rather than portable, testable application code, making it harder to unit test the orchestration logic itself (though individual Task Lambdas remain testable) and harder to migrate away from AWS if that's ever a consideration. It can also become expensive and hard to maintain if state machines grow very large/complex rather than being decomposed into smaller, composable state machines.
