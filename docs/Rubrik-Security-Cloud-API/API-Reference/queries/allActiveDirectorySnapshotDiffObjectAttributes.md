# allActiveDirectorySnapshotDiffObjectAttributes

Returns the names of the attributes that changed on one AD object in a snapshot comparison session, once its diff job has succeeded.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| sessionId *(required)* | [Long](../types/scalars/Long.md)! | Identifier of the snapshot comparison session. |
| objectId *(required)* | [Long](../types/scalars/Long.md)! | Identifier of the changed AD object within the session. |

## Returns

[String!]!

## Sample

=== "Query"

    ```graphql
    query AllActiveDirectorySnapshotDiffObjectAttributes($sessionId: Long!, $objectId: Long!) {
      allActiveDirectorySnapshotDiffObjectAttributes(
        sessionId: $sessionId
        objectId: $objectId
      )
    }
    ```

=== "Variables"

    ```json
    {
      "sessionId": 0,
      "objectId": 0
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "allActiveDirectorySnapshotDiffObjectAttributes": [
          "example-string"
        ]
      }
    }
    ```
