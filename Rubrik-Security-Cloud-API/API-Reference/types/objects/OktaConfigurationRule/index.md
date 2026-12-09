# OktaConfigurationRule

OktaConfigurationRule is one rule of an Okta policy.

## Fields

| Field       | Type                                                                                                                        | Description                                                                                          |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| appliesTo   | String!                                                                                                                     | Who the rule applies to.                                                                             |
| isSystem    | Boolean!                                                                                                                    | Determines whether Okta created the rule and it cannot be deleted.                                   |
| lastUpdated | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)            | Time the rule was last changed in Okta.                                                              |
| mfaRequired | Boolean                                                                                                                     | Determines whether the rule requires a second factor. Unset for a rule type that has no such notion. |
| name        | String!                                                                                                                     | Name of the rule.                                                                                    |
| nativeType  | [NativeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/NativeType/index.md)!         | Native type of the rule.                                                                             |
| network     | String!                                                                                                                     | Where the rule applies from. Empty when the rule has no network condition.                           |
| outcome     | String!                                                                                                                     | What the rule does, such as Allow or Deny.                                                           |
| principalId | String!                                                                                                                     | ID of the principal of the rule.                                                                     |
| priority    | Int!                                                                                                                        | Position of the rule in the order Okta evaluates. The lowest is evaluated first.                     |
| status      | [IdentityStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/IdentityStatus/index.md)! | Status of the rule.                                                                                  |

## Used By

**Referenced by**

- [OktaConfigurationRules.rules](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaConfigurationRules/index.md)
