# Threat model v1

- **Diagram:** [dfd.drawio.svg](dfd.drawio.svg)
- **Method:** STRIDE per element, plus a LINDDUN privacy pass.
- **Element IDs:** external entities `E1…`, processes `P1…`, data stores `DS1…`, flows `F1…`, trust boundaries `TB1…`. The STRIDE table refers to these IDs.

## Trust boundaries

| ID | Boundary |
|---|---|
| TB1 | Internet ↔ CloudFront |
| TB2 | CloudFront ↔ API |
| TB3 | API ↔ Lambda |
| TB4 | Lambda ↔ data stores |
| TB5 | Tenant ↔ tenant |
| TB6 | Staff ↔ platform operator |
| TB7 | GitHub ↔ AWS |

## STRIDE

<!-- Walk each boundary crossing. Aim for 20–30 threats. Turn the top 8–10 into issues labelled `threat` with testable acceptance criteria, in the Stage 0 milestone. -->

| ID | Element or flow | STRIDE | Threat | Likelihood | Impact | Rating | Response | Issue |
|---|---|---|---|---|---|---|---|---|
| T-01 | | | | | | | | |

## LINDDUN privacy pass

| Threat type | Where | Notes |
|---|---|---|
| Linkability | Appointments | |
| Identifiability | Logs | |
| Unawareness | Note access | |

## Accepted risks

<!-- Anything rated but deliberately not mitigated, and why. -->
