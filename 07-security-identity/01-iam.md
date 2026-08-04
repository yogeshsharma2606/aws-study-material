[← Back to Security & Identity](README.md) | [Main index](../README.md)

# IAM (Identity and Access Management)

## What & Why

IAM is the foundation of every access-control decision in AWS: it defines *who* (users, roles, federated identities) can do *what* (actions) on *which* resources, under *what conditions*. Every other service's security model — S3 bucket policies, KMS key policies, VPC security groups' underlying management API — ultimately traces back to an IAM permission check.

**Real-world usage:**
- Granting a Go application running on ECS/Lambda/EC2 exactly the AWS API permissions it needs (and nothing more) via an IAM role, never static credentials.
- Cross-account access — a role in Account A that Account B's services can assume, for centralized tooling or multi-account architectures.
- Federated human access (via SSO/Identity Center) so engineers don't have long-lived IAM users with static access keys.
- Fine-grained resource-level permissions (e.g. "this role can only read from this specific S3 prefix, not the whole bucket").

## Key Concepts

- **Principal**: the "who" — an IAM user, role, or a federated/assumed identity making a request.
- **IAM Role vs IAM User**: roles are assumed temporarily (via STS, yielding short-lived credentials) and are the recommended way for both AWS services (EC2 instance profiles, ECS task roles, Lambda execution roles) and humans (via SSO) to get access — IAM users with long-lived access keys are increasingly discouraged/legacy.
- **Policy types**: identity-based policies (attached to a user/role/group), resource-based policies (attached to a resource, e.g. an S3 bucket policy or KMS key policy — these can grant cross-account access directly), permissions boundaries (a ceiling limiting what an identity-based policy can grant, used to constrain what a delegated administrator can create), and Service Control Policies (SCPs, at the AWS Organizations level, an org-wide ceiling).
- **Policy evaluation logic**: an explicit `Deny` anywhere always wins; without an explicit `Deny`, an action is allowed only if *some* applicable policy has an explicit `Allow` — the default is deny-by-default, and understanding how identity-based, resource-based, and boundary/SCP policies combine (all must permit) is a classic interview deep-dive.
- **Least privilege**: granting only the specific actions/resources/conditions actually needed, rather than broad wildcard permissions (`s3:*` on `*`) — the core principle interviewers probe for.
- **STS (Security Token Service)**: issues temporary credentials when a role is assumed (`AssumeRole`), the mechanism underlying instance profiles, task roles, IRSA (EKS), and cross-account access.
- **Trust policy**: a special resource-based policy on a *role* itself, defining who/what is allowed to assume it (e.g. "the ECS service can assume this role," or "Account B can assume this role").
- **Condition keys**: fine-grained policy conditions (e.g. `aws:SourceIp`, `aws:MultiFactorAuthPresent`, `s3:prefix`) that scope when a policy statement applies.

## Go Integration (AWS SDK for Go v2)

Application code rarely calls IAM directly for permission checks — the SDK's default credential chain automatically picks up whatever role the compute environment is running as (EC2 instance profile, ECS task role, Lambda execution role, EKS IRSA). Go code *does* commonly use STS to assume a different role explicitly, e.g. for cross-account access:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/credentials/stscreds"
	"github.com/aws/aws-sdk-go-v2/service/s3"
	"github.com/aws/aws-sdk-go-v2/service/sts"
)

func s3ClientForOtherAccount(ctx context.Context, roleArn string) (*s3.Client, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}

	stsClient := sts.NewFromConfig(cfg)
	creds := stscreds.NewAssumeRoleProvider(stsClient, roleArn)
	cfg.Credentials = aws.NewCredentialsCache(creds)

	return s3.NewFromConfig(cfg), nil
}
```

Managing IAM resources programmatically (infrastructure tooling, not typical application runtime code):

```go
iamClient := iam.NewFromConfig(cfg)
_, err := iamClient.PutRolePolicy(ctx, &iam.PutRolePolicyInput{
	RoleName:       aws.String("go-api-task-role"),
	PolicyName:     aws.String("s3-read-only-specific-prefix"),
	PolicyDocument: aws.String(policyJSON), // scoped to a specific bucket/prefix, not "s3:*" on "*"
})
```

## Implementation Patterns

- **One IAM role per service/workload, scoped tightly**: each ECS task/Lambda function gets its own role with only the permissions that specific workload needs — avoids the anti-pattern of one broad shared role used by many services.
- **Cross-account role assumption for centralized tooling**: a security/platform team's Lambda assumes a read-only auditing role in every member account, rather than each account needing to push data to a central account.
- **Permissions boundaries for delegated administration**: let a team create their own IAM roles for their services, but cap what those roles can ever be granted via a permissions boundary, preventing privilege escalation.
- **Condition-scoped policies**: e.g. requiring `aws:MultiFactorAuthPresent` for sensitive destructive actions, or `aws:SourceVpce` to restrict access to only requests coming through a specific VPC endpoint.

## Pros & Cons

**Pros**
- Extremely fine-grained, auditable (via CloudTrail) access control across every AWS service from one unified model.
- Temporary credentials (roles + STS) eliminate the operational/security burden of rotating long-lived static keys.
- Policy composition (identity + resource + boundary + SCP) enables strong defense-in-depth when used deliberately.

**Cons**
- The policy evaluation logic (multiple policy types, explicit deny always wins, implicit deny by default) has real complexity and is a very common source of "why can't this role do X" debugging sessions.
- Overly broad policies (wildcard actions/resources) are extremely easy to write under time pressure and represent one of the most common real-world security incidents — the "least privilege" principle requires deliberate, often tedious, scoping.
- Policy JSON syntax and testing/simulating policies (IAM Policy Simulator) has a learning curve; large organizations often need dedicated tooling/processes to manage IAM at scale.

## How It Wires With Other Services

```mermaid
flowchart LR
    ECSTask[ECS Task] -- assumes --> TaskRole[IAM Task Role]
    TaskRole -- Allow --> S3Bucket[(S3 Bucket)]
    S3BucketPolicy[S3 Bucket Policy] -.also must allow.-> TaskRole
    Lambda -- assumes --> ExecutionRole[IAM Execution Role]
    STS[STS AssumeRole] --> TaskRole
    CloudTrail[CloudTrail] -.logs every.-> TaskRole
