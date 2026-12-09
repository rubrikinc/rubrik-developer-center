# clusterGroupByConnection

Get a paginated list of groups for clusters, grouped by the specified field.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| groupBy *(required)* | [ClusterGroupByEnum](../types/enums/ClusterGroupByEnum.md)! | Group by field. |
| filter | [ClusterFilterInput](../types/inputs/ClusterFilterInput.md) | Filter by cluster. |
| timezoneOffset | Float | Offset based on the customer timezone. |

## Returns

[ClusterGroupByConnection](../types/objects/ClusterGroupByConnection.md)!

## Sample

=== "Query"

    ```graphql
    query ClusterGroupByConnection($groupBy: ClusterGroupByEnum!) {
      clusterGroupByConnection(
        groupBy: $groupBy
        first: 10
      ) {
        nodes {
    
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
      "groupBy": "Day"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "clusterGroupByConnection": {
          "nodes": [
            [
              {}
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
