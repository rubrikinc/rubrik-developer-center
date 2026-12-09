# OktaBehaviorDetectionConnection

Paginated list of OktaBehaviorDetection objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of OktaBehaviorDetection objects matching the request arguments. |
| edges | [[OktaBehaviorDetectionEdge](OktaBehaviorDetectionEdge.md)!]! | List of OktaBehaviorDetection objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[OktaBehaviorDetection](OktaBehaviorDetection.md)!]! | List of OktaBehaviorDetection objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: oktaBehaviorDetections](../../queries/oktaBehaviorDetections.md)
