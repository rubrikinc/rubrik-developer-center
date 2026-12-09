# oktaConfigurationSettings

GetOktaConfigurationSettings returns the settings of an Okta policy or policy rule: where it sits among the other objects and a tree of its conditions and actions.

## Arguments

| Argument           | Type                                                                                                                                                         | Description                              |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| input *(required)* | [OktaConfigurationSettingsInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/OktaConfigurationSettingsInput/index.md)! | Input required to retrieve the settings. |

## Returns

[OktaConfigurationSettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationSettings/index.md)!

## Sample

```graphql
query OktaConfigurationSettings($input: OktaConfigurationSettingsInput!) {
  oktaConfigurationSettings(input: $input) {
    description
    isSystem
    lastUpdated
    nativeType
    policyType
    priority
    rawJson
    status
    uniformJson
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
    "oktaConfigurationSettings": {
      "description": "example-string",
      "isSystem": true,
      "lastUpdated": "2024-01-01T00:00:00.000Z",
      "nativeType": "AD_ATTRIBUTE_SCHEMA",
      "policyType": "example-string",
      "priority": 0,
      "parent": {
        "name": "example-string",
        "nativeType": "AD_ATTRIBUTE_SCHEMA",
        "principalId": "example-string",
        "status": "DISABLED"
      },
      "root": {
        "name": "example-string",
        "nativeType": "AD_ATTRIBUTE_SCHEMA",
        "principalId": "example-string",
        "status": "DISABLED"
      }
    }
  }
}
```
