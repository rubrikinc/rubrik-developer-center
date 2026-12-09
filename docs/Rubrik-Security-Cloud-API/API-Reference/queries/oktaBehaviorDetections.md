# oktaBehaviorDetections

Retrieves a paginated list of Okta behavior detections from a tenant snapshot.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot to retrieve behavior detections from. |
| filters | [[OktaBehaviorDetectionFilter](../types/inputs/OktaBehaviorDetectionFilter.md)!] | Filters to apply. |
| sortBy | [OktaBehaviorDetectionSortByField](../types/enums/OktaBehaviorDetectionSortByField.md) | Sort options. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sort order options. |

## Returns

[OktaBehaviorDetectionConnection](../types/objects/OktaBehaviorDetectionConnection.md)!

## Sample

=== "Query"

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

=== "Variables"

    ```json
    {
      "snapshotId": "00000000-0000-0000-0000-000000000000"
    }
    ```

=== "Example Response"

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
