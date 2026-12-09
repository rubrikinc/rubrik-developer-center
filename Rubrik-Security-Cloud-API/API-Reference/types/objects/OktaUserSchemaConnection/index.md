# OktaUserSchemaConnection

Paginated list of OktaUserSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field    | Type                                                                                                                                       | Description                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| count    | Int!                                                                                                                                       | Total number of OktaUserSchema objects matching the request arguments.                                                   |
| edges    | \[[OktaUserSchemaEdge](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaUserSchemaEdge/index.md)!\]! | List of OktaUserSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes    | \[[OktaUserSchema](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaUserSchema/index.md)!\]!         | List of OktaUserSchema objects.                                                                                          |
| pageInfo | [PageInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PageInfo/index.md)!                          | General information about this result page.                                                                              |

## Used By

**Queries**

- [query: oktaUserSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaUserSchemas/index.md)
