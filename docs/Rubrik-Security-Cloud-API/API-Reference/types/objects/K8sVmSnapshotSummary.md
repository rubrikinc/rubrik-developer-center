# K8sVmSnapshotSummary

Supported in v9.3+ Properties of the Kubernetes virtual machine snapshot.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| baseSnapshotSummary | [BaseSnapshotSummary](BaseSnapshotSummary.md) | The base snapshot summary for Kubernetes virtual machine snapshot. |
| isVmArchived | Boolean | Whether the Kubernetes virtual machine the snapshot belongs to has been deleted. |
| k8SClusterUuid | String | UUID of the Kubernetes cluster of the virtual machine the snapshot belongs to. |
| metadata | String! | Required. Supported in v9.3+ Metadata of the Kubernetes Virtual Machine Snapshot, which includes volume information and virtual machine disk names. |
| name | String! | Required. Supported in v9.3+ Name of the Kubernetes Virtual Machine. |
| vmId | String | Managed ID of the Kubernetes virtual machine the snapshot belongs to. |
| vmNamespaceName | String | Name of the Kubernetes namespace of the virtual machine the snapshot belongs to. |

## Used By

**Referenced by**

- [KubernetesVirtualMachineSnapshotsReply.data](KubernetesVirtualMachineSnapshotsReply.md)
