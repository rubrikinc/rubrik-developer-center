# K8sPostgresDbClusterStatus

Kubernetes-hosted PostgreSQL database cluster status.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| status | [EntityStatus](../enums/EntityStatus.md)! | The current connectivity status of the database cluster. |
| statusMessages | [[KosmosUserMessage](KosmosUserMessage.md)!]! | The status messages of the database cluster. |

## Used By

**Referenced by**

- [K8sPostgresDbCluster.status](K8sPostgresDbCluster.md)
