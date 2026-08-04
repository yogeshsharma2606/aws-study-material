[← Back to Security & Identity](README.md) | [Main index](../README.md)

# Cognito

## What & Why

Cognito manages *your application's end users* — sign-up, sign-in, password resets, MFA, social/enterprise identity federation (Google, Facebook, SAML, OIDC) — and issues standard JWTs (ID token, access token) your API can validate, without you building and securing your own authentication system from scratch. This is a distinct concern from IAM, which manages *AWS principals* (your infrastructure/services), not your product's customers.

**Real-world usage:**
- User authentication for a mobile/web application backed by a Go API — Cognito handles the login UI/flow (or headless API calls from a custom UI) and issues tokens the Go backend validates on each request.
- Federated identity: letting users log in with Google/Facebook/corporate SSO (SAML/OIDC) without your application implementing each provider's OAuth flow directly.
- Temporary AWS credentials for authenticated end users (via Cognito Identity Pools) to directly access specific AWS resources (e.g. a mobile app uploading directly to a user-specific S3 prefix) without routing through your backend.

## Key Concepts

- **User Pools vs Identity Pools**: User Pools are the actual user directory + authentication service (sign-up/sign-in, issues JWTs). Identity Pools (Federated Identities) exchange an identity (from a User Pool, or a third-party IdP) for **temporary AWS IAM credentials**, letting authenticated (or even unauthenticated/guest) users call AWS services directly — these are commonly confused but solve different problems, and interviewers often test this distinction directly.
- **Tokens issued**: ID token (contains user identity claims, for the client/frontend), Access token (used to authorize API calls, contains scopes), Refresh token (used to get new ID/access tokens without re-authenticating) — understanding which token to validate where is a common practical question.
- **Hosted UI vs custom UI**: Cognito provides a pre-built hosted sign-in page (fast to integrate, less customizable) or you can build a fully custom UI calling the Cognito API directly (more control, more implementation work).
- **JWT validation**: your Go API validates the JWT's signature against Cognito's public JWKS (JSON Web Key Set) endpoint, checks expiration/issuer/audience claims — this can be done directly in Go middleware or delegated to API Gateway's built-in JWT authorizer.
- **MFA and adaptive authentication**: built-in support for SMS/TOTP MFA, and (with Cognito advanced security features) risk-based adaptive authentication that can challenge suspicious sign-in attempts.
- **Lambda triggers**: Cognito can invoke custom Lambda functions at specific points in the auth flow (pre-sign-up validation, post-confirmation welcome email, custom token claims via pre-token-generation) — the main extensibility mechanism for custom business logic in the auth flow.

## Go Integration (AWS SDK for Go v2)

