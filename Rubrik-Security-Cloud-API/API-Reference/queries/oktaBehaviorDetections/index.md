# oktaBehaviorDetections

Retrieves a paginated list of Okta behavior detections from a tenant snapshot.

## Arguments

| Argument                | Type                                                                                                                                                           | Description                                                                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| first                   | Int                                                                                                                                                            | Returns the first n elements from the list.                                                                                             |
| after                   | String                                                                                                                                                         | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last                    | Int                                                                                                                                                            | Returns the last n elements from the list.                                                                                              |
| before                  | String                                                                                                                                                         | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                                                      | ID of the snapshot to retrieve behavior detections from.                                                                                |
| filters                 | \[[OktaBehaviorDetectionFilter](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/OktaBehaviorDetectionFilter/index.md)!\]     | Filters to apply.                                                                                                                       |
| sortBy                  | [OktaBehaviorDetectionSortByField](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaBehaviorDetectionSortByField/index.md) | Sort options.                                                                                                                           |
| sortOrder               | [SortOrder](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/SortOrder/index.md)                                               | Sort order options.                                                                                                                     |

## Returns

[OktaBehaviorDetectionConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaBehaviorDetectionConnection/index.md)!

## Sample

```graphql
query OktaBehaviorDetections($snapshotId: UUID!) {
  oktaBehaviorDetections(
    snapshotId: $snapshotId
    first: 10
  ) {
    nodes {
      id
      isMissingFromSnapshot
      name
      policiesCount
      status
      type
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
  "snapshotId": "00000000-0000-0000-0000-000000000000"
}
```

```json
{
  "data": {
    "oktaBehaviorDetections": {
      "nodes": [
        [
          {
            "id": "example-string",
            "isMissingFromSnapshot": true,
            "name": "example-string",
            "policiesCount": 0,
            "status": "BEHAVIOR_DETECTION_STATUS_ACTIVE",
            "type": "BEHAVIOR_DETECTION_TYPE_ANOMALOUS_DEVICE"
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
