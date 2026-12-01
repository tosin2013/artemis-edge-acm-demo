---
name: onboard
description: >
  Set up the Artemis Edge ACM Demo development or production environment using
  bootstrap.sh and onboard.yml. Use when preparing a machine for the first
  time, diagnosing a broken setup, updating onboard.yml after setup changes,
  or running the PLAYBOOK-infra repeatability check. Covers dev mode (adds
  shellcheck and yamllint), prod mode (full deploy), check-only validation,
  and the two-cycle repeatability check defined in
  specs/001-mode2-gcp-deploy/tasks.md Task 12.2.
compatibility: >
  Requires python3 ≥ 3.9 and python3-pyyaml. bootstrap.sh reads onboard.yml
  at runtime via python3+PyYAML. No other prerequisites assumed before
  bootstrap runs; it installs them.
metadata:
  manifest: "onboard.yml"
  bootstrap: "bootstrap.sh"
  manifest-lines: "506"
  pinned-commit: fd27f2a67e90e38d37e5137d6a9740860cb66267
---

## Quick Diagnostics

```bash
# 1. onboard.yml present and roughly the right size
wc -l < onboard.yml          # expect: ~506

# 2. bootstrap.sh executable
test -x bootstrap.sh && echo OK

# 3. python3 and pyyaml available (required by bootstrap.sh before anything else)
python3 --version             # expect: 3.9+
python3 -c "import yaml" && echo "PyYAML OK"

# 4. Dry-run validation only
./bootstrap.sh --check-only 2>&1 | tail -10
```

If `bootstrap.sh` itself is missing or broken, `onboard.yml` is the source
of truth — read it directly to understand prerequisites and setup steps.

---

## onboard.yml Structure

`onboard.yml` (506 lines) is the declarative manifest consumed by `bootstrap.sh`
at runtime. It has these top-level sections:

| Section | Key | Purpose |
|---------|-----|---------|
| `prerequisites` | Lines ~1–220 | Tools to check/install per distro |
| `setup_steps` | Lines ~220–160 | Idempotent setup actions (clone agd, copy vars, etc.) |
| `config.prompts` | Lines ~160–210 | Interactive config prompts; writes `config.yml` |
| `validation` | Lines ~225–285 | Required checks (13 items) gating deploy |
| `quota_checks` | Lines ~285–350 | GCP quota checks (8 items, Mode 2 only) |
| `post_setup.message` | Lines ~440–465 | Next-steps instructions |
| `modes` | Lines ~495–506 | Dev/prod phases + deploy commands |

The `config.yml` output file is gitignored. Secrets never go in `config.yml`
(constitution rule 4).

---

## Dev Mode (contributor setup)

Installs prerequisites plus ShellCheck and yamllint; skips deploy.

```bash
./bootstrap.sh --mode dev
```

**RHEL 10 note:** `shellcheck` is not in the RHEL 10 dnf repos. If bootstrap fails
with `[FAIL] Failed to install shellcheck`, install the upstream binary first:

```bash
curl -sL "https://github.com/koalaman/shellcheck/releases/download/stable/shellcheck-stable.linux.x86_64.tar.xz" \
  -o /tmp/shellcheck.tar.xz && \
  tar -xJf /tmp/shellcheck.tar.xz -C /tmp && \
  sudo install /tmp/shellcheck-stable/shellcheck /usr/local/bin/shellcheck
```

Then re-run `./bootstrap.sh --mode dev`.

After dev setup, the standard lint commands work:

```bash
shellcheck scripts/*.sh bootstrap.sh
yamllint -d relaxed agnosticd/ onboard.yml
```

---

## Prod Mode (end-user setup + deploy)

Interactive: asks for GCP sandbox ID, mode (single-hub / multi-hub), account.
After validation passes, dispatches the deploy command from `onboard.yml:504–506`.

```bash
./bootstrap.sh --mode prod
# or non-interactively (uses all defaults):
./bootstrap.sh --mode prod --non-interactive
```

Mode 1 deploy command (`onboard.yml:504`):
```
./scripts/deploy.sh --guid ${agd_guid} --account ${agd_account}
```

Mode 2 deploy command (`onboard.yml:506`):
```
./scripts/deploy.sh --mode multi-hub --tier all --sandbox ${agd_guid} --account ${agd_account}
```

---

## Check-Only Mode

