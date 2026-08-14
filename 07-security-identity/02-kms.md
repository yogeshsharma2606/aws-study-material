[← Back to Security & Identity](README.md) | [Main index](../README.md)

# KMS (Key Management Service)

## What & Why

KMS manages cryptographic keys used to encrypt/decrypt data across AWS — S3 objects, EBS volumes, RDS storage, DynamoDB tables, Secrets Manager secrets, and application-level encryption you implement yourself. It centralizes key generation, storage (backed by FIPS 140-2 validated hardware security modules), rotation, and — critically for interviews — access control and audit logging over *who can decrypt what and when*.

**Real-world usage:**
- Encryption at rest for S3/EBS/RDS/DynamoDB via customer-managed keys (CMKs), giving audit trails and revocable access beyond AWS's default encryption.
- Application-level "envelope encryption" — encrypting sensitive fields (PII, payment data) in your own Go application before storing them, rather than relying solely on storage-layer encryption.
- Compliance requirements (PCI-DSS, HIPAA) that mandate demonstrable control over encryption keys, including the ability to revoke/rotate them independently of the data they protect.
- Cross-account encrypted data sharing — granting a key policy that lets a specific external account decrypt objects you've shared, without sharing the actual key material.

## Key Concepts

- **Customer Managed Keys (CMK) vs AWS Managed Keys vs AWS Owned Keys**: CMKs are ones you create and control the policy/rotation/deletion of; AWS Managed Keys (e.g. `aws/s3`) are created automatically per-service with less control (no custom policy); AWS Owned Keys aren't visible/manageable by you at all (used internally by some AWS services). Choosing CMK gives you an audit trail and revocation control the other two don't.
- **Envelope encryption**: KMS doesn't directly encrypt large payloads efficiently — instead, you ask KMS to generate a **data key** (`GenerateDataKey`), use the plaintext data key to encrypt your actual data locally (fast, symmetric AES-256), then store the *encrypted* copy of the data key alongside the encrypted data, discarding the plaintext key. To decrypt later, you call KMS to decrypt the small encrypted data key, then use the resulting plaintext key locally to decrypt the data — this is exactly how S3 SSE-KMS and EBS encryption work under the hood.
- **Key policy**: the resource-based policy attached to a KMS key controlling who can use/manage it — this is the primary access control mechanism for KMS keys (IAM policies alone aren't sufficient unless the key policy delegates to IAM, which is the common `default` key policy behavior).
- **Automatic key rotation**: KMS can automatically rotate eligible symmetric customer-managed keys on a configurable schedule while keeping the same key ID/ARN. Old data remains decryptable because KMS retains previous key material versions internally.
- **Grants**: a way to delegate temporary, fine-grained permission to use a key without modifying the key policy itself — useful for granting another service/account short-lived access.
- **Multi-Region keys**: replicate a KMS key across regions (with the same key material) for multi-region applications needing to decrypt the same data in multiple regions without a cross-region API call.

## Go Integration (AWS SDK for Go v2)

Envelope encryption pattern — encrypting a sensitive field before storing it, e.g. in DynamoDB:

```go
package main

import (
	"context"
	"crypto/aes"
	"crypto/cipher"
	"crypto/rand"
	"fmt"
	"io"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/kms"
	"github.com/aws/aws-sdk-go-v2/service/kms/types"
)

func encryptField(ctx context.Context, keyID string, plaintext []byte) (ciphertext, encryptedDataKey []byte, err error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, nil, err
	}
	client := kms.NewFromConfig(cfg)

	dataKeyOut, err := client.GenerateDataKey(ctx, &kms.GenerateDataKeyInput{
		KeyId:   aws.String(keyID),
		KeySpec: types.DataKeySpecAes256,
	})
	if err != nil {
		return nil, nil, err
	}

	// use the plaintext data key locally for fast AES-GCM encryption
	defer clear(dataKeyOut.Plaintext)
	block, err := aes.NewCipher(dataKeyOut.Plaintext)
	if err != nil {
		return nil, nil, err
	}
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return nil, nil, err
	}
	nonce := make([]byte, gcm.NonceSize())
	if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
		return nil, nil, err
	}
	ciphertext = gcm.Seal(nonce, nonce, plaintext, nil)

	// discard the plaintext key; store only the encrypted version alongside the ciphertext
	return ciphertext, dataKeyOut.CiphertextBlob, nil
}

func decryptField(ctx context.Context, client *kms.Client, ciphertext, encryptedDataKey []byte) ([]byte, error) {
	out, err := client.Decrypt(ctx, &kms.DecryptInput{CiphertextBlob: encryptedDataKey})
	if err != nil {
		return nil, err
	}
	defer clear(out.Plaintext)
	block, err := aes.NewCipher(out.Plaintext)
	if err != nil {
		return nil, err
	}
	gcm, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}
	nonceSize := gcm.NonceSize()
	if len(ciphertext) < nonceSize {
		return nil, fmt.Errorf("ciphertext too short")
	}
	nonce, ct := ciphertext[:nonceSize], ciphertext[nonceSize:]
	return gcm.Open(nil, nonce, ct, nil)
}
```

For AWS-native storage services, KMS integration is often just a configuration flag (no Go code needed) — e.g. specifying `ServerSideEncryption: "aws:kms"` and `SSEKMSKeyId` on an S3 `PutObject` call, or `KmsKeyId` on an RDS `CreateDBInstance` call.

## Implementation Patterns

- **Envelope encryption for large/sensitive payloads**: use `GenerateDataKey` once per object, encrypt locally with the fast symmetric key, store only the encrypted data key — never send large payloads directly to KMS's `Encrypt` API (it has a 4KB plaintext size limit and is meant for small values like other keys, not bulk data).
- **Per-tenant or per-data-classification CMKs**: use separate KMS keys for different customers or data sensitivity tiers, so key policies/access can be scoped and revoked independently (e.g. instantly cutting off a terminated customer's data access by disabling their specific key).
- **Grants for short-lived cross-service access**: issue a time-bounded grant rather than permanently modifying a key policy when another service/account needs temporary decrypt access.
- **Key rotation with backward compatibility**: use automatic rotation for eligible customer-managed keys; KMS transparently keeps old key material available for decrypting previously-encrypted data without application-level re-encryption.

## Pros & Cons

**Pros**
- Centralizes and audits (via CloudTrail) every encrypt/decrypt operation — critical for compliance and incident investigation ("who decrypted this data and when").
- Envelope encryption pattern scales to large payloads efficiently while still gaining KMS's access control and audit benefits.
- Deep native integration means enabling encryption for most AWS storage services is a configuration change, not custom code.

**Cons**
- API call costs and rate limits matter at very high throughput — encrypting/decrypting on every request for a high-QPS service can hit KMS request quotas or add meaningful latency/cost without caching data keys appropriately (e.g. reusing a data key for a batch of records rather than generating one per record, where the security model allows it).
- Key policy misconfiguration is a common source of access-denied errors. A KMS key policy must allow the principal directly or delegate authorization to IAM; grants, SCPs, permissions boundaries, and explicit denies may further constrain access. This is stricter than memorizing a generic “identity plus resource policy” rule for every AWS service.
- Deleting a KMS key is intentionally slow (mandatory 7-30 day waiting period) specifically to prevent accidental/malicious permanent data loss — but this means key deletion isn't immediate if genuinely needed for a compliance/security reason.

## How It Wires With Other Services

```mermaid
flowchart LR
    App["Go App"] -->|"GenerateDataKey / Decrypt"| KMS[KMS Key]
    KMS -.encrypts.-> S3[(S3 - SSE-KMS)]
    KMS -.encrypts.-> EBS[(EBS Volume)]
    KMS -.encrypts.-> RDS[(RDS Storage)]
    KMS -.encrypts.-> SecretsManager
    IAM[IAM Policy] -.plus.-> KeyPolicy[KMS Key Policy] --> KMS
    CloudTrail -.logs.-> KMS
```

- Nearly every storage service in this guide (S3, EBS, RDS, DynamoDB) can delegate its at-rest encryption to a KMS CMK, giving unified audit/access control across all of them.
- Secrets Manager itself uses KMS to encrypt stored secrets, layering key-based access control underneath credential management.
- Every KMS operation is logged to CloudTrail, providing the audit trail for compliance investigations.

## Interview Q&A

**Q: What is envelope encryption, and why doesn't KMS just encrypt your data directly?**
A: KMS's direct `Encrypt`/`Decrypt` API is limited to small payloads (4KB) and calling it for every byte of a large dataset would be slow and expensive. Envelope encryption solves this: you call `GenerateDataKey` once to get a plaintext data key (used immediately, locally, for fast AES encryption of your actual data) and its KMS-encrypted counterpart (safe to store alongside the ciphertext). You discard the plaintext key after use; to decrypt later, you send only the small encrypted data key back to KMS, get the plaintext key back, and decrypt locally — this is exactly the pattern S3 SSE-KMS and EBS encryption use internally.

**Q: Why would you use a customer-managed KMS key instead of the default AWS-managed key for S3 bucket encryption?**
A: A customer-managed key (CMK) lets you define your own key policy (fine-grained control over who can encrypt/decrypt, including cross-account scenarios), enable/disable the key independently to instantly cut off access to all data encrypted under it, set up custom rotation, and get more granular CloudTrail logging distinguishing your key's usage from other services' usage of the shared AWS-managed key. The AWS-managed key (`aws/s3`) works out of the box but gives you none of that control — it's managed entirely by AWS with a fixed policy.

**Q: How would you instantly revoke a specific tenant's access to their data in a multi-tenant system using KMS?**
A: Design the system so each tenant's data is encrypted under its own dedicated KMS key (or its own data keys generated from a per-tenant CMK). To revoke access, disable (or schedule deletion of) that specific tenant's KMS key — any subsequent decrypt attempt for that tenant's data fails immediately, without needing to find and re-encrypt/delete every piece of that tenant's data individually across your systems (a technique sometimes called "cryptographic shredding").

**Q: A service is hitting KMS throttling errors under load — what's happening and how do you fix it?**
A: KMS has account/region-level request-per-second quotas for cryptographic operations; a service calling `Encrypt`/`Decrypt`/`GenerateDataKey` on every single request at high QPS can exceed these limits. Fix by caching/reusing data keys where the security model allows (e.g. one data key per batch or per short time window instead of per record), enabling client-side caching via the AWS Encryption SDK's data key caching feature, or requesting a quota increase if the workload genuinely requires sustained high-throughput cryptographic operations.

**Q: Explain why deleting a KMS key has a mandatory waiting period, and what the practical implication is.**
A: Because a KMS key encrypts potentially large amounts of downstream data, and deleting the key permanently and irrecoverably destroys the ability to decrypt anything encrypted under it, AWS enforces a mandatory 7-30 day waiting period (during which the deletion can be canceled) as a safety guard against accidental or malicious permanent data loss. The practical implication is that "delete this key" isn't a way to achieve instant access revocation — for that, *disabling* the key (immediate, reversible) is the right action; scheduled deletion is for genuine, deliberate, permanent decommissioning after confirming no data still needs decryption.
