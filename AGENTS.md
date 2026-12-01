# AGENTS.md — Artemis Edge ACM Demo

> Orientation file — not procedure. All procedure lives in the skills below.

---

## What This Project Is

**Artemis Edge ACM Demo** (Helm chart `artemis-edge-acm-demo` v0.3.0, AMQ Broker 7.14.1).
A Field-Sourced Content Helm chart for the Red Hat Demo Platform (RHDP) that demonstrates
federated AMQ Broker messaging across RHACM-managed Single Node OpenShift (SNO) edge clusters.
(`ROADMAP.md:7–11`)

The chart is consumed by AgnosticD workload `ocp4_workload_field_content` and rendered by
ArgoCD. It operates in two modes:

- **Mode 1 — single-hub:** 1 ACM hub cluster on GCP, broker + edge policies + Keycloak + Showroom
- **Mode 2 — multi-hub:** 1 Global Hub (Tier 0) + 3 regional ACM hubs (Tier 1) on GCP;
  fleet-gitops pushes AMQ to student SNOs in Module 2

The repo root is the chart root. All cluster state flows through `helm template` rendered by
ArgoCD (constitution rule 11). No `oc apply` or `kubectl apply` outside git is permitted.

The authoritative governance document is `.specify/memory/constitution.md` (19 rules).
**Read it before any infrastructure operation.**

---

## Where to Start

> **Setting up your AI assistant?** See [`docs/agent-harness-quickstart.md`](docs/agent-harness-quickstart.md)
> for Claude Code, Cursor, Copilot, and Windsurf configuration.

Before doing anything, run the read-only environment check:

```bash
./bootstrap.sh --check-only
```

This validates prerequisites and GCP quota without installing or deploying.
(`bootstrap.sh:1`; `onboard.yml` is the manifest it reads)

Then orient with these files, in order:

| File | Purpose |
|------|---------|
| `.specify/memory/constitution.md` | 19 governance rules — safety constraints, secrets hygiene, pre-flight requirements |
| `ROADMAP.md` | Deployment topology, known bugs B1–B7, next steps |
| `VERIFY.md` | Evidence ladder status for spec 001 (sandbox `26j7t`) |
| `specs/001-mode2-gcp-deploy/spec.md` | Desired state, risk table, rollback |
| `specs/001-mode2-gcp-deploy/plan.md` | Mechanism table, deploy order, rung commands |
| `specs/001-mode2-gcp-deploy/tasks.md` | Per-task commands and rung-1 checks |

---

## Skill Index

Skills live at `.claude/skills/`. Load a skill before starting the work it covers.

### `.claude/skills/agnosticd/`
**name:** `agnosticd`

Provision and destroy Artemis Edge ACM Demo OpenShift clusters on GCP via AgnosticD v2
(agd CLI). Use for Mode 1 (single-hub, 1 cluster) and Mode 2 (multi-hub, 4 tiers:
global → east → central → west). Covers pre-flight checks, deploy, post-provision
finalization, teardown, and stale-bastion recovery. Load this skill before any
`agd provision` or `agd destroy` operation.

Scripts (symlinks to repo originals):
`scripts/deploy.sh`, `scripts/teardown.sh`, `scripts/post-provision-multihub.sh`,
`scripts/import-managed-hubs.sh`, `scripts/prime-field-content.sh`,
`scripts/generate-secrets.sh`, `scripts/generate-tls.sh`, `scripts/validate-gcp-key.py`,
`scripts/start.sh`, `scripts/stop.sh`, `bootstrap.sh`

---

### `.claude/skills/agnosticd-deploy-test/`
**name:** `agnosticd-deploy-test`

Collect and record PLAYBOOK-infra evidence after a live Artemis Edge ACM Demo deployment.
Use after all clusters are provisioned and finalized. Covers rung 3 (reconcile), rung 4
(security), rung 5 (functional validation), and rung 6 (teardown evidence). Updates
`VERIFY.md` after each rung. Load this skill when asked to validate a deployment, capture
evidence, or close rungs in `VERIFY.md`.

Scripts: `scripts/collect-evidence.sh`, `scripts/collect-teardown-evidence.sh`,
`scripts/validate-deployment.sh`

