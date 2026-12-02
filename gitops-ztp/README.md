# Cluster Power Manager GitOps policies

An ACM `PolicyGenerator` that installs Cluster Power Manager (CPM) with OLMv0,
creates the CPM custom resources and verifies the per-node `PowerNodeState`. For
what the CPM resources mean, see the [main README](../README.md).

The layout follows the [telco-reference ACM PolicyGenerator
examples](https://github.com/openshift-kni/telco-reference/tree/main/telco-ran/configuration/acmpolicygenerator),
which also cover the ArgoCD plugin setup and how to patch lists in source CRs.
The `PolicyGenerator` is rendered by the [ACM policy-generator](https://github.com/stolostron/policy-generator-plugin) kustomize plugin; do not apply it to the hub directly.

## Layout

| Path | Purpose |
|---|---|
| `cpm.yaml` | The `PolicyGenerator`: six policies sharing one `Placement` and `PlacementBinding`. |
| `kustomization.yaml` | Lists `cpm.yaml` as generator, and `ns.yaml` and `template-values/` as resources. |
| `ns.yaml` | The hub policy namespace (`ztp-cpm`) and its `ManagedClusterSetBinding`. |
| `reference-crs/` | The source CRs that `cpm.yaml` references. |
| `template-values/` | `cpm-hardware-types-configmap`: the per-hardware-class values read by the hub templates in `cpm.yaml`. |

## Prerequisites

- An ACM hub that supports `PolicyGenerator` (ACM 2.10 or later), with the
  policy-generator kustomize plugin installed in the GitOps repo server, as
  described in the [telco-reference ArgoCD setup](https://github.com/openshift-kni/telco-reference/tree/main/telco-ran/configuration/argocd).
- OpenShift managed clusters with OLMv0 and a catalog that provides the
  `cluster-power-manager` package. `reference-crs/CpmSubscription.yaml` defaults
  to the `redhat-operators-disconnected` catalog in `openshift-marketplace` and
  the `dev-preview-stable` channel; change `spec.source`, `spec.sourceNamespace`
  and `spec.channel` to match your catalog.
- Kubelet with the static CPU manager and a `reservedSystemCPUs` value that
  matches the `reservedCPUs` of the node's class in
  `cpm-hardware-types-configmap` (for example `cpuManagerPolicy: "static"` and
  `reservedSystemCPUs: "0,1"`).
- Any other CPU power-management component, such as the
  cluster-node-tuning-operator `[cpu]` and `[uncore]` plugins, configured not to
  conflict with CPM.
- Node Feature Discovery is optional. Nothing here depends on it.

## Select the managed clusters

The policies are placed on managed clusters labelled `cpm=true`:

```console
oc label managedcluster <cluster-name> cpm=true --overwrite
```

The cluster label only selects clusters. Which node gets which profile is
decided by the node selectors in the ConfigMap, which in this example match
node labels, described below. If your hub uses a different cluster set or
namespace, update `policyDefaults.placement`, `policyDefaults.namespace`,
`ns.yaml` and the namespace of
`template-values/cpm-hardware-types-configmap.yaml` together.

## Hardware classes and node labels

The tuning values and node selectors come from `cpm-hardware-types-configmap`,
which the hub templates in `cpm.yaml` read. Each class has the entries
`<class>-shared-pstates`, `<class>-shared-cstates`,
`<class>-performance-pstates`, `<class>-performance-cstates`,
`<class>-performance-cpu-capacity`, `<class>-reserved-cpus`,
`<class>-shared-node-selector`,
`<class>-performance-node-selector` and
`<class>-power-node-config-node-selector`, each a JSON value. A node selector
is a label selector with either `matchLabels` or `matchExpressions`; the
example uses `matchExpressions` for the shared profile and `matchLabels` for
the others. An empty selector matches all nodes. The ConfigMap must be in the
policy namespace (`ztp-cpm` here) and contain every key referenced in the `cpm`
`PolicyGenerator`. The source CRs in `reference-crs/` list the available fields,
commented out; leave a tuning field out of an entry to keep its default.

In these examples, a class is a group of nodes with the same CPU hardware,
selected by the node label `cpm-hardware-class=<class>`. Here, each class has
its own `shared-<class>` and `performance-<class>` PowerProfiles and
`shared-config-<class>` PowerNodeConfig. The validator derives a node's class
from that label, so nodes need it even if you change the selectors.

The class name appears in the ConfigMap keys and values (the `powerProfile` of
`<class>-reserved-cpus` and the selectors) and in the object names and template
keys of the `cpm.yaml` patches. Change it in all of them when you rename a class.

ACM does not copy ManagedCluster labels to nodes, and nothing in this example
sets node labels. Set both labels on the nodes yourself, for example in
`nodes[].nodeLabels` of the ClusterInstance, through NFD, or with your own
policy:

- `feature.node.kubernetes.io/power-node=true` selects the nodes that run the
  Power Node Agent, through `spec.powerNodeSelector` in `PowerConfig.yaml`. Label
  only the nodes where you want CPM.
- `cpm-hardware-class=<class>` selects the nodes that get the class's
  PowerProfiles and PowerNodeConfig.

To run the Power Node Agent on all workers instead, set `spec.powerNodeSelector`
in `PowerConfig.yaml` to `node-role.kubernetes.io/worker: ""`. The validator
policy checks only nodes labelled `feature.node.kubernetes.io/power-node=true`,
so keep that label on the nodes you want checked.

The PowerProfiles and PowerNodeConfig are created whether or not any node
matches their selector, and the policies stay compliant. The validator policy
reports a power node whose `cpm-hardware-class` is missing or is not a defined
class. Nodes without the power-node label are not checked. `reservedCPUs` is
per class, so clusters of one class cannot differ.

## Policies and order

All policies are `inform`; TALM enforces them in a `ClusterGroupUpgrade`.
Outside TALM, switch `remediationAction` to `enforce` and consider enabling
`orderPolicies` in `cpm.yaml`. TALM orders the policies by the
`ran.openshift.io/ztp-deploy-wave` annotation, set per policy with
`policyAnnotations`.

| Policy | Wave | Action |
|---|---|---|
| `cpm-olm-install` | 2 | Create the `power-manager` namespace, OperatorGroup and Subscription. |
| `cpm-olm-install-status` | 2 | Verify the OLM installation. |
| `cpm-power-config` | 4 | Create the `PowerConfig` and start the node agent. |
| `cpm-power-profiles` | 5 | Create the shared and performance PowerProfiles of each class. |
| `cpm-power-node-config` | 6 | Create the PowerNodeConfig of each class. |
| `cpm-power-node-state-validator` | 10000 | Verify that each power node has a `PowerNodeState` whose status references its class's pools and profiles. |

## Render and verify

Point the ArgoCD application at this directory, as in telco-reference. To render
locally with the plugin installed:

```console
kustomize build --enable-alpha-plugins gitops-ztp -o /tmp/cpm-policies
```

The hub templates are resolved on the hub, so the local render shows the
`{{hub ...}}` strings unresolved.

Check compliance on the hub and the node state on a managed cluster:

```console
oc get policy -n ztp-cpm
oc get pns <node-name>-power-state -n power-manager -o yaml
```

The validator only checks that the `PowerNodeState` exists and references the
class's pools and profiles. It does not check CPU IDs, profile config strings or
error lists; inspect those in the `PowerNodeState` status.
