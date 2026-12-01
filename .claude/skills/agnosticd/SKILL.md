---
name: agnosticd
description: >
  Provision and destroy Artemis Edge ACM Demo OpenShift clusters on GCP via
  AgnosticD v2 (agd CLI). Use for Mode 1 (single-hub, 1 cluster) and Mode 2
  (multi-hub, 4 tiers: global → east → central → west). Covers pre-flight
  checks, deploy, post-provision finalization, teardown, and stale-bastion
  recovery. Load this skill before any agd provision or agd destroy operation.
compatibility: >
  Requires agd CLI (agnosticd-v2 clone with agd setup completed), oc, helm,
  gcloud authenticated, python3 ≥ 3.9, python3.12, podman, jq, keytool (Java
  21). GCP OpenEnv sandbox with 5-character ID required. Secrets outside repo.
metadata:
  chart-version: "0.3.0"
  amq-version: "7.14.1"
  ocp-version: "4.22"
  pinned-commit: fd27f2a67e90e38d37e5137d6a9740860cb66267
---

## Quick Diagnostics

Run before every session. Stop and reconcile if any check fails.

```bash
# 1. Confirm repo and chart version
grep '^version:' Chart.yaml          # expect: version: 0.3.0   (Chart.yaml:5)
grep '^appVersion:' Chart.yaml       # expect: appVersion: "7.14.1"  (Chart.yaml:6)

# 2. Constitution present
test -f .specify/memory/constitution.md && echo OK || echo MISSING

# 3. agd CLI reachable
AGD_ROOT="${HOME}/Development/agnosticd-v2"
test -x "${AGD_ROOT}/bin/agd" && echo "agd OK" || echo "MISSING — run bootstrap first"

# 4. gcloud authenticated
gcloud auth list --filter=status:ACTIVE --format='value(account)' | grep -q . \
  && echo "gcloud OK" || echo "NOT AUTHED"

# 5. Run environment check (safe, read-only)
./bootstrap.sh --check-only 2>&1 | tail -5
```

If `bootstrap.sh --check-only` fails, read the FAIL lines; they cite `onboard.yml`
validation entries. Fix prerequisites before proceeding.

---

## Constitution Rules That Apply

Read `.specify/memory/constitution.md` before any infrastructure operation.
Key rules for this skill:

- **Rule 4** — No secrets in git. Secrets flow through `scripts/generate-secrets.sh`
  and `agnosticd-v2-secrets/` (outside the repo).
- **Rule 15** — Global Hub (T0) must provision before any regional hub (T1).
- **Rule 16** — The AI never holds cluster credentials or GCP keys.
- **Rule 17** — Run pre-flight before every `agd provision`.
- **Rule 18** — When a deploy fails, document the root cause in `ROADMAP.md`.

---

## Pre-Flight Checks (run before every `agd provision`)

Defined in `specs/001-mode2-gcp-deploy/tasks.md` Task 0.1–0.3 and
`specs/001-mode2-gcp-deploy/plan.md` §Pre-flight checks.

```bash
# 1. Pull secret is populated and valid in BOTH secrets files  [Bugs B1, B5]
# agd loads secrets.yml after secrets-<account>.yml; a bad value in secrets.yml
# overrides the correct account file (Bug B5 — ROADMAP.md).
python3 -c "
import yaml, json, sys
for f in [
    '${HOME}/Development/agnosticd-v2-secrets/secrets-openenv-gcp.yml',
    '${HOME}/Development/agnosticd-v2-secrets/secrets.yml',
]:
    s = yaml.safe_load(open(f))
    ps_raw = str(s.get('ocp4_pull_secret', ''))
    try:
        ps = json.loads(ps_raw)
        assert 'auths' in ps and len(ps['auths']) > 0
        print(f'PASS {f}: {len(ps[\"auths\"])} registry entries')
    except Exception as e:
        print(f'FAIL {f}: {e}')
        sys.exit(1)
"

# 2. GCP key PEM integrity
python3 scripts/validate-gcp-key.py \
  ${HOME}/Development/agnosticd-v2-secrets/gcp-key-<SANDBOX>.json

# 3. gcloud authenticated
gcloud auth list --filter=status:ACTIVE --format='value(account)' | grep -q .

# 4. All bootstrap checks pass (prerequisite + quota)
./bootstrap.sh --check-only
```

---

## Mode 1 — Single-Hub Deploy

```bash
# Full interactive bootstrap + deploy
./bootstrap.sh --mode prod

# Or, if config.yml already exists:
./scripts/deploy.sh --guid <SANDBOX-5CHAR> --account openenv-gcp
```

`scripts/deploy.sh` reads `config.yml` for `agd_guid` and `mode` when not
passed via CLI (`deploy.sh:56–59`). Internally runs:
`agd provision -g <GUID> -c artemis-edge-gcp -a <ACCOUNT>` (`deploy.sh:8`).
Approx time: ~50 min.

---

## Mode 2 — Multi-Hub Deploy (4 Tiers)

### GUID composition rule — read this first

`scripts/deploy.sh:112–173` enforces:
- **Sandbox ID**: 5 lowercase alphanumeric chars (e.g. `abc12`)
- **AgnosticD GUID** = `{tier_token}-{sandbox}`: `global-abc12`, `east-abc12`, `cen-abc12`, `west-abc12`
- Central token is **`cen`**, not `central` — `central-abc12` = 65 chars, exceeds systemd hostname limit (`deploy.sh:112`)
- Always pass `--sandbox abc12`, never `--guid east-abc12`

