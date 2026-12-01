---
name: agnosticd-deploy-test
description: >
  Collect and record PLAYBOOK-infra evidence after a live Artemis Edge ACM Demo
  deployment. Use after all clusters are provisioned and finalized. Covers
  rung 3 (reconcile), rung 4 (security), rung 5 (functional validation), and
  rung 6 (teardown evidence). Updates VERIFY.md after each rung. Load this
  skill when asked to validate a deployment, capture evidence, or close rungs
  in VERIFY.md.
compatibility: >
  Requires live oc login to each cluster (or agd kubeconfigs in
  ~/Development/agnosticd-v2-output/), gcloud authenticated to the sandbox
  project, and all 4 Mode 2 tiers provisioned and finalized.
metadata:
  spec: "specs/001-mode2-gcp-deploy"
  evidence-root: "docs/evidence/001-mode2-gcp-deploy"
  pinned-commit: fd27f2a67e90e38d37e5137d6a9740860cb66267
---

## Quick Diagnostics

```bash
# 1. VERIFY.md present and matches current sandbox
head -5 VERIFY.md   # cluster/version line must match your sandbox

# 2. collect-evidence.sh resolves
test -x scripts/collect-evidence.sh && echo OK

# 3. gcloud authenticated
gcloud auth list --filter=status:ACTIVE --format='value(account)' | grep -q . && echo OK

# 4. oc can reach Global Hub
oc get clusterversion --no-headers 2>/dev/null | head -1 || echo "NOT LOGGED IN"
```

Evidence root for all artifacts: `docs/evidence/001-mode2-gcp-deploy/`
(created automatically by `scripts/collect-evidence.sh`).

---

## Rung 3 — Reconcile (after finalize)

Defined in `specs/001-mode2-gcp-deploy/tasks.md` User Story 8;
`specs/001-mode2-gcp-deploy/plan.md` §Rung 3.

### Automated capture (all clusters in one pass)

```bash
./scripts/collect-evidence.sh --sandbox <SANDBOX>
```

`collect-evidence.sh` uses kubeconfigs from
`${AGD_OUTPUT_DIR:-${HOME}/Development/agnosticd-v2-output}/{tier}-{sandbox}/`
when available, then falls back to `oc login` (`collect-evidence.sh:35–44`).

Artifacts written to `docs/evidence/001-mode2-gcp-deploy/rung3/`:
- `argocd-global.txt` — ApplicationSet and Application status on Global Hub
- `managedclusters.txt` — ManagedCluster JOINED/AVAILABLE status
- `globalhub-status.txt` — MulticlusterGlobalHub CR phase
- `argocd-{east,cen,west}.txt` — ArgoCD apps on each regional hub
- `acm-{east,cen,west}.txt` — MultiClusterHub CR on each regional hub
- `amq-{east,cen,west}.txt` — ActiveMQArtemis CR on each regional hub

### Pass criteria for rung 3

- All ArgoCD Applications: `Synced` / `Healthy` on all 4 clusters
- `multiclusterglobalhub` phase: `Running` on Global Hub
- ManagedClusters `east`, `cen`, `west`: `JOINED=True`, `AVAILABLE=True`
- `fleet-gitops` ApplicationSet generated `hub-config-*` Applications
- Drift check (re-capture after 10 min): diff is empty or timestamps-only

### Drift check

```bash
sleep 600
./scripts/collect-evidence.sh --sandbox <SANDBOX>
# diff will overwrite; compare with git diff docs/evidence/
git diff docs/evidence/001-mode2-gcp-deploy/rung3/
```

---

## Rung 4 — Security (after rung 3)

Defined in `specs/001-mode2-gcp-deploy/tasks.md` User Story 10;
`specs/001-mode2-gcp-deploy/plan.md` §Rung 4.

`collect-evidence.sh` captures rung 4 automatically alongside rung 3.
Artifacts in `docs/evidence/001-mode2-gcp-deploy/rung4/`:
- `rbac.log` — cluster-admin bindings on all 4 clusters
- `scc.log` — SCC annotation per pod on all 4 clusters

**Human review required** — VERIFY.md rung 4 checkbox stays open until a
human reviews the RBAC diff and confirms no unexpected `cluster-admin` bindings.

---

## Rung 5 — Functional (after rung 3)

Defined in `specs/001-mode2-gcp-deploy/tasks.md` User Story 9;
`specs/001-mode2-gcp-deploy/plan.md` §Rung 5.

```bash
mkdir -p docs/evidence/001-mode2-gcp-deploy/rung5
./scripts/validate-deployment.sh --mode multi-hub 2>&1 \
  | tee docs/evidence/001-mode2-gcp-deploy/rung5/validate.log
```

`validate-deployment.sh` auto-detects mode from `config.yml` when `--mode` is
omitted (`validate-deployment.sh:35–38`). Expected output: `All required checks passed`.

The script skips spoke-broker checks in Mode 2 because edge brokers run on SNO
clusters, not on hubs (`validate-deployment.sh:99–111`). Keycloak CSV detection
matches either `keycloak.*Succeeded` or `rhbk-operator.*Succeeded`
(`validate-deployment.sh:120`).

### Smoke tests (manual)

```bash
SANDBOX=abc12
BASE=".${SANDBOX}.gcp.redhatworkshops.io"

# Showroom on east hub (HTTP 200)
curl -sk -o /dev/null -w "%{http_code}" https://showroom.apps.hub-east${BASE}/

# ArgoCD on Global Hub (200 or 302)
curl -sk -o /dev/null -w "%{http_code}" \
  https://openshift-gitops-server-openshift-gitops.apps.hub${BASE}/

# AMQ console on each regional hub (200 each)
for hub in east cen west; do
  curl -sk -o /dev/null -w "%{http_code}" \
    https://artemis-hub-01-wconsj-0-svc-rte-artemis.apps.hub-${hub}${BASE}/
  echo " hub-${hub}"
done
```

Save all output to `docs/evidence/001-mode2-gcp-deploy/rung5/smoke-tests.log`.

---

## Rung 6 — Teardown Evidence

Defined in `specs/001-mode2-gcp-deploy/tasks.md` User Story 11;
`specs/001-mode2-gcp-deploy/plan.md` §Rung 6.

Capture **before** running teardown:

```bash
mkdir -p docs/evidence/001-mode2-gcp-deploy/rung6
./scripts/collect-teardown-evidence.sh
# Or manually:
gcloud compute instances list --project=openenv-<SANDBOX> \
  > docs/evidence/001-mode2-gcp-deploy/rung6/gcp-instances-before.txt
gcloud compute disks list --project=openenv-<SANDBOX> \
  > docs/evidence/001-mode2-gcp-deploy/rung6/gcp-disks-before.txt
```

After teardown (via **agnosticd** skill):

```bash
gcloud compute instances list --project=openenv-<SANDBOX> \
  > docs/evidence/001-mode2-gcp-deploy/rung6/gcp-instances-after.txt
gcloud compute disks list --project=openenv-<SANDBOX> \
  > docs/evidence/001-mode2-gcp-deploy/rung6/gcp-disks-after.txt
gcloud dns managed-zones list --project=openenv-<SANDBOX> \
  > docs/evidence/001-mode2-gcp-deploy/rung6/gcp-dns-after.txt
```

**Pass criteria:** `gcp-instances-after.txt` shows 0 cluster VMs, `gcp-disks-after.txt`
shows 0 orphaned disks. Zone `dns-zone-<SANDBOX>` may remain — it is sandbox
infrastructure, not chart-created (`VERIFY.md` rung 6 note).

---

## Updating VERIFY.md

After each rung passes, tick its checkbox in `VERIFY.md` and add the date and
any partial-status notes. `VERIFY.md` is the authoritative evidence tracker for
spec `001-mode2-gcp-deploy`. Do not tick a rung unless its artifacts exist in
`docs/evidence/001-mode2-gcp-deploy/rung{N}/`.

---

## Failure Modes

| Symptom | Cause | Response |
|---------|-------|----------|
| `collect-evidence.sh` can't connect to a cluster | Kubeconfig absent and `oc login` token expired | SSH to bastion and fetch the kubeconfig from `${AGD_OUTPUT_DIR}/{tier}-{sandbox}/` |
| `validate-deployment.sh` FAIL: `MultiClusterHub Running` | hypershift-addon lease delay post-provision (seen sandbox `26j7t`, `VERIFY.md` rung 3) | Wait 10–15 min and re-run; MultiClusterHub takes longer than other operators |
| `validate-deployment.sh` FAIL: `hub-01-broker pod Running` | Broker CR not Ready — `broker.properties` ConfigMap projection delay (seen sandbox `26j7t`) | Wait and re-run; if persists, check `oc describe activemqartemis -n artemis` |
| Smoke test curl returns `000` or `connection refused` | Route not yet created or DNS not propagated | Wait 2–5 min; check `oc get route -n artemis` on the target hub |
| ArgoCD app `OutOfSync` on second drift capture | Real drift (config changed outside git) | Investigate `argocd app diff`; if unintentional, `oc apply` from git is the fix (constitution rule 1) |

---

## Related Skills

| Skill | Use for |
|-------|---------|
| `agnosticd` | Provisioning and teardown (the operations this skill validates) |
| `static-validation` | Rung 1 offline checks before any cluster work |
| `onboard` | Repeatability check — running deploy/teardown twice and comparing evidence |
