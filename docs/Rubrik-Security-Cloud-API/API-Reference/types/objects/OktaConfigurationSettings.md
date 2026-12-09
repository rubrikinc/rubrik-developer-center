# OktaConfigurationSettings

GetOktaConfigurationSettingsReply contains the settings of an Okta policy or policy rule.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| description | String! | Description of the object. |
| isSystem | Boolean! | Determines whether Okta created the object and it cannot be deleted. |
| lastUpdated | [DateTime](../scalars/DateTime.md) | Time the object was last changed in Okta. |
| nativeType | [NativeType](../enums/NativeType.md)! | Native type of the object. |
| parent | [OktaConfigurationRef](OktaConfigurationRef.md) | Object this one belongs to. Unset for an Okta policy. |
| policyType | String! | Type Okta gives the policy or the rule, such as OKTA_SIGN_ON or PASSWORD. |
| priority | Int! | Position of the object in the order Okta evaluates. The lowest is evaluated first. |
| rawJson | String! | Settings as the JSON documents Okta returns, keyed by conditions, actions and settings. |
| root | [OktaConfigurationRef](OktaConfigurationRef.md) | Topmost object this one sits under. Unset when it is the parent or there is none. |
| status | [IdentityStatus](../enums/IdentityStatus.md)! | Status of the object. |
| uniformJson | String! | Settings as a JSON tree of nodes with friendly_name, display_value and children. |

## Used By

**Queries**

- [query: oktaConfigurationSettings](../../queries/oktaConfigurationSettings.md)
