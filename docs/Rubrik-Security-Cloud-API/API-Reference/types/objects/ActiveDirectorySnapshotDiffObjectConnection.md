# ActiveDirectorySnapshotDiffObjectConnection

Paginated list of ActiveDirectorySnapshotDiffObject objects. Each page of the results includes at most 1000 entries. Query the `pageInfo.hasNextPage` field to know whether all objects were returned.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| count | Int! | Total number of ActiveDirectorySnapshotDiffObject objects matching the request arguments. |
| edges | [[ActiveDirectorySnapshotDiffObjectEdge](ActiveDirectorySnapshotDiffObjectEdge.md)!]! | List of ActiveDirectorySnapshotDiffObject objects with additional pagination information. Use `nodes` if per-object cursors are not needed. |
| nodes | [[ActiveDirectorySnapshotDiffObject](ActiveDirectorySnapshotDiffObject.md)!]! | List of ActiveDirectorySnapshotDiffObject objects. |
| pageInfo | [PageInfo](PageInfo.md)! | General information about this result page. |

## Used By

**Queries**

- [query: activeDirectorySnapshotDiffJobObjects](../../queries/activeDirectorySnapshotDiffJobObjects.md)
