# ProtectedObjectTypeToPauseStatus

Represents a protected object type of an Azure resource group and the pause status of that workload in the group.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| objectPauseStatus | [ObjectPauseStatus](ObjectPauseStatus.md) | Pause status of the workload in the resource group. |
| protectedObjectType | [WorkloadLevelHierarchy](../enums/WorkloadLevelHierarchy.md)! | The type of the protected object. |
| rscPendingObjectPauseAssignment | [PendingObjectPauseAssignmentStatus](../enums/PendingObjectPauseAssignmentStatus.md) | Pending pause or unpause assignment for the workload in the resource group. |

## Used By

**Referenced by**

- [AzureNativeResourceGroup.protectedObjectTypeToPauseStatus](AzureNativeResourceGroup.md)
