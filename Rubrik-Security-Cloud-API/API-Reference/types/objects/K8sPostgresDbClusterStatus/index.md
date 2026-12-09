# K8sPostgresDbClusterStatus

Kubernetes-hosted PostgreSQL database cluster status.

## Fields

| Field          | Type                                                                                                                                     | Description                                              |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| status         | [EntityStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/EntityStatus/index.md)!                  | The current connectivity status of the database cluster. |
| statusMessages | \[[KosmosUserMessage](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/KosmosUserMessage/index.md)!\]! | The status messages of the database cluster.             |

## Used By

**Referenced by**

- [K8sPostgresDbCluster.status](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/K8sPostgresDbCluster/index.md)
