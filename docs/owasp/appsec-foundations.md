# 1 · AppSec from first principles

OWASP is a security foundation. Even on a "web app" project like Nest, mentors expect contributors to think like application-security engineers. This chapter gives you the mental models; the OWASP Cheat Sheet Series (cheatsheetseries.owasp.org) gives you the details.

## The core model: trust boundaries
Every vulnerability is **untrusted data crossing a trust boundary and being treated as trusted**. Boundaries in Nest: browser → Next.js server → Django API; Django → PostgreSQL; Django → GitHub/Slack/OpenAI/Algolia; Slack → NestBot webhook; user text → LLM prompt.

For each boundary ask:
1. **Who** can send data here? (anyone on the internet, logged-in users, staff, GitHub, Slack)
2. **What** is the data used for? (SQL, HTML, shell, URL fetch, prompt, file path)
3. **What** stops it being misused? (validation, encoding, parameterisation, authorisation, signature check)

## CIA, and what attackers want
- **Confidentiality** — data only to those allowed (API keys, emails, unpublished board info).
- **Integrity** — data only changed by those allowed (votes, certificates, mentorship records).
- **Availability** — the service stays up (rate limits, query depth limits, timeouts).

## Threat modelling with STRIDE
| Threat | Violates | Example in Nest | Typical control |
|---|---|---|---|
| **S**poofing | authentication | forged Slack request to NestBot | verify Slack request signatures |
| **T**ampering | integrity | editing another user's mentorship module via GraphQL mutation | object-level authorisation |
| **R**epudiation | accountability | no record of who changed board candidate data | audit logging |
| **I**nformation disclosure | confidentiality | GraphQL introspection exposing internal fields; leaking API keys in logs | disable introspection, field-level permissions, secret scrubbing |
| **D**enial of service | availability | deeply nested GraphQL query | depth limits, pagination caps (`normalize_limit`) |
| **E**levation of privilege | authorisation | regular user calling a staff-only mutation | permission classes, deny by default |

Threat-model any feature you propose in a GSoC proposal: draw the data flow, mark the boundaries, list STRIDE threats, list controls. (OWASP has dedicated projects for this: Threat Dragon, pytm, Cornucopia.)

## OWASP Top 10:2025
| # | Category | First-principles idea | What to look for in code review |
|---|---|---|---|
| A01 | **Broken Access Control** (now includes SSRF) | the server must decide what *this* user may do to *this* object | missing permission checks on mutations/endpoints; IDs taken from input without ownership checks (IDOR); server-side fetches of user-supplied URLs |
| A02 | **Security Misconfiguration** | defaults are rarely safe | `DEBUG=True`, verbose errors, permissive CORS, introspection on, missing security headers |
| A03 | **Software Supply Chain Failures** | you run code you didn't write | unpinned dependencies, unreviewed GitHub Actions (Nest pins actions by commit SHA), unsigned images |
| A04 | **Cryptographic Failures** | secrets and sensitive data need real crypto | plaintext secrets, weak hashing for API keys/passwords, homemade crypto |
| A05 | **Injection** | data interpreted as code | SQL built with f-strings, `mark_safe`/`dangerouslySetInnerHTML` on user content, shell commands, prompt injection |
| A06 | **Insecure Design** | some flaws can't be fixed by better code | no rate limit on a costly AI endpoint; trust in client-side checks |
| A07 | **Authentication Failures** | prove identity robustly | session fixation, missing token expiry, OAuth `state` not checked |
| A08 | **Software or Data Integrity Failures** | verify what you deserialise/execute | pickle/YAML load of untrusted data, unsigned updates, CI that runs untrusted PR code with secrets (`pull_request_target` misuse) |
| A09 | **Security Logging & Alerting Failures** | you can't respond to what you can't see | no logs for auth failures/admin actions; secrets *in* logs |
| A10 | **Mishandling of Exceptional Conditions** | errors are attack surface | failing open, leaking stack traces, inconsistent state after exceptions |

