# OktaUserSchemaConnection

Paginated list of OktaUserSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaUserSchema objects matching the request arguments. |
| edges | [[OktaUserSchemaEdge](OktaUserSchemaEdge.md)!]! | List of OktaUserSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaUserSchema](OktaUserSchema.md)!]! | List of OktaUserSchema objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaUserSchemas](../../queries/oktaUserSchemas.md)
