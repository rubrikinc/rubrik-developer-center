# RefOneof

Snapshot reference for one side of the comparison.

## Fields

| Field          | Type                                                                                                                                                                                            | Description                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| downloadConfig | [DownloadActiveDirectorySnapshotFromLocationInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/DownloadActiveDirectorySnapshotFromLocationInput/index.md) | Download an archived or replicated snapshot before comparison.        |
| odsConfig      | [BaseOnDemandSnapshotConfigInput](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/inputs/BaseOnDemandSnapshotConfigInput/index.md)                                   | Create an on-demand snapshot before comparison. Valid on target only. |
| snapshotId     | String                                                                                                                                                                                          | FID of an existing snapshot available on the CDM cluster.             |
