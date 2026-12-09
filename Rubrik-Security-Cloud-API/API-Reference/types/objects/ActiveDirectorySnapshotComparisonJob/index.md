# ActiveDirectorySnapshotComparisonJob

One snapshot comparison job record.

## Fields

| Field          | Type                                                                                                                                                                        | Description                                                          |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| dcId           | String!                                                                                                                                                                     | Unique identifier of the domain controller both snapshots belong to. |
| phase          | [ActiveDirectorySnapshotComparisonPhase](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/ActiveDirectorySnapshotComparisonPhase/index.md)! | Current execution phase of the snapshot comparison job.              |
| sessionId      | [Long](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/Long/index.md)!                                                                   | Identifier of the comparison session this job produced.              |
| sourceSnapshot | [ActiveDirectoryComparisonSnapshotInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectoryComparisonSnapshotInfo/index.md)  | Source snapshot details and preparation status.                      |
| startTime      | [DateTime](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/scalars/DateTime/index.md)                                                            | Time the comparison job started.                                     |
| status         | [TaskchainState](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/TaskchainState/index.md)!                                                 | Execution status of the comparison taskchain.                        |
| targetSnapshot | [ActiveDirectoryComparisonSnapshotInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectoryComparisonSnapshotInfo/index.md)  | Target snapshot details and preparation status.                      |
| taskChainInfo  | [TaskchainInfoReply](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/TaskchainInfoReply/index.md)                                        | Job tracking details for the comparison job.                         |

## Used By

**Queries**

- [query: activeDirectorySnapshotComparisonJobs](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/queries/activeDirectorySnapshotComparisonJobs/index.md) *(via connection)*
