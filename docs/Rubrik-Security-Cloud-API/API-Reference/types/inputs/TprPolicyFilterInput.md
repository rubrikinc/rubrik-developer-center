# TprPolicyFilterInput

Filter for TPR policies.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| orgs | [String!] | Filter policies by organization IDs. |
| policyIds | [[UUID](../scalars/UUID.md)!] | Filter policies by policy ID. |
| policyName | String | Filter policies by policy name. |
| tprRules | [[TprRule](../enums/TprRule.md)!] | Filter policies that contain at least one of the given TPR rules. |
