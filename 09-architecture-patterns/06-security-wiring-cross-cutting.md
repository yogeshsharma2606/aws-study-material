[← Main index](../README.md)

# Pattern: Security Wiring (Cross-Cutting)

## The Pattern

Security isn't one service — it's how IAM, KMS, Secrets Manager, and network boundaries (VPC/security groups) combine across every layer of an architecture. This pattern walks through how those pieces wire together for a typical containerized Go service accessing a database, since "how would you secure this end-to-end" is a near-universal principal-level interview question.

```mermaid
flowchart TD
    Dev["Developer / CI Pipeline"] -->|"deploys via"| IAMRole1[Deploy Role - scoped, no prod DB access]
    ECSTask["ECS Task - Go service"] -->|assumes| TaskRole[IAM Task Role]
    TaskRole -->|"Allow: GetSecretValue on this ARN only"| SecretsManager[Secrets Manager Secret]
    SecretsManager -->|"encrypted by"| KMSKey[KMS CMK]
    TaskRole -->|"Allow: specific S3 prefix only"| S3[(S3 Bucket)]
    S3 -->|"encrypted by"| KMSKey
    ECSTask -->|"private subnet"| SecurityGroup["Security Group: only allows ALB + self"]
    SecurityGroup --> RDS[(RDS - isolated subnet, encrypted by KMSKey)]
    SecretsManager -->|"rotation Lambda"| RDS
    CloudTrail[CloudTrail] -. "logs every call" .-> TaskRole
    CloudTrail -. "logs every call" .-> KMSKey
```

## Why This Combination

- **IAM task role, scoped narrowly**: the ECS task's role grants exactly `secretsmanager:GetSecretValue` on one specific secret ARN and `s3:GetObject`/`PutObject` on one specific bucket prefix — not `secretsmanager:*` or `s3:*` on `*`. This is the least-privilege principle made concrete, not abstract.
- **KMS as the encryption backbone**: one CMK (or several, scoped by data sensitivity) encrypts the secret, the S3 bucket, and the RDS storage — giving a single, auditable point of control (disable the key, everything encrypted under it becomes unreadable) and a unified CloudTrail audit trail for every decrypt operation across all three services.
- **Secrets Manager + RDS Proxy for credential lifecycle**: the database password is never in the task definition, never in application code, and rotates automatically without the application needing to be redeployed — RDS Proxy absorbs the transition transparently.
- **Network isolation as defense-in-depth beneath IAM**: even if an IAM policy were misconfigured, the RDS instance sits in an isolated subnet with a security group that only accepts traffic from the ECS task's own security group — a second independent layer, not a replacement for correct IAM.
- **Separate deploy-time and run-time identities**: the CI/CD pipeline's deploy role (which can update the ECS service/task definition) is intentionally *not* the same as the task's own runtime role (which accesses the database/secrets) — compromising the CI pipeline shouldn't automatically grant direct database access, and vice versa.

## Walkthrough: "How Does This Go Service Securely Read From RDS?"

1. At deploy time, CI/CD (using its own scoped deploy role — see [CI/CD](../08-observability-devops-iac/05-cicd-codepipeline.md)) updates the ECS service to a new task definition referencing a Secrets Manager ARN for the DB credential — the actual secret value never appears in the task definition, Terraform state, or CI logs.
2. At container start, ECS (using the task's *execution* role, distinct from the task's *runtime* role) resolves the secret ARN and injects the plaintext value as an environment variable — see the [IAM](../07-security-identity/01-iam.md) note on execution vs task roles.
3. The running Go application connects to RDS via **RDS Proxy**, not directly to the RDS endpoint, so credential rotation (handled by a Secrets Manager rotation Lambda on a schedule) is transparent to the application's existing connections.
4. Network-level: the ECS task's security group only allows outbound to the RDS Proxy's security group, and the RDS instance itself sits in an isolated subnet with no route to the internet — even a compromised task can't exfiltrate data directly to an external endpoint over the raw network path (though application-layer exfiltration via the app's own legitimate outbound access is a separate concern requiring egress monitoring).
5. RDS's storage is encrypted with a KMS CMK; every decrypt operation (by RDS itself, transparently) and every Secrets Manager `GetSecretValue` call is logged to CloudTrail, giving a full audit trail of "what accessed the database's underlying encrypted storage and who retrieved its credentials, and when."

## Go Implementation Sketch (Putting It Together)

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/secretsmanager"
	_ "github.com/jackc/pgx/v5/stdlib"
)

func connectToDB(ctx context.Context) (*sql.DB, error) {
	cfg, err := config.LoadDefaultConfig(ctx) // picks up the ECS task role automatically
	if err != nil {
		return nil, err
	}

	// the task role only permits GetSecretValue on this exact secret ARN
	smClient := secretsmanager.NewFromConfig(cfg)
	out, err := smClient.GetSecretValue(ctx, &secretsmanager.GetSecretValueInput{
		SecretId: aws.String("arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db-abc123"),
	})
	if err != nil {
		return nil, err
	}

	var creds struct {
		Username, Password, Host string
		Port                     int
	}
	json.Unmarshal([]byte(*out.SecretString), &creds)

	// connects through RDS Proxy, not the raw RDS endpoint
	dsn := buildDSN(creds) // e.g. postgres://user:pass@my-rds-proxy.proxy-abc.rds.amazonaws.com:5432/appdb
	return sql.Open("pgx", dsn)
}
```

## Trade-offs to Discuss in an Interview

- **Blast radius thinking**: every element of this pattern is designed to limit what a single compromised component can do — a compromised task can only read one secret and one S3 prefix; a compromised CI pipeline can't directly read production data; a network-level breach still can't reach RDS from outside the specific security group chain. Interviewers want to see you reason in terms of blast radius, not just "does it work."
- **Operational cost of least privilege**: tightly-scoped IAM policies require more upfront design effort and more policy updates as the application evolves — a real trade-off against the tempting shortcut of broad wildcard permissions, worth acknowledging honestly.
- **Defense in depth vs single point of failure**: no single layer (IAM, KMS, network) is assumed sufficient alone — the pattern's strength is that a mistake in one layer is still contained by the others, which is the core argument for why this "extra" complexity is worth it in a principal-level system design discussion.
- **Auditability as a first-class design goal**: CloudTrail's coverage of IAM, KMS, and Secrets Manager operations isn't incidental — it's what makes "prove this data wasn't improperly accessed" answerable after the fact, a requirement that's easy to overlook until an actual incident or compliance audit demands it.

## Related Services

[IAM](../07-security-identity/01-iam.md) · [KMS](../07-security-identity/02-kms.md) · [Secrets Manager](../07-security-identity/03-secrets-manager.md) · [VPC](../05-networking-api/01-vpc.md) · [RDS/Aurora](../04-database/02-rds-aurora.md) · [CloudTrail](../08-observability-devops-iac/03-cloudtrail.md) · [ECS](../02-containers/01-ecs.md)
