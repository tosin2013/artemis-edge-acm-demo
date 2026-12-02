# Add a Spoke Site to a Regional Hub

This guide walks a **new operator** through adding an SNO edge cluster (spoke) to an existing
regional hub. It explains not just the steps but *why* each file is where it is and what
happens to your configuration as it flows from Git to the running cluster.

---

## Before you start: the three-layer model

Understanding where your config lives and why prevents the most common mistakes.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  LAYER 1 — Git (this repo)                                                  │
│                                                                             │
│  agnosticd/gcp/vars-multihub-regional.yml   ← AgnosticD reads this to wire │
│                                                the ArgoCD Application values│
│  values-mode2.yaml                          ← Base chart values for Mode 2  │
│  values.yaml                                ← Chart defaults (single-hub)   │
│                                                                             │
│  You DO NOT edit these files per-spoke. The ArgoCD Application's            │
│  helm values override is where per-deployment spoke config lives.           │
└───────────────────────┬─────────────────────────────────────────────────────┘
                        │ ArgoCD pulls from Git · renders Helm chart
                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  LAYER 2 — Regional Hub Cluster (e.g. hub-east)                             │
│                                                                             │
│  Namespace: openshift-gitops                                                │
│    Application/field-content          ← ArgoCD Application (ArgoCD mgmt)   │
│      spec.source.helm.values          ← WHERE YOU ADD THE SPOKE CONFIG      │
│                                                                             │
│  Namespace: artemis                                                         │
│    ActiveMQArtemis/hub-01-broker      ← hub broker CR (ArgoCD-managed)      │
│                                                                             │
│  Namespace: edge-broker-policies      ← ArgoCD-managed, ACM-consumed        │
│    Policy/policy-amq-broker-spoke-999 ← AMQ broker policy for site-999      │
│    Policy/policy-amq-broker-operator-sno                                   │
│    Placement/policy-amq-broker-spoke-999-placement                         │
│    PlacementBinding/...                                                     │
│                                                                             │
│  Namespace: site-999                  ← imperative (you create this)        │
│    Secret/site-999-install-config     ← Hive uses this to build the cluster │
│    Secret/site-999-gcp-creds                                                │
│    Secret/site-999-pull-secret                                              │
│    Secret/site-999-ssh-private-key                                          │
│    ClusterDeployment/site-999         ← imperative (you apply this)         │
│    ManagedCluster/site-999            ← rendered by Helm chart via ArgoCD   │
└───────────────────────┬─────────────────────────────────────────────────────┘
                        │ ACM enforces Policy → ConfigurationPolicy on SNO
                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  LAYER 3 — SNO Edge Cluster (site-999)                                      │
│                                                                             │
│  Namespace: artemis                                                         │
│    Subscription/amq-broker-rhel9      ← operator (from operator policy)     │
│    ActiveMQArtemis/spoke-999-broker   ← broker CR (from broker policy)      │
│    Secret/hub-ca-truststore           ← copied from hub by ACM policy       │
│                                                                             │
│  You never run oc apply on the SNO. ACM enforces everything continuously.  │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Why ACM delivers the broker instead of ArgoCD?**
Running ArgoCD on each lightweight SNO would consume ~2 GB RAM per cluster.
ACM `ConfigurationPolicy` is built into the RHACM agent that's already there.
The hub pushes policy; the agent enforces it. No extra tooling on the edge.

**Why are there two lists (`edgeBrokers` AND `spokeProvisioning.clusters`)?**
They do different things:

| List | Template | What it creates | On which cluster |
|------|----------|----------------|-----------------|
| `edgeBrokers` | `templates/edge-broker-policies.yaml` | ACM `Policy` + `Placement` that deploys the broker | Hub (enforced on SNO by ACM) |
| `spokeProvisioning.clusters` | `templates/spoke-cluster-deployments.yaml` | `ManagedCluster` + `install-config` Secret (Hive provisions the OCP cluster) | Hub |

You need both. `edgeBrokers` without `spokeProvisioning.clusters` means the broker
policy exists but there is no cluster for it to target. The reverse means a cluster
is provisioned but no broker is deployed.

---

## Naming convention — couple these or federation breaks

