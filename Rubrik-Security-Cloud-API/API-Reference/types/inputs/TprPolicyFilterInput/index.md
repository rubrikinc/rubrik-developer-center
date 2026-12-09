# TprPolicyFilterInput

Filter for TPR policies.

## Fields

| Field      | Type                                                                                                              | Description                                                       |
| ---------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| orgs       | [String!]                                                                                                         | Filter policies by organization IDs.                              |
| policyIds  | \[[UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!\]     | Filter policies by policy ID.                                     |
| policyName | String                                                                                                            | Filter policies by policy name.                                   |
| tprRules   | \[[TprRule](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/TprRule/index.md)!\] | Filter policies that contain at least one of the given TPR rules. |
