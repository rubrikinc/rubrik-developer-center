# OktaApplicationSchemaConnection

Paginated list of OktaApplicationSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                                     | Description                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                                     | Total number of OktaApplicationSchema objects matching the request arguments.                                                   |
| edges    | \[[OktaApplicationSchemaEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaApplicationSchemaEdge/index.md)!\]! | List of OktaApplicationSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaApplicationSchema](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaApplicationSchema/index.md)!\]!         | List of OktaApplicationSchema objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                        | General information about this result page.                                                                                     |

## Used By

**Queries**

- [query: oktaApplicationSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaApplicationSchemas/index.md)
