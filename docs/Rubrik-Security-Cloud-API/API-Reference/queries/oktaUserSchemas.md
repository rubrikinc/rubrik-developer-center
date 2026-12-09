# oktaUserSchemas

Retrieves a paginated list of the user schemas in an Okta tenant snapshot, one per user type.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot to retrieve user schemas from. |
| filters | [[OktaUserSchemaFilter](../types/inputs/OktaUserSchemaFilter.md)!] | Filters to apply. |
| sortBy | [OktaUserSchemaSortByField](../types/enums/OktaUserSchemaSortByField.md) | Sort options. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sort order options. |

## Returns

[OktaUserSchemaConnection](../types/objects/OktaUserSchemaConnection.md)!

## Sample

=== "Query"

    ```graphql
    query OktaUserSchemas($snapshotId: UUID!) {
      oktaUserSchemas(
        snapshotId: $snapshotId
        first: 10
      ) {
        nodes {
          attributeCount
          customAttributeCount
          id
          name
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
        "oktaUserSchemas": {
          "nodes": [
            [
              {
                "attributeCount": 0,
                "customAttributeCount": 0,
                "id": "example-string",
                "name": "example-string"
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
