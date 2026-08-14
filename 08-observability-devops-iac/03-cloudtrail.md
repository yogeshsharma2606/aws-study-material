[← Back to Observability & DevOps/IaC](README.md) | [Main index](../README.md)

# CloudTrail

## What & Why

CloudTrail records every API call made against your AWS account — who (which principal), what (which action), when, from where (source IP), and against which resource — regardless of whether the call came from the console, CLI, SDK, or another AWS service acting on your behalf. It's the audit log that answers "who did this and when," distinct from CloudWatch's focus on "what is my application doing."

**Real-world usage:**
- Security incident investigation: determining exactly what actions a compromised credential/role took, in what order, and what resources were affected.
- Compliance requirements (SOC 2, PCI-DSS, HIPAA) that mandate an immutable audit trail of infrastructure/data access changes.
- Operational troubleshooting: "who deleted this S3 bucket / changed this security group / terminated this instance, and when" — a question CloudTrail answers definitively that CloudWatch application logs cannot.
- Automated compliance/security monitoring: feeding CloudTrail events into EventBridge to trigger automated responses to specific sensitive API calls (e.g. alert immediately if someone disables a CloudTrail trail or modifies an IAM policy).

## Key Concepts

- **Management events vs Data events**: Management events cover control-plane operations (creating/modifying/deleting resources, e.g. `CreateBucket`, `RunInstances`) and are logged by default; Data events cover high-volume data-plane operations (e.g. individual S3 `GetObject`/`PutObject` calls, DynamoDB `GetItem`) and must be explicitly enabled (at additional cost) due to their volume — a common gotcha when someone expects to see individual S3 object access in CloudTrail without having enabled data events.
- **Trail**: a configuration that delivers CloudTrail events to an S3 bucket (and optionally CloudWatch Logs) for long-term storage/analysis — without a trail, only the last 90 days of management events are viewable via **Event History** in the console (not stored long-term, not exportable easily).
- **Organization trails**: a single trail configured at the AWS Organizations level that automatically captures events from every member account, essential for centralized audit logging in a multi-account setup.
- **Log file integrity validation**: CloudTrail can cryptographically sign log files (using a digest file mechanism) so you can prove logs haven't been tampered with after delivery — important for compliance/forensic credibility.
- **CloudTrail Lake**: a managed data store for CloudTrail events supporting SQL-based querying directly, without needing to set up Athena over S3-stored logs yourself.
- **Insights events**: CloudTrail can detect unusual API call volume/patterns (e.g. a sudden spike in `IAM CreateUser` calls) and generate Insight events flagging potential security incidents or operational issues automatically.

## Go Integration (AWS SDK for Go v2)

Application code rarely calls CloudTrail directly (it's a passive recorder of *other* API calls) — Go integration is typically for querying/analyzing trail data or building automated security tooling:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/cloudtrail"
	"github.com/aws/aws-sdk-go-v2/service/cloudtrail/types"
)

func findRecentIAMChanges(ctx context.Context) (*cloudtrail.LookupEventsOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := cloudtrail.NewFromConfig(cfg)

	return client.LookupEvents(ctx, &cloudtrail.LookupEventsInput{
		LookupAttributes: []types.LookupAttribute{{
			AttributeKey:   types.LookupAttributeKeyEventSource,
			AttributeValue: aws.String("iam.amazonaws.com"),
		}},
	})
}
```

A more common real-world Go integration: a Lambda function triggered by an EventBridge rule matching specific sensitive CloudTrail events (AWS routes CloudTrail management events to EventBridge automatically), reacting in near-real-time:

```go
type CloudTrailEvent struct {
	Detail struct {
		EventName   string `json:"eventName"`
		UserIdentity struct {
			ARN string `json:"arn"`
		} `json:"userIdentity"`
	} `json:"detail"`
}

