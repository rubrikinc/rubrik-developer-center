# MariadbHaClusterInfo

HA cluster configuration and replica topology for a MariaDB instance.

## Fields

| Field                | Type                                                                                                                                                       | Description                                                                                                                                                                                    |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| activeReplicaId      | [UUID](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/UUID/index.md)                                                   | ID of the replica currently elected as the backup source. Null when it cannot be determined.                                                                                                   |
| backupNodePreference | [MariadbBackupNodePreference](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MariadbBackupNodePreference/index.md)     | Customer-configured preference for which replica acts as the backup source. Null when not set, or when the strategy is not recognized by this version of Rubrik Security Cloud (version skew). |
| replicas             | \[[MariadbTopologyReplicaInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MariadbTopologyReplicaInfo/index.md)!\]! | Topology replicas in this HA cluster. Might be empty prior to the first discovery run.                                                                                                         |

## Used By

**Referenced by**

- [MariadbInstance.mariadbHaClusterInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MariadbInstance/index.md)