Replace `999` with your own value consistently in every location below.
Using different values in different places causes the ACM Placement label
selector to miss the cluster and the broker to never deploy.

| What you set | Where | Coupled to |
|-------------|-------|-----------|
| `name: site-999` | `spokeProvisioning.clusters` | ClusterDeployment name, namespace name, ManagedCluster name |
| `region: "999"` | `spokeProvisioning.clusters` | ACM label `edge-region=999` on the ManagedCluster |
| `name: spoke-999` | `edgeBrokers` | ACM Policy name, broker CR name (`spoke-999-broker`) |
| `region: "999"` | `edgeBrokers` | ACM Placement selector `edge-region=999`, AMQ address `messages.999.*` |

The region code drives the message address namespace: all AMQ messages for
this site flow on `messages.999.*`. Once a cluster is provisioned and
producing/consuming on these addresses, changing the region code is a
breaking change.

---

## Step-by-step

### Step 1 — Add the spoke to the ArgoCD Application values

**Where:** ArgoCD Application `field-content` in namespace `openshift-gitops` on the
**regional hub** (not the Global Hub). Edit its Helm values override — not a file on disk.

Log into the regional hub:

```bash
export KUBECONFIG=~/Development/agnosticd-v2-output/east-pjdml/auth/kubeconfig
oc get application field-content -n openshift-gitops -o jsonpath='{.spec.source.helm.values}'
```

Patch it with your new spoke appended to both lists:

```bash
oc patch application field-content -n openshift-gitops --type=merge -p '
{
  "spec": {
    "source": {
      "helm": {
        "values": "spokeProvisioning:\n  enabled: true\n  clusters:\n    - name: site-999\n      region: \"999\"\nedgeBrokers:\n  - name: spoke-999\n    region: \"999\"\n    hubConnections:\n      - hub: hub-01\n        autoStart: true\n"
      }
    }
  }
}'
```

**What this creates on the hub after ArgoCD syncs:**

```
Namespace: openshift-gitops
  ManagedCluster/site-999                         ← RHACM cluster registration object

Namespace: site-999  (created by chart)
  Secret/site-999-install-config                  ← OpenShift install-config.yaml
                                                     (OCP version, base domain, SSH key)
  ManagedClusterClaim/site-999                    ← pulls cluster into the default ClusterSet

Namespace: edge-broker-policies  (already exists from initial chart deploy)
  Policy/policy-amq-broker-spoke-999              ← enforces spoke-999-broker CR on SNO
  Placement/policy-amq-broker-spoke-999-placement ← targets clusters with edge-region=999
  PlacementBinding/policy-amq-broker-spoke-999-binding
```

> **Why does the chart create `site-999-install-config`?**
> The Helm template `templates/spoke-cluster-deployments.yaml` renders an
> `install-config.yaml` from your `spokeProvisioning` values (base domain, GCP region,
> OCP version, SSH key, machine types). Hive reads this secret to know what cluster
> to build. Without it, Hive's `ClusterDeployment` cannot proceed.

Trigger a sync and confirm:

```bash
oc annotate application field-content -n openshift-gitops argocd.argoproj.io/refresh=hard
oc get managedcluster site-999
oc get secret site-999-install-config -n site-999
oc get policy policy-amq-broker-spoke-999 -n edge-broker-policies
```

---

### Step 2 — Create the per-site secrets (imperative, not in Git)

These secrets hold real credentials and must **never** go in Git. Create them in
namespace `site-999` on the **regional hub**:

```
Namespace: site-999 (on regional hub)
  Secret/site-999-gcp-creds         key: osServiceAccount.json  ← GCP service account JSON
  Secret/site-999-pull-secret       key: .dockerconfigjson      ← Red Hat pull secret
  Secret/site-999-ssh-private-key   key: ssh-privatekey         ← SSH key for cluster nodes
```

```bash
# GCP service account key
oc create secret generic site-999-gcp-creds \
  --from-file=osServiceAccount.json=~/Development/agnosticd-v2-secrets/gcp-key-pjdml.json \
  -n site-999

# Pull secret (download from console.redhat.com/openshift/install/pull-secret)
oc create secret generic site-999-pull-secret \
  --from-file=.dockerconfigjson=~/pull-secret.json \
  --type=kubernetes.io/dockerconfigjson \
  -n site-999

# SSH key pair (generate or reuse)
ssh-keygen -t ed25519 -f /tmp/site-999-key -N ""
oc create secret generic site-999-ssh-private-key \
  --from-file=ssh-privatekey=/tmp/site-999-key \
  -n site-999
```