func handler(ctx context.Context, event CloudTrailEvent) error {
	if event.Detail.EventName == "StopLogging" || event.Detail.EventName == "DeleteTrail" {
		return alertSecurityTeam(ctx, event.Detail.UserIdentity.ARN)
	}
	return nil
}
```

## Implementation Patterns

- **Organization-wide trail to a centralized, access-restricted S3 bucket**: capture all accounts' events in one place, with the destination bucket in a dedicated security/logging account that application teams don't have write access to (preventing tampering).
- **EventBridge-driven automated response to sensitive API calls**: route specific high-risk CloudTrail events (disabling logging, modifying IAM policies, deleting KMS keys) to a Lambda that immediately alerts security/on-call, rather than relying on someone manually reviewing logs.
- **Athena or CloudTrail Lake for ad hoc audit queries**: query CloudTrail's S3-stored logs directly with SQL (via Athena over the S3 bucket, or natively via CloudTrail Lake) for investigation, rather than manually paging through the console's Event History.
- **Log file integrity validation for forensic-grade investigations**: enable digest file validation on trails handling sensitive/regulated workloads so logs can be cryptographically proven untampered if ever needed as evidence.

## Pros & Cons

**Pros**
- Comprehensive, automatic capture of every API call in the account with no per-service instrumentation needed — a single audit source of truth across the entire AWS footprint.
- Organization trails give centralized, tamper-resistant audit logging across a multi-account setup with one configuration.
- Direct EventBridge integration enables real-time automated security response, not just after-the-fact investigation.

**Cons**
- Data events (individual object-level access, e.g. S3 GetObject) aren't captured by default and cost extra to enable at scale — teams often discover this gap only when they need that level of detail during an actual incident.
- High event volume in active accounts means raw CloudTrail logs in S3 are unwieldy to search without additional tooling (Athena, CloudTrail Lake, or a SIEM) — it's a data source, not by itself an investigation UI for complex queries.
- Doesn't capture application-level business logic events (e.g. "user X viewed order Y" within your Go application) — that's still the responsibility of your own application logging, CloudTrail only covers AWS API-level actions.

## How It Wires With Other Services

```mermaid
flowchart LR
    AnyAWSAPI[Any AWS API call] --> CloudTrail
    CloudTrail --> S3[(S3 - trail storage)]
    CloudTrail --> EventBridge
    EventBridge -->|"sensitive event rule"| Lambda["Lambda: alert security"]
    S3 --> Athena[Athena queries]
    CloudTrail --> CloudTrailLake[CloudTrail Lake - SQL queries]
```

- Every service in this entire guide generates CloudTrail events whenever its API is called — it's a passive, cross-cutting observer of the whole AWS account, not something you "wire into" a specific architecture the way you would SQS or DynamoDB.
- CloudTrail management events are natively routed to EventBridge, enabling real-time automated reactions to specific API activity without polling or custom log parsing.

## Interview Q&A

**Q: What's the difference between CloudTrail management events and data events, and why does this distinction matter operationally?**
A: Management events cover control-plane actions (creating, modifying, deleting resources — e.g. launching an EC2 instance, changing an IAM policy) and are captured by default at no extra cost. Data events cover high-volume data-plane operations (e.g. every individual S3 object GET/PUT, DynamoDB item-level operations) and must be explicitly enabled, incurring additional cost proportional to the sheer volume of such calls. This matters because a team investigating "who accessed this specific S3 object" will find nothing in CloudTrail unless data events were proactively enabled *before* the incident — you can't retroactively enable them to see historical object-level access.

**Q: How would you detect and respond in near-real-time if someone tried to disable CloudTrail logging itself (a common attacker technique to cover their tracks)?**
A: CloudTrail management events (including `StopLogging` or `DeleteTrail` calls against the trail itself) are routed to EventBridge automatically; configure an EventBridge rule matching those specific event names, targeting a Lambda function (or SNS topic) that immediately alerts the security team — this closes the gap where an attacker who's gained sufficient IAM permissions could otherwise silently disable logging and operate undetected. Additionally, using an organization trail with a resource policy that member accounts can't modify makes disabling logging significantly harder even for a compromised account.

**Q: Why would you set up an organization-wide CloudTrail trail rather than a separate trail per account?**
A: A single organization trail automatically covers every current and future member account with one consistent configuration, delivering to a centralized (ideally access-restricted, separate security/logging account's) S3 bucket — this ensures no account can be accidentally (or maliciously) left without audit logging, gives security teams one place to search across the whole organization, and prevents individual account administrators from being able to disable or tamper with their own account's audit trail.

**Q: A security team needs to prove, for a compliance audit, that CloudTrail logs haven't been tampered with after being written — how does CloudTrail support this?**
A: Enable **log file integrity validation** on the trail — CloudTrail periodically creates a digest file containing hashes of the log files delivered since the last digest, cryptographically signed, stored alongside the logs in S3. Using the CLI's validation command (or custom tooling) against these digest files can cryptographically prove whether any log file has been altered or deleted since delivery, providing forensic-grade evidence for audits or incident investigations.

**Q: If CloudTrail already logs every AWS API call, why do you still need application-level logging (CloudWatch Logs) in your Go services?**
A: CloudTrail only records calls made *to AWS APIs* (infrastructure/resource-level actions) — it has no visibility into your application's internal business logic, in-process decisions, or interactions that don't involve an AWS API call (e.g. a user viewing a page, a validation failure, a computed business rule outcome). Application-level structured logging in CloudWatch Logs (or another logging system) is still required to understand and debug your actual business logic and user-facing behavior; CloudTrail and application logs answer fundamentally different questions and are both necessary.
