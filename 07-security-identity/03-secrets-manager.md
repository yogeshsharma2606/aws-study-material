[← Back to Security & Identity](README.md) | [Main index](../README.md)

# Secrets Manager

## What & Why

Secrets Manager securely stores, retrieves, and — its standout feature — automatically rotates secrets like database credentials, API keys, and third-party tokens, without embedding them in code, config files, or environment variables that get baked into images/AMIs. It solves a problem IAM alone can't: IAM controls *who can access* a secret, but something still has to generate, store, version, and rotate the secret's actual value.

**Real-world usage:**
- Storing RDS/DocumentDB database credentials, with automatic rotation on a schedule (e.g. every 30 days) without any application downtime or manual credential updates.
- Storing third-party API keys/tokens (Stripe, Twilio, etc.) that a Go service needs at runtime, retrieved via the SDK instead of environment variables.
- Providing credentials to ECS tasks/Lambda functions via native integration (referenced directly in the task definition/function config) so secrets never appear in plaintext in infrastructure-as-code or CI logs.

## Key Concepts

- **Automatic rotation**: Secrets Manager can invoke a rotation Lambda function (AWS provides pre-built rotation templates for RDS/Redshift/DocumentDB) on a schedule, which creates a new credential, updates the database, and updates the secret — all without the application needing to be redeployed, as long as it fetches the secret fresh (or via RDS Proxy, which handles the transition transparently).
- **Versioning**: a secret has multiple versions (`AWSCURRENT`, `AWSPENDING`, `AWSPREVIOUS`) during rotation, allowing safe transition without downtime — the rotation Lambda manages this staged versioning.
- **Resource policies**: like KMS/S3, secrets can have resource-based policies for cross-account access, in addition to IAM identity-based policies.
- **Secrets Manager vs Systems Manager Parameter Store**: Parameter Store (SSM) is cheaper (free tier for standard parameters) and simpler, good for non-secret configuration and secrets that don't need automatic rotation; Secrets Manager costs more per secret but provides built-in rotation, cross-region replication, and resource policies — a frequent "which would you use" interview question.
- **Caching**: fetching a secret from Secrets Manager on every single request adds latency and cost; the official caching client libraries (or a simple in-process cache with a reasonable TTL) avoid excessive API calls while still picking up rotated values reasonably promptly.
- **Encryption**: secrets are always encrypted at rest using KMS (a default AWS-managed key or your own CMK).

## Go Integration (AWS SDK for Go v2)

Fetching a secret at application startup (typical for a Go service reading its DB credentials once and reusing a connection pool):

```go
package main

import (
	"context"
	"encoding/json"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/secretsmanager"
)

type DBCredentials struct {
	Username string `json:"username"`
	Password string `json:"password"`
	Host     string `json:"host"`
	Port     int    `json:"port"`
	DBName   string `json:"dbname"`
}

func loadDBCredentials(ctx context.Context, secretID string) (*DBCredentials, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := secretsmanager.NewFromConfig(cfg)

	out, err := client.GetSecretValue(ctx, &secretsmanager.GetSecretValueInput{
		SecretId: aws.String(secretID),
	})
	if err != nil {
		return nil, err
	}

	var creds DBCredentials
	if err := json.Unmarshal([]byte(*out.SecretString), &creds); err != nil {
		return nil, err
	}
	return &creds, nil
}
```

Using a caching wrapper to avoid hitting Secrets Manager on every request in a long-running service that needs to pick up rotation (e.g. re-checking credentials periodically rather than on every call):

```go
type cachedSecret struct {
	value     *DBCredentials
	expiresAt time.Time
}

var (
	mu    sync.Mutex
	cache = map[string]*cachedSecret{}
)

func getCachedDBCredentials(ctx context.Context, client *secretsmanager.Client, secretID string) (*DBCredentials, error) {
	mu.Lock()
	defer mu.Unlock()

	if c, ok := cache[secretID]; ok && time.Now().Before(c.expiresAt) {
		return c.value, nil
	}

	out, err := client.GetSecretValue(ctx, &secretsmanager.GetSecretValueInput{SecretId: aws.String(secretID)})
	if err != nil {
		return nil, err
	}
	var creds DBCredentials
	json.Unmarshal([]byte(*out.SecretString), &creds)

	cache[secretID] = &cachedSecret{value: &creds, expiresAt: time.Now().Add(5 * time.Minute)}
	return &creds, nil
}
```

In an ECS task definition, secrets are typically injected directly as environment variables at container start (no application code needed for retrieval — ECS resolves the ARN and injects the plaintext value):

```json
"secrets": [
  {"name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db-abc123:password::"}
]
```

## Implementation Patterns

