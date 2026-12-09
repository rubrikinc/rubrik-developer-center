# ProtectedObjectTypeToPauseStatus

Represents a protected object type of an Azure resource group and the pause status of that workload in the group.

## Fields

| Field                           | Type                                                                                                                                                               | Description                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| objectPauseStatus               | [ObjectPauseStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/ObjectPauseStatus/index.md)                                 | Pause status of the workload in the resource group.                         |
| protectedObjectType             | [WorkloadLevelHierarchy](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/WorkloadLevelHierarchy/index.md)!                        | The type of the protected object.                                           |
| rscPendingObjectPauseAssignment | [PendingObjectPauseAssignmentStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/enums/PendingObjectPauseAssignmentStatus/index.md) | Pending pause or unpause assignment for the workload in the resource group. |

## Used By

**Referenced by**

- [AzureNativeResourceGroup.protectedObjectTypeToPauseStatus](https://developer.rubrik.com/Rubrik-Security-Cloud-API/API-Reference/types/objects/AzureNativeResourceGroup/index.md)
