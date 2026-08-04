[← Back to Containers](README.md) | [Main index](../README.md)

# ECR (Elastic Container Registry)

## What & Why

ECR is AWS's private, IAM-integrated Docker/OCI image registry. It's the source of truth every ECS/EKS/Fargate/Batch/App Runner deployment pulls its images from, and it's tightly wired into IAM (no separate registry credentials to manage) and CI/CD pipelines.

**Real-world usage:**
- Storing versioned Go service images built by CI, tagged by commit SHA/semver, deployed by ECS/EKS.
- Vulnerability scanning gate in a deployment pipeline — block promotion to production if a scan finds critical CVEs in base image layers.
- Cross-account/cross-region image replication for multi-region deployments or organizational separation (build account pushes, prod accounts pull via resource policy).

## Key Concepts

- **Repository**: a named collection of image versions (tags/digests), analogous to a Docker Hub repo but private and account-scoped.
- **Image tag vs digest**: tags are mutable pointers (e.g. `latest`, `v1.4.2`) while digests (`sha256:...`) are immutable content hashes — production deployments should pin to digests or immutable tags to avoid "someone force-pushed `latest`" surprises.
- **Image scanning**: basic (on push, via Clair-based CVE database) or enhanced (continuous, via Amazon Inspector) vulnerability scanning.
- **Lifecycle policies**: automatically expire old/untagged images to control storage cost and repo clutter.
- **Repository policies vs IAM policies**: repository policies control cross-account access to a specific repo; IAM policies control what a principal can do across ECR generally — both often needed for cross-account pull scenarios.
- **Pull-through cache**: ECR can transparently cache and mirror public images (e.g. from Docker Hub, `public.ecr.aws`) to avoid public registry rate limits and add scanning to third-party base images.

## Go Integration (AWS SDK for Go v2)

Programmatic access is mostly for tooling (CI scripts, deployment automation) rather than the application itself. Authenticating Docker to ECR and pushing an image from a Go-based CI tool:

```go
package main

import (
	"context"
	"fmt"

	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/ecr"
)

func getECRAuthToken(ctx context.Context) (string, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return "", err
	}
	client := ecr.NewFromConfig(cfg)

	out, err := client.GetAuthorizationToken(ctx, &ecr.GetAuthorizationTokenInput{})
	if err != nil {
		return "", err
	}
	// out.AuthorizationData[0].AuthorizationToken is base64("AWS:password"),
	// decode and use as the Docker registry password for `docker login`.
	return *out.AuthorizationData[0].AuthorizationToken, nil
}
```

Listing images to implement a custom cleanup/promotion tool:

```go
out, err := client.DescribeImages(ctx, &ecr.DescribeImagesInput{
	RepositoryName: aws.String("go-api"),
})
for _, img := range out.ImageDetails {
	fmt.Println(img.ImageTags, img.ImagePushedAt)
}
```

## Implementation Patterns

- **Immutable tags in production**: enable tag immutability on the repository so a tag like `v1.4.2` can never be overwritten, guaranteeing what's deployed matches what was scanned/tested.
- **Digest-pinned deployments**: reference images by digest (not tag) in task definitions/Helm values for fully reproducible, tamper-evident deployments.
- **Scan-and-gate CI pipeline**: push to a staging repo, wait for scan results, promote (re-tag or copy) to a production repo only if the scan passes a severity threshold.
- **Lifecycle policies per environment**: keep the last N tagged production images indefinitely, expire untagged/dev images after a few days to control storage costs.

## Pros & Cons

**Pros**
- Zero-credential-management pulls: ECS/EKS/App Runner use IAM roles to authenticate to ECR automatically, no registry passwords to rotate.
- Native vulnerability scanning and lifecycle policies without a third-party tool.
- Regional replication and pull-through cache reduce cross-region latency and public registry dependency/rate-limit risk.

**Cons**
- Less feature-rich than some third-party registries (Harbor, JFrog Artifactory) for advanced policy/promotion workflows — often still need custom tooling for complex multi-stage promotion.
- Cross-account access requires careful repository-policy + IAM coordination, a common source of "why can't my prod account pull this image" debugging sessions.
- Storage costs and API rate limits can matter at very high image churn (many CI builds/day) without disciplined lifecycle policies.

## How It Wires With Other Services

```mermaid
flowchart LR
    CI[CI Pipeline - CodeBuild/GitHub Actions] --> ECR[(ECR Repository)]
    ECR --> ECS[ECS/Fargate Task]
    ECR --> EKS[EKS Pod]
    ECR --> Inspector[Amazon Inspector scanning]
    ECR -- cross-account policy --> ECRProd[(Prod account ECR)]
```

- CI builds and pushes images to ECR after tests pass; ECS/EKS/App Runner pull via their execution role's IAM permissions.
- Amazon Inspector (or basic scan-on-push) continuously scans stored images and can feed findings into EventBridge for automated alerting/blocking.
- Multi-account setups typically push once to a central "build" account repo and use repository policies to allow specific production accounts to pull.

## Interview Q&A

**Q: Why should you avoid deploying `latest` in production, and what does ECR offer to prevent it?**
A: `latest` (or any mutable tag) can be silently overwritten, so what's running may not match what was tested/scanned, and rollbacks become ambiguous ("which `latest` was that?"). ECR supports **tag immutability** at the repository level to reject re-pushing an existing tag, and best practice is to deploy by immutable version tag or content digest.

**Q: How does ECS/EKS authenticate to pull images from ECR without hardcoded credentials?**
A: The ECS task execution role (or the EKS node/pod IAM role) is granted `ecr:GetAuthorizationToken` and `ecr:BatchGetImage`/`ecr:GetDownloadUrlForLayer` permissions; the container runtime calls `GetAuthorizationToken` to get a short-lived token and uses it to authenticate the image pull — no static registry password ever exists.

**Q: How would you set up a vulnerability-scanning gate in a Go service's deployment pipeline?**
A: Push the built image to a staging ECR repository with enhanced scanning (Inspector) enabled, poll or subscribe (via EventBridge) for scan completion, and only proceed with deployment (or re-tag/copy to the production repo) if no findings above a defined severity threshold exist — failing the pipeline otherwise.

**Q: You have a multi-account AWS setup — how do you let a production account pull images built and stored in a central build account's ECR?**
A: Attach a **repository policy** on the build account's ECR repo granting `ecr:GetDownloadUrlForLayer`/`ecr:BatchGetImage`/`ecr:GetAuthorizationToken`-equivalent actions to the production account's ECS/EKS execution role principal (via account ID or specific role ARN), and ensure the production side's IAM role also has permission to call ECR (cross-account access needs both sides to agree).
