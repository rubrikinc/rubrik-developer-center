# K8sPostgresDbClusterAppMetadata

K8s PostgreSQL DB cluster workload related app metadata for a snapshot.

## Fields

| Field        | Type                                                                                                                                            | Description                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| snapshotType | [K8sPostgresSnapshotType](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/K8sPostgresSnapshotType/index.md)    | Type of the K8s PostgreSQL data snapshot. Unspecified when CDM did not stamp a backup type on the snapshot. |
| stats        | [KosmosDataSnapshotStats](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/KosmosDataSnapshotStats/index.md)! | The statistics of the K8s PostgreSQL DB cluster snapshot.                                                   |

## Used By

**Referenced by**

- [CdmSnapshot.k8sPostgresDbClusterAppMetadata](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/CdmSnapshot/index.md)
