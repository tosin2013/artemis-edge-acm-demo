---
name: static-validation
description: >
  Run offline (rung 1) correctness checks on the Artemis Edge ACM Demo Helm
  chart and shell scripts without touching a cluster. Use before any PR, before
  any agd provision, and after any change to templates/, values*.yaml,
  Chart.yaml, scripts/, or agnosticd/. Covers helm lint, helm template (3
  overlays), negative checks, shellcheck, yamllint, and Repo Governor
  acceptance-criteria authoring.
compatibility: >
  Requires helm 3, shellcheck, yamllint (dev mode: ./scripts/bootstrap.sh
  --mode dev installs both). helm-validate.yaml CI workflow runs lint and
  template automatically on PRs touching chart files.
metadata:
  ci-workflow: ".github/workflows/helm-validate.yaml"
  evidence-path: "docs/evidence/001-mode2-gcp-deploy/rung1"
  pinned-commit: fd27f2a67e90e38d37e5137d6a9740860cb66267
---

## Quick Diagnostics

```bash
# 1. Helm available
helm version --short | grep -q 'v3' && echo "helm OK"

# 2. CI workflow present
test -f .github/workflows/helm-validate.yaml && echo OK

# 3. ShellCheck available (dev mode)
command -v shellcheck && shellcheck --version | head -1

# 4. yamllint available (dev mode)
command -v yamllint && yamllint --version
```

ShellCheck and yamllint are **not in CI** — they run only in dev mode locally
(`CONTRIBUTING.md:39–57`; `ROADMAP.md:110–111`). The CI workflow
(`scripts/helm-validate.yaml`) covers only helm lint and helm template.

---

## CI Workflow (runs on every PR)

Defined in `.github/workflows/helm-validate.yaml`. Triggers on changes to
`Chart.yaml`, `values*.yaml`, `values.schema.json`, `templates/**`.

The workflow runs three matrix jobs — Mode 1, Mode 2 regional, Mode 2 Global Hub —
each running `helm lint` and `helm template` with the appropriate value overlays.
See the symlinked workflow at `scripts/helm-validate.yaml` for the exact matrix.

---

## Rung 1 — Helm Lint

```bash
mkdir -p docs/evidence/001-mode2-gcp-deploy/rung1

helm lint . \
  2>&1 | tee docs/evidence/001-mode2-gcp-deploy/rung1/lint-mode1.log

helm lint . -f values-mode2.yaml \
  2>&1 | tee docs/evidence/001-mode2-gcp-deploy/rung1/lint-regional.log

helm lint . -f values-mode2-global.yaml \
  2>&1 | tee docs/evidence/001-mode2-gcp-deploy/rung1/lint-global.log
```

**Pass criterion:** all three exit 0, no errors (warnings acceptable).

---

## Rung 1 — Helm Template Render

```bash
# Mode 1 (single-hub)
helm template test . -f values.yaml -f values-gcp.yaml \
  --set global.clusterDomain=ci-test.example.com \
  --set global.clusterApiUrl=https://api.ci-test.example.com:6443 \
  > docs/evidence/001-mode2-gcp-deploy/rung1/rendered-mode1.yaml 2>&1

# Mode 2 regional hub
helm template test . -f values.yaml -f values-mode2.yaml -f values-gcp.yaml \
  --set global.clusterDomain=ci-test.example.com \
  --set global.clusterApiUrl=https://api.ci-test.example.com:6443 \
  > docs/evidence/001-mode2-gcp-deploy/rung1/rendered-regional.yaml 2>&1

# Mode 2 Global Hub
helm template test . -f values.yaml -f values-mode2-global.yaml -f values-gcp.yaml \
  --set global.clusterDomain=ci-test.example.com \
  --set global.clusterApiUrl=https://api.ci-test.example.com:6443 \
  > docs/evidence/001-mode2-gcp-deploy/rung1/rendered-global.yaml 2>&1
```

**Pass criterion:** all three exit 0 and produce non-empty YAML.

---

## Rung 1 — Negative Checks (Global Hub)

The Global Hub render **must not** contain an AMQ broker CR or Showroom.
Defined in `specs/001-mode2-gcp-deploy/tasks.md` Task 1.3.

