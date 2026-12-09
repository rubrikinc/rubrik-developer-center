# activeDirectorySnapshotComparisonJobSummary

Returns per-change-type counts for a given snapshot comparison session.

## Arguments

| Argument               | Type                                                                                                                                                                   | Description                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| sessionId *(required)* | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                              | Identifier of the snapshot comparison session.          |
| objectTypes            | [String!]                                                                                                                                                              | AD object types to restrict the summary to.             |
| ouPaths                | [String!]                                                                                                                                                              | Organizational-unit paths to restrict the summary to.   |
| searchBy               | [ActiveDirectoryDiffObjectSearchField](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectoryDiffObjectSearchField/index.md) | Field searchText matches against.                       |
| searchText             | String                                                                                                                                                                 | Case-insensitive substring match on the searchBy field. |

## Returns

[ActiveDirectorySnapshotComparisonJobSummary](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJobSummary/index.md)!

## Sample

```graphql
query ActiveDirectorySnapshotComparisonJobSummary($sessionId: Long!) {
  activeDirectorySnapshotComparisonJobSummary(sessionId: $sessionId) {
    addedCount
    deletedCount
    modifiedCount
    movedCount
    totalChanges
  }
}
```

```json
{
  "sessionId": 0
}
```

```json
{
  "data": {
    "activeDirectorySnapshotComparisonJobSummary": {
      "addedCount": 0,
      "deletedCount": 0,
      "modifiedCount": 0,
      "movedCount": 0,
      "totalChanges": 0
    }
  }
}
```
