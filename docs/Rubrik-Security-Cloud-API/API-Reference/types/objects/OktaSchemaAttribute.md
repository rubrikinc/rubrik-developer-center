# OktaSchemaAttribute

An attribute of a user, group, application or identity provider schema.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| attributeType | [OktaSchemaAttributeType](../enums/OktaSchemaAttributeType.md)! | Whether Okta defines the attribute or the org added it. |
| dataType | String! | The attribute's data type as Okta stores it, such as string or boolean. |
| id | String! | The attribute's ID, which is its variable name. It is unique within a schema. |
| label | String! | The attribute's label. |
| profileSourceConfiguration | [OktaSchemaAttributeProfileSourceConfiguration](../enums/OktaSchemaAttributeProfileSourceConfiguration.md) | Where the attribute takes its value from. Set for user and group schema attributes only. |
| profileSources | [[OktaSchemaAttributeProfileSource](OktaSchemaAttributeProfileSource.md)!]! | The attribute's profile sources, highest priority first. Set for user and group schema attributes only. |
| variableName | String! | The attribute's variable name. |

## Used By

**Queries**

- [query: oktaSchemaAttributes](../../queries/oktaSchemaAttributes.md) *(via connection)*
