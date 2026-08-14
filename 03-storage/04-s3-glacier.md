[← Back to Storage](README.md) | [Main index](../README.md)

# S3 Glacier

## What & Why

S3 Glacier is no longer a separate product you interact with directly — it's a set of S3 storage classes (Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive) designed for long-term, infrequently accessed data at dramatically lower cost than S3 Standard, in exchange for retrieval latency (minutes to hours, except Instant Retrieval) and minimum storage duration commitments.

**Real-world usage:**
- Compliance/regulatory data retention (financial records, medical records, audit logs) that must be kept for years but is almost never read.
- Long-term backup archives (database dumps, disaster recovery snapshots) that need durability but not fast access.
- Media archives (raw video footage, old user-generated content) where cost matters more than instant availability.

## Key Concepts

- **Storage class tiers** (fastest/most expensive to slowest/cheapest):
  - **S3 Glacier Instant Retrieval**: millisecond retrieval, for archive data accessed rarely (roughly quarterly) but needing immediate access when it is.
  - **S3 Glacier Flexible Retrieval**: minutes (expedited) to ~12 hours (bulk) retrieval, cheaper than Instant Retrieval.
  - **S3 Glacier Deep Archive**: cheapest tier, 12-48 hour retrieval, for data accessed maybe once a year or for pure compliance retention.
- **Minimum storage duration charges**: deleting/transitioning an object before the tier's minimum duration (90-180 days depending on tier) incurs early-deletion charges — a real cost trap if lifecycle rules are misconfigured.
- **Retrieval cost + tiers**: Expedited/Standard/Bulk retrieval options for Flexible Retrieval trade cost against speed — a common surprise is that *retrieving* archived data isn't free and can be substantial for large volumes.
- **Vault Lock / Object Lock (WORM)**: write-once-read-many compliance mode that prevents deletion/modification even by the account root, used to satisfy regulatory retention requirements (e.g. SEC 17a-4).
- **Lifecycle transitions, not a separate upload target**: you typically upload to S3 Standard and let a lifecycle rule transition the object to a Glacier tier after N days, rather than uploading directly to Glacier (though direct upload to Glacier classes is also supported).

## Go Integration (AWS SDK for Go v2)

Interacting with Glacier-tier objects uses the same S3 API — you upload/tag normally, and initiate a restore before you can read a non-Instant-Retrieval object:

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/s3"
	"github.com/aws/aws-sdk-go-v2/service/s3/types"
)

