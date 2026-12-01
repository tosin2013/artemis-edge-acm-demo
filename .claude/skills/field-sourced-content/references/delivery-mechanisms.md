# Delivery Mechanisms Reference

Full source: `docs/delivery-mechanisms.md`.

## Mechanism 1 — Helm Chart Templates (always active)

Directory: `templates/` (44 templates).
Rendered by ArgoCD via the `field_content` ArgoCD Application created by
`ocp4_workload_field_content`. The chart root is the repo root (`path: "."`
in `agnosticd/gcp/vars-multihub.yml:165`).

Workloads delivered (Mode 1 hub / Mode 2 regional hub):
- AMQ Broker Operator subscription (`templates/amq-broker-operator-sub.yaml`)
- AMQ hub broker CR (`templates/hub-broker.yaml`)
- Edge-broker ACM policies (`templates/edge-broker-policies.yaml`) — when `spokeProvisioning.enabled=true`
- Keycloak OIDC (`templates/keycloak.yaml`, `keycloak-operator-sub.yaml`, etc.)
- Showroom lab guide (`templates/showroom.yaml`)
- cert-manager CRs (`templates/cert-manager-*.yaml`)
- OpenShift GitOps subscription (`templates/fleet-gitops-app.yaml` — Mode 2 only)
- Prometheus service monitors (`templates/service-monitors.yaml`)

Global Hub only (guarded by `globalHub.enabled=true`):
- MulticlusterGlobalHub CR (`templates/global-hub.yaml`)
- fleet-gitops ArgoCD Application (`templates/fleet-gitops-app.yaml`)
- Thanos Query ConfigMap (`templates/fleet-thanos-query.yaml`)

## Mechanism 4 — Fleet GitOps (Mode 2 only)

Directory: `fleet-gitops/`.
Activated when Global Hub's `globalHub.enabled=true` causes
`templates/fleet-gitops-app.yaml` to render an ArgoCD Application pointing to
`fleet-gitops/`.

Push: `fleet-gitops/applicationsets/hubs.yaml` runs on Global Hub.
Selector `hub-tier: regional` generates `hub-config-{name}` Applications,
each pointing to `fleet-gitops/hubs/overlays/{region}/`.

Pull: each regional hub runs the generated Application, which applies
`fleet-gitops/hubs/base/applicationset-amq.yaml` — this in turn generates
ACM OperatorPolicy subscriptions that push AMQ Broker to student SNOs.

Both push and pull use `targetRevision: main`.

## Mechanisms 2 and 3 — Reference Only

`acm/` — ACM ApplicationSet. Not wired in any active deployment.
`ztp/` — ZTP PolicyGenerator (Kustomize). Not wired. AMQ version upgraded to
7.14.x (`amq-broker-rhel9`) in commit `861d0a0` (#123) to match Mechanism 1.