**Why are these imperative and not in the chart?**
Helm templates are stored in Git. Credentials in Git is a security violation
(constitution rule 4). These secrets are created once per site by an operator
with the right credentials, then managed outside the chart lifecycle.

Also check that the hub CA truststore exists in `edge-broker-policies`.
The SNO spoke broker needs this to verify the hub's AMQPS route:

```bash
oc get secret hub-ca-truststore -n edge-broker-policies
```

If missing:

```bash
# Extract the hub service CA and create the PKCS12 truststore
# (the hub CA signs the amqps-acceptor-ptls serving cert)
oc get secret hub-ca-truststore -n edge-broker-policies \
  || oc create secret generic hub-ca-truststore \
       --from-literal=trustStorePassword=password \
       -n edge-broker-policies
```

---

### Step 3 — Apply the Hive ClusterDeployment (imperative)

The `ClusterDeployment` tells Hive to provision the OCP cluster.
**This is not in the Helm chart** — it is applied once by an operator
because Hive owns the cluster lifecycle and you don't want ArgoCD to
delete and re-create it on every sync.

```
Namespace: site-999 (on regional hub)
  ClusterDeployment/site-999    ← Hive reads this + site-999-install-config
                                   to provision the SNO
```

```yaml
# File: /tmp/site-999-clusterdeployment.yaml
apiVersion: hive.openshift.io/v1
kind: ClusterDeployment
metadata:
  name: site-999
  namespace: site-999
spec:
  baseDomain: pjdml.gcp.redhatworkshops.io   # ← your sandbox base domain
  clusterName: site-999
  controlPlaneConfig:
    servingCertificates: {}
  installAttemptsLimit: 1
  installed: false
  platform:
    gcp:
      credentialsSecretRef:
        name: site-999-gcp-creds
      region: us-east1                        # ← hub's GCP region
  provisioning:
    installConfigSecretRef:
      name: site-999-install-config           # ← rendered by Helm chart in Step 1
    sshPrivateKeySecretRef:
      name: site-999-ssh-private-key
    imageSetRef:
      name: img4.22.12-x86-64-appsub
  pullSecretRef:
    name: site-999-pull-secret
```

```bash
oc apply -f /tmp/site-999-clusterdeployment.yaml
```

Watch provisioning (takes 30–45 minutes):

```bash
oc get clusterdeployment site-999 -n site-999 -w
# Done when: INSTALLED=true
```

---

### Step 4 — Label the ManagedCluster so ACM Placements select it

After the cluster joins RHACM it appears as a `ManagedCluster`. The ACM
Placements rendered by the Helm chart use label selectors. Without these
labels the policies never reach the SNO.

```
Cluster scope (on regional hub)
  ManagedCluster/site-999    labels:
    sites=edge-sno           ← selects: policy-amq-broker-operator-sno (all SNOs)
    edge-region=999          ← selects: policy-amq-broker-spoke-999 (this SNO only)
    fleet=amq                ← future fleet-level policies
```

```bash
oc label managedcluster site-999 \
  sites=edge-sno \
  edge-region=999 \
  fleet=amq
```

Verify placement is now satisfied:

```bash
oc get placementdecision -n edge-broker-policies \
  -l cluster.open-cluster-management.io/placement=policy-amq-broker-spoke-999-placement
# Should show: site-999
```

---

### Step 5 — Wait for AMQ to arrive on the SNO

You do not apply anything to the SNO. ACM delivers everything:

```
On site-999 (SNO) — ACM enforces these:

Namespace: artemis
  Subscription/amq-broker-rhel9           ← from policy-amq-broker-operator-sno
  OperatorGroup/amq-broker-og             ← from policy-amq-broker-operator-sno
  ActiveMQArtemis/spoke-999-broker        ← from policy-amq-broker-spoke-999
  Secret/hub-ca-truststore                ← copied from hub edge-broker-policies ns
                                             by policy hub-ca-truststore-spoke-999
```

