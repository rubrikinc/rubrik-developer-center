# OktaGroupSchemaConnection

Paginated list of OktaGroupSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                         | Description                                                                                                               |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                         | Total number of OktaGroupSchema objects matching the request arguments.                                                   |
| edges    | \[[OktaGroupSchemaEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGroupSchemaEdge/index.md)!\]! | List of OktaGroupSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaGroupSchema](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGroupSchema/index.md)!\]!         | List of OktaGroupSchema objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                            | General information about this result page.                                                                               |

## Used By

**Queries**

- [query: oktaGroupSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaGroupSchemas/index.md)
