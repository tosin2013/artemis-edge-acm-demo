---
name: field-sourced-content
description: >
  Understand and modify the Artemis Edge ACM Demo Helm chart as an RHDP
  field-sourced content workload. Use when editing templates/, values*.yaml,
  fleet-gitops/, or ArgoCD wiring; when debugging ArgoCD sync failures; or
  when adding a new spoke site. Covers the four delivery mechanisms, the
  field-content ArgoCD Application, fleet-gitops push/pull pattern, and
  mode-aware template authoring.
metadata:
  delivery-doc: "docs/delivery-mechanisms.md"
  chart-version: "0.3.0"
  argocd-workload: "ocp4_workload_field_content"
  pinned-commit: fd27f2a67e90e38d37e5137d6a9740860cb66267
---

## Quick Diagnostics

```bash
# 1. Chart version
grep '^version:' Chart.yaml         # expect: 0.3.0

# 2. Helm renders cleanly (all 3 overlays)
helm template test . --set global.clusterDomain=ci-test.example.com \
  --set global.clusterApiUrl=https://api.ci-test.example.com:6443 \
  > /dev/null && echo "Mode 1 OK"

helm template test . -f values-mode2-global.yaml \
  --set global.clusterDomain=ci-test.example.com \
  --set global.clusterApiUrl=https://api.ci-test.example.com:6443 \
  > /dev/null && echo "Mode 2 Global OK"

# 3. ArgoCD field-content wiring in vars
grep 'ocp4_workload_field_content_gitops_repo_url' \
  agnosticd/gcp/vars-multihub.yml    # expect: github.com/tosin2013/artemis-edge-acm-demo.git
```

---

## Four Delivery Mechanisms

Full reference: `docs/delivery-mechanisms.md`.

| # | Mechanism | Directory | Active In | Delivers To |
|---|-----------|-----------|-----------|-------------|
| 1 | **Helm Chart Templates** | `templates/` | Mode 1 + Mode 2 | Hub cluster (via ArgoCD) |
| 2 | **ACM ApplicationSet** | `acm/` | Reference only | — |
| 3 | **ZTP PolicyGenerator** | `ztp/` | Reference only | — |
| 4 | **Fleet GitOps** | `fleet-gitops/` | Mode 2 only | Regional hubs → SNOs |

**Mechanism 2 and 3 are not wired** — they are reference/aspirational.
All active delivery goes through Mechanism 1 (and Mechanism 4 in Mode 2).
(`docs/delivery-mechanisms.md:48–51`; constitution rule 10 and 11)

---

## How field_content Wires This Chart

AgnosticD workload `ocp4_workload_field_content` creates an ArgoCD Application
that renders this Helm chart (`agnosticd/gcp/vars-multihub.yml:163–175`):

```yaml
ocp4_workload_field_content_gitops_repo_url: "https://github.com/tosin2013/artemis-edge-acm-demo.git"
ocp4_workload_field_content_gitops_repo_revision: main
ocp4_workload_field_content_gitops_repo_path: "."
ocp4_workload_field_content_namespace: openshift-gitops
```

The chart root is the repo root (`.`). The repo `main` branch is the live
revision. Changes merged to `main` are picked up on the next ArgoCD sync.

---

## Mode-Aware Template Authoring

Templates conditionally render based on `global.mode` and `globalHub.enabled`.

**Pattern for hub-only resources (not Global Hub):**
```yaml
{{- if not .Values.globalHub.enabled }}
# hub broker, keycloak, showroom, etc.
{{- end }}
```

**Pattern for Global Hub-only resources:**
```yaml
{{- if .Values.globalHub.enabled }}
# multiclusterglobalhub, fleet-gitops-app, thanos query
{{- end }}
```

**Pattern for Showroom (east hub only in Mode 2):**
See `templates/showroom.yaml` — `showroom.enabled` controls rendering;
`values-mode2.yaml` enables it on regional hubs, `values-mode2-global.yaml`
disables it on the Global Hub.

After any template edit, run the full rung 1 suite (see **static-validation** skill)
including the negative checks for the Global Hub render.

---

## Fleet GitOps (Mode 2)

Defined in `docs/delivery-mechanisms.md` §Mode 2 and `fleet-gitops/`.

**Push path (Global Hub → regional hubs):**
`fleet-gitops/applicationsets/hubs.yaml` — ApplicationSet on the Global Hub,
selector `hub-tier: regional`, generates `hub-config-{name}` Applications,
`targetRevision: main` (`fleet-gitops/applicationsets/hubs.yaml:20`).

**Pull path (regional hubs → SNOs):**
`fleet-gitops/hubs/overlays/{east,central,west}/` — Kustomize overlays applied
to each regional hub by the push path, then generate ACM OperatorPolicy
subscriptions that deliver AMQ to SNOs.

**Promotion boundary:** `main` branch. There are no git tags (`fleet-east`,
`fleet-central`, `fleet-west`) currently wired — the ApplicationSet uses
`targetRevision: main` directly.

---

## Adding a Spoke Site

Full procedure: `docs/add-a-spoke.md`.

Short form:
1. Add the new spoke to `values.yaml` under `edgeBrokers:` (or the appropriate overlay)
2. Run rung 1 static validation — confirm the spoke renders in Mode 1 and is absent from the Global Hub render
3. For Mode 2, the spoke is provisioned by students in Module 2 via
   `scripts/deploy-spokes.sh` — do **not** add student SNOs to Helm values or AgnosticD vars (constitution rule 14)

---

## ArgoCD Sync Failure — CRD Discovery Block (Bug B7)

ArgoCD validates all API groups in a render before applying sync waves.
`SkipDryRunOnMissingResource=true` does not skip that discovery phase.
When Keycloak, AMQ, or MulticlusterGlobalHub CRDs are absent, `field-content`
stays `OutOfSync / Missing`.

**Fix:** run `scripts/prime-field-content.sh` via
`scripts/post-provision-multihub.sh` (see **agnosticd** skill). This script
applies only Namespace, OperatorGroup, and Subscription documents from the live
Helm values, waits until every required API group is served, then requests
a fresh ArgoCD sync (`prime-field-content.sh:1–28`).

A hard refresh alone does not retry a failed sync of the same revision.

---

## Failure Modes

| Symptom | Cause | Response |
|---------|-------|----------|
| `field-content` Application stuck `OutOfSync / Missing` | CRD APIs not yet served (Bug B7) | Run `scripts/post-provision-multihub.sh` → `scripts/prime-field-content.sh` |
| `hub-config-{region}` Applications never appear | `fleet-gitops` Application not synced; or ManagedClusters not labeled `hub-tier=regional` | Check `scripts/import-managed-hubs.sh` ran; check ManagedCluster labels |
| A template renders in Global Hub that shouldn't | Missing `{{- if not .Values.globalHub.enabled }}` guard | Add guard; run negative checks (static-validation skill) |
| `helm lint` nil pointer on new template | `.Values.*` reference without existence check | Wrap in `{{- if .Values.foo }}` or use `| default ""` |
| Showroom not deploying on east hub | `showroom.enabled` false in the values overlay for that tier | Check `values-mode2.yaml` and `values-gcp.yaml` for `showroom.enabled` |

---

## Related Skills

| Skill | Use for |
|-------|---------|
| `static-validation` | Rung 1 checks after template changes |
| `agnosticd` | Deploying the chart to live clusters |
| `agnosticd-deploy-test` | Validating the chart is Synced/Healthy after deploy |
