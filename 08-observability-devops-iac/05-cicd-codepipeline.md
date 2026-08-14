[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# CI/CD: CodePipeline, CodeBuild, CodeDeploy

## What & Why

AWS's native CI/CD stack: **CodePipeline** orchestrates a multi-stage release process (source -> build -> test -> deploy), **CodeBuild** runs build/test commands in a managed, ephemeral container environment, and **CodeDeploy** automates the actual deployment (including blue/green and canary strategies) to EC2, ECS, or Lambda — a fully AWS-native alternative to GitHub Actions/GitLab CI/Jenkins.

**Real-world usage:**
- Building and testing a Go service on every commit (CodeBuild running `go test`, `go vet`, `golangci-lint`), then pushing a container image to ECR.
- Automated blue/green deployment to ECS with CodeDeploy, shifting traffic gradually and automatically rolling back if CloudWatch alarms fire during the rollout.
- Multi-account/multi-region deployment pipelines (build once in a build account, deploy the same artifact to staging then production accounts) with manual approval gates between stages.
- Lambda canary/linear deployments via CodeDeploy, shifting a percentage of traffic to a new function version gradually with automatic rollback on error rate increase.

## Key Concepts

- **CodePipeline stages and actions**: a pipeline is a sequence of stages (Source, Build, Test, Deploy), each containing one or more actions; stages run sequentially, actions within a stage can run in parallel.
- **CodeBuild buildspec.yml**: defines the build environment's phases (`install`, `pre_build`, `build`, `post_build`) and commands — for a Go project, typically `go build`, `go test ./...`, `docker build`, `docker push`.
- **CodeDeploy deployment strategies**: 
  - **In-place** (EC2): update instances directly, one at a time or in batches.
  - **Blue/Green** (EC2, ECS): stand up entirely new infrastructure with the new version, shift traffic (all-at-once or gradually), keep old infrastructure available for fast rollback.
  - **Canary/Linear** (Lambda, ECS): shift a small percentage of traffic first (canary) or in linear increments over time, monitoring CloudWatch alarms at each step and automatically rolling back if they breach.
- **Manual approval actions**: a pipeline stage that pauses for explicit human approval (e.g. before deploying to production) — combines automation with deliberate human gates where needed.
- **Cross-account pipeline actions**: CodePipeline can deploy into a different AWS account than where the pipeline itself runs, a common pattern for build-once-deploy-to-multiple-accounts setups.
- **AppSpec file (CodeDeploy)**: defines the deployment's lifecycle hooks (e.g. `BeforeInstall`, `AfterInstall`, `ApplicationStart`, `ValidateService` for EC2/on-prem; task definition and traffic-shifting config for ECS/Lambda).
- **Automatic rollback on alarm**: CodeDeploy can be configured to automatically roll back a deployment if a specified CloudWatch alarm enters an ALARM state during or shortly after the traffic shift — critical for safe automated canary/blue-green releases.

## Go Integration (AWS SDK for Go v2 + buildspec)

A `buildspec.yml` for a Go service (CodeBuild configuration, not Go code itself, but the standard shape of a Go CI pipeline):

```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      golang: 1.23
  pre_build:
    commands:
      - go vet ./...
      - go test ./... -race -coverprofile=coverage.out
  build:
    commands:
      - CGO_ENABLED=0 go build -o app .
      - docker build -t $ECR_REPO_URI:$CODEBUILD_RESOLVED_SOURCE_VERSION .
  post_build:
    commands:
      - aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REPO_URI
      - docker push $ECR_REPO_URI:$CODEBUILD_RESOLVED_SOURCE_VERSION
artifacts:
  files:
    - imagedefinitions.json
```

Programmatically triggering/monitoring a pipeline execution from a Go tool (e.g. a custom release automation script, or a ChatOps Slack-bot-triggered deploy):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/codepipeline"
)

