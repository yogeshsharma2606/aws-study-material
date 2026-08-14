[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# CloudFormation / CDK

## What & Why

CloudFormation is AWS's native infrastructure-as-code service: you declare desired-state infrastructure (in JSON/YAML templates), and CloudFormation figures out the create/update/delete operations needed to reach that state, tracking everything as a "stack" with rollback support on failure. The CDK (Cloud Development Kit) lets you define that same infrastructure using real programming languages (including Go) instead of static YAML, which then synthesizes down to CloudFormation templates under the hood.

**Real-world usage:**
- Defining an entire application's infrastructure (VPC, ECS cluster, RDS instance, IAM roles, S3 buckets) as versioned, code-reviewed, repeatable templates instead of manual console clicks.
- Standardizing infrastructure patterns across many teams/services via reusable CDK constructs (e.g. a shared "standard Go microservice" construct that provisions ECS service + ALB target group + CloudWatch alarms consistently).
- Safe, auditable infrastructure changes with automatic rollback if a stack update fails partway through.

## Key Concepts

- **Stack**: a collection of resources managed as a single unit — created, updated, or deleted together, with CloudFormation tracking dependencies between resources within it.
- **Template**: the declarative definition (YAML/JSON for raw CloudFormation) describing resources, parameters, outputs, and conditions.
- **Change sets**: a preview of exactly what CloudFormation will create/modify/delete before actually executing an update — critical for reviewing the blast radius of a change before applying it, especially for destructive changes.
- **Drift detection**: CloudFormation can detect when actual resource state has diverged from what the template declares (e.g. someone manually changed a security group rule in the console) — a key tool for catching and correcting configuration drift.
- **Nested stacks / cross-stack references**: breaking a large infrastructure definition into smaller, composable stacks that can reference each other's outputs (e.g. a "networking" stack's VPC ID consumed by an "application" stack).
- **CDK Constructs**: L1 (direct 1:1 CloudFormation resource mappings), L2 (higher-level, opinionated defaults and convenience methods, e.g. an S3 bucket construct with sensible security defaults), L3/Patterns (full architectural patterns, e.g. "load-balanced Fargate service," bundled as one construct) — understanding this layering is a common CDK-specific interview question.
- **CDK synthesis**: `cdk synth` converts your Go/TypeScript/Python CDK code into an actual CloudFormation template — CDK doesn't talk to AWS directly at deploy time in a fundamentally different way than CloudFormation; it's a code-generation layer on top of it.
- **CloudFormation vs Terraform**: CloudFormation is AWS-only, deeply integrated (drift detection, native rollback, StackSets for multi-account), state managed by AWS; Terraform is multi-cloud, has a larger community module ecosystem, and manages its own state file — a very common "which would you choose and why" interview question.

## Go Integration (AWS CDK for Go)

Defining infrastructure using the CDK's Go bindings (`github.com/aws/aws-cdk-go/awscdk/v2`):

```go
package main

import (
	"github.com/aws/aws-cdk-go/awscdk/v2"
	"github.com/aws/aws-cdk-go/awscdk/v2/awsecs"
	"github.com/aws/aws-cdk-go/awscdk/v2/awsecspatterns"
	"github.com/aws/constructs-go/constructs/v10"
	"github.com/aws/jsii-runtime-go"
)

func NewGoAPIStack(scope constructs.Construct, id string) awscdk.Stack {
	stack := awscdk.NewStack(scope, &id, nil)

	// L3 pattern construct: provisions ALB, ECS service, target group,
	// security groups, and CloudWatch alarms in one call
	awsecspatterns.NewApplicationLoadBalancedFargateService(stack, jsii.String("GoAPIService"), &awsecspatterns.ApplicationLoadBalancedFargateServiceProps{
		Cpu:            jsii.Number(512),
		MemoryLimitMiB: jsii.Number(1024),
		DesiredCount:   jsii.Number(2),
		TaskImageOptions: &awsecspatterns.ApplicationLoadBalancedTaskImageOptions{
			Image: awsecs.ContainerImage_FromRegistry(jsii.String("123456789012.dkr.ecr.us-east-1.amazonaws.com/go-api:latest"), nil),
		},
	})

	return stack
}

func main() {
	app := awscdk.NewApp(nil)
	NewGoAPIStack(app, "GoAPIStack")
	app.Synth(nil)
}
```

Using the AWS SDK for Go to interact with deployed CloudFormation stacks programmatically (e.g. a custom deployment tool checking stack status):

```go
cfnClient := cloudformation.NewFromConfig(cfg)
out, err := cfnClient.DescribeStacks(ctx, &cloudformation.DescribeStacksInput{
	StackName: aws.String("GoAPIStack"),
})
```

## Implementation Patterns

- **L3 pattern constructs for consistency**: use higher-level CDK patterns (`ApplicationLoadBalancedFargateService`, etc.) to get a consistent, secure-by-default architecture across many services rather than each team hand-assembling L1 resources with subtly different (and possibly insecure) configurations.
- **Change sets before every production apply**: review a change set's plan (what will be created/modified/deleted) before executing, especially for stateful resources (databases) where an unexpected replacement could mean data loss.
- **Stack decomposition by lifecycle/ownership**: separate stacks for long-lived shared infrastructure (VPC, shared RDS) versus per-service application stacks that deploy more frequently, avoiding a single monolithic stack where every deploy risks touching unrelated resources.
- **Custom reusable constructs for organizational standards**: platform teams build custom L2/L3 constructs encoding company-specific security/tagging/naming conventions, so individual teams get compliant infrastructure by default without needing deep AWS expertise.

