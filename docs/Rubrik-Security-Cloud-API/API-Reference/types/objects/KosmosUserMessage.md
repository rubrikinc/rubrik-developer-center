# KosmosUserMessage

Kosmos User Message object.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| cause | String! | A human-readable description of the root cause. |
| messageCode | String! | A machine-readable code identifying the type of message. |
| remedy | String! | A human-readable suggestion for resolving the issue. |
| severity | [UserMessageSeverity](../enums/UserMessageSeverity.md)! | The severity level of this user message. |

## Used By

**Referenced by**

- [InformixInstanceStatus.statusMessages](InformixInstanceStatus.md)
- [IrisdbDatabaseStatus.statusMessages](IrisdbDatabaseStatus.md)
- [IrisdbInstanceStatus.statusMessages](IrisdbInstanceStatus.md)
- [K8sPostgresDatabaseStatus.statusMessages](K8sPostgresDatabaseStatus.md)
- [K8sPostgresDbClusterStatus.statusMessages](K8sPostgresDbClusterStatus.md)
- [MariadbInstanceStatus.statusMessages](MariadbInstanceStatus.md)
- [MariadbTopologyReplicaInfo.statusMessageDetails](MariadbTopologyReplicaInfo.md)
- [MysqlTopologyReplicaInfo.statusMessageDetails](MysqlTopologyReplicaInfo.md)
- [MysqldbInstanceStatus.statusMessages](MysqldbInstanceStatus.md)
- [PostgreSQLDbClusterStatus.statusMessages](PostgreSQLDbClusterStatus.md)
- [PostgresTopologyReplicaInfo.statusMessageDetails](PostgresTopologyReplicaInfo.md)