- **Native ECS/Lambda secret injection**: reference the secret ARN directly in the task definition (`secrets` field) or Lambda environment variable configuration, so the platform injects the resolved plaintext at container/function start — no application code needed, and the secret ARN (not the value) is what appears in IaC/version control.
- **Rotation via RDS Proxy for zero-downtime credential rotation**: pair Secrets Manager's automatic rotation with RDS Proxy, which transparently handles the transition between old and new credentials for existing connections, so rotation causes zero application-visible disruption.
- **Caching with TTL for high-throughput services**: avoid a `GetSecretValue` call on every request; cache the value in-process with a TTL short enough to pick up rotation reasonably promptly (e.g. 5-15 minutes) but long enough to avoid excessive API calls/cost.
- **Secrets Manager for rotatable secrets, Parameter Store for static config**: use Secrets Manager specifically for values needing rotation or resource-policy-based cross-account sharing; use the cheaper Parameter Store for non-sensitive or rarely-changing configuration values.

## Pros & Cons

**Pros**
- Automatic rotation genuinely eliminates a whole class of manual credential-management toil and the security risk of long-lived, never-rotated database passwords.
- Native ECS/Lambda integration means secrets never need to appear in plaintext in Terraform/CloudFormation state, CI logs, or container images.
- Fine-grained IAM/resource-policy access control and full CloudTrail audit trail on every secret access.

**Cons**
- More expensive per-secret than Parameter Store, which matters at scale with many secrets (e.g. per-tenant credentials).
- Rotation Lambdas add operational complexity — a broken rotation function can lock an application out of its own database if not tested/monitored properly (a real, painful production incident pattern).
- Without caching, per-request fetches add latency and can hit API rate limits under high load — requires deliberate caching strategy in application code.

## How It Wires With Other Services

```mermaid
flowchart LR
    SecretsManager -- injects at start --> ECSTask[ECS Task]
    SecretsManager -- injects at start --> Lambda
    SecretsManager -- rotation Lambda --> RDS[(RDS)]
    RDSProxy[RDS Proxy] -.picks up rotated creds.-> SecretsManager
    App["Go App"] --> RDSProxy --> RDS
    KMS -.encrypts.-> SecretsManager
```

- The standard credential source for RDS/DocumentDB connections from ECS/Lambda/EC2, often paired with RDS Proxy so rotation is transparent to already-open connections.
- ECS task definitions and Lambda function configurations can reference secrets natively, injecting resolved values without application code.
- KMS encrypts every stored secret, and every retrieval is logged via CloudTrail.

## Interview Q&A

**Q: How does Secrets Manager's automatic rotation actually work without breaking active application connections?**
A: Secrets Manager invokes a rotation Lambda (AWS provides templates for common databases) that follows a four-step process: create a new credential (`createSecret`), set/test the new credential against the actual database (`setSecret`/`testSecret`), then promote it to current (`finishSecret`) — maintaining `AWSPENDING` and `AWSCURRENT` versions during the transition. For zero-downtime, this is best paired with RDS Proxy, which manages the underlying connection pool and transparently uses the correct credential version, so existing application connections aren't abruptly invalidated mid-rotation.

**Q: When would you use Parameter Store instead of Secrets Manager, or vice versa?**
A: Use Parameter Store for non-secret configuration values or secrets that don't need automatic rotation (it's cheaper, especially at high parameter counts, with a free tier for standard parameters). Use Secrets Manager specifically when you need automatic rotation (database credentials, API keys with rotation support), resource-based policies for cross-account secret sharing, or built-in secret versioning during rotation — its higher per-secret cost is justified by these capabilities.

**Q: Why is it bad practice to put database credentials directly in an ECS task definition's environment variables as plaintext, and what's the alternative?**
A: Plaintext environment variables in a task definition are visible to anyone with read access to that task definition (via the console, API, or Terraform state/CloudFormation template), and they can't be rotated without redeploying the task definition. The alternative is referencing a Secrets Manager (or Parameter Store SecureString) ARN in the task definition's `secrets` field — the actual credential value is never stored in the task definition itself, is resolved and injected only at container start time, and can be rotated independently of any deployment.

**Q: What's a realistic failure mode of Secrets Manager's automatic rotation, and how would you guard against it in production?**
A: A bug or misconfiguration in the rotation Lambda (e.g. incorrect permissions to update the database, a network issue reaching the database from the Lambda's VPC configuration) can cause rotation to fail partway, potentially leaving the secret in an inconsistent state or, worse, successfully rotating the database credential but failing to update the stored secret (or vice versa), locking applications out. Guard against this with: testing rotation in a non-production environment first, monitoring/alerting on rotation Lambda failures (CloudWatch alarms on the rotation Lambda's error metric), and using RDS Proxy so a failed/delayed rotation doesn't immediately cascade into application-visible connection failures.

**Q: How would you avoid a high-throughput Go service overwhelming Secrets Manager with `GetSecretValue` calls?**
A: Fetch the secret once at application startup and cache it in memory for the lifetime of the process (simplest, appropriate if rotation-driven credential changes are handled by restarting/redeploying, or by RDS Proxy absorbing the transition), or implement an in-process cache with a reasonable TTL (e.g. 5-15 minutes) that periodically refreshes rather than calling on every request — balancing "not hammering the API" against "not using a stale credential for too long after rotation."
