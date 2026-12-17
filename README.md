# Quokka Clinic

> **Demo project. Fictional data only.**

A small multi-tenant SaaS for allied-health clinics (physio, podiatry, psychology), built on AWS and secured end to end. The app is deliberately simple. The portfolio is the platform and the security around it: threat model first, then a multi-account AWS organisation with guardrails, a pipeline with no stored credentials, tenant isolation enforced by tests, field-level encryption of clinical notes, detection and response, supply-chain controls, and an ISM / ISO 27001-mapped controls matrix generated from the platform itself.

Each stage is finished, documented and tagged, so any one part can be read on its own.

## Why this exists

Security engineering and architecture roles ask for hands-on experience from day one. My background is security GRC and customer assurance, so rather than claim that experience, I'm building it here, in public, against a full roadmap.

- **The whole plan is visible before the work is done.** Ten stages and six add-ons, each with what it proves. Stages marked done are done; the rest is the plan, and it shows how I think about the problem.
- **Progress is dated.** Every stage ends with a git tag, a write-up and decision records, so the history shows the pace as well as the result.
- **Built with AI, owned by me.** AI makes it much faster to learn and build. It doesn't replace judgement: which control matters, what to leave out, and why. I use AI as a pair programmer for code. Every design decision and write-up is mine, and I can explain any line of it.

If you've come here from a job application: this is a work in progress on purpose. It's evidence of how quickly I go from reading about something to building it properly.

<!-- TODO: replace with your own redrawn diagrams (docs/architecture/*.drawio.svg) once Stage 0 is done. -->

## Platform

```mermaid
flowchart TB
  subgraph ORG["AWS Organization (ap-southeast-2 only)"]
    MGMT["Management account<br/>Organizations, Identity Center, SCPs, billing"]
    subgraph SEC["Security OU"]
      TOOL["security-tooling<br/>GuardDuty, Security Hub, Config aggregator,<br/>Access Analyzer (delegated admin)"]
      LOG["log-archive<br/>Org CloudTrail, Config, Flow Logs<br/>S3 Object Lock"]
    end
    subgraph WL["Workloads OU"]
      DEV["quokka-dev"]
      PROD["quokka-prod"]
    end
  end
  GH["GitHub Actions<br/>OIDC, no stored keys"] -->|plan / apply roles| DEV
  GH -->|apply with approval| PROD
  DEV -. logs .-> LOG
  PROD -. logs .-> LOG
  DEV -. findings .-> TOOL
  PROD -. findings .-> TOOL
```

## Application

```mermaid
flowchart LR
  U["Clinic staff browser"] --> CF["CloudFront + WAF<br/>security headers"]
  U -. "OIDC sign-in, MFA" .-> COG["Cognito user pool<br/>groups = roles, tenant_id claim"]
  CF --> FE["S3 static site (OAC)"]
  CF --> API["API Gateway HTTP API<br/>JWT authorizer"]
  API --> L["Lambda (Python)<br/>tenant from token, role checks"]
  L --> DDB[("DynamoDB<br/>tenant-partitioned, CMK, PITR")]
  L --> KMS["KMS CMK<br/>data keys for notes,<br/>encryption context = tenant"]
  L --> DOCS[("S3 documents<br/>quarantine, malware scan, clean")]
  L --> AUD[("Audit log<br/>append-only")]
```

## Stages

| Stage | What | Status |
|---|---|---|
| 0 | Design before code: requirements, data classification, C4, threat model v1, ADRs | In progress |
| 1 | Landing zone: org, accounts, Identity Center, SCPs, org logging, GuardDuty, Security Hub | |
| 2 | Delivery pipeline: Terraform in GitHub Actions with OIDC, plan/apply split, policy as code | |
| 3 | The app, secure by design: auth, tenant isolation, authorisation, audit log | |
| 4 | Data protection: CMKs, field-level encryption, safe uploads, backups, tenant offboarding | |
| 5 | Edge and admin plane: CloudFront, WAF, TLS, no-bastion admin, break-glass | |
| 6 | Detect and respond: alert routing, detections, attack simulation, runbooks | |
| 7 | Supply chain: container image, scanning, SBOM, signing, deploy by digest | |
| 8 | Break it: test the app, posture scans, pentest-style report, architecture review v2 | |
| 9 | Compliance as code: controls mapped to the ISM and ISO 27001, generated evidence | |

### Add-ons (after Stage 3)

| Add-on | What |
|---|---|
| A | Run the app on hardened k3s on a Raspberry Pi, with image signature verification |
| B | AI feature ("summarise this note") with guardrails and an attack test suite |
| C | FHIR-style API with SMART-on-FHIR-like scopes |
| D | Resilience: backup restore drill, RTO/RPO, multi-region DR design |
| E | Self-hosted authentik as the workforce IdP for IAM Identity Center (SAML sign-in, SCIM provisioning) |
| F | De-identified analytics export (S3, Athena, Lake Formation) |

## Skills map

| Skill | Where to look |
|---|---|
| Multi-account AWS design, guardrails | `stage-1`, `infra/org`, ADR 0002–0004 |
| Workload identity, no long-lived keys | `stage-2`, OIDC trust policies |
| Infrastructure as code, policy as code | `stage-2`, `.github/workflows/terraform.yml` |
| Threat modelling | `stage-0` (v1) and `stage-8` (v2), `docs/threat-model/` |
| Secure application design, tenant isolation | `stage-3`, `app/tests/security/` |
| Encryption and key management | `stage-4`, ADR on per-tenant keys |
| Network and edge security | `stage-5` |
| Detection and incident response | `stage-6`, `docs/runbooks/` |
| Software supply chain | `stage-7` |
| Security testing | `stage-8` report |
| ISM / ISO 27001 / IRAP method | `stage-9`, `docs/compliance/` |

## Repo layout

```
docs/        architecture, threat model, ADRs, runbooks, stage write-ups, compliance output
infra/       Terraform: bootstrap, org, security, log-archive, workload, envs/{dev,prod}, modules
app/         the API and its tests (including tests/security/)
compliance/  controls catalogue and evidence collector (Stage 9)
attacks/     attack simulation and testing configs (Stages 6 and 8)
```

## Notes

- All data is fictional (generated with Faker). Region is Sydney (`ap-southeast-2`) only.
- Licence: MIT.
