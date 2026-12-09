# allActiveDirectorySnapshotDiffObjectAttributes

Returns the names of the attributes that changed on one AD object in a snapshot comparison session, once its diff job has succeeded.

## Arguments

| Argument               | Type                                                                                                      | Description                                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| sessionId *(required)* | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Identifier of the snapshot comparison session.          |
| objectId *(required)*  | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | Identifier of the changed AD object within the session. |

## Returns

[String!]!

## Sample

```graphql
query AllActiveDirectorySnapshotDiffObjectAttributes($sessionId: Long!, $objectId: Long!) {
  allActiveDirectorySnapshotDiffObjectAttributes(
    sessionId: $sessionId
    objectId: $objectId
  )
}
```

```json
{
  "sessionId": 0,
  "objectId": 0
}
```

```json
{
  "data": {
    "allActiveDirectorySnapshotDiffObjectAttributes": [
      "example-string"
    ]
  }
}
```
