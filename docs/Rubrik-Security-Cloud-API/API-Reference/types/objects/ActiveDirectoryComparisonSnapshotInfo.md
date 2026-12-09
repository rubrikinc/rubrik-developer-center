# ActiveDirectoryComparisonSnapshotInfo

Information and preparation status for one snapshot in a comparison job.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| downloadStatus | [AsyncRequestStatus](AsyncRequestStatus.md) | Asynchronous CDM snapshot download request status (if archived/cold). |
| onDemandStatus | [AsyncRequestStatus](AsyncRequestStatus.md) | Asynchronous CDM on-demand snapshot creation request status (if taken on-demand). |
| snapshot | [ActiveDirectorySnapshotInfo](ActiveDirectorySnapshotInfo.md) | Snapshot details. |

## Used By

**Referenced by**

- [ActiveDirectorySnapshotComparisonJob.sourceSnapshot](ActiveDirectorySnapshotComparisonJob.md)
- [ActiveDirectorySnapshotComparisonJob.targetSnapshot](ActiveDirectorySnapshotComparisonJob.md)
