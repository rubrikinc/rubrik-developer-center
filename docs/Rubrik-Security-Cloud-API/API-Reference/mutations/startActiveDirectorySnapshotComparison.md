# startActiveDirectorySnapshotComparison

Starts a job that compares two snapshots of a domain controller and returns a session ID; track it with activeDirectorySnapshotComparisonJobs or activeDirectorySnapshotComparisonJobSummary.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| input *(required)* | [StartActiveDirectorySnapshotComparisonInput](../types/inputs/StartActiveDirectorySnapshotComparisonInput.md)! | Source and target snapshot references on the domain controller. A download or on-demand SLA Domain must keep local copies at least 24 hours. |

## Returns

[StartActiveDirectorySnapshotComparisonReply](../types/objects/StartActiveDirectorySnapshotComparisonReply.md)!

## Sample

=== "Query"

    ```graphql
    mutation StartActiveDirectorySnapshotComparison($input: StartActiveDirectorySnapshotComparisonInput!) {
      startActiveDirectorySnapshotComparison(input: $input) {
        sessionId
      }
    }
    ```

=== "Variables"

    ```json
    {
      "input": {
        "source": {},
        "target": {}
      }
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "startActiveDirectorySnapshotComparison": {
          "sessionId": 0
        }
      }
    }
    ```
