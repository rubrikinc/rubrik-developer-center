# oktaDeviceAssurancePolicies

Retrieves a paginated list of Okta device assurance policies from a tenant snapshot.

## Arguments

| Argument                | Type                                                                                                                                                                   | Description                                                                                                                             |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| first                   | Int                                                                                                                                                                    | Returns the first n elements from the list.                                                                                             |
| after                   | String                                                                                                                                                                 | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results.       |
| last                    | Int                                                                                                                                                                    | Returns the last n elements from the list.                                                                                              |
| before                  | String                                                                                                                                                                 | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)!                                                              | ID of the snapshot to retrieve device assurance policies from.                                                                          |
| filters                 | \[[OktaDeviceAssurancePolicyFilter](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/OktaDeviceAssurancePolicyFilter/index.md)!\]     | Filters to apply.                                                                                                                       |
| sortBy                  | [OktaDeviceAssurancePolicySortByField](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaDeviceAssurancePolicySortByField/index.md) | Sort options.                                                                                                                           |
| sortOrder               | [SortOrder](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/SortOrder/index.md)                                                       | Sort order options.                                                                                                                     |

## Returns

[OktaDeviceAssurancePolicyConnection](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaDeviceAssurancePolicyConnection/index.md)!

## Sample

```graphql
query OktaDeviceAssurancePolicies($snapshotId: UUID!) {
  oktaDeviceAssurancePolicies(
    snapshotId: $snapshotId
    first: 10
  ) {
    nodes {
      id
      name
      platform
      policiesCount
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
    "oktaDeviceAssurancePolicies": {
      "nodes": [
        [
          {
            "id": "example-string",
            "name": "example-string",
            "platform": "example-string",
            "policiesCount": 0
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
