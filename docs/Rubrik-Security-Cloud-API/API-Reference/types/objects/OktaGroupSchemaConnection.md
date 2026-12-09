# OktaGroupSchemaConnection

Paginated list of OktaGroupSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaGroupSchema objects matching the request arguments. |
| edges | [[OktaGroupSchemaEdge](OktaGroupSchemaEdge.md)!]! | List of OktaGroupSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaGroupSchema](OktaGroupSchema.md)!]! | List of OktaGroupSchema objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaGroupSchemas](../../queries/oktaGroupSchemas.md)
