# ActiveDirectorySnapshotComparisonJob

One snapshot comparison job record.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| dcId | String! | Unique identifier of the domain controller both snapshots belong to. |
| phase | [ActiveDirectorySnapshotComparisonPhase](../enums/ActiveDirectorySnapshotComparisonPhase.md)! | Current execution phase of the snapshot comparison job. |
| sessionId | [Long](../scalars/Long.md)! | Identifier of the comparison session this job produced. |
| sourceSnapshot | [ActiveDirectoryComparisonSnapshotInfo](ActiveDirectoryComparisonSnapshotInfo.md) | Source snapshot details and preparation status. |
| startTime | [DateTime](../scalars/DateTime.md) | Time the comparison job started. |
| status | [TaskchainState](../enums/TaskchainState.md)! | Execution status of the comparison taskchain. |
| targetSnapshot | [ActiveDirectoryComparisonSnapshotInfo](ActiveDirectoryComparisonSnapshotInfo.md) | Target snapshot details and preparation status. |
| taskChainInfo | [TaskchainInfoReply](TaskchainInfoReply.md) | Job tracking details for the comparison job. |

## Used By

**Queries**

- [query: activeDirectorySnapshotComparisonJobs](../../queries/activeDirectorySnapshotComparisonJobs.md) *(via connection)*
