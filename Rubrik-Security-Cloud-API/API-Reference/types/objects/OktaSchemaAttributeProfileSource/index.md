# OktaSchemaAttributeProfileSource

A profile source in a user or group schema attribute's priority list.

## Fields

| Field    | Type    | Description                                                                     |
| -------- | ------- | ------------------------------------------------------------------------------- |
| id       | String! | The ID of the application or identity provider the source is.                   |
| name     | String! | The source's name in the snapshot, or its ID when the snapshot doesn't hold it. |
| priority | Int!    | The source's position in the list, starting at 1 for the highest priority.      |

## Used By

**Referenced by**

- [OktaSchemaAttribute.profileSources](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/OktaSchemaAttribute/index.md)
