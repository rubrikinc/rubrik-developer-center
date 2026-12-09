# activeDirectorySnapshotComparisonJobSummary

Returns per-change-type counts for a given snapshot comparison session.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| sessionId *(required)* | [Long](../types/scalars/Long.md)! | Identifier of the snapshot comparison session. |
| objectTypes | [String!] | AD object types to restrict the summary to. |
| ouPaths | [String!] | Organizational-unit paths to restrict the summary to. |
| searchBy | [ActiveDirectoryDiffObjectSearchField](../types/enums/ActiveDirectoryDiffObjectSearchField.md) | Field searchText matches against. |
| searchText | String | Case-insensitive substring match on the searchBy field. |

## Returns

[ActiveDirectorySnapshotComparisonJobSummary](../types/objects/ActiveDirectorySnapshotComparisonJobSummary.md)!

## Sample

=== "Query"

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

=== "Variables"

    ```json
    {
      "sessionId": 0
    }
    ```

=== "Example Response"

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
