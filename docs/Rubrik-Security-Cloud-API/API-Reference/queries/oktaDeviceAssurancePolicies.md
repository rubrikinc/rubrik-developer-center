# oktaDeviceAssurancePolicies

Retrieves a paginated list of Okta device assurance policies from a tenant snapshot.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot to retrieve device assurance policies from. |
| filters | [[OktaDeviceAssurancePolicyFilter](../types/inputs/OktaDeviceAssurancePolicyFilter.md)!] | Filters to apply. |
| sortBy | [OktaDeviceAssurancePolicySortByField](../types/enums/OktaDeviceAssurancePolicySortByField.md) | Sort options. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sort order options. |

## Returns

[OktaDeviceAssurancePolicyConnection](../types/objects/OktaDeviceAssurancePolicyConnection.md)!

## Sample

=== "Query"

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
