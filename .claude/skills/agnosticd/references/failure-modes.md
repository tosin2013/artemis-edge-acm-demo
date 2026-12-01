# Failure Modes — agnosticd

Sources: `ROADMAP.md` §Bugs B1–B7; `specs/001-mode2-gcp-deploy/tasks.md` Task 0.3;
`specs/001-mode2-gcp-deploy/plan.md` §Recovery; `VERIFY.md` rung 6 note.

| Symptom | Root Cause | Correct Response |
|---------|-----------|-----------------|
| `pullSecret: Invalid value: "<Add Your Pull Secret here>"` during `openshift-install` | Bug B1: `generate-secrets.sh` leaves `ocp4_pull_secret` as a placeholder when `~/pull-secret.json` is missing at setup time | Run pre-flight Task 0.1; populate `secrets-openenv-gcp.yml` with valid pull-secret JSON (download from console.redhat.com) |
| Re-provision skips `openshift-install`, then fails reading `kubeadmin-password` | Bug B3: stale bastion has install artifacts but no `auth/` directory | SSH to bastion and `rm -rf /home/gcp-user/<cluster-dir>` (see SKILL.md §Stale Bastion Recovery), then re-run the tier's `deploy.sh` |
| `bootstrap.sh` setup step fails because working directory changed | Bug B2: `agd setup` does `cd`; `run_setup_steps()` evals in the current shell (`bootstrap.sh:438`) | Run `bootstrap.sh --non-interactive` after completing `agd setup` manually, or set vars manually and run only `--check-only` |
| `ocp4_pull_secret` placeholder still active despite correct account secrets file | Bug B5: `agd` loads `secrets.yml` after `secrets-<account>.yml`; template still ships `ocp4_pull_secret: '<Add…>'` as the last-wins key | Put the real pull secret in `secrets.yml` as well, or remove the placeholder key from the file that is loaded last |
| `field-content` ArgoCD Application stuck `OutOfSync / Missing: k8s.keycloak.org/v2alpha1` or `broker.amq.io/v1beta1` | Bug B7: ArgoCD discovers all API groups before sync waves; `SkipDryRunOnMissingResource=true` does not skip discovery | Run `scripts/post-provision-multihub.sh` → `scripts/prime-field-content.sh` applies subscriptions, waits for API groups, retriggers sync |
| All 4 clusters land in `us-east1` despite region vars | Bug B6: unresolved — which AgnosticD var sets `gcp_region` for the provisioner is unknown (`ROADMAP.md` §Bug B6) | Trace `gcp_region` through `agnosticd-v2` config lookup before re-provisioning regional tiers |
| `deploy.sh` error: `sandbox 'east-abc12' is not a 5-character OpenEnv id` | Passed a composed GUID (`east-abc12`) instead of raw sandbox ID (`abc12`) — `deploy.sh:160` | Pass `--sandbox abc12`, not `--guid east-abc12` |
| `agd destroy` exits 0 but GCP instances remain | Bug observed sandbox `26j7t` (`VERIFY.md` rung 6): Ansible lookup returned no instances, so destroy was a no-op | Run `openshift-install destroy cluster` on each bastion SSH, then destroy AgnosticD networks; verify with `gcloud compute instances list --project=openenv-<SANDBOX>` |
| DNS zone `dns-zone-<SANDBOX>` remains after teardown | Zone is a sandbox-infrastructure default, not chart-created (`VERIFY.md` rung 6 note) | Confirm with sandbox owner; the zone is expected to remain |

---

# Known Drift

| Stale claim | Location | Authoritative fact |
|-------------|----------|--------------------|
| `agnosticd`, `agnosticd-deploy-test`, `static-validation`, `field-sourced-content`, `onboard` skills "are installed to `~/.cursor/skills/`" | `.specify/memory/constitution.md` rule 19 | `~/.cursor/skills/` does not exist on this machine; skills are in `.claude/skills/` instead |
| `python3 ".cursor/skills/repo-governor/engine/completion.py" <issue-number>` | `CONTRIBUTING.md:95–96` | `.cursor/` is gitignored and absent; Repo Governor engine is not installed locally |
| Regional hubs in `us-east4`, `us-central1`, `us-west1` | `agnosticd/gcp/vars-multihub-regional.yml:47`, `vars-multihub-central.yml:46`, `vars-multihub-west.yml:46` | VERIFY.md reports all 4 clusters actually landed in `us-east1` during sandbox `26j7t` (Bug B6, unresolved) |
| `AGENTS.md` present locally as "local governance, not committed" | `.gitignore` comment | File absent; this skill set covers that gap |
