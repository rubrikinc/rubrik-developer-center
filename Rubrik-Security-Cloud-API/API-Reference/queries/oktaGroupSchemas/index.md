# oktaGroupSchemas

Retrieves the group schema of an Okta tenant snapshot. The org has one, so the list holds at most one.

## Arguments

| Argument                | Type                                                                                                      | Description                                                                                                                             |
| ----------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| first                   | Int                                                                                                       | Returns the first n elements from the list.                                                                                             |
| after                   | String                                                                                                    | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last                    | Int                                                                                                       | Returns the last n elements from the list.                                                                                              |
| before                  | String                                                                                                    | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)! | ID of the snapshot to retrieve the group schema from.                                                                                   |

## Returns

[OktaGroupSchemaConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaGroupSchemaConnection/index.md)!

## Sample

```graphql
query OktaGroupSchemas($snapshotId: UUID!) {
  oktaGroupSchemas(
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
    "oktaGroupSchemas": {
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
