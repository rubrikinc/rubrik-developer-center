# RefOneof

Snapshot reference for one side of the comparison.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| downloadConfig | [DownloadActiveDirectorySnapshotFromLocationInput](DownloadActiveDirectorySnapshotFromLocationInput.md) | Download an archived or replicated snapshot before comparison. |
| odsConfig | [BaseOnDemandSnapshotConfigInput](BaseOnDemandSnapshotConfigInput.md) | Create an on-demand snapshot before comparison. Valid on target only. |
| snapshotId | String | FID of an existing snapshot available on the CDM cluster. |
