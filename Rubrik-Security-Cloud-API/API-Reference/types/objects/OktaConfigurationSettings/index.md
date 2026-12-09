# OktaConfigurationSettings

GetOktaConfigurationSettingsReply contains the settings of an Okta policy or policy rule.

## Fields

| Field       | Type                                                                                                                                     | Description                                                                             |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| description | String!                                                                                                                                  | Description of the object.                                                              |
| isSystem    | Boolean!                                                                                                                                 | Determines whether Okta created the object and it cannot be deleted.                    |
| lastUpdated | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)                         | Time the object was last changed in Okta.                                               |
| nativeType  | [NativeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/NativeType/index.md)!                      | Native type of the object.                                                              |
| parent      | [OktaConfigurationRef](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationRef/index.md) | Object this one belongs to. Unset for an Okta policy.                                   |
| policyType  | String!                                                                                                                                  | Type Okta gives the policy or the rule, such as OKTA_SIGN_ON or PASSWORD.               |
| priority    | Int!                                                                                                                                     | Position of the object in the order Okta evaluates. The lowest is evaluated first.      |
| rawJson     | String!                                                                                                                                  | Settings as the JSON documents Okta returns, keyed by conditions, actions and settings. |
| root        | [OktaConfigurationRef](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationRef/index.md) | Topmost object this one sits under. Unset when it is the parent or there is none.       |
| status      | [IdentityStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/IdentityStatus/index.md)!              | Status of the object.                                                                   |
| uniformJson | String!                                                                                                                                  | Settings as a JSON tree of nodes with friendly_name, display_value and children.        |

## Used By

**Queries**

- [query: oktaConfigurationSettings](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaConfigurationSettings/index.md)
