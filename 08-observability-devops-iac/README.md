[← Back to main index](../README.md)

# Category 08: Observability & DevOps/IaC

This category tests operational maturity — can you tell what's actually happening in production, prove compliance/audit requirements, and ship changes safely and repeatably. For a principal engineer, this is often weighted as heavily as the "does it work" question, because "can you tell when it stops working, and can you deploy the fix safely" is the real job.

## Why This Matters for a Principal/Senior Golang Role

Go's structured logging, context propagation, and pprof-based profiling integrate directly with CloudWatch/X-Ray. You should be able to describe a full observability stack for a Go service (logs, metrics, traces) and a full deployment pipeline (build, test, deploy, rollback) using these services, and articulate why infrastructure-as-code matters at the "more than one engineer touches this" scale.

## The Observability & DevOps Stack

```mermaid
flowchart TD
    CloudWatch["CloudWatch - logs, metrics, alarms, dashboards"]
    XRay["X-Ray - distributed tracing"]
    CloudTrail["CloudTrail - API audit log"]
    CFN["CloudFormation/CDK - infrastructure as code"]
    CICD["CodePipeline/CodeBuild/CodeDeploy - CI/CD"]
    CFN --> CICD
    CICD --> CloudWatch
```

- **CloudWatch**: the default destination for logs/metrics from every AWS service and your own application; alarms drive automated reactions (scaling, notifications).
- **X-Ray**: distributed tracing across service boundaries — essential once you have more than one hop (API Gateway -> Lambda -> DynamoDB) and need to see where time is actually spent.
- **CloudTrail**: records every API call made in your account — the audit log for "who did what," distinct from CloudWatch's "what is my application doing" focus.
- **CloudFormation/CDK**: declarative infrastructure-as-code — CDK lets you define infrastructure in Go/TypeScript/Python, synthesizing to CloudFormation underneath.
- **CI/CD (CodePipeline/CodeBuild/CodeDeploy)**: AWS-native build/test/deploy automation, often used alongside or instead of GitHub Actions/GitLab CI.

## Services in This Category

| Service | One-line role |
|---|---|
| [CloudWatch](01-cloudwatch.md) | Logs, metrics, alarms, and dashboards |
| [X-Ray](02-xray.md) | Distributed tracing across service boundaries |
| [CloudTrail](03-cloudtrail.md) | Audit log of every API call in your account |
| [CloudFormation / CDK](04-cloudformation-cdk.md) | Infrastructure as code |
| [CI/CD](05-cicd-codepipeline.md) | Automated build, test, and deployment pipelines |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    App["Go App"] --> CWLogs[CloudWatch Logs]
    App --> OTelSDK[OpenTelemetry SDK] --> Collector[ADOT / OTel Collector]
    Collector --> XRay
    App -.every AWS API call.-> CloudTrail
    CWAlarm[CloudWatch Alarm] --> SNS
    CICD[CI/CD Pipeline] --> CFN[CloudFormation stack] --> App
    CICD --> ECR[(ECR)]
```

Observability and deployment tooling wrap around every other category in this guide — every service you've studied so far either emits telemetry to CloudWatch/CloudTrail or is provisioned via CloudFormation/CDK and deployed via a CI/CD pipeline.

Continue to: [CloudWatch →](01-cloudwatch.md)
