# OktaDeviceAssurancePolicyConnection

Paginated list of OktaDeviceAssurancePolicy objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                                             | Description                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                                             | Total number of OktaDeviceAssurancePolicy objects matching the request arguments.                                                   |
| edges    | \[[OktaDeviceAssurancePolicyEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaDeviceAssurancePolicyEdge/index.md)!\]! | List of OktaDeviceAssurancePolicy objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaDeviceAssurancePolicy](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaDeviceAssurancePolicy/index.md)!\]!         | List of OktaDeviceAssurancePolicy objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                                | General information about this result page.                                                                                         |

## Used By

**Queries**

- [query: oktaDeviceAssurancePolicies](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaDeviceAssurancePolicies/index.md)
