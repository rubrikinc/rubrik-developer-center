# startActiveDirectorySnapshotComparison

Starts a job that compares two snapshots of a domain controller and returns a session ID; track it with activeDirectorySnapshotComparisonJobs or activeDirectorySnapshotComparisonJobSummary.

## Arguments

| Argument           | Type                                                                                                                                                                                   | Description                                                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| input *(required)* | [StartActiveDirectorySnapshotComparisonInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/StartActiveDirectorySnapshotComparisonInput/index.md)! | Source and target snapshot references on the domain controller. A download or on-demand SLA Domain must keep local copies at least 24 hours. |

## Returns

[StartActiveDirectorySnapshotComparisonReply](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/StartActiveDirectorySnapshotComparisonReply/index.md)!

## Sample

```graphql
mutation StartActiveDirectorySnapshotComparison($input: StartActiveDirectorySnapshotComparisonInput!) {
  startActiveDirectorySnapshotComparison(input: $input) {
    sessionId
  }
}
```

```json
{
  "input": {
    "source": {},
    "target": {}
  }
}
```

```json
{
  "data": {
    "startActiveDirectorySnapshotComparison": {
      "sessionId": 0
    }
  }
}
```
