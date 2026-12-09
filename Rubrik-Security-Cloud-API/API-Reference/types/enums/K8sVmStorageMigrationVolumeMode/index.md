# K8sVmStorageMigrationVolumeMode

Volume mode for every destination volume of a Kubernetes virtual machine Live Mount storage migration.

## Values

| Value                                                  | Description                                                         |
| ------------------------------------------------------ | ------------------------------------------------------------------- |
| K8S_VM_STORAGE_MIGRATION_CONFIG_VOLUME_MODE_AUTO       | The target storage class's storage profile decides the volume mode. |
| K8S_VM_STORAGE_MIGRATION_CONFIG_VOLUME_MODE_BLOCK      | The volume is presented as a raw block device.                      |
| K8S_VM_STORAGE_MIGRATION_CONFIG_VOLUME_MODE_FILESYSTEM | The volume is presented as a filesystem.                            |