---

### `.claude/skills/static-validation/`
**name:** `static-validation`

Run offline (rung 1) correctness checks on the Artemis Edge ACM Demo Helm chart and shell
scripts without touching a cluster. Use before any PR, before any `agd provision`, and after
any change to `templates/`, `values*.yaml`, `Chart.yaml`, `scripts/`, or `agnosticd/`.
Covers helm lint, helm template (3 overlays), negative checks, shellcheck, yamllint, and
Repo Governor acceptance-criteria authoring.

Scripts: `.github/workflows/helm-validate.yaml` (symlinked; CI runs this automatically on
every PR touching chart files)

---

### `.claude/skills/field-sourced-content/`
**name:** `field-sourced-content`

Understand and modify the Artemis Edge ACM Demo Helm chart as an RHDP field-sourced content
workload. Use when editing `templates/`, `values*.yaml`, `fleet-gitops/`, or ArgoCD wiring;
when debugging ArgoCD sync failures; or when adding a new spoke site. Covers the four
delivery mechanisms, the field-content ArgoCD Application, fleet-gitops push/pull pattern,
and mode-aware template authoring.

Scripts: `scripts/prime-field-content.sh`, `scripts/save-deployment-info.sh`,
`scripts/deploy-spokes.sh`, `scripts/destroy-spokes.sh`,
`scripts/patch-argocd-health-check.sh`

---

### `.claude/skills/onboard/`
**name:** `onboard`

Set up the Artemis Edge ACM Demo development or production environment using `bootstrap.sh`
and `onboard.yml`. Use when preparing a machine for the first time, diagnosing a broken
setup, updating `onboard.yml` after setup changes, or running the PLAYBOOK-infra
repeatability check. Covers dev mode (adds shellcheck and yamllint), prod mode (full deploy),
check-only validation, and the two-cycle repeatability check defined in
`specs/001-mode2-gcp-deploy/tasks.md` Task 12.2.

Scripts: `bootstrap.sh`, `scripts/patch-agnosticd-pre-infra.sh`,
`scripts/validate-deployment.sh`

---

## Approval-Gated Paths

The following operations affect real infrastructure, secrets, or shared state.
**Do not run them without explicit human approval for each invocation.**

| Operation | Why gated | Skill with procedure |
|-----------|-----------|----------------------|
| `./scripts/deploy.sh` / `agd provision` | Creates live GCP clusters (~$35/hr) | `agnosticd` |
| `./scripts/deploy.sh --destroy` / `agd destroy` | Destroys clusters; hard to reverse | `agnosticd` |
| `./scripts/teardown.sh` | Destroys all tiers | `agnosticd` |
| `./scripts/deploy-spokes.sh` | Creates student SNO clusters via ACM | `field-sourced-content` |
| `./scripts/destroy-spokes.sh` | Destroys student SNO clusters | `field-sourced-content` |
| `./scripts/generate-secrets.sh` | Writes secrets YAML outside repo | `agnosticd` |
| `./scripts/generate-tls.sh` | Generates TLS keystores | `agnosticd` |
| Reading `agnosticd-v2-secrets/` | Contains GCP keys and pull secrets | Never in AI context (constitution rule 16) |
| `git push` / opening a PR | Visible to others; shared state | Human only |
| `helm upgrade` / `oc apply` outside git | Violates git-as-truth (constitution rule 1) | Not permitted |

Constitution rule 16: the AI never holds cluster credentials, GCP keys, pull secrets,
or Keycloak secrets. Those flow through `generate-secrets.sh`, `agnosticd-v2-secrets/`,
and the human's shell.

---

## Maintainer Rules

### Governance — Repo Governor (`CONTRIBUTING.md:83–96`)

- All work must be tracked by a GitHub issue with the `authorized` label
- Discoveries (bugs, refactors, improvements found during work) are **recorded only** —
  not acted on without separate authorization
- When acceptance criteria are met, **stop** — do not continue with additional changes
- Acceptance criteria go in `.repo-governor/acceptance/<issue-number>.json`
  (100+ examples exist; see `static-validation` skill for the format)

