# K8sProtectionSetSummary

Supported in v9.1+ Key properties of a Kubernetes protection set.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| customResourceDependencies | [[CustomResourceDependency](CustomResourceDependency.md)!]! | Supported in v9.6+ Custom Resource dependency list. Present for rsType "application" only. |
| definition | String! | Required. Supported in v9.1+ Definition of the Kubernetes protection set. |
| hookConfigs | [String!]! | Supported in v9.1+ |
| id | String! | Required. Supported in v9.1+ ID of the Kubernetes protection set. |
| isArchived | Boolean | Whether the Kubernetes protection set has been deleted and is kept by the Rubrik cluster only for its existing snapshots. |
| kubernetesClusterUuid | String! | Required. Supported in v9.1+ ID of the Kubernetes cluster to which the protection set belongs. |
| kubernetesNamespace | String | Supported in v9.1+ v9.1-v9.5: Kubernetes namespace to which the protection set belongs. v9.6+: Kubernetes namespace to which the protection set belongs. Present for rsType "namespace" only. |
| labelSelector | [CdmLabelSelector](CdmLabelSelector.md) | Supported in v9.6+ v9.6: Label selector for entry-point workload filtering. Present for rsType "application" only. v9.7: Namespace label selector. Present for rsType "application" only. |
| name | String! | Required. Supported in v9.1+ Name of the Kubernetes protection set. |
| namespaceExcludePatterns | [String!]! | Supported in v9.6+ Namespace exclusion patterns. Present for rsType "application" only. |
| namespaceIncludePatterns | [String!]! | Supported in v9.6+ Namespace names or patterns included in an Application Protection Set. Present for rsType "application" only. |
| rsType | String! | Required. Supported in v9.1+ v9.1-v9.5: Type of the Kubernetes protection set. v9.6+: Type of the Kubernetes protection set. One of: namespace, cluster, application. |
| slaProtection | [SlaProtection](SlaProtection.md) | How the Kubernetes protection set is protected, computed by the Rubrik cluster from the stored effective SLA Domain of the protection set, including an SLA Domain inherited from the cluster. Use this, not effectiveSlaDomainId or configuredSlaDomainId, to display the protection of the protection set. |

## Used By

**Mutations**

- [mutation: addK8sProtectionSet](../../mutations/addK8sProtectionSet.md)