```bash
RENDER=docs/evidence/001-mode2-gcp-deploy/rung1/rendered-global.yaml

echo "--- No ActiveMQArtemis in Global Hub ---"
if grep -q 'kind: ActiveMQArtemis' "${RENDER}"; then
  echo "FAIL: Global Hub render contains ActiveMQArtemis"; exit 1
else
  echo "PASS"
fi

echo "--- No Showroom in Global Hub ---"
if grep -q 'name: showroom' "${RENDER}"; then
  echo "FAIL: Global Hub render contains Showroom"; exit 1
else
  echo "PASS"
fi
```

---

## ShellCheck (manual, dev mode)

```bash
shellcheck scripts/*.sh bootstrap.sh 2>&1 \
  | tee docs/evidence/001-mode2-gcp-deploy/rung1/shellcheck.log
```

Standard: `set -euo pipefail` at top of every script, quoted variables
(`"${VAR}"`), `[[ ]]` for conditionals (`CONTRIBUTING.md:39–47`).
Not in CI — deferred to `ROADMAP.md:183` §Rung 1 hardening.

---

## yamllint (manual, dev mode)

```bash
yamllint -d relaxed agnosticd/ onboard.yml 2>&1 \
  | tee docs/evidence/001-mode2-gcp-deploy/rung1/yamllint.log
```

Ansible YAML standard: FQCN for all modules (`ansible.builtin.debug`),
every task has a `name:` field, YAML block notation not inline `key=value`
(`CONTRIBUTING.md:50–56`). Not in CI.

---

## Repo Governor Acceptance Criteria

Each issue that changes chart behavior must have an acceptance file at
`.repo-governor/acceptance/<issue-number>.json` before the issue is closed.
Format (from `.repo-governor/acceptance/170.json`):

```json
{
  "authority_id": "<issue-number>",
  "$comment": "Human-readable description of what was checked",
  "criteria": [
    {
      "check": "command_exit",
      "target": "helm template <release> . -s templates/<file>.yaml <flags> 2>&1 | grep -q '<expected>'"
    }
  ]
}
```

Every criterion uses `command_exit` with a `helm template` pipe to `grep`.
The check passes when the command exits 0. See 100+ examples in
`.repo-governor/acceptance/`.

Work authorization requires a GitHub issue with the `authorized` label
(`CONTRIBUTING.md:86`; `.repo-governor.json` admission config). Do not write
acceptance criteria without an authorized issue.

---

## Failure Modes

| Symptom | Cause | Response |
|---------|-------|----------|
| `helm lint` FAIL on YAML document separator | Missing `---` separator in a template (issue #122 pattern) | Add `---` at the top of the template file; see commit `6970a4d` for the fix pattern |
| `helm lint` FAIL `nil pointer evaluating interface {}.enabled` | A `.Values.*` reference used before an existence check (issue `fleet-gitops-app.yaml` pattern) | Wrap in `{{- if .Values.foo }}` guard |
| `helm template` produces empty output for a template | Template guarded by a condition that evaluates false with the test values | Add `--set <key>=<value>` to satisfy the condition, or verify the condition is correct |
| Negative check fails (ActiveMQArtemis in Global Hub render) | A template missing a `globalHub.enabled` or `mode` guard | Add `{{- if not .Values.globalHub.enabled }}` wrapper; see `templates/hub-broker.yaml` for the pattern |
| `shellcheck` SC2086 (unquoted variable) | Variable used without quotes | Quote: `"${VAR}"` not `$VAR` |

## Known Drift

| Item | Gap |
|------|-----|
| `kubeconform` | Not in CI; listed as deferred in `ROADMAP.md:110` |
| `gitleaks` | Not in CI; listed as deferred in `ROADMAP.md:111` |
| `conftest` / OPA | Not in CI; listed as deferred in `ROADMAP.md:112` |
| `shellcheck` / `yamllint` in CI | Manual only; `ROADMAP.md:183` §Rung 1 hardening defers CI integration |

---

## Related Skills

| Skill | Use for |
|-------|---------|
| `agnosticd` | Provision after rung 1 passes |
| `agnosticd-deploy-test` | Rungs 3–6 after a live deploy |
| `field-sourced-content` | Understanding which template to edit when a rung 1 check fails |
