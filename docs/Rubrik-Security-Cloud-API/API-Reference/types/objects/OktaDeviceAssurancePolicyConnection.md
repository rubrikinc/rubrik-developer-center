# OktaDeviceAssurancePolicyConnection

Paginated list of OktaDeviceAssurancePolicy objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaDeviceAssurancePolicy objects matching the request arguments. |
| edges | [[OktaDeviceAssurancePolicyEdge](OktaDeviceAssurancePolicyEdge.md)!]! | List of OktaDeviceAssurancePolicy objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaDeviceAssurancePolicy](OktaDeviceAssurancePolicy.md)!]! | List of OktaDeviceAssurancePolicy objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicies](../../queries/oktaDeviceAssurancePolicies.md)
