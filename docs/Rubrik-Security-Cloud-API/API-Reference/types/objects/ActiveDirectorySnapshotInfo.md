# ActiveDirectorySnapshotInfo

Snapshot details modeled after CdmSnapshot.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| date | [DateTime](../scalars/DateTime.md) | Time the snapshot was taken. |
| id | [UUID](../scalars/UUID.md)! | Snapshot FID. |
| isLocallyUnavailable | Boolean! | True when the snapshot can no longer be read from the CDM cluster: the snapshot service does not have it, or it has no local or rehydrated location without an expiration date. This includes a downloaded snapshot whose rehydrated copy has expired again. False when the snapshot is available or when availability could not be determined. |

## Used By

**Referenced by**

- [ActiveDirectoryComparisonSnapshotInfo.snapshot](ActiveDirectoryComparisonSnapshotInfo.md)
