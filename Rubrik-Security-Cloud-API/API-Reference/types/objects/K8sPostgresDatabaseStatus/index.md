# K8sPostgresDatabaseStatus

Kubernetes-hosted PostgreSQL database status.

## Fields

| Field          | Type                                                                                                                                     | Description                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| status         | [EntityStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/EntityStatus/index.md)!                  | The current connectivity status of the database. |
| statusMessages | \[[KosmosUserMessage](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/KosmosUserMessage/index.md)!\]! | The status messages of the database.             |

## Used By

**Referenced by**

- [K8sPostgresDatabase.status](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/K8sPostgresDatabase/index.md)
