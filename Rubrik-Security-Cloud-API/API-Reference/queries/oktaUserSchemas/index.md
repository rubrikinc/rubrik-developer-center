# oktaUserSchemas

Retrieves a paginated list of the user schemas in an Okta tenant snapshot, one per user type.

## Arguments

| Argument                | Type                                                                                                                                             | Description                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| first                   | Int                                                                                                                                              | Returns the first n elements from the list.                                                                                             |
| after                   | String                                                                                                                                           | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last                    | Int                                                                                                                                              | Returns the last n elements from the list.                                                                                              |
| before                  | String                                                                                                                                           | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                                        | ID of the snapshot to retrieve user schemas from.                                                                                       |
| filters                 | \[[OktaUserSchemaFilter](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/OktaUserSchemaFilter/index.md)!\]     | Filters to apply.                                                                                                                       |
| sortBy                  | [OktaUserSchemaSortByField](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaUserSchemaSortByField/index.md) | Sort options.                                                                                                                           |
| sortOrder               | [SortOrder](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/SortOrder/index.md)                                 | Sort order options.                                                                                                                     |

## Returns

[OktaUserSchemaConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaUserSchemaConnection/index.md)!

## Sample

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

```json
{
  "snapshotId": "00000000-0000-0000-0000-000000000000"
}
```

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
