# MariadbHaClusterInfo

HA cluster configuration and replica topology for a MariaDB instance.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| activeReplicaId | [UUID](../scalars/UUID.md) | ID of the replica currently elected as the backup source. Null when it cannot be determined. |
| backupNodePreference | [MariadbBackupNodePreference](MariadbBackupNodePreference.md) | Customer-configured preference for which replica acts as the backup source. Null when not set, or when the strategy is not recognized by this version of Rubrik Security Cloud (version skew). |
| replicas | [[MariadbTopologyReplicaInfo](MariadbTopologyReplicaInfo.md)!]! | Topology replicas in this HA cluster. Might be empty prior to the first discovery run. |

## Used By

**Referenced by**

- [MariadbInstance.mariadbHaClusterInfo](MariadbInstance.md)
