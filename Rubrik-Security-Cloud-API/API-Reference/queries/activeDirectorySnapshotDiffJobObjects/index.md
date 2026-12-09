# activeDirectorySnapshotDiffJobObjects

Returns a paginated list of AD objects that changed in a snapshot comparison session.

## Arguments

| Argument               | Type                                                                                                                                                                   | Description                                                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| first                  | Int                                                                                                                                                                    | Returns the first n elements from the list.                                                                                             |
| after                  | String                                                                                                                                                                 | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last                   | Int                                                                                                                                                                    | Returns the last n elements from the list.                                                                                              |
| before                 | String                                                                                                                                                                 | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| sessionId *(required)* | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                              | Identifier of the snapshot comparison session.                                                                                          |
| objectTypes            | [String!]                                                                                                                                                              | AD object types to restrict the listing to.                                                                                             |
| ouPaths                | [String!]                                                                                                                                                              | Organizational-unit paths to restrict the listing to.                                                                                   |
| changeTypes            | \[[ActiveDirectoryDriftChangeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectoryDriftChangeType/index.md)!\]        | Change types to restrict the listing to.                                                                                                |
| searchBy               | [ActiveDirectoryDiffObjectSearchField](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectoryDiffObjectSearchField/index.md) | Field searchText matches against.                                                                                                       |
| searchText             | String                                                                                                                                                                 | Case-insensitive substring match on the searchBy field.                                                                                 |

## Returns

[ActiveDirectorySnapshotDiffObjectConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotDiffObjectConnection/index.md)!

## Sample

```graphql
query ActiveDirectorySnapshotDiffJobObjects($sessionId: Long!) {
  activeDirectorySnapshotDiffJobObjects(
    sessionId: $sessionId
    first: 10
  ) {
    nodes {
      changeType
      changedAttributeCount
      dnt
      lastModified
      name
      objectType
      ouPath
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
  "sessionId": 0
}
```

```json
{
  "data": {
    "activeDirectorySnapshotDiffJobObjects": {
      "nodes": [
        [
          {
            "changeType": "ACTIVE_DIRECTORY_DRIFT_CHANGE_TYPE_UNSPECIFIED",
            "changedAttributeCount": 0,
            "dnt": 0,
            "lastModified": "2024-01-01T00:00:00.000Z",
            "name": "example-string",
            "objectType": "example-string"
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
