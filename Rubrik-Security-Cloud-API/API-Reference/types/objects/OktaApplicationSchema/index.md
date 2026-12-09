# OktaApplicationSchema

The user profile schema of an application or an identity provider.

## Fields

| Field                | Type                                                                                                                                            | Description                                                                                                                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| attributeCount       | Int!                                                                                                                                            | The number of attributes in the schema.                                                                                                                                          |
| customAttributeCount | Int!                                                                                                                                            | The number of custom attributes in the schema.                                                                                                                                   |
| id                   | String!                                                                                                                                         | The schema's ID, built from the ID of the application or identity provider it belongs to.                                                                                        |
| name                 | String!                                                                                                                                         | The schema's title.                                                                                                                                                              |
| parentId             | String!                                                                                                                                         | The ID of the application or identity provider the schema belongs to.                                                                                                            |
| parentName           | String!                                                                                                                                         | The name of the application or identity provider the schema belongs to: an application's label or an identity provider's name. Empty when the snapshot does not hold the parent. |
| parentType           | [OktaObjectType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaObjectType/index.md)!                     | Whether the schema belongs to an application or to an identity provider: APPLICATION or IDENTITY_PROVIDER.                                                                       |
| profileMappingStatus | [OktaProfileMappingStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/OktaProfileMappingStatus/index.md)! | Whether profile mappings were configured for the schema's parent at backup time.                                                                                                 |

## Used By

**Queries**

- [query: oktaApplicationSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaApplicationSchemas/index.md) *(via connection)*

**Referenced by**

- [OktaIdentityProvider.identityProviderSchema](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaIdentityProvider/index.md)
