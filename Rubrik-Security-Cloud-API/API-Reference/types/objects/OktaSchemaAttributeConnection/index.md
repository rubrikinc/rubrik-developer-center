# OktaSchemaAttributeConnection

Paginated list of OktaSchemaAttribute objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                                 | Description                                                                                                                   |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| count    | Int!                                                                                                                                                 | Total number of OktaSchemaAttribute objects matching the request arguments.                                                   |
| edges    | \[[OktaSchemaAttributeEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaSchemaAttributeEdge/index.md)!\]! | List of OktaSchemaAttribute objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaSchemaAttribute](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaSchemaAttribute/index.md)!\]!         | List of OktaSchemaAttribute objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                                    | General information about this result page.                                                                                   |

## Used By

**Queries**

- [query: oktaSchemaAttributes](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaSchemaAttributes/index.md)