```

- Every compute service's identity (EC2 instance profile, ECS task role, Lambda execution role, EKS IRSA role) is an IAM role assumed via STS — this is the universal authentication mechanism across the entire compute category.
- Accessing a resource often requires permission granted on *both* sides: the caller's identity-based policy must allow the action, AND (for resources supporting resource-based policies like S3, KMS, SQS) the resource's own policy must not implicitly deny it — a common source of confusion when only one side is configured.
- CloudTrail logs every IAM-authenticated API call, providing the audit trail security/compliance teams rely on.

## Interview Q&A

**Q: Explain the difference between an IAM role and an IAM user, and why AWS recommends roles for application workloads.**
A: An IAM user has long-lived credentials (password and/or access keys) that must be manually rotated and can be leaked/exfiltrated with long-lasting impact. An IAM role has no permanent credentials — it's assumed (via STS `AssumeRole`) to receive short-lived, automatically-expiring temporary credentials. For application workloads (EC2, ECS, Lambda, EKS), roles are strongly preferred because the credential lifecycle is fully managed by AWS (automatic rotation, no secrets to store/leak), directly eliminating an entire class of credential-leakage risk.

**Q: A team's Lambda function has an identity-based policy allowing `s3:GetObject` on a bucket, but the call still fails with access denied. What else could be blocking it?**
A: The S3 bucket likely has a **bucket policy** (a resource-based policy) that doesn't explicitly allow that role, or explicitly denies it (e.g. a policy requiring a specific VPC endpoint or enforcing encryption-in-transit that the request doesn't satisfy) — access requires both the identity-based policy AND the resource-based policy (when present) to permit the action; an explicit `Deny` in either one wins regardless of what the other allows. Also check for a permissions boundary on the role, or an AWS Organizations Service Control Policy (SCP) at the account/OU level, either of which could impose an additional ceiling below what the identity policy grants.

**Q: How would you design least-privilege IAM roles for a set of microservices running on ECS, sharing one cluster?**
A: Give each service its own dedicated task role (not one shared role across all services) scoped to exactly the actions and resources that specific service needs — e.g. the orders service's role can only read/write the orders DynamoDB table, not every table in the account. Avoid wildcard resource ARNs (`*`) where a specific ARN or ARN pattern (e.g. a specific bucket prefix) can be used instead, and periodically review/tighten permissions using IAM Access Analyzer's "unused access" findings.

**Q: What's a permissions boundary, and when would you use one?**
A: A permissions boundary is a managed policy attached to a role/user that sets the maximum permissions that identity can ever have, regardless of what its identity-based policies grant — it's a ceiling, not a grant itself. It's used when delegating the ability to create IAM roles/policies to a team or automated pipeline, ensuring that even if they create an overly permissive policy, it's still capped by the boundary (e.g. preventing them from ever granting IAM admin permissions to themselves), protecting against privilege escalation.

**Q: How do temporary credentials from an assumed role actually reach a Go application's AWS SDK client without any code managing them explicitly?**
A: The AWS SDK's default credential provider chain checks a sequence of sources automatically — for ECS this includes the container credentials endpoint (populated by the ECS agent using the task role), for EC2 the instance metadata service (IMDSv2), for Lambda the environment variables injected by the Lambda service, and for EKS the IRSA-projected service account token exchanged via STS. `config.LoadDefaultConfig` in Go automatically discovers and uses whichever of these applies to the current environment, refreshing the short-lived credentials before they expire — application code never has to manually fetch or rotate them.