## Web vulnerabilities you must be able to explain
- **XSS** (stored/reflected/DOM): attacker script runs in a victim's browser. Defence: contextual output encoding (React and Django templates escape by default — so look for the escapes being bypassed), Content-Security-Policy, sanitising Markdown → HTML.
- **CSRF**: see [HTTP chapter](../foundations/http-rest-graphql.md#cookies-cors-and-csrf-you-need-these-for-nest). Nest wraps `/graphql/` and `/idx/` in `csrf_protect`.
- **SQL injection**: use the ORM or parameterised queries; never interpolate.
- **SSRF**: the server fetches a URL the attacker controls → reaches internal services/cloud metadata. Nest fetches many external URLs (GitHub, owasp.org) — keep them allow-listed and never fetch arbitrary user input.
- **IDOR**: `/api/thing/123` returns thing 123 without checking ownership.
- **Open redirect**, **clickjacking**, **path traversal**, **mass assignment** (accepting fields the user shouldn't set).

## Authentication & authorisation patterns
- **OAuth 2.0 / OIDC**: delegated login (Nest: GitHub OAuth). Know the authorisation-code flow, `state` (CSRF for OAuth), PKCE, and that an access token is not an identity assertion (ID token is).
- **Sessions vs JWTs**: server sessions are revocable; JWTs are stateless and need short expiry + careful validation (algorithm, audience, issuer).
- **API keys**: high-entropy, stored **hashed**, scoped, revocable, rate-limited (Nest REST v0 uses API-key auth and `AuthRateThrottle`).
- **Authorisation**: deny by default; check at the object level; centralise checks (permission classes) rather than sprinkling `if user.is_staff`.

## Secrets management
No secrets in code or git history. Use environment variables/secret stores (Nest's settings read `SecretValue`s from the environment; infra uses AWS-managed secrets/parameters). Scan for leaks (Nest's CI runs secret/repository scanners — see [DevSecOps](devsecops.md)).

## Security of LLM features (Nest has them)
From the OWASP Top 10 for LLM Applications:

- **Prompt injection** (direct and indirect): content from Slack messages, GitHub issues or web pages can carry instructions. Treat retrieved text as data; never let it trigger privileged actions.
- **Sensitive information disclosure**: don't embed private data in a public RAG index.
- **Excessive agency**: give agents minimal tools/permissions.
- **Unbounded consumption**: rate-limit and cap tokens on AI endpoints; they cost money.
- **Improper output handling**: LLM output rendered as HTML/Markdown is untrusted input.

## Security testing types
| Type | What | Nest's CI |
|---|---|---|
| SAST | analyse source for bug patterns | CodeQL workflows (Python, JS/TS, Actions); Semgrep via `make security-sast-scan` |
| SCA / dependency | known-vulnerable dependencies | dependency-review workflow; osv-scanner via `make security-dependency-scan` |
| Secrets & misconfig scanning | leaked credentials, risky config | `make security-repository-scan` (Trivy config) |
| DAST | attack the running app | **ZAP baseline scan** (`.zapconfig`, `run-zap-baseline-scan.yaml`) |
| Container/IaC scanning | image CVEs, misconfigured Dockerfiles/Terraform | Trivy, Hadolint, DockSec |
| Fuzzing | random/malformed input | ClusterFuzzLite fuzz targets |
| Supply-chain posture | repo security practices | OpenSSF Scorecard |

## Check yourself
- [ ] Threat-model "a Slack command that answers questions with RAG over OWASP Slack messages" with STRIDE.
- [ ] Explain IDOR with a GraphQL mutation example and how to fix it in Strawberry.
- [ ] Why is `pull_request_target` dangerous, and why is Nest's contribution-check workflow (which uses it) safe? (Hint: what does it check out, and with which permissions?)
- [ ] Map each Top 10:2025 category to one concrete place in Nest where it could appear.
