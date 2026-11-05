# Security Review

Facts for a security reviewer assessing `palaestra.thrivetech.ai`. Every item
below is verifiable against published source, linked at the bottom.

## Service

| | |
|---|---|
| Type | Browser-based simulation. Single-page application plus JSON API. |
| Hosting | Cloudflare Workers. Static assets and API served from one Worker. |
| Domain | `palaestra.thrivetech.ai` |
| Data stores | Cloudflare D1 (SQLite), Cloudflare R2 (scenario files) |
| Commercial model | None. Nothing is sold. No payment processing exists. |

## Outbound network

"The worker" below means the Palaestra service itself, running on Cloudflare.
"The browser" means the user's machine, on the user's network.

| Who | Destination | When | Purpose |
|---|---|---|---|
| Browser | `www.linkedin.com` | LinkedIn sign-in only | OAuth consent, as a top-level page navigation |
| Browser | `github.com` | GitHub sign-in only, once GitHub sign-in is switched on | OAuth consent, as a top-level page navigation |
| Worker | `www.linkedin.com` | LinkedIn sign-in only | Exchanges the authorization code for an access token |
| Worker | `api.linkedin.com` | LinkedIn sign-in only | Reads the player's name and email address |
| Worker | `github.com` | GitHub sign-in only, once GitHub sign-in is switched on | Exchanges the authorization code for an access token |
| Worker | `api.github.com` | GitHub sign-in only, once GitHub sign-in is switched on | Reads the player's numeric id, name, and email addresses |
| Worker | `email.us-east-1.amazonaws.com` | Once player mail is switched on | Sends mail a player asked for, through AWS's email service |

The worker contacts no other host. The browser contacts no host other than
`palaestra.thrivetech.ai` and, during sign-in, the consent page of the provider
the player chose: `www.linkedin.com` or `github.com`.

There is no CDN, analytics, web font, advertising network, tracking pixel, or
error-reporting service. The only external strings in the built JavaScript are
the SVG XML namespace (`www.w3.org`) and two documentation URLs inside a
markdown library's error messages. None is fetched at runtime.

## Sign-in flow

Sign-in takes four hops.

| # | Who | Host contacted | Request |
|---|---|---|---|
| 1 | Browser | `palaestra.thrivetech.ai` | `GET https://palaestra.thrivetech.ai/api/auth/linkedin`, or `GET https://palaestra.thrivetech.ai/api/auth/github` |
| 2 | Browser | `www.linkedin.com` or `github.com` | Redirected to the provider's consent page, carrying the public client id and a random `state` |
| 3 | Browser | `palaestra.thrivetech.ai` | The provider redirects back: `GET https://palaestra.thrivetech.ai/api/auth/callback?code=…&state=…` from LinkedIn, or `GET https://palaestra.thrivetech.ai/api/auth/github/callback?code=…&state=…` from GitHub |
| 4 | Palaestra worker, on Cloudflare | `www.linkedin.com` and `api.linkedin.com`, or `github.com` and `api.github.com` | Over TLS. Exchanges `code` for an access token, then reads the profile. The token is discarded after these calls. The user's browser and network are not involved. |

The worker then writes the player record and sets one session cookie.

**The provider sends the browser back to `palaestra.thrivetech.ai` at hop 3.**
A filter that permits `palaestra.thrivetech.ai` generally but blocks
`https://palaestra.thrivetech.ai/api/auth/callback` or
`https://palaestra.thrivetech.ai/api/auth/github/callback` fails the sign-in
after the user has authenticated with the provider. The user then sees a block
page where a successful login should end, and reads it as a broken site.

**A network filter has to allow `palaestra.thrivetech.ai` and the consent host
of each provider a user may choose, all from the user's browser.** The consent
host is `www.linkedin.com` for LinkedIn and `github.com` for GitHub.

Hop 4 is made by the Palaestra worker running on Cloudflare. It never crosses
the user's network, so filtering there cannot affect it and no rule is needed
for `api.linkedin.com` or `api.github.com`.

## Authentication and session

| Property | Value |
|---|---|
| Providers | LinkedIn OpenID Connect, and GitHub OAuth once GitHub sign-in is on. No others. |
| Passwords | None exist. None is created, transmitted, stored, or recoverable. |
| Session token | HMAC-SHA256 over an internal player id, keyed by a server-side secret |
| Verified | Locally, by recomputing the signature. Not a bearer token for any third party. |
| Cookie flags | `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/` |
| Lifetime | 30 days |
| Revocation | Sign-out deletes the cookie immediately |

## Authorization

Administrative access is a comma-separated allowlist of player ids in the
deployment configuration, not a database column. It cannot be granted by
anything the running application does, only by a deployment.

Administrative endpoints fail closed: an unauthorized caller receives `404`,
indistinguishable from a route that does not exist. A missing or empty
allowlist grants nothing, including to the operator.

## Secrets

The deployment platform holds every secret, and no file in either repository
holds one. The secrets are `SESSION_SECRET` and `LINKEDIN_CLIENT_SECRET`, with
`GITHUB_CLIENT_SECRET` when GitHub sign-in is in use. Player mail adds the
AWS key pair `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

`LINKEDIN_CLIENT_ID` and `GITHUB_CLIENT_ID` are public by construction; each
travels in the address bar of its provider's sign-in.

## What executes in the browser

Static JavaScript, HTML and CSS served from the site's own origin. No plugin,
extension, or local agent is required or offered. No file is downloaded. No
file is uploaded. No user-supplied content is rendered to other users.

## Unauthenticated endpoints

All on `palaestra.thrivetech.ai`.

| Endpoint | Limits |
|---|---|
| `GET https://palaestra.thrivetech.ai/api/health` | None needed |
| `GET https://palaestra.thrivetech.ai/api/scenarios` | Read-only catalogue |
| `POST https://palaestra.thrivetech.ai/api/support` | Message ≤ 2000 chars, page ≤ 200 chars, attached trace ≤ 64 KB. Hard caps, enforced before any write. |
| `GET https://palaestra.thrivetech.ai/api/unsubscribe/:token` | Signed token |

Everything else requires a valid session and returns `403` without one.

## Logging

The application writes structured error logs to the platform console. It writes
no request log of its own.

Cloudflare Workers observability is enabled at full sampling. It records
request method, path, status, ray id, and timing, under Cloudflare's retention.

## Supply chain

Runtime dependencies are a small set of published npm packages: React, TanStack
Router and Query, Hono, Observable Plot, and a markdown renderer. Dependabot is
enabled. There is no vendored binary and no build-time network fetch beyond the
package registry.

## Verify

Copies of the running code:

- [`inspect/worker/auth.ts`](https://github.com/martymcenroe/Exedra/blob/main/inspect/worker/auth.ts): the sign-in flow
- [`inspect/worker/session.ts`](https://github.com/martymcenroe/Exedra/blob/main/inspect/worker/session.ts): session signing and verification
- [`inspect/worker/support.ts`](https://github.com/martymcenroe/Exedra/blob/main/inspect/worker/support.ts): the unauthenticated endpoint and its caps
- [`inspect/wrangler.jsonc`](https://github.com/martymcenroe/Exedra/blob/main/inspect/wrangler.jsonc): every binding the worker has, with each redacted value marked
- [SECURITY.md](https://github.com/martymcenroe/Exedra/blob/main/SECURITY.md)

## Contact

`support@palaestra.thrivetech.ai`

See also [Privacy Review](Privacy-Review).
