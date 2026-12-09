# oktaConfigurationRules

ListOktaConfigurationRules returns the rules of an Okta policy in the order Okta evaluates them.

## Arguments

| Argument | Type | Description |
|----------|------|-------------|
| input *(required)* | [OktaConfigurationRulesInput](../types/inputs/OktaConfigurationRulesInput.md)! | Input required to retrieve the rules. |

## Returns

[OktaConfigurationRules](../types/objects/OktaConfigurationRules.md)!

## Sample

=== "Query"

    ```graphql
    query OktaConfigurationRules($input: OktaConfigurationRulesInput!) {
      oktaConfigurationRules(input: $input) {
        isTruncated
      }
    }
    ```

=== "Variables"

    ```json
    {
      "input": {
        "principalId": "example-string"
      }
    }
    ```

=== "Example Response"

    ```json
    {
      "data": {
        "oktaConfigurationRules": {
          "isTruncated": true,
          "rules": [
            {
              "appliesTo": "example-string",
              "isSystem": true,
              "lastUpdated": "2024-01-01T00:00:00.000Z",
              "mfaRequired": true,
              "name": "example-string",
              "nativeType": "AD_ATTRIBUTE_SCHEMA"
            }
          ]
        }
      }
    }
    ```