Validating a Cognito-issued JWT in a Go API middleware (common when *not* delegating to API Gateway's built-in authorizer, e.g. for an ALB-fronted service):

```go
package main

import (
	"context"
	"net/http"

	"github.com/lestrrat-go/jwx/v2/jwk"
	"github.com/lestrrat-go/jwx/v2/jwt"
)

func jwtAuthMiddleware(userPoolID, region string) func(http.Handler) http.Handler {
	jwksURL := "https://cognito-idp." + region + ".amazonaws.com/" + userPoolID + "/.well-known/jwks.json"
	keySet, _ := jwk.Fetch(context.Background(), jwksURL) // cache/refresh periodically in production

	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			tokenStr := extractBearerToken(r)
			token, err := jwt.Parse([]byte(tokenStr), jwt.WithKeySet(keySet), jwt.WithValidate(true))
			if err != nil {
				http.Error(w, "unauthorized", http.StatusUnauthorized)
				return
			}
			ctx := context.WithValue(r.Context(), "userID", token.Subject())
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}
```

Signing up/authenticating a user programmatically (e.g. from a custom backend flow rather than the hosted UI):

```go
package main

import (
	"context"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/service/cognitoidentityprovider"
	"github.com/aws/aws-sdk-go-v2/service/cognitoidentityprovider/types"
)

func signIn(ctx context.Context, clientID, username, password string) (*cognitoidentityprovider.InitiateAuthOutput, error) {
	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		return nil, err
	}
	client := cognitoidentityprovider.NewFromConfig(cfg)

	return client.InitiateAuth(ctx, &cognitoidentityprovider.InitiateAuthInput{
		AuthFlow: types.AuthFlowTypeUserPasswordAuth,
		ClientId: aws.String(clientID),
		AuthParameters: map[string]string{
			"USERNAME": username,
			"PASSWORD": password,
		},
	})
}
```

## Implementation Patterns

- **API Gateway JWT authorizer + User Pool**: the simplest, most common serverless pattern — API Gateway validates the Cognito-issued JWT natively before invoking the backend Lambda, so no custom validation code is needed in the Go handler at all.
- **Pre-token-generation Lambda trigger for custom claims**: inject application-specific claims (e.g. tenant ID, role) into the JWT at issuance time, so downstream services can authorize based on token content without an extra database lookup per request.
- **Identity Pools for direct-to-AWS mobile access**: let an authenticated mobile app user upload directly to an S3 prefix scoped to their user ID via temporary IAM credentials from an Identity Pool, bypassing the backend entirely for simple, high-bandwidth operations.
- **Custom UI with the Cognito API directly**: for full control over branding/UX, call Cognito's `InitiateAuth`/`SignUp`/`ConfirmSignUp` APIs directly from your own frontend/backend instead of using the Hosted UI.

## Pros & Cons

**Pros**
- Removes the substantial security burden of building your own password storage/hashing, MFA, and social login integrations correctly.
- Standard JWT output integrates cleanly with API Gateway authorizers, ALB authentication actions, and any JWT-aware middleware.
- Identity Pools enable secure, backend-free direct-to-AWS access patterns for mobile/web clients when appropriate.

**Cons**
- Less flexible/customizable than a bespoke auth system or dedicated identity providers (Auth0, Okta) for complex enterprise identity requirements — some advanced SAML/OIDC federation scenarios are more painful in Cognito than purpose-built IDaaS products.
- The User Pool vs Identity Pool distinction is a common source of confusion/misconfiguration for teams new to Cognito.
- Hosted UI customization has real limits; teams needing pixel-perfect branded auth flows often end up building a custom UI against the Cognito API anyway, losing some of the "batteries included" convenience.
- Historically has had rougher edges/less mature tooling compared to some third-party auth providers, a fair point to acknowledge if directly asked to compare.

## How It Wires With Other Services

```mermaid
flowchart LR
    Client --> CognitoHostedUI[Cognito Hosted UI / API]
    CognitoHostedUI --> UserPool[Cognito User Pool]
    UserPool -- JWT --> APIGW[API Gateway JWT Authorizer]
    APIGW --> Lambda
    UserPool -- Lambda trigger --> CustomLambda[Pre-token-generation Lambda]
    UserPool --> IdentityPool[Cognito Identity Pool]
    IdentityPool -- temporary IAM creds --> S3[(S3 - user-scoped prefix)]
```

- Most commonly paired with API Gateway's native JWT authorizer, validating tokens before Lambda is ever invoked.
- Identity Pools bridge authenticated Cognito identities to temporary IAM credentials, enabling direct client-to-AWS-service access patterns.
- Lambda triggers extend the auth flow with custom business logic (validation, custom claims, post-signup automation) at specific lifecycle points.

## Interview Q&A

**Q: What's the difference between a Cognito User Pool and an Identity Pool, and why do people confuse them?**
A: A User Pool is the actual user directory and authentication service — it handles sign-up/sign-in and issues JWTs proving "this is user X, authenticated." An Identity Pool takes an already-authenticated identity (from a User Pool, or a third-party IdP, or even unauthenticated guest access) and exchanges it for **temporary AWS IAM credentials**, letting that user call AWS services directly. People confuse them because both are "Cognito" and both are part of a typical auth flow, but one proves identity while the other grants AWS resource access — you often use both together (User Pool for auth, Identity Pool for subsequent direct AWS access) but they solve genuinely different problems.

**Q: How would you validate a Cognito-issued JWT in a Go API that isn't behind API Gateway (e.g. behind a plain ALB)?**
A: Fetch and cache Cognito's public JWKS (JSON Web Key Set) from its well-known endpoint (`https://cognito-idp.<region>.amazonaws.com/<userPoolId>/.well-known/jwks.json`), then use a JWT library to parse the incoming token, verify its signature against the matching key (by `kid` header), and validate standard claims (expiration, issuer matches the User Pool, audience matches your app client ID). This is exactly what API Gateway's built-in JWT authorizer does for you automatically — implementing it manually is only necessary when you're not using API Gateway.

**Q: How would you add a custom claim (e.g. tenant ID) to every JWT Cognito issues for a multi-tenant application?**
A: Configure a **pre-token-generation Lambda trigger** on the User Pool — Cognito invokes this Lambda just before issuing tokens, and the Lambda can add custom claims (looked up from your own database based on the user) to the token's claims override. Downstream services can then read the tenant ID directly from the validated JWT without an extra database lookup on every request.

**Q: A mobile app needs to let authenticated users upload photos directly to S3 without routing the file through your backend API — how would Cognito help?**
A: Use a Cognito Identity Pool linked to the User Pool — after the user authenticates and gets a JWT from the User Pool, exchange it via the Identity Pool for temporary IAM credentials scoped (via an IAM role with policy conditions using `cognito-identity.amazonaws.com:sub`) to only that user's specific S3 prefix. The mobile app then uses those temporary credentials to call S3 directly, bypassing your backend entirely for the upload while still being properly authenticated and authorized per-user.

**Q: When would you choose a third-party identity provider (Auth0, Okta) over Cognito?**
A: When you need more sophisticated enterprise identity federation (complex multi-IdP SAML/OIDC scenarios), more mature/flexible customization of the auth UX, or organizational requirements around a specific compliance certification/vendor relationship that a third-party IDaaS already satisfies. Cognito is usually the right default when you're already AWS-native, want tight integration with API Gateway/IAM, and don't have unusually complex identity federation requirements — the trade-off is largely "AWS-native simplicity and cost" vs "third-party maturity and flexibility."
