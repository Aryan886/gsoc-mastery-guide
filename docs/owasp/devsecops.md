# 8 · DevSecOps & infrastructure

An OWASP project is expected to *practise* security, not only teach it. Nest's CI is a good textbook of a modern secure delivery pipeline. Learn what each gate does and why, so you can fix failures yourself and propose improvements credibly.

## The pipeline (`.github/workflows/`)
```mermaid
flowchart LR
    PR[Pull request] --> CC[check-contribution<br/>assigned issue, issue reference,<br/>sign-off, signature]
    PR --> CHK[run-code-checks<br/>ruff, eslint, prettier, cspell,<br/>pre-commit, markdown/yaml lint]
    PR --> T[run-backend-tests / run-frontend-tests /<br/>run-e2e-tests / run-infrastructure-tests / fuzz]
    PR --> SEC[CodeQL Python/JS/Actions ·<br/>dependency-review · dependency checks]
    PR --> BOTS[CodeRabbit + SonarQube review]
    T --> COV[coverage → Codecov]
    STG[ci-cd-staging<br/>nightly 02:00 UTC or manual] --> RUN
    PROD[ci-cd-production<br/>on published release] --> RUN
    subgraph RUN [run-ci-cd.yaml]
        direction LR
        A1[code checks] --> A2[code tests] --> A3[version resolution] --> A4[image build]
        A4 --> A5[Trivy image scan] --> A6[cosign sign + attest] --> A7[infrastructure bootstrap] --> A8[deploy]
        A8 --> A9[Lighthouse CI]
        A8 --> A10[ZAP baseline DAST]
    end
    SCORE[OpenSSF Scorecard<br/>push to main + weekly]
```
Staging is not deployed on every merge. It redeploys nightly from `main` (or on manual dispatch); production deploys when a GitHub release is published. Both reuse the same `run-ci-cd.yaml`, so the security gates run identically for both.
Workflow files include `ci.yaml`, `run-ci-cd.yaml`, `run-code-checks.yaml`, `run-code-tests.yaml`, `run-backend-tests.yaml`, `run-frontend-tests.yaml`, `run-e2e-tests.yaml`, `run-fuzz-tests.yaml`, `cluster-fuzz-lite.yaml`, `code-ql-*.yaml`, `dependency-review.yaml`, `run-dependency-checks.yaml`, `run-image-build.yaml`, `run-image-scan.yaml`, `run-image-sign.yaml`, `run-docksec-scan.yaml`, `run-zap-baseline-scan.yaml`, `run-lighthouse-ci.yaml`, `ossf-scorecard.yaml`, `run-infrastructure-*.yaml`, `ci-cd-staging.yaml`, `ci-cd-production.yaml`, `check-contribution.yaml`, `pr-labeler.yaml`.

## Gate by gate
| Gate | Theory | Local equivalent |
|---|---|---|
| Contribution check | process controls: provenance (signed commits), DCO (sign-off), work allocation (assignee) | configure signing; `git commit -s` |
| Lint/format/spell | consistency removes review noise | `make check` |
| Unit/e2e/infra tests | regression safety | `make test`, `make check-test` (required before review) |
| Fuzzing (ClusterFuzzLite, REST/GraphQL fuzz) | find crashes on malformed input | `make test-backend-fuzz` |
| CodeQL (SAST) | data-flow analysis for injection etc. | — (CI) |
| Semgrep (SAST) | pattern rules | `make security-sast-scan` |
| osv-scanner / dependency review (SCA) | known CVEs in dependencies | `make security-dependency-scan` |
| Trivy (image, config, licences) | CVEs in images; misconfig; licence compliance | `make security-image-scan`, `make security-repository-scan`, `make compliance-check` |
| Hadolint, DockSec | Dockerfile best practices | `make security-docksec-scan` |
| ZAP baseline (DAST) | passive scan of the running app (headers, cookies, info leaks) | `make security-dast-scan` |
| cosign signing + attestations | supply-chain integrity: prove which pipeline built which image | — |
| OpenSSF Scorecard | repo security posture (branch protection, pinned actions, token permissions) | — |
| Lighthouse CI | performance/accessibility budgets | — |

## Secure CI patterns worth knowing (and spotting)
- **Pin actions by commit SHA**, not tag (Nest does: `uses: arkid15r/check-contribution-action@<sha> # v0.1.11`).
- **Least-privilege tokens**: top-level `permissions: {}` and per-job grants (`contents: read`, `pull-requests: write`).
- **`pull_request_target` safety**: it runs with base-repo secrets, so it must never check out and execute PR code. Nest's contribution check only reads PR metadata.
- **Hashed dependency locks** (`make compile-requirements`) so builds can't silently pull different code.
- **Separate staging and production**: staging rebuilds nightly from `main`, and production is promoted by publishing a release.

## Infrastructure (`infrastructure/`, OpenTofu on AWS)
OpenTofu is the open-source Terraform fork: declarative infrastructure-as-code, with **state** (stored remotely in an S3 backend, set up once in `infrastructure/state`), **plan → apply**, modules and variables. Nest's layout: `bootstrap/`, `state/`, `modules/`, `live/` (environment root with `*.tfvars.example`/`*.tfbackend.example` for staging and production), `tests/`.

| Module | AWS building blocks | Purpose |
|---|---|---|
| `networking` | VPC, subnets, route tables, NAT gateway, NACLs, flow logs | private network |
| `security` | security groups + rules | who can talk to whom |
| `alb` | load balancer, listeners, target groups, rules, access-log bucket | HTTPS entry point |
| `service`, `tasks` | ECS clusters, capacity providers, task definitions, service, EventBridge rule/target | run backend/frontend containers; scheduled tasks (sync jobs) |
| `database` | RDS `aws_db_instance` (PostgreSQL) | primary data |
| `cache` | ElastiCache replication group | Redis |
| `storage` | S3 buckets (versioning, encryption, public-access block, lifecycle) | static/media/data dumps |
| `ecr-cache` | ECR repositories + lifecycle | images |
| `kms` | KMS key + alias | encryption keys |
| `secrets`, `parameters` | Secrets Manager, SSM Parameter Store | app configuration and secrets |

Theory to own: VPC public vs private subnets; security groups (stateful) vs NACLs (stateless); IAM roles for tasks (least privilege); encryption at rest (KMS) and in transit (TLS at the ALB); why secrets go to Secrets Manager/SSM and are injected into tasks; how scheduled ECS tasks replace cron for management commands.

## Check yourself
- [ ] A PR adds `uses: some/action@v2`. What would you ask the author to change and why?
- [ ] ZAP baseline flags "Cookie without SameSite". Where in Django settings would you fix it, and what value would you choose?
- [ ] Draw the network path from a browser to PostgreSQL in Nest's AWS layout, naming every security control on the way.