### Sequential deploy (all 4 tiers, recommended)

```bash
./scripts/deploy.sh --mode multi-hub --tier all \
  --sandbox <SANDBOX> --account openenv-gcp
```

Calls `deploy.sh` recursively: `global → east → central → west` (`deploy.sh:129`).
On failure, prints the exact resume command for the failed tier (`deploy.sh:132–138`).
Total time: ~3 h 25 min.

T1 tiers (east/central/west) can run in **parallel terminals** after T0 (global)
is healthy (constitution rule 15; `plan.md` §Deploy order).

### Finalize after all 4 tiers

`--tier all` triggers `post-provision-multihub.sh` automatically when all
tiers succeed (`deploy.sh:476–496`). If running tiers manually:

```bash
./scripts/post-provision-multihub.sh --sandbox <SANDBOX>
```

Steps inside `post-provision-multihub.sh:1–185`:
1. Patches ClusterIssuer DNS zone on all 4 clusters (cert-manager workaround)
2. Adds `SkipDryRunOnMissingResource=true` to ArgoCD Applications
3. Runs `scripts/prime-field-content.sh` — applies Namespace/OperatorGroup/
   Subscription, waits for CRD APIs, retriggers ArgoCD sync  
   (see `prime-field-content.sh:1–28` for why a hard refresh alone is insufficient)
4. Patches ArgoCD health checks and ApplicationSet controller (issue #169)
5. Runs `scripts/import-managed-hubs.sh` — registers 3 regional hubs as
   ManagedClusters on the Global Hub

---

## Teardown

Defined in `specs/001-mode2-gcp-deploy/tasks.md` User Story 11; `spec.md` §Rollback.
Constitution rule 6: teardown is part of done. Capture evidence first (see
agnosticd-deploy-test skill).

```bash
# Mode 2 — destroy in reverse tier order
./scripts/deploy.sh --mode multi-hub --tier west    --sandbox <SANDBOX> --destroy
./scripts/deploy.sh --mode multi-hub --tier central --sandbox <SANDBOX> --destroy
./scripts/deploy.sh --mode multi-hub --tier east    --sandbox <SANDBOX> --destroy
./scripts/deploy.sh --mode multi-hub --tier global  --sandbox <SANDBOX> --destroy

# Mode 1
./scripts/deploy.sh --guid <GUID> --destroy
```

---

## Stale Bastion Recovery

When `agd provision` fails during `openshift-install`, the bastion retains
install artifacts without an `auth/` directory. Re-provision will skip
`openshift-install` and fail at `kubeadmin-password`. Source: `ROADMAP.md` Bug B3;
`specs/001/tasks.md` Task 0.3.

```bash
TIER=global   # global | east | cen | west
SANDBOX=abc12
GUID="${TIER}-${SANDBOX}"
OUTPUT_DIR="${AGD_OUTPUT_DIR:-${HOME}/Development/agnosticd-v2-output}"
SSH_KEY="${OUTPUT_DIR}/${GUID}/ssh_provision_${GUID}"
IP=$(grep Hostname \
  "${OUTPUT_DIR}/${GUID}/openshift-cluster_${GUID}_ssh_conf" | awk '{print $2}')

# Cluster dir: global→hub  east→hub-east  cen→hub-central  west→hub-west
CLUSTER_DIR=$(case $TIER in
  global) echo hub;; east) echo hub-east;;
  cen) echo hub-central;; west) echo hub-west;; esac)

ssh -o StrictHostKeyChecking=no -i "${SSH_KEY}" "gcp-user@${IP}" \
  "rm -rf /home/gcp-user/${CLUSTER_DIR}" && echo "Cleaned"
# Then re-run the failed tier's deploy.sh command.
```

---

## Failure Modes and Known Drift

See [references/failure-modes.md](references/failure-modes.md) for the full
failure-mode table (including Bugs B1–B7 from `ROADMAP.md`) and
[references/version-sync.md](references/version-sync.md) for version pins and
what must move together when a dependency changes.

---

## Validation Criteria

| Gate | Command | Locally reproducible? |
|------|---------|----------------------|
| Rung 1 static | `helm lint .` and `helm template test .` (3 overlays) exit 0 | Yes — CI also runs (`helm-validate.yaml`) |
| Rung 3 reconcile | All ArgoCD apps Synced/Healthy; 3 ManagedClusters JOINED+AVAILABLE | No — requires live clusters |
| Rung 5 functional | `./scripts/validate-deployment.sh --mode multi-hub` exits 0 | No — requires live clusters |
| Rung 6 teardown | `gcloud compute instances list --project=openenv-<SANDBOX>` → 0 | No — requires GCP access |

Evidence artifacts go to `docs/evidence/001-mode2-gcp-deploy/rung{1,3,4,5,6}/`
and are tracked in `VERIFY.md`. Use the **agnosticd-deploy-test** skill for
the evidence-collection commands.

---

## Related Skills

| Skill | Use for |
|-------|---------|
| `agnosticd-deploy-test` | Capturing rung 3/4/5/6 evidence after a live deploy |
| `static-validation` | Rung 1 offline checks before touching a cluster |
| `field-sourced-content` | Modifying Helm templates or chart delivery wiring |
| `onboard` | First-time setup (`bootstrap.sh`, `onboard.yml` correctness) |
