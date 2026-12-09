# OktaSchemaAttribute

An attribute of a user, group, application or identity provider schema.

## Fields

| Field                      | Type                                                                                                                                                                                     | Description                                                                                             |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| attributeType              | [OktaSchemaAttributeType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaSchemaAttributeType/index.md)!                                            | Whether Okta defines the attribute or the org added it.                                                 |
| dataType                   | String!                                                                                                                                                                                  | The attribute's data type as Okta stores it, such as string or boolean.                                 |
| id                         | String!                                                                                                                                                                                  | The attribute's ID, which is its variable name. It is unique within a schema.                           |
| label                      | String!                                                                                                                                                                                  | The attribute's label.                                                                                  |
| profileSourceConfiguration | [OktaSchemaAttributeProfileSourceConfiguration](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaSchemaAttributeProfileSourceConfiguration/index.md) | Where the attribute takes its value from. Set for user and group schema attributes only.                |
| profileSources             | \[[OktaSchemaAttributeProfileSource](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaSchemaAttributeProfileSource/index.md)!\]!                   | The attribute's profile sources, highest priority first. Set for user and group schema attributes only. |
| variableName               | String!                                                                                                                                                                                  | The attribute's variable name.                                                                          |

## Used By

**Queries**

- [query: oktaSchemaAttributes](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaSchemaAttributes/index.md) *(via connection)*
