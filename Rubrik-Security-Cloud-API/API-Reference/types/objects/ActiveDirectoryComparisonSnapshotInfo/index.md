# ActiveDirectoryComparisonSnapshotInfo

Information and preparation status for one snapshot in a comparison job.

## Fields

| Field          | Type                                                                                                                                                   | Description                                                                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| downloadStatus | [AsyncRequestStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/AsyncRequestStatus/index.md)                   | Asynchronous CDM snapshot download request status (if archived/cold).             |
| onDemandStatus | [AsyncRequestStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/AsyncRequestStatus/index.md)                   | Asynchronous CDM on-demand snapshot creation request status (if taken on-demand). |
| snapshot       | [ActiveDirectorySnapshotInfo](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotInfo/index.md) | Snapshot details.                                                                 |

## Used By

**Referenced by**

- [ActiveDirectorySnapshotComparisonJob.sourceSnapshot](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJob/index.md)
- [ActiveDirectorySnapshotComparisonJob.targetSnapshot](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ActiveDirectorySnapshotComparisonJob/index.md)
