# HostDiscoverableInfo

The host information of the discoverable entity.

## Fields

| Field      | Type                                                                                                                     | Description                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| host       | [PhysicalHost](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PhysicalHost/index.md) | The host object corresponding the respective hostId.    |
| hostId     | String!                                                                                                                  | The internal Id of the host.                            |
| portNumber | Int!                                                                                                                     | The port number provided for the discovery in the host. |

## Used By

**Referenced by**

- [InformixInstance.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/InformixInstance/index.md)
- [IrisdbInstance.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/IrisdbInstance/index.md)
- [K8sPostgresDbCluster.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/K8sPostgresDbCluster/index.md)
- KosmosDiscoverableEntityType.hostsInfo
- [MariadbInstance.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MariadbInstance/index.md)
- [MysqldbInstance.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MysqldbInstance/index.md)
- [PostgreSQLDbCluster.hostsInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PostgreSQLDbCluster/index.md)
