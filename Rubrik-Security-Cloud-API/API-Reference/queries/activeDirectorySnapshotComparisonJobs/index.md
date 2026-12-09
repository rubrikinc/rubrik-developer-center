# activeDirectorySnapshotComparisonJobs

Returns a paginated list of the AD snapshot comparison jobs of one domain controller, with optional filters.

## Arguments

| Argument          | Type                                                                                                                                                                            | Description                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| first             | Int                                                                                                                                                                             | Returns the first n elements from the list.                                                                                             |
| after             | String                                                                                                                                                                          | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last              | Int                                                                                                                                                                             | Returns the last n elements from the list.                                                                                              |
| before            | String                                                                                                                                                                          | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| dcId *(required)* | String!                                                                                                                                                                         | Identifier of the domain controller owning the jobs.                                                                                    |
| dateRange         | [TimeRangeInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/TimeRangeInput/index.md)                                                     | Range the job start time must fall within.                                                                                              |
| sessionId         | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)                                                                        | Comparison session to restrict the listing to.                                                                                          |
| phases            | \[[ActiveDirectorySnapshotComparisonPhase](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectorySnapshotComparisonPhase/index.md)!\] | Phases to restrict the listing to.                                                                                                      |
| status            | [SnapshotComparisonJobStatusFilter](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/SnapshotComparisonJobStatusFilter/index.md)                | Status to restrict the listing to.                                                                                                      |

## Returns

[ActiveDirectorySnapshotComparisonJobConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJobConnection/index.md)!

## Sample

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

```json
{
  "dcId": "example-string"
}
```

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
