# KosmosDataSnapshotStats

The Statistics of the Kosmos workload Snapshots.

## Fields

| Field         | Type                                                                                                      | Description                        |
| ------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| logicalBytes  | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | The amount of logical space used.  |
| physicalBytes | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)! | The amount of physical space used. |
| totalInodes   | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)  | Total number of inodes.            |
| usedInodes    | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)  | The number of used inodes.         |

## Used By

**Referenced by**

- [IrisdbInstanceAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/IrisdbInstanceAppMetadata/index.md)
- [K8sPostgresDbClusterAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/K8sPostgresDbClusterAppMetadata/index.md)
- [KosmosWorkloadAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/KosmosWorkloadAppMetadata/index.md)
- [MariadbInstanceAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MariadbInstanceAppMetadata/index.md)
- [MysqldbInstanceAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/MysqldbInstanceAppMetadata/index.md)
- [PostgresDbClusterAppMetadata.stats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/PostgresDbClusterAppMetadata/index.md)
