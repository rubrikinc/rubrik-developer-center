# K8sVirtualMachineDiskFilter

Filter for Kubernetes virtual machine disks.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| clusterUuid | [[UUID](../scalars/UUID.md)!] | UUID of the Rubrik cluster. |
| liveMountId | [UUID](../scalars/UUID.md) | UUID of a Kubernetes virtual machine Live Mount. Restricts the disks to the volumes Rubrik storage serves to that Live Mount, excluding, for a virtual disk mount, the target virtual machine's own disks. A volume already migrated off Rubrik storage is backed by a new PersistentVolumeClaim and is excluded too. |
| name | String | Name of the Kubernetes virtual machine disk. |
| sourceVmId | [UUID](../scalars/UUID.md) | UUID of the source Kubernetes virtual machine. |
