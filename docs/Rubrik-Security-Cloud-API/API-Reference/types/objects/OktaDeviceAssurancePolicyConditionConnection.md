# OktaDeviceAssurancePolicyConditionConnection

Paginated list of OktaDeviceAssurancePolicyCondition objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaDeviceAssurancePolicyCondition objects matching the request arguments. |
| edges | [[OktaDeviceAssurancePolicyConditionEdge](OktaDeviceAssurancePolicyConditionEdge.md)!]! | List of OktaDeviceAssurancePolicyCondition objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaDeviceAssurancePolicyCondition](OktaDeviceAssurancePolicyCondition.md)!]! | List of OktaDeviceAssurancePolicyCondition objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicyConditions](../../queries/oktaDeviceAssurancePolicyConditions.md)
