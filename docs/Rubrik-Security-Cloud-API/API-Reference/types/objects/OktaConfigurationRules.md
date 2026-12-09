# OktaConfigurationRules

ListOktaConfigurationRulesReply contains the rules of an Okta policy.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| isTruncated | Boolean! | Determines whether the policy has more rules than are listed. |
| rules | [[OktaConfigurationRule](OktaConfigurationRule.md)!]! | Rules of the policy, in the order Okta evaluates them. |

## Used By

**Queries**

- [query: oktaConfigurationRules](../../queries/oktaConfigurationRules.md)
