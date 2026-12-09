# OktaGroupSchema

The org's group profile schema.

## Fields

| Field                | Type    | Description                                                                         |
| -------------------- | ------- | ----------------------------------------------------------------------------------- |
| attributeCount       | Int!    | The number of attributes in the schema.                                             |
| customAttributeCount | Int!    | The number of custom attributes in the schema.                                      |
| id                   | String! | The schema's ID. Recovery takes this ID in RecoverOktaTenantInput.group_schema_ids. |
| name                 | String! | The schema's title.                                                                 |

## Used By

**Queries**

- [query: oktaGroupSchemas](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/oktaGroupSchemas/index.md) *(via connection)*
