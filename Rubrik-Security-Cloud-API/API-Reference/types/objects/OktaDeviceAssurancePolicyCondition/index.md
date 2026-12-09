# OktaDeviceAssurancePolicyCondition

A single condition of a device assurance policy. The field is the path to the condition inside the policy and the value holds what the condition requires.

## Fields

| Field | Type       | Description                                     |
| ----- | ---------- | ----------------------------------------------- |
| field | [String!]! | The path to the condition, one entry per level. |
| value | [String!]! | The values the condition requires.              |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicyConditions](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaDeviceAssurancePolicyConditions/index.md) *(via connection)*
