# K8sPostgresDbClusterAppMetadata

K8s PostgreSQL DB cluster workload related app metadata for a snapshot.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| snapshotType | [K8sPostgresSnapshotType](../enums/K8sPostgresSnapshotType.md) | Type of the K8s PostgreSQL data snapshot. Unspecified when CDM did not stamp a backup type on the snapshot. |
| stats | [KosmosDataSnapshotStats](KosmosDataSnapshotStats.md)! | The statistics of the K8s PostgreSQL DB cluster snapshot. |

## Used By

**Referenced by**

- [CdmSnapshot.k8sPostgresDbClusterAppMetadata](CdmSnapshot.md)
