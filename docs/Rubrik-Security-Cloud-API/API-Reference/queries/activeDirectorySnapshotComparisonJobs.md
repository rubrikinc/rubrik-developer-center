# activeDirectorySnapshotComparisonJobs

Returns a paginated list of the AD snapshot comparison jobs of one domain controller, with optional filters.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| dcId *(required)* | String! | Identifier of the domain controller owning the jobs. |
| dateRange | [TimeRangeInput](../types/inputs/TimeRangeInput.md) | Range the job start time must fall within. |
| sessionId | [Long](../types/scalars/Long.md) | Comparison session to restrict the listing to. |
| phases | [[ActiveDirectorySnapshotComparisonPhase](../types/enums/ActiveDirectorySnapshotComparisonPhase.md)!] | Phases to restrict the listing to. |
| status | [SnapshotComparisonJobStatusFilter](../types/enums/SnapshotComparisonJobStatusFilter.md) | Status to restrict the listing to. |

## Returns

[ActiveDirectorySnapshotComparisonJobConnection](../types/objects/ActiveDirectorySnapshotComparisonJobConnection.md)!

## Sample

=== "Query"

    ```graphql
    query ActiveDirectorySnapshotComparisonJobs($dcId: String!) {
      activeDirectorySnapshotComparisonJobs(
        dcId: $dcId
        first: 10
      ) {
        nodes {
          dcId
          phase
          sessionId
          startTime
          status
        }
        pageInfo {
          hasNextPage
          endCursor
        }
      }
    }
    ```

=== "Variables"

    ```json
    {
      "dcId": "example-string"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "activeDirectorySnapshotComparisonJobs": {
          "nodes": [
            [
              {
                "dcId": "example-string",
                "phase": "ACTIVE_DIRECTORY_SNAPSHOT_COMPARISON_PHASE_UNSPECIFIED",
                "sessionId": 0,
                "startTime": "2024-01-01T00:00:00.000Z",
                "status": "CANCELED"
              }
            ]
          ],
          "pageInfo": {
            "endCursor": "example-string",
            "hasNextPage": true,
            "hasPreviousPage": true,
            "startCursor": "example-string"
          }
        }
      }
    }
    ```
