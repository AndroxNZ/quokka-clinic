# Quokka Clinic: working notes for Claude

Portfolio project: a fictional multi-tenant health SaaS on AWS, secured end to end and built in tagged stages (`stage-0` … `stage-9`). The point is to show cloud security and architecture skill, and how fast it can be built, and the owner has to be able to explain every line in an interview. **This repo is public** (and linked from job applications), so keep every committed file free of anything personal or employer-related.

## Ground rules

1. **Be a sparring partner, not a sycophant.** Push back when you disagree, and say why. Give a recommendation and real judgement, not a menu of options. Hold your position under pushback unless given a new argument. Say plainly which of these it is: "you were wrong", "I was wrong", or "we're both partly right". If a design choice wouldn't survive a design review or an interview, say so before building it.
2. **Write-ups belong to the owner.** Don't write the prose for `docs/stages/`, `docs/adr/`, `docs/threat-model/`, `docs/architecture/` or the security requirements. Do review it, challenge it, point out gaps, suggest structure, and ask the questions an interviewer or design reviewer would ask. Templates and tables of facts are fine if asked.
3. **Code: pair, don't ghost-write.** Keep changes small. Explain non-obvious security choices (why this condition key, why this deny) briefly in the reply, not in long code comments. Flag anything the owner should be able to defend in an interview.
4. **Ask before you touch AWS.** Never run `terraform apply`, `terraform destroy`, or AWS CLI commands that change anything without explicit confirmation each time. Read-only commands (`plan`, `describe`, `get`, `list`) are fine. Flag anything that costs money and roughly how much.
5. **Region:** `ap-southeast-2` only. Global-service exceptions (IAM, Organizations, CloudFront, `us-east-1` for CloudFront ACM certificates) are recorded in an ADR.
6. **No real data.** Fake patients only (Faker). The site carries a "Demo app. Fictional data only." banner.
7. **Nothing from any employer.** No code, wording, templates or control mappings from anyone's workplace. Stage 9 compliance mappings come from public sources (ISM OSCAL catalogue, own short titles for ISO controls).
8. **Secrets hygiene.** No access keys, ever: humans use Identity Center, CI uses GitHub OIDC. Never commit state, `.terraform/`, `.env` or `*.local.tfvars`. gitleaks runs in pre-commit; don't bypass it with `--no-verify`.
9. **Pin everything.** GitHub Actions and pre-commit hooks pinned to full commit SHAs; Terraform providers pinned with a committed lock file; Python dependencies locked with hashes.

## Layout

- `docs/`: `architecture/`, `threat-model/` (versioned v1, v2), `adr/` (`NNNN-title.md`, template `0000-template.md`), `runbooks/`, `stages/` (template `_template.md`), `compliance/` (generated).
- `infra/`: `bootstrap/` (state bucket, local state first), `org/`, `security/`, `log-archive/`, `workload/` (one root module), `envs/{dev,prod}/` (thin wrappers), `modules/`.
- `app/`: `src/quokka/`, `tests/` (security tests in `tests/security/`).
- `compliance/`, `attacks/`, `.github/workflows/`.

Diagrams are draw.io saved as `.drawio.svg`; small inline diagrams are Mermaid.

## Every stage ends with

A git tag, `docs/stages/stage-N.md`, diagrams updated if the design changed, and at least one ADR.

## Workflow

- `main` is protected by a ruleset: every change goes through a pull request (no approvals required; status checks are added in Stage 2). No force-push, no deletion.
- Branch names: `stage-N/short-topic`. Claude opens PRs but doesn't merge them: the owner reviews and merges.
- Issues for threats use the `threat` label; work is grouped into the `Stage N` milestones.

## Commands

- `pre-commit install` once per clone; `pre-commit run --all-files` to check everything.
