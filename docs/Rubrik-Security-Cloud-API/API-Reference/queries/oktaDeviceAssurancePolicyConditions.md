# oktaDeviceAssurancePolicyConditions

Retrieves a paginated list of the conditions of an Okta device assurance policy from a tenant snapshot.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| first | Int | Returns the first n elements from the list. |
| after | String | An opaque cursor returned from a previous query's endCursor field. Pass this value verbatim to retrieve the next page of results. |
| last | Int | Returns the last n elements from the list. |
| before | String | An opaque cursor returned from a previous query's startCursor field. Pass this value verbatim to retrieve the previous page of results. |
| snapshotId *(required)* | [UUID](../types/scalars/UUID.md)! | ID of the snapshot to retrieve device assurance policy conditions from. |
| deviceAssurancePolicyId *(required)* | String! | ID of the device assurance policy whose conditions to return. |
| sortBy | [OktaDeviceAssurancePolicyConditionListSortByField](../types/enums/OktaDeviceAssurancePolicyConditionListSortByField.md) | Sort options. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sort order options. |

## Returns

[OktaDeviceAssurancePolicyConditionConnection](../types/objects/OktaDeviceAssurancePolicyConditionConnection.md)!

## Sample

=== "Query"

    ```graphql
    query OktaDeviceAssurancePolicyConditions($snapshotId: UUID!, $deviceAssurancePolicyId: String!) {
      oktaDeviceAssurancePolicyConditions(
        snapshotId: $snapshotId
        deviceAssurancePolicyId: $deviceAssurancePolicyId
        first: 10
      ) {
        nodes {
          field
          value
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
      "snapshotId": "00000000-0000-0000-0000-000000000000",
      "deviceAssurancePolicyId": "example-string"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "oktaDeviceAssurancePolicyConditions": {
          "nodes": [
            [
              {
                "field": [
                  "example-string"
                ],
                "value": [
                  "example-string"
                ]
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
