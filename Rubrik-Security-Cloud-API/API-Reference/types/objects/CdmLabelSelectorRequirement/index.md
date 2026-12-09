# CdmLabelSelectorRequirement

Supported in v9.6+ v9.6: A label selector requirement for matching workloads by key, operator, and values. v9.7: A label selector requirement on a namespace label.

## Fields

| Field    | Type       | Description                                                                                             |
| -------- | ---------- | ------------------------------------------------------------------------------------------------------- |
| key      | String!    | Required. Supported in v9.6+ The label key.                                                             |
| operator | String!    | Required. Supported in v9.6+ The operator. One of: In, NotIn, Exists, DoesNotExist.                     |
| values   | [String!]! | List of string values for the label selector requirement. The operator is applied against these values. |

## Used By

**Referenced by**

- [CdmLabelSelector.matchExpressions](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmLabelSelector/index.md)
