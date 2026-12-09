# CdmLabelSelector

Supported in v9.6+ v9.6: A Kubernetes-style label selector for entry-point workload filtering. v9.7: A Kubernetes-style label selector, evaluated against namespace labels.

## Fields

| Field            | Type                                                                                                                                                         | Description                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| matchExpressions | \[[CdmLabelSelectorRequirement](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmLabelSelectorRequirement/index.md)!\]! | List of label selector requirements. All requirements must be satisfied for a match. |
| matchLabels      | String                                                                                                                                                       | Supported in v9.6+ JSON-encoded map of label key-value pairs that must all match.    |

## Used By

**Referenced by**

- [K8sProtectionSetSummary.labelSelector](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/K8sProtectionSetSummary/index.md)
