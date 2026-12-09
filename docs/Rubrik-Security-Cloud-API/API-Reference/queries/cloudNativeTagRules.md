# cloudNativeTagRules

Lists the cloud native tag rules for an object type, with filtering and sorting.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| objectType *(required)* | [CloudNativeTagObjectType](../types/enums/CloudNativeTagObjectType.md)! | Type of managed object on which tag rule will be applied. |
| filters | [[CloudNativeFilter](../types/inputs/CloudNativeFilter.md)!] | Fields and values according to which rules will be filtered. |
| sortBy | [CloudNativeTagRuleSortByFields](../types/enums/CloudNativeTagRuleSortByFields.md) | Field according to which rules will be sorted. |
| sortOrder | [SortOrder](../types/enums/SortOrder.md) | Sorts the order of results. |

## Returns

[GetCloudNativeTagRulesReply](../types/objects/GetCloudNativeTagRulesReply.md)!

## Sample

=== "Query"

    ```graphql
    query CloudNativeTagRules($objectType: CloudNativeTagObjectType!) {
      cloudNativeTagRules(objectType: $objectType)
    }
    ```

=== "Variables"

    ```json
    {
      "objectType": "AWS_CONFIG"
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "cloudNativeTagRules": {
          "tagRules": [
            {
              "applyToAllCloudAccounts": true,
              "hasPermissionToModify": true,
              "id": "example-string",
              "name": "example-string",
              "objectType": "ACTIVE_DIRECTORY_DOMAIN",
              "rscPendingObjectPauseAssignment": "NO_PENDING_PAUSE_ASSIGNMENT"
            }
          ]
        }
      }
    }
    ```
