# KosmosDataSnapshotStats

The Statistics of the Kosmos workload Snapshots.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| logicalBytes | [Long](../scalars/Long.md)! | The amount of logical space used. |
| physicalBytes | [Long](../scalars/Long.md)! | The amount of physical space used. |
| totalInodes | [Long](../scalars/Long.md) | Total number of inodes. |
| usedInodes | [Long](../scalars/Long.md) | The number of used inodes. |

## Used By

**Referenced by**

- [IrisdbInstanceAppMetadata.stats](IrisdbInstanceAppMetadata.md)
- [K8sPostgresDbClusterAppMetadata.stats](K8sPostgresDbClusterAppMetadata.md)
- [KosmosWorkloadAppMetadata.stats](KosmosWorkloadAppMetadata.md)
- [MariadbInstanceAppMetadata.stats](MariadbInstanceAppMetadata.md)
- [MysqldbInstanceAppMetadata.stats](MysqldbInstanceAppMetadata.md)
- [PostgresDbClusterAppMetadata.stats](PostgresDbClusterAppMetadata.md)