> **Drift note:** `CONTRIBUTING.md:95–96` documents the completion check as
> `python3 ".cursor/skills/repo-governor/engine/completion.py" <issue-number>`.
> That path is absent (`.cursor/` is gitignored). Use Repo Governor documentation
> directly until this is resolved. See Known Drift below.

### Contribution Flow (`CONTRIBUTING.md:28–35`)

1. Fork and clone; create a branch with a conventional prefix:
   `feat/`, `fix/`, `docs/`, `refactor/`, `chore/`
2. Run checks locally before pushing:
   ```bash
   shellcheck scripts/*.sh bootstrap.sh
   yamllint -d relaxed agnosticd/ onboard.yml
   helm template . --values values.yaml > /dev/null
   ./bootstrap.sh --check-only
   ```
3. One issue, one PR; link the issue number in the PR description
4. Request review; address feedback before merge

### Code Standards (`CONTRIBUTING.md:39–62`)

- **Shell:** `set -euo pipefail` at top of every script; quoted variables `"${VAR}"`;
  `[[ ]]` not `[ ]`
- **YAML/Ansible:** FQCN for all modules (`ansible.builtin.debug`); every task has
  a `name:` field; YAML block notation, not inline `key=value`
- **Helm:** `helm template . --values values.yaml` must render cleanly; use
  `.Values` references consistently

### Pre-Flight Before Provision (constitution rule 17; `plan.md` §Pre-flight)

Before any `agd provision`:
1. Pull secret is valid JSON with `auths` key (not a placeholder)
2. GCP key PEM integrity: `python3 scripts/validate-gcp-key.py <key.json>`
3. `gcloud auth list` shows an active account
4. `./bootstrap.sh --check-only` exits 0

### Teardown Is Part of Done (constitution rule 6)

Whatever a spec creates, it must be able to remove. Rung 6 (teardown evidence)
in `VERIFY.md` must be ticked before a spec is closed.

### No Secrets in Git (constitution rule 4)

Secrets flow through `scripts/generate-secrets.sh`, `scripts/generate-tls.sh`,
and `agnosticd-v2-secrets/` (outside the repo). Never in `values*.yaml`,
`agnosticd/gcp/vars*.yml`, or any committed file.

### Record What Breaks (constitution rule 18)

When a deploy fails, document the root cause in `ROADMAP.md`, update the
spec/plan/tasks with the fix, and add a pre-flight check so it cannot recur silently.

### onboard.yml Is the Setup Source of Truth (constitution rule 8)

Any change to setup must update `onboard.yml` in the same PR.
No step lives only in a person's head or a script outside the manifest.

---

## Known Drift

These items were flagged in Stage 1 and are stated here as cautions.
The authoritative source for each is named.

| Drift item | Authoritative source |
|-----------|----------------------|
| Constitution rule 19 says `agnosticd`, `agnosticd-deploy-test`, `static-validation`, `field-sourced-content`, `onboard` are installed at `~/.cursor/skills/`. They are not — they are in `.claude/skills/` on this machine. | `.specify/memory/constitution.md` rule 19 |
| `CONTRIBUTING.md:95–96` documents Repo Governor completion check as `python3 ".cursor/skills/repo-governor/engine/completion.py" <issue-number>`. The `.cursor/` directory is gitignored and absent. | `CONTRIBUTING.md:95–96`; `.gitignore:71` |
| Bug B6 (`ROADMAP.md`): AgnosticD vars set regional hubs to `us-east4`, `us-central1`, `us-west1`, but all 4 clusters in sandbox `26j7t` landed in `us-east1`. Which var the provisioner uses for `gcp_region` is unresolved. | `agnosticd/gcp/vars-multihub-regional.yml:47`; `VERIFY.md` §Rung 3 partial note |
| Rungs 3, 4, 5 in `VERIFY.md` are open (partial) for spec 001 / sandbox `26j7t`. Rung 3: MultiClusterHub still Pending; rung 4: human RBAC review outstanding; rung 5: validate 14/15 on Global Hub (no hub-01 broker there) and 15/16 on regional hubs (MultiClusterHub not Running). | `VERIFY.md` §Evidence ladder |
