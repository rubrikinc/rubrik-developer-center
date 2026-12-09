# OktaDeviceAssurancePolicyConditionConnection

Paginated list of OktaDeviceAssurancePolicyCondition objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                                                               | Description                                                                                                                                  |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                                                               | Total number of OktaDeviceAssurancePolicyCondition objects matching the request arguments.                                                   |
| edges    | \[[OktaDeviceAssurancePolicyConditionEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaDeviceAssurancePolicyConditionEdge/index.md)!\]! | List of OktaDeviceAssurancePolicyCondition objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaDeviceAssurancePolicyCondition](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaDeviceAssurancePolicyCondition/index.md)!\]!         | List of OktaDeviceAssurancePolicyCondition objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                                                  | General information about this result page.                                                                                                  |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicyConditions](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaDeviceAssurancePolicyConditions/index.md)