Watch from the hub:

```bash
# Policy compliance — both should be Compliant
oc get policy -n edge-broker-policies
# NAME                              REMEDIATION   COMPLIANCE
# policy-amq-broker-operator-sno   enforce       Compliant
# policy-amq-broker-spoke-999       enforce       Compliant

# Broker pod on the SNO (via hub)
oc get pod -n artemis \
  --context=site-999 \
  -l ActiveMQArtemis=spoke-999-broker
# NAME                      READY   STATUS    RESTARTS
# spoke-999-broker-ss-0     1/1     Running   0
```

---

### Step 6 — Verify federation

The spoke broker initiates an outbound AMQPS connection to the hub on port 443.
Verify it reached the hub:

```bash
# From the regional hub — check hub-01 connection count
oc exec -n artemis hub-01-broker-ss-0 -- \
  /opt/amq/bin/artemis consumer \
  --url tcp://localhost:61616 \
  --user admin --password admin \
  --destination "activemq.management.getConnectors" 2>/dev/null | grep site-999

# Or check the hub broker web console → Connections tab
# URL: https://hub-01-broker-wconsj-0-svc-rte-artemis.apps.hub-east.pjdml.gcp.redhatworkshops.io
```

Send a test message on the hub and consume it from the spoke:

```bash
# Produce on hub (messages.999.5603 — bridge push to spoke)
oc exec -n artemis hub-01-broker-ss-0 -- \
  /opt/amq/bin/artemis producer \
  --url tcp://localhost:61616 \
  --user admin --password admin \
  --message-count 1 \
  --destination "messages.999.5603" \
  --message "hello from hub"

# Consume on spoke (SNO)
oc exec -n artemis spoke-999-broker-ss-0 \
  --context=site-999 -- \
  /opt/amq/bin/artemis consumer \
  --url tcp://localhost:61616 \
  --user admin --password admin \
  --message-count 1 \
  --destination "messages.999.5603"
# Output: hello from hub
```

For `messages.999.5604` (federation pull from hub), the consumer on the spoke
connects to the hub queue directly — see [AMQ Architecture](amq-architecture.md#3-address-scheme).

---

## Full config-to-cluster path summary

```
YOU EDIT / APPLY                       CREATED ON HUB              ENFORCED ON SNO
─────────────────────────────────────  ──────────────────────────  ──────────────────────────────
ArgoCD Application field-content       ManagedCluster/site-999     (cluster registration)
  spec.source.helm.values              Secret/site-999-            (Hive install config)
    spokeProvisioning.clusters           install-config
    edgeBrokers                        Policy/policy-amq-          Subscription/amq-broker-rhel9
                                         broker-operator-sno       OperatorGroup/amq-broker-og
                                       Policy/policy-amq-          ActiveMQArtemis/
                                         broker-spoke-999            spoke-999-broker
                                                                   Secret/hub-ca-truststore

Secret/site-999-gcp-creds (you)        (stays in site-999 ns)      (Hive reads directly)
Secret/site-999-pull-secret (you)
Secret/site-999-ssh-private-key (you)

ClusterDeployment/site-999 (you)       (Hive provisions SNO)       (becomes site-999 cluster)

oc label managedcluster site-999 \     (label on ManagedCluster)   Placements now select
  sites=edge-sno edge-region=999                                     site-999 → policies fire
```

---

## What NOT to do

| Don't | Why |
|-------|-----|
| Edit `values.yaml` or `values-mode2.yaml` in the repo per-spoke | These are chart defaults shared by all deployments. Per-deployment config goes in the ArgoCD Application helm values override. |
| `oc apply` broker manifests directly on the SNO | ACM will overwrite them. Everything on the SNO goes through ACM policy. |
| Add `ClusterDeployment` to the Helm chart | ArgoCD would delete and re-create it on every sync, destroying the cluster. Hive owns the cluster lifecycle. |
| Bind `ztp-policies` ApplicationSet | This would sync the full hub chart to every SNO — the chart is designed for hub clusters, not edge SNOs. |
| Use different region codes in `edgeBrokers` vs `spokeProvisioning.clusters` | The ACM Placement label selector `edge-region=X` must match exactly. Mismatches mean the broker policy never targets the cluster. |