Validates prerequisites and GCP quota without installing or deploying.
Run before every `agd provision` to confirm the environment is ready.

```bash
./bootstrap.sh --check-only 2>&1 | tee /tmp/bootstrap-check.log
# Expected output lines:
#   Readiness: 13/13 required checks passed (N warning(s)). Ready to deploy!
#   Quota: 8/8 checks passed. Sufficient capacity.
```

Quota checks are conditioned on `mode=multi-hub` (`onboard.yml:258`);
in single-hub mode some quota checks are skipped automatically.

---

## AgnosticD Pre-Infra Patch

`scripts/patch-agnosticd-pre-infra.sh` is called during bootstrap setup steps
to idempotently patch `pre_infra.yml` in the AgnosticD clone (issue #157).
If the patch has already been applied, the script is a no-op.
Check whether re-patching is needed after pulling a new AgnosticD version.

---

## Updating onboard.yml

Constitution rule 8: any change to setup must update `onboard.yml` in the same
PR. No step lives only in someone's head or a script outside the manifest.

When adding a new prerequisite or setup step:
1. Add the entry to the correct section of `onboard.yml`
2. Run `./bootstrap.sh --check-only` to verify the new check passes
3. Run `./bootstrap.sh --mode dev` on a clean machine to confirm the
   install path works
4. Update `CONTRIBUTING.md` if the dev workflow changes

When a validation check fails and you fix the underlying issue, also add a
pre-flight check to `onboard.yml:validation` so the failure cannot recur
silently (constitution rule 17; `ROADMAP.md` §Bug B4 pattern).

---

## Repeatability Check (Task 12.2)

Defined in `specs/001-mode2-gcp-deploy/tasks.md` Task 12.2. Required before
marking spec 001 complete.

1. Fresh clone (or clean checkout) on a disposable cluster
2. `./bootstrap.sh` with defaults — reads `onboard.yml`
3. Deploy; capture rung 3 and rung 5 evidence in
   `docs/evidence/001-mode2-gcp-deploy/repeat/run1/`
4. Teardown (rung 6)
5. Deploy again from scratch; capture evidence in
   `docs/evidence/001-mode2-gcp-deploy/repeat/run2/`
6. Compare: `diff docs/evidence/…/repeat/run1/ docs/evidence/…/repeat/run2/`

**Pass criterion:** two consecutive deploy/teardown cycles produce identical
rung 3 and rung 5 evidence. Any hand step required that bootstrap.sh did not
perform is a bug — add it to `onboard.yml` or `bootstrap.sh`.

---

## Failure Modes

| Symptom | Cause | Response |
|---------|-------|----------|
| `bootstrap.sh` setup step fails because working directory changed | Bug B2: `agd setup` does `cd`; `run_setup_steps()` evals in current shell (`bootstrap.sh:438`) | Complete `agd setup` manually in its own shell, then re-run `bootstrap.sh --check-only` |
| Validation FAIL: `ocp4_pull_secret` placeholder | Bug B4: `onboard.yml` has no check for pull secret content inside the secrets YAML | Add validation step: parse secrets YAML and assert `ocp4_pull_secret` has `auths` key (pre-flight pattern) |
| `Readiness: 11/13` — multi-hub vars files missing | `agd setup` vars copy step was skipped or failed | Run the copy manually: `cp agnosticd/gcp/vars-multihub*.yml ~/Development/agnosticd-v2-vars/` |
| Quota check skipped when it should run | Mode is `single-hub` in `config.yml` but deploying Mode 2 | Re-run `bootstrap.sh --reconfigure` and select `multi-hub` |
| `bootstrap.sh` exits `python3: not found` | python3 not installed | Install python3 first: `sudo dnf install -y python3`; then re-run |

---

## Known Drift

| Item | Stale claim | Authoritative fact |
|------|-------------|-------------------|
| `~/.cursor/skills/onboard` | Constitution rule 19 says the `onboard` skill is installed there | Not installed; this SKILL.md is the installed location |
| Skills referenced in CONTRIBUTING.md §Governance | `.cursor/skills/repo-governor/engine/completion.py` | `.cursor/` is gitignored and absent |

---

## Related Skills

| Skill | Use for |
|-------|---------|
| `agnosticd` | Actual provision/destroy once onboard completes |
| `static-validation` | Dev-mode lint checks after setup |
| `agnosticd-deploy-test` | Evidence collection after the repeatability check deploys |
