# OktaConfigurationRule

OktaConfigurationRule is one rule of an Okta policy.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| appliesTo | String! | Who the rule applies to. |
| isSystem | Boolean! | Determines whether Okta created the rule and it cannot be deleted. |
| lastUpdated | [DateTime](../scalars/DateTime.md) | Time the rule was last changed in Okta. |
| mfaRequired | Boolean | Determines whether the rule requires a second factor. Unset for a rule type that has no such notion. |
| name | String! | Name of the rule. |
| nativeType | [NativeType](../enums/NativeType.md)! | Native type of the rule. |
| network | String! | Where the rule applies from. Empty when the rule has no network condition. |
| outcome | String! | What the rule does, such as Allow or Deny. |
| principalId | String! | ID of the principal of the rule. |
| priority | Int! | Position of the rule in the order Okta evaluates. The lowest is evaluated first. |
| status | [IdentityStatus](../enums/IdentityStatus.md)! | Status of the rule. |

## Used By

**Referenced by**

- [OktaConfigurationRules.rules](OktaConfigurationRules.md)
