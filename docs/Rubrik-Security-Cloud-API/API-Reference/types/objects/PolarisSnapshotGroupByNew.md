# PolarisSnapshotGroupByNew

Polaris Snapshot data with groupby info applied to it.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| groupByInfo | [PolarisSnapshotGroupByInfo](../unions/PolarisSnapshotGroupByInfo.md)! | The data groupby info. |
| polarisSnapshotConnection | [PolarisSnapshotConnection](PolarisSnapshotConnection.md)! | Paginated snapshot data. |

## Field Arguments

| Field | Argument | Type | Description |
|-------|----------|------|-------------|
| polarisSnapshotConnection | first | Int | Returns the first n elements from the list. |
| polarisSnapshotConnection | after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| polarisSnapshotConnection | last | Int | Returns the last n elements from the list. |
| polarisSnapshotConnection | before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
