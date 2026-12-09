# OktaUserSchema

A user profile schema. Each user type has one.

## Fields

| Field                | Type    | Description                                                                                                    |
| -------------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| attributeCount       | Int!    | The number of attributes in the schema.                                                                        |
| customAttributeCount | Int!    | The number of custom attributes in the schema.                                                                 |
| id                   | String! | The ID of the user type the schema belongs to. Recovery takes this ID in RecoverOktaTenantInput.user_type_ids. |
| name                 | String! | The schema's title.                                                                                            |

## Used By

**Queries**

- [query: oktaUserSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaUserSchemas/index.md) *(via connection)*
