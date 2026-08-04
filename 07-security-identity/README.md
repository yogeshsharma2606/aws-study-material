[← Back to main index](../README.md)

# Category 07: Security & Identity

Security questions test whether you actually understand AWS's shared responsibility model and least-privilege principles, or whether you just know how to make things "work" by over-granting permissions. This is one of the highest-signal categories for principal-level interviews because security mistakes are exactly the kind of thing a principal engineer is expected to catch in review.

## Why This Matters for a Principal/Senior Golang Role

Every Go service you write touches IAM (how does it authenticate?), likely KMS (is data encrypted?), likely Secrets Manager (how are credentials managed?), and possibly Cognito/WAF (how are end users authenticated, how is the API protected?). You should be able to explain not just "how" but "why" — the failure modes each service prevents.

## The Security Layers

```mermaid
flowchart TD
    IAM["IAM - who can do what\n(identity, roles, policies)"]
    KMS["KMS - encryption keys\n(data at rest/in transit)"]
    SecretsManager["Secrets Manager - credential storage\n(rotation, retrieval)"]
    Cognito["Cognito - end-user identity\n(auth for your app's users)"]
    WAF["WAF - edge threat filtering\n(L7 attack protection)"]
    IAM --> KMS
    IAM --> SecretsManager
```

- **IAM**: the foundation — every other AWS security control ultimately depends on IAM policies granting or denying an action.
- **KMS**: manages the encryption keys used across nearly every other service (S3, EBS, RDS, DynamoDB) for encryption at rest.
- **Secrets Manager**: stores and rotates application secrets (DB passwords, API keys) that IAM alone can't manage (IAM controls *access* to the secret, not the secret's lifecycle).
- **Cognito**: manages *your application's end users* (not AWS/IAM principals) — sign-up, sign-in, MFA, social login, issuing JWTs your API validates.
- **WAF**: a Layer 7 firewall filtering malicious HTTP traffic before it reaches ALB/API Gateway/CloudFront.

## Services in This Category

| Service | One-line role |
|---|---|
| [IAM](01-iam.md) | Identity, roles, and policies — the root of all AWS access control |
| [KMS](02-kms.md) | Managed encryption key creation, rotation, and access control |
| [Secrets Manager](03-secrets-manager.md) | Secure storage and automatic rotation of credentials/secrets |
| [Cognito](04-cognito.md) | End-user identity — sign-up/sign-in, MFA, JWT issuance |
| [WAF](05-waf.md) | Layer 7 web application firewall |

## How This Category Wires Into the Rest of the System

```mermaid
flowchart LR
    App["Go App - ECS/Lambda"] -- assumes --> IAMRole[IAM Role]
    IAMRole -- grants --> S3[(S3)]
    IAMRole -- grants --> RDS[(RDS)]
    App --> SecretsManager --> RDS
    KMS -.encrypts.-> S3
    KMS -.encrypts.-> SecretsManager
    Cognito --> APIGW[API Gateway authorizer]
    WAF --> CloudFront
    WAF --> ALB
```

Security is genuinely cross-cutting — the [security wiring pattern](../09-architecture-patterns/06-security-wiring-cross-cutting.md) shows how IAM roles, KMS encryption, and Secrets Manager rotation combine across a full architecture, not just within one service.

Continue to: [IAM →](01-iam.md)