func restoreArchivedObject(ctx context.Context, bucket, key string) error {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return err
	}
	client := s3.NewFromConfig(cfg)

	_, err = client.RestoreObject(ctx, &s3.RestoreObjectInput{
		Bucket: aws.String(bucket),
		Key:    aws.String(key),
		RestoreRequest: &types.RestoreRequest{
			Days: aws.Int32(7), // keep the restored copy accessible for 7 days
			GlacierJobParameters: &types.GlacierJobParameters{
				Tier: types.TierStandard, // or Expedited / Bulk
			},
		},
	})
	return err
}
```

Setting a lifecycle rule (typically done via IaC, but shown here via SDK for completeness):

```go
_, err := client.PutBucketLifecycleConfiguration(ctx, &s3.PutBucketLifecycleConfigurationInput{
	Bucket: aws.String(bucket),
	LifecycleConfiguration: &types.BucketLifecycleConfiguration{
		Rules: []types.LifecycleRule{{
			ID:     aws.String("archive-old-logs"),
			Status: types.ExpirationStatusEnabled,
			Filter: &types.LifecycleRuleFilterMemberPrefix{Value: "logs/"},
			Transitions: []types.Transition{
				{Days: aws.Int32(30), StorageClass: types.TransitionStorageClassStandardIa},
				{Days: aws.Int32(180), StorageClass: types.TransitionStorageClassDeepArchive},
			},
		}},
	},
})
```

## Implementation Patterns

- **Tiered lifecycle pipeline**: Standard → Standard-IA (30-90 days) → Glacier Flexible Retrieval or Deep Archive (180+ days), matching cost to actual access probability over the data's lifetime.
- **Restore-then-notify pattern**: initiate a restore, then use an S3 event notification (`s3:ObjectRestore:Completed`) to trigger a Lambda that processes the now-accessible object — avoids polling for restore completion.
- **Compliance WORM retention**: combine Object Lock in compliance mode with Deep Archive for regulatory data that must be provably unmodifiable for a fixed retention period.
- **Glacier Instant Retrieval for "cold but occasionally urgent" data**: when data is rarely accessed but must be available immediately when it is (e.g. old customer records needed for an occasional support request), Instant Retrieval avoids the restore-wait problem of the other tiers.

## Pros & Cons

**Pros**
- Dramatically cheaper storage cost than S3 Standard (Deep Archive can be a small fraction of Standard's per-GB price) for data that's genuinely rarely accessed.
- Fully managed durability (same 11 nines as S3 Standard) despite the low cost.
- Object Lock/Vault Lock provides audit-grade compliance retention guarantees.

**Cons**
- Retrieval latency (minutes to a day) makes it unsuitable for any data that might need unpredictable, timely access — a frequent architecture mistake is archiving data too aggressively and then needing it back urgently.
- Early-deletion/transition fees can erase the cost savings (or worse) if lifecycle policies transition data that turns out to still be actively needed within the minimum duration window.
- Retrieval requests themselves have cost, which can be non-trivial for bulk restores of large archives — total cost of ownership requires modeling both storage AND expected retrieval volume/frequency.

## How It Wires With Other Services

```mermaid
flowchart LR
    S3Standard[(S3 Standard)] -- lifecycle rule after N days --> Glacier[(S3 Glacier tier)]
    Glacier -- RestoreObject --> RestoredCopy[(Temporary restored copy in S3)]
    RestoredCopy -->|"ObjectRestore:Completed event"| Lambda
    Glacier -. WORM .-> ObjectLock["Object Lock / Vault Lock"]
```

- Lifecycle rules on an S3 bucket automatically move objects into Glacier tiers based on age/prefix — no separate "Glacier bucket" needed.
- Restoring an object creates a temporary standard-accessible copy alongside the archived original; an event notification can drive downstream automated processing once ready.
- Object Lock (WORM) is configured at the bucket/object level and works across all storage classes including Glacier tiers, for compliance-grade immutability.

## Interview Q&A

**Q: How would you design a cost-efficient, compliant retention strategy for 7-year financial audit logs?**
A: Write logs to S3 Standard initially, use a lifecycle rule to transition to Standard-IA after ~30 days and to Glacier Deep Archive after ~180 days, enable Object Lock in compliance mode to satisfy WORM/audit requirements, and set an expiration rule at the 7-year mark. This minimizes storage cost across the data's lifetime while still meeting the immutability requirement typical of financial compliance regimes.

**Q: What's the practical difference between Glacier Instant Retrieval and Glacier Flexible Retrieval, and how do you decide?**
A: Instant Retrieval gives millisecond access (like S3 Standard-IA) at a higher storage cost than Flexible Retrieval, appropriate when data is rarely accessed but must be available immediately on demand. Flexible Retrieval is cheaper to store but requires an explicit restore step taking minutes (expedited) to hours (bulk) before the object is readable — appropriate when occasional access delay is acceptable (e.g. periodic compliance audits) in exchange for lower cost.

**Q: A team complains that their "cost-optimized" S3 lifecycle policy actually increased their AWS bill — what likely went wrong?**
A: Most likely they're incurring early-deletion/transition charges because objects are being deleted or re-accessed/re-transitioned before the storage class's minimum duration commitment (90-180 days depending on tier) has elapsed, or they're underestimating retrieval request costs for a workload that turned out to need more frequent access than assumed when the lifecycle policy was designed.

**Q: How do you avoid a client-facing feature breaking because data was silently moved to Glacier by a lifecycle policy?**
A: Model actual access patterns before applying transitions — don't archive data a user-facing feature might need to read on demand. Where archival is still appropriate for such data, use Glacier Instant Retrieval (no restore delay) rather than Flexible/Deep Archive, or implement a restore-and-wait UX path (subscribe to `ObjectRestore:Completed` events, notify the user) rather than assuming synchronous availability.
