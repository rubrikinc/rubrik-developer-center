# oktaConfigurationRules

ListOktaConfigurationRules returns the rules of an Okta policy in the order Okta evaluates them.

## Arguments

| Argument           | Type                                                                                                                                                   | Description                           |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- |
| input *(required)* | [OktaConfigurationRulesInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/OktaConfigurationRulesInput/index.md)! | Input required to retrieve the rules. |

## Returns

[OktaConfigurationRules](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationRules/index.md)!

## Sample

```graphql
query OktaConfigurationRules($input: OktaConfigurationRulesInput!) {
  oktaConfigurationRules(input: $input) {
    isTruncated
  }
}
```

```json
{
  "input": {
    "principalId": "example-string"
  }
}
```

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
