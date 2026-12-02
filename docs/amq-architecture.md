# AMQ Broker Architecture — Artemis Edge ACM Demo

This document describes the AMQ Broker topology, message address scheme, security configuration, and GitOps delivery path from an AMQ integration developer or broker administrator perspective.

---

## Table of Contents

1. [Topology Overview](#1-topology-overview)
2. [Broker Instances and Endpoints](#2-broker-instances-and-endpoints)
3. [Address Scheme](#3-address-scheme)
4. [Federation and Bridge Configuration](#4-federation-and-bridge-configuration)
5. [TLS / AMQPS Wiring](#5-tls--amqps-wiring)
6. [Authentication — JAAS and Keycloak](#6-authentication--jaas-and-keycloak)
7. [GitOps Delivery Path](#7-gitops-delivery-path)
8. [ACM Policy Delivery to SNO Edge Clusters](#8-acm-policy-delivery-to-sno-edge-clusters)
9. [Observability](#9-observability)
10. [Module 6 — Network Partition (Advanced)](#10-module-6--network-partition-advanced)

---

## 1. Topology Overview

```mermaid
graph TD
    subgraph T0["Tier 0 — Global Hub (no AMQ broker)"]
        GH["RHACM Global Hub\nMulticlusterGlobalHub"]
        FG["fleet-gitops\nArgoCD Application"]
        GH --> FG
    end

    subgraph T1["Tier 1 — East Regional Hub\napps.hub-east.pjdml.gcp.redhatworkshops.io"]
        ARGO_E["ArgoCD\nfield-content"]
        HUB_E["hub-01-broker\nActiveMQArtemis"]
        KC_E["Keycloak\nOIDC IdP"]
        ACM_E["RHACM Hub"]
        ARGO_E -->|"Helm chart"| HUB_E
        ARGO_E -->|"Helm chart"| KC_E
    end

    subgraph T2A["Tier 2 — sno-edge-01\nRegion: NY"]
        SNO1["spoke-01-broker\nActiveMQArtemis"]
    end

    subgraph T2B["Tier 2 — sno-edge-02\nRegion: NJ"]
        SNO2["spoke-02-broker\nActiveMQArtemis"]
    end

    FG -->|"ApplicationSet\nfan-out"| ARGO_E
    ACM_E -->|"ConfigurationPolicy"| SNO1
    ACM_E -->|"ConfigurationPolicy"| SNO2
    SNO1 -->|"AMQPS :443\noutbound"| HUB_E
    SNO2 -->|"AMQPS :443\noutbound"| HUB_E
```

**Key design decisions:**

- **Hub brokers** are deployed by ArgoCD (Helm chart → `ActiveMQArtemis` CR) on each regional ACM hub cluster.
- **Spoke brokers** are deployed by RHACM `ConfigurationPolicy` (not ArgoCD) on SNO edge clusters. ACM enforces the desired state continuously.
- **Spokes initiate outbound AMQP connections** to the hub over AMQPS (port 443 route passthrough). Hub never dials spoke.
- **Global Hub has no AMQ broker.** It manages the multi-hub inventory; messaging is regional.

---

## 2. Broker Instances and Endpoints

### Hub Broker (`hub-01-broker`) — per regional hub cluster

Namespace: `artemis`

| Acceptor | Protocol | Port | TLS | Notes |
|----------|----------|------|-----|-------|
| `core-acceptor` | Core | 61616 | No | Internal cluster use |
| `amqp-acceptor` | AMQP | 5672 | No | Plain AMQP; internal only |
| `amqps-acceptor` | AMQP | 5671 → route :443 | Yes (serving cert) | Exposed as OpenShift Route; used by spoke federation |
| `cores-acceptor` | Core | 61617 | Yes | Only when `tls.enabled: true` |
| `mqtts-acceptor` | MQTT | 8883 | Yes | Only when `tls.enabled: true` |

**Console URL** (edge TLS, Redirect):
```
https://hub-01-broker-wconsj-0-svc-rte-artemis.apps.hub-east.pjdml.gcp.redhatworkshops.io
```

**AMQPS Route** (used by spoke federation):
```
hub-01-broker-amqps-acceptor-0-svc-rte-artemis.apps.hub-east.pjdml.gcp.redhatworkshops.io:443
```

### Spoke Broker (`spoke-N-broker`) — per SNO edge cluster

Namespace: `artemis`

| Acceptor | Protocol | Port | TLS | Notes |
|----------|----------|------|-----|-------|
| `core-acceptor` | Core | 61616 | No | |
| `amqp-acceptor` | AMQP | 5672 | No | |
| `amqps-acceptor` | AMQP | 5671 | Yes (serving cert) | Exposed as Route; used by external clients |

**Admin credentials:** `admin` / `admin` (static; no Keycloak JAAS on spoke — the `oidc-jaas-config` secret is hub-only).

---

## 3. Address Scheme

All addresses follow the pattern:

```
messages.{REGION}.{PORT}
```

| Part | Values | Meaning |
|------|--------|---------|
| `REGION` | `NY`, `NJ`, `CT`, `ALL` | Geographic region of the edge site. `ALL` = broadcast to all regions. |
| `PORT` | `5603`–`5607` | Channel number within the region. |

```mermaid
graph LR
    P[Producer\nalice] -->|messages.NY.5604| HUB[Hub Broker\nhub-01]
    HUB -->|federation pull| SNO[Spoke Broker\nsno-edge-01 · NY]
    SNO -->|local consume| C[Consumer\nbob]

    P2[Producer\nalice] -->|messages.NY.5603| HUB
    HUB -->|bridge push| SNO
    SNO -->|local consume| C2[Consumer\nbob]
```

### Channel semantics

| Address | Delivery model | Who produces | Who consumes |
|---------|---------------|--------------|--------------|
| `messages.NY.5603` | **Bridge push** hub→spoke | Hub-side producer | Spoke-local consumer |
| `messages.NY.5604` | **Federation pull** spoke←hub | Hub-side producer | Spoke-local consumer (pulls from hub queue) |
| `messages.ALL.5603` | **Bridge push** hub→all spokes | Hub-side producer | All spoke consumers |
| `messages.NJ.56xx` | Same pattern for NJ spokes | — | — |

**5603 vs 5604 distinction:**
- `5603` — bridge push: the hub actively pushes messages down to the spoke. Consumer subscribes on spoke, receives from local queue.
- `5604` — federation pull: the spoke consumer has a _remote_ subscription on the hub queue. The spoke never stores the message locally unless a consumer is attached; idle queues are auto-deleted (`autoDeleteQueues=true`, `autoDeleteQueuesMessageCount=1000`).

This split lets the demo show two different AMQ federation models in Modules 4 and 5.

---

## 4. Federation and Bridge Configuration

The spoke broker `brokerProperties` (set via ACM `ConfigurationPolicy`) configure a single AMQP connection to `hub-01` with both a bridge and a federation on the same connection:

```
AMQPConnections.hub-01-connection.uri=
  tcp://hub-01-broker-amqps-acceptor-0-svc-rte-artemis.apps.hub-east.pjdml.gcp.redhatworkshops.io
  :443?sslEnabled=true&verifyHost=false
  &trustStorePath=/amq/extra/secrets/hub-ca-truststore/truststore.p12
  &trustStorePassword=password&trustStoreType=PKCS12
```

### Bridge — `spoke-01-bridge`

Bidirectional address bridge on the same AMQP connection.

```mermaid
sequenceDiagram
    participant Hub as hub-01-broker (hub cluster)
    participant Spoke as spoke-01-broker (SNO)
    Hub->>Spoke: bridge FROM hub: messages.NY.# (excl. messages.NY.5604)
    Hub->>Spoke: bridge FROM hub: messages.ALL.#
    Note over Hub,Spoke: hub pushes to spoke local queues
    Spoke->>Hub: bridge TO hub: messages.# (excl. messages.ALL.# and messages.NY.#)
    Note over Hub,Spoke: spoke pushes non-regional addresses to hub
```

**Bridge FROM address policies** (hub → spoke):

| Policy | Match | Action |
|--------|-------|--------|
| `includes.all` | `messages.ALL.#` | Push from hub to spoke |
| `includes.region` | `messages.NY.#` | Push from hub to spoke |
| `excludes.5604` | `messages.NY.5604` | Exclude (handled by federation) |

**Bridge TO address policies** (spoke → hub):

| Policy | Match | Action |
|--------|-------|--------|
| `includes.wild` | `messages.#` | Push from spoke to hub |
| `excludes.all` | `messages.ALL.#` | Exclude (avoid round-trip) |
| `excludes.region` | `messages.NY.#` | Exclude (avoid round-trip) |

### Federation — `spoke-01-federation`

A remote address policy that makes spoke consumers transparently pull from the hub.

```mermaid
sequenceDiagram
    participant Consumer as Consumer (Spoke)
    participant Spoke as spoke-01-broker (SNO)
    participant Hub as hub-01-broker (hub cluster)
    Consumer->>Spoke: subscribe messages.NY.5604
    Spoke->>Hub: federated remote subscription
    Hub->>Spoke: deliver messages (maxHops=1, autoDelete)
    Spoke->>Consumer: deliver messages
```

| Setting | Value | Meaning |
|---------|-------|---------|
| `includes.5604` | `messages.NY.5604` | Only this address is federated |
| `maxHops` | `1` | No re-federation beyond one hop |
| `autoDelete` | `true` | Idle federated queues self-clean |
| `autoDeleteDelay` | `0` | Immediate on consumer detach |
| `autoDeleteMessageCount` | `1000` | Delete if fewer than 1000 unread remain |

---

## 5. TLS / AMQPS Wiring

```mermaid
graph LR
    subgraph "SNO (sno-edge-01)"
        SP[spoke-01-broker]
        TS["hub-ca-truststore Secret\n(truststore.p12 · password)"]
        SP --> TS
    end

    subgraph "East Regional Hub"
        ROUTE["OpenShift Route\nhub-01-broker-amqps-acceptor-0-svc-rte-artemis\n.apps.hub-east.pjdml.gcp.redhatworkshops.io:443"]
        SVC["amqps-acceptor-0-svc\n:5671"]
        CERT["amqps-acceptor-ptls Secret\n(serving cert — SAN: *.svc.cluster.local)"]
        ROUTE -->|passthrough| SVC
        SVC --> CERT
    end

    SP -->|AMQPS :443 outbound\nverifyHost=false\ntrust hub-ca-truststore| ROUTE
```

**Why `verifyHost=false`:** The hub AMQP acceptor uses an OpenShift serving certificate whose SAN is `*.svc.cluster.local`, not the route hostname. The spoke must skip hostname verification; CA trust is still enforced via the PKCS12 truststore.

**Truststore propagation:** The `hub-ca-truststore` secret (PKCS12, password `password`) lives in `edge-broker-policies` on the hub. ACM policy `hub-ca-truststore-{spoke}` copies it to the `artemis` namespace on each SNO using the RHACM template function `{{hub ... hub}}`. This ensures spoke brokers always have the current hub CA without manual secret distribution.

**Serving cert auto-rotation:** The hub service is annotated with `service.beta.openshift.io/serving-cert-secret-name: amqps-acceptor-ptls`. OpenShift's service CA controller issues and rotates the cert. The broker reloads automatically via `acceptorConfigurations.amqps-acceptor.params.sslAutoReload=true`.

---

## 6. Authentication — JAAS and Keycloak

### Hub broker authentication

The hub broker uses a **three-tier JAAS chain** (`activemq` login context), mounted via the `oidc-jaas-config` secret in `extraMounts`:

```
/amq/extra/secrets/oidc-jaas-config/
  workshop-users.properties   → alice=bosco, bob=bosco
  workshop-roles.properties   → producer=alice, consumer=bob
  login.config                → JAAS configuration
  _keycloak-direct-access.json → Keycloak DirectAccessGrants config
  _keycloak-bearer-token.json  → Keycloak bearer token config
  _keycloak-js-client.json    → Keycloak console client config
```

**Login chain (first sufficient wins):**

```
activemq {
  1. PropertiesLoginModule (workshop-users.properties)
     → alice/bosco, bob/bosco — lab demo accounts
     SUFFICIENT

  2. PropertiesLoginModule (artemis-users.properties in broker etc/)
     → admin/admin — broker admin account
     SUFFICIENT

  3. KeycloakDirectAccessGrantsLoginModule
     → realm: artemis-keycloak, resource: artemis-broker
     → validates against Keycloak at https://keycloak-ingress-keycloak.apps.{cluster}/
     REQUIRED (if 1 and 2 both fail)

  4. PrincipalConversionLoginModule
     → converts KeycloakPrincipal → RolePrincipal
     REQUISITE
};
```

**Role → address permission mapping** (security roles in `brokerProperties`):

| Role | Address pattern | Permissions |
|------|----------------|-------------|
| `admin` | `messages.#` | Full: create/delete address+queue, send, consume, browse, manage |
| `producer` | `messages.{REGION}.#` | createAddress, send |
| `consumer` | `messages.{REGION}.#` | createAddress, createDurableQueue, createNonDurableQueue, deleteNonDurableQueue, browse, consume |

**Keycloak realm:** `artemis-keycloak`
**Keycloak clients:** `artemis-broker` (DirectAccessGrants — SASL), `artemis-console` (bearer token — web UI)

### Spoke broker authentication

Spoke brokers use only the built-in `artemis-users.properties` (`admin`/`admin`). The `oidc-jaas-config` secret is **not** deployed to SNOs — it is hub-only. Keycloak is not reachable from isolated edge sites.

---

## 7. GitOps Delivery Path

```mermaid
graph TD
    GIT["GitHub\ntosin2013/artemis-edge-acm-demo\nbranch: main"]

    subgraph "Global Hub (Tier 0)"
        ARGO0["ArgoCD\nfield-content Application\n(values-mode2-global.yaml)"]
        FG["fleet-gitops Application\n(fleet-gitops/ Kustomize tree)"]
        APPSET["ApplicationSet\nhubs — targets regional hubs"]
        BRIDGE["GitOpsCluster\nregional-hubs-gitops\n(RHACM → ArgoCD bridge)"]
        ARGO0 --> FG
        FG --> APPSET
        ARGO0 --> BRIDGE
        APPSET --> ARGO_E
        APPSET --> ARGO_C
        APPSET --> ARGO_W
    end

    subgraph "East Hub (Tier 1)"
        ARGO_E["ArgoCD\nfield-content Application\n(values-mode2.yaml · region=east)"]
        HUB_E["hub-01-broker\nKeycloak\ncert-manager\nRHACM policies"]
        ARGO_E -->|Helm chart| HUB_E
    end

    subgraph "Central Hub (Tier 1)"
        ARGO_C["ArgoCD\nfield-content Application\n(values-mode2.yaml · region=central)"]
        HUB_C["hub-01-broker\n..."]
        ARGO_C -->|Helm chart| HUB_C
    end

    subgraph "West Hub (Tier 1)"
        ARGO_W["ArgoCD\nfield-content Application\n(values-mode2.yaml · region=west)"]
        HUB_W["hub-01-broker\n..."]
        ARGO_W -->|Helm chart| HUB_W
    end

    GIT -->|auto-sync| ARGO0
    GIT -->|auto-sync via fleet-gitops| ARGO_E
    GIT -->|auto-sync via fleet-gitops| ARGO_C
    GIT -->|auto-sync via fleet-gitops| ARGO_W
```

**Sync wave order** (ArgoCD ensures this sequencing within each hub):

| Wave | Resources |
|------|-----------|
| 0 | Namespaces, OperatorGroups, Subscriptions |
| 1 | CRD readiness gate (`wait-for-crds` Job) |
| 2 | cert-manager ClusterIssuer, Certificates |
| 3 | Keycloak, OIDC JAAS secret |
| 4 | `hub-01-broker` (ActiveMQArtemis CR), ACM operator policies, edge-broker-policies namespace |
| 5 | Spoke broker ConfigurationPolicies, `fleet-gitops` Application (global hub only) |
| 6 | Network partition policy (disabled by default — Module 6) |

**No `oc apply` outside Git.** All broker configuration changes go through a Git commit → ArgoCD reconcile. The broker operator watches the `ActiveMQArtemis` CR and applies changes without pod restarts for property-only updates.

---

## 8. ACM Policy Delivery to SNO Edge Clusters

Spoke broker configuration does not go through ArgoCD on the SNO — it uses RHACM `ConfigurationPolicy` enforced from the regional hub. This avoids the need to run ArgoCD on lightweight edge clusters.

```mermaid
graph TD
    CHART["Helm Chart\ntemplates/edge-broker-policies.yaml"]
    ARGO["ArgoCD (East Hub)\nfield-content"]
    CHART --> ARGO

    subgraph "edge-broker-policies namespace (East Hub)"
        OP_POLICY["Policy: policy-amq-broker-operator-sno\n(Namespace + OperatorGroup + Subscription)"]
        SP1_POLICY["Policy: policy-amq-broker-spoke-01\n(ActiveMQArtemis CR + hub-ca-truststore)"]
        SP2_POLICY["Policy: policy-amq-broker-spoke-02\n(ActiveMQArtemis CR + hub-ca-truststore)"]
        PLACE1["Placement: sites=edge-sno"]
        PLACE2["Placement: sites=edge-sno, edge-region=NY"]
        PLACE3["Placement: sites=edge-sno, edge-region=NJ"]
    end

    ARGO --> OP_POLICY
    ARGO --> SP1_POLICY
    ARGO --> SP2_POLICY

    subgraph "SNO: sno-edge-01 (labels: sites=edge-sno, edge-region=NY)"
        AMQ_OP1["AMQ Broker Operator\n(installed by operator policy)"]
        SPOKE1["spoke-01-broker\nActiveMQArtemis"]
        TRUSTSTORE1["hub-ca-truststore Secret\n(copied from hub by policy)"]
        AMQ_OP1 --> SPOKE1
        SPOKE1 --> TRUSTSTORE1
    end

    OP_POLICY -->|Placement binds sites=edge-sno| AMQ_OP1
    SP1_POLICY -->|Placement binds edge-region=NY| SPOKE1
    SP1_POLICY -->|Placement binds edge-region=NY| TRUSTSTORE1
```

**ACM label requirements** for a cluster to receive broker policies:

| Label | Value | Policy applied |
|-------|-------|----------------|
| `sites` | `edge-sno` | Operator subscription (all SNOs) |
| `edge-region` | `NY` | `spoke-01-broker` CR (NY sites only) |
| `edge-region` | `NJ` | `spoke-02-broker` CR (NJ sites only) |
| `fleet` | `amq` | (future: fleet-level policies) |

Labels are set by the student in Module 2 when importing the cluster into RHACM. ACM enforces the policy continuously — if a student deletes the broker CR, ACM re-applies it within seconds.

---

## 9. Observability

```mermaid
graph LR
    subgraph "SNO"
        SM["ServiceMonitor\n(artemis namespace)"]
        PROM_SNO["User Workload\nPrometheus"]
        SM --> PROM_SNO
    end

    subgraph "East Hub"
        SM_H["ServiceMonitor\n(artemis namespace)"]
        PROM_H["Prometheus\n(openshift-monitoring)"]
        SM_H --> PROM_H
        THANOS["Thanos Querier\n(hub)"]
        PROM_H --> THANOS
    end

    subgraph "Global Hub"
        THANOS_G["Fleet Thanos Query\n(global — queries all hub Thanos)"]
        GRAFANA["Grafana\n(open-cluster-management-observability)"]
        THANOS_G --> GRAFANA
    end

    THANOS --> THANOS_G
    PROM_SNO -->|RHACM metrics-collector\nuwl-metrics-collector| THANOS_G
```

**SNO metrics collection:** ACM `policy-sno-uwl-amq-metrics` enables User Workload Monitoring on each SNO and deploys a custom allowlist ConfigMap (`observability-metrics-custom-allowlist`) in the `artemis` namespace. The `uwl-metrics-collector` picks up these metrics and forwards them to Global Hub Thanos.

**Collected artemis metrics:** `artemis_message_count`, `artemis_messages_added`, `artemis_messages_acknowledged`, `artemis_connection_count`, `artemis_address_memory_usage`, `artemis_consumer_count`.

---

## 10. Module 6 — Network Partition (Advanced)

The chart includes a **disabled** ACM policy `policy-block-spoke-01-federation` that applies a Kubernetes `NetworkPolicy` to the `spoke-01-broker` pod on the NY SNO, blocking all egress except to itself. This simulates a network partition between the NY site and the hub.

Enabling this policy (changing `disabled: false` via a Git commit) causes:
1. `spoke-01-broker` loses its AMQPS connection to `hub-01`
2. Messages produced on `messages.NY.5604` queue on the hub accumulate (consumer detached)
3. Local messages on the spoke on `messages.NY.5603` are unaffected (local queue)
4. Re-enabling federation (reverting the policy) drains the accumulated hub queue to the spoke consumer

This is covered in Module 6 of the Showroom lab guide.
