# Version & Dependency Sync — agnosticd

## Current Pins

| Pin | File | Line | Value |
|-----|------|------|-------|
| Chart version | `Chart.yaml` | 5 | `0.3.0` |
| AMQ Broker appVersion | `Chart.yaml` | 6 | `7.14.1` |
| AMQ Operator name | `values.yaml` | 9 | `amq-broker-rhel9` |
| AMQ Operator channel | `values.yaml` | 10 | `7.14.x` |
| AMQ Operator source | `values.yaml` | 11 | `redhat-operators` |
| Keycloak (RHBK) operator channel | `templates/keycloak-operator-sub.yaml` | 12 | `stable-v26` |
| OCP installer version (Global Hub) | `agnosticd/gcp/vars-multihub.yml` | 84 | `4.22` |
| OCP installer version (Regional) | `agnosticd/gcp/vars-multihub-regional.yml` | 85 | `4.22` |
| OCP clusterImageSet | `agnosticd/gcp/vars-multihub-regional.yml` | 215 | `img4.22.12-x86-64-appsub` |
| Worker instance type | `agnosticd/gcp/vars-multihub.yml` | 97 | `n2-standard-16` |
| Field-content repo revision | `agnosticd/gcp/vars-multihub.yml` | 164 | `main` |
| Fleet-gitops targetRevision | `fleet-gitops/applicationsets/hubs.yaml` | 20 | `main` |
| AgnosticD collections tag | `agnosticd/gcp/vars-multihub.yml` | 18 | `main` (mutable ref) |
| RHACM channel | `agnosticd/gcp/vars-multihub.yml` | 149 | `release-2.17` |
| cert-manager channel | `agnosticd/gcp/vars-multihub.yml` | 132 | `stable-v1` |

## What Must Move Together

**When bumping AMQ Broker version:**
- `Chart.yaml:6` (`appVersion`)
- `values.yaml:9–10` (operator name + channel)
- `ztp/policygenerator/edge-broker/amq-broker-subscription.yaml`
- `acm/policies/amq-broker-policy.yaml`
- `fleet-gitops/` AMQ subscriptions
- Java module POMs (`java/*/pom.xml` Quarkus platform version — Dependabot handles monthly)
- `CHANGELOG.md`

**When bumping OCP version:**
- Both `ocp4_installer_version` and `host_ocp4_installer_version` in every `agnosticd/gcp/vars*.yml`
- `clusterImageSet` in regional vars (`agnosticd/gcp/vars-multihub-regional.yml:215`)
- Operator subscription channels (verify compatibility matrix)

**When bumping Chart version:**
- `Chart.yaml:5`, git tag, `CHANGELOG.md`

## Gaps (findings, not hygiene)

- `agnosticd-v2` collections pinned to `tag: main` (`vars-multihub.yml:18`) — a mutable ref.
  Drift between `rhpds/core_workloads` main and a given deploy is undetected until provision fails.
- Helm chart has no Dependabot coverage (operator channels, `appVersion`, `clusterImageSet`
  are bumped manually). Only GitHub Actions and Maven modules have Dependabot (`dependabot.yml`).
- No lockfile for AgnosticD collections.
