# K8sPostgresDatabaseStatus

Kubernetes-hosted PostgreSQL database status.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| status | [EntityStatus](../enums/EntityStatus.md)! | The current connectivity status of the database. |
| statusMessages | [[KosmosUserMessage](KosmosUserMessage.md)!]! | The status messages of the database. |

## Used By

**Referenced by**

- [K8sPostgresDatabase.status](K8sPostgresDatabase.md)