func triggerDeploy(ctx context.Context, pipelineName string) (*codepipeline.StartPipelineExecutionOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := codepipeline.NewFromConfig(cfg)

	return client.StartPipelineExecution(ctx, &codepipeline.StartPipelineExecutionInput{
		Name: aws.String(pipelineName),
	})
}
```

Approving a manual approval gate programmatically (e.g. from a ChatOps integration after a Slack thumbs-up):

```go
client.PutApprovalResult(ctx, &codepipeline.PutApprovalResultInput{
	PipelineName: aws.String(pipelineName),
	StageName:    aws.String("ProdApproval"),
	ActionName:   aws.String("ManualApproval"),
	Result: &types.ApprovalResult{
		Status:  types.ApprovalStatusApproved,
		Summary: aws.String("Approved via Slack by on-call"),
	},
	Token: aws.String(approvalToken),
})
```

## Implementation Patterns

- **Build once, deploy to multiple environments**: build/test/containerize once in an early pipeline stage, then promote the *exact same* artifact (image digest) through staging -> production, rather than rebuilding per environment — guarantees what's tested is exactly what's deployed.
- **Canary deployment with automatic rollback**: use CodeDeploy's canary/linear traffic shifting for ECS/Lambda, tied to a CloudWatch alarm on error rate/latency, so a bad deploy automatically reverts without human intervention within minutes of being detected.
- **Manual approval gate before production**: insert a manual approval action between staging and production deploy stages for changes that warrant human sign-off, while keeping earlier stages (build, test, staging deploy) fully automated.
- **Cross-account deployment pipeline**: a central "tooling" account runs the pipeline and pushes the built artifact to a shared ECR, then CodeDeploy/CodePipeline actions assume cross-account roles to deploy into separate staging/production AWS accounts, maintaining account-level isolation between environments.

## Pros & Cons

**Pros**
- Deep native integration with ECS/Lambda/EC2 deployment strategies (blue/green, canary) and automatic CloudWatch-alarm-driven rollback without third-party tooling.
- No separate CI/CD platform to operate/secure — stays within the AWS IAM/VPC security boundary, useful for organizations with strict data residency/security requirements around build environments.
- CodeBuild's ephemeral, per-build containers avoid "works on my CI runner" configuration drift issues that can accumulate on long-lived self-hosted runners.

**Cons**
- Less mature ecosystem/UX than GitHub Actions/GitLab CI/CircleCI — smaller community, fewer pre-built actions/integrations, generally considered less pleasant to author pipelines in (JSON/YAML pipeline definitions, less mature local testing story).
- AWS-only, so it doesn't fit well for organizations needing to build/deploy to multiple clouds from one consistent pipeline system.
- CodeBuild's pricing (per build-minute) and cold-start-per-build overhead can be less cost-effective than well-utilized self-hosted or third-party CI runners at very high build volume/frequency.
- Debugging pipeline failures (especially cross-account/cross-service ones) can involve navigating multiple services' consoles/logs rather than one unified CI UI.

## How It Wires With Other Services

```mermaid
flowchart LR
    GitRepo[Source Repo] --> CodePipeline
    CodePipeline --> CodeBuild["CodeBuild: test + build image"]
    CodeBuild --> ECR[(ECR)]
    CodePipeline --> ManualApproval[Manual Approval Gate]
    CodePipeline --> CodeDeploy
    CodeDeploy -->|"blue / green"| ECS[ECS Service]
    CodeDeploy -.rollback on.-> CWAlarm[CloudWatch Alarm]
    CodePipeline --> CFN[CloudFormation - infra changes]
```

- The full pipeline typically spans source control, CodeBuild (test/build/containerize), ECR (image storage), and CodeDeploy (the actual traffic-shifting deployment), tying together nearly every other category in this guide into one automated release process.
- CodeDeploy's automatic rollback is directly driven by CloudWatch alarms, closing the loop between observability and safe deployment automation.
- CloudFormation/CDK stack updates are often themselves a pipeline stage, so infrastructure changes go through the same review/test/approval process as application code changes.

## Interview Q&A

**Q: How would you implement a safe, automated canary deployment for a Go service running on ECS, such that a bad deploy automatically rolls back?**
A: Use CodeDeploy's blue/green deployment type for ECS with a canary or linear traffic-shifting configuration (e.g. shift 10% of traffic, wait 5 minutes, then proceed or continue shifting), and attach a CloudWatch alarm (on error rate or latency for the new task set) to the deployment configuration. If the alarm enters ALARM state during the bake time, CodeDeploy automatically stops shifting traffic and rolls back to the original task set — fully automated, without requiring a human to notice the failure and manually intervene.

**Q: What does "build once, deploy many times" mean, and why is it a best practice for CI/CD pipelines?**
A: It means building, testing, and packaging your application artifact (e.g. a container image) exactly once early in the pipeline, then promoting that *identical* artifact (referenced by its immutable image digest, not rebuilt) through each subsequent environment (staging, production) rather than re-running the build step per environment. This guarantees what was tested in staging is bit-for-bit identical to what's deployed to production, eliminating an entire class of "it worked in staging but broke in prod because the build picked up a different dependency version" issues.

**Q: How would you set up a pipeline that builds in one AWS account but deploys to separate staging and production accounts?**
A: The pipeline (running in a central "tooling" or "CI/CD" account) builds and pushes the artifact to a shared ECR repository, then uses cross-account IAM roles (the deploy action in CodePipeline/CodeDeploy assumes a role in the target account, granted via that account's trust policy) to perform the actual deployment into staging and production accounts — maintaining strong account-level isolation (separate blast radius, separate IAM boundaries) between environments while still having one centralized, auditable pipeline definition.

**Q: What's the trade-off of using AWS-native CI/CD (CodePipeline/CodeBuild/CodeDeploy) versus GitHub Actions or GitLab CI for a Go project already hosted on GitHub/GitLab?**
A: AWS-native CI/CD gives tighter integration with AWS-specific deployment strategies (CodeDeploy's blue/green/canary with CloudWatch-alarm-driven auto-rollback) and keeps build/deploy execution within your AWS account's IAM/VPC boundary, which can matter for strict security/compliance requirements. GitHub Actions/GitLab CI generally have a more mature developer experience, larger marketplace of pre-built actions, and are naturally colocated with the source repository (less cross-service setup for simple pipelines) — many teams use GitHub Actions/GitLab CI for build/test and still use CodeDeploy specifically for its AWS-native deployment strategies, combining both rather than treating it as strictly either/or.

**Q: A CodeDeploy blue/green ECS deployment rolled back automatically mid-rollout — how would you investigate what happened?**
A: Check the CloudWatch alarm that triggered the rollback (CodeDeploy's deployment details show which alarm fired) and its underlying metric data around the rollout window to see what specifically degraded (error rate, latency, a custom health metric). Cross-reference with the new task set's CloudWatch Logs for application-level errors during that window, and check X-Ray traces if available to see whether the issue was in the new code itself or an environmental/dependency issue (e.g. a downstream service not yet ready, a missing environment variable/secret in the new task definition revision).
