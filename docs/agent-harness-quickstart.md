# Agent Harness Quickstart

This repo ships five [Agent Skills](https://agentskills.io/specification) and an
`AGENTS.md` orientation file. This page explains how to wire each into your AI
coding assistant.

## What Is Available

| Artifact | Path | Purpose |
|----------|------|---------|
| `AGENTS.md` | repo root | Universal orientation: project summary, skill index, approval-gated paths, maintainer rules, known drift |
| `agnosticd` skill | `.claude/skills/agnosticd/` | Provision / destroy GCP clusters via `agd` |
| `agnosticd-deploy-test` skill | `.claude/skills/agnosticd-deploy-test/` | Evidence collection after deploy (rungs 3–6) |
| `static-validation` skill | `.claude/skills/static-validation/` | Rung 1 offline checks (lint, template, negative checks) |
| `field-sourced-content` skill | `.claude/skills/field-sourced-content/` | Helm chart authoring and ArgoCD wiring |
| `onboard` skill | `.claude/skills/onboard/` | bootstrap.sh setup, onboard.yml correctness |

Each skill directory contains a `SKILL.md` and a `scripts/` directory of symlinks
pointing back to the original repo scripts — no copies.

---

## Claude Code

Skills in `.claude/skills/` are **auto-discovered** by Claude Code when you open
the repo. No configuration needed.

```bash
# 1. Clone
git clone https://github.com/tosin2013/artemis-edge-acm-demo.git
cd artemis-edge-acm-demo

# 2. Open in Claude Code — AGENTS.md and skills load automatically

# 3. Run the first safe check
./bootstrap.sh --check-only
```

Claude Code reads `AGENTS.md` as project context and loads individual skills
progressively as tasks match their descriptions.

---

## Cursor

The repo's `.cursor/` directory is gitignored (`.gitignore:69`). The recommended
approach is to symlink the skills from `.claude/skills/` into `~/.cursor/skills/`
so Cursor reads them without duplicating files.

```bash
mkdir -p ~/.cursor/skills

# Symlink each skill into Cursor's skills directory
REPO=$(pwd)   # run from repo root
for skill in agnosticd agnosticd-deploy-test static-validation \
             field-sourced-content onboard; do
  ln -sfn "${REPO}/.claude/skills/${skill}" ~/.cursor/skills/${skill}
done

# Verify
ls -la ~/.cursor/skills/
```

Cursor picks up skills from `~/.cursor/skills/` on restart. The symlinks keep
them in sync with the repo — a `git pull` updates the skill content automatically.

**Note:** Constitution rule 19 (`.specify/memory/constitution.md`) originally
described skills installed at `~/.cursor/skills/` via
`tosin2013/rhel-devops-skills-cli`. The symlink approach above achieves the same
result without a separate install step. See [Known Drift in AGENTS.md](../AGENTS.md)
for the full drift note.

### Cursor rules

Point Cursor at `AGENTS.md` for project-level context. Add a `.cursor/rules`
file (gitignored by default) with:

```
See AGENTS.md at the repo root for project orientation, skill index, and
approval-gated path constraints before starting any task.
```

---

## GitHub Copilot

Create `.github/copilot-instructions.md` to surface the orientation content:

```bash
cat > .github/copilot-instructions.md << 'EOF'
See AGENTS.md at the repo root for project orientation, skill index,
approval-gated paths, and maintainer rules before starting any task.

Key constraints:
- Read .specify/memory/constitution.md (19 rules) before any infrastructure operation.
- Do not run scripts/deploy.sh, agd provision/destroy, or any teardown without
  explicit human approval.
- Secrets never appear in git or in this context.
EOF
```

Skills are not natively loaded by Copilot; paste relevant `SKILL.md` sections
into the chat when you need procedure for a specific task.

---

## Windsurf

Create `.windsurf/rules` (gitignored by default) pointing at the orientation file:

```
See AGENTS.md at the repo root for project orientation, skill index, and
approval-gated path constraints before starting any task.
```

For skill content, paste the relevant `SKILL.md` from `.claude/skills/<skill>/`
into the chat context as needed.

---

## Any AGENTS.md-Compatible Harness

`AGENTS.md` follows no proprietary format — it is plain Markdown. Any harness
that can read a project-level instruction file can be pointed at it. The file
contains:

- Project description (what this is)
- Where to start (first commands)
- Skill index (what each skill covers and where it lives)
- Approval-gated paths (what requires human sign-off)
- Maintainer rules (contribution process, commit conventions)
- Known drift (cautions with authoritative citations)

---

## First Commands Regardless of Harness

```bash
# Safe, read-only environment check — always run this first
./bootstrap.sh --check-only

# Then read these before any infrastructure work:
cat .specify/memory/constitution.md   # 19 governance rules
cat VERIFY.md                          # current evidence ladder status
cat ROADMAP.md                         # known bugs and next steps
```

No cluster access, no secrets, no GCP resources are touched by these reads.
