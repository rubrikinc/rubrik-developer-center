# ProxmoxVmExportSnapshotJobConfigInput

Configuration for Proxmox virtual machine export job.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| diskToStorageMap | [[DiskToStorageInput](DiskToStorageInput.md)!] | Supported in v9.5+ Disk to storage mapping. |
| networkId | [UUID](../scalars/UUID.md)! | Required. Supported in v9.5+ Network to use in the new virtual machine. |
| nodeId | [UUID](../scalars/UUID.md)! | Required. Supported in v9.5+ The ID of the target Proxmox node for exporting the snapshot. |
| powerOn | Boolean | Specifies whether the virtual machine should be powered on after export. The default value is false. |
| shouldRestoreDiskSettings | Boolean | Restore each disk's settings (discard, SSD emulation, IO thread, cache, I/O limits, serial number, WWN and similar) from the snapshot. Settings the target cannot accept are skipped with a warning event. Default is false. |
| snapshotId | [UUID](../scalars/UUID.md)! | Required. Supported in v9.5+ The ID of the snapshot to export. |
| storageId | String | Supported in v9.5+ The ID for the target storage domain for exporting the snapshot. |
| vmId | Int | Supported in v9.5+ The Proxmox ID for the virtual machine. |
| vmName | String | Supported in v9.5+ The name of the target Proxmox virtual machine. |
