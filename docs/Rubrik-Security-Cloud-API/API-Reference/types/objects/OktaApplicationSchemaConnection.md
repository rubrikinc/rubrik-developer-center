# OktaApplicationSchemaConnection

Paginated list of OktaApplicationSchema objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaApplicationSchema objects matching the request arguments. |
| edges | [[OktaApplicationSchemaEdge](OktaApplicationSchemaEdge.md)!]! | List of OktaApplicationSchema objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaApplicationSchema](OktaApplicationSchema.md)!]! | List of OktaApplicationSchema objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaApplicationSchemas](../../queries/oktaApplicationSchemas.md)