## Pros & Cons

**Pros**
- Native AWS integration: automatic rollback on failed updates, built-in drift detection, deep support for AWS-specific features (StackSets for multi-account/region deployment) without third-party tooling.
- CDK lets infrastructure be written, tested, and reviewed using real programming language constructs (loops, conditionals, functions, even unit tests) instead of static YAML templating hacks.
- No separate state file to manage/secure (unlike Terraform) — CloudFormation tracks stack state internally within AWS.

**Cons**
- AWS-only — no multi-cloud story, a real consideration for organizations with multi-cloud strategies (where Terraform's provider ecosystem is often preferred).
- CloudFormation YAML/JSON templates alone (without CDK) can become verbose and hard to maintain for complex infrastructure — a common reason teams adopt CDK instead of raw CloudFormation.
- CDK's abstraction layers (L1/L2/L3) can obscure exactly what's being provisioned underneath, which occasionally makes debugging a synthesized template's actual behavior harder than reading a more explicit raw template.
- Large stacks can be slow to update (CloudFormation processes changes somewhat serially with dependency resolution) compared to some other tools' parallelism, and stuck/failed stack states occasionally require manual intervention to resolve.

## How It Wires With Other Services

```mermaid
flowchart LR
    CDKCode["Go CDK code"] -- cdk synth --> Template[CloudFormation Template]
    Template -->|"cdk deploy / cfn deploy"| Stack[CloudFormation Stack]
    Stack --> ECS[ECS Service]
    Stack --> RDS[(RDS)]
    Stack --> IAMRoles[IAM Roles]
    CICD[CI/CD Pipeline] --> CDKCode
    Stack -.drift detection.-> ActualState[Actual AWS resource state]
```

- CDK code is typically checked into the same (or a closely related) repository as the application and deployed via a CI/CD pipeline alongside application code changes.
- CloudFormation stacks are the actual mechanism provisioning every other service discussed in this guide when using infrastructure-as-code rather than manual console configuration.
- Drift detection compares the stack's declared template against actual live resource state, surfacing manual/out-of-band changes that could cause the next deployment to behave unexpectedly.

## Interview Q&A

**Q: Why would a team choose CDK over writing raw CloudFormation YAML directly?**
A: CDK lets you use a real programming language (loops, conditionals, functions, reusable classes/constructs, and even unit tests for infrastructure code) instead of static templating workarounds in YAML, which becomes especially valuable for complex or repetitive infrastructure patterns across many services. CDK still synthesizes to standard CloudFormation underneath, so you keep CloudFormation's native rollback/drift-detection/StackSets capabilities — CDK is a better authoring experience for CloudFormation, not a replacement for it.

**Q: What's a change set, and why should you always review one before applying an update to a production stack?**
A: A change set is a preview showing exactly what CloudFormation will create, modify, or delete (and critically, whether a modification requires *replacing* a resource, which for something stateful like an RDS instance can mean data loss) before you actually execute the update. Reviewing it before applying, especially in production, catches unintended consequences of a template change (e.g. an innocuous-looking parameter change that actually forces a database replacement) before they happen rather than after.

**Q: CloudFormation vs Terraform — how would you frame this trade-off in an interview?**
A: CloudFormation is AWS-native with tighter integration (built-in rollback, drift detection, StackSets for multi-account/region), no separate state file to manage/secure, and (via CDK) can be written in real programming languages. Terraform is cloud-agnostic (relevant for multi-cloud or hybrid-cloud organizations), has a larger and more mature open-source module ecosystem, and its declarative HCL is often considered more readable for infrastructure specifically (versus CDK's "it's just code" flexibility which can be a double-edged sword). The right choice usually comes down to whether the organization is AWS-exclusive (favors CloudFormation/CDK) or multi-cloud/vendor-neutral (favors Terraform), plus existing team expertise.

**Q: How would you detect and handle configuration drift — someone manually changing a security group rule in the console that's also managed by CloudFormation?**
A: Run (or schedule) CloudFormation's drift detection against the stack, which compares the actual live resource configuration against what the template declares and reports any divergence. Once drift is detected, you either update the template to intentionally codify the manual change (if it was a legitimate, desired change) or revert it by re-applying the stack (which will reset the resource back to the template's declared state) — the key practice is not letting manual console changes to CloudFormation-managed resources go unnoticed, since the next legitimate template update could behave unexpectedly against undocumented drifted state.

**Q: How would you structure CloudFormation/CDK stacks for an organization with many independently-deployed microservices sharing some common infrastructure (VPC, shared RDS)?**
A: Separate stacks by lifecycle and ownership — a shared "foundation" stack (VPC, shared RDS, shared security groups) that changes rarely and is owned by a platform team, exporting its key resource identifiers (VPC ID, subnet IDs) as cross-stack outputs; and per-service application stacks (owned by each service team, deployed frequently via their own CI/CD pipeline) that import those shared values rather than redefining the networking layer themselves. This avoids a single monolithic stack where a routine service deploy risks touching unrelated shared infrastructure, and lets teams deploy independently at their own cadence.
